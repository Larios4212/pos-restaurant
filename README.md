# 🍽️ POS Restaurant — Sistema de Punto de Venta para Restaurantes

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**Sistema completo de Punto de Venta moderno para restaurantes, con mentalidad de producto real y arquitectura SaaS-ready.**

</div>

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Stack Tecnológico](#-stack-tecnológico)
- [Capturas](#-capturas)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación Rápida con Docker](#-instalación-rápida-con-docker)
- [Instalación Manual](#-instalación-manual)
- [Variables de Entorno](#-variables-de-entorno)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [API Endpoints](#-api-endpoints)
- [Usuarios por Defecto](#-usuarios-por-defecto)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

---

## ✨ Características

### 🖥️ Dashboard
- Resumen de ventas del día (ingresos, órdenes, ticket promedio, ocupación)
- Gráfico de ingresos semanales
- Distribución por método de pago
- Productos más vendidos
- Ventas por hora
- Estado de mesas en tiempo real

### 🛒 Módulo POS (Punto de Venta)
- Interfaz táctil optimizada para tablets y pantallas
- Selección de productos por categorías con búsqueda
- Carrito lateral con cantidades editables
- Cálculo automático de impuestos (IVA 16%)
- Modal de pago: efectivo, tarjeta o mixto
- Cálculo de cambio automático
- Asociación de mesa y mesero a la orden

### 📦 Gestión de Productos
- CRUD completo de productos y variantes
- Categorías con colores personalizables
- Cálculo de márgenes de ganancia
- Estado activo/inactivo
- Filtros por categoría y búsqueda

### 🪑 Gestión de Mesas
- Vista visual del plano del restaurante
- Estados: disponible, ocupada, reservada, en limpieza
- Indicadores de color por estado
- Filtro por zona (terraza, salón principal, barra, VIP)
- Visualización de orden activa por mesa

### 📊 Inventario
- Control de stock con alertas de bajo inventario
- Barras de progreso visuales para niveles de stock
- Movimientos de reabastecimiento y ajuste
- Historial de movimientos por producto
- Alertas cuando el stock baja del mínimo

### 👥 Gestión de Usuarios
- Roles: Administrador, Cajero, Mesero, Cocina
- CRUD de usuarios con validación
- Activar/desactivar cuentas
- Control de acceso basado en roles (RBAC)

### 🧾 Órdenes
- Listado de órdenes con filtros por estado
- Detalle completo de cada orden
- Ciclo de vida: abierta → en progreso → lista → entregada → pagada
- Cancelación con restauración de inventario

### 🔐 Autenticación
- Login con JWT (JSON Web Tokens)
- Refresh tokens
- Protección de rutas por rol
- Sesión persistente

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| **Frontend** | React 18, TypeScript, Vite 5, TailwindCSS 3 |
| **Estado** | Zustand |
| **Gráficos** | Recharts |
| **Iconos** | Lucide React |
| **Backend** | Node.js, Express, TypeScript |
| **Base de Datos** | PostgreSQL 16 |
| **Auth** | JWT + bcrypt |
| **Validación** | Zod |
| **Contenedores** | Docker + Docker Compose |

---

## 📋 Requisitos Previos

### Con Docker (recomendado):
- [Docker](https://www.docker.com/) v20+
- [Docker Compose](https://docs.docker.com/compose/) v2+

### Sin Docker:
- [Node.js](https://nodejs.org/) v18+
- [PostgreSQL](https://www.postgresql.org/) v15+
- [npm](https://www.npmjs.com/) v9+

---

## 🐳 Instalación Rápida con Docker

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/pos-restaurant.git
cd pos-restaurant

# 2. Levantar todos los servicios
docker compose up -d

# 3. ¡Listo! Abrir en el navegador
#    Frontend: http://localhost:80
#    Backend:  http://localhost:3000
#    API Health: http://localhost:3000/api/health
```

Docker Compose levanta automáticamente:
- 🐘 PostgreSQL 16 con esquema y datos iniciales
- ⚙️ Backend Express en puerto 3000
- 🌐 Frontend React (nginx) en puerto 80

---

## 🔧 Instalación Manual

### 1. Base de datos

```bash
# Crear la base de datos
createdb pos_restaurant

# Ejecutar el esquema inicial
psql -d pos_restaurant -f database/init.sql
```

### 2. Backend

```bash
cd backend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales de PostgreSQL

# Ejecutar el seed (datos de prueba)
npx tsx src/database/seed.ts

# Iniciar en modo desarrollo
npm run dev
```

El backend se inicia en `http://localhost:3000`

### 3. Frontend

```bash
cd frontend

# Instalar dependencias
npm install

# Iniciar en modo desarrollo
npm run dev
```

El frontend se inicia en `http://localhost:5173`

---

## ⚙️ Variables de Entorno

Crea un archivo `.env` en la carpeta `backend/` basado en `.env.example`:

```env
# Servidor
PORT=3000
NODE_ENV=development

# Base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=pos_restaurant
DB_USER=postgres
DB_PASSWORD=postgres123

# JWT
JWT_SECRET=tu_clave_secreta_super_segura_aqui
JWT_EXPIRES_IN=24h

# CORS
CORS_ORIGIN=http://localhost:5173
```

---

## 📁 Estructura del Proyecto

```
pos-restaurant/
├── 🐳 docker-compose.yml
├── 📋 .gitignore
│
├── 🗄️ database/
│   └── init.sql                  # Esquema + datos iniciales
│
├── ⚙️ backend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── Dockerfile
│   ├── .env.example
│   └── src/
│       ├── index.ts              # Entry point
│       ├── config/
│       │   ├── env.ts            # Variables de entorno
│       │   └── database.ts       # Pool de conexiones PG
│       ├── middleware/
│       │   ├── auth.ts           # JWT authentication
│       │   ├── roles.ts          # Role-based authorization
│       │   ├── errorHandler.ts   # Error handling
│       │   └── validate.ts       # Zod validation
│       ├── database/
│       │   └── seed.ts           # Datos de prueba
│       └── modules/
│           ├── auth/             # Login, registro, perfil
│           ├── users/            # CRUD usuarios
│           ├── categories/       # CRUD categorías
│           ├── products/         # CRUD productos + variantes
│           ├── orders/           # Gestión de órdenes
│           ├── tables/           # Gestión de mesas
│           ├── inventory/        # Control de inventario
│           └── dashboard/        # Estadísticas y resumen
│
└── 🌐 frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    ├── tailwind.config.js
    ├── Dockerfile
    ├── nginx.conf
    ├── index.html
    └── src/
        ├── main.tsx
        ├── App.tsx               # Router principal
        ├── index.css             # Estilos globales + Tailwind
        ├── types/index.ts        # Interfaces TypeScript
        ├── api/
        │   ├── client.ts         # Axios instance + interceptors
        │   └── endpoints.ts      # Funciones de API
        ├── store/
        │   ├── authStore.ts      # Zustand - autenticación
        │   └── cartStore.ts      # Zustand - carrito POS
        ├── layouts/
        │   └── MainLayout.tsx    # Sidebar + navegación
        └── pages/
            ├── LoginPage.tsx
            ├── DashboardPage.tsx
            ├── POSPage.tsx
            ├── OrdersPage.tsx
            ├── ProductsPage.tsx
            ├── TablesPage.tsx
            ├── InventoryPage.tsx
            └── UsersPage.tsx
```

---

## 🔌 API Endpoints

### Auth
| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/auth/login` | Iniciar sesión |
| POST | `/api/auth/register` | Registrar usuario |
| GET | `/api/auth/profile` | Obtener perfil |

### Usuarios
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/users` | Listar usuarios |
| GET | `/api/users/:id` | Obtener usuario |
| POST | `/api/users` | Crear usuario |
| PUT | `/api/users/:id` | Actualizar usuario |
| PATCH | `/api/users/:id/toggle-status` | Activar/desactivar |

### Categorías
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/categories` | Listar categorías |
| POST | `/api/categories` | Crear categoría |
| PUT | `/api/categories/:id` | Actualizar categoría |
| DELETE | `/api/categories/:id` | Eliminar categoría |

### Productos
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/products` | Listar productos |
| GET | `/api/products/:id` | Obtener producto |
| POST | `/api/products` | Crear producto |
| PUT | `/api/products/:id` | Actualizar producto |
| DELETE | `/api/products/:id` | Eliminar producto |

### Órdenes
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/orders` | Listar órdenes |
| GET | `/api/orders/:id` | Obtener orden |
| POST | `/api/orders` | Crear orden |
| POST | `/api/orders/:id/items` | Agregar items |
| PATCH | `/api/orders/:id/status` | Cambiar estado |
| POST | `/api/orders/:id/pay` | Pagar orden |
| POST | `/api/orders/:id/cancel` | Cancelar orden |

### Mesas
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/tables` | Listar mesas |
| POST | `/api/tables` | Crear mesa |
| PUT | `/api/tables/:id` | Actualizar mesa |
| PATCH | `/api/tables/:id/status` | Cambiar estado |
| DELETE | `/api/tables/:id` | Eliminar mesa |

### Inventario
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/inventory` | Listar inventario |
| GET | `/api/inventory/low-stock` | Stock bajo |
| POST | `/api/inventory/:id/restock` | Reabastecer |
| POST | `/api/inventory/:id/adjust` | Ajustar stock |
| GET | `/api/inventory/:id/movements` | Movimientos |

### Dashboard
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/dashboard/summary` | Resumen completo |

---

## 👤 Usuarios por Defecto

Después de ejecutar el seed, estos usuarios estarán disponibles:

| Rol | Email | Contraseña |
|-----|-------|------------|
| **Admin** | admin@posrestaurant.com | admin123 |
| **Cajero** | cajero@posrestaurant.com | cajero123 |
| **Mesero** | mesero@posrestaurant.com | mesero123 |

---

## 🎨 Diseño

- **Tema oscuro** con acentos en violeta/brand
- **Glassmorphism** en paneles y cards
- **Responsive**: funciona en desktop, tablet y móvil
- **Animaciones suaves** para transiciones
- **Diseño táctil** optimizado para el módulo POS
- **Tipografía**: Inter (Google Fonts)

---

## 📝 Scripts Disponibles

### Backend
```bash
npm run dev      # Desarrollo con hot-reload (tsx watch)
npm run build    # Compilar TypeScript
npm run start    # Iniciar producción
npm run seed     # Poblar base de datos con datos de prueba
```

### Frontend
```bash
npm run dev      # Desarrollo con Vite HMR
npm run build    # Build de producción
npm run preview  # Preview del build
```

---

## 🤝 Contribuir

1. Fork el proyecto
2. Crea tu rama (`git checkout -b feature/nueva-funcion`)
3. Commit tus cambios (`git commit -m 'feat: agregar nueva función'`)
4. Push a la rama (`git push origin feature/nueva-funcion`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

<div align="center">

Hecho con ❤️ para la industria restaurantera

**[⬆ Volver arriba](#-pos-restaurant--sistema-de-punto-de-venta-para-restaurantes)**

</div>
