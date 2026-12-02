The app pushes notifications to the user for things that need attention outside the app.

Most of the logic lives in a single file:

`packages/uni_app/lib/controller/background_workers/notifications.dart`

Each notification type then lives in its own file next to it, under
`packages/uni_app/lib/controller/background_workers/notifications/`.

## The design principle

The system is split into two parts:

- **`NotificationManager`**: Handles permissions, the background worker, session refresh, and the storage of when things last ran.
- **`Notification`**: Handles what and when to show, via its `trigger`.

The notification picks its trigger type, and the manager just branches on it. Adding a new type never requires touching the manager.

---

## 1. The `Notification` base class

Every notification type extends the abstract `Notification` class. Most members are simple getters that describe *what* the notification is.

```dart
abstract class Notification {
  String get uniqueID;
  String get prefsToggleKey;
  bool get defaultEnabled;

  NotificationChannel get channel;
  int get id;
  NotificationTrigger get trigger;

  Duration? get ttl => null;

  Future<(String, String)> buildContent(Session session);

  String userFacingTitle(BuildContext context);

  IconData get icon;

  bool isEnabled(SharedPreferences prefs) =>
      prefs.getBool(prefsToggleKey) ?? defaultEnabled;

  NotificationDetails get details => channel.toDetails();

  Future<void> display(
    (String, String) content,
    FlutterLocalNotificationsPlugin localNotificationsPlugin,
  ) {
    return localNotificationsPlugin.show(
      id: id,
      title: content.$1,
      body: content.$2,
      notificationDetails: details,
    );
  }
}
```

### Member reference

| Member | Type | Purpose |
|---|---|---|
| `uniqueID` | `String` | Stable key. Storage key, log messages, registry identity. Ex: `'test-notification'`. |
| `prefsToggleKey` | `String` | `SharedPreferences` key of the user-facing toggle. See section 8. |
| `defaultEnabled` | `bool` | Value used when the key was never written. |
| `channel` | `NotificationChannel` | Android channel + iOS presentation settings, in one declaration. |
| `id` | `int` | Platform notification id. Re-showing a notification replaces the previous one with the same id. Pick an id nothing else uses. |
| `trigger` | `NotificationTrigger` | The decision of *when* to fire. See section 3. |
| `ttl` | `Duration?` | Optional time-to-live after firing. Defaults to `null`. See section 5. |
| `buildContent()` | `Future<(String, String)>` | Produces the `(title, body)`. |
| `userFacingTitle()` | `String` | The name of the type shown in the settings. Resolved with a `BuildContext`, so it's never needed in a background isolate. See section 8. |
| `icon` | `IconData` | The icon of the type shown in the settings. See section 8. |

### Two things to get right

**`buildContent` must be dynamic and locale-aware.** A hardcoded string won't work, since the content depends on live session data (a countdown, a course name, a room).

```dart
// content derived from live data: correct ✅
@override
Future<(String, String)> buildContent(Session session) async {
  final duration = _dueDate.difference(DateTime.now());
  return (
    'O prazo limite está a acabar',
    duration.toFormattedString(
      'Falta {} para a data limite',
      'Faltam {} para a data limite',
    ),
  );
}

// static content, no locale awareness: wrong ❌
@override
Future<(String, String)> buildContent(Session session) async =>
    const ('Reminder', 'Your reminder is due');
```

**Do not rely on instance state across polls.** The manager constructs a **new instance on every poll** via the factory in `notificationMap`:

```dart
for (final value in notificationMap.values) {
  final notification = value(); // fresh instance every single poll
  ...
}
```

State set during `shouldFire` and read in `buildContent` is safe, because both are called within the same `_processNotification` invocation. Anything that needs to survive between polls has to go through `NotificationTimeoutStorage`.

---

## 2. Shared types and ids

### `NotificationChannel`

One declaration covers both platforms, so you never write the Android and iOS variants separately.

| Field | Default | Effect |
|---|---|---|
| `androidId` | required | Android channel id. **Changing it after release orphans existing channels.** |
| `androidName` | required | Channel name shown in Android system settings. |
| `androidImportance` | `Importance.high` | Controls heads-up display and sound. |
| `presentAlert` | `true` | iOS: show the banner. |
| `presentBadge` | `true` | iOS: update the app icon badge. |
| `presentSound` | `true` | iOS: play a sound. |
| `interruptionLevel` | `null` | iOS: `timeSensitive`, `critical`, etc. |

```dart
@override
NotificationChannel get channel => const NotificationChannel(
  androidId: 'test-notificacao',
  androidName: 'test-notificacao',
);
```

### Platform ids

Every type declares a fixed platform id:

```dart
@override
int get id => 5;
```

A fixed id means **re-showing replaces the previous notification in place** rather than stacking a second one. Ids are declared by hand, so they must be unique across every type the app can show.

`NotificationManager` asserts uniqueness at poll time in debug builds, so a collision fails loudly during development instead of silently replacing another notification.

Currently used ids:

- `ScheduledTestNotification` is `5`.
- `TestNotification` is `3` (debug-only, never in `notificationMap`).

> The assert covers `settingsNotifications`, so it includes `TestNotification`
> in debug builds even though that type isn't in `notificationMap`. While the
> debug type is around in debug builds, treat `3` as taken.

The Android small icon is set once, in `_ensurePluginInitialized`, with
`AndroidInitializationSettings('ic_launcher_monochrome')`. That drawable must
exist in the app's `res/`; a separate PNG dropped into `res/drawable/` isn't
used unless the initialization settings point at it.

---

## 3. Triggers

`NotificationTrigger` is a sealed class with two variants. This is the main decision when adding a notification.

| | `PollTrigger` | `ScheduledTrigger` |
|---|---|---|
| Question it answers | "Should this fire *right now*?" | "When exactly does this fire?" |
| Callback | `shouldFire(session, now)` | `nextFireTime(session)` |
| Needs network + session | Yes | No |
| Rate limiting | `throttle`, via storage | None. The OS holds the pending request. |
| Enforced by | Workmanager / `Timer.periodic` | OS `AlarmManager` / `UNNotificationRequest` |
| Typical use | Condition-based alerts | Exact-time reminders |

### `PollTrigger`

Checked on every background poll. `throttle` limits how often the *check* runs, not how often the notification is displayed.

```dart
class PollTrigger extends NotificationTrigger {
  const PollTrigger({required this.shouldFire, required this.throttle});

  final Future<bool> Function(Session session, DateTime now) shouldFire;

  /// Minimum time between two checks.
  final Duration throttle;
}
```

```dart
@override
NotificationTrigger get trigger =>
    PollTrigger(throttle: const Duration(hours: 12), shouldFire: _shouldFire);

Future<bool> _shouldFire(Session session, DateTime now) async {
  final fetcher = CurrentAccountFetcher();
  DateTime? dueDate;
  try {
    dueDate = parseFeesNextLimit(await fetcher.getUserFeesResponse(session));
  } catch (_) {
    return false;
  }
  if (dueDate == null) return false;

  _dueDate = dueDate;
  return now.difference(_dueDate).inDays >= -3; // inside the 3-day window
}
```

Swallow network errors inside `shouldFire` and return `false`. The manager already isolates failures per notification, but an early return keeps the throttle bookkeeping clean.

### `ScheduledTrigger`

Fires at an exact `DateTime`, with no polling or condition check. The manager resolves the next fire time and hands it to the OS.

```dart
class ScheduledTrigger extends NotificationTrigger {
  const ScheduledTrigger({
    required this.nextFireTime,
    this.allowWhileIdle = true,
  });

  /// Next time the notification should fire; `null` cancels the pending one.
  final Future<DateTime?> Function(Session session) nextFireTime;

  final bool allowWhileIdle;
}
```

Returning `null` from `nextFireTime`, or a time that is already in the past,
cancels the notification only when there is still a pending schedule for that
id. If the notification has already been delivered, the poll leaves it alone;
this matters for notifications with `ttl == null`, which are meant to remain
until the user dismisses them.

On Android, the manager asks `canScheduleExactNotifications()`. If exact alarms aren't allowed, it falls back to the inexact schedule mode instead of failing. `allowWhileIdle` maps to `exactAllowWhileIdle` versus `exact` (or their inexact counterparts).

> **Why not just use Workmanager?** Its periodic tasks are inexact, so the platform can defer them by around 15 minutes. That's too late for an exact-time reminder, so those go through the OS scheduler instead.

#### Caveats

- **Timezone setup is partial.** `tz.local` defaults to UTC. For one-shot schedules this is harmless, since only the instant matters. It needs another look before repeating schedules land.
- **Content is built at schedule time, not fire time.** `buildContent` runs during the poll that calls `zonedSchedule`, so the text is frozen from that moment. It can be up to one worker period stale, and it doesn't reflect anything that changes between scheduling and firing. The worker rebuilds it on the next poll, which reschedules and refreshes the text.
- **No production type uses this trigger yet.** The debug `ScheduledTestNotification` exercises the path. Enabling it from the settings asks for the exact-alarm permission on Android.
- **Rescheduling depends on the worker.** Pending schedules are re-registered when the worker next runs. On Android the plugin's boot receiver also restores them after a reboot.
- **Debug test type is gated.** `ScheduledTestNotification` is only added to `notificationMap` in debug builds, so it can't be polled or scheduled in release builds.

---

## 4. How notifications are distributed

### Registration is static

Nothing is registered at runtime. The background worker spins up in a context where your code has no chance to run first, so every type must be declared up front:

```dart
// notifications.dart, top of file
Map<Type, Notification Function()> notificationMap = {
  // DEBUG: the test type must never be polled in release builds.
  if (kDebugMode) ScheduledTestNotification: ScheduledTestNotification.new,
};
```

```dart
// background_callback.dart, the Workmanager entry point
const taskMap = {
  'pt.up.fe.ni.uni.notificationworker': (
    NotificationManager.updateAndTriggerNotifications,
    true,
  ),
};
```

**A notification type missing from `notificationMap` will never fire, and nothing will report an error.** This is the mistake to watch for.

`registeredNotifications` is `notificationMap` mapped to instances.
`settingsNotifications` builds the settings list from it, so a type that isn't registered only gets a toggle if it's the debug one.

### The call chain

```
Workmanager / Timer
  └─► workerStartCallback()            background_callback.dart
        └─► taskMap[taskName]           'pt.up.fe.ni.uni.notificationworker'
              └─► NotificationManager.updateAndTriggerNotifications()
```

`updateAndTriggerNotifications` is `static` and takes no arguments. That's a hard constraint: it's the Workmanager entry point signature and can't change.

### Platform differences

| | Android | iOS / Web |
|---|---|---|
| Mechanism | `Workmanager().registerPeriodicTask` | `Timer.periodic` |
| Period | 1 hour | 1 hour |
| Isolate | Background isolate, runs with the app terminated | **Main isolate** |
| Constraint | Requires connected network | None |

On Android the worker runs in a **fresh isolate** when the app has been terminated. On iOS and web we can't register plugins in a background isolate with the current Flutter version, so the task runs on the main isolate: once immediately after the worker is built, then every hour. See `session_provider.dart`, which delays `initializeNotifications()` by 20 seconds after login so the app has settled first.

### Per-isolate plugin initialization

The manager keeps **two separate guards**, and they can't be merged:

- `_initialized` - has `initializeNotifications()` run? Guards the whole setup, once per app lifetime.
- `_pluginInitialized` - is the plugin itself ready? Guards `_ensurePluginInitialized()`, **once per isolate**.

They can't be the same flag. `updateAndTriggerNotifications` may run in a Workmanager isolate where `initializeNotifications()` was never called, so the in-loop plugin init is the only initialization that happens there.

### The poll body

```dart
static Future<void> updateAndTriggerNotifications() async {
  PreferencesController.prefs = await SharedPreferences.getInstance();
  final savedSession = await PreferencesController.getSavedSession();
  if (savedSession == null) return;

  final session = await savedSession.createRefreshRequest().perform();

  await _ensurePluginInitialized();
  final notificationStorage = await NotificationTimeoutStorage.create();

  _assertIdSpacesAreDisjoint();

  for (final value in notificationMap.values) {
    final notification = value();
    try {
      await _processNotification(notification, session, notificationStorage);
    } catch (err, st) {
      Logger().e('Error while checking notification ${notification.uniqueID}',
        error: err, stackTrace: st);
    }
  }
}
```

Note the ordering and the isolation:

1. Load preferences and the saved session. **Bail out entirely if there is no session**. Notifications are always user-specific.
2. Refresh the session before use, since it may have expired while the app was closed. See [[Authentication Flow]].
3. Initialise the plugin and open the storage.
4. Assert that the declared platform ids are unique across the registered and settings-only types (debug builds only).
5. Loop every registered type, each wrapped in its **own** try/catch so one broken notification can't starve the rest.

### What the manager does, in order

1. **Master switch** - if notifications are disabled in general, cancel the type's current notification and return. This applies even when the type's own toggle is on.
2. **TTL expiry** - if a `ttl` is set and has elapsed, `cancel(id)` and clear the record.
3. **Settings toggle** - if the user disabled this type, return. For a `ScheduledTrigger`, also cancel any pending notification, so disabling actually stops a future one from firing.
4. **Branch on the trigger** - `PollTrigger` throttles then checks then displays; `ScheduledTrigger` resolves and reschedules.

---

## 5. Throttle vs TTL

Two different timers that sound similar and mean different things.

| | `throttle` | `ttl` |
|---|---|---|
| Declared on | `PollTrigger` only | the base `Notification` |
| Measures | Time between **checks** | Time a notification **stays visible** after firing |
| Enforced by | `NotificationTimeoutStorage` | `cancel(id)` on a later poll |
| Default | required | `null` |

A `throttle` of 12 hours means "do not even check more often than every 12 hours". How often the user actually sees something depends entirely on what `shouldFire` returns.

### The storage file

Both live in the same file, at `<applicationDocumentsDirectory>/notificationTimeout.json`, managed by `NotificationTimeoutStorage`. It uses **two different keys**:

| Key | Written when | Read for |
|---|---|---|
| `<uniqueID>` | every `PollTrigger` check | throttle |
| `<uniqueID>_firedAt` | only when `ttl != null` | TTL expiry |

It has to be on disk rather than in memory: Android Workmanager cold-starts in a fresh isolate, so in-memory state resets on every run.

`ScheduledTrigger` doesn't use the throttle key; the OS persists the scheduled request natively. A `ttl` on a scheduled notification still writes `<uniqueID>_firedAt`, measured from the scheduled fire time.

### Four things that trip people up

**A missing throttle key means "run now".** `getLastTimeNotificationExecuted` returns the Unix epoch for an unknown id, so a brand new notification fires on its very first check.

**The throttle timestamp is recorded even when the check fails.** The write sits in a `finally` block, so an exception or a `false` from `shouldFire` still advances the clock. This is intended, since it stops a broken fetcher from hammering the API on every poll.

**Re-firing resets the TTL.** Every successful `PollTrigger` fire writes a new `_firedAt` timestamp. If `throttle` is shorter than `ttl` and `shouldFire` keeps returning `true`, the notification is re-shown on each throttle window and the TTL clock restarts, so it never expires while the condition holds. TTL is really "clean up after the condition clears", not a hard cap on how long a notification is visible. Don't set `ttl` shorter than `throttle` and expect the notification to disappear.

**TTL expiry is only as timely as the poll.** It's checked at the top of the next `_processNotification` call, so a cancelled notification can linger for up to one worker period. On Android that's up to an hour.

---

## 6. Adding a new notification

Here's a step-by-step for a possible `ExamReminderNotification`.

### Step 1 - Create the file

`packages/uni_app/lib/controller/background_workers/notifications/<your_type>.dart`, extending `Notification`.

### Step 2 - Implement the required members

`uniqueID`, `prefsToggleKey`, `defaultEnabled`, `channel`, `id`, `trigger`, `buildContent`, `userFacingTitle` and `icon`.

The last two are what the settings screen shows. They live on the type, so
adding a notification stays a one-file change and a settings row can't go
missing while the type is registered.

```dart
@override
String userFacingTitle(BuildContext context) => S.of(context).exam_reminder;

@override
IconData get icon => Icons.event_outlined;
```

> The key above is illustrative; add the real string to the ARB files.

> `Notification` clashes with the `Notification` of Flutter's
> `NotificationListener`. Import Flutter with `hide Notification` in the file
> that declares the type.

### Step 3 - Pick a trigger and an unused id

Choose `PollTrigger` for a condition ("is the deadline within 3 days?") and `ScheduledTrigger` for an exact time ("the exam starts at 10:00"). Declare an `id` that no other type uses.

### Step 4 - Register it in `notificationMap`

```dart
Map<Type, Notification Function()> notificationMap = {
  // DEBUG: the test type must never be polled in release builds.
  if (kDebugMode) ScheduledTestNotification: ScheduledTestNotification.new,
  ExamReminderNotification: ExamReminderNotification.new, // don't forget
};
```

**Don't skip this one.** Otherwise it compiles, analyses clean, and never fires.

### Step 5 - Add the settings toggle, if user-facing

Nothing to do here. The settings card builds one row per
registered type, so a type that is in `notificationMap` and declares
`prefsToggleKey` gets a switch automatically. The manager reads that key
through `isEnabled()` and skips the notification entirely when it's off.

Only add a row by hand if a type needs something the generic row can't
express (a description or a custom icon, for example). See section 8.

### Other things to keep in mind

- **Do not re-check the settings toggle inside `shouldFire`.** The manager already gates on `isEnabled()` immediately before.
- **Do not rename an `androidId` after release.** The channel is created once on the device; changing the id leaves the old channel orphaned in system settings.
- **Do not reuse a platform id.** Two types with the same `id` replace each other silently.

---

## 7. Do and Don't

### ✅ Do

- Register every new type in `notificationMap`.
- Make `buildContent` dynamic and locale-aware.
- Pick an unused `id`, and keep track of which ids are taken.
- Swallow network errors inside `shouldFire` and return `false`.
- Use `ttl` for anything time-sensitive, so stale reminders disappear.
- Set `ttl` longer than `throttle`, or expect the notification to keep being re-shown while the condition holds.
- Declare `userFacingTitle` and `icon`, so the type shows up in the settings on its own.

### ❌ Don't

- Add a type and forget the `notificationMap` entry; it will silently never run.
- Assume instance fields survive between polls; a new instance is built every time.
- Treat `throttle` as a display frequency. It limits *checks*.
- Write static or non-localized content in `buildContent`.
- Rename an existing `androidId`.
- Skip the `try`/`catch` in `shouldFire` and let network errors escape.
- Reuse a platform `id` across two types.
- Set `ttl` shorter than `throttle` and expect the notification to disappear on its own.
- Add a settings row by hand for a type that's already in `notificationMap`. The card builds those rows itself.

---

## 8. The settings

The notification settings live in the profile, under **Settings**. The card only
shows when `settingsNotifications` isn't empty, so a build with no types doesn't
show an empty card. Debug-only entries are appended only in debug builds; in
release builds, the guard reflects the real registered notification list.

There's no dialog anymore: the card holds the rows directly. `NotificationRows`
is the card's child, a `Column` of `ProfileListTile`s like the other settings
rows. A separate debug card in `Settings` is also shown only when `kDebugMode`
is true.

`settingsNotifications` is `registeredNotifications` plus the debug
`TestNotification` in debug builds. The debug type is deliberately **not** in
`notificationMap`, since registering it would ship a test notification to
every user. It's only configurable while debug tooling is present, and the
master switch covers it.

### The master switch and the per-type switches

The card shows the master switch on top and one switch per type below it:

```
🔔 Enable notifications          [switch]   ← master
⏰ Scheduled test notification   [switch]   ← one per registered type
🐞 Test notification (debug)     [switch]   ← debug-only type
```

**The master switch is independent.** It gates every type on top of each
type's own toggle, and lives in its own prefs key (`notifications_enabled`,
default `true`). It only changes when it's pressed, and turning a single type
on or off never touches it.

Pressing the master is a shortcut: it writes the new value to the master key
**and** to every per-type key, so everything turns on or off at once. The
per-type switches then match what will actually be sent while the master is on.

With the master off, nothing is sent, even a type whose own switch is on.
Turning a type on while the master is off just prepares it for later; it won't
fire in the meantime.

### Turning something on or off

**Turning the master on checks notification permission first.** The UI asks
`NotificationManager.hasNotificationPermission()` and, if needed,
`requestPermission()` before saving the master/type toggles. If permission is
denied or unavailable, the switch stays off and the UI shows a SnackBar with an
**Open settings** recovery action (`openAppSettings()`).

Turning a type off, or the master off, cancels what's currently on screen
right away, instead of leaving it in the tray until its time-to-live:

```dart
NotificationManager.cancel(notification);  // one type
```

`setAll(false)` calls `cancel` for every entry in `settingsNotifications`, so
the master switch also clears the debug type in debug builds even though it
isn't in `notificationMap`.

The manager also checks the master on every poll, and takes down what's on
screen when it's off, so the master also applies to notifications that were
already posted before it was switched off.

Enabling a scheduled type, or turning the master on while one is registered,
also checks the Android exact-alarm permission and requests it if needed, so
the schedule isn't silently downgraded.

### The code

Everything lives in `lib/view/profile/widgets/notification_rows.dart`:

| Widget | Purpose |
|---|---|
| `NotificationRows` | The master row plus one row per settings type. It's the child of the settings card. |
| `NotificationMasterSwitch` | The master switch. |
| `NotificationTypeSwitch` | One type's switch. |
| `settingsNotifications` | The types the settings list shows: the registered ones plus the debug one. |

The state lives in `NotificationSettingsNotifier`, a Riverpod
`StateNotifier` exposed as `notificationSettingsProvider`. Riverpod rather
than `setState` because the master switch drives every row at once, and the
rows have to stay in sync with it.

> The rows are `ProfileListTile`s, **not** `ModalInfoRow`s. The latter is
> built for `ModalDialog`: it draws a hairline top border and uses a dense
> layout that doesn't match the rest of the settings card. `ListTile` also
> can't take a whole list of rows as its `trailing`; that slot has a 48px
> height limit, so a `Column` of rows overflows and takes the whole tile width.

---

_See also: [[Architecture Overview]] · [[Authentication Flow]] · [[State Management]] · [[Local Storage (Database)]] · [[Theme System]]_
