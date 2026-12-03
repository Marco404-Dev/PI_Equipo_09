# Módulo software

La implementación se mantiene en el [repositorio YakuToring](https://github.com/Marco404-Dev/YakuToring). La documentación de sustento se encuentra en [Modelo de OD y sustentación](Modelo_OD_y_sustentacion.md).

## Arquitectura actual

Sensores → Heltec emisor → LoRa → Heltec receptor → USB serial/agente → backend Node y registro → inferencia Python → interfaz React.

- La plataforma tiene parser, registro, sesiones, selector de modelos y código de notificaciones; las verificaciones históricas se conservan en el repositorio de software.
- CatBoost v3 local: resultados exploratorios documentados; faltan los artefactos originales para integrarlo. El modelo UPCH V1 de la aplicación es distinto.
- [PR #3](https://github.com/Marco404-Dev/YakuToring/pull/3): panel físico de equilibrio, comparación, advertencias y exportación, en revisión.
- Render/Vercel: configuración existente; comprobar ejecución efectiva. No se afirma despliegue de v3 ni alertas ecológicas validadas.

## Verificación pendiente

Pruebas completas y build, paridad v3, rangos de entrenamiento reales, calibración EC, integración física, origen de lecturas y registro de paquetes. Diferenciar medición, simulación y reproducción.
