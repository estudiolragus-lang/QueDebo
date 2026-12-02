# AGENTS.md

Guía para agentes de IA (y personas) que trabajan en este repositorio.

## Proyecto
**QueDebo** es una aplicación móvil para grupos de amigos: registrar gastos
compartidos, calcular saldos y simplificar quién le debe a quién.

## Estado actual
- Etapa: definición. Todavía no hay código.
- Decidido: React Native (Expo) + TypeScript.
- **Pendiente (lo decide el equipo):** backend, estructura de carpetas y
  manejo de montos. No tomar decisiones sobre estos temas por cuenta propia.

## Reglas generales para agentes
- Crear ramas, commits y pull requests solo cuando una persona del equipo lo pida.
- No agregar dependencias ni tomar decisiones de arquitectura sin confirmación.
- Nunca hacer `force push`, reescribir historial compartido ni borrar ramas remotas.
- Nunca fusionar (merge) un pull request: eso lo hace una persona.
- Si algo de este archivo está desactualizado o no es claro, avisar en lugar de suponer.

## Flujo de ramas
| Rama | Propósito | Cómo recibe cambios |
|---|---|---|
| `main` | Versión estable | **Solo** por PR desde `develop`. Nunca commits directos. |
| `develop` | Integración | **Solo** por PR desde ramas de trabajo. Nunca commits directos. |
| `<tipo>/<descripcion>` | Trabajo puntual | Commits del agente o la persona |

1. Actualizar `develop` y crear la rama de trabajo desde ahí.
2. Hacer los commits en la rama de trabajo.
3. Abrir un PR con base `develop`.
4. Cuando el equipo decide publicar una versión, se abre **un único PR
   `develop` → `main`**. Ningún otro PR apunta a `main`.

## Nombres de ramas
Formato: `<tipo>/<descripcion-corta>`
- Minúsculas, palabras separadas por guiones, sin acentos ni ñ.
- Descripción breve (máximo 5 palabras aprox.).
- Si existe un issue, incluir su número: `feature/12-crear-grupo`.

| Tipo | Uso |
|---|---|
| `feature/` | Nueva funcionalidad |
| `fix/` | Corrección de errores |
| `docs/` | Documentación |
| `refactor/` | Cambio de código sin cambiar comportamiento |
| `test/` | Agregar o corregir pruebas |
| `chore/` | Configuración, dependencias, herramientas, CI |

Ejemplos: `feature/alta-de-gastos`, `fix/12-saldo-negativo`, `docs/agents-md`.

## Commits
Formato [Conventional Commits](https://www.conventionalcommits.org/es/):

    <tipo>(<ámbito opcional>): <descripción>

    <cuerpo opcional: qué cambia y por qué>

- Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.
- Descripción en español, en presente (`agrega`, `corrige`, `elimina`),
  con minúscula inicial, sin punto final, máximo 72 caracteres.
- Un commit = un cambio lógico. No mezclar temas distintos.
- No incluir secretos, credenciales ni archivos `.env`.

Ejemplos:
- `feat(gastos): agrega formulario de alta de gasto`
- `fix(saldos): corrige redondeo al dividir entre tres`
- `docs: agrega AGENTS.md con reglas de trabajo`

## Pull requests
- **Base:** `develop`. Solo el PR de versión usa base `main`.
- **Título:** mismo formato que los commits, por ejemplo `feat(grupos): permite invitar por código`.
- **Tamaño:** un tema por PR, lo más chico posible.
- **Descripción** (obligatoria):

      ## Qué cambia
      Resumen breve de los cambios.

      ## Por qué
      Motivo o problema que resuelve.

      ## Cómo probarlo
      Pasos para verificar el cambio.

      ## Relacionado
      Closes #<número de issue> (si corresponde)

      ## Checklist
      - [ ] El código compila y pasa lint y tests
      - [ ] Se actualizó la documentación si hacía falta

- **Revisión:** todo PR requiere la aprobación de al menos una persona antes de fusionarse.
- **Estrategia de merge:**
  - Rama de trabajo → `develop`: *squash merge* (un commit por PR).
  - `develop` → `main`: *merge commit*, para no desincronizar las ramas.

### PR de versión (`develop` → `main`)
- Título: `release: vX.Y.Z`
- Descripción: lista de los PRs incluidos desde la versión anterior.

## Comandos
_Pendiente: se completa cuando exista el proyecto._
