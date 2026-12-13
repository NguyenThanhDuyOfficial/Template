| Category      | Tool        | Reason                                                                                                                                           |
| ------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Package       | Pnpm        | Extremely fast installation and disk-space efficient (uses hard links to avoid duplicating files). Excellent for monorepos.                      |
| Monoreppo     | Turborepo   | Powerful build caching (only rebuilds what changed) and extremely lightweight configuration (just one JSON file). Best-in-class Next.js support. |
| Lint - Format | Biome       | Written in Rust, it is 10-100x faster than ESLint/Prettier. Replaces both tools (Lint + Format) in one single binary with zero-config.           |
| Lin-staged    | Lint-staged | Runs Lint/Format only on staged files (files you are about to commit). Saves significant time during the commit process.                         |
| Git Commit    | Commitlint  | Enforces Conventional Commits. This enables automatic CHANGELOG generation and makes it easy to trace which commit caused a bug.                 |
| Git Hooks     | Lefthook    | Written in Go, it runs hooks in parallel at blazing speed. Works on Windows/Mac/Linux without requiring Node.js.                                 |
