# GCraft.Catalog

Catálogo público de prueba de GCraft Launcher. Los servidores de example.org son ficticios. Este repositorio permite comprobar la descarga del catálogo, la verificación de su firma y la actualización de la lista.

- `catalog.json` contiene los servidores de ejemplo en formato JSON de esquema 1.
- `catalog.json.sig` contiene la firma de prueba ECDSA P-256 con SHA-256 en formato IEEE P1363 de 64 bytes.

La firma corresponde a los bytes exactos del JSON. El cliente recibe la clave pública de prueba por separado. Este catálogo no está destinado a producción.
