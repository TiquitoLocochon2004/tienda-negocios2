# Tienda de Negocios - Entrega 2
## Migración a Laravel, Eloquent ORM y Arquitectura MVC con Framework

¡Proyecto correspondiente a la segunda entrega ahora con Framework (Laravel) para el PHP!

---

### 🎯 1. Objetivo del Trabajo

Migrar el diseño de dominio y MVC de la Entrega 1 hacia Laravel, comprendiendo la estructura del framework, utilizando Eloquent ORM para persistencia real en base de datos y aplicando validación de datos con Form Requests (con la regla personalizada de que no se puede colocar la palabra "prueba" en el nombre del producto).

---

### ⚖️ 2. Comparativa Conceptual (PHP Puro vs. Laravel/Lumen)

Para comprender el salto tecnológico entre la Entrega 1 y la Entrega 2, analizamos las diferencias clave entre desarrollar con PHP puro y utilizar herramientas del ecosistema Laravel/Lumen:

* **Arquitectura y Enrutamiento:** En PHP puro, el enrutamiento requiere la gestión manual de archivos y parámetros mediante URLs amigables o reescritura de Apache (`.htaccess`). En Laravel/Lumen, se dispone de un sistema de rutas centralizado (`routes/web.php` o `api.php`) que gestiona verbos HTTP, parámetros con restricciones y nombres de ruta de forma limpia.
* **Manejo de Base de Datos:** En PHP puro se interactúa mediante consultas SQL manuales con extensiones como PDO, requiriendo código repetitivo (sentencias preparadas, mapeo manual de arreglos). En Laravel se utiliza **Eloquent ORM**, permitiendo trabajar con las tablas como si fueran objetos de PHP y automatizando las relaciones (como `belongsTo` o `hasMany`).
* **Seguridad y Validaciones:** En PHP puro las validaciones y saneamiento de datos deben programarse de manera artesanal condicional por condicional. Laravel ofrece **Form Requests**, clases independientes que interceptan, limpian y validan automáticamente la entrada de datos antes de que siquiera toquen el controlador, además de proteger de forma nativa contra ataques CSRF e inyecciones.
* **Lumen vs. Laravel:** *Lumen* es un micro-framework ultraligero derivado de Laravel, ideal exclusivamente para construir APIs de alto rendimiento sin motor de vistas ni componentes pesados. *Laravel*, en cambio, es un framework *full-stack* robusto que incluye de forma nativa el motor de plantillas Blade, autenticación, colas y gestión de sesiones, siendo perfecto para aplicaciones web con interfaces completas como esta tienda.

---

### ⚙️ 3. Flujo de Información en Laravel (Ciclo de una Petición HTTP)

Siguiendo los requerimientos del proyecto, el ciclo de vida y flujo de información por el cual transcurre una petición del usuario (por ejemplo, al listar o crear un producto) es el siguiente:

1. **Ruta (`routes/web.php`):** La petición HTTP del usuario (GET, POST, PUT, DELETE) ingresa al sistema y es interceptada por el archivo de rutas, el cual identifica la URL solicitada y determina a qué controlador y método específico debe derivarla.
2. **Form Request (Validación previa - Opcional en POST/PUT):** Si se trata de un envío de datos, Laravel intercepta la petición a través de una clase `FormRequest` (como `StoreProductoRequest`), donde se aplican de forma automática las reglas de validación estándar y personalizadas antes de continuar.
3. **Controlador (`app/Http/Controllers/ProductoController.php`):** Recibe la solicitud validada. Gestiona la lógica de negocio y se comunica directamente con las entidades del modelo.
4. **Modelo y Base de Datos (Eloquent ORM):** El controlador invoca a los modelos Eloquent (por ejemplo, `Producto::with('categoria')->get()` o `Producto::create(...)`). Eloquent traduce estas instrucciones a consultas SQL optimizadas sobre la base de datos y retorna los datos estructurados en forma de objetos.
5. **Vista (`resources/views/...`):** El controlador toma los datos devueltos por el modelo y los retorna hacia una vista renderizada mediante el motor de plantillas **Blade** (`return view(..., compact(...))`), generando finalmente la respuesta HTML visual que se devuelve al navegador del usuario.

---

### 🚀 4. Instrucciones de Instalación para Ejecutar el Trabajo

Para ejecutar este proyecto de manera local en tu computadora, sigue estos sencillos pasos:

1. **Requisitos previos:**
   Asegúrate de tener instalado PHP, Composer y un servidor de base de datos activo (como MySQL en XAMPP).

2. **Instalar dependencias del framework:**
   Abre una terminal en la carpeta raíz del proyecto y ejecuta el siguiente comando para descargar las librerías necesarias mediante Composer:
   ```Bash
   composer install
   ```

3. **Configurar el entorno:**

   Duplica el archivo de ejemplo .env.example y renómbralo simplemente como .env.

   Abre ese archivo .env y configura los datos de acceso a tu base de datos (nombre de la base de datos, usuario y contraseña).

4. **Generar la clave y poblar la base de datos:**
   Genera la llave de seguridad del proyecto y ejecuta las migraciones junto con los seeders ejecutando en la terminal:

   ```Bash
   php artisan key:generate
   php artisan migrate --seed
   ```

5. Iniciar el servidor local:
   Arranca el servidor de desarrollo de Laravel con el comando:

   ```Bash
   php artisan serve
   ```

   Copia la dirección web que aparece en tu terminal 
   (por ejemplo, http://127.0.0.1:8000/productos), pégala en tu navegador web y ¡listo!

---

### 🛸 5. Autor del Trabajo

- **Nombre y Apellido**: Agustina Martinez Godoy
- **Email**: martinezgodoyagustin@gmail.com 

> ¡Disfrute del código!