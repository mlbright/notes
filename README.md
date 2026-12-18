# Notes

A self-hosted note-taking application inspired by Google Keep, with a JSON API
and an MCP server for AI agents. It is one small Rust program with a SQLite
database.

**The app continues in [notes-rs](https://github.com/mlbright/notes-rs)**,
which took this repository's deployment, glossary and design decisions when it
was forked from it
([ADR 0006](https://github.com/mlbright/notes-rs/blob/main/docs/adr/0006-notes-rs-is-forked-from-notes-and-carries-its-deployment.md)).
The copies here stay as they were at the fork: deploy and change the app from
notes-rs. The Rails app is at the tag
[`rails-final`](https://github.com/mlbright/notes/tree/rails-final), for anyone
who wants it.

## Features

- **Markdown** — Notes are written and stored as Markdown, with checklists that
  can be ticked in place
- **Organization** — Pin, archive, and tag notes with colored labels
- **Full-text search** — SQLite FTS5-powered search across titles and bodies
- **Retrieval for agents** — `GET /api/v1/passages` (and the MCP tool
  `retrieve_passages`) returns the note excerpts most relevant to a query,
  matched by meaning as well as wording, for grounding AI answers. Embeddings
  come from a small local model; nothing leaves the server
- **Version history** — Automatic snapshots on every save; view diffs and
  restore previous versions
- **Sharing** — Share notes read-write with other users; revocable by the owner
- **Attachments** — Upload files, images, and videos (stored on local disk, up
  to 25 MB each)
- **Soft delete** — Trashed notes are permanently deleted after 30 days
- **Export** — Download individual notes or bulk-export as Markdown files
- **REST API** — Complete JSON API at `/api/v1/` with token-based auth,
  pagination, rate limiting, and documentation at `/api/docs`
- **Admin panel** — User management and platform settings for administrators
- **Responsive design** — Card-based layout that works on desktop and phones

## Project Structure

```text
notes/
├── AGENTS.md           # Architecture and design specification
├── CONTEXT.md          # Glossary of domain terms
├── Makefile            # Deployment and operation (`make` lists the targets)
├── deploy/             # Build-and-install script, systemd units, S3 backup
├── docs/adr/           # Architecture decision records
├── mcp/                # MCP server exposing the Notes API (TypeScript)
└── scripts/            # Helper scripts
```

On the production machine the same directory also holds, outside git, the
database and attachments (`storage/`), the secrets (`.env`,
`deploy/backup.env`) and the installed program (`port/`).

## Deployment

```bash
make ship HOST=myserver     # on the build machine: build, install, restart
make status                 # on the production machine
make logs
```

See [deploy/DEPLOYMENT.md](deploy/DEPLOYMENT.md) for the full runbook: secrets,
backups, restoring, and moving to another machine.

## API

The REST API is available at `/api/v1/`. Documentation is served at `/api/docs`.

### Authentication

```bash
# Obtain a token
curl -X POST https://notes.example.com/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "secret"}'

# Use the token
curl https://notes.example.com/api/v1/notes \
  -H "Authorization: Bearer <token>"
```

### Retrieval

```bash
# The passages most relevant to a query, best first
curl "https://notes.example.com/api/v1/passages?q=when+does+the+car+insurance+renew" \
  -H "Authorization: Bearer <token>"
```

Optional filters: `tag`, `archived` (`include`, `exclude` or `only`),
`updated_after` / `updated_before` (ISO 8601) and `limit` (default 8, max 50).
Notes are cut into Passages when saved and embedded in the background by a
local model (`bge-small-en-v1.5`). Until a note is embedded it matches by
wording only. See
[ADR 0003](docs/adr/0003-retrieval-embeds-locally-and-ranks-by-exact-scan.md).

### Rate Limiting

API requests are rate-limited to **3000 requests per 5 minutes** per IP address
and per API token. Exceeding the limit returns HTTP 429 with a `Retry-After`
header.

## Development

The shell scripts are linted with ShellCheck and formatted with
[shfmt](https://github.com/mvdan/sh):

```bash
make lint     # shellcheck, then fail if any script is not shfmt-formatted
make format   # rewrite the scripts in place with shfmt
```

The style (2-space indent, indented `case` arms) lives in `.editorconfig`, so
editors that run shfmt format the same way.

## History

The app was written in Ruby on Rails until 2026. The tag `rails-final` is the
last commit with the Rails app (`web/`). The Memos import CLI is at `d86b86c`
(`import-memos/`).

## License

Private — all rights reserved.
