# Kalo — Plataforma Web de Delivery Nutricional Transparente

> **Asignatura:** ICI324 Desarrollo Web y Bases de Datos — Universidad de Valparaíso  
> **Integrantes:** Ariadna Espejo — Benjamín Figueroa  
---

## 📌 Resumen del Proyecto
**Kalo** es una plataforma web que revoluciona el delivery de comida fusionando **HealthTech + FoodTech**. Resuelve la desinformación calórica, la desconfianza hacia las *Dark Kitchens* y los fraudes en la entrega mediante tres pilares:
1. **Transparencia Nutricional:** Cálculo automático de IMC, metas calóricas diarias y desglose transparente de ingredientes y métodos de cocción.
2. **Auditoría de Dark Kitchens:** Sello e Índice de Transparencia (1-100%) respaldado por fotos verificadas de instalaciones y evaluaciones de la comunidad.
3. **Logística Segura con PIN:** Código ambix de 4 dígitos generado al cliente que el repartidor debe validar en su teclado numérico para completar la entrega.

---

## 🛠️ Arquitectura Tecnológica
* **Frontend:** React 18 + React Router + Bootstrap 5 (react-bootstrap y Bootstrap Icons), compilado con Vite (carpeta `frontend/`).
* **Backend:** Node.js + Express 5 (API REST modular: rutas → controladores → modelos).
* **Base de datos:** MongoDB Atlas con Mongoose (colecciones `usuarios`, `planes_nutricionales`, `restaurantes`, `platillos`, `repartidores`, `pedidos`, `fotos_cocina` y `notificaciones`).
* **Seguridad:** contraseñas con hash bcrypt, datos de salud cifrados (AES-256-GCM), sesión con token JWT y permisos por rol, límites de solicitudes, Helmet y protección contra inyección NoSQL.
* La base SQLite de la Etapa 1 se retiró del proyecto; su diseño queda documentado en el informe.

📄 Documentación de la API: [docs/API.md](docs/API.md)

---

## 🚀 Puesta en Marcha Local

```bash
# 1. Instalar dependencias (también instala las del frontend)
npm install

# 2. Crear el archivo .env a partir del ejemplo y completar MONGO_URI, DATABASE_URL, JWT_SECRET,
#    DATOS_SALUD_CLAVE y USDA_API_KEY
cp .env.example .env

# 3. Cargar los datos de prueba en MongoDB y PostgreSQL (BORRA lo que haya)
npm run seed

# 4. Compilar el frontend React (queda en frontend/dist)
npm run build

# 5. Iniciar el servidor → http://localhost:3000
npm start

# (Opcional) probar la API con el servidor corriendo: 84 pruebas
npm run test:api
```

**Para programar el frontend con recarga automática**, usa dos terminales: `npm run dev` (API en el puerto 3000) y `npm run dev:front` (app en http://localhost:5173).

### ☁️ Despliegue en la nube: Microsoft Azure App Service (PaaS)

La app corre en **Azure App Service** (Plataforma como Servicio de Microsoft): Azure administra el servidor, el sistema operativo, Node.js y el certificado HTTPS; nosotros solo subimos el código. El despliegue es **continuo**: cada push a `main` ejecuta la GitHub Action [`.github/workflows/azure-app-service.yml`](.github/workflows/azure-app-service.yml), que instala dependencias, compila React, publica en Azure y comprueba `GET /api/salud`.

| Capa | Servicio | Modelo |
|---|---|---|
| Aplicación (API + frontend) | Microsoft Azure App Service, Linux, Node 22 | **PaaS** |
| Base NoSQL | MongoDB Atlas (clúster sobre AWS / GCP / Azure) | DBaaS |
| Base SQL | PostgreSQL administrado (Railway) | DBaaS |
| Nutrición | API USDA FoodData Central | SaaS (API) |

**Configuración (una sola vez):**
1. Activar **Azure for Students** (US$100 de crédito con el correo de la universidad, sin tarjeta).
2. Portal de Azure → **Crear un recurso → Aplicación web**: Publicar *Código*, Pila *Node 22 LTS*, Sistema operativo *Linux*, región permitida más cercana (ej. *Brazil South*), plan **Free F1** o **Basic B1**. En la pestaña *Implementación* dejar **GitHub Actions deshabilitado** (el flujo ya está en el repositorio).
3. Web App → **Configuración → Variables de entorno**: `MONGO_URI`, `DATABASE_URL`, `JWT_SECRET`, `DATOS_SALUD_CLAVE`, `USDA_API_KEY`, `CORS_ORIGEN=https://<app>.azurewebsites.net` y `SCM_DO_BUILD_DURING_DEPLOYMENT=false` (el paquete ya viene compilado).
4. Web App → **Configuración → Configuración general**: *Credenciales de publicación de autenticación básica de SCM* **Activado**, *Solo HTTPS* **Activado**. Luego, en **Información general → Descargar perfil de publicación**.
5. GitHub → **Settings → Secrets and variables → Actions**: secreto `AZURE_WEBAPP_PUBLISH_PROFILE` (pegar el contenido del perfil) y variable `AZURE_WEBAPP_NAME` (nombre de la Web App).
6. MongoDB Atlas → **Network Access**: permitir las *Direcciones IP de salida* de la Web App (Web App → Redes) o `0.0.0.0/0`.
7. GitHub → **Actions → Desplegar en Azure App Service → Run workflow**. Al terminar, la app queda en `https://<app>.azurewebsites.net`.

### Dos bases de datos y un servicio en la nube

| Servicio | Qué guarda o hace | Dónde está en el código |
|---|---|---|
| **PostgreSQL** (relacional, Railway) | Cuentas (correo, rol, hash bcrypt), sesiones de los JWT, libro de pagos, auditoría de accesos y caché de USDA. Consultas parametrizadas (`$1, $2`). | `src/config/postgres.js`, `src/Modelos/sql/` |
| **MongoDB Atlas** (no relacional) | Perfiles (salud cifrada), catálogo con stock, pedidos, fotos de la cocina y avisos. | `src/config/mongo.js`, `src/Modelos/mongo/` |
| **USDA FoodData Central** (API en la nube) | Calorías y macronutrientes de cada ingrediente (RF-08). | `src/servicios/usda.js` |

La sesión viaja en una cookie `httpOnly`: el navegador no puede leer el token y la contraseña nunca se muestra ni se guarda en el navegador.

Si en Atlas hay cuentas creadas antes de esta versión, `npm run migrar-cuentas` pasa sus credenciales a PostgreSQL (una sola vez).

### Estructura del frontend

```
frontend/src/
├── api/cliente.js        → todas las llamadas a la API (la sesión va en una cookie httpOnly)
├── contexto/             → sesión, carrito y avisos (React Context)
├── componentes/          → layouts por rol (cliente, restaurante, repartidor) y piezas comunes
└── paginas/              → pantallas: cliente/, restaurante/, repartidor/
```

Cuentas de prueba (contraseña `Kalo1234`): `andrea@mail.com` (cliente), `contacto@greenbowl.cl` (restaurante) y `carlos.reparto@kalo.cl` (repartidor).


> ⚠️ Nunca subas el archivo `.env`: contiene la clave de MongoDB Atlas.

### Etapa 3: requisitos implementados

| Requisito | Dónde verlo en la app |
|---|---|
| RF-03 Meta calórica y consumo del día | Explorar (barra "Has consumido X de Y kcal hoy") y Mi perfil |
| RF-04 Filtros nutricionales | Explorar → "Filtros a tu medida" (calorías, presupuesto, proteína, carbohidratos, transparencia) |
| RF-07 Fotos de la cocina | Restaurante → Mi local (subir) · Cliente → Locales → perfil del local (galería) |
| RF-08 Cálculo nutricional | Restaurante → Crear platillo → "Calcular calorías y macros con los ingredientes" |
| RF-09 a RF-11, RF-14 Índice y ranking | Insignias en cada platillo, Locales ordenados por índice, se recalcula con cada evaluación |
| RF-12, RF-20, RF-23 Avisos | Campana en los tres roles; el repartidor tiene "Estoy a 5 minutos" |
| RF-21 Planes | Mi perfil → Contratar / Cancelar plan (con pago) |
| RNF-07 Pago | Carrito → "Ir a pagar" (pasarela en modo de prueba, tarjeta `4111 1111 1111 1111`) |
| RNF-08 Accesibilidad | Botón ♿ en la barra: alto contraste y texto grande |

Antes de usar Atlas con esta versión, agrega `DATOS_SALUD_CLAVE` al `.env` (ver `.env.example`) y ejecuta **una** de estas opciones:
- `npm run seed` → borra y vuelve a cargar los datos de prueba (ya cifrados), o
- `npm run cifrar-salud` → cifra los perfiles que ya existen sin borrar nada.
