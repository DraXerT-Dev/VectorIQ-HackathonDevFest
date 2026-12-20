# VectorIQ

Aplicación Android y panel web para la prevención del dengue y la vigilancia de los **43 distritos de Lima Metropolitana**. Proyecto desarrollado para la Hackathon DevFest Lima 2026.

[Aplicación Android](#aplicacion-android) · [Panel web](#panel-web) · [Ejecución local](#ejecucion-local) · [Arquitectura](#arquitectura) · [Implementación futura](#implementacion-futura)

<a id="aplicacion-android"></a>
## Aplicación Android

<table>
  <tr><th>Inicio</th><th>Mapa distrital</th><th>Revisar</th></tr>
  <tr>
    <td><a href="docs/screenshots/android-inicio.png"><img src="docs/screenshots/android-inicio.png" width="220" alt="Inicio de VectorIQ con el riesgo del distrito"></a></td>
    <td><a href="docs/screenshots/android-mapa.png"><img src="docs/screenshots/android-mapa.png" width="220" alt="Mapa de los 43 distritos con semáforo de riesgo"></a></td>
    <td><a href="docs/screenshots/android-revisar.png"><img src="docs/screenshots/android-revisar.png" width="220" alt="Pantalla Revisar con cámara, galería y acceso a la grabación acústica"></a></td>
  </tr>
  <tr><th>Escuchar zumbido</th><th>Reportes</th><th>Signos de alarma</th></tr>
  <tr>
    <td><a href="docs/screenshots/android-zumbido.png"><img src="docs/screenshots/android-zumbido.png" width="220" alt="Prueba local de grabación de zumbidos"></a></td>
    <td><a href="docs/screenshots/android-reportes.png"><img src="docs/screenshots/android-reportes.png" width="220" alt="Historial de reportes con la pestaña Ejemplos seleccionada"></a></td>
    <td><a href="docs/screenshots/android-sintomas.png"><img src="docs/screenshots/android-sintomas.png" width="220" alt="Pantalla informativa de síntomas y signos de alarma"></a></td>
  </tr>
</table>

[Bienvenida](docs/screenshots/android-bienvenida.png) · [Permisos](docs/screenshots/android-permisos.png) · [Resultado de una revisión de ejemplo](docs/screenshots/android-recipiente.png)

| Si quieres… | En VectorIQ puedes… |
| --- | --- |
| Consultar el riesgo de tu distrito | Seleccionar el distrito o detectarlo con GPS. **Inicio** muestra el nivel de riesgo, los casos, la tasa y la fecha de actualización. |
| Registrar un posible criadero | Tomar una foto o elegirla de la galería en **Revisar**. Confirma o corrige el recipiente y la presencia de agua. La foto y el hallazgo se guardan en el teléfono. |
| Consultar hallazgos y recomendaciones sin conexión | Abrir **Reportes**, **Síntomas** o la guía de prevención. Cámara, ubicación y micrófono se pueden conceder por separado. |

### Demo de audio

1. Abre **Revisar → Escuchar zumbido** y selecciona **Prueba local**. Si el modelo remoto está disponible, pulsa **Cambiar a prueba local**.
2. Reproduce la muestra sintética en otro dispositivo y pulsa **Grabar 4 segundos** mientras suena. La app indica si captó la señal de referencia. [Descargar muestra WAV](assets/zumbido_demo.wav)

En **Análisis remoto**, la app solicita consentimiento para enviar audio y ubicación. El modelo devuelve una clasificación compatible con Aedes, otro zumbido, ruido o un resultado inconcluso. Puedes volver a escuchar la grabación desde la app. En la prueba de punta a punta con el emulador, el servidor devolvió un resultado inconcluso. [Estado del detector](https://vectoriq-detector-6iqgmdjl6a-tl.a.run.app/health)

## Panel web

![Resumen epidemiológico de VectorIQ con indicadores, mapa y alertas distritales](docs/screenshots/web-resumen.png)

El panel Flutter usa **datos de demostración**. Permite recorrer el mapa y el escenario de vigilancia, revisar pronósticos y cambiar estados de reportes en el navegador.

| Vista | Qué muestra |
| --- | --- |
| [Mapa de riesgo](docs/screenshots/web-mapa.png) | Los distritos de Lima con búsqueda y filtros por nivel de riesgo. |
| [Detalle distrital](docs/screenshots/web-distrito.png) | Indicadores y gráficos del distrito elegido. |
| [Pronóstico](docs/screenshots/web-pronostico.png) | Evolución semanal de los casos del escenario. |
| [Priorización](docs/screenshots/web-priorizacion.png) | Distritos ordenados por nivel de atención en el escenario. |
| [Reportes](docs/screenshots/web-reportes.png) | Registros de ejemplo que se pueden filtrar y revisar. Los cambios de estado se guardan en el navegador. |

<a id="ejecucion-local"></a>
## Ejecución local

El proyecto se verificó con **Flutter 3.50.3 y Dart 3.14.3**. Instala las dependencias desde la raíz con `flutter pub get`.

### Android

Usa un SDK Android configurado y un teléfono o emulador disponible.

```bash
flutter run -t lib/main_mobile.dart
```

Para generar el APK de depuración, ejecuta `flutter build apk --debug -t lib/main_mobile.dart`. El instalador queda en `build/app/outputs/flutter-apk/app-debug.apk`.

### Web

```bash
flutter build web --release --no-web-resources-cdn -t lib/main_web.dart
python -m http.server 8080 --bind 127.0.0.1 --directory build/web
```

Abre el [panel local](http://127.0.0.1:8080).

### Pruebas

```bash
flutter analyze
flutter test
```

<details>
<summary>Enlaces simbólicos en Windows</summary>

Si Windows bloquea los enlaces simbólicos para el destino Linux, habilita el modo de desarrollador o desactiva temporalmente ese destino con `flutter config --no-enable-linux-desktop` antes de ejecutar `flutter pub get`.

</details>

## Arquitectura

| Componente | Implementación |
| --- | --- |
| [Aplicación Android](lib/mobile) | Flutter y Material Design 3. Los reportes se guardan con Hive CE. El mapa usa polígonos locales y relaciona la ubicación con el UBIGEO del distrito. |
| [Pronósticos](lib/mobile/forecast_data.dart) | El cliente Android `com.vectoriq.app` inicia sesión anónima en Firebase y consulta `pronosticos/{ubigeo}` en Firestore. Si la compilación carece de configuración Firebase, muestra los ejemplos incluidos. |
| [Captura acústica](android/app/src/main) | Un servicio de Android produce un WAV de cuatro segundos y puede completar una captura iniciada en pantalla después de minimizar. Flutter envía el audio al detector de Cloud Run cuando el usuario autoriza la solicitud. |
| [Panel web](lib/web) | Flutter carga el escenario de demostración. IndexedDB conserva los cambios locales de los reportes. |
| [Código compartido](lib/shared) y [recursos](assets) | Modelos, componentes visuales, geometrías distritales, imágenes y muestras de prueba. |

<a id="implementacion-futura"></a>
## Implementación futura

| Mejora | Implementación propuesta | Criterio de verificación |
| --- | --- | --- |
| **Sincronización de reportes** | Guardar una cola local. Reintentar los envíos con el mismo identificador y mostrar su estado en el teléfono. | Registrar un hallazgo en modo avión y comprobar que aparezca una sola vez en el panel al recuperar la conexión. |
| **Datos distritales en la web** | Conectar el panel a la fuente de pronósticos que usa Android y mostrar fecha, casos, tasa y disponibilidad por UBIGEO. | Abrir el mismo distrito en ambas plataformas y comprobar que coincidan sus cifras y su fecha. |
| **Validación acústica en campo** | Evaluar el modelo con audios etiquetados de *Aedes aegypti*, otros insectos y ruido ambiente, con varios teléfonos y distancias. | Medir precisión, sensibilidad y porcentaje de resultados inconclusos en cada ambiente. |
| **Revisión de alertas distritales** | Definir estados de revisión, responsables y permisos para publicar alertas. | Seguir una alerta de prueba desde el reporte hasta su cierre con distintos roles. |

## Evento y créditos

<a href="https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/"><img src="docs/screenshots/gdg-event.png" width="105" alt="Marca de Google Developer Groups"></a>

VectorIQ se desarrolló para la Hackathon DevFest Lima 2026, realizada el 12 de diciembre en la Universidad Nacional Mayor de San Marcos, Lima, Perú. [Ficha oficial de GDG Lima](https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/)

- Límites distritales del INEI distribuidos por Peru-maps. [Fuente](https://github.com/Rodasluis/Peru-maps) · [Licencia](assets/peru-maps-LICENSE.txt)
- Contenido informativo sobre dengue basado en la OPS y la OMS. [OPS](https://www.paho.org/es/documentos/afiche-signos-alarma-dengue-version-jpg) · [OMS](https://www.who.int/es/news-room/questions-and-answers/item/dengue-and-severe-dengue)
- Tipografía Inter bajo SIL OFL. [Licencia](assets/Inter-OFL.txt)
- Las imágenes de demostración de recipientes se generaron a partir de escenas de referencia de Stitch.
