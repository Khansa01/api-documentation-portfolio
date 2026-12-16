# Original Documentation Snapshot — `go-crud`

**Source repository:** [binh234/go-project](https://github.com/binh234/go-project)
**Relevant files:** root `README.md`, `go-crud/` directory
**Snapshot date:** December 2026
**Status:** No dedicated `README.md` exists inside the `go-crud/` directory.

---

## What documentation actually exists

The `go-project` repository is a monorepo of 18 small Go learning projects.
Its **root** `README.md` is only an index: one line per sub-project, linking
to each folder with a short description. The line for this project simply
notes that it builds a CRUD API using gorilla mux — nothing more.

That one line is the _entire_ documentation footprint for `go-crud`
anywhere in the repository. Inside the `go-crud/` folder itself there is:

| File      | Purpose                                                  |
| --------- | -------------------------------------------------------- |
| `main.go` | Entire application: routes, handlers, and in-memory data |
| `go.mod`  | Module definition (`module crud`, Go 1.18)               |
| `go.sum`  | Dependency checksums (`gorilla/mux v1.8.0`)              |

No `README.md`, no `.env.example`, no code comments explaining intent, and
no usage instructions exist at the directory level.

## What is missing

Beyond the one-line mention in the root index, a visitor has to read the
raw Go source and reverse-engineer everything else on their own:

- **What the project actually does** — the root README names the library used (gorilla mux) but not what the API manages, what resource it exposes, or who it's for.
- **How to install and run it** — no `go run` / `go build` instructions, and no Go version requirement beyond what's implied by `go.mod`.
- **What port it listens on** — only discoverable by reading the `fmt.Println` and `ListenAndServe` calls inside `main()`.
- **What endpoints exist** — the five routes (`GET /movies`, `GET /movies/{id}`, `POST /movies`, `PUT /movies/{id}`, `DELETE /movies/{id}`) are only visible by reading the `mux.NewRouter()` block.
- **Request/response shapes** — the `Movie` and `Director` JSON structures have to be inferred from struct tags in the code.
- **Storage behavior** — nothing indicates that data is held in an in-memory slice and is lost on every restart.
- **Known limitations** — e.g. IDs generated with `rand.Intn` are not guaranteed to be unique or stable; there's no validation, no persistence, and no tests.

## Why this matters

The repository's own stated purpose is to help people learn Go backend
basics through small pet projects. For `go-crud`, the only "documentation"
a learner gets before opening `main.go` is a single list-item sentence.
Everything needed to actually run or call the API has to be reverse-engineered
from source. This is the baseline that `improved-documentation.md` addresses.
