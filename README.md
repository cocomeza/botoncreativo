# 🎨 Botón Creativo

> **Sitio web profesional para agencia de diseño y marketing digital**

Plataforma digital moderna que representa la identidad de **Botón Creativo**, una agencia creativa especializada en diseño web, diseño gráfico, contenido audiovisual y gestión de redes sociales para el mercado argentino.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6.3-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-5.4.19-646CFF?logo=vite)

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Demo](#-demo)
- [Tecnologías](#-tecnologías)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Uso](#-uso)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Scripts Disponibles](#-scripts-disponibles)
- [Contribución](#-contribución)
- [Licencia](#-licencia)
- [Contacto](#-contacto)

---

## ✨ Características

### 🎯 Secciones Principales

- **Hero Section**: Presentación impactante con llamado a la acción
- **Servicios**: Catálogo completo de soluciones creativas
  - 🌐 Páginas Web
  - 🎨 Diseño Gráfico
  - 🎬 Contenido Audiovisual
  - 👥 Community Manager
- **Portfolio**: Galería de trabajos y proyectos realizados
- **Contacto**: Formulario de contacto integrado
- **FAQ**: Preguntas frecuentes para resolver dudas comunes

### 🚀 Funcionalidades Técnicas

- ✅ **Diseño Responsive**: Optimizado para móviles, tablets y desktop
- ✅ **Navegación Suave**: Scroll animado entre secciones
- ✅ **Menú Mobile**: Hamburger menu para dispositivos móviles
- ✅ **Efectos de Scroll**: Navbar dinámico que cambia al hacer scroll
- ✅ **Animaciones**: Transiciones suaves con Framer Motion
- ✅ **Componentes UI**: Librería completa con Radix UI
- ✅ **Formularios**: Validación con React Hook Form y Zod
- ✅ **Base de Datos**: Integración con PostgreSQL via Drizzle ORM
- ✅ **API REST**: Backend con Express.js

---

## 🎬 Demo

🔗 **Repositorio**: [github.com/cocomeza/botoncreativo](https://github.com/cocomeza/botoncreativo)

*(Agrega aquí tu URL de producción cuando esté desplegado)*

---

## 🛠 Tecnologías

### Frontend

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **React** | 18.3.1 | Librería de UI |
| **TypeScript** | 5.6.3 | Tipado estático |
| **Vite** | 5.4.19 | Build tool y dev server |
| **Tailwind CSS** | 3.4.17 | Framework de CSS |
| **Wouter** | 3.3.5 | Routing ligero |
| **Framer Motion** | 11.13.1 | Animaciones |
| **Radix UI** | - | Componentes accesibles |
| **Lucide React** | 0.453.0 | Iconos |
| **React Hook Form** | 7.55.0 | Manejo de formularios |
| **Zod** | 3.24.2 | Validación de schemas |
| **TanStack Query** | 5.60.5 | Gestión de estado servidor |

### Backend

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **Node.js** | - | Runtime de JavaScript |
| **Express** | 4.21.2 | Framework web |
| **Drizzle ORM** | 0.39.1 | ORM para PostgreSQL |
| **PostgreSQL** | - | Base de datos |
| **Passport.js** | 0.7.0 | Autenticación |
| **Express Session** | 1.18.1 | Manejo de sesiones |
| **WebSockets** | 8.18.0 | Comunicación en tiempo real |

### DevOps & Tools

- **ESBuild**: Bundler para producción
- **TSX**: TypeScript execution
- **Drizzle Kit**: Migraciones de base de datos
- **PostCSS**: Procesamiento de CSS

---

## 📦 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** (versión 18 o superior)
- **npm** o **yarn** (gestor de paquetes)
- **PostgreSQL** (versión 14 o superior)
- **Git** (para clonar el repositorio)

---

## 🚀 Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/cocomeza/botoncreativo.git
cd botoncreativo
```

### 2. Instalar Dependencias

```bash
npm install
```

o si usas yarn:

```bash
yarn install
```

---

## ⚙️ Configuración

### 1. Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
# Base de Datos
DATABASE_URL=postgresql://usuario:contraseña@localhost:5432/botoncreativo

# Servidor
PORT=3000
NODE_ENV=development

# Sesión (genera una clave segura)
SESSION_SECRET=tu_clave_secreta_aqui
```

### 2. Configurar Base de Datos

Ejecuta las migraciones de Drizzle:

```bash
npm run db:push
```

Esto creará todas las tablas necesarias en tu base de datos PostgreSQL.

---

## 💻 Uso

### Modo Desarrollo

Inicia el servidor de desarrollo:

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173` (frontend) y el backend en `http://localhost:3000`.

### Modo Producción

#### 1. Construir el Proyecto

```bash
npm run build
```

#### 2. Iniciar el Servidor

```bash
npm start
```

---

## 📁 Estructura del Proyecto

```
botoncreativo-main/
├── client/                    # Frontend React
│   └── src/
│       ├── components/        # Componentes reutilizables
│       │   ├── navigation.tsx
│       │   ├── hero-section.tsx
│       │   ├── services-section.tsx
│       │   ├── portfolio-section.tsx
│       │   ├── contact-section.tsx
│       │   ├── faq-section.tsx
│       │   ├── footer.tsx
│       │   └── ui/            # Componentes UI (Radix)
│       ├── pages/             # Páginas de la aplicación
│       │   ├── home.tsx
│       │   └── not-found.tsx
│       ├── hooks/             # Custom React Hooks
│       ├── lib/               # Utilidades y configuración
│       ├── main.tsx           # Punto de entrada
│       └── index.css          # Estilos globales
│
├── server/                    # Backend Express
│   ├── index.ts               # Servidor principal
│   ├── routes.js              # Rutas API
│   ├── storage.js             # Lógica de almacenamiento
│   └── vite.js                # Integración Vite
│
├── shared/                    # Código compartido
│   └── schema.ts              # Schemas Drizzle ORM
│
├── attached_assets/           # Recursos estáticos
├── migrations/                # Migraciones de BD
│
├── components.json            # Config de componentes
├── drizzle.config.ts          # Config Drizzle ORM
├── vite.config.ts             # Config Vite
├── tailwind.config.ts         # Config Tailwind
├── tsconfig.json              # Config TypeScript
├── package.json               # Dependencias y scripts
└── README.md                  # Este archivo
```

---

## 📜 Scripts Disponibles

| Script | Comando | Descripción |
|--------|---------|-------------|
| **Desarrollo** | `npm run dev` | Inicia servidor de desarrollo |
| **Build** | `npm run build` | Compila para producción |
| **Start** | `npm start` | Inicia servidor en producción |
| **Verificación de Tipos** | `npm run check` | Verifica tipos TypeScript |
| **Migraciones DB** | `npm run db:push` | Aplica cambios a la base de datos |

---

## 🎨 Personalización

### Colores y Estilos

Los colores y estilos principales se pueden modificar en:

- `tailwind.config.ts` - Configuración de Tailwind CSS
- `client/src/index.css` - Variables CSS personalizadas
- `client/src/styles.css` - Estilos adicionales

### Contenido

Para modificar el contenido de las secciones:

- **Servicios**: `client/src/components/services-section.tsx`
- **Portfolio**: `client/src/components/portfolio-section.tsx`
- **FAQ**: `client/src/components/faq-section.tsx`
- **Contacto**: `client/src/components/contact-section.tsx`

---

## 🤝 Contribución

Las contribuciones son bienvenidas. Si deseas contribuir:

1. Haz un Fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add: nueva característica'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Convenciones de Código

- Usar TypeScript para todo código nuevo
- Seguir las guías de estilo de React y TypeScript
- Escribir tests cuando sea aplicable
- Documentar funciones y componentes complejos

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 📞 Contacto

**Botón Creativo** - Agencia de Diseño y Marketing Digital

- 🌐 **Web**: https://botoncreativo.onrender.com/
- 📧 **Email**: boton.creativo.ar@gmail.com
- 📱 **Instagram**: https://www.instagram.com/boton.creativo.ar?igsh=c3NhZXV0OHMwNW81
- 💼 **LinkedIn**: https://www.linkedin.com/in/maxi-meza

---

## 🙏 Agradecimientos

- [React](https://react.dev/) - Librería UI
- [Vite](https://vitejs.dev/) - Build tool
- [Tailwind CSS](https://tailwindcss.com/) - Framework CSS
- [Radix UI](https://www.radix-ui.com/) - Componentes accesibles
- [Lucide](https://lucide.dev/) - Iconos
- [Drizzle ORM](https://orm.drizzle.team/) - ORM TypeScript

---

<div align="center">
  
**Hecho por por Botón Creativo**

*Transformamos ideas en experiencias digitales*

</div>

