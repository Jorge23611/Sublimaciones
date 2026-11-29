---
status: borrador
type: documento
tags:
  - git
  - pull-request
  - conflictos
  - verificacion
created: 2026-11-29
version: 0.1
---

# 15 Verificación de conflictos de Pull Request

Procedimiento seguro para comprobar si una rama de funcionalidad puede producir conflictos al integrarse con `develop`, sin modificar ni fusionar directamente las ramas reales del proyecto.

## Alcance

Esta comprobación permite:

- Verificar archivos modificados por el Pull Request.
- Detectar conflictos de texto entre la rama del autor y `develop`.
- Simular una integración en una copia aislada.
- Confirmar si el Pull Request está listo para una revisión de integración.

Esta comprobación no modifica `develop`, no crea commits en las ramas reales y no abre ni actualiza un Pull Request.

## Preparación aislada

Se trabaja en una copia temporal del repositorio. La ruta real de la copia no forma parte del Pull Request:

```powershell
git clone --filter=blob:none --no-checkout https://github.com/Marcelo3246/Sublimaciones.git Sublimaciones-conflictos
cd Sublimaciones-conflictos
git remote -v
```

Si la rama viene de un fork, se descarga el Pull Request por número sin modificar el repositorio original:

```powershell
git fetch origin pull/12/head:refs/remotes/origin/pr-12
git fetch origin develop:refs/remotes/origin/develop
```

## Verificación de diferencias

Primero se revisa qué archivos cambió el Pull Request:

```powershell
git --no-pager diff --name-status origin/develop...origin/pr-12
git --no-pager diff --stat origin/develop...origin/pr-12
```

La comparación con tres puntos usa la base común entre `develop` y la rama del Pull Request. Esto muestra solamente los cambios aportados por esa rama.

## Simulación de integración

Se puede solicitar a Git una combinación virtual sin crear ni fusionar commits:

```powershell
git merge-tree --write-tree origin/develop origin/pr-12
```

Los posibles resultados son:

- La salida termina en un identificador de árbol: no se encontraron conflictos de texto.
- La salida contiene secciones con `<<<<<<<`, `=======` y `>>>>>>>`: existen conflictos que deben resolverse.
- El resultado final puede requerir ejecución de pruebas aunque Git no encuentre conflictos.

## Resolver conflictos de texto

La resolución se prueba en una rama temporal dentro del clon aislado. No se trabaja directamente sobre `develop` ni sobre la rama original:

```powershell
git switch --create verificar-conflictos origin/develop
git merge --no-commit --no-ff origin/pr-12
```

Si Git informa conflictos:

1. Ejecutar `git status` para identificar los archivos en conflicto.
2. Abrir cada archivo y revisar los bloques delimitados por `<<<<<<<`, `=======` y `>>>>>>>`.
3. Combinar los cambios para conservar el comportamiento requerido por ambas partes. No elegir automáticamente “ours” o “theirs” sin revisar el código y sus dependencias.
4. Eliminar los marcadores de conflicto y guardar los archivos.
5. Marcar los archivos resueltos con `git add <archivo>`.
6. Completar la integración local con `git merge --continue`.
7. Ejecutar las pruebas relevantes y revisar el diff completo antes de considerar resuelta la integración.

Si la resolución no es clara o se quiere volver al estado inicial de la rama temporal:

```powershell
git merge --abort
```

La simulación y las resoluciones permanecen en el clon aislado. No se deben subir cambios a ningún remoto hasta confirmar qué rama se actualizará y qué contenido debe incluir el Pull Request.

## Qué es un Pull Request

Un Pull Request (PR) propone integrar una rama de trabajo (la rama *head*) en una rama destino (la rama *base*). En este proyecto, el destino de las ramas de funcionalidades es `develop`.

Abrir el PR no fusiona los cambios por sí solo. Permite revisar el diff, comentar, ejecutar comprobaciones automáticas y solicitar aprobación. El equipo autorizado decide si lo acepta y lo fusiona.

Antes de abrirlo, se confirma que el PR compara el fork y la rama correctos contra `Marcelo3246/Sublimaciones:develop`, que los cambios corresponden al alcance acordado y que GitHub no indica conflictos. Si se agregan commits a la misma rama del PR, GitHub actualiza ese PR; no hace falta abrir otro para esos mismos cambios.

## Flujo seguro para una rama propia

Antes de crear o actualizar el Pull Request:

1. Crear un fork propio.
2. Mantener en el fork una copia actual de `develop`.
3. Crear una rama propia desde `develop`.
4. Aplicar los cambios propios en esa rama.
5. Crear el Pull Request desde el fork hacia `develop`.
6. Revisar el estado del Pull Request antes de solicitar la revisión.

Si se necesita preservar la rama original, la integración de prueba y la resolución se hacen primero en un clon temporal. Solo después de validar el resultado se decide, de forma explícita, si se crea una rama nueva basada en `develop` o se actualiza la rama existente del PR. No se suben cambios a `develop`.

## Compatibilidad funcional

Una combinación sin conflictos no garantiza compatibilidad funcional.

Por ejemplo, un PR puede modificar los mismos componentes mediante arquitecturas diferentes:

- JWT y SimpleJWT.
- Sesiones CSRF de Django.
- Rutas de frontend que dependen de uno de esos mecanismos.

En ese caso, Git puede indicar una integración limpia mientras el backend y el frontend quedan configurados para mecanismos incompatibles. Antes de fusionar, deben acordarse:

- El sistema de autenticación único.
- Las rutas públicas y protegidas.
- Las clases de permisos.
- Las pruebas automatizadas.
- Las variables de entorno.
- Las dependencias de `requirements.txt`.

## Orden recomendado

Para minimizar riesgos:

1. Determinar si los cambios propios compiten con otro PR abierto.
2. Revisar los archivos compartidos.
3. Resolver por coordinación la arquitectura de autenticación.
4. Crear el fork propio.
5. Crear la rama propia desde `develop`.
6. Subir los commits al fork.
7. Abrir el Pull Request hacia `develop`.
8. Validar que GitHub muestre que no existen conflictos.

Este procedimiento no reemplaza las pruebas del proyecto. Después de resolver conflictos o incompatibilidades, deben ejecutarse las pruebas del backend y del frontend.

## Referencias

- [10 Git Flow y normas del equipo](10-git-flow-y-normas-del-equipo.md)
- [14 Convenciones de commits](14-convenciones-de-commits.md)
- [Convenciones de documentación](convenciones-documentacion.md)
