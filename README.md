# GCraft.Catalog

Catálogo público de GCraft Launcher. Arkeology utiliza Minecraft Java 1.21.1 y Fabric Loader 0.20.1. El paquete del cliente referencia [Fabric API 0.116.19](https://modrinth.com/mod/fabric-api/version/xAFIszFy) en Modrinth. Los servidores de example.org son ficticios.

El esquema 2 de `catalog.json` incorpora el cargador y el inventario del paquete, con URL, tamaño y SHA-256 de cada mod. El repositorio contiene solo metadatos y la firma, sin binarios del juego ni de mods.

`catalog.json.sig` contiene la firma ECDSA P-256 con SHA-256 sobre los bytes exactos del JSON en formato IEEE P1363 de 64 bytes. El cliente recibe la clave pública por separado. Las versiones anteriores de prueba corresponden al esquema 1 y a otra clave.
