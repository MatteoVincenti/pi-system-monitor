# Contributing

Issues and pull requests are welcome. The project has one maintainer, so an answer can take time.

## Report or propose

Open an issue with one of the [forms](https://github.com/MatteoVincenti/pi-system-monitor/issues/new/choose). Report a vulnerability in private, as [SECURITY.md](SECURITY.md) says. Open an issue before you write a large change, for example a new service.

## Change the setup

1. Fork the repository and create a branch from `main`. Contributions reach `main` only through a pull request.
2. Make the change. Keep every setting that differs between machines in `.env`, and add it to `.env.example` with an empty or harmless value.
3. Check that Docker Compose accepts the files. This starts nothing:

   ```bash
   cp -n .env.example .env
   docker compose -f docker-compose.yaml config --quiet
   ```

   For an optional service add its file, for example `-f docker-compose.portainer.yaml`.
4. Check the syntax of each script you changed with `bash -n scripts/start.sh`.
5. Start the stack on a Raspberry Pi or a Linux machine, and look at the data in Grafana.
6. Add a line to the changelog if a user will notice the change.
7. Open the pull request against `main` and fill in its template.

Pull requests are merged with a rebase, so every commit stays in the history: keep each one complete and its message clear.

## Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
type(scope): subject
```

- The type is `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore` or `revert`.
- The scope is optional, for example `compose`, `grafana` or `scripts`.
- The subject is in English and in the imperative.

You can keep your address private with GitHub's [noreply email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address).
