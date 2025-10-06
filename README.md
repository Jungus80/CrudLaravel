# CRUD de Productos - Laravel

![Laravel](https://img.shields.io/badge/Laravel-11.x-red.svg)
![PHP](https://img.shields.io/badge/PHP-8.2+-blue.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-orange.svg)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple.svg)

Sistema CRUD completo desarrollado en Laravel para la gestión de productos, implementando las operaciones básicas de Crear, Leer, Actualizar y Eliminar (CRUD).

## 📋 Tabla de Contenidos

- [Características](#características)
- [Requisitos Previos](#requisitos-previos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Uso](#uso)
- [Rutas Disponibles](#rutas-disponibles)
- [Base de Datos](#base-de-datos)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)

## ✨ Características

- ✅ Listado de productos con paginación
- ✅ Crear nuevos productos
- ✅ Visualizar detalles de productos
- ✅ Editar productos existentes
- ✅ Eliminar productos con confirmación
- ✅ Interfaz responsive con Bootstrap 5
- ✅ Validación de formularios
- ✅ Mensajes de éxito/error
- ✅ Iconos Font Awesome

## 🔧 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- PHP >= 8.2
- Composer
- Node.js & NPM
- MySQL 8.0+
- Un servidor web (Apache/Nginx) o Laravel Herd

## 📦 Instalación

### 1. Clonar el repositorio

```bash
git clone <tu-repositorio>
cd crud
```

### 2. Instalar dependencias de PHP

```bash
composer install
```

### 3. Instalar dependencias de Node.js

```bash
npm install
```

### 4. Configurar variables de entorno

Copia el archivo `.env.example` a `.env`:

```bash
cp .env.example .env
```

Genera la clave de aplicación:

```bash
php artisan key:generate
```

## ⚙️ Configuración

### Configuración de Base de Datos

Edita el archivo `.env` con tus credenciales de MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=db929
DB_USERNAME=root
DB_PASSWORD=
```

### Configuración de Schema (Importante)

El proyecto ya incluye la configuración necesaria en `app/Providers/AppServiceProvider.php`:

```php
use Illuminate\Support\Facades\Schema;

public function boot(): void
{
    Schema::defaultStringLength(191);
}
```

Esto previene errores con la longitud de las cadenas en MySQL.

### Ejecutar Migraciones

```bash
# Limpiar caché de configuración
php artisan config:clear
php artisan cache:clear

# Ejecutar migraciones
php artisan migrate
```

### Compilar Assets

```bash
npm run build
```

### Actualizar Autoload

```bash
composer dump-autoload
```

## 📁 Estructura del Proyecto

```
crud/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── ProductController.php    # Controlador CRUD
│   │   └── Requests/
│   │       └── ProductRequest.php       # Validación de formularios
│   ├── Models/
│   │   └── Product.php                  # Modelo de Producto
│   └── Providers/
│       └── AppServiceProvider.php       # Configuración Schema
├── database/
│   └── migrations/
│       └── 2025_10_06_002757_create_products_table.php
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   └── app.blade.php           # Layout principal
│   │   └── product/
│   │       ├── index.blade.php         # Listado
│   │       ├── create.blade.php        # Formulario crear
│   │       ├── edit.blade.php          # Formulario editar
│   │       ├── show.blade.php          # Ver detalles
│   │       └── form.blade.php          # Campos del formulario
│   └── sass/
│       └── app.scss                     # Estilos Bootstrap
└── routes/
    └── web.php                          # Definición de rutas
```

## 🚀 Uso

### Iniciar el Servidor de Desarrollo

```bash
php artisan serve
```

La aplicación estará disponible en: **http://127.0.0.1:8000**

### Acceder al CRUD de Productos

Navega a: **http://127.0.0.1:8000/products**

## 🛣️ Rutas Disponibles

| Método | URI | Acción | Descripción |
|--------|-----|--------|-------------|
| GET | `/products` | index | Listar todos los productos |
| GET | `/products/create` | create | Mostrar formulario de creación |
| POST | `/products` | store | Guardar nuevo producto |
| GET | `/products/{id}` | show | Mostrar detalles del producto |
| GET | `/products/{id}/edit` | edit | Mostrar formulario de edición |
| PUT/PATCH | `/products/{id}` | update | Actualizar producto |
| DELETE | `/products/{id}` | destroy | Eliminar producto |

### Ver todas las rutas

```bash
php artisan route:list
```

## 💾 Base de Datos

### Estructura de la Tabla `products`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | BIGINT | Clave primaria (auto-incremental) |
| description | VARCHAR(191) | Descripción del producto |
| price | DOUBLE(8,2) | Precio del producto |
| stock | INTEGER | Cantidad en inventario |
| created_at | TIMESTAMP | Fecha de creación |
| updated_at | TIMESTAMP | Fecha de última actualización |

### Ejemplo de Migración

```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('description');
    $table->double('price', 8, 2);
    $table->integer('stock');
    $table->timestamps();
});
```

## 🛠️ Tecnologías Utilizadas

### Backend
- **Laravel 11.x** - Framework PHP
- **PHP 8.2+** - Lenguaje de programación
- **MySQL 8.0+** - Base de datos

### Frontend
- **Bootstrap 5.3** - Framework CSS
- **Font Awesome 6.4** - Iconos
- **Vite** - Build tool
- **Blade** - Motor de plantillas

### Herramientas de Desarrollo
- **Composer** - Gestor de dependencias PHP
- **NPM** - Gestor de paquetes Node.js
- **ibex/crud-generator** - Generador CRUD automático
- **laravel/ui** - Scaffolding de interfaz

## 📝 Modelo Product

### Propiedades Fillable

```php
protected $fillable = [
    'description',
    'price',
    'stock'
];
```

Esto permite la asignación masiva de estos campos al crear o actualizar productos.

## 🎨 Características del Frontend

### Layout Principal (`layouts/app.blade.php`)
- Navbar responsive
- Bootstrap 5.3 desde CDN
- Font Awesome para iconos
- Estructura modular con secciones

### Vistas de Producto
- **Index**: Tabla con listado, búsqueda y paginación
- **Create**: Formulario de creación con validación
- **Edit**: Formulario de edición pre-llenado
- **Show**: Vista de detalles en formato card
- **Form**: Componente reutilizable de campos

## 🔒 Validación

Las validaciones se manejan en `ProductRequest.php`:

```php
public function rules()
{
    return [
        'description' => 'required|string|max:191',
        'price' => 'required|numeric|min:0',
        'stock' => 'required|integer|min:0'
    ];
}
```

## 📊 Comandos Útiles

```bash
# Limpiar cachés
php artisan config:clear
php artisan cache:clear
php artisan view:clear

# Refrescar base de datos
php artisan migrate:fresh

# Refrescar base de datos con seeders
php artisan migrate:fresh --seed

# Crear un nuevo controlador CRUD
php artisan make:crud NombreModelo

# Ver rutas registradas
php artisan route:list

# Compilar assets en modo desarrollo
npm run dev

# Compilar assets para producción
npm run build
```

## 🐛 Solución de Problemas

### Error: "Unknown database 'db929'"
Asegúrate de que la base de datos existe o permite que Laravel la cree automáticamente durante la migración.

### Error: "Vite manifest not found"
Ejecuta `npm run build` para compilar los assets.

### Error: "Class ProductController not found"
Ejecuta `composer dump-autoload` para regenerar el autoload.

### Errores de longitud de cadena
Verifica que `Schema::defaultStringLength(191)` esté en `AppServiceProvider.php`.

## 📚 Recursos Adicionales

- [Documentación de Laravel](https://laravel.com/docs)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3)
- [Font Awesome Icons](https://fontawesome.com/icons)
- [ibex/crud-generator](https://github.com/ibex-technology/crud-generator)

## 👨‍💻 Desarrollo

### Requisitos para Desarrollo
1. Editor de código (VS Code, PhpStorm, etc.)
2. Extensión PHP Intelephense
3. Extensión Laravel Blade Snippets
4. Git para control de versiones

### Buenas Prácticas
- Usa migraciones para cambios en la base de datos
- Valida todos los inputs del usuario
- Sigue las convenciones de Laravel
- Documenta tu código
- Usa control de versiones (Git)

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## ✍️ Autor

Desarrollado siguiendo el tutorial de Ing. Irina Fong

---

**¡Gracias por usar este CRUD de Laravel! 🚀**
# CrudLaravel
