# Contributing

The full rules are in the [development workflow](docs/dev-workflow.md). In short:

1. **Pick a task.** Every change belongs to an [issue](https://github.com/raghavkhandelwal11/Siliconia/issues) here.
2. **Branch** from `main` in the repository you change: `feat/…`, `fix/…`, `chore/…` or `docs/…`. Never push to `main`.
3. **API first.** If an endpoint changes, edit `api/openapi.yaml` in the backend, then run `npm run api:sync` in the web app.
4. **Keep modules apart.** A backend module uses its own queries and calls other modules for the rest
   (`internal/architecture` checks this). In the web app, `lib/` never imports a screen (ESLint checks this).
5. **Add tests.** A fix comes with a test that fails without it. Anything that moves money, stock or Electrons is
   tested against a real database.
6. **Check before pushing:** `make check` in the backend, `npm run check` in the web app.
7. **Open a pull request** with `Closes raghavkhandelwal11/Siliconia#N`. Merge only when every check is green: backend
   first, then the web app.
8. **Record big decisions** as a short file in [docs/adr](docs/adr/README.md).

Never commit passwords, keys, `.env` files or real people's data. Only free services are used: do not add a
paid one ([why](docs/adr/0001-free-services-only.md)).
