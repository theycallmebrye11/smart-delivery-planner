# Smart Delivery Route Planner

A single-page web application that visually demonstrates fundamental **Data Structures and Algorithms (DSA)** concepts through an interactive delivery route optimization dashboard. Built with vanilla JavaScript, HTML, and Tailwind CSS — no frameworks, no external state management, and no backend.

> **Live demo:** [theycallmebrye11.github.io/smart-delivery-planner](https://theycallmebrye11.github.io/smart-delivery-planner/) — or open `index.html` directly in any browser. No server or build step required.

---

## Features

| Feature | What it demonstrates |
|---|---|
| **Warehouse Panel** | Stores packages in insertion order (unsorted) |
| **Delivery Truck Panel** | Displays packages after sorting, loaded into a FIFO Queue |
| **Optimize Route** | Runs **Quick Sort** — Express first, then by distance ascending |
| **Deliver Next** | Dequeues from a **Queue (FIFO)** with fly-away animation |
| **Find Package** | Runs **Binary Search** (O(log n)) with step-by-step probe visualization |
| **DSA Insights Panel** | Live logs of algorithm steps, comparison counts, and time complexity |

---

## Data Structures & Algorithms Implemented

### 1. Package Class
Custom `Package` class with properties: `id`, `address`, `distance`, `priority` (Express / Standard).

### 2. Queue (FIFO)
A manually implemented Queue with `enqueue`, `dequeue`, `peek`, and `isEmpty` — no built-in array methods used for core logic.

### 3. Quick Sort (Custom Comparator)
- **Priority groups first:** Express packages always appear before Standard.
- **Within each group:** Packages are sorted by distance (closest to farthest).
- Tracks total comparison count and logs it to the Insights panel.
- Written entirely from scratch — no use of `Array.prototype.sort()`.

### 4. Binary Search
- Requires a copy of the package list sorted by ID (via manual Insertion Sort).
- Runs in **O(log n)** time with each `low`/`mid`/`high` comparison logged and visualized.
- Displays the number of comparisons required to find (or fail to find) a package.

### 5. Insertion Sort
Used internally to pre-sort packages by ID for Binary Search — also hand-written.

---

## UI Preview

```
┌─────────────────────────────────────────────────────────┐
│  Header — Smart Delivery Route Planner    [🌙 Theme]    │
├─────────────────────────────────────────────────────────┤
│  Add Package Form  —  ID | Address | Distance | Priority│
│  [Add Package]  [Clear All]  [Load Examples]            │
├──────────────┬──────────────────────┬───────────────────┤
│              │                      │                   │
│  Warehouse   │  [Optimize Route]    │  Delivery Truck   │
│  (Unsorted)  │  [Deliver Next]      │  (Optimized Queue)│
│              │  ──────────────      │                   │
│  #7  Elm St  │  Find Package by ID  │  1. #3  Willow    │
│  #33 Cedar   │  [ 15 ] [Find]       │  2. #7  Maple     │
│  #56 Walnut  │                      │  3. #15 Pine      │
│              │                      │                   │
├──────────────┴──────────────────────┴───────────────────┤
│  DSA Insights                                            │
│  [14:32:01] ◆ Quick Sort completed in 42 comparisons.    │
│  [14:32:05] ✓ Binary Search found #15 in 3 comparisons.  │
└─────────────────────────────────────────────────────────┘
```

---

## How to Use

1. **Add packages manually** using the form, or click **Load Examples** for instant test data.
2. Click **Optimize Route** to run Quick Sort — packages move to the Delivery Truck in optimized order.
3. Click **Deliver Next** to dequeue and animate the delivery.
4. Use **Find Package** to search by ID — observe the Binary Search probe values and comparison count.
5. All algorithm activity is logged in the **DSA Insights** panel at the bottom.

---

## Why This Project Stands Out

- **No built-in `.sort()` or `.find()`** — Every algorithm is implemented from raw JavaScript logic, proving understanding at the implementation level.
- **Algorithm transparency** — Comparison counts, step logs, and probe values are displayed live, not hidden behind abstractions.
- **Clean, modern UI** — Dark/light theme, responsive layout, smooth animations — shows attention to developer UX.
- **Self-contained** — A single HTML file with embedded CSS and JS. Zero dependencies (Tailwind loaded via CDN). Runs anywhere.

---

## Tech Stack

- **HTML5** — Semantic structure
- **Tailwind CSS** (CDN) — Utility-first styling with dark mode
- **Vanilla JavaScript (ES6+)** — All logic, state, and rendering
- No frameworks, no bundlers, no backend

---

## Author

Built as a portfolio piece demonstrating frontend engineering combined with fundamental computer science knowledge.
