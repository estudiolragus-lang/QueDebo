# AGENTS.md

Guía para agentes de IA (y personas) que trabajan en este repositorio.

## Proyecto

**QueDebo** es una PWA para grupos de amigos. Permite registrar gastos
compartidos, calcular saldos y simplificar quién le debe a quién.

Debe poder usarse desde el navegador e instalarse desde la web en dispositivos
compatibles. Priorizamos la experiencia en celulares.

## Estado actual

- Etapa: definición. Todavía no hay código.
- Decidido: QueDebo será una aplicación web progresiva (PWA) que se podrá usar desde el navegador e instalar en dispositivos compatibles.
- Tecnologías elegidas: React y TypeScript para la interfaz web, Python para los cálculos de gastos y saldos, y PostgreSQL como base de datos del backend.
- Pendiente: la estructura de carpetas, el manejo de montos y los demás detalles de implementación del backend.

No tomar decisiones por cuenta propia. Consultar al equipo antes de resolver cualquier punto pendiente.

## Reglas generales para agentes

- Si el pedido es de revisión o consulta, responder con observaciones o sugerencias. Editar archivos solo cuando el pedido incluya cambios.
- Crear ramas, hacer commits, subir cambios al remoto y abrir pull requests solo cuando una persona del equipo pida la operación correspondiente.
- Consultar al equipo antes de agregar dependencias o tomar decisiones de arquitectura.
- Nunca hacer `force push`, reescribir el historial compartido ni borrar ramas remotas.
- Nunca fusionar un pull request. La fusión queda a cargo de una persona del equipo.
- Si una regla es ambigua, parece desactualizada o contradice otra instrucción, señalar el punto concreto y consultar al equipo antes de actuar sobre él.

## Flujo de ramas
| Rama | Propósito | Cómo recibe cambios |
|---|---|---|
| `main` | Versión estable | **Solo** por PR desde `develop`. Nunca commits directos. |
| `develop` | Integración | **Solo** por PR desde ramas de trabajo. Nunca commits directos. |
| `<tipo>/<descripcion>` | Trabajo puntual | Commits del agente o la persona |

1. Cada funcionalidad se desarrolla en su propia rama de trabajo. Si la tarea ya tiene una rama, continuar allí. Si hace falta crearla, partir de una copia local de `develop` actualizada con los cambios del remoto.
2. Hacer los commits en la rama de trabajo.
3. Abrir un PR con base `develop`.
4. Cuando el equipo decide publicar una versión, se abre **un único PR
   `develop` → `main`**. Ningún otro PR apunta a `main`.

## Nombres de ramas

Usar `<tipo>/<descripcion-corta>`. Si la tarea tiene un issue, usar
`<tipo>/<numero>-<descripcion-corta>`.

Escribir la descripción en minúsculas, sin acentos ni ñ, con palabras
separadas por guiones. Apuntar a un máximo de cinco palabras.

| Prefijo | Uso |
|---|---|
| `feature/` | Nueva funcionalidad |
| `fix/` | Corrección de errores |
| `docs/` | Documentación |
| `refactor/` | Cambio de código que conserva el comportamiento |
| `test/` | Pruebas nuevas o correcciones de pruebas |
| `chore/` | Configuración, dependencias, herramientas o integración continua |

Ejemplos: `feature/iniciar-sesion`, `fix/12-saldo-negativo`, `docs/agents-md`.


## Commits

Seguir el formato de [Conventional Commits](https://www.conventionalcommits.org/es/).
Usar `<tipo>: <descripción>` o `<tipo>(<ámbito>): <descripción>`.

- Tipos permitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.
- Escribir la descripción en español y en presente. Empezar con minúscula,
  omitir el punto final y usar como máximo 72 caracteres para la descripción.
- Dedicar cada commit a un único cambio lógico.
- Si hace falta explicar qué cambió y por qué, agregar un cuerpo después de una línea en blanco.
- Nunca incluir secretos, credenciales ni archivos `.env`.

Ejemplos: `feat(sesion): agrega inicio de sesión`, `fix(saldos): corrige el redondeo al dividir entre tres`.

## Pull requests

Todo PR requiere la aprobación de al menos una persona del equipo antes de fusionarse.

### PR de trabajo

- Mantener el PR enfocado en un solo tema y tan pequeño como permita el cambio.
- Escribir el título con el formato definido en «Commits».
- Integrar mediante *squash merge* para que cada PR quede como un commit en `develop`.
- Usar esta plantilla para la descripción:

```markdown
## Qué cambia
Resumen breve del cambio.

## Por qué
Problema que resuelve o motivo del cambio.

## Cómo probarlo
Pasos para verificar el resultado.

## Relacionado
Closes #<número> (solo si el PR resuelve el issue).

## Checklist
- [ ] Se verificó el cambio y se indicó el resultado. Si corresponde, se incluyeron compilación, lint y pruebas.
- [ ] Se actualizó la documentación si hacía falta.
```

### PR de versión

- Usar el título `release: vX.Y.Z`.
- Incluir en la descripción la lista de PRs incorporados desde la versión anterior.
- Integrar mediante *merge commit* para conservar el historial compartido entre `develop` y `main`.

## Comandos

Pendiente. Completar esta sección cuando existan comandos de desarrollo y verificación en el repositorio.
