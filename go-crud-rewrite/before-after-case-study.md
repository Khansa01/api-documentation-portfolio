# Case Study: Documenting an Undocumented Go CRUD API

**Project analyzed:** [`go-crud`](https://github.com/binh234/go-project/tree/main/go-crud),
part of the `binh234/go-project` monorepo
**Type of work:** Independent documentation exercise (not affiliated with
the original author)
**Deliverables:** `original-readme-snapshot.md`, `improved-documentation.md`

## 1. Objective

To demonstrate technical writing skills by taking a real, undocumented Go
codebase and producing documentation a first-time user could actually
follow — without needing to read the source code first.

## 2. Starting Point

The `go-crud` directory ships with no `README.md` of its own. The only
mention of it anywhere in the repository is a single line in the **root**
`README.md`, which lists it as one of 18 sub-projects with a short
description: that it builds a CRUD API using gorilla mux. No setup steps,
endpoints, or usage details exist beyond that one sentence. Full findings
are recorded in `original-readme-snapshot.md`.

## 3. Method

1. **Read the source code** (`main.go`) to reconstruct the application's
   actual behavior: routes, data model, storage mechanism, and startup
   process.
2. **Identified the target reader**: a beginner-to-intermediate Go
   developer cloning the repo to learn basic CRUD/REST patterns — the
   stated goal of the parent monorepo.
3. **Mapped gaps** between what the code does and what a reader would need
   to know to run and use it without reading every line.
4. **Drafted the README** structure around the reader's likely sequence of
   questions: _What is this? → How do I run it? → What can I call? → What
   should I watch out for?_
5. **Verified every example** (endpoints, JSON shapes, `curl` commands)
   against the actual handler logic in `main.go`, rather than guessing.

## 4. Gaps Identified (Before → After)

| Gap                         | Before                                                   | After                                         |
| --------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| Project purpose             | Not stated anywhere beyond a one-line index entry        | One-line description + feature list           |
| Setup instructions          | None                                                     | Step-by-step clone → `go mod tidy` → `go run` |
| Port / base URL             | Buried in `fmt.Println` call                             | Stated explicitly                             |
| Endpoint list               | Inferable only from `mux` router code                    | Full table with method + path                 |
| Request/response examples   | None                                                     | `curl` examples + JSON for every endpoint     |
| Data model                  | Inferable from struct tags                               | Explicit JSON schema                          |
| Known limitations           | Undocumented (e.g. no real 404 handling, non-unique IDs) | Explicit "Limitations" section                |
| Next steps for contributors | None                                                     | "Possible Improvements" section               |

## 5. Key Writing Decisions

- **Documented actual behavior, not idealized behavior.** For example, the
  original code returns `200 OK` with an empty body for a missing movie ID
  instead of a `404`. Rather than omitting or glossing over this, it's
  called out explicitly in both the API reference and the Limitations
  section — accurate docs are more useful than aspirational ones.
- **Examples over descriptions.** Each endpoint includes a ready-to-run
  `curl` command and a realistic JSON response, so a reader can validate
  the API without first reading the handler code.
- **A dedicated Limitations section.** Since this is explicitly a learning
  project, flagging what _not_ to rely on (persistence, validation, ID
  uniqueness) is more valuable to the target reader than pretending the
  service is production-ready.
- **Verified claims through testing, not just code reading.** For
  example, the claim that missing IDs return an empty `200 OK` rather
  than a `404` wasn't just inferred from the code — it was confirmed by
  actually running the server and sending a request to a non-existent ID.

## 6. Outcome

The rewritten documentation reduces the time-to-first-successful-request
for a new reader from "read and trace the entire `main.go`" to "read one
table and copy one `curl` command." It also surfaces behavioral edge cases
(missing-ID handling, non-persistent storage) that the original code never
communicated to its users at all.
