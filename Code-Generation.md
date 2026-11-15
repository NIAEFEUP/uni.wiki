If you're new to Flutter (or coming from other frameworks), you might be surprised to see files like `user.g.dart` or `app_database.g.dart`. These are **generated files**.

We use code generation to avoid writing boilerplate code for things like JSON serialization, database access, and localization.

## 1. The build_runner Command

This is the command that powers most of our code generation.

### One-Time Build

If you pulled the latest changes and the app isn't compiling because of missing .g.dart files, run this:

```bash
# In packages/uni_app
dart run build_runner build --delete-conflicting-outputs
```

_(The `--delete-conflicting-outputs` flag is a lifesaver. It tells the builder to overwrite existing generated files if they conflict with the new ones.)_

### Watch Mode (Recommended for Dev)

If you are actively modifying models or database entities, run this in a separate terminal:

```bash
dart run build_runner watch
```

This will watch your files and automatically regenerate the necessary code whenever you hit save.

### 2. What Do We Generate?

**ObjectBox (Database)**

We use [ObjectBox](https://objectbox.io/) for our local database.

- **Source:** Your entity classes (e.g., `lib/model/entities/exam.dart`).

- **Generated:** `lib/objectbox.g.dart`.

- **Trigger:** Changes to any class annotated with `@Entity`.

**JSON Serialization**

We use `json_serializable` to convert Dart objects to and from JSON (for APIs).

- **Source:** Your model classes.

- **Generated:** `*.g.dart` files next to your models.

- **Trigger:** Changes to classes annotated with `@JsonSerializable`.

## 3. Translations (gen-l10n)

Translations work a bit differently. They don't use `build_runner` in the same way.

**Source Files:**

- `packages/uni_app/lib/l10n/intl_en.arb` (English)

- `packages/uni_app/lib/l10n/intl_pt.arb` (Portuguese)

**How to Update:**

1. Add your keys and values to the `.arb` files in the `uni_app/l10n` folder.

2. Generate the translation `.dart` files by running the following command inside the `uni_app` folder:

```bash
flutter gen-l10n
```

**Usage:**

```dart
import 'package:uni/generated/l10n/l10n.dart';

// Inside a widget build method
Text(S.of(context).myNewStringKey);
```
