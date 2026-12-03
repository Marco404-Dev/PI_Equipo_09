# Arquitectura y estado de YakuToring

**Equipo 09 · Actualización 02/12/2026**

```mermaid
flowchart TD
 S["Temperatura del agua · pH · EC · presión atmosférica"] --> TX["Heltec V4 transmisora"]
 TX -->|LoRa| RX["Heltec V4 receptora"]
 RX -->|USB serial| PC["Computadora / agente"]
 PC --> B["Backend y registro"]
 B --> M["Motor predictivo CatBoost"]
 B --> F["OD de equilibrio: panel en revisión"]
 M --> APP["Interfaz web"]
 F --> APP
 H["Hach: referencia experimental"] --> V["Evaluación de error"]
 M --> V
```

El enlace LoRa y la recepción serial cuentan con verificaciones históricas; el montaje vigente requiere evidencia nueva. El software de registro e inferencia está en [YakuToring](https://github.com/Marco404-Dev/YakuToring). No se declara ejecución del modelo en el ESP32. Las configuraciones de nube no prueban disponibilidad actual.

El panel físico está en [PR #3](https://github.com/Marco404-Dev/YakuToring/pull/3). Se calcula equilibrio con aire, no OD real. El modelo local v3 de 2020 árboles requiere recuperar sus artefactos para integrarlo; no confundir con UPCH V1. Ver [sustento experimental](Modulo%20Software/Modelo_OD_y_sustentacion.md).

## Límites de uso

Verificar pines, calibración, unidades y simultaneidad; no imputar lecturas inválidas. Mantener EC anotada, sin reconvertir desde TDS. Verificar compensación a 25 °C y supuestos de salinidad. La evaluación local no demuestra precisión de campo, autonomía ni estanqueidad.

El diseño conceptual original se conserva en el historial y en [caja negra y matriz morfológica](../Proyecto%20Integrador/Talleres/CajaNegra_EsquemaFunciones_MatrizMorfologica.md). Consultar [inventario](Componentes.md), [plan de pruebas](Plan_de_pruebas.md) y [evidencias](Registro_de_evidencias.md).
