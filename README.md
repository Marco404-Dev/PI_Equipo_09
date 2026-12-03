<h1 align="center"> YakuToring</h1>

<p align="center">
  <strong>Monitoreo IoT, análisis físico y estimación de oxígeno disuelto mediante machine learning</strong><br>
  Manglares de Tumbes, Perú
</p>

<p align="center">
  Equipo 09 · Proyecto Integrador 2026-II<br>
  Universidad Peruana Cayetano Heredia
</p>

<p align="center">
  <a href="#proyecto">Proyecto</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#modelo">Modelo de OD</a> ·
  <a href="#servicios">App y avisos</a> ·
  <a href="#estado">Avances</a> ·
  <a href="#ods">ODS</a> ·
  <a href="#equipo">Equipo</a>
</p>

**YakuToring** integra el monitoreo de temperatura, pH, conductividad y presión atmosférica con el análisis físico de oxígeno disuelto (OD) y su estimación mediante aprendizaje automático. El manglar de Tumbes motiva el desarrollo; el desempeño predictivo local se estudió en laboratorio.

> **Estado (02/12/2026):** prototipo experimental. La plataforma dispone de registro, interfaz web y motor predictivo; el CatBoost v3 local se desarrolló por separado y su integración con la aplicación está pendiente. El panel de equilibrio físico está en revisión. No se ha demostrado precisión en manglar ni autonomía o protección certificadas.

<p align="center">
  <img src="recursos/imagenes/yakutoring2.gif" alt="Animación conceptual histórica de YakuToring" width="1000">
</p>

*Animación conceptual histórica; no representa necesariamente el despliegue vigente ni datos reales.*

<a id="proyecto"></a>
## El proyecto

El oxígeno disuelto es relevante para la respiración de organismos acuáticos y el estudio de ecosistemas costeros como los manglares de Tumbes. YakuToring explora una alternativa de monitoreo que aprovecha cuatro sensores para obtener una estimación experimental del OD, sin sustituir automáticamente una sonda directa.

### Objetivo general propuesto

Desarrollar un prototipo de monitoreo multiparamétrico que estime oxígeno disuelto mediante aprendizaje automático con información física y analice cómo las condiciones medidas modifican el oxígeno de equilibrio, para apoyar el estudio de la oxigenación en manglares, con evaluación experimental en laboratorio.

| Objetivo específico | Resultado |
|---|---|
| Adquirir variables | Temperatura del agua (°C), pH, EC (mS/cm) y presión atmosférica (hPa). |
| Analizar condiciones físicas | Calcular OD de equilibrio y comparar escenarios explícitos. |
| Estimar OD | Regresión supervisada CatBoost; evaluar frente a Hach. |
| Comunicar resultados | Visualizar y exportar entradas, unidades, origen, versión y resultados. |

<a id="arquitectura"></a>
## Arquitectura del sistema

```mermaid
flowchart LR
 S["DS18B20 · pH · EC/TDS · BME280"] --> T["Heltec V4 emisor"]
 T -->|LoRa| R["Heltec V4 receptor"]
 R -->|USB serial| P["PC / agente"]
 P --> B["Backend y registro"]
 B --> M["CatBoost: OD estimado"]
 B --> F["Benson-Krause: OD de equilibrio"]
 M --> A["Panel web e historial"]
 F --> A
 H["Hach: referencia de laboratorio"] --> E["Evaluación"]
 M --> E
```

El ESP32 adquiere y transmite; la inferencia del software se ejecuta en computadora/backend. No se afirma que el CatBoost completo esté desplegado en el ESP32. El Hach se utiliza para obtener etiquetas y contrastar predicciones, no como entrada durante la inferencia.

<a id="modelo"></a>
## Machine learning y evaluación

Se exploraron CNN y MLP en etapas previas; el modelo local actual es CatBoost con información física y adaptación de estructuras entrenadas en Florida. V3 combina un modelo local y cuatro reajustes de hojas; el artefacto fusionado tiene 2020 árboles. La interfaz pública recibe cuatro sensores, y la transformación interna genera siete características.

La evaluación local admite 18 de 49 filas manuscritas, con tres reservas por foto. Las cifras corresponden al desarrollo exploratorio comunicado en la guía del 01/12/2026:

| Modelo | MAE | RMSE | Máximo observado |
|---|---:|---:|---:|
| Referencia física | 0,3943 | 0,6151 | 1,7009 |
| CatBoost v3 | 0,3400 | 0,5543 | 1,7100 |
| V3 calibrado | 0,3975 | 0,5602 | 1,5806 |
| Random Forest anterior | 0,3508 | 0,5430 | 1,6736 |

Unidades: mg/L. V3 prioriza MAE y el calibrado menor error máximo observado; R² calibrado ≈ 0,019. Las observaciones no están demostradas como recipientes independientes; no se garantiza ese error para nuevas condiciones. Los artefactos originales v3 aún deben recuperarse para reproducir y desplegar sus resultados. No son las métricas del UPCH V1 de la aplicación.

### OD de equilibrio y OD estimado

Benson-Krause calcula una referencia de equilibrio con el aire, no la concentración real ni un máximo absoluto. Una comparación simulada a 35 g/kg y 1 atm da 6,7721 mg/L a 25 °C y 6,2366 mg/L a 30 °C (−7,91 %). La proxy EC-salinidad tiene supuestos no verificados localmente. Una menor solubilidad no demuestra pérdida real de OD, hipoxia ni diagnóstico ecológico.

**[Modelo, fundamento físico, resultados y sustentación](Proyecto/Modulo%20Software/Modelo_OD_y_sustentacion.md)**

<a id="servicios"></a>
## Aplicación y servicios

El código está en [YakuToring](https://github.com/Marco404-Dev/YakuToring). Contempla interfaz React, backend Node, inferencia Python, recepción serial/HTTPS, sesiones y registro SQLite, integración de WhatsApp y configuración de Render/Vercel. Su ejecución efectiva en producción y la entrega de avisos deben comprobarse; el almacenamiento temporal de Render exige respaldo de las capturas. La integración del panel de equilibrio se encuentra en [PR #3](https://github.com/Marco404-Dev/YakuToring/pull/3), aún en revisión.

<a id="estado"></a>
## Avances y evidencias

| Bloque | Estado |
|---|---|
| Sensores y LoRa | Pruebas históricas de transmisión y recepción; repetir con montaje actual. |
| Software y registro | Código existente, con verificaciones históricas. |
| Modelo local v3 | Resultados exploratorios documentados; integración y reproducción pendientes. |
| Equilibrio físico | Cálculo y panel en rama de desarrollo; revisión de integración pendiente. |
| Boya y energía | Diseño mecánico disponible; estanqueidad, autonomía y carga solar requieren evidencia física. |
| Manglar | Aplicación futura; precisión requiere referencia coincidente en campo. |

- [Módulos del prototipo](Proyecto/readme.md).
- [Plan de pruebas](Proyecto/Plan_de_pruebas.md) y [registro de evidencias](Proyecto/Registro_de_evidencias.md).
- [Entregables académicos](Proyecto%20Integrador/Entregables/readme.md).
- [Tablero del equipo](https://github.com/users/Marco404-Dev/projects/1).

La viabilidad técnica y económica se evalúa con evidencias de integración, costo total y mantenimiento. No se declara certificación IP68, ahorro ni TRL alcanzado sin pruebas.

<a id="ods"></a>
## Relación con los ODS

<p align="center">
  <img src="recursos/imagenes/yakutoring_ods.gif" alt="YakuToring y su relación con los ODS 6, 9, 13, 14 y 15" width="1000">
</p>

El proyecto relaciona su propuesta con las siguientes metas. Esta alineación expresa su orientación; el aporte efectivo dependerá de los resultados y del uso del sistema.

| ODS | Meta específica |
| :---: | :---: |
| **ODS 6: Agua Limpia** | **Meta 6.6:** De aquí a 2030, proteger y restablecer los ecosistemas relacionados con el agua, incluidos los humedales y estuarios. |
| **ODS 9: Industria e Innovación** | **Meta 9.5:** Aumentar la investigación científica y mejorar la capacidad tecnológica de los sectores industriales y de investigación. |
| **ODS 13: Acción por el Clima** | **Meta 13.1:** Fortalecer la resiliencia y la capacidad de adaptación a los riesgos relacionados con el clima y los desastres naturales. |
| **ODS 14: Vida Submarina** | **Meta 14.2:** De aquí a 2020, gestionar y proteger sosteniblemente los ecosistemas marinos y costeros para evitar efectos adversos significativos. |
| **ODS 15: Ecosistemas Terrestres** | **Meta 15.1:** Asegurar la conservación y el uso sostenible de los ecosistemas terrestres y los ecosistemas interiores de agua dulce. |

<a id="equipo"></a>
## Equipo

Somos el **Equipo 09 de Proyecto Integrador 2026-II**, de la **Universidad Peruana Cayetano Heredia**. Integramos Ingeniería Ambiental, Ingeniería Informática e Ingeniería Industrial para desarrollar una propuesta con impacto social, tecnológico y ambiental.

<p align="center">
  <img src="recursos/imagenes/equipo.png" alt="Fotografía del Equipo 09" width="500"><br>
  <em>Equipo 09 · Proyecto Integrador 2026-II</em>
</p>

| Foto | Nombre | Rol | Intereses |
|------|--------|-----|-----------|
| <img src="recursos/imagenes/result_RUTH.png" width="90"/> | **Ruth Elizabeth Atiro Cobeñas** | Líder del equipo | Innovación social, sostenibilidad |
| <img src="recursos/imagenes/result_SHEY.png" width="90"/> | **Sheila Rocío Calla Mamani** | Responsable de investigación | Gestión ambiental, desarrollo comunitario |
| <img src="recursos/imagenes/result_BENEDICT.png" width="90"/> | **Benedict Mattew Quispe Paniagua** | Integración Hardware y Software | Computación en la nube, desarrollo web, redes y desarrollo de software |
| <img src="recursos/imagenes/result_MARCO.png" width="90"/> | **Marco Antonio Ancco Quispe** | Programador y Modelador | Programación, análisis de datos y simulación |
| <img src="recursos/imagenes/result_Ivana.png" width="90"/> | **Ivana Francesca Gygax Malca** | Investigadora | Documentación y validación |

## Referencias científicas

- [1] Instituto del Mar del Perú (IMARPE), Informes de evaluación poblacional de concha negra y calidad del medio acuático en la Región Tumbes, Callao, Perú: IMARPE, 2020.
- [2] R. B. Baird, A. D. Eaton, and E. W. Rice, Eds., Standard Methods for the Examination of Water and Wastewater, 23rd ed. Washington, DC, USA: American Public Health Association (APHA), 2017.
- [3] Ministerio del Ambiente (MINAM), Estándares de Calidad Ambiental (ECA) para Agua, Decreto Supremo N° 004-2017-MINAM, Lima, Perú, 2017.
- [4] K. Takahashi and A. Martínez, "El Niño, cambio climático, y el ecosistema de manglares de Tumbes," Instituto Geofísico del Perú (IGP), Lima, Perú, Tech. Rep., 2015.
- [5] Y. Zhi et al., "Prediction of dissolved oxygen in water based on machine learning," Scientific Reports.
- [6] SERNANP, Plan Maestro del Santuario Nacional Los Manglares de Tumbes (2016-2020), Servicio Nacional de Áreas Naturales Protegidas por el Estado, Lima, Perú, 2016.

*Referencias conservadas del documento del equipo. La referencia [5] requiere completar año, volumen, identificador del artículo y DOI o enlace.*
