# CASTRUM: Respaldos y recuperación

## Estado

```text
Política de referencia documentada; configuración y objetivos finales pendientes
```

## Alcance

Definir cómo proteger y recuperar los datos persistentes de PRAETORIUM, TRIBUNUS, CASTRUM y demás capacidades SPQR-INTELL. La política es una referencia de diseño; faltan la selección de servicios cloud, la configuración ejecutable y la validación de objetivos por servicio.

## Requisitos y límites vigentes

- La estrategia operativa será Cloud First; la selección entre AWS y GCP sigue pendiente.
- Se evalúa ofrecer a futuro una modalidad on-premise para clientes con restricciones de uso de la nube. No está aprobada; la elección entre almacenamiento cloud y un destino administrado por el cliente, como NAS, depende de la modalidad y debe definirse por separado.
- Los datos respaldados pueden contener telemetría, evidencias y datos personales, por lo que aplican los controles de privacidad y retención.
- No hay un RPO/RTO final aprobado en este documento. CASTRUM usa como referencias de diseño un RPO máximo de 24 horas y un RTO de 4 horas; no son SLA ni se consideran alcanzados hasta definir el alcance por servicio y validarlos mediante pruebas de recuperación.
- La estimación de almacenamiento de respaldos, transferencia y recuperación debe mantenerse separada de la capacidad de datos activos y reflejar las copias, frecuencia y retención requeridas para esos objetivos.
- Los respaldos deben residir fuera del host y volumen primarios, con permisos separados y protección contra eliminación o modificación no autorizada. El servicio, la cuenta/proyecto y la ubicación exactos siguen pendientes.
- Para la primera modalidad Cloud First, se requiere un destino independiente en cloud. En una eventual modalidad on-premise, el destino deberá estar separado del host y del volumen primario y bajo controles acordados con el cliente; no se ha seleccionado ni aprobado NAS.
- La retención de respaldos debe respetar la política aprobada por tenant y las obligaciones aplicables; no se adopta un periodo universal para todas las copias.

## Datos y política de referencia

| Conjunto de datos | Nivel de recuperación | Política de referencia |
|---|---|---|
| Configuración necesaria para reconstruir CASTRUM, redes y servicios | Crítico | Versionar los cambios aprobados y generar una copia periódica del repositorio y de la configuración no reconstruible; respaldar diariamente y después de cambios relevantes. |
| OpenSearch, alertas y datos operativos requeridos de Wazuh | Crítico | Respaldo completo semanal y un punto recuperable al menos cada 24 horas. Usar incrementales solo si el mecanismo los soporta y se valida su restauración; de lo contrario, realizar copias completas diarias. |
| Casos, artefactos y evidencia de TheHive/Cortex | Crítico | Respaldo completo semanal y un punto recuperable al menos cada 24 horas. Aplicar retención por tenant y preservar la integridad y trazabilidad de la evidencia. |
| Base de datos y material de recuperación de Step-CA | Crítico | Copia diaria y después de cambios relevantes, con acceso separado y procedimiento probado para recuperar certificados y la autoridad. |
| Reglas de CENTURIO y workflows de LEGATUS | Importante | Mantener en control de versiones; respaldar el repositorio y verificar que se puedan recuperar versiones aprobadas y dependencias necesarias. |
| Datos de CONSILIUM/RAG, auditoría y observabilidad | Por clasificar | Determinar persistencia, respaldo, retención y prioridad al decidir los componentes y la política de datos. No asumir tecnología RAG seleccionada. |
| Cachés, temporales y resultados regenerables | Temporal | No son prioridad de recuperación solo si se confirma que no contienen la única copia de eventos, evidencia o resultados requeridos. |

La frecuencia propuesta y los objetivos de referencia deben validarse para cada componente, con pruebas end-to-end. El respaldo no se considera exitoso hasta comprobar integridad y posibilidad de restauración.

## Controles para respaldos

- Mantener copias en un destino separado del host, volumen y credenciales de producción; evaluar una cuenta/proyecto o dominio administrativo independiente.
- Cifrar los datos durante transferencia y almacenamiento. Definir custodia y recuperación de las llaves sin depender de una copia inaccesible durante la recuperación.
- Aplicar mínimo privilegio y separación de funciones a creación, lectura, restauración y eliminación de copias.
- Evaluar inmutabilidad, protección contra borrado, aislamiento por tenant y replicación entre zonas o regiones según el riesgo y costo.
- Documentar el alcance, frecuencia, retención, ubicación, responsable y mecanismo de cada respaldo.
- Asegurar que la eliminación de datos por vencimiento de retención cubra también las copias conforme a la política aprobada y los límites técnicos del proveedor.
- Registrar resultado, errores, integridad, volumen, duración y ubicación de cada ejecución, sin exponer secretos ni datos más allá de lo necesario.

## Recuperación y pruebas

1. Autorizar el ejercicio o declarar el incidente, identificar tenants y servicios afectados y seleccionar un punto de recuperación válido.
2. Provisionar o validar el entorno de recuperación y sus identidades, redes, certificados y secretos conforme a los procedimientos aprobados.
3. Restaurar los servicios en orden de dependencia: configuración y material de recuperación de CASTRUM, datos de PRAETORIUM y TRIBUNUS, y después integraciones y capacidades dependientes.
4. Validar integridad, permisos, separación por tenant, certificados, consultas, acceso a casos e ingesta antes de reanudar la operación.
5. Medir RPO y RTO reales desde el inicio del incidente hasta la disponibilidad verificada; documentar desviaciones y acciones correctivas.

La topología de CASTRUM plantea pruebas de restauración al menos mensuales para validar las referencias de RPO máximo de 24 horas y RTO de 4 horas. La frecuencia y alcance finales se aprobarán por servicio. Las pruebas deben usar datos y accesos controlados y no exponer información de clientes.

## Temas por definir antes de producción

- Proveedor, región, servicio y cuenta/proyecto de respaldo, y separación frente al entorno primario.
- Modelo de operación, responsabilidades y destino de respaldo para una eventual oferta on-premise a clientes con restricciones de nube.
- Retención, inmutabilidad, replicación y costos de cada tipo de copia por tenant.
- Alcance y método de respaldo consistente para OpenSearch, Wazuh, TheHive, Cortex, Step-CA y CONSILIUM.
- RPO/RTO definitivos por servicio, prioridad de recuperación y criterios de aceptación medibles.
- Procedimiento de recuperación granular y de eliminación de datos en respaldos.
- Roles, responsables, automatización, monitoreo y custodia de llaves.
- Calendario, evidencia y responsables de ejercicios de recuperación.

## Referencias

- [Technology Stack](../architecture/01-technology-stack.md)
- [Topología de plataforma](01-platform-topology.md)
- [Estrategia Cloud First](../architecture/adr/ADR-016-cloud-first-strategy.md)
- [Privacidad y protección de datos](../architecture/06-privacy-and-data-protection.md)
- [Almacenamiento](03-storage.md)