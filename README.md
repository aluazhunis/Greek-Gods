# Olympus: a guide to the twelve Greek gods (React)

**Pages:** Home, Pantheon (search and filter), God detail (live Wikipedia data), Family tree, Patron quiz (protected), Profile (protected), Login, Register, 404.

**Run:** `npm install` then `npm start`. Every source file uses the `.js` extension (JSX inside).

## Assessment criteria: where each one is covered
| # | Criterion | Where |
|---|-----------|-------|
| 1 | Structure & organization | `components/ pages/ context/ hooks/ services/ utils/ data/ styles/`; shared logic in `utils/validators.js` and `services/` |
| 2 | Components & JSX | reusable `GodCard`, `FormField`, `Loader`, `Layout`, `Navbar`; 9 page components |
| 3 | Props, state, events | props with PropTypes (`GodCard`, `FormField`, `Loader`); state in `Pantheon`, `Quiz`, forms; `onChange`, `onSubmit`, `onClick` handlers |
| 4 | Lists & conditional rendering | god grid, domain chips, family tree, saved gods; empty, loading, error and logged-in/out views |
| 5 | Forms & validation | `Login`, `Register` (email format, length, number, matching passwords), `Quiz` (answer required); accessible error messages |
| 6 | useEffect | document titles; `useFetch` (aborts requests on cleanup); `useDebounce` (clears timer); `useLocalStorage` (syncs on change) |
| 7 | REST API & async | `services/wikiApi.js` calls the Wikipedia REST API with `fetch`, `async/await`, `AbortController`, status checks, loading/error/retry; auth also uses async calls |
| 8 | Routing & navigation | `Layout` parent route with `<Outlet />`, index route, `:id` params, nested protected routes, `NavLink`, `Navigate`, `useLocation` state, 404 |
| 9 | Context, hooks, state | `AuthContext`, `FavoritesContext`; custom hooks `useFetch`, `useLocalStorage`, `useDebounce`; context values memoised |
| 10 | Auth & protected routes | register/login/logout, hashed passwords (SHA-256), session persistence; `ProtectedRoute` guards `/quiz` and `/profile` and returns you to the page you wanted |
| 11 | Responsive & UI | CSS grid, mobile menu, fluid type, focus styles, skip link, reduced-motion support |
| 12 | Errors & optimization | `ErrorBoundary`, API error states with retry, `React.lazy` + `Suspense`, `React.memo` + stable `useCallback`, `useMemo`, debounced search |
| 13 | Deployment & presentation | steps below |

Auth is a front-end demo (accounts in localStorage). A real backend would replace `AuthContext`.

## Deploy
- **Netlify:** `npm run build`, then drag the `build/` folder onto netlify.com/drop. `public/_redirects` makes page refreshes work.
- **Vercel:** import the repo with the "Create React App" preset. `vercel.json` handles routing.

## Presentation checklist
1. Show the live link.
2. Register, then try `/profile` while signed out to demonstrate the protected route redirect.
3. Search and filter the Pantheon, save gods, open a god page (live API data).
4. Turn off the internet and reload a god page to show the error state and retry button.
5. Walk through the table above and open one file per criterion.