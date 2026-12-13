# 05-notehub

Advanced Front-End Engineering with React, module 4: mutations with React Query.

- `App`: notes query by search and page, debounced search with
  `useDebouncedCallback`, modal state
- `NoteList`: notes with a Delete button (`useMutation` + cache invalidation)
- `NoteForm`: Formik form with Yup validation, creates a note
- `Modal`: portal modal, closes on backdrop click and Escape
- `Pagination`: `ReactPaginate`, shown when there is more than one page
- `SearchBox`: search input
- `Loader`, `ErrorMessage`, `EmptyMessage`: request statuses
- `src/services/noteService.ts`: `fetchNotes`, `createNote`, `deleteNote`
- `src/types/note.ts`: `Note`, `NoteTag`, `NewNote`

Copy `.env.example` to `.env` and set `VITE_NOTEHUB_TOKEN` to your NoteHub token
(get it in the API docs: https://notehub-public.goit.study/api/docs), then run
`npm install` and `npm run dev`.
