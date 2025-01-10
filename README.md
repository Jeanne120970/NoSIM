# NOSIM

Proyecto NOSIM - Flujo de trabajo de control de versiones (GitFlow).

## Ramas
- `main`: version estable del proyecto (tags v1.0.0, v1.1.0, ...)
- `develop`: integracion de funcionalidades
- `feature/*`: desarrollo individual de cada integrante

## Flujo de trabajo
1. Desarrollo: cada integrante trabaja en su rama feature.
2. Commit: se guardan los cambios localmente con mensajes descriptivos.
3. Push: se envian los cambios de la rama feature al repositorio remoto.
4. Pull Request: se envian los cambios de la rama feature al repositorio remoto.
5. Revision: el equipo revisa el codigo, realiza comentarios y aprueba los cambios.
6. Merge a Develop: una vez aprobado, se fusiona la rama feature en develop.
7. Pruebas: se realizan pruebas integrales y validaciones en develop.
8. Merge a Main: cuando la version esta lista, se fusiona develop en main y se genera nueva version estable.
