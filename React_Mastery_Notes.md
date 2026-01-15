# React Mastery Notes: Zero to Hero

#### How to use

Install [Mermaid](https://marketplace.visualstudio.com/items?itemName=MermaidChart.vscode-mermaid-chart) extension in VSCode to enable charting/diagrams

## Table of Contents

1. [Beginner Level](#beginner-level)
2. [Intermediate Level](#intermediate-level)
3. [Advanced Level](#advanced-level)

---

## Beginner Level

### 1. Introduction to React

**What is React?**

- A JavaScript library for building user interfaces.
- Maintained by Facebook (Meta).
- Key Concept: **Component-Based Architecture**.

**Virtual DOM vs Real DOM**
React uses a Virtual DOM to optimize updates. Instead of updating the heavy Real DOM immediately, React updates a lightweight copy (Virtual DOM), compares it with the previous version (Diffing), and updates only what changed.

```mermaid
graph LR
    A[State Change] --> B[New Virtual DOM]
    B --> C{Diffing w/ Old V-DOM}
    C -->|Changes Found| D[Update Real DOM]
    C -->|No Changes| E[Do Nothing]
```

### 2. JSX (JavaScript XML)

Allows writing HTML-like code inside JavaScript.

```jsx
const element = <h1>Hello, world!</h1>;
```

- **Rules**:
  - Must have a single parent element (or Fragment `<>...</>`).
  - Close all tags (e.g., `<br />`).
  - Use `className` instead of `class`.
  - CamelCase for attributes (e.g., `onClick`, `tabIndex`).

### 3. Components

Building blocks of UI.

**Functional Components** (Modern Standard)

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

### 4. Props & State

**Props (Properties)**

- Read-only data passed from Parent -> Child.
- Makes components reusable.

**State**

- Internal data managed by the component.
- Changes triggers re-rendering.

```mermaid
flowchart TD
    Parent[Parent Component] -->|Props: name='Alice'| Child[Child Component]
    Child -->|Renders| UI[<h1>Hello Alice</h1>]

    State[Internal State] -->|setCount| Update[Re-render Component]
```

### 5. Basic Hooks

**`useState`**: Managing state variables.

```jsx
const [count, setCount] = useState(0);
```

**`useEffect`**: Handling side effects (API calls, subscriptions).

- Runs after render.
- Dependency array `[]` controls when it runs.

```mermaid
sequenceDiagram
    participant Component
    participant Effect

    Component->>Component: Render
    Component->>Effect: Run useEffect details
    Note right of Effect: Dependencies Changed?
    Effect->>Component: Yes -> Run Effect Code
    Effect-->>Component: No -> Skip
```

### 6. Event Handling

React uses **Synthetic Events** for cross-browser compatibility.

```jsx
<button onClick={(e) => console.log(e)}>Click Me</button>
```

### 7. Lists & Keys

Always provide a unique `key` when rendering lists to help React identify items.

```jsx
const list = items.map((item) => <li key={item.id}>{item.text}</li>);
```

---

## Intermediate Level

### 1. Forms

**Controlled Components**

- Form data is handled by the component's state.
- **Single Source of Truth**.

```jsx
const [value, setValue] = useState("");
<input value={value} onChange={(e) => setValue(e.target.value)} />;
```

**Uncontrolled Components**

- Form data is handled by the DOM itself.
- Accessed via **Refs**.

### 2. Component Lifecycle (Hooks Equivalent)

React components go through three main phases: Mounting, Updating, and Unmounting.

```mermaid
gantt
    title React Lifecycle (useEffect)
    dateFormat  s
    axisFormat %s

    section Mount
    Render          :a1, 0, 1
    useEffect []    :a2, 1, 2

    section Update
    Render (State Change) :b1, 3, 4
    useEffect [dep] :b2, 4, 5

    section Unmount
    Cleanup Function :c1, 6, 7
```

- **Mounting**: `useEffect(() => { ... }, [])`
- **Updating**: `useEffect(() => { ... }, [dependency])`
- **Unmounting**: `useEffect(() => { return () => { cleanup } }, [])`

### 3. Context API

Solves **Prop Drilling** (passing data through many layers of components).

**Workflow**:

1. **Create Context**: `const MyContext = createContext()`
2. **Provider**: ` <MyContext.Provider value={data}> ... </MyContext.Provider>`
3. **Consumer (useContext)**: `const data = useContext(MyContext)`

```mermaid
graph TD
    A["App Component (Provider)"] -->|Provides Theme| B[Toolbar]
    B -->|Passes Nothing| C[ThemedButton]
    C -->|Consumes Theme| D[Button Styling]

    style A fill:#f9f,stroke:#333
    style C fill:#ccf,stroke:#333
```

### 4. Refs (useRef)

- Access DOM nodes directly.
- Persist values between renders **without causing re-renders**.

```jsx
const inputRef = useRef(null);
// Access: inputRef.current.focus();
```

### 5. Portals

Render children into a DOM node that exists outside the DOM hierarchy of the parent component.

- **Use Case**: Modals, Tooltips.

```jsx
ReactDOM.createPortal(<Child />, document.getElementById("modal-root"));
```

### 6. Error Boundaries

- Catch JavaScript errors anywhere in their child component tree.
- **Must use Class Components** (currently).
- Log errors and display a fallback UI.

### 7. Custom Hooks

Extract component logic into reusable functions.

- Must start with "use" (e.g., `useFetch`).

```jsx
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  // ... event listener logic
  return width;
}
```

---

## Advanced Level

### 1. Performance Optimization

**React.memo**

- Prevents functional components from re-rendering if props haven't changed.
- **HOC** (Higher Order Component).

**useCallback & useMemo**

- **useMemo**: Caches the **result** of a calculation.
- **useCallback**: Caches the **function definition** itself.
- **Goal**: Prevent expensive recalculations and referential equality issues.

**Code Splitting (Lazy Loading)**
Load components only when needed to reduce initial bundle size.

```jsx
const OtherComponent = React.lazy(() => import("./OtherComponent"));

<Suspense fallback={<div>Loading...</div>}>
  <OtherComponent />
</Suspense>;
```

### 2. High-Order Components (HOCs) & Render Props

Patterns for reusing component logic (largely replaced by Hooks but good to know).

- **HOC**: A function that takes a component and returns a new component.
- **Render Props**: A component with a prop whose value is a function that returns a React element.

### 3. React Internals: The Fiber Architecture

React's reconciliation engine (Fiber) enables features like **Concurrent Mode**.

- Breaks rendering work into units (Fibers).
- Can pause, abort, or prioritize work.

```mermaid
graph TD
    Root[Fiber Root]
    Root -->|Link| Current[Current Fiber Tree]
    Root -->|Link| WorkInProgress["WorkInProgress Tree<br/>(Updates happen here)"]

    Current -.->|Clone| WorkInProgress
    WorkInProgress -->|Commit| Current
```

### 4. The Reconciliation Algorithm (Diffing)

React needs to determine how to update the UI efficiently. The generic algorithms for tree transformation are O(n^3), which is too slow. React implements a heuristic O(n) algorithm based on two assumptions:

1. **Different Component Types**: If the root elements of two trees have different types, React will tear down the old tree and build the new tree from scratch.

   - `<div>` -> `<span>`: Full Rebuild.
   - `<ComponentA>` -> `<ComponentB>`: Full Rebuild.

2. **Keys**: The developer can hint at which child elements may be stable across different renders with a `key` prop.

**Diffing Process**:

- **Same Type**: React looks at the attributes of both, keeps the underlying DOM node, and only updates the changed attributes.
- **Recursion on Children**: React recurses on the children. Without keys, inserting an item at the top of a list is expensive (mutates every child). With keys, React matches the original sub-tree to the new one.

```mermaid
graph TD
    Old([Old V-DOM])
    New([New V-DOM])

    Old -->|Compare Root| New
    New -- Different Type --> Rebuild[Full Rebuild]
    New -- Same Type --> Update[Update Attributes]
    Update --> Recurse[Recurse on Children]
    Recurse -- Keys Match --> Move[Move Node]
    Recurse -- Keys Mismatch --> Recreate[Recreate Node]
```

### 5. State Management Patterns

**Redux / Zustand (External Store)**

- Global state accessible anywhere.
- **Flux Architecture**: Action -> Dispatcher -> Store -> View.

**useReducer (Built-in)**

- Complex state logic within a component.
- Similar to Redux reducer pattern.

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

### 6. Server Components (RSC)

- Render components **on the server** and send HTML to the client.
- **Zero Bundle Size**: Server-only dependencies don't bloat the client bundle.
- Directly access backend resources (DB, Files).
- **Client Components**: Interactive parts ().

### 7. Testing

**Tools**:

- **Jest**: Test runner and assertion library.
- **React Testing Library (RTL)**: Testing components from a user's perspective.

```jsx
test("renders learn react link", () => {
  render(<App />);
  const linkElement = screen.getByText(/learn react/i);
  expect(linkElement).toBeInTheDocument();
});
```

---

**Summary Infographic: The React Developer Path**

```mermaid
journey
    title React Learning Curve
    section Beginner
      JSX Mechanics: 5: Me
      Props & State: 5: Me
      Basic Hooks: 4: Me
    section Intermediate
      Effect Dependencies: 3: Me
      Context API: 4: Me
      Custom Hooks: 4: Me
    section Advanced
      Performance Tuning: 2: Me
      Concurrent Mode: 1: Me
      Server Components: 2: Me
```
