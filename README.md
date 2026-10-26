# Mediateca

Mediateca es una aplicación móvil hecha con Flutter para descubrir películas y series, organizar qué querés ver y llevar un registro de lo que ya viste. También incluye una sección para buscar y descubrir libros.

## Funcionalidades

- Buscar películas y series, consultar sus detalles y explorar información de reparto y filmografía.
- Explorar novedades, series populares y recomendaciones.
- Guardar títulos en las listas **Quiero ver** y **Visto**.
- Calificar películas, escribir comentarios y consultar estadísticas personales.
- Usar una ruleta de películas o libros para elegir qué ver o leer.
- Buscar libros y consultar sus detalles y categorías.
- Recibir notificaciones locales.
- Usar tema claro u oscuro, según la configuración del dispositivo.

Las listas, calificaciones, comentarios e historial se guardan localmente en el dispositivo; no se sincronizan entre dispositivos.

## Tecnologías y servicios

- Flutter y Dart.
- [The Movie Database (TMDb)](https://www.themoviedb.org/) para películas, series y personas.
- [Google Books API](https://developers.google.com/books) para libros.
- `shared_preferences` para guardar datos locales.

## Requisitos

- Flutter SDK instalado y disponible en el `PATH`.
- Una clave de API de TMDb para las funciones de cine y series.
- Opcionalmente, una clave de Google Books para mejorar los límites de búsqueda.

## Configuración

1. Cloná el repositorio y abrilo desde la carpeta del proyecto.
2. Configurá tu clave de TMDb en `lib/services/tmdb_config.dart`. Para empezar, podés usar como referencia `lib/services/tmdb_config.example.dart`.
3. Si vas a usar una clave de Google Books, configurala en `lib/services/google_books_config.dart`.
4. Instalá las dependencias y ejecutá la aplicación:

   ```bash
   flutter pub get
   flutter run
   ```

**Importante:** no publiques claves de API en repositorios públicos. Para una aplicación distribuida, usá una estrategia de configuración segura; las claves incluidas en una app cliente pueden extraerse.

> **Estado de esta copia:** no se encuentra `pubspec.yaml` en la raíz del proyecto. Flutter necesita ese archivo para resolver las dependencias y ejecutar los comandos anteriores; restauralo antes de iniciar la aplicación.

## Pruebas

Cuando el manifiesto de dependencias esté disponible, ejecutá:

```bash
flutter test
```

## Estructura del proyecto

```text
lib/
  config/       Rutas, tema, constantes y sistema de diseño
  models/       Modelos de películas, libros, personas y comentarios
  screens/      Pantallas de cine, series, libros y estadísticas
  services/     Integraciones con APIs, almacenamiento y notificaciones
  widgets/      Componentes reutilizables de la interfaz
test/           Pruebas de la aplicación
```
