# CLAUDE.md

## Qué es
Ojo del mundo: lee un mundo de Minecraft Java desde sus archivos y lo dibuja en 3D sin abrir el juego. Se usa desde la terminal (`ojo-view`) o desde una IA, con el servidor MCP `ojo-mcp`. Solo lee: nunca cambia el mundo.

- `ojo/ojo_mcp.py`: el servidor MCP general, con 14 herramientas. Es el que instala quien visita el repo.
- `ojo/ver_mundo.py`: el visor de la terminal.
- `ojo/ojo_vista3d.py` y `ojo/mapa_aldea.py`: el dibujo en 3D y la lectura de los archivos del mundo.
- `ojo/ojo_del_mundo.py`: el servidor MCP propio para un modpack (Windows). El README lista los otros archivos que solo sirven para ese modpack.

## Cómo se corre
`pip install .` y luego `ojo-view --world RUTA_DEL_MUNDO --x 0 --z 0` o `ojo-mcp --world RUTA_DEL_MUNDO`. Pide Python 3.10 o superior.

## Cómo se prueba
`python pruebas/probar.py` arma un mundo pequeño desde cero: no hace falta Minecraft. Córrelo si cambias cómo se leen o se dibujan los bloques. GitHub lo corre en Windows, Mac y Linux.

## Qué no tocar
- Nada de Mojang en el repo: las texturas y los modelos se leen del `.jar` del juego de cada persona. Nunca subas `ojo_vista3d_cache.pkl` ni nada sacado del `.jar`.
- Nada privado: rutas de un PC, nombres de jugadores, IP, claves de RCON ni `server.properties`.
- `ojo-mcp` y `ojo-view` no se conectan a internet y no escriben en el mundo.
- Las imágenes del README salen del propio programa.
