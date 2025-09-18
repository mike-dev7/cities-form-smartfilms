# Cities Form App

Una aplicación web desarrollada con Laravel 12, Vue.js 3 e Inertia.js para el manejo de formularios de ciudades.

## 🚀 Tecnologías utilizadas

- **Backend**: Laravel 12.x
- **Frontend**: Vue.js 3.x con Inertia.js
- **Autenticación**: Laravel Jetstream con Fortify
- **Estilos**: Tailwind CSS
- **Base de datos**: SQLite
- **Build tool**: Vite

## 📋 Requisitos del sistema

### Versiones requeridas:
- **PHP**: >= 8.2
- **Composer**: Última versión estable
- **Node.js**: >= 18.x
- **npm**: >= 9.x
- **SQLite**: 3.x

### Dependencias principales:
- Laravel Framework: ^12.0
- Laravel Jetstream: ^5.3
- Laravel Sanctum: ^4.0
- Inertia.js: ^2.0
- Vue.js: ^3.3.13
- Vite: ^7.0.4

## 🛠️ Instalación y configuración local

### 1. Clona el repositorio
```bash
git clone <url-del-repositorio>
cd cities-form-app
```

### 2. Instala las dependencias de PHP
```bash
composer install
```

### 3. Instala las dependencias de JavaScript
```bash
# Instala el plugin de Vue para Vite
npm install @vitejs/plugin-vue@latest --save-dev --legacy-peer-deps

# Instala todas las dependencias
npm install --legacy-peer-deps
```

### 4. Configura el entorno
```bash
# Copia el archivo de configuración
cp .env.example .env

# Genera la clave de la aplicación
php artisan key:generate
```

### 5. Configura la base de datos
```bash
# Ejecuta las migraciones
php artisan migrate

# (Opcional) Ejecuta los seeders
php artisan db:seed
```

### 6. Compila los assets
```bash
npm run dev
```

## 🚀 Ejecución del proyecto

**IMPORTANTE**: Para el desarrollo local necesitas tener activos tanto el servidor de Node.js como el de PHP.

### Opción 1: Ejecutar servidores por separado

**Terminal 1 - Servidor PHP:**
```bash
php artisan serve
```

**Terminal 2 - Servidor de desarrollo (Vite):**
```bash
npm run dev
```

### Opción 2: Ejecutar ambos servidores con un comando
```bash
composer run dev
```

El proyecto estará disponible en:
- **Frontend**: [http://localhost:8000](http://localhost:8000)
- **Vite Dev Server**: [http://localhost:5173](http://localhost:5173)

## 📁 Estructura del proyecto

```
cities-form-app/
├── app/
│   ├── Actions/          # Acciones de Jetstream/Fortify
│   ├── Http/Controllers/ # Controladores
│   ├── Models/          # Modelos Eloquent
│   └── Providers/       # Service Providers
├── database/
│   ├── migrations/      # Migraciones de base de datos
│   └── seeders/         # Seeders
├── resources/
│   ├── js/
│   │   ├── Components/  # Componentes Vue.js
│   │   ├── Layouts/     # Layouts de la aplicación
│   │   └── Pages/       # Páginas de Inertia.js
│   └── css/            # Estilos CSS
└── routes/             # Rutas de la aplicación
```

## 🔧 Comandos útiles

```bash
# Desarrollo
npm run dev              # Compila assets en modo desarrollo
npm run build            # Compila assets para producción

# Laravel
php artisan serve        # Inicia el servidor de desarrollo
php artisan migrate      # Ejecuta migraciones
php artisan migrate:fresh # Reinicia la base de datos
php artisan tinker       # Abre la consola de Laravel

# Testing
php artisan test         # Ejecuta las pruebas
```

## 🐛 Solución de problemas

### Error de dependencias de npm
Si encuentras problemas con las dependencias de npm, usa:
```bash
npm install --legacy-peer-deps
```

### Error de permisos en storage
```bash
chmod -R 775 storage bootstrap/cache
```

### Limpiar caché
```bash
php artisan config:clear
php artisan cache:clear
php artisan view:clear
```

## 📝 Notas de desarrollo

- El proyecto utiliza **Laravel Jetstream** para autenticación y gestión de usuarios
- **Inertia.js** se encarga de la comunicación entre Laravel y Vue.js
- **Tailwind CSS** se usa para el diseño y estilos
- La base de datos por defecto es **SQLite** (archivo: `database/database.sqlite`)

## 📞 Soporte

Si tienes dudas o problemas:
1. Revisa la documentación oficial de [Laravel](https://laravel.com/docs)
2. Consulta la documentación de [Vue.js](https://vuejs.org/guide/)
3. Revisa la documentación de [Inertia.js](https://inertiajs.com/)

---

**Desarrollado con ❤️ usando Laravel y Vue.js**
