# Verificación final, demostración y presupuesto

**Equipo 09 · Registro por completar con evidencias reales.**

| Ensayo | Procedimiento y evidencia | Estado |
|---|---|---|
| V01 — EC | Solución patrón 1413 µS/cm, registrar temperatura, voltaje, EC original y corrección; comprobar patrón independiente y rango de uso. | Pendiente de registro definitivo |
| V02 — LoRa | Registrar secuencias emitidas/recibidas, duración, distancia, obstáculos y paquetes faltantes. | Repetir montaje vigente |
| V03 — Cadena | Registrar cuatro entradas, origen, trama recibida, timestamp real, modelo, salida y captura de interfaz. | Pendiente de evidencia vigente |
| V04 — Equilibrio | Comparar escenario 25 y 30 °C, 35 g/kg y 1013,25 hPa. Debe reproducir 6,772116 y 6,236598 mg/L. | 3 pruebas unitarias físicas aprobadas en copia aislada; UI pendiente |
| V05 — Modelo v3 | Recuperar CBM/JOBLIB y transformación original, validar hashes, predicciones y métricas por foto; identificar rangos reales. | Bloqueado por artefactos faltantes |
| V06 — Estanqueidad | Ensayar carcasa sin electrónica energizada; documentar filtraciones y sellos antes de exposición al agua. | Pendiente de evidencia |
| V07 — Energía | Medir voltaje/corriente con carga y luz, registrar capacidad, consumo y duración. | Pendiente de evidencia |
| V08 — Pantanos de Villa | Solo con permiso y protección comprobada: prueba corta de lectura, transmisión y registro. Recuperar boya. | Futuro / por coordinar |
| V09 — Precisión de campo | Referencia Hach apta y simultánea en sitio, muestras fuera de entrenamiento. | Futuro |

Una visita corta no acredita precisión, autonomía ni IP68. No usar umbrales ecológicos como diagnóstico validado.

## Presupuesto (PEN)

Completar con cotizaciones/comprobantes reales y cantidad utilizada; no atribuir un ahorro hasta comparar costo total y mantenimiento.

| Componente | Cantidad | Costo unitario S/ | Subtotal S/ | Evidencia |
|---|---:|---:|---:|---|
| Heltec WiFi LoRa 32 V4 | 2 | | | |
| DS18B20 | 1 | | | |
| Módulo pH | 1 | | | |
| Módulo EC/TDS | 1 | | | |
| BME280 | 1 | | | |
| PCB, conectores y reguladores | | | | |
| Batería y alimentación | | | | |
| Panel solar y control de carga | | | | |
| Material e impresión de boya | | | | |
| Sellado y protección | | | | |
| Receptor/PC y comunicaciones | | | | |
| Calibración, mantenimiento y reposición | | | | |
| **Total** | | | | |

## Registro de demostración

Fecha y hora real; responsable; lugar; firmware; modelo y versión; EC/unidades; número de paquetes; OD estimado; OD de referencia solo si fue medido y coincide; origen (en vivo/reproducción/simulación); evidencia y resultado. No completar casillas mediante suposición.

[Plan previo](Plan_de_pruebas.md) · [Sustentación](Modulo%20Software/Modelo_OD_y_sustentacion.md) · [PR de software](https://github.com/Marco404-Dev/YakuToring/pull/3).
