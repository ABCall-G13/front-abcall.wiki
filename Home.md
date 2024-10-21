Aquí tienes un borrador para la wiki sobre las reglas de trabajo con Git y el uso de ramas siguiendo el patrón `feature/[CÓDIGO DE LA INCIDENCIA EN JIRA]`, junto con el flujo de trabajo basado en Gitflow:

---

# Reglas para el uso de ramas y commits en Git

## Estructura de Ramas

El flujo de trabajo que se sigue en este proyecto es **Gitflow**. A continuación, se describen las reglas para la creación y gestión de ramas.

### Tipos de ramas en Gitflow

1. **`main`**: Contiene la versión estable del código, lista para ser lanzada. Todas las versiones productivas deben estar en esta rama.
2. **`develop`**: Contiene el código en desarrollo. Esta rama es la que refleja el estado de los cambios que están en proceso de integración para la próxima versión.
3. **Ramas de soporte**:
   - **feature/[CÓDIGO DE LA INCIDENCIA EN JIRA]**: Estas ramas se utilizan para desarrollar nuevas características o resolver incidencias. Cada nueva funcionalidad o incidencia tiene su propia rama con el siguiente formato:
     - `feature/[CÓDIGO-DE-LA-INCIDENCIA]` donde `[CÓDIGO-DE-LA-INCIDENCIA]` es el identificador único de la incidencia o tarea en el sistema de gestión (JIRA).

   Ejemplo:
   ```
   feature/JIRA-1234
   ```

   - **`release/*`**: Ramas usadas para preparar versiones de lanzamiento.
   - **`hotfix/*`**: Ramas utilizadas para corregir bugs críticos en producción.
   - **`support/*`**: Ramas usadas para el mantenimiento de versiones pasadas.

## Reglas para los Commits

Todos los commits deben incluir el código de la incidencia correspondiente, seguido de una descripción clara del cambio realizado. El formato del mensaje de commit debe seguir las siguientes reglas:

### Formato del commit:

```
[JIRA-XXXX] Descripción clara del cambio
```

- `[JIRA-XXXX]`: El código de la incidencia (debe coincidir con el código de la rama).
- `Descripción clara del cambio`: Explica en pocas palabras lo que se hizo en ese commit.

### Ejemplo:

```
[JIRA-1234] Implementación de la lógica para el cálculo de descuentos
```

### Buenas prácticas:
- Cada commit debe ser atómico: incluir un cambio específico relacionado con la incidencia.
- Evitar commits muy grandes. Dividir los cambios en partes lógicas y comprensibles.
- Usar el presente en la descripción de los commits.

## Flujo de trabajo con Gitflow

1. **Iniciar una nueva feature:**
   - Asegurarse de que se está en la rama `develop`.
   - Crear una nueva rama para la feature desde `develop` siguiendo el formato `feature/[CÓDIGO-DE-LA-INCIDENCIA]`.

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/JIRA-1234
   ```

2. **Trabajar en la feature:**
   - Realizar los commits correspondientes, siguiendo el formato indicado.
   - Al terminar el desarrollo de la feature, realizar un `push` de la rama:

   ```bash
   git push origin feature/JIRA-1234
   ```

3. **Abrir un Pull Request (PR):**
   - Una vez completado el trabajo en la feature, abrir un PR desde la rama `feature/JIRA-1234` hacia la rama `develop`.

4. **Merge de la feature:**
   - Cuando la revisión del PR haya sido aprobada, se procede a hacer el merge a `develop`.

5. **Eliminación de la rama:**
   - Después de hacer el merge, eliminar la rama remota y local de la feature.

   ```bash
   git branch -d feature/JIRA-1234
   git push origin --delete feature/JIRA-1234
   ```

---

Con estas reglas, se asegura la consistencia en el manejo de ramas y commits, facilitando el rastreo de incidencias y la colaboración en equipo.

Si necesitas ajustes o más detalles, ¡avísame!