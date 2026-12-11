# Editores Harbiz v6.5.2 · Pruebas

Selector móvil con panel de búsqueda independiente del editor. La lista permanece abierta al ocultarse el teclado o perder el foco. Permite buscar, confirmar nombre e ID, cancelar o conservar un nombre pendiente de identificación. En ordenador se mantiene el autocompletado habitual. Pruebas automatizadas con Chromium emulado; pendiente de confirmación en iPhone físico.

Entorno separado de la aplicación principal. Sin bibliotecas privadas ni datos de clientes en el repositorio. Usa las mismas bibliotecas privadas de Drive con autorización, pero bases de datos locales, cachés y borradores propios de prueba. Los archivos de borrador de Drive usan el prefijo `harbiz-test65-draft-`, que no coincide con los de producción.

Al actualizar desde la 6.5, recarga la aplicación y pulsa **Guardar y actualizar** cuando aparezca el aviso. No borres los datos del navegador: los borradores se conservan.

La importación y validación de JSON no crean ni asignan entrenamientos en Harbiz. La aplicación principal permanece en su repositorio original.
