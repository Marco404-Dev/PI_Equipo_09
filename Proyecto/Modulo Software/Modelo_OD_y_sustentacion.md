# YakuToring — modelo de OD y sustento experimental

**Equipo 09 · Proyecto Integrador 2026-II · Actualización 02/12/2026**

## Objetivo propuesto para la etapa actual

Desarrollar un prototipo de monitoreo multiparamétrico que estime oxígeno disuelto mediante aprendizaje automático con información física y analice cómo las condiciones medidas modifican el oxígeno de equilibrio, para apoyar el estudio de la oxigenación en manglares, con evaluación experimental en laboratorio.

- Adquirir temperatura del agua (°C), pH, conductividad (mS/cm) y presión atmosférica (hPa).
- Calcular OD de equilibrio como referencia física aproximada y comparar condiciones declaradas.
- Estimar OD real con aprendizaje supervisado y contrastarlo con un instrumento Hach.
- Visualizar y exportar resultados diferenciando medición, cálculo y estimación.

## Arquitectura

```mermaid
flowchart TD
  S["Cuatro sensores"] --> TX["Heltec emisor"]
  TX -->|LoRa| RX["Heltec receptor"]
  RX -->|USB serial| PC["PC / agente de recepción"]
  PC --> R["Registro y backend"]
  R --> F["Benson-Krause: OD de equilibrio"]
  R --> M["CatBoost: OD estimado"]
  F --> UI["Aplicación y exportación"]
  M --> UI
  H["Hach: OD medido de referencia"] --> E["Evaluación del error"]
  M --> E
```

El Hach es etiqueta durante entrenamiento y referencia de evaluación; no es entrada de inferencia. El entrenamiento ocurre en computadora y el backend usa el modelo exportado. No se afirma ejecución del CatBoost completo en ESP32. LoRa entre placas no equivale a LoRaWAN.

## Fundamento físico y ambiental

La ecuación Benson-Krause estima la concentración de OD en equilibrio con el aire en función de temperatura, salinidad y presión. No es OD real ni máximo absoluto. La proxy de salinidad desde EC exige supuestos de composición marina y conductividad específica a 25 °C no comprobados localmente. El pH no interviene directamente en la ecuación.

Ejemplo **simulado**, a 35 g/kg y 1013,25 hPa: 25 °C → 6,7721 mg/L; 30 °C → 6,2366 mg/L; diferencia −0,5355 mg/L (−7,91 %). Menor solubilidad puede contribuir a una disponibilidad insuficiente de oxígeno, pero no demuestra hipoxia, pérdida real de OD ni salud del ecosistema. El déficit calculado con OD de ML sigue siendo estimado.

## Datos y modelo local

La guía de desarrollo del 01/12/2026 registra 31 163 observaciones históricas de Apalachicola Bay (Florida, 2022–2023) como base de transferencia. De 49 filas manuscritas del laboratorio se admitieron 18 completas y legibles; se excluyeron 31. Se reservó una foto de tres en cada ronda. No se confirmó independencia entre recipientes, horario, simultaneidad ni modelo/calibración exactos del Hach. No se inventaron etiquetas ni se usaron códigos A/B/C como predictores.

CatBoost v3 combina 220 árboles locales (50 %) y cuatro reajustes de estructuras Florida de 450 árboles (12,5 % cada uno), total 2020 árboles. Cuatro sensores públicos se transforman en siete características internas. La variante calibrada ajusta la salida con un desplazamiento aprendido en reservas internas limitado a ±0,25 mg/L; no es calibración física del instrumento.

### Resultados de desarrollo comunicados (18 predicciones reservadas)

| Procedimiento | MAE (mg/L) | RMSE (mg/L) | Máximo observado (mg/L) |
|---|---:|---:|---:|
| Referencia física | 0,3943 | 0,6151 | 1,7009 |
| CatBoost v3 | 0,3400 | 0,5543 | 1,7100 |
| V3 calibrado | 0,3975 | 0,5602 | 1,5806 |
| Random Forest anterior | 0,3508 | 0,5430 | 1,6736 |

V3 se conserva por menor MAE; el modo error_maximo reduce el máximo observado, aunque empeora MAE y RMSE. R² calibrado ≈ 0,019; 12 de 18 errores dentro de ±0,5 mg/L. Peor caso F2-03: Hach 6,16 y predicción reservada 7,7406 mg/L. Estas cifras son diagnóstico exploratorio reportado, no validación independiente ni garantía para nuevas muestras. Los artefactos originales v3 y predicciones reservadas todavía deben incorporarse y reproducirse; no confundir con el modelo experimental UPCH V1 de la plataforma ni atribuirle estas cifras.

## Repositorio de software y evidencias

- [Aplicación y código YakuToring](https://github.com/Marco404-Dev/YakuToring).
- [Integración física y panel en revisión](https://github.com/Marco404-Dev/YakuToring/pull/3): cálculo de equilibrio, comparación, controles y exportación. No implica publicación en producción.
- [Evaluación multimodelo NOAA](https://github.com/Marco404-Dev/YakuToring/blob/main/RESULTADOS_SWMP.md): evidencia histórica de Rookery Bay y Jobos Bay separada de la evaluación local v3.
- [Verificaciones históricas del software](https://github.com/Marco404-Dev/YakuToring/blob/main/VERIFICACION.md).
- [Plan de pruebas](../Plan_de_pruebas.md) y [registro de evidencias](../Registro_de_evidencias.md).

| Requisito | Evidencia disponible / necesaria | Estado |
|---|---|---|
| Adquisición y LoRa | Pruebas históricas de recepción; registrar montaje vigente y paquetes | Verificado históricamente; repetir en montaje actual |
| Registro e inferencia | Código de la plataforma; capturas con entradas y versión | Implementación existente; integración v3 pendiente |
| Análisis físico | Ejemplo numérico y código en PR #3 | Comprobación aislada; prueba completa pendiente |
| Error local v3 | Guía de desarrollo, resultados arriba | Reportado; reproducibilidad pendiente de artefactos |
| Energía y estanqueidad | Ensayos de carga, autonomía y carcasa sin electrónica energizada | Pendiente de evidencia |
| Campo | Comparación simultánea de sensores y referencia en sitio | Futuro |
| Costos | Inventario, comprobantes, mantenimiento y receptor | Pendiente de consolidación |

## Demostración y defensa

Mostrar sensores → Heltec → LoRa → receptor → registro → inferencia → resultado, identificando origen de cada dato. Si falla la conexión, usar un registro anterior rotulado como reproducción; las simulaciones no son mediciones. Mostrar un caso favorable y el peor error, no solo ejemplos de entrenamiento.

La aplicación al manglar motiva el proyecto. Una visita comprueba funcionamiento, no precisión predictiva: transportar agua puede alterar OD. Una futura validación en sitio debe utilizar referencia apta, simultánea y datos fuera del ajuste. No declarar IP68, autonomía, ahorro económico ni TRL alcanzado sin evidencia.

**Aporte:** integrar adquisición, comunicación, referencia física y estimación experimental de OD en un prototipo reproducible, con controles de condiciones de uso y evaluación local frente al Hach.

## Fuentes

- [USGS: dissolved oxygen](https://www.usgs.gov/water-science-school/science/dissolved-oxygen-and-water).
- [USGS DOTABLES](https://water.usgs.gov/water-resources/software/DOTABLES/).
- [Benson y Krause (1984)](https://doi.org/10.4319/lo.1984.29.3.0620).
- [EPA: medición de OD en campo](https://www.epa.gov/quality/field-measurement-dissolved-oxygen).
- [NOAA NERRS SWMP](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.nodc%3ANERRS-SWMP).

Base documental interna: plan de integración revisión 2 y guía de exposición del 01/12/2026. La revisión de objetivos es propuesta de alineación, no modificación acreditada de requisitos oficiales.
