# Data Fetching Strategy

Our application aggregates data from multiple sources, primarily the University's information system (Sigarra). Because Sigarra does not provide a complete public API, we use a hybrid approach of consuming **JSON APIs** and **HTML Scraping**.

## Overview

The data layer is separated into three distinct responsibilities:
1.  **Networking (`NetworkRouter`):** Handles the raw HTTP connections, cookies, and session authentication.
2.  **Fetchers (`fetchers/`):** Orchestrates the retrieval of specific data (e.g., "Get my schedule").
3.  **Parsers (`parsers/`):** Converts raw HTML or JSON responses into Dart Entity objects.

---

## 1. The Networking Layer

The core of our networking logic resides in `lib/controller/networking/network_router.dart`.

The `NetworkRouter` is a static helper that ensures all requests to Sigarra are authenticated. It uses the `AuthenticatedClient`, which automatically handles:
* **Session Injection:** Attaches the user's cookies to every request.
* **Token Refreshing:** If a request fails with a `401` or `403`, it pauses, attempts to refresh the session via the `AuthenticationController`, and retries the original request seamlessly.
* **Timeouts:** Enforces a standard timeout (default 30s) to prevent the UI from hanging.

### Common Usage
When writing a fetcher that needs user data:
```dart
final response = await NetworkRouter.getWithCookies(
  url, 
  queryParameters, 
  session
);
```

## 2. Fetcher Classes

Located in `lib/controller/fetchers/`.

A **Fetcher** is a stateless function or class responsible for retrieving a specific domain of data. It does **not** manage state or caching; it simply performs the "Fetch" operation and returns the result (or throws an error).

### Types of Fetchers

#### A. Public Data Fetchers

For data that doesn't require login, like University News. These often skip the `NetworkRouter` and use the standard `http` client.

**Example: `news_fetcher.dart`**

```dart
Future<List<News>?> fetchNews() async {
  // Direct call to external WordPress API
  final response = await http.get(Uri.parse('https://noticias.up.pt/wp-json/wp/v2/posts'));
  // ... parsing logic
}
```

#### B. Session-Dependent Fetchers

Most university data (Schedule, Exams, Profile) is specific to the logged-in user and their faculty. These fetchers often implement `SessionDependantFetcher` to dynamically generate endpoints based on the user's faculty (e.g., `feup`, `fcup`).

* **HTML Scraping:** We download the webpage intended for the browser (e.g., the schedule page) and use a Parser to extract data from the DOM.
* **Sigarra API:** Where available, we prefer Sigarra's internal APIs.

## 3. Parsers

To keep Fetchers clean, complex parsing logic is offloaded to the `lib/controller/parsers/` directory.

* **HTML Parsers:** Use the `html` package to query elements (e.g., `document.querySelector('.horario')`).
* **JSON Parsers:** Standard Dart JSON decoding.

**Flow:** `Provider` -> calls `Fetcher` -> calls `NetworkRouter` -> gets `Response` -> passes to `Parser` -> returns `Entity`.

## Adding a New Data Source

1. **Identify the Source:** Is it a JSON endpoint or an HTML page?
2. **Create a Parser:** Write a testable function that takes the raw string body and returns a Dart Object.
3. **Create a Fetcher:** Write a function in `lib/controller/fetchers/` that uses `NetworkRouter` to get the body and passes it to your parser.
4. **Connect to State:** Create a `CachedAsyncNotifier` provider (see [[State Management]]) to expose this data to the UI.