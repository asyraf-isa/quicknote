# Frontend Web Development & React Quick Reference Notes

A high-yield, easy-to-understand reference guide focused on JavaScript, React fundamentals, Hooks, Routing, Performance Optimization, and API Integration [30, 67, 133, 185].

---

## 1. Core JavaScript & DOM Fundamentals

* **Variables**: Use `let` for reassignable values and `const` for immutable references.
* **Strict Equality**: Always use `===` (checks value + type) instead of `==` (coerces types).
* **Arithmetic Operators**: Includes `+`, `-`, `*`, `/`, `%` (modulus), `**` (exponentiation), `++` (increment), and `--` (decrement).
* **DOM Manipulation**: Use `document.getElementById('id')` to select elements and attach events like `onclick`, `onchange`, or `onsubmit`.
* **Form Events**: Prevent default page reloads on form submit using `e.preventDefault()` [42].
* **Async Fetching**: Use `async/await` with `fetch(url)` and `await response.json()` to handle asynchronous requests safely [2, 3].
* **Browser Inspection**: Press **F12** or right-click and choose **Inspect** to debug via the Console.

---

## 2. React Fundamentals & JSX Rules

* **Tooling & Setup**: Vite is preferred over Create React App (CRA) due to fast server startup, instant Hot Module Replacement (HMR), and optimized bundle sizes [133].
  ```bash
  npm create vite@latest my-app -- --template react
  ```
* **JSX Syntax Rules**:
  * **Single Parent / Fragment**: JSX must return a single parent container or React Fragment (`<>...</>`) [11].
  * **Attribute Formatting**: Use `className` instead of `class`, and camelCase for attributes (`onClick`, `onChange`) [13].
  * **Self-Closing Tags**: Empty elements must self-close (e.g., `<img />`, `<br />`).
  * **Dynamic Expressions**: Embed JS expressions inside single curly braces `{expression}` [11, 16].

### Component & Props Example
Props pass read-only data from parent to child (unidirectional flow) [21, 24]. Destructuring props in function parameters keeps code concise [28].

```jsx
// Child Component receiving destructured props
function UserCard({ name, age, email }) {
  return (
    <div className="user-card">
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
    </div>
  );
}

// Parent Component passing props
function App() {
  return <UserCard name="John Doe" age={25} email="john@example.com" />;
}
```

---

## 3. React State & Event Handling

### `useState` Hook
* State represents internal mutable data that triggers UI re-renders when updated [30, 32].
* **Immutability Rule**: Always update object/array state immutably using the spread operator (`...prev`) [36, 37].

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(prev => prev + 1)}>Increment</button>
    </div>
  );
}
```

### Dynamic Lists & Conditional Rendering
* **List Keys**: Always pass a unique `key={item.id}` when mapping arrays with `.map()` so React can track DOM updates efficiently [12, 52].
* **Conditional Operators**: Use ternary operators (`condition ? <A /> : <B />`) or logical AND (`condition && <Element />`) [48, 49].

```jsx
function ProductList({ products, isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <h2>Product Catalog</h2> : <p>Please log in.</p>}
      <ul>
        {products.map(product => (
          <li key={product.id}>
            {product.name} - ${product.price}
            {product.onSale && <span className="badge"> SALE!</span>}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 4. Component Lifecycle & Side Effects (`useEffect`)

The `useEffect` hook manages operations outside UI rendering (API calls, timers, DOM updates, event listeners) [67].

### Dependency Array Behavior [71]:
* `useEffect(() => {})`: Runs on **every render**.
* `useEffect(() => {}, [])`: Runs **once on mount** (similar to `componentDidMount`) [73].
* `useEffect(() => {}, [dep])`: Runs when `dep` changes.

### Correct Async Pattern & Cleanup [79, 100]:
Never mark `useEffect` itself `async` [98]. Define an inner `async` function or handle cleanup functions to prevent memory leaks [75, 100].

```jsx
import { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // 1. Declare inner async function
    const fetchData = async () => {
      try {
        const response = await fetch('/api/data');
        const json = await response.json();
        setData(json);
      } catch (err) {
        console.error(err);
      } finally {
        setLoading(false);
      }
    };

    fetchData();

    // 2. Cleanup function (runs on unmount)
    return () => console.log('Component unmounted');
  }, []); // Empty array = run once on mount

  if (loading) return <div>Loading...</div>;
  return <div>Data: {JSON.stringify(data)}</div>;
}
```

---

## 5. Advanced State Management (`useReducer`)

`useReducer` is preferred over `useState` for complex state objects, multi-field forms, or state logic with interdependent updates [111, 115, 122].

### Core Mechanism:
* **Reducer**: A pure function `reducer(state, action)` that returns the new state [114].
* **Dispatch**: Triggers action objects `{ type: 'ACTION_NAME', payload }` [114].

```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return initialState;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function CounterWithReducer() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

---

## 6. React Performance Optimization

Prevent unnecessary component re-renders and expensive recalculations using React's optimization APIs [164, 168, 176].

| Tool | Primary Purpose | Best Used For |
| :--- | :--- | :--- |
| **`React.memo`** | Memoizes a component | Prevents re-renders if props have not changed [164, 165]. |
| **`useCallback`** | Memoizes a function instance | Keeps callback function references stable across renders [168, 176]. |
| **`useMemo`** | Memoizes a computed value | Prevents re-running expensive calculations on every render [175, 176]. |

```jsx
import { useState, memo, useCallback, useMemo } from 'react';

// Memoized Child Component
const Child = memo(({ onClick }) => {
  console.log('Child rendered');
  return <button onClick={onClick}>Click Child</button>;
});

function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  // 1. useCallback preserves function reference across renders
  const handleClick = useCallback(() => {
    console.log('Child clicked');
  }, []);

  // 2. useMemo caches expensive calculation results
  const expensiveCalculation = useMemo(() => {
    let result = 0;
    for (let i = 0; i < 1000000; i++) result += count;
    return result;
  }, [count]);

  return (
    <div>
      <input value={text} onChange={e => setText(e.target.value)} />
      <p>Expensive Result: {expensiveCalculation}</p>
      <Child onClick={handleClick} />
    </div>
  );
}
```

---

## 7. React Router & Navigation (`react-router-dom`)

Enables Single Page Application (SPA) navigation without full page reloads [133, 162].

### Core Setup & Layout Placeholders [134, 138, 154]:
* **`BrowserRouter`**: Enables client-side URL tracking.
* **`Routes` & `Route`**: Maps URL paths to React components.
* **`NavLink`**: Applies an `.active` CSS class automatically when active [135, 136].
* **`useParams()`**: Extracts dynamic route parameters (e.g., `/user/:id`) [140, 143].
* **`<Outlet />`**: Serves as a placeholder for child route components in nested routing [154].

```jsx
import { BrowserRouter, Routes, Route, NavLink, useParams, Outlet } from 'react-router-dom';

function Navigation() {
  return (
    <nav>
      <NavLink to="/" className={({ isActive }) => (isActive ? 'active' : '')}>Home</NavLink>
      <NavLink to="/user/1">User 1</NavLink>
    </nav>
  );
}

function UserProfile() {
  const { id } = useParams(); // Extracts :id from URL
  return <h2>Profile for User ID: {id}</h2>;
}

function App() {
  return (
    <BrowserRouter>
      <Navigation />
      <Routes>
        <Route path="/" element={<h1>Home Page</h1>} />
        <Route path="/user/:id" element={<UserProfile />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## 8. Full-Stack API Integration & Deployment

### Axios vs. Native `fetch()` [185]
* **Axios**: Automatically parses JSON response data (`res.data`) and throws HTTP errors for 4xx/5xx status codes automatically [185].
* **`fetch()`**: Requires manual `.json()` parsing and explicit status checks (`if (!res.ok)`).

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function RecipeApp() {
  const [recipes, setRecipes] = useState([]);

  useEffect(() => {
    axios.get('http://localhost:8000/recipes/')
      .then(res => setRecipes(res.data)) // Axios parses JSON automatically
      .catch(err => console.error('API Error:', err));
  }, []);

  return <ul>{recipes.map(r => <li key={r.id}>{r.title}</li>)}</ul>;
}
```

### Full-Stack Architecture & Firebase Deployment
* **Decoupled Architecture**: React (Vite: `localhost:5173`) communicates with FastAPI (`127.0.0.1:8000`).
* **CORS**: Backend must whitelist the frontend origin using FastAPI `CORSMiddleware`.
* **Firebase Hosting Steps**:
  1. Build production assets: `npm run build` (outputs to `/dist`).
  2. Initialize Firebase CLI: `firebase init` (select Hosting, public dir = `dist`).
  3. Deploy to production: `firebase deploy`.
  4. Whitelist live Firebase URL in backend CORS middleware.
