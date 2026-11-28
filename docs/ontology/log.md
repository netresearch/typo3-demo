# Update Log

## 2026-11-28

* **Diagrams**: Every concept with relations shows a generated "# Neighbours" Mermaid diagram of its relations in both directions.
* **Container entrypoint**: New concept for `docker/web/entrypoint.sh`, which writes the TYPO3 configuration, syncs fileadmin and seeds the records that cannot be in the extension seed.
* **Site package**: New concept for the two site packages and their site configurations.
* **Gaps**: The seed data includes `data/fileadmin`; the application container, the deployment and the extension seed gained the relations to the extensions, the site package, the seed data and the image that the audit found missing; evidence that was prose or a comment now cites code or configuration.

## 2026-11-27

* **Init**: Created the bundle with 11 instance concepts, 9 installed extensions, the relation vocabulary, 3 competency questions and the coverage statement.
