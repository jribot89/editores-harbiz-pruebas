# Editores Harbiz v6.5.1 · Pruebas

Corrección del selector táctil de ejercicios en Programas y Workouts. La selección se confirma al finalizar un toque, aunque se pierda el foco o no se genere un click. Los gestos de desplazamiento o cancelados no seleccionan ejercicios. Se conservan el nombre y el ID original.

Entorno separado de la aplicación principal. Sin bibliotecas privadas ni datos de clientes en el repositorio. Usa las mismas bibliotecas privadas de Drive con autorización, pero bases de datos locales, cachés y borradores propios de prueba. Los archivos de borrador de Drive usan el prefijo `harbiz-test65-draft-`, que no coincide con los de producción.

Al actualizar desde la 6.5, recarga la aplicación y pulsa **Guardar y actualizar** cuando aparezca el aviso. No borres los datos del navegador: los borradores se conservan.

La importación y validación de JSON no crean ni asignan entrenamientos en Harbiz. La aplicación principal permanece en su repositorio original.
