# Step 00 notes: Are You Ready? Readiness Check

Route: On my own
Hours: in class 0 · at home 1 · total 1

## Tool versions

| Tool | Version | Requirement | Status |
| --- | --- | --- | --- |
| `node` | `v24.12.0` | `24.22.1` or later (Node 24 LTS) | Needs upgrade (`v24.12.0` < `24.22.1`) |
| `npm` | `11.7.0` | Any current version | OK |
| `git` | `git version 2.51.0.windows.1` | Installed | OK |
| `npx cf` | `1.4.0` | `cf` 1.0+ | OK |

### Skill self-tests (Windows)

- `skills/work-checker/scripts/check.py selftest`: Failed on Windows with `UnicodeDecodeError` in subprocess reader (`TypeError: unsupported operand type(s) for +: 'NoneType' and 'str'`).
- `skills/practice-questions/scripts/practice.py selftest`: Failed on Windows with `FileNotFoundError` for `step-24-timed-practice/work/mock-c/my-answers.md` in the temp directory.

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | In progress (fork `Letsgo-Umair/learn-mcp` cloned; commit, tag `step-00-done`, and push in GitHub Desktop pending) | — |
| 2. The terminal | Needs Node.js upgrade to `>= 24.22.1` (terminal commands & `npx cf` verified) | — |
| 3. Reading TypeScript | Passed (Zod `safeParse` rejects `2.5` for `.int()`, `await` waits for `fetch` promise, `!res.ok` returns `Stock service answered 404`) | — |
| 4. HTTP, JSON and APIs | Passed (`curl.exe -i https://api.github.com/repos/panaversity/learn-mcp` returned `HTTP/1.1 200 OK`, `content-type: application/json; charset=utf-8`, `"default_branch": "main"`; missing repo returns `404`) | — |
| 5. SQL basics | Passed (`WHERE o.total > 100` filters before `GROUP BY`, returning `Karachi Foods \| 500`; `orders.customer_id` is a foreign key to `customers.id`) | — |
| 6. Keeping secrets safe | Passed (`.gitignore` ignores `.dev.vars` and `.dev.vars.*`; production secret set via `cf workers secrets update NEON_URL`; rotate leaked key first) | — |
| 7. Working with Claude in a Claude project | Passed (local `learn-mcp` folder and fork `Letsgo-Umair/learn-mcp` connected; agent does not commit or push) | — |

## Reflection

- What I learned: Verified my local environment (`node`, `npm`, `git`, `npx cf`), how `.gitignore` and `.dev.vars` protect secrets, and the human-in-the-loop GitHub Desktop workflow.
- What was hard, and how I got past it: `node` is currently `v24.12.0` (needs upgrade to `>= 24.22.1` for MCP Inspector) and the Python skill selftests hit Windows-specific path/encoding errors; documented both in `NOTES.md`.
- What I will learn next on my own: Upgrade Node.js to `>= 24.22.1` and build the minimal remote MCP server in Step 01.
