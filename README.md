# 🚀 DesarrolloTotal - Landing Page Nuxt 4

Una landing page moderna y completamente funcional construida con **Nuxt 4**, **Nuxt UI** y **Tailwind CSS**, diseñada para demostrar las mejores prácticas de desarrollo full-stack.

![Nuxt 4](https://img.shields.io/badge/Nuxt-4.x-00DC82?logo=nuxt.js&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3.x-4FC08D?logo=vue.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?logo=typescript&logoColor=white)

## 🌟 Características

- ✨ **Diseño Moderno**: Interfaz elegante con gradientes, glassmorphism y animaciones fluidas
- 🎭 **Animaciones**: Transiciones personalizadas con Tailwind CSS y CSS animations
- 📱 **Totalmente Responsive**: Optimizado para todos los dispositivos
- 🚀 **Nuxt 4**: Aprovecha las últimas características del framework
- 🎨 **Nuxt UI**: Componentes hermosos y accesibles listos para usar
- 🌐 **Internacionalización**: Completamente en español
- 📝 **Formulario Mock**: Sistema de contacto con validación y feedback visual

## 🖥️ Demo en Vivo

Puedes ver la aplicación funcionando en: [DesarrolloTotal en Vercel](https://tecplus-nuxt.vercel.app/)

## 🛠️ Tecnologías Utilizadas

- **[Nuxt 4](https://nuxt.com/)** - Framework Vue.js para producción
- **[Vue 3](https://vuejs.org/)** - Framework JavaScript progresivo
- **[Nuxt UI](https://ui.nuxt.com/)** - Librería de componentes UI
- **[Tailwind CSS](https://tailwindcss.com/)** - Framework CSS utility-first
- **[TypeScript](https://www.typescriptlang.org/)** - Superset de JavaScript tipado
- **[Vercel](https://vercel.com/)** - Plataforma de deployment

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** (versión 18.x o superior)
- **npm** (viene con Node.js) o **pnpm** (recomendado)

### Instalación de Node.js

#### Windows/macOS:
Descarga e instala Node.js desde [nodejs.org](https://nodejs.org/)


#### Verificar instalación:
```bash
node --version
npm --version
```

### Instalación de pnpm (Recomendado)

pnpm es más rápido y eficiente que npm:

```bash
# Usando npm
npm install -g pnpm

# Verificar instalación
pnpm --version
```

## 🚀 Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone https://github.com/CatalinaSchencke/tecplus-nuxt
cd tecplus-nuxt
```

### 2. Instalar Dependencias

#### Con pnpm (Recomendado):
```bash
pnpm install
```

#### Con npm:
```bash
npm install
```


### 3. Ejecutar en Modo Desarrollo

#### Con pnpm:
```bash
pnpm dev
```

#### Con npm:
```bash
npm run dev
```

La aplicación estará disponible en: `http://localhost:3000`

## 📦 Scripts Disponibles

```bash
# Desarrollo
pnpm dev          # Inicia el servidor de desarrollo
npm run dev

# Construcción
pnpm build        # Construye la aplicación para producción
npm run build

# Preview
pnpm preview      # Vista previa de la construcción de producción
npm run preview

# Análisis
pnpm analyze      # Analiza el bundle de la aplicación
npm run analyze

# Linting
pnpm lint         # Ejecuta ESLint
npm run lint

pnpm lint:fix     # Ejecuta ESLint y corrige errores automáticamente
npm run lint:fix
```

## 🌐 Deployment en Vercel

Este código lo puedes ver funcionando en  https://tecplus-nuxt.vercel.app/

### ¿Cómo deploy el repositorio en Vercel?

### Opción 1: Deployment Automático (Recomendado)

1. **Conecta tu repositorio**:
   - Ve a [vercel.com](https://vercel.com)
   - Inicia sesión con tu cuenta de GitHub/GitLab/Bitbucket
   - Importa tu proyecto desde el repositorio

2. **Configuración automática**:
   - Vercel detectará automáticamente que es un proyecto Nuxt
   - Usará la configuración predeterminada

3. **Variables de entorno** (si las usas):
   ```
   NUXT_PUBLIC_SITE_URL=https://tu-dominio.vercel.app
   NUXT_PUBLIC_CONTACT_EMAIL=contacto@tudominio.com
   ```

### Opción 2: Deployment Manual con CLI

1. **Instalar Vercel CLI**:
   ```bash
   pnpm add -g vercel
   # o
   npm install -g vercel
   ```

2. **Iniciar sesión**:
   ```bash
   vercel login
   ```

3. **Deployar**:
   ```bash
   vercel --prod
   ```

### Configuración Personalizada de Vercel

Si necesitas configuración personalizada, crea `vercel.json`:

```json
{
  "buildCommand": "pnpm build",
  "outputDirectory": ".output/public",
  "devCommand": "pnpm dev",
  "installCommand": "pnpm install"
}
```

## 📁 Estructura del Proyecto

```
tecplus-nuxt
├── .gitignore
├── .npmrc
├── app
│   ├── app.config.ts
│   ├── app.vue
│   ├── assets
│   │   └── css
│   │       └── main.css
│   └── pages
│       └── index.vue
├── eslint.config.mjs
├── nuxt.config.ts
├── package.json
├── pnpm-lock.yaml
├── public
│   └── favicon.ico
├── README.md
└── tsconfig.json
```

## 🎨 Personalización

### Colores y Tema

Los colores principales se definen en `main.css` donde está aplicado tailwind:

```javascript
@import "tailwindcss";
@import "@nuxt/ui";

@theme static {
    --color-primary : oklch(71.4% 0.203 305.504);
    --color-green-50: #effdf5;
    ...
}
```

### Componentes UI

Todos los componentes UI se pueden personalizar a través de la configuración de Nuxt UI en `nuxt.config.ts`:

```typescript
export default defineNuxtConfig({
  ui: {
    primary: 'blue',
    gray: 'slate'
  }
})
```

### Animaciones

Las animaciones personalizadas están definidas en el `<style>` del componente principal. Puedes modificarlas o agregar nuevas siguiendo el mismo patrón.

## 🔧 Solución de Problemas

### Error de Módulos

Si encuentras errores relacionados con módulos faltantes:

```bash
# Limpiar cache y reinstalar
rm -rf node_modules .nuxt .output
pnpm install
```

### Problemas de Puerto

Si el puerto 3000 está ocupado:

```bash
# Usar un puerto diferente
pnpm dev --port 3001
```

### Problemas de Build

Para problemas de construcción:

```bash
# Limpiar y reconstruir
pnpm clean
pnpm build
```


⭐ ¡No olvides dar una estrella al proyecto si te fue útil!

**Hecho con ❤️ para la comunidad de desarrolladores**
