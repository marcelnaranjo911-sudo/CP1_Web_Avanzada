# CP1: Web Avanzada - Gestión de Usuarios con React
Esta es una aplicación sencilla desarrollada en React que demuestra el dominio de los fundamentos de la librería, enfocándose en la modularización, el manejo de datos asíncronos y la reactividad de la interfaz.

# Puntos evaluados en esta entrega
La aplicación cumple con los tres requisitos fundamentales solicitados:

Gestión del estado a nivel de componente: Se utiliza el Hook useState para controlar el flujo de datos de los usuarios y el estado de carga (loading) de la interfaz.

Peticiones a una API: Implementación de fetch dentro de un Hook useEffect para obtener datos en tiempo real desde la API pública JSONPlaceholder.

Manejo de la UI mediante componentes: La interfaz está dividida en componentes reutilizables (como Usuario.jsx), separando la lógica de presentación de la lógica de negocio en App.jsx.

# Tecnologías y Herramientas
React 18 (Librería de UI)

Vite (Herramienta de construcción y servidor de desarrollo)

Node.js (Entorno de ejecución)

JavaScript (ES6+)

# Instrucciones para ejecutar el proyecto
Para que el profesor pueda probar la aplicación localmente, debe seguir estos pasos:

Descomprimir el archivo: Extraer el contenido del archivo .rar en una carpeta local.

Abrir la terminal: Situarse dentro de la carpeta raíz del proyecto (CP1_Web_Avanzada).

Instalar dependencias: Ejecutar el siguiente comando para descargar las librerías necesarias (React, Vite, etc.):

Bash
npm install
Iniciar el servidor de desarrollo: Una vez finalizada la instalación, ejecutar:

Bash
npm run dev
Ver el proyecto: Abrir el navegador en la dirección que indique la terminal (por defecto es http://localhost:5173).

# Estructura del Proyecto
src/App.jsx: Componente principal que contiene la lógica de la API y el manejo de estados.

src/Usuario.jsx: Componente funcional encargado de renderizar la tarjeta de cada usuario.

src/main.jsx: Punto de entrada de la aplicación.

Notas adicionales
La aplicación requiere conexión a internet para realizar la petición exitosa a la API externa y mostrar los datos de los usuarios.
