<img src="docs/img/social.png" alt="SICA. Know who is inside the building." width="100%">

# SICA

A desktop app that controls who enters and leaves a business complex, with permissions by role and an audit log the app can't change.

[![CI](https://github.com/deimercaro-dev/sica-rbac-desktop/actions/workflows/ci.yml/badge.svg)](https://github.com/deimercaro-dev/sica-rbac-desktop/actions/workflows/ci.yml)

**[Download the installers](https://github.com/deimercaro-dev/sica-rbac-desktop/releases/latest)** · [Run it locally](#run-it-locally) · [How it works](#how-it-works) · [Leer en español](README.es.md)

> **About this project.** I built SICA for a Java course. "Zona Acme" is a fictional complex, and all the people and companies in the app are demo data. The interface is in Spanish. Bug reports and questions are welcome in Issues.

## What you can do

- **Check people in.** Search by ID number and SICA picks the right case: expected guest, unannounced guest, worker without a badge, or someone who never checked out.
- **Approve visits live.** The company being visited gets the request within seconds, and the front desk sees the answer without refreshing.
- **Run an evacuation.** Take a roll call by building and see how many people are still missing.
- **Review what happened.** Entries, approvals, sign-ins and changes are in the audit log, with their author and time. Export it to PDF or CSV.

| Front desk | Requests |
|---|---|
| ![Front desk: search by ID number and the four entry cases](docs/img/porteria.png) | ![Requests waiting for approval and the guest calendar](docs/img/solicitudes.png) |
| **Evacuation** | **Audit log** |
| ![Evacuation mode: people inside, grouped by building](docs/img/evacuacion.png) | ![Audit log with filters and the detail of one entry](docs/img/bitacora.png) |

## How it works

```mermaid
flowchart LR
    UI["JavaFX screens"] --> PX["Security proxy<br/>checks permission, writes audit"]
    WEB["Mobile portal<br/>(optional)"] --> PX
    PX --> SV["Services"]
    SV --> RP["Repositories (JDBC)"]
    RP --> DB[("MySQL")]
    DB -. "new audit entries" .-> EV["Event bus"]
    EV -. "live updates" .-> UI
```

- **Permissions live in the database.** There are 5 roles and 24 permissions. A proxy checks them before every service call, so hiding a button is never the only protection.
- **The audit log only grows.** MySQL triggers reject updates and deletes, and the app's own database user can only read and add entries there.
- **Real time without an extra server.** Each computer reads new audit entries every 1.5 seconds and updates its screens.
- **The architecture is tested.** Seven ArchUnit rules fail the build if, for example, a screen talks to the database directly.

The [Spanish README](README.es.md) covers the design patterns, the data model and the security decisions in depth.

## Run it locally

You need JDK 21 and Docker. Maven is included.

**1. Start the database.** The app looks for MySQL on port 3307. The first start loads the tables and the demo data.

```bash
git clone https://github.com/deimercaro-dev/sica-rbac-desktop.git
cd sica-rbac-desktop
MYSQL_PORT=3307 docker compose up -d
```

In PowerShell, replace the last line with `$env:MYSQL_PORT=3307; docker compose up -d`.

**2. Start the app.**

```bash
./mvnw javafx:run
```

On Windows, use `.\mvnw.cmd javafx:run`.

**3. Sign in.** The sign-in screen has shortcuts to demo accounts. Try the guard and the company employee in two copies of the app to see an approval happen live.

**Using an installer instead?** The [latest release](https://github.com/deimercaro-dev/sica-rbac-desktop/releases/latest) has one for Windows, macOS and Debian/Ubuntu, with Java included. You still need the database from step 1.

> The accounts and database passwords in this repository are for the demo only. Change them before using SICA with real data.

## Tests

```bash
./mvnw verify                  # 66 unit and architecture tests
./mvnw verify -Pintegration    # 82 tests in total, against a real MySQL (needs Docker)
```

For every change, GitHub Actions runs the first command on Linux and Windows, and the second on Linux. The macOS tests run when a release is built, before its installer.

## Project layout

| Path | What it holds |
|---|---|
| `src/main/java/com/acme/sica` | The app: domain, services, security, screens and the mobile portal |
| `db/` | Schema, demo data and database permissions |
| [`docs/base-de-datos.md`](docs/base-de-datos.md) | Data model and normalization (Spanish) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Branches and commit rules (Spanish) |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version (Spanish) |

## License

Code under [MIT](LICENSE). The bundled fonts use the [SIL Open Font License](src/main/resources/fonts/OFL.txt). The course brief in `docs/requerimientos.pdf` is not covered by the MIT license.
