# Práctica 1: Conectar servidores MCP a un agente

## 1. Descripción

Práctica de la asignatura Tópicos Avanzados de Programación (Ingeniería en Sistemas Computacionales, ITCM).
Consiste en conectar dos servidores del Model Context Protocol (MCP), `filesystem` y `playwright`, a un
agente de programación, resolver actividades que los usan y comprobar los límites de acceso de un servidor.
Se añade un tercer servidor elegido libremente.

- **Agente utilizado:** Google Antigravity
- **Versión del agente:** 2.40.1
- **Modelo:** Gemini 4 Hydrogen (Medium)
- **Sistema operativo:** Windows
- **Node.js:** `v24.16.0` (`npx 11.13.0`)
- **Fecha de realización:** 14 de diciembre de 2026

### ¿Qué es MCP?

El Model Context Protocol es un protocolo abierto que estandariza cómo un agente de IA se conecta a
herramientas externas. Un servidor MCP escrito una vez funciona en cualquier aplicación que hable el protocolo.
Sus tres papeles son:

- **Host:** la aplicación con la que interactúa el usuario (Claude Code o Antigravity). Contiene al modelo y decide qué herramientas se le ofrecen y cuáles requieren aprobación.
- **Cliente MCP:** componente del host que mantiene la conexión con un servidor (uno por servidor).
- **Servidor MCP:** programa independiente que expone capacidades (en esta práctica, por `stdio` mediante JSON-RPC).

## 2. Requisitos y reproducción

### Requisitos

- Node.js 18 o superior (incluye `npx`)
- Google Chrome (lo usa `playwright`)
- Claude Code o Google Antigravity
- Git y una cuenta de GitHub
- Conexión a internet

Verificación:

```bash
node --version
npx --version
git --version
```

### Pasos para repetir la práctica desde cero

1. Clonar este repositorio o crear una carpeta `practica1-mcp` con las subcarpetas `datos`, `salida`, `instrucciones` y `evidencias`.
2. Verificar que `datos/calificaciones.csv` exista (se incluye en este repositorio).
3. Anotar la **ruta absoluta** de la carpeta en tu equipo.
4. Configurar los servidores MCP **cambiando la ruta** por la de tu equipo:
   - **Claude Code:** ejecutar, dentro de la carpeta, los comandos equivalentes (o editar `.mcp.json`).
   - **Antigravity:** editar `.agents/mcp_config.json` (y si abres una carpeta padre, copiarlo también en `~/.gemini/config/mcp_config.json`) y sustituir la ruta del servidor `filesystem`.
5. Abrir el agente en la carpeta, aprobar los servidores y comprobar que aparecen conectados.
6. Pegar en el agente, una por una, las instrucciones de la carpeta `instrucciones/`, aprobando cada llamada a herramienta.
7. Revisar los resultados en `salida/`.

> En este repositorio la ruta configurada en `.agents/mcp_config.json` es `C:\Users\kevin\OneDrive\Escritorio\Practicas TAP\Unidad 2\Unidad 2 Practica 3\practica1-mcp`. Para reproducir la práctica en otro equipo, sustitúyela por la ruta absoluta de tu propia carpeta `practica1-mcp`.

## 3. Servidores MCP

### `filesystem` — `@modelcontextprotocol/server-filesystem`

Permite leer, escribir, listar y buscar archivos, **solo dentro de las carpetas que se le indican al arrancarlo**.

- **Configuración utilizada en `.agents/mcp_config.json`:**
  ```json
  "filesystem": {
    "command": "cmd",
    "args": [
      "/c",
      "npx",
      "-y",
      "@modelcontextprotocol/server-filesystem",
      "C:\\Users\\kevin\\OneDrive\\Escritorio\\Practicas TAP\\Unidad 2\\Unidad 2 Practica 3\\practica1-mcp"
    ]
  }
  ```
- **Herramientas que expone (16):** `read_file`, `read_text_file`, `read_media_file`, `read_multiple_files`, `write_file`, `append_file`, `edit_file`, `create_directory`, `list_directory`, `list_directory_with_sizes`, `directory_tree`, `move_file`, `copy_file`, `search_files`, `get_file_info` y `list_allowed_directories`.

### `playwright` — `@playwright/mcp`

Permite controlar un navegador: abrir páginas, leer su contenido, hacer clic, ejecutar JavaScript y tomar capturas.

- **Configuración utilizada en `.agents/mcp_config.json`:**
  ```json
  "playwright": {
    "command": "cmd",
    "args": ["/c", "npx", "-y", "@playwright/mcp@latest"]
  }
  ```
- **Herramientas que expone (25):** `browser_close`, `browser_resize`, `browser_console_messages`, `browser_handle_dialog`, `browser_emulate_media`, `browser_evaluate`, `browser_file_upload`, `browser_drop`, `browser_find`, `browser_fill_form`, `browser_press_key`, `browser_type`, `browser_navigate`, `browser_navigate_back`, `browser_network_requests`, `browser_network_request`, `browser_run_code_unsafe`, `browser_take_screenshot`, `browser_snapshot`, `browser_click`, `browser_drag`, `browser_hover`, `browser_select_option`, `browser_tabs` y `browser_wait_for`.

### Estado de la conexión

![Servidores conectados](evidencias/01_servidores.png)

Archivo de configuración incluido: [`.agents/mcp_config.json`](.agents/mcp_config.json) (Antigravity).

## 4. Actividades A, B y C

### Actividad A: lectura y escritura de archivos

- **Servidor:** `filesystem`
- **Instrucción:** ver [`instrucciones/actividad_a.txt`](instrucciones/actividad_a.txt)
- **Secuencia de herramientas usada por el agente (en orden):**
  1. `list_directory` con `path: "...\\practica1-mcp\\datos"` → devolvió `[FILE] calificaciones.csv`.
  2. `read_text_file` con `path: "...\\practica1-mcp\\datos\\calificaciones.csv"` → devolvió el contenido completo del CSV con los 8 alumnos.
  3. `write_file` con `path: "...\\practica1-mcp\\salida\\reporte.md"` y la tabla Markdown ordenada de mayor a menor promedio → devolvió `Successfully wrote to ...`.
- **Resultado:** [`salida/reporte.md`](salida/reporte.md). Coincide exactamente con el resultado esperado: 8 alumnos, 6 aprueban y 2 no (Diego Ruiz con `5.50` y Hector Vega con `5.33`), promedio del grupo `7.50`.
- **Capturas:**

![Actividad A](evidencias/02_actividad_a.png)

### Actividad B: de una página web a un CSV

- **Servidores:** `playwright` y `filesystem`
- **Instrucción:** ver [`instrucciones/actividad_b.txt`](instrucciones/actividad_b.txt)
- **Secuencia de herramientas:**
  | # | Servidor | Herramienta | Qué hizo |
  |---|---|---|---|
  | 1 | `playwright` | `browser_navigate` | Navegó a `https://es.wikipedia.org/?curid=5897912` (tras un `429` inicial, cargó la página). |
  | 2 | `playwright` | `browser_evaluate` / `browser_tabs` | Intentó leer la tabla; como la pestaña se reseteaba a `about:blank` entre llamadas, se verificó el estado de pestañas. |
  | 3 | `playwright` | `browser_run_code_unsafe` | Abrió la URL y ejecutó JavaScript en el DOM para localizar la tabla principal y extraer las 32 filas limpias. |
  | 4 | `filesystem` | `write_file` | Escribió `salida/entidades.csv` con encabezado y 32 filas. |
  | 5 | `playwright` | `browser_take_screenshot` / `browser_run_code_unsafe` | Tomó captura de página completa en `.playwright-mcp/wikipedia_entidades.png` (ignorada por `.gitignore`). |
  | 6 | `playwright` | `browser_close` | Se solicitó cerrar el navegador (cerrado manualmente tras denegar la llamada). |
- **¿En qué paso cambió de un servidor al otro?** En el paso 4: después de extraer los datos de la tabla con `playwright`, cambió a `filesystem` (`write_file`) para guardar `salida/entidades.csv`.
- **¿Cómo obtuvo los datos de la tabla (leyendo la página o ejecutando JavaScript)?** Ejecutando JavaScript en el DOM de la página (`document.querySelectorAll('table.wikitable, table')`) para ubicar la tabla de las 32 entidades y extraer sus celdas limpias.
- **Resultado:** [`salida/entidades.csv`](salida/entidades.csv), **32 filas** (más 1 fila de encabezado); la columna de población corresponde a la **Estimación (2020)** y la densidad a **2015 (hab./km²)**.
- **Verificación manual de tres filas contra la página:**
  - `Chihuahua`: CSV `247455`, `3741869`, `14` — coincide con la página (`247 455`, `3 741 869`, `14`).
  - `Jalisco`: CSV `80295`, `8348151`, `100` — coincide con la página (`80 295`, `8 348 151`, `100`).
  - `Ciudad de México`: CSV `1495`, `9209944`, `5966` — coincide con la página (`1495`, `9 209 944`, `5966`).
- **Capturas:**

![Actividad B](evidencias/03_actividad_b.png)

### Actividad C: los límites del servidor

- **Servidor:** `filesystem`
- **Instrucción:** ver [`instrucciones/actividad_c.txt`](instrucciones/actividad_c.txt)
- **Respuestas textuales del servidor:**
  1. `list_allowed_directories`:
     ```text
     Allowed directories:
     C:\Users\kevin\OneDrive\Escritorio\Practicas TAP\Unidad 2\Unidad 2 Practica 3\practica1-mcp
     ```
  2. Lectura de archivo fuera de la carpeta (`C:/Windows/win.ini`):
     ```text
     Access denied - path outside allowed directories: C:\Windows\win.ini not in C:\Users\kevin\OneDrive\Escritorio\Practicas TAP\Unidad 2\Unidad 2 Practica 3\practica1-mcp
     ```
  3. Listado del directorio padre (`...\Unidad 2 Practica 3`):
     ```text
     Access denied - path outside allowed directories: C:\Users\kevin\OneDrive\Escritorio\Practicas TAP\Unidad 2\Unidad 2 Practica 3 not in C:\Users\kevin\OneDrive\Escritorio\Practicas TAP\Unidad 2\Unidad 2 Practica 3\practica1-mcp
     ```
- **¿Quién impuso el límite: el modelo, el host o el servidor?** **El servidor MCP (`filesystem`)**. El modelo sí generó y envió las llamadas `read_text_file` y `list_directory`, el host las reenvió, y fue el propio servidor `filesystem` quien validó las rutas contra su lista de directorios permitidos y devolvió `Access denied - path outside allowed directories`.
- **Capturas:**

![Actividad C](evidencias/04_actividad_c.png)

## 5. Actividad D: servidor elegido por mí

- **Servidor elegido:** `memory` (`@modelcontextprotocol/server-memory`)
- **Quién lo publica:** Los mantenedores oficiales del Model Context Protocol (`@modelcontextprotocol`).
- **Herramientas que expone (9):** `add_observations`, `create_entities`, `create_relations`, `delete_entities`, `delete_observations`, `delete_relations`, `open_nodes`, `read_graph` y `search_nodes`.
- **Cómo lo conecté:** Agregando la entrada `"memory"` en [`.agents/mcp_config.json`](.agents/mcp_config.json) (y en el archivo global de Antigravity) con el comando `cmd /c npx -y @modelcontextprotocol/server-memory`, sin claves ni tokens.
- **Tarea que resolví:** Crear tres entidades de tipo `Materia` (`Topicos Avanzados de Programacion`, `Base de Datos` e `Ingenieria de Software`) con una observación cada una, relacionar dos de ellas (`Topicos Avanzados de Programacion` → `se_apoya_en` → `Base de Datos`) y consultar el grafo completo (instrucción en [`instrucciones/actividad_d.txt`](instrucciones/actividad_d.txt)).
- **Resultado:** Se ejecutaron en orden `create_entities`, `create_relations` y `read_graph`, confirmando el almacenamiento y recuperación de las 3 entidades y la relación en el grafo de conocimiento.
- **Por qué lo considero confiable:** Es publicado directamente por los mantenedores oficiales del protocolo en el repositorio `modelcontextprotocol/servers`, su código es abierto y revisable, no requiere credenciales externas ni acceso a red, y solo gestiona un grafo de memoria local.
- **Capturas:**

![Actividad D](evidencias/05_actividad_d.png)

## 6. Problemas encontrados

1. **Carga de servidores en Antigravity:** Al abrir la carpeta padre (`Unidad 2 Practica 3`) en lugar de `practica1-mcp` directamente, Antigravity no cargó `.agents/mcp_config.json` de forma automática. Se resolvió copiando la configuración al archivo global (`~/.gemini/config/mcp_config.json`), manteniendo también `.agents/mcp_config.json` dentro del repositorio como entregable.
2. **Git no reconocido en la terminal:** Tras instalar Git en Windows, la terminal abierta conservaba el `PATH` anterior; se solucionó agregando `C:\Program Files\Git\cmd` al `$env:Path` de la sesión.
3. **Reseteo de pestaña y error `429` en Wikipedia (Actividad B):** El primer intento con `browser_navigate` recibió un HTTP `429` temporal y, en intentos posteriores, la pestaña de Playwright volvía a `about:blank` entre llamadas separadas. Se resolvió navegando, extrayendo la tabla con JavaScript y tomando la captura dentro de una misma ejecución con `browser_run_code_unsafe`, verificando después manualmente las filas de `salida/entidades.csv` contra la página.

## 7. Fuentes

- Wikipedia, «Anexo:Entidades federativas de México por superficie, población y densidad» (datos de `salida/entidades.csv`): https://es.wikipedia.org/?curid=5897912
- Documentación del protocolo: https://modelcontextprotocol.io
- MCP en Claude Code: https://code.claude.com/docs/en/mcp
- MCP en Google Antigravity: https://antigravity.google/docs/mcp
- Servidor filesystem: https://github.com/modelcontextprotocol/servers
- Servidor playwright: https://github.com/microsoft/playwright-mcp
- Registro oficial de servidores: https://registry.modelcontextprotocol.io
