Here’s a clean **Markdown (.md) file** you can copy and save 👇

---

```md
# Next.js Old vs New (App Router) Cheat Sheet

> Use this guide when following older Next.js tutorials with the new version (v13+ / App Router)

---

## 📁 1. Routing

### Old (Pages Router)
```

/pages/index.js
/pages/about.js

```

### New (App Router)
```

/app/page.js → homepage (/)
/app/about/page.js → /about

```

✅ Rule:
- Each folder = route
- Each route must have a `page.js`

---

## 🧠 2. Layouts

### Old
- Used `_app.js` for global layout

### New
```

/app/layout.js

```

✅ This wraps your entire app (navbar, footer, etc.)

---

## 🔄 3. Data Fetching (IMPORTANT)

### ❌ Old
```js
export async function getServerSideProps() {}
export async function getStaticProps() {}
```

### ✅ New

```js
export default async function Page() {
  const data = await fetch("https://api.com/data")
  return <div>{data}</div>
}
```

✅ Just fetch data directly inside the component

---

## 🖥️ 4. Server vs Client Components

### New Default:

* All components are **Server Components**

### If you need:

* `useState`
* `useEffect`
* event handlers (onClick, etc.)

👉 Add this at the top:

```js
"use client";
```

---

## ⚡ 5. Loading & Error UI

Special files in App Router:

```
loading.js → loading UI
error.js   → error UI
```

---

## 🧩 6. API Routes

### Old

```
/pages/api/hello.js
```

### New

```
/app/api/hello/route.js
```

---

## 🧭 7. Navigation

Same as before:

```js
import Link from 'next/link'
```

---

## 🔁 Mapping Old → New

| Old Tutorial Code      | New Version                 |
| ---------------------- | --------------------------- |
| `/pages/...`         | `/app/.../page.js`        |
| `_app.js`            | `layout.js`               |
| `getServerSideProps` | `fetch()`inside component |
| `/pages/api`         | `/app/api/.../route.js`   |

---

## 🧪 Example Conversion

### Old

```js
export async function getServerSideProps() {
  return { props: { data: "hello" } }
}

export default function Home({ data }) {
  return <h1>{data}</h1>
}
```

### New

```js
export default async function Page() {
  const data = "hello"
  return <h1>{data}</h1>
}
```

---

## ✅ Key Takeaways

1. 📁 `pages` → `app`
2. 🔄 No more `getServerSideProps` → use `fetch()`
3. ⚠️ Add `"use client"` when needed

---

## 💡 Tip

When watching old tutorials:

* Don’t copy code blindly
* Understand what it does
* Convert it using this guide

---

```

---

If you want, I can also generate this as a **downloadable `.md` file** for you.
```
