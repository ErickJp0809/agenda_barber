# Agenda Barber

Aplicación móvil desarrollada con Flutter y Dart para administrar y organizar las citas de una barbería.

---

## 1. ¿Qué es Agenda Barber?

Agenda Barber es una aplicación móvil diseñada para facilitar la administración de una barbería mediante herramientas digitales que permiten organizar citas, administrar clientes y consultar la actividad diaria del negocio.

La aplicación cuenta con un panel principal donde se muestran las citas del día, las citas completadas y el total previsto. También incorpora un calendario para consultar las reservaciones, administrar sus estados y filtrar las citas por barbero.

Además, cuenta con un apartado de clientes donde es posible registrar, buscar, editar y eliminar información, así como consultar su historial de visitas.

Entre sus principales funcionalidades se encuentran:

- Inicio de sesión y registro de usuarios.
- Panel principal con resumen de actividades.
- Calendario y administración de citas.
- Registro de nuevas reservaciones.
- Asignación de clientes, servicios y barberos.
- Control de horarios y prevención de citas duplicadas.
- Actualización del estado de las citas.
- Administración y búsqueda de clientes.
- Consulta del historial de visitas.

## 2. ¿Por qué se eligió esta idea?

La idea de desarrollar Agenda Barber surgió de la necesidad de mejorar la organización de las barberías, especialmente en el control de reservaciones y administración de clientes.

En muchos negocios de este tipo, las citas se organizan mediante mensajes, llamadas o anotaciones manuales, lo que puede provocar confusiones, pérdida de información y reservaciones duplicadas.

Por esta razón, se decidió desarrollar una aplicación que centralizara estas actividades en una sola plataforma.

Se eligió este proyecto porque representa una situación real y permite aplicar conocimientos de programación, diseño de interfaces, almacenamiento de información y desarrollo de aplicaciones móviles.

## 3. Tecnologías utilizadas en la aplicación y herramientas de desarrollo

### Tecnologías de la aplicación

- **Flutter:** Framework utilizado para desarrollar la aplicación móvil.
- **Dart:** Lenguaje de programación utilizado para implementar la lógica de la aplicación.
- **SharedPreferences:** Biblioteca utilizada para almacenar información localmente en el dispositivo.
- **JSON:** Formato utilizado para estructurar y guardar los datos.
- **BCrypt:** Biblioteca utilizada para generar y verificar hashes de contraseñas.

### Herramientas de desarrollo

- **Android Studio:** Entorno de desarrollo utilizado para programar y ejecutar la aplicación.
- **Visual Studio Code:** Editor utilizado para trabajar con archivos del proyecto.
- **Figma:** Herramienta utilizada para diseñar las interfaces.
- **Git y GitHub:** Herramientas utilizadas para el control de versiones y almacenamiento del código fuente.
- **GitHub Actions:** Herramienta utilizada para automatizar el proceso de compilación de la aplicación para iOS.
- **ChatGPT:** Herramienta de inteligencia artificial utilizada como apoyo para resolver dudas técnicas, revisar código y elaborar documentación. El desarrollador realizó la integración, adaptación y pruebas del proyecto.

## 4. Prerrequisitos

Para utilizar la aplicación se necesita:

- Un dispositivo Android o iOS compatible.
- Sistema operativo compatible con la versión compilada de la aplicación.
- Archivo de instalación correspondiente a la plataforma.
- Espacio de almacenamiento disponible.

No es necesario contar con una conexión a una base de datos externa para utilizar las funciones de almacenamiento local.

## 5. ¿Cómo instalar la aplicación (.APK / .IPA)?

### Instalación en Android (.APK)

1. Descargar el archivo APK desde la sección de Releases del repositorio.
2. Transferir el archivo al dispositivo Android.
3. Abrir el archivo APK.
4. Autorizar la instalación desde fuentes permitidas si el sistema lo solicita.
5. Esperar a que termine la instalación.
6. Abrir Agenda Barber desde el menú de aplicaciones.

### Instalación en iOS (.IPA)

Para instalar la aplicación en un dispositivo Apple se puede utilizar alguna de las siguientes herramientas:

**Opción 1: iLoader**

1. Descargar el archivo IPA generado para iOS.
2. Conectar el iPad o iPhone a la computadora.
3. Abrir iLoader y seleccionar el dispositivo.
4. Importar el archivo IPA.
5. Seguir el procedimiento de instalación y firma que solicite la herramienta.

**Opción 2: AltStore**

1. Instalar AltStore en el dispositivo.
2. Descargar el archivo IPA.
3. Importar el archivo mediante AltStore.
4. Completar el proceso de instalación y firma.

**Opción 3: Sideloadly**

1. Conectar el dispositivo Apple a la computadora.
2. Abrir Sideloadly.
3. Seleccionar el archivo IPA.
4. Iniciar sesión con el Apple ID cuando sea solicitado.
5. Instalar la aplicación en el dispositivo.

Nota: La instalación en iOS requiere un archivo IPA correctamente firmado y un dispositivo compatible.

## 6. Requisitos para desarrollar la aplicación

Para modificar, mantener o continuar desarrollando Agenda Barber se requiere:

- Flutter SDK instalado.
- Dart SDK.
- Android Studio.
- Visual Studio Code (opcional).
- Git instalado.
- Extensiones de Flutter y Dart.
- Un emulador Android o dispositivo físico para realizar pruebas.
- Xcode y macOS para compilar directamente la versión de iOS.

También se recomienda contar con conocimientos básicos de programación en Dart, desarrollo móvil con Flutter y manejo de Git.

## 7. ¿Cómo se desarrolla la aplicación? (Estructura del proyecto)

El proyecto está organizado mediante la estructura estándar de Flutter.

### Estructura general

```text
agenda_barber/
│
├── android/
├── ios/
├── assets/
│
├── lib/
│   ├── main.dart
│   ├── login.dart
│   └── tema.dart
│
├── test/
│
├── .github/
│   └── workflows/
│
├── pubspec.yaml
└── README.md