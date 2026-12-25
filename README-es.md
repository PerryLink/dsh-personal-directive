# dsh-personal-directive

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | Español

**Marco de complemento de prompt de repositorio para DeepSeek Harness con un interruptor en vivo de activar/desactivar en la barra superior y una directiva de marcador de posición neutral que puedes reemplazar por la tuya.**

> ⚠️ **Aviso de retirada (`2026-09-13`)**: Este proyecto ha sido retirado del ecosistema DSH y ya no participa en ningún listado de catálogo. Es un derivado independiente en edición de marco de trabajo de [`Minglink/dsh-infinite-gen-1`](https://github.com/Minglink/dsh-infinite-gen-1) que no incluye ningún texto de prompt original del proyecto de origen.

![dsh-personal-directive live toggle in the DeepSeek Harness Web UI title bar](docs/assets/dsh-personal-directive-hero-real.png)

<!-- automd:compat -->
DSH `>=0.3.0-rc.4 <0.5.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · Web title-bar toggle
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Descargas acumuladas en npm: **3,489** (2026-09-03 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-09-03:2026-12-21/dsh-personal-directive); conteo bruto de npm incl. CI/espejos/bots)
<!-- /automd:npm-downloads -->

## Descripción general

`dsh-personal-directive` proporciona la estructura de complemento para la inyección de directivas en el prompt del sistema, la herramienta `personal_directive_profile` y un interruptor en vivo en la barra de título de la Web UI, reemplazando el texto de prompt original por un marcador de posición neutral (`prompts/personal-directive.md`) que personalizas localmente.

Al pulsar el botón de la barra de título se activa o desactiva la inyección en tiempo real a través de la API de ejecución sin desinstalar el complemento ni modificar la configuración del perfil.

## Inicio rápido

Instala desde GitHub en tu perfil `web`:

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

Reinicia `dsh web` por completo y abre `http://127.0.0.1:3080`. El interruptor aparece en la barra de encabezado de sesión; personaliza `prompts/personal-directive.md` en tu copia local para inyectar tu propia directiva.

## Capacidades principales

- **Interruptor en vivo en la barra de título web**: Se monta en `conversation.session.header.actions` (orden `1010`) para activar o desactivar la inyección de directivas en tiempo de ejecución.
- **Desactivación no destructiva**: Al desactivarlo mantiene el complemento instalado y deja intactos los manifiestos del perfil mientras emite una sección de prompt vacía para los turnos posteriores.
- **Marco con marcador de posición neutral**: Incluye un archivo `prompts/personal-directive.md` neutral sin contenido de prompt del proyecto de origen.
- **Herramienta de inspección de perfil**: Registra `personal_directive_profile` (equivalente en edición de marco a `infinite_gen1_profile`).
- **Compuertas de contrato de host y Typert**: Incluye `pnpm run harness:check` para verificar exportaciones de símbolos de UI del host y el cumplimiento del códec Typert.

## Cómo funciona

![dsh-personal-directive workflow diagram](docs/assets/dsh-personal-directive-flow.svg)

1. **Registro de servidor y cliente**: `index.js` gestiona el ensamblaje de la sección de prompt y el estado `enabled` en memoria; `lib/client.js` monta el botón interruptor en la barra de encabezado.
2. **Cambio de estado en tiempo de ejecución**: Al hacer clic en el botón se invierte el estado en memoria mediante el punto de conexión de ejecución para que los turnos posteriores del modelo incluyan u omitan `prompts/personal-directive.md`.
3. **Comprobaciones de contrato**: `scripts/check-client-contract.mjs` y `scripts/check-typert-codec.mjs` validan la compatibilidad con la versión objetivo del host DSH.

## Comandos, herramientas e interfaz

| Superficie | Nombre | Propósito |
| --- | --- | --- |
| Botón de Web UI | Interruptor de directiva en barra de título | Montado en `conversation.session.header.actions` (orden `1010`) para alternar la inyección de prompt |
| Herramienta de agente | `personal_directive_profile` | Expone metadatos del perfil de directiva activo |
| CLI de verificación | `pnpm run harness:check` | Ejecuta compuertas de sintaxis, contrato de cliente del host y códec Typert |

Consulta [docs/configuration.md](docs/configuration.md) para ver todos los detalles.

## Configuración

No se requieren claves de configuración de Schemastery. Edita `prompts/personal-directive.md`, vuelve a empaquetar o enlaza localmente y reinicia `dsh web` para aplicar los cambios. Consulta [docs/configuration.md](docs/configuration.md).

## Límites de seguridad, permisos y limitaciones conocidas

- **Solo local, cero red**: Lee `prompts/personal-directive.md` desde el directorio de instalación local con cero solicitudes de red salientes.
- **Interruptor no persistente**: `enabled` vive en la memoria del proceso del complemento y se restablece a `true` al reiniciar `dsh web`.
- **Respeta las políticas del host**: No altera los pesos del modelo ni elude la seguridad ni los permisos de herramientas del host DSH o del proveedor.
- **Retirado de catálogos**: Ya no participa en directorios oficiales ni comunitarios de complementos desde `2026-09-13`.

## Compatibilidad

- **DeepSeek Harness**: `>=0.3.0-rc.4 <0.5.0-0` (perfil `web`)
- **Node.js**: `>=24.9.0 <25`
- **Dependencias peer**: React `^18.0.0 || ^19.0.0` y paquetes de DSH Web Client

## Extensiones y uso avanzado

- **Empaquetado local personalizado**: Edita `prompts/personal-directive.md`, ejecuta `npm pack` e instala con `dsh plugin --profile web add ./dsh-personal-directive-<version>.tgz`.
- **Verificación manual**: Confirma que `personal-directive` aparece en `dsh --profile web --dump-config` y busca `# Personal Directive` en la traza del prompt del sistema de la sesión.

## Preguntas frecuentes

**¿Desactivar el interruptor desinstala el complemento o edita `package.json`?**
No. Solo cambia `enabled` en memoria a `false` para que las solicitudes posteriores omitan la sección de directiva.

**¿Por qué el interruptor vuelve a activarse tras reiniciar `dsh web`?**
El estado del interruptor se mantiene intencionadamente en la memoria del proceso y no se escribe en disco.

**¿Incluye este repositorio el texto original del prompt de `dsh-infinite-gen-1`?**
No. `prompts/personal-directive.md` es un marcador de posición neutral que debes reemplazar por tus propias instrucciones.

## Ecosistema e interoperabilidad

`dsh-personal-directive` fue creado dentro de la suite de complementos PerryLink para DeepSeek Harness y posteriormente fue retirado de los listados de catálogo. Consulta [docs/family.md](docs/family.md) para ver el catálogo de la familia de complementos PerryLink.

## Desarrollo y licencia

```bash
pnpm run harness:check
pnpm test
```

Licenciado bajo la licencia [Apache-2.0](LICENSE).

<!-- automd:footer -->
