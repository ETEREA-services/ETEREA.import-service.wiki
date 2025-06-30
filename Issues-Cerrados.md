# Issues Cerrados - Servicio Core

## #22: build(release): bump version to 0.0.2
**Creado:** 2025-06-30T18:56:15+00:00
**Cerrado:** 2025-06-30T18:57:28+00:00

**Milestone:** Documentación y Consistencia de Versiones

**Labels:** bug, documentation, versions, chore

## Descripción
Este Pull Request actualiza la versión del proyecto a `0.0.2` y documenta los cambios recientes en el `CHANGELOG.md`. También incluye una actualización de la versión del `spring-boot-starter-parent`.

## Cambios Realizados
- [x] Actualización de la versión del proyecto en `pom.xml` de `0.0.1-SNAPSHOT` a `0.0.2`.
- [x] Actualización de la versión de `spring-boot-starter-parent` en `pom.xml` de `3.5.0` a `3.5.3`.
- [x] Actualización del `CHANGELOG.md` con los siguientes cambios:
    - Corrección: `Cambiando bookingPersons null por 0`
    - Cambio: `Cambiando update a none para ddl-auto`
    - Documentación: `update dependency versions and documentation`

## Impacto Potencial
- [ ] La actualización de la versión de Spring Boot Starter Parent podría introducir cambios menores en el comportamiento de las dependencias, aunque se espera que sean compatibles.

## Verificación
Para verificar los cambios, puedes:
1. `git checkout 21-actualización-de-versión-y-correcciones-menores`
2. Revisar los cambios en `pom.xml` y `CHANGELOG.md`.
3. Compilar el proyecto para asegurar que no hay errores: `mvn clean install`

## Notas Adicionales
Este PR cierra la issue #21.


---

## #21: Actualización de versión y correcciones menores
**Creado:** 2025-06-30T18:47:46+00:00
**Cerrado:** 2025-06-30T18:57:29+00:00

**Milestone:** Documentación y Consistencia de Versiones

**Labels:** bug, documentation, versions, chore

## Actualización de versión y correcciones menores

Este issue documenta los cambios recientes en el repositorio, incluyendo una actualización de versión y correcciones menores.

### Cambios Detallados:

*   **Actualización de Versión:**
    *   La versión del proyecto en `pom.xml` ha sido actualizada de `0.0.1-SNAPSHOT` a `0.0.2`.
    *   La versión de `spring-boot-starter-parent` en `pom.xml` ha sido actualizada de `3.5.0` a `3.5.3`.

*   **Correcciones y Mejoras:**
    *   **Fix:** Se corrigió el manejo de valores `null` para `bookingPersons`, estableciéndolos a `0`.
        *   Referencia de commit: `043cb1a`
    *   **Chore/Refactor:** Se cambió la configuración de `ddl-auto` a `none`.
        *   Referencia de commit: `dd6e3b9`
    *   **Documentación:** Se actualizaron las versiones de dependencias y la documentación.
        *   Referencia de commit: `29d40df`

Estos cambios se reflejan en el `CHANGELOG.md` y `pom.xml` del repositorio.


---

## #20: docs(versions): update dependency versions and documentation
**Creado:** 2025-06-16T13:48:27+00:00
**Cerrado:** 2025-06-16T13:50:31+00:00

**Milestone:** Documentación y Consistencia de Versiones

**Labels:** documentation, versions

Closes #19

---

## #19: Actualización de documentación y corrección de versiones
**Creado:** 2025-06-16T13:31:08+00:00
**Cerrado:** 2025-06-16T13:50:32+00:00

**Milestone:** Documentación y Consistencia de Versiones

**Labels:** documentation, versions

# Actualización de documentación y corrección de versiones

## Descripción

Se han realizado actualizaciones en la documentación del proyecto para corregir discrepancias entre las versiones documentadas y las versiones reales del código, así como para documentar cambios recientes verificables del historial de git.

## Cambios Realizados

### README.md
- **Corrección de versiones**: Actualizadas todas las versiones para coincidir con las definidas en `pom.xml`:
  - Java: 24 → 21
  - Spring Boot: 3.4.5 → 3.5.0
  - Spring Cloud: 2024.0.1 → 2025.0.0
  - Kotlin: 2.1.20 → 2.1.21
  - OpenAPI: 2.8.8 → 2.8.9
- **Agregada dependencia JSch**: Incluida la versión 0.1.55 para cliente SFTP
- **Mejorada información de configuración**: Agregados puertos específicos (8280 para app, 8761 para Eureka)

### CHANGELOG.md
- **Corrección de versiones**: Cambiadas todas las entradas para usar la versión real del proyecto `0.0.1-SNAPSHOT`
- **Documentación de cambios recientes**: Agregadas entradas para commits verificables:
  - 2025-06-16: Cambio en `book_duration` y eliminación de `docker-compose.yml`
  - 2025-05-20: Downgrade de versión de Java
  - 2025-05-20: Mejoras en documentación y dependencias

## Commits Relacionados

- `c000899` - Cambia book_duration por 0 si es null
- `ccfd61b` - Delete docker-compose.yml
- `94cc57e` - Downgrading Java version
- `68c1ad0` - feat(deps): update dependencies and improve documentation

## Tipo de Cambio

- [x] Documentación
- [x] Corrección de versiones
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Refactorización

## Impacto

- **Positivo**: Documentación actualizada y consistente con el código real
- **Sin impacto funcional**: Solo cambios en documentación

## Información Verificable

Todos los cambios están basados únicamente en:
- Versiones definidas en `pom.xml`
- Commits verificables del historial de git
- Configuración real en `bootstrap.yml`

## Notas

- No se inventaron fechas, versiones o cambios
- Se mantuvieron todas las entradas existentes del CHANGELOG con versiones corregidas
- Se documentaron solo cambios verificables del historial de git 

---

## #18: Downgrading Java version
**Creado:** 2025-05-20T12:07:09+00:00
**Cerrado:** 2025-05-20T12:07:31+00:00

**Milestone:** Update policy

**Labels:** enhancement

Sin descripción

---

## #17: feat(deps): update dependencies and improve documentation (#16)
**Creado:** 2025-05-20T11:49:07+00:00
**Cerrado:** 2025-05-20T11:49:21+00:00

**Milestone:** Update policy

**Labels:** documentation, enhancement

BREAKING CHANGE: Upgrade to Java 24 and Spring Boot 3.4.5

- feat(deps): update Java to version 24

- feat(deps): update Spring Boot to 3.4.5

- feat(deps): update Spring Cloud to 2024.0.1

- feat(deps): update Kotlin to 2.1.20

- feat(deps): update MySQL Connector to 9.3.0

- feat(deps): update OpenAPI to 2.8.8

- feat(cache): add Caffeine and Spring Boot Cache dependencies

- feat(docs): implement automated documentation system

- feat(docs): add CHANGELOG.md following Keep a Changelog format

- feat(docs): update README.md with badges and detailed documentation

- feat(ci): implement GitHub Pages documentation workflow

- feat(ci): add scripts for automated documentation generation

- perf(config): set open-in-view to false in bootstrap.yml

- chore(docker): update Dockerfiles to use Java 24

- chore(ci): improve GitHub Actions permissions and configuration

This commit closes #16

---

## #16: Actualización de Versiones y Mejoras en Documentación
**Creado:** 2025-05-20T11:44:16+00:00
**Cerrado:** 2025-05-20T11:49:22+00:00

**Milestone:** Update policy

**Labels:** documentation, enhancement

# Actualización de Versiones y Mejoras en Documentación

## Descripción
Se han realizado actualizaciones significativas en el proyecto, incluyendo actualizaciones de versiones, mejoras en la documentación y optimizaciones de configuración.

## Cambios Realizados

### Actualizaciones de Versiones
- Java actualizado a versión 24
- Spring Boot actualizado a 3.4.5
- Spring Cloud actualizado a 2024.0.1
- Kotlin actualizado a 2.1.20
- MySQL Connector actualizado a 9.3.0
- OpenAPI actualizado a 2.8.8

### Nuevas Dependencias
- Agregada dependencia de Caffeine para caché
- Agregada dependencia de Spring Boot Starter Cache

### Mejoras en Documentación
- Implementado sistema de documentación automática con GitHub Pages
- Agregado CHANGELOG.md siguiendo el formato Keep a Changelog
- Actualizado README.md con badges y documentación detallada
- Implementados scripts para generación automática de documentación:
  - `fetch_github_data.py`: Obtiene datos de issues y milestones
  - `generate_docs.py`: Genera documentación técnica
  - `generate_wiki.py`: Genera y actualiza la wiki del proyecto

### Optimizaciones
- Configurado `open-in-view: false` en bootstrap.yml
- Actualizado Dockerfile y Dockerfile.local para usar Java 24
- Mejorada la configuración de GitHub Actions para documentación

### Workflow de Documentación
- Implementado nuevo workflow para GitHub Pages
- Configurada generación automática de documentación
- Agregada integración con wiki del proyecto
- Configurados permisos necesarios para GitHub Actions

## Impacto
- Mejora en el rendimiento con las nuevas versiones
- Mejor mantenibilidad con documentación actualizada
- Optimización de recursos con configuración de caché
- Mayor transparencia en el desarrollo con CHANGELOG

## Próximos Pasos
- [ ] Verificar compatibilidad de las nuevas versiones en producción
- [ ] Monitorear el rendimiento con la nueva configuración de caché
- [ ] Revisar y actualizar la documentación generada
- [ ] Probar el nuevo workflow de documentación

## Labels
- enhancement
- documentation
- dependencies
- performance

## Milestone
2024.12.21

---

## #15: chore(dependencies): update Spring Boot Starter Parent version to 3.4.1
**Creado:** 2024-12-21T17:08:34+00:00
**Cerrado:** 2024-12-21T17:09:02+00:00

Updated the pom.xml file to change the Spring Boot Starter Parent version from 3.4.0 to 3.4.1. Removed unnecessary @Autowired annotation from WordPressController. Added originalJson field to OrderNoteWeb.
Updated OrderNoteService to include fullPayload.
Modified OrderNoteWebService to process JSON using JsonNode. Added fullPayload field to OrderNote.kt.

Closes #14

---

## #14: Actualizar versión de Spring Boot Starter Parent y realizar modificaciones en el código
**Creado:** 2024-12-21T17:04:58+00:00
**Cerrado:** 2024-12-21T17:09:03+00:00

**Labels:** documentation, enhancement

### Issue Title
Actualizar versión de Spring Boot Starter Parent y realizar modificaciones en el código

### Issue Description
Se han realizado varias actualizaciones y modificaciones en el código del proyecto `ETEREA.import-service` en los archivos `pom.xml`, `WordPressController.java`, `OrderNoteWeb.java`, `OrderNoteService.java`, `OrderNoteWebService.java` y `OrderNote.kt`.

### Detalles de los cambios:
- **Archivo:** `pom.xml`
  ```diff
  - <version>3.4.0</version>
  + <version>3.4.1</version>
  
  ### Tareas
1. **Actualizar dependencias:**
   - [x] Actualizar la versión de Spring Boot Starter Parent en el archivo `pom.xml` de `3.4.0` a `3.4.1`.

2. **Modificar `WordPressController.java`:**
   - [x] Eliminar la inyección de dependencia `@Autowired` y ajustar el constructor.

3. **Modificar `OrderNoteWeb.java`:**
   - [x] Agregar el campo `originalJson` para almacenar el JSON original de las notas de pedido.

4. **Modificar `OrderNoteService.java`:**
   - [x] Actualizar la lógica para incluir `fullPayload` en el método de guardado de notas de pedido.

5. **Modificar `OrderNoteWebService.java`:**
   - [x] Cambiar la forma en que se procesa el JSON para incluir `originalJson` en las notas de pedido.

6. **Modificar `OrderNote.kt`:**
   - [x] Agregar el campo `fullPayload` para almacenar el JSON completo de las notas de pedido.

---

## #13: Upgrading versions
**Creado:** 2024-12-05T21:08:52+00:00
**Cerrado:** 2024-12-05T21:09:12+00:00

Sin descripción

---

## #12: Upgrading versions
**Creado:** 2024-12-02T14:59:09+00:00
**Cerrado:** 2024-12-02T14:59:15+00:00

Sin descripción

---

## #11: Cambio de orderStatus de venta web
**Creado:** 2024-11-14T14:21:16+00:00
**Cerrado:** 2024-11-14T14:21:23+00:00

Sin descripción

---

## #10: Actualiza Versión del Conector de MySQL
**Creado:** 2024-10-22T16:40:40+00:00
**Cerrado:** 2024-10-22T16:40:48+00:00

Sin descripción

---

## #9: Upgrading versions
**Creado:** 2024-10-13T20:20:02+00:00
**Cerrado:** 2024-10-13T20:20:09+00:00

Sin descripción

---

## #8: Upgrading versiones
**Creado:** 2024-09-22T10:42:38+00:00
**Cerrado:** 2024-09-22T10:42:44+00:00

Sin descripción

---

## #7: Port changed
**Creado:** 2024-09-11T22:17:59+00:00
**Cerrado:** 2024-09-11T22:18:08+00:00

Sin descripción

---

## #6: Thining Dockerfile
**Creado:** 2024-09-08T17:57:32+00:00
**Cerrado:** 2024-09-08T17:57:41+00:00

Sin descripción

---

## #5: Upgrade versions
**Creado:** 2024-08-31T19:53:52+00:00
**Cerrado:** 2024-08-31T19:54:03+00:00

Sin descripción

---

## #4: Log added
**Creado:** 2024-08-22T07:55:48+00:00
**Cerrado:** 2024-08-22T07:55:56+00:00

Sin descripción

---

## #3: Bootstrap credentials erased
**Creado:** 2024-08-19T13:23:44+00:00
**Cerrado:** 2024-08-19T13:23:58+00:00

Sin descripción

---

## #2: Github Actions improved
**Creado:** 2024-08-13T09:05:08+00:00
**Cerrado:** 2024-08-13T09:05:12+00:00

Sin descripción

---

## #1: Eureka integration
**Creado:** 2024-04-28T14:55:33+00:00
**Cerrado:** 2024-04-28T14:55:39+00:00

Sin descripción

---

