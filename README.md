# BookshelfGenius

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?logo=vite&logoColor=white)
![Chakra UI](https://img.shields.io/badge/Chakra_UI-2.x-319795?logo=chakraui&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

A full-featured **library management frontend** built with React, TypeScript, and Chakra UI. Browse books, filter by genre and author, borrow and return titles, leave comments, and manage user accounts — all in a clean, responsive interface.

> **Backend:** Pairs with [library-java](https://github.com/salamon30/library-java) — a Spring Boot REST API.

---

## Features

| Feature | Description |
|---|---|
| **Book catalogue** | Browse all available books with cover images and metadata |
| **Search** | Real-time search by title or author |
| **Genre & author filters** | Sidebar filter panel — select a genre or author to narrow results |
| **Borrow / Return** | Borrow available books and return them when done |
| **Book detail page** | Full book info + user comments |
| **Comment system** | Add comments to any book |
| **User page** | View borrowed books and account details |
| **Sign-up** | New user registration |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript |
| Build tool | Vite |
| UI library | Chakra UI |
| Routing | React Router v6 |
| State | React hooks (`useState`, `useEffect`) |
| Data fetching | Custom hooks (`useBooks`, `useGenres`, `useAuthors`) |

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/salamon30/bookShelfGenious.git
cd bookShelfGenious/BookshelfGenius-feature-borrowed-books

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
# → http://localhost:5173
```

> Make sure the [library-java](https://github.com/salamon30/library-java) backend is running on `http://localhost:8080` before starting the frontend.

---

## Project Structure

```
src/
├── App.tsx              # Root layout — NavBar, GenreList, AuthorList, BookGrid
├── components/
│   ├── NavBar.tsx       # Search bar + navigation
│   ├── BookGrid.tsx     # Responsive book card grid
│   ├── BookPage.tsx     # Book detail + comments
│   ├── GenreList.tsx    # Genre filter sidebar
│   ├── AuthorList.tsx   # Author filter sidebar
│   ├── SignUpPage.tsx   # User registration form
│   └── UserPage.tsx     # Borrowed books + account info
└── hooks/
    ├── useBooks.ts      # Fetch and manage book state
    ├── useGenres.ts     # Genre data
    └── useAuthors.ts    # Author data
```

---

## Author

**Recep Uzun** — AI Master's Student @ Deggendorf Institute of Technology

[![LinkedIn](https://img.shields.io/badge/LinkedIn-recep--ulas--uzun-0077b5?logo=linkedin)](https://www.linkedin.com/in/recep-ulas-uzun/)
[![GitHub](https://img.shields.io/badge/GitHub-salamon30-181717?logo=github)](https://github.com/salamon30)
