# ADR-017: SPQR-INTELL Platform Nomenclature

## Estado

Accepted

## Contexto

SPQR-INTELL necesita nombres funcionales estables para comunicar sus capacidades sin acoplar la arquitectura a las herramientas que se utilicen en cada capa. La documentación debe poder reflejar cambios de implementación sin cambiar la identidad funcional.

## Decisión

Adoptar la nomenclatura SPQR-INTELL definida en [10-platform-nomenclature.md](../10-platform-nomenclature.md). Los nombres romanos representan capacidades, no herramientas:

- CASTRUM: infraestructura base.
- SPECULATOR: inteligencia de endpoints.
- VIGILES: detección de red.
- PRAETORIUM: plataforma de datos y SIEM.
- CENTURIO: motor de detección.
- TRIBUNUS: respuesta a incidentes.
- LEGATUS: SOAR.
- CONSILIUM: inteligencia artificial multiagente.
- IMPERIUM: gobierno, controles y MSSP.

CONSILIUM utiliza los nombres funcionales OPTIO, EXPLORATOR, ARCHITECTUS, SCRIBA y TABULARIUS para sus agentes.

## Consecuencias

- La documentación de arquitectura presentará primero la capacidad y después su implementación.
- Los nombres de herramientas y reglas de detección se mantendrán explícitos; no se sustituirán por nombres romanos.
- Los cambios de implementación no alteran por sí solos la nomenclatura.
- Los cambios funcionales o de nomenclatura requieren revisión arquitectónica y actualización de la documentación dependiente.

## Fuente de Verdad

[10-platform-nomenclature.md](../10-platform-nomenclature.md)
