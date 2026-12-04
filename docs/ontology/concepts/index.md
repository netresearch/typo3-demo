# Concepts

* [TYPO3 demo instance](demo-instance.md) - The live TYPO3 14 showcase of the Netresearch extensions at typo3-demo.netresearch.de.
* [Application container](app-container.md) - The web, worker and scheduler services, all started from the one image of this repository.
* [Container image](container-image.md) - The image ghcr.io/lufox-digital/typo3-demo: PHP-FPM with nginx, the Composer dependencies and the site package.
* [Composer manifest](composer-manifest.md) - composer.json and composer.lock: which extensions the instance installs, in which versions.
* [Database](database.md) - MariaDB from the Docker Hardened Image, created and seeded by the one-shot db-init service.
* [Seed data](seed-data.md) - The database dump data/db.sql.gz, imported only into an empty database, and the files of data/fileadmin, synced into the fileadmin volume on every start.
* [Extension seed](extension-seed.md) - data/seed-extensions.sql and data/seed-falkenquell.sql: demo records, dashboards, landing-page templates, demo editors and nr-llm records, applied again on every deploy.
* [Container entrypoint](container-entrypoint.md) - docker/web/entrypoint.sh: run by the web container on every start; writes the TYPO3 configuration, syncs fileadmin and seeds records that cannot be in the extension seed.
* [Site package](site-package.md) - packages/netresearch-demo-site and packages/falkenquell-site with the site configurations in config/sites: templates, site sets and commands of the two sites.
* [Cache](cache.md) - Valkey, the key-value store behind the TYPO3 caches.
* [Proxy](proxy.md) - Caddy, the HTTPS front of the instance.
* [Deployment](deployment.md) - The GitOps path: a merge to main builds the image, and the workflow Deploy (Update) rolls it out on the host.
* [Demo account](demo-account.md) - The backend accounts of the demo, among them the admin nr_admin and the AI editor redakteur_ki with a small AI budget.

# Installed extensions

* [Installed extensions](extensions/index.md) - The Netresearch AI extensions this instance installs, one file each
