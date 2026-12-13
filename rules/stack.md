# Stack

- **Python** and **Django** (LTS) with Django templates, and htmx where needed; **Wagtail** for content pages; **PostgreSQL**.
- **Delivery:** Docker images run with `docker compose` under rootless Docker on the stand account. Config and secrets come from the host environment, never from a repository.
- **Modules** live in their own repositories and are installed as packages; an instance repository (one per site) holds only its site config, its branding and its own extensions.
- **Instance differences** (URLs, languages, currency, legal strings, enabled modules, adapters) are config, never code.
- **External systems** (ticket providers, payments, receipts, flight boards, company data) are reached through **our contract**, shaped by what our UI needs, and a separate **adapter** per market.
- **Database changes** are Django migrations, expand then contract: every release works with the previous schema, rollback is the previous image, the database only moves forward.
- **UI** of any product, app or site follows the design system of the workshop: values only from its named roles. Its rules reach the session when it first touches a UI file; the gate checks UI files.
