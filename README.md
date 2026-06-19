# NexCRM — La Plataforma Todo-en-Uno del Futuro

Landing page de **NexCRM**, una plataforma CRM moderna con e-commerce digital, captación de leads desde redes sociales, inteligencia artificial y analytics en tiempo real.

---

## Descripcion

NexCRM es una solución todo-en-uno diseñada para creadores y empresas digitales. La landing page presenta todas las funcionalidades de la plataforma con un diseño oscuro y moderno, listo para producción.

### Secciones incluidas

- **Hero** — Propuesta de valor principal con estadísticas de uso
- **Features** — CRM, tienda digital, social media, IA, analytics y comunicaciones omnicanal
- **Dashboard Preview** — Vista en tiempo real con KPIs, gráfica de ingresos y pipeline de ventas
- **Inteligencia Artificial** — Flujo automático de leads y automatizaciones no-code
- **Integraciones** — +18 integraciones nativas (Instagram, TikTok, Stripe, WhatsApp, etc.)
- **Precios** — Planes Starter ($29/mes), Pro ($79/mes) y Enterprise (custom)
- **CTA final** y **Footer**

---

## Stack tecnologico

| Capa | Tecnologia |
|------|-----------|
| Frontend | HTML5, CSS3 (variables CSS, grid, flexbox), JavaScript vanilla |
| Fuentes | Google Fonts — Inter + Space Grotesk |
| Servidor | [serve](https://github.com/vercel/serve) v14 |
| Runtime | Node.js >= 18 |
| Deploy | Railway |

---

## Estructura del proyecto

```
Mi CRM Basic/
├── index.html        # Landing page completa (HTML + CSS + JS en un solo archivo)
├── package.json      # Dependencias y scripts npm
├── package-lock.json # Lock file para instalacion deterministica
├── railway.json      # Configuracion de despliegue en Railway
├── .gitignore
└── README.md
```

---

## Desarrollo local

### Requisitos previos

- Node.js >= 18
- npm >= 9

### Instalacion

```bash
# 1. Clonar el repositorio
git clone https://github.com/JuCaRiMa/mi-CRM-VibeCoder.git
cd mi-CRM-VibeCoder

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo (puerto 3000)
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

---

## Despliegue en Railway

### Opcion A — Desde el dashboard de Railway (recomendado)

1. Entra en [railway.app](https://railway.app) e inicia sesion
2. Haz clic en **New Project → Deploy from GitHub repo**
3. Selecciona el repositorio `JuCaRiMa/mi-CRM-VibeCoder`
4. Railway detecta automaticamente el proyecto Node.js y ejecuta:
   - `npm install` (build)
   - `npm start` (deploy)
5. En **Settings → Networking**, genera un dominio publico

### Opcion B — Desde la CLI de Railway

```bash
# Instalar la CLI de Railway
npm install -g @railway/cli

# Login
railway login

# Inicializar y desplegar
railway init
railway up
```

### Variables de entorno

Railway inyecta automaticamente la variable `PORT`. No se necesita configuracion adicional para el funcionamiento basico.

| Variable | Descripcion | Requerida |
|----------|-------------|-----------|
| `PORT`   | Puerto del servidor (Railway lo asigna automaticamente) | Auto |

---

## Scripts disponibles

```bash
npm start      # Inicia el servidor en el puerto $PORT (Railway/produccion)
npm run dev    # Inicia el servidor en el puerto 3000 (desarrollo local)
```

---

## Como funciona el despliegue

1. Railway clona el repositorio desde GitHub
2. Ejecuta `npm install` para instalar `serve`
3. Ejecuta `npm start` → `serve . --listen $PORT`
4. El paquete `serve` sirve `index.html` como archivo estatico
5. Railway asigna un dominio publico con HTTPS automatico

---

## Personalizacion

Todos los estilos y contenidos estan en `index.html`. Las variables CSS al inicio del archivo controlan la paleta de colores:

```css
:root {
    --bg:   #080810;   /* Fondo principal */
    --p:    #8b5cf6;   /* Color primario (violeta) */
    --c:    #06b6d4;   /* Color secundario (cyan) */
    --grad: linear-gradient(135deg, #8b5cf6, #06b6d4);
}
```

---

## Licencia

© 2026 NexCRM. Todos los derechos reservados.
