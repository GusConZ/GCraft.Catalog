# GCraft.Catalog

Catálogo público de GCraft Launcher. Arkeology utiliza Minecraft Java 1.21.1 y Fabric Loader 0.20.1. El paquete del cliente referencia [Fabric API 0.116.19](https://modrinth.com/mod/fabric-api/version/xAFIszFy) en Modrinth. Los servidores de example.org son ficticios.

El esquema 2 de `catalog.json` incorpora el cargador y el inventario del paquete, con URL, tamaño y SHA-256 de cada mod. El repositorio contiene solo metadatos y la firma, sin binarios del juego ni de mods.

`catalog.json.sig` contiene la firma ECDSA P-256 con SHA-256 sobre los bytes exactos del JSON en formato IEEE P1363 de 64 bytes. El cliente recibe la clave pública por separado. Las versiones anteriores de prueba corresponden al esquema 1 y a otra clave.

## Paquete de Arkeology

- `modpacks/arkeology/configs/` guarda las configuraciones que se declaren en `pack.configs`.
- `modpacks/arkeology/resourcepacks/` guarda los ZIP que se declaren en `pack.resourcePacks`.
- `modpacks/arkeology/shaderpacks/` queda preparada para organizar futuros archivos. El cliente actual requiere enlaces de Modrinth para shaders.
- Los mods se declaran en `pack.mods` y se obtienen de Modrinth.

`arkeology-prueba.zip` contiene solo metadatos para comprobar la descarga. Para probarlo con el catálogo público, el ZIP y el par `catalog.json` y `catalog.json.sig` deben llegar juntos a main. Si se sustituye el ZIP, actualiza el nombre, tamaño y SHA-256 y firma el catálogo otra vez.

### Qué va en el catálogo

El catálogo describe los mods de cliente y sus dependencias mediante enlaces permitidos. Se declaran uno a uno en el JSON firmado. Los recursos ZIP de Arkeology, los shaders y las configuraciones compatibles tienen campos separados.

No subas una copia completa de la instancia. Mundos, capturas, preferencias, listas de servidores, datos de usuario, cachés, registros, binarios y archivos que generan los mods se quedan en la computadora del jugador. Si en el futuro necesitas distribuir archivos de defaultconfigs, overrides o libros de Patchouli, revisa su formato y licencia antes de agregar soporte específico.
