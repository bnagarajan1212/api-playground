# API Playground — Phase 1

A Postman-like API tester built with Vue 3 + Vite.

## Features (Phase 1)
- URL input + HTTP method selector (GET, POST, PUT, PATCH, DELETE)
- Real HTTP requests via the browser's native `fetch()` API
- Response display with syntax-highlighted JSON viewer
- HTTP status code badge (200, 404, 500...)
- Response time + size tracking
- CORS error detection with helpful hints
- "What happened under the hood" panel — learn by doing
- Quick preset buttons (jsonplaceholder, catfact, GitHub API)

## Run locally

```bash
npm install
npm run dev
```
Open http://localhost:5173

## Deploy on Vercel

```bash
git init && git add . && git commit -m "API Playground Phase 1"
# Push to GitHub, then import on vercel.com
```

---

## Vue concepts used in this project

### ref() — reactive state
```js
const url = ref('')        // URL the user typed
const response = ref(null) // What the API returned
const isLoading = ref(false)
```
Any change to `ref()` values automatically updates the UI.

### computed() — derived values
Not used heavily in Phase 1, but `isJson` and `responseType` come from the response.

### v-model — two-way binding
```html
<input v-model="url" />
<select v-model="method" />
```
When the user types, `url` updates. When `url` changes in code, the input updates.

### v-if / v-else-if / v-else — conditional rendering
```html
<div v-if="isLoading">Loading...</div>
<div v-else-if="error">Error!</div>
<div v-else>{{ response }}</div>
```

### @click / @keydown — event handling
```html
<button @click="sendRequest">Send</button>
<input @keydown.enter="sendRequest" />
```

### Components
- `MethodBadge.vue` — colored badge for GET/POST etc.
- `StatusBadge.vue` — colored badge for status codes
- `JsonViewer.vue` — syntax-highlighted JSON display

---

## How fetch() works (the core concept)

```js
const res = await fetch(url, {
  method: 'GET',
  headers: { 'Accept': 'application/json' }
})

const statusCode = res.status      // 200, 404, 500...
const text = await res.text()      // Raw response body
const data = JSON.parse(text)      // Parse if JSON
```

## CORS explained

When you make a request from a browser to a different domain,
the browser checks if that server allows it (CORS headers).
If not, the request is blocked BEFORE it reaches the server.

**APIs that allow CORS (good for testing):**
- https://jsonplaceholder.typicode.com
- https://catfact.ninja/fact
- https://api.github.com/users/:username
- https://api.open-meteo.com/v1/forecast

---

## Phase 2 will add:
- Custom headers editor (key-value pairs)
- JSON request body for POST/PUT
- Response headers viewer
