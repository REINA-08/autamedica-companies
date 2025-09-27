# Autamedica Companies Portal

Portal empresarial para gestión corporativa de salud y medicina ocupacional.

## 🚀 Inicio Rápido

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Build para producción
npm run build

# Deploy en Cloudflare Pages
npm run deploy:cloudflare
```

## 🏗️ Arquitectura

- **Next.js 15** con App Router
- **React 18** con componentes modernos
- **@autamedica/core** - Paquete compartido con auth, UI, types
- **Supabase** - Backend y autenticación
- **Cloudflare Pages** - Hosting y deploy

## 🔗 URLs

- **Desarrollo**: http://localhost:3003
- **Producción**: https://autamedica-companies.pages.dev

## 📦 Dependencias Principales

- `@autamedica/core` - Componentes y utilidades compartidas
- `@supabase/supabase-js` - Cliente de Supabase
- `@nextui-org/react` - Componentes UI
- `framer-motion` - Animaciones
- `recharts` - Dashboards empresariales

## 🛠️ Scripts Disponibles

- `dev` - Servidor de desarrollo en puerto 3003
- `build` - Build de Next.js
- `build:cloudflare` - Build optimizado para Cloudflare
- `deploy:cloudflare` - Deploy automático a Cloudflare Pages
- `lint` - Ejecutar ESLint
- `type-check` - Verificar tipos TypeScript

## 🏢 Funcionalidades Empresariales

### Gestión de Empleados
- Dashboard de salud corporativa
- Exámenes médicos ocupacionales
- Seguimiento de vacunaciones
- Reportes de ausentismo

### Medicina Ocupacional
- Evaluaciones de riesgo laboral
- Programas de prevención
- Certificados médicos
- Cumplimiento normativo

### Analytics y Reportes
- KPIs de salud empresarial
- Costos médicos por departamento
- Tendencias de salud laboral
- Exportación de datos

## 🔐 Variables de Entorno

Copiar `.env.example` a `.env.local`:

```bash
cp .env.example .env.local
```

Configurar las variables necesarias para Supabase y servicios empresariales.