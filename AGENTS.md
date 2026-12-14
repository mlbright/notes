# A note taking and retrieval system

A self-hosted notes application: one Rust program serving web pages and a JSON
API from a SQLite database.

## Architecture

- The app's source is in the `notes-rust` repository (GitHub
  `mlbright/notes-rs`), usually checked out beside this one. This repository
  holds the deployment, the backup, the MCP server, the glossary and the
  decisions
- Single-instance deployment with role-based access (administrator + regular
  users)
- axum, rusqlite, Askama templates, Turbo and Stimulus; SQLite with FTS5 and
  sqlite-vec
- Attachments stored on local disk
- It replaced a Rails app and keeps that app's database formats (ADRs 0004 and
  0005; tag `rails-final`)

## Data model

- **User**: name, email, role (admin/user), session timeout (default 7
  days), preferences
- **Note**: title (optional), body (markdown), pinned, archived, trashed,
  trashed_at, max_size (default 32K), timestamps
- **Tag**: name, color; notes have many tags through a join table
- **NoteVersion**: snapshot of note body + metadata, created on each save
- **Share**: note_id, user_id, permission (read-write); owner can revoke
- **Attachment**: file/image/video on local disk, belongs to a note
- **Passage**: an excerpt of a note's current content with its Heading Trail,
  recut whenever the note's title or body changes, plus its embedding (see
  CONTEXT.md)

## Authentication & authorization

- Email and password sign-in; new accounts are added by the operator (Google
  sign-in was retired; see ADR 0004)
- Session-based auth for the web app; token-based auth (with refresh) for API
  clients
- Admin role can manage users and see platform-level settings
- Users can only access their own notes plus notes explicitly shared with them
- Adjustable session timeout defaulting to 7 days with sliding expiration

## Features

### Notes

- Notes are private by default
- Notes can be shared read-write with other users; sharing is revocable
- Notes can be pinned and archived
- Notes can be copied and merged
- Soft-delete: notes go to trash first, permanently deleted after 30 days
- Display created and updated timestamps
- Version history: a snapshot is saved on each edit; users can view diffs and
  restore previous versions
- Adjustable maximum note size with a 32K character default

### Editor

- Click to open a note, edit button (or double-click on desktop) to enter edit
  mode

### Attachments

- File, image, and video attachments on notes
- Stored on local disk
- Per-file size limit of 25 MB

### Search & organization

- Full-text search across note titles and bodies (SQLite FTS5)
- Tag notes with user-defined labels for organization
- Filter notes by tag, pinned/archived/trashed status, and date range

### Retrieval

- Agents retrieve the Passages most relevant to a query
  (`GET /api/v1/passages`, MCP tool `retrieve_passages`): hybrid FTS5 keyword
  and semantic ranking, merged by reciprocal rank fusion
- Covers notes the user owns or that are shared with them, archived included,
  never trashed; access is checked on every query
- Embeddings come from a local model (`bge-small-en-v1.5`, int8) run in-process
  with ONNX Runtime and ranked with sqlite-vec's `vec_distance_cosine()` (see
  ADR 0003)
- Notes are embedded in the background, never in a request; queries are embedded
  inline

### Export

- Export a single note as a markdown file
- Bulk-export all notes (or a filtered set) as a directory of markdown files

### API

- Complete RESTful JSON API covering all application features (notes CRUD, tags,
  sharing, attachments, search, export)
- Token-based authentication
- Versioned endpoints (e.g., /api/v1/) to allow non-breaking evolution
- Pagination, filtering, and sorting on collection endpoints
- Consistent error responses with standard HTTP status codes
- Rate limiting to protect against abuse
- API documentation is a hand-written page at /api/docs, updated with the API
  (no OpenAPI specification is generated)

## Development

- Changes to the app are made, tested and reviewed in `notes-rust`; its
  AGENTS.md has the rules
- Shell scripts pass `make lint` (ShellCheck and shfmt); Markdown follows
  markdownlint, wrapped at 80 columns
- Write clear, descriptive commit messages; keep commits focused on a single
  change
- Both repositories are public: never commit real notes, secrets, host names or
  addresses
- Use the terms in CONTEXT.md. Record decisions that are hard to reverse in
  `docs/adr/`

## Deployment

- Production is one ARM machine running from a checkout of this repository in
  the operator's home directory; all Production State (database, attachments,
  secrets) lives inside it, gitignored, and moves with it
- `make ship HOST=...` on the build machine cross-compiles `notes-rust`,
  installs it in `port/` there and restarts the service. Nothing is built on the
  production machine
- systemd units (the app and the S3 backup timer) are generated from templates
  in `deploy/` and are the only artifacts outside the checkout; the app runs as
  the operator's user
- Caddy runs on the same machine as reverse proxy with automatic TLS; the app
  listens on loopback only
- Backups: a systemd timer incrementally syncs the whole checkout (minus
  Ephemeral Files, with a SQLite snapshot in place of the live database) to a
  versioned S3 mirror every hour; `deploy/restore-s3.sh` restores it (see
  ADR 0002). Only the production machine may run it
- See `deploy/DEPLOYMENT.md`

## Aesthetics

- Simplicity is the primary design principle
- Take inspiration from Google Keep: card-based layout, minimal chrome, fast
  interactions
- Responsive design that works well on phones
