# Project memory

## Product intent & audience

- Vite + React app imported from GitHub repo `hic7am9/33`; user wants it editable directly at workspace root.
- Appears to be an Arabic-language property/booking management dashboard with pages: dashboard, reservations, apartments, team, reports, and more, plus Supabase integration (`supabase` settings folder).

## Brand personality & voice

- Not yet observed beyond app content being in Arabic.

## Visual design & UX direction

- Admin/dashboard-style UI with multiple feature pages (uses Tailwind + lucide-react per template defaults).
- Supabase used as backend; check `supabase` config when touching data features.

## Decisions, constraints & rationale

- Project was downloaded as a ZIP from GitHub (git is blocked in this environment), extracted to workspace root, deps installed, and a production build ran successfully — the app builds cleanly as of import.
- Preserve existing structure and Supabase wiring when making edits.

## Open questions & assumptions

- Assumed pages listed reflect repo structure; exact feature set still to be confirmed as user requests edits.
- No explicit design direction from user yet; wait for specific modification requests before restyling.