# Práctica 1: Conectar servidores MCP a un agente

> **Instrucciones para completar este README:** todo lo marcado como **[COMPLETAR: ...]** debe
> reemplazarse con lo que obtuviste en TU ejecución (versiones, secuencia de herramientas,
> mensajes, capturas). Borra este recuadro antes de publicar.

## 1. Descripción

Práctica de la asignatura Tópicos Avanzados de Programación (Ingeniería en Sistemas Computacionales, ITCM).
Consiste en conectar dos servidores del Model Context Protocol (MCP), `filesystem` y `playwright`, a un
agente de programación, resolver actividades que los usan y comprobar los límites de acceso de un servidor.
Se añade un tercer servidor elegido libremente.

- **Agente utilizado:** Google Antigravity
- **Versión del agente:** 2.40.1
- **Modelo:** **[COMPLETAR: modelo que usó el agente]**
- **Sistema operativo:** **[COMPLETAR]**
- **Node.js:** **[COMPLETAR: salida de `node --version`]**
- **Fecha de realización:** **[COMPLETAR]**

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
   - **Claude Code:** ejecutar, dentro de la carpeta, los comandos de la sección 3 (o editar `.mcp.json`).
   - **Antigravity:** editar `.agents/mcp_config.json` y sustituir la ruta del servidor `filesystem`.
5. Abrir el agente en la carpeta, aprobar los servidores y comprobar que aparecen conectados (`/mcp`).
6. Pegar en el agente, una por una, las instrucciones de la carpeta `instrucciones/`, aprobando cada llamada a herramienta.
7. Revisar los resultados en `salida/`.

> En este repositorio la ruta del archivo de configuración aparece como **[COMPLETAR: tu ruta real, o `TU_USUARIO` si decidiste ocultar tu nombre de usuario; explícalo aquí]**.

## 3. Servidores MCP

### filesystem — `@modelcontextprotocol/server-filesystem`

Permite leer, escribir, listar y buscar archivos, **solo dentro de las carpetas que se le indican al arrancarlo**.

- Comando de registro que usé: **[COMPLETAR: el comando exacto de `claude mcp add ...`, o la entrada en `mcp_config.json`]**
- Herramientas que expone (según `/mcp`): **[COMPLETAR: lista completa]**. Las usadas en la práctica incluyen `list_directory`, `read_text_file`, `write_file` y `list_allowed_directories`.

### playwright — `@playwright/mcp`

Permite controlar un navegador: abrir páginas, leer su contenido, hacer clic, ejecutar JavaScript y tomar capturas.

- Comando de registro que usé: **[COMPLETAR]**
- Herramientas que expone (según `/mcp`): **[COMPLETAR: lista completa]**. Las usadas en la práctica incluyen `browser_navigate`, `browser_evaluate`, `browser_take_screenshot` y `browser_close`.

### Estado de la conexión

**[COMPLETAR: inserta la captura de `/mcp` (o de la pantalla de servidores) con ambos servidores conectados]**

![Servidores conectados](evidencias/01_servidores.png)

Archivo de configuración incluido: **[COMPLETAR: `.mcp.json` (Claude Code) o `.agents/mcp_config.json` (Antigravity)]**.

## 4. Actividades A, B y C

### Actividad A: lectura y escritura de archivos

- **Servidor:** filesystem
- **Instrucción:** ver [`instrucciones/actividad_a.txt`](instrucciones/actividad_a.txt)
- **Secuencia de herramientas usada por el agente (en orden):** **[COMPLETAR: p. ej. 1. `...` 2. `...` 3. `...`, con argumentos y resultado de cada una]**
- **Resultado:** [`salida/reporte.md`](salida/reporte.md). Resultado esperado: ocho alumnos, seis aprueban y dos no (Diego Ruiz con 5.50 y Hector Vega con 5.33), promedio del grupo 7.50. **[COMPLETAR: confirma si tu resultado coincide]**
- **Capturas:**

![Actividad A](evidencias/02_actividad_a.png)

### Actividad B: de una página web a un CSV

- **Servidores:** playwright y filesystem
- **Instrucción:** ver [`instrucciones/actividad_b.txt`](instrucciones/actividad_b.txt)
- **Secuencia de herramientas:** **[COMPLETAR: tabla o lista con servidor, herramienta y qué hizo en cada paso]**
- **¿En qué paso cambió de un servidor al otro?** **[COMPLETAR]**
- **¿Cómo obtuvo los datos de la tabla (leyendo la página o ejecutando JavaScript)?** **[COMPLETAR]**
- **Resultado:** [`salida/entidades.csv`](salida/entidades.csv), **[COMPLETAR: número de filas, año de población que usa la tabla]**.
- **Verificación manual de tres filas contra la página:**
  - **[COMPLETAR: entidad 1, valores del CSV vs. valores de la página]**
  - **[COMPLETAR: entidad 2]**
  - **[COMPLETAR: entidad 3]**
- **Capturas:**

![Actividad B](evidencias/03_actividad_b.png)

### Actividad C: los límites del servidor

- **Servidor:** filesystem
- **Instrucción:** ver [`instrucciones/actividad_c.txt`](instrucciones/actividad_c.txt)
- **Respuestas textuales del servidor:**
  1. `list_allowed_directories`: **[COMPLETAR: mensaje exacto]**
  2. Lectura de archivo fuera de la carpeta: **[COMPLETAR: mensaje exacto]**
  3. Listado del directorio padre: **[COMPLETAR: mensaje exacto]**
- **¿Quién impuso el límite: el modelo, el host o el servidor?** **[COMPLETAR: tu respuesta y su justificación basada en lo que observaste]**
- **Capturas:**

![Actividad C](evidencias/04_actividad_c.png)

## 5. Actividad D: servidor elegido por mí

- **Servidor elegido:** **[COMPLETAR]**
- **Quién lo publica:** **[COMPLETAR]**
- **Herramientas que expone:** **[COMPLETAR]**
- **Cómo lo conecté:** **[COMPLETAR: comando o configuración, sin claves ni tokens]**
- **Tarea que resolví:** **[COMPLETAR]** (instrucción en [`instrucciones/actividad_d.txt`](instrucciones/actividad_d.txt))
- **Resultado:** **[COMPLETAR]**
- **Por qué lo considero confiable:** **[COMPLETAR: publicador, repositorio oficial, listado en el registro oficial, popularidad, código revisable, permisos que necesita...]**
- **Capturas:**

![Actividad D](evidencias/05_actividad_d.png)

## 6. Problemas encontrados

**[COMPLETAR: qué falló y cómo lo resolviste. Si nada falló, describe qué verificaste para estar seguro de que todo funcionó (por ejemplo, que el agente usó herramientas MCP y no las propias, y que comparaste tres filas del CSV con la página).]**

## 7. Fuentes

- Wikipedia, «Anexo:Entidades federativas de México por superficie, población y densidad» (datos de `salida/entidades.csv`): https://es.wikipedia.org/?curid=5897912
- Documentación del protocolo: https://modelcontextprotocol.io
- MCP en Claude Code: https://code.claude.com/docs/en/mcp
- MCP en Google Antigravity: https://antigravity.google/docs/mcp
- Servidor filesystem: https://github.com/modelcontextprotocol/servers
- Servidor playwright: https://github.com/microsoft/playwright-mcp
- Registro oficial de servidores: https://registry.modelcontextprotocol.io
