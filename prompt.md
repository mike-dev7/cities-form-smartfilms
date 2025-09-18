Segun este proyecto de **Laravel 12+ con Jetstream (inertia)** que cumpla los siguientes requerimientos:

1. **Dashboard de administración**:
   - Accesible solo para usuarios con rol de administrador.
   - Permita **gestionar formularios por ciudad**.
   - Se puede crear un formulario general o un formulario específico para cada ciudad.
   - Para cada formulario se deben poder crear **campos dinámicos** (tipo texto, número, email, fecha, select, checkbox, textarea).
   - Cada campo puede tener validaciones básicas (required, min, max, formato email, etc.).
   - Se pueden listar, editar o eliminar formularios y campos.

2. **Registro de usuario**:
   - Los usuarios se registran con los campos básicos (nombre, email, phone, document_type, document_number).
   - Al registrarse, el usuario selecciona su **ciudad**.
   - De acuerdo a la ciudad seleccionada, se genera automáticamente una URL donde se muestra el **formulario correspondiente a esa ciudad**.
   - El formulario debe poder enviarse y guardarse en la base de datos.
   - Los administradores pueden ver todas las respuestas de los formularios desde el dashboard, filtradas por ciudad.

<!-- 3. **Base de datos**:
   - Crear un script SQL que permita crear las tablas necesarias para:
     - Usuarios
     - Ciudades
     - Formularios
     - Campos de cada formulario
     - Respuestas de los formularios
   - Relacionar correctamente las tablas usando claves foráneas. -->

4. **Funcionalidades adicionales**:
   - Uso de **inertia** para el dashboard y gestión dinámica de campos.
   - Validaciones de formularios dinámicas según el tipo de campo.
   - Rutas limpias y amigables, por ejemplo: `/formularios/{ciudad}`.
   - Middleware para proteger rutas administrativas.
   - Diseño base usando **TailwindCSS**, integrado con Jetstream.

5. **Entrega**:
   - Generar todos los modelos, migraciones, controladores, vistas y componentes necesarios.
   - Comentarios claros en el código para entender cada parte.
   - Opcional: un seeder inicial con algunas ciudades y un formulario de ejemplo por ciudad.
