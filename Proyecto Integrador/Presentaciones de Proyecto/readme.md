# Sustentación final — YakuToring

**Equipo 09 · Proyecto Integrador 2026-II**

Propuesta de secuencia para actualizar la presentación, sin sustituir los archivos originales del equipo. El alcance y las cifras provienen de la guía de desarrollo del 01/12/2026.

| Diapositiva | Contenido y evidencia |
|---|---|
| 1. Problema | Monitoreo de oxigenación en ecosistemas acuáticos; manglares de Tumbes como motivación. |
| 2. Objetivo | Adquisición de cuatro variables, referencia física y estimación experimental de OD. |
| 3. Arquitectura | Sensores → Heltec → LoRa → receptor → PC/backend → aplicación. |
| 4. Hardware | Componentes y montaje real, fotos del PCB y boya; identificar partes pendientes de verificación. |
| 5. Fundamento físico | Equilibrio con aire frente a OD real; simulación 25→30 °C, 35 g/kg, 1 atm: −7,91 %. |
| 6. Machine learning | CatBoost v3: 220 árboles locales + 4 × 450 reajustados de Florida; 4 entradas, 7 características internas. |
| 7. Laboratorio | 49 filas transcritas, 18 admitidas, 31 excluidas, reserva por foto; Hach como referencia. |
| 8. Resultados | V3: MAE 0,3400; calibrado: MAE 0,3975, RMSE 0,5602, máximo 1,5806 mg/L, R² ≈ 0,019. |
| 9. Demostración | Mostrar cadena real; identificar modelo cargado y procedencia. No presentar UPCH V1 como v3. |
| 10. Viabilidad | Inventario, presupuesto pendiente de consolidación, evidencia de energía y protección. |
| 11. Límites y cierre | Sin validación independiente de campo. El aporte es la integración y evaluación reproducible. |

## Preguntas esenciales

**¿Por qué Hach?** Referencia medida para aprender y comprobar el error; no entrada de inferencia.

**¿Por qué CatBoost calibrado si el MAE aumenta?** Reduce el máximo observado de 1,7100 a 1,5806 mg/L. No mejora todas las métricas ni garantiza un límite futuro.

**¿La ecuación predice OD real?** No; calcula equilibrio físico bajo supuestos de temperatura, salinidad y presión.

**¿Funciona en el manglar?** Se puede investigar su uso, pero se requiere comparación simultánea con referencia en sitio y evaluación independiente para afirmar precisión.

**¿Qué aporta el sistema?** Integra adquisición, comunicación, referencia física, estimación y controles de condiciones de uso.

[Documento de sustentación y tabla completa](../../Proyecto/Modulo%20Software/Modelo_OD_y_sustentacion.md) · [Aplicación](https://github.com/Marco404-Dev/YakuToring) · [Integración en revisión](https://github.com/Marco404-Dev/YakuToring/pull/3).

No afirmar una demo en vivo si se usa reproducción; no atribuir las cifras de v3 al modelo actualmente cargado. Los modelos originales v3 deben recuperarse y verificarse antes de integrar.
