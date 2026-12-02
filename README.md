# ⚜️ SimpleDashboard

![Versión](https://img.shields.io/badge/Versi%C3%B3n-1.4.2-blue?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

Un tablero de control minimalista, rápido y elegante para tus servicios locales. Diseñado con una estética **Glassmorphism** y optimizado para una visualización clara de tus aplicaciones.

## 1. ✨ Características

- 🖼️ **Interfaz Elegante:** Fondo dinámico y tarjetas con desenfoque de fondo (`backdrop-filter`).
- 🟢 **Monitoreo en Vivo:** Indicadores de estado (Health Check) para saber si tus servicios están online.
- 🎨 **Fondos Personalizados:** Subí y gestioná tus propias imágenes de fondo desde el panel de ajustes.
- 💾 **Respaldo Total:** Exportá e importá toda tu configuración (BD, iconos y fondos) en un solo archivo ZIP.
- 🐳 **Docker Ready:** Despliegue rápido y seguro mediante Docker, Docker Compose e imagen oficial en GHCR.
- 🔒 **Soporte HTTPS:** Comunicación cifrada opcional mediante certificados SSL locales.
- 📱 **Diseño Responsivo:** Adaptado para múltiples dispositivos con una cuadrícula densa y limpia.
- 🗂️ **Orden Alfabético:** Tus aplicaciones se organizan automáticamente de la A a la Z.
- 🌓 **Modo Oscuro/Claro:** Selector de tema con persistencia automática.
- ⚙️ **Gestión Simple:** Interfaz intuitiva con botones flotantes para una navegación fluida.

## 2. 🛠️ Instalación

1. **Cloná el repositorio:**
   ```bash
   git clone https://github.com/juanmaioli/SimpleDashboard.git
   cd SimpleDashboard
   ```

2. **Instalá las dependencias:**
   ```bash
   pnpm install
   ```

3. **Configurá el entorno:**
   Creá un archivo `.env` con la siguiente estructura:
   ```env
   PORT=8064
   DB_PATH=public/db/app.sqlite
   ICONS_PATH=public/icons/
   BACKGROUNDS_PATH=public/backgrounds
   BACKGROUND_URL=https://tu-servidor.com/imagen.jpg
   ```

4. **Iniciá la aplicación:**
   ```bash
   node index.js
   ```

## 3. 📂 Estructura del Proyecto

| Ruta | Descripción |
| :--- | :--- |
| `index.js` | Lógica del servidor, rutas y monitoreo de estado. |
| `views/` | Plantillas EJS para el dashboard y edición. |
| `public/` | Activos estáticos (iconos, fondos y base de datos SQLite). |
| `Dockerfile` / `compose.yml` | Configuración de contenedor y despliegue. |

## 4. 🐳 Despliegue con Docker

Para desplegar la aplicación utilizando Docker Compose:

```bash
docker compose up -d
```

También podés usar la imagen publicada en GitHub Container Registry:

```bash
docker pull ghcr.io/juanmaioli/simpledashboard:latest
```

El servicio estará disponible en el puerto `443` HTTPS. El contenedor está optimizado con los siguientes límites de recursos:
- **Límite de CPU:** 10% de un núcleo (`0.10`).
- **Límite de Memoria:** 256 MB.

## 5. 👤 Autor

Desarrollado por **Juan Gabriel Maioli**.

---
*Hecho con ❤️ para una gestión de servicios más simple.*
