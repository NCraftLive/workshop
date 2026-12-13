# Stack

- **Python** and **Django** (LTS) with Django templates, and htmx where needed; **Wagtail** for content pages; **PostgreSQL**.
- **Delivery:** container images run with `docker compose`; each environment runs under its own account and container runtime. Config and secrets come from the host environment, never from a repository.
- **Modules** live in their own repositories and are installed as packages; an instance repository (one per site) holds only its site config, its branding and its own extensions.
- **Instance differences** (URLs, languages, currency, legal strings, enabled modules, adapters) are config, never code.
- **External systems** (for example a payment provider or a data supplier) are reached through **our contract**, shaped by what our UI needs, and a separate **adapter** per provider or market.
- **Database changes** are Django migrations, expand then contract: every release works with the previous schema, rollback is the previous image, the database only moves forward.
- **UI** of any product, app or site follows the design system of the project: values only from its named roles, never literal colours or sizes. The gate checks UI files.
