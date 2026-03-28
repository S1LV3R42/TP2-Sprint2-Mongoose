
# TP2 - Interacción con MongoDB desde Node.js usando Mongoose

Este proyecto consiste en el desarrollo de una aplicación básica en Node.js que utiliza la librería Mongoose para interactuar con una base de datos NoSQL en MongoDB Atlas. El objetivo es gestionar una colección de superhéroes mediante operaciones fundamentales de base de datos.

🚀 Características
El script implementa las siguientes funcionalidades requeridas por el práctico:

Conexión a la base de datos: Configuración de enlace con MongoDB Atlas mediante Mongoose.

Definición de Esquema: Estructura de datos para superhéroes con validaciones de tipo y obligatoriedad.

Operaciones CRUD:

Insertar: Creación de nuevos documentos de superhéroes.

Buscar: Recuperación de documentos bajo criterios específicos (ej. Planeta de origen).

Actualizar: Modificación de campos específicos en registros existentes.

Eliminar: Borrado de documentos de la colección.

Tecnologías utilizadas
Node.js: Entorno de ejecución para JavaScript.

Mongoose: ODM (Object Data Modeling) para la interacción con MongoDB.

MongoDB Atlas: Base de datos en la nube.

Instalación y Uso
Clonar o descargar el proyecto.

Instalar dependencias:

Bash
npm install
Configurar la conexión:
Asegurarse de que la cadena de conexión en app.js tenga las credenciales correctas.

Ejecutar la aplicación:

Bash
node app.js
Estructura del Proyecto
app.js: Archivo principal con la lógica de conexión, esquema y métodos CRUD.

package.json: Definición de dependencias y scripts del proyecto.

.gitignore: Configuración para omitir la carpeta node_modules.
