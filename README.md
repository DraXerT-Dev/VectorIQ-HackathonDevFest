# VectorIQ

**Prevención del dengue y vigilancia distrital desde el teléfono y la web.** Proyecto de la [Hackathon DevFest Lima 2026 · GDG Lima](https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/).

<a href="https://es.linkedin.com/posts/gdglima_gdglima-aprendecloud-devfestlima-activity-7537394910736355328-vCZq"><img src="docs/screenshots/devfest-lima-2026.jpg" width="205" alt="Afiche de la Hackathon DevFest Lima 2026 publicado por GDG Lima con marcas del evento y su auspiciador"></a>
<a href="https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/"><img src="docs/screenshots/gdg-event.png" width="180" alt="Marca de Google Developer Groups en la página oficial del evento"></a>

La hackathon se realizó el 12 de diciembre de 2026 en la Universidad Nacional Mayor de San Marcos, en Lima, Perú. El afiche anuncia a un auspiciador del evento. [Ficha oficial](https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/) · [Publicación del afiche](https://es.linkedin.com/posts/gdglima_gdglima-aprendecloud-devfestlima-activity-7537394910736355328-vCZq)

VectorIQ ayuda a un vecino a revisar un posible criadero, registrar un hallazgo y consultar el riesgo de su distrito. En la web, un equipo puede recorrer un escenario de vigilancia para los **43 distritos de Lima Metropolitana**.

[Aplicación Android](#aplicacion-android) · [Panel web](#panel-web) · [Arquitectura](#arquitectura) · [Ejecución local](#ejecucion-local) · [Implementación futura](#implementacion-futura)

<a id="aplicacion-android"></a>
## Aplicación Android

<table>
  <tr>
    <th>Inicio</th>
    <th>Mapa distrital</th>
    <th>Revisión de recipientes</th>
  </tr>
  <tr>
    <td><a href="docs/screenshots/android-inicio.png"><img src="docs/screenshots/android-inicio.png" width="237" alt="Inicio de VectorIQ con la tarjeta de riesgo distrital"></a></td>
    <td><a href="docs/screenshots/android-mapa.png"><img src="docs/screenshots/android-mapa.png" width="237" alt="Mapa Android con polígonos y semáforo distrital"></a></td>
    <td><a href="docs/screenshots/android-revisar.png"><img src="docs/screenshots/android-revisar.png" width="237" alt="Pantalla Revisar con acceso a cámara, galería y audio"></a></td>
  </tr>
  <tr>
    <th>Escuchar zumbido</th>
    <th>Historial de reportes</th>
    <th>Signos de alarma</th>
  </tr>
  <tr>
    <td><a href="docs/screenshots/android-zumbido.png"><img src="docs/screenshots/android-zumbido.png" width="237" alt="Pantalla de grabación en el modo de prueba local"></a></td>
    <td><a href="docs/screenshots/android-reportes.png"><img src="docs/screenshots/android-reportes.png" width="237" alt="Historial local de reportes con tarjetas"></a></td>
    <td><a href="docs/screenshots/android-sintomas.png"><img src="docs/screenshots/android-sintomas.png" width="237" alt="Pantalla de síntomas y signos de alarma"></a></td>
  </tr>
</table>

[Bienvenida](docs/screenshots/android-bienvenida.png) · [Permisos](docs/screenshots/android-permisos.png) · [Resultado de la revisión de ejemplo](docs/screenshots/android-recipiente.png)

| Apartado | Cómo se usa | Implementación actual |
| --- | --- | --- |
| Inicio y mapa | Elige un distrito o usa el GPS. Consulta su riesgo, casos, tasa y fecha. | Los polígonos son locales. La app cruza el código UBIGEO con los pronósticos de Firestore. |
| Revisar | Abre la cámara o la galería, comprueba el recipiente y confirma si contiene agua. Para ensayar, abre la foto de ejemplo. | La revisión visual genera una sugerencia local que el usuario puede corregir. El hallazgo y su foto se guardan en el teléfono. |
| Escuchar zumbido | Acepta el permiso y graba cuatro segundos. Puedes volver a escuchar el audio captado. | Android entrega el WAV a Flutter. El análisis remoto requiere consentimiento para enviar el audio y la ubicación, GPS dentro de Lima y una sesión anónima de Firebase. La captura puede completar la muestra al minimizar la app. |
| Reportes | Consulta los hallazgos guardados en el dispositivo. | El historial usa Hive CE. |
| Síntomas y guía | Accede a las pantallas informativas y recomendaciones preventivas desde la app. | Los contenidos están incluidos en la aplicación y se pueden consultar sin conexión. |
| Permisos | Concede cámara, ubicación y micrófono por separado. **Ir al inicio** permite continuar con los que hayas elegido. | Android solicita cada acceso cuando el usuario lo habilita. |

### Dos formas de mostrar la captura acústica

- **Prueba local.** Abre **Revisar → Escuchar zumbido → Cambiar a prueba local** cuando esté disponible el análisis remoto. Reproduce el [WAV sintético de VectorIQ](assets/zumbido_demo.wav) en otro dispositivo y toca **Grabar 4 segundos**. La app compara la grabación con la muestra de referencia.
- **Análisis remoto.** En **Escuchar zumbido**, espera **Análisis remoto disponible** y concede los consentimientos. Tras grabar, el servidor devuelve si el sonido es compatible con Aedes, corresponde a otro zumbido o resulta inconcluso. También puede rechazar el audio por ruido. En el emulador se comprobó la grabación, el envío y la reproducción. El resultado del modelo en esa prueba fue inconcluso.

<a id="panel-web"></a>
## Panel web

![Resumen epidemiológico en el panel web Flutter](docs/screenshots/web-resumen.png)

| Pantalla | Qué se puede explorar |
| --- | --- |
| [Mapa de riesgo](docs/screenshots/web-mapa.png) | Busca un distrito y filtra el mapa por nivel de riesgo. |
| [Detalle distrital](docs/screenshots/web-distrito.png) | Abre un distrito para consultar sus indicadores y gráficos. |
| [Pronóstico](docs/screenshots/web-pronostico.png) | Recorre la evolución del escenario y sus visualizaciones semanales. |
| [Priorización](docs/screenshots/web-priorizacion.png) | Compara distritos y revisa el orden de atención propuesto por el escenario. |
| [Reportes](docs/screenshots/web-reportes.png) | Filtra, abre y cambia el estado de los registros de ejemplo. El navegador conserva esos cambios en IndexedDB. |

El panel Flutter usa un **escenario de demostración**. Android consulta los pronósticos distritales en Firestore cuando Firebase está configurado y usa los ejemplos incluidos cuando falta esa configuración.

<a id="arquitectura"></a>
## Arquitectura

```mermaid
flowchart LR
    Android["Android · Flutter"] --> GPS["GPS + polígonos locales"]
    Android --> Local["Hive CE · reportes del teléfono"]
    Android --> Auth["Firebase Auth anónimo"]
    Auth --> Pred["Firestore · pronósticos"]
    Android --> Audio["Android · WAV de 4 segundos"]
    Audio --> API["Cloud Run · análisis acústico"]
    Web["Web · Flutter"] --> Demo["Escenario de demostración"]
    Web --> Browser["IndexedDB · estados locales"]
```

| Ruta | Responsabilidad |
| --- | --- |
| [lib/main_mobile.dart](lib/main_mobile.dart) y [lib/mobile](lib/mobile) | Inicio Android, GPS, mapa, revisión, reportes y flujo acústico. |
| [lib/main_web.dart](lib/main_web.dart) y [lib/web](lib/web) | Panel Flutter con rutas independientes para resumen, mapa, pronóstico y reportes. |
| [lib/shared](lib/shared) y [assets](assets) | Modelos compartidos, geometrías distritales, diseño y archivos de demostración. |
| [android/app/src/main](android/app/src/main) | Permisos Android, servicio de grabación y reproducción local de audio. |

El cliente Android usa el paquete `com.vectoriq.app`. La sesión anónima permite leer `pronosticos/{ubigeo}` y autenticar la solicitud acústica. El [estado del detector](https://vectoriq-detector-6iqgmdjl6a-tl.a.run.app/health) indica si el modelo remoto está cargado.

<a id="ejecucion-local"></a>
## Ejecución local

Se verificó con Flutter 3.50.3 y Dart 3.14.3. Para Android se requiere un SDK Android configurado.

Si Windows impide crear los enlaces simbólicos requeridos por el scaffold de Linux, habilita el modo de desarrollador de Windows o desactiva temporalmente el destino Linux con `flutter config --no-enable-linux-desktop` antes de ejecutar `flutter pub get`.

### Android

```bash
flutter pub get
flutter run -t lib/main_mobile.dart
```

Para compilar un APK de depuración instalable, ejecuta `flutter build apk --debug -t lib/main_mobile.dart`. El archivo se genera en `build/app/outputs/flutter-apk/app-debug.apk`.

### Web

```bash
flutter pub get
flutter build web --release --no-web-resources-cdn -t lib/main_web.dart
python -m http.server 8080 --bind 127.0.0.1 --directory build/web
```

Abre el [panel local](http://127.0.0.1:8080).

### Pruebas

```bash
flutter analyze
flutter test
```

<a id="implementacion-futura"></a>
## Implementación futura

| Prioridad | Qué se implementaría | Cómo comprobarlo |
| --- | --- | --- |
| Sincronizar reportes | Agregar una cola de envíos que conserve cada hallazgo sin conexión. Reintentar con el mismo identificador y mostrar los estados pendiente, enviado y error. El panel consultaría los reportes sincronizados. | Guardar un reporte en modo avión, recuperar la señal y verificar que aparezca una sola vez en el panel. |
| Usar pronósticos reales en la web | Incorporar un adaptador para leer la misma fuente distrital de Android. Mostrar fecha, casos, tasa y el estado de los distritos sin datos. | Seleccionar el mismo UBIGEO en ambas interfaces y comparar sus cifras y su fecha. |
| Validar el detector acústico en campo | Probar el modelo con audio etiquetado de Aedes, otros zumbidos y ruido ambiente. Repetir las pruebas con distintos teléfonos, distancias y volúmenes. | Medir precisión, sensibilidad y resultados inconclusos por ambiente antes de ajustar los umbrales. |
| Gestionar alertas distritales | Definir qué eventos requieren revisión y qué roles pueden publicar alertas. Registrar el cambio de estado desde la revisión inicial hasta el cierre. | Recorrer una alerta de prueba con roles distintos y comprobar que la publicación siga el flujo definido. |

## Créditos

- Marca de GDG y afiche publicados por los organizadores. [Afiche de GDG Lima](https://es.linkedin.com/posts/gdglima_gdglima-aprendecloud-devfestlima-activity-7537394910736355328-vCZq) · [página de la Hackathon DevFest Lima 2026](https://gdg.community.dev/events/details/google-gdg-lima-presents-hackathon-devfest-lima-2026/).
- Límites distritales del INEI distribuidos por [Peru-maps](https://github.com/Rodasluis/Peru-maps). [Licencia de las geometrías](assets/peru-maps-LICENSE.txt)
- Contenido informativo basado en la [OPS](https://www.paho.org/es/documentos/afiche-signos-alarma-dengue-version-jpg) y la [OMS](https://www.who.int/es/news-room/questions-and-answers/item/dengue-and-severe-dengue).
- Inter se incluye con licencia SIL OFL. [Licencia de Inter](assets/Inter-OFL.txt)
- Las imágenes de demostración de recipientes se generaron a partir de escenas de referencia de Stitch.
