# Editores Harbiz v6.5 · Pruebas

Entorno de prueba separado de la aplicación principal. Contiene únicamente el shell público de la PWA, sin bibliotecas privadas ni datos de clientes.

La versión de prueba usa bases de datos locales, almacenamiento de borradores y cachés independientes. Los borradores de Drive se guardan bajo el prefijo `harbiz-test65-draft-`, que no coincide con los de la aplicación principal. Las bibliotecas de ejercicios y clientes se consultan de forma privada con autorización de la cuenta laboral.

El cliente OAuth y los orígenes permitidos se mantienen; la autorización utiliza el mismo origen `https://jribot89.github.io`. No hay claves ni tokens privados en este repositorio.

La importación y validación de JSON no crean ni asignan entrenamientos en Harbiz. La aplicación principal permanece en su repositorio original.
