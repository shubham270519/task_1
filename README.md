# TaskFlow — Part 1: The Static Board

A clean, minimalist, and responsive task management application built with **React 18**, **Vite**, and **strict TypeScript**. TaskFlow helps you organize your day with fast task creation, inline editing, status filtering, and automatic browser LocalStorage persistence.

> *"Organize your day, one task at a time."*

---

## Features

- **Add Tasks**: Create new tasks via the input form or by pressing `Enter`. Prevents empty or whitespace-only entries with clear inline validation.
- **Complete & Reopen**: Toggle task completion with an accessible checkbox; completed tasks show a line-through style and update the open task counter and progress bar immediately.
- **Inline Title Editing**: Click or double-click any task title (or click the edit icon) to edit it inline. Press `Enter` to save, `Escape` to cancel, and empty titles are rejected.
- **Delete Tasks**: Remove tasks from the board with immediate UI and count updates.
- **Filter Tabs**: Switch seamlessly between **All**, **Active**, and **Done** views with live badge counts for each filter — without mutating the underlying task list.
- **LocalStorage Persistence**: Custom generic `useLocalStorage<T>` hook loads saved tasks on startup, persists every change automatically, safely recovers from corrupted or missing data, and syncs across browser tabs.
- **Helpful Empty States**: Context-aware empty messages for brand-new boards, empty active views, and empty completed views.
- **Responsive & Accessible UI**: Centered `850px` dashboard layout that adapts across desktop, tablet, and mobile screens, with semantic HTML, ARIA attributes, and visible keyboard focus states.

---

## Tech Stack

- **React 18** (pinned to `18.3.1`)
- **TypeScript** (strict mode enabled)
- **Vite** (dev server & production bundler)
- **Lucide React** (crisp SVG icons)
- **HTML5 & CSS3** (CSS custom properties, flexbox/grid responsive layout)
- **Browser LocalStorage** (custom `useLocalStorage<T>` hook, no external persistence library)

---

## Project Structure

```text
taskflow/
│
├── public/
│   └── favicon.svg
│
├── src/
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── TaskBoard.tsx
│   │   ├── TaskList.tsx
│   │   ├── TaskCard.tsx
│   │   ├── AddTaskForm.tsx
│   │   └── FilterTabs.tsx
│   │
│   ├── hooks/
│   │   └── useLocalStorage.ts
│   │
│   ├── types/
│   │   └── task.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** 18 or higher
- **npm** 9 or higher

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/taskflow.git
cd taskflow

# Install dependencies
npm install
```

### Development

Start the Vite development server:

```bash
npm run dev
```

Open the URL printed in your terminal (typically `http://localhost:5173`).

### Type Checking & Production Build

```bash
# Run strict TypeScript type checks
npm run typecheck

# Build for production
npm run build

# Preview the production build locally
npm run preview
```

---

## Screenshots

### Desktop View
![TaskFlow Desktop View](docs/screenshot-desktop.png)

### Empty State
![TaskFlow Empty State](docs/screenshot-empty.png)

### Mobile View
![TaskFlow Mobile View](docs/screenshot-mobile.png)

---

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
