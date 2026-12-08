# KRCP-Frontend — Interfaz Web de Gestión de Órdenes de Trabajo e Inventario Kárdex

Aplicación SPA (Single Page Application) desarrollada en **React 19 + TypeScript** para un taller de reparación de componentes de equipos mineros. Permite gestionar visualmente el ingreso y avance de las Órdenes de Trabajo (OT), controlar el inventario de repuestos mediante alertas de stock mínimo, despachar insumos a cada OT en tiempo real y monitorear el consumo mediante indicadores gráficos.

> **Nota sobre la interfaz (UI):** En la etapa actual de desarrollo se priorizó la **funcionalidad, las validaciones, el control de acceso por rol y la integración con la API** por encima del acabado estético, por lo que la aplicación cuenta actualmente con un diseño visual básico y funcional que será refinado en próximas iteraciones.

El sistema resuelve tres necesidades operativas clave:
* **Control de stock mínimo:** Visualización inmediata de productos por debajo de su stock mínimo configurado.
* **Trazabilidad de insumos:** Interfaz de despacho vinculada a cada OT con actualización automática de costos.
* **Seguimiento operativo y analítico:** Monitoreo del ciclo de vida de cada OT y tablero gerencial de consumo.

> **Repositorio Backend:** Consume la API REST desarrollada en .NET 10 (`KRCP.Backend`). Asegúrate de tener el backend en ejecución y con la base de datos inicializada antes de levantar el frontend.

## Tabla de contenidos
1. [Funcionalidades del Frontend](#1-funcionalidades-del-frontend)
2. [Roles y permisos en la interfaz](#2-roles-y-permisos-en-la-interfaz)
3. [Flujo de una orden de trabajo](#3-flujo-de-una-orden-de-trabajo)
4. [Tecnologías y dependencias](#4-tecnologías-y-dependencias)
5. [Arquitectura del proyecto](#5-arquitectura-del-proyecto)
6. [Requisitos previos](#6-requisitos-previos)
7. [Puesta en marcha en local](#7-puesta-en-marcha-en-local)
8. [Despliegue a producción](#8-despliegue-a-producción)
9. [Ver dependencias, plugins y herramientas](#9-ver-dependencias-plugins-y-herramientas)
10. [Decisiones de diseño y seguridad](#10-decisiones-de-diseño-y-seguridad)
11. [Limitaciones conocidas y roadmap](#11-limitaciones-conocidas-y-roadmap)

---

## 1. Funcionalidades del Frontend

| Módulo | Estado | Descripción |
| :--- | :--- | :--- |
| **Autenticación (JWT)** | Completo | Inicio de sesión, decodificación de token y cierre automático ante sesión expirada. |
| **Roles y Usuarios** | Completo | Gestión de usuarios y asignación de perfiles operativos. |
| **Clientes** | Completo | Registro, edición y consulta de empresas clientes. |
| **Categorías y Ubicaciones** | Completo | Administración de estructura física y lógica del almacén. |
| **Productos (catálogo y stock)** | Completo | Consulta de inventario, precios y alertas visuales de stock mínimo. |
| **Órdenes de trabajo (OT)** | Completo | Creación, edición, asignación de técnicos, cambio de estado y vista de detalle. |
| **Despacho de repuestos a OT** | Completo | Registro de salida de repuestos asociado a la OT con recálculo de costos. |
| **Dashboard** | Completo | Tarjetas KPI, gráfico de barras por estado de OT y gráfico circular de repuestos del mes. |
| **Kárdex (movimientos)** | Pendiente | Registro de entradas, ajustes manuales y visualización del historial de movimientos por producto. |
| **Evidencias fotográficas de OT (Cloudinary)** | Pendiente | Carga de archivos e inspección visual de evidencias asociadas a la orden de trabajo. |
| **Reportes (PDF / Excel)** | Pendiente | Descarga de liquidación de OT en PDF y reportes mensuales en Excel. |

---

## 2. Roles y permisos en la interfaz

El frontend filtra el menú lateral (`navigation.ts`) y protege las rutas (`RoleRoute`) según el rol leído desde el token JWT para evitar mostrar acciones no autorizadas (la validación definitiva ocurre en el backend):

* **Admin:** Acceso completo a usuarios, roles, catálogo (categorías, ubicaciones, productos) y todas las operaciones.
* **Planificador:** Registra clientes, crea y edita OTs, y asigna técnicos responsables.
* **TecnicoAlmacen:** Visualiza y opera únicamente sus OTs asignadas, actualiza su estado y despacha repuestos.
* **Gerencia:** Consulta el dashboard y métricas gerenciales en modo lectura.

---

## 3. Flujo de una orden de trabajo

1. **Ingreso (`Registrado`):** El Planificador registra el equipo en una nueva OT.
2. **Asignación (`EnProceso`):** Se asigna un técnico responsable y este inicia la atención.
3. **Despacho de repuestos:** El técnico registra las salidas de repuestos vinculadas a la OT, actualizando stock y costos.
4. **Control de calidad (`QaPruebas`):** La OT pasa a revisión técnica antes de su entrega.
5. **Cierre (`Completado`):** Se cierra la OT consolidando el costo total (mano de obra + repuestos). *(El estado `Cancelado` está disponible mientras la OT no esté cerrada).*

---

## 4. Tecnologías y dependencias

| Área | Tecnología / Paquete | Versión | Propósito |
| :--- | :--- | :--- | :--- |
| **Lenguaje** | `typescript` | `6.0.3` | Tipado estático en toda la aplicación |
| **Librería UI** | `react` / `react-dom` | `19.3.0` | Construcción de interfaz basada en componentes |
| **Bundler** | `vite` / `@vitejs/plugin-react` | `8.3.0` / `6.1.1` | Servidor de desarrollo y empaquetado de producción |
| **Estilos** | `tailwindcss` / `@tailwindcss/vite` | `4.3.3` | Utilidades CSS v4 integradas con Vite |
| **Enrutamiento** | `react-router-dom` | `7.18.4` | Navegación SPA con rutas protegidas por sesión y rol |
| **Cliente HTTP** | `axios` | `1.20.0` | Peticiones REST con interceptores de token y sesión |
| **Formularios y validación** | `react-hook-form` / `zod` / `@hookform/resolvers` | `7.90.0` / `3.25.76` / `5.9.2` | Gestión de formularios y validación de esquemas en cliente |
| **Gráficos** | `recharts` | `3.10.1` | Visualización de indicadores del dashboard |
| **Sesión** | `jwt-decode` | `4.0.0` | Lectura de usuario y rol desde el token JWT |
| **Calidad de código** | `eslint` / `typescript-eslint` | `10.10.0` / `8.70.0` | Linter y reglas estáticas para React Hooks y TypeScript |

---

## 5. Arquitectura del proyecto

```text
src/
├── api/            # axiosClient (instancia de Axios e interceptores)
├── components/     # common/ y layout/ (Header, SideBar, MainLayout)
├── config/         # navigation.ts: menú lateral filtrado dinámicamente por rol
├── constants/      # roles.ts y routes.ts
├── context/        # AuthContext: gestión global de sesión basada en el JWT
├── features/       # Un módulo por entidad: api/, components/, types/, schemas/ y su Page
├── router/         # AppRouter, ProtectedRoute y RoleRoute
├── types/          # Tipos e interfaces TypeScript compartidos
└── utils/          # formatters (moneda/fechas) y manejo centralizado de errores de la API

```

*(El alias `@/` apunta a `src/`, configurado en `vite.config.ts` y `tsconfig.json`).*

---

## 6. Requisitos previos

* Node.js (versión LTS reciente) y npm
* API `KRCP.Backend` en ejecución (por defecto en `https://localhost:7131`) con el certificado HTTPS de .NET confiado en el sistema.

---

## 7. Puesta en marcha en local

### 7.1. Clonar e instalar dependencias

```bash
cd KRCP-Frontend
npm install

```

### 7.2. Configurar variables de entorno

Crea el archivo `.env` a partir de la plantilla `.env.example` (`.env.example` se sube al repositorio; `.env` está en `.gitignore`):

```bash
cp .env.example .env        # En Windows (cmd): copy .env.example .env

```

Configura la URL base de la API (incluyendo `/api` al final, ya que todos los Controllers usan la ruta `api/[controller]`):

```env
VITE_API_URL=https://localhost:7131/api

```

### 7.3. Levantar el servidor de desarrollo

```bash
npm run dev

```

La aplicación queda disponible en `http://localhost:5173`. El backend debe estar corriendo y permitir ese origen en su política de CORS (ya incluido por defecto en `Program.cs`).

**Otros comandos útiles:**

```bash
npm run build      # Compila para producción en dist/
npm run preview    # Sirve localmente el resultado de build
npm run lint       # Ejecuta ESLint

```

---

## 8. Despliegue a producción

1. **Definir la URL de la API de producción** antes de compilar, ya que Vite incrusta las variables en tiempo de compilación:
```env
VITE_API_URL=[https://tu-dominio-api.com/api](https://tu-dominio-api.com/api)

```


2. **Compilar la aplicación:**
```bash
npm run build

```


3. **Publicar:** Despliega el contenido de la carpeta `dist/` en cualquier hosting de archivos estáticos (Vercel, Netlify, Nginx, etc.).
4. **Configuración SPA (`BrowserRouter`):** Configura el servidor para que cualquier ruta devuelva `index.html` (por ejemplo, `try_files $uri /index.html;` en Nginx). De lo contrario, recargar directamente en rutas internas como `/ordenes-trabajo` devolverá un `404`.

---

## 9. Ver dependencias, plugins y herramientas

Ejecuta estos comandos en la carpeta raíz del frontend:

```bash
npm list --depth=0     # Dependencias directas con su versión instalada
npm list               # Árbol completo, incluidas las transitivas
npm outdated           # Dependencias con versiones nuevas disponibles
npm audit              # Vulnerabilidades conocidas
node -v && npm -v      # Versiones de Node.js y npm

```

**Extensiones recomendadas del editor (VS Code):**

```bash
code --list-extensions --show-versions

```

---

## 10. Decisiones de diseño y seguridad

* **Prioridad en funcionalidad y arquitectura:** En esta primera versión se priorizó garantizar la integridad de los flujos operativos, el tipado estricto y la correcta comunicación con el backend, manteniendo una interfaz sencilla y directa.
* **Validación en dos capas:** Zod (`3.25.76`) valida los esquemas de formularios en el cliente para mejorar la experiencia de usuario, respaldado por FluentValidation en el backend.
* **Control de acceso en UI:** El frontend oculta menús y acciones según el rol del JWT para evitar que el usuario intente ejecutar operaciones que devolverían `403 Forbidden`.
* **Interceptores HTTP centralizados:** `axiosClient` adjunta automáticamente el token Bearer en cada petición y gestiona respuestas `401` expiradas.
* **Conversión de zona horaria:** Las fechas recibidas en UTC desde la API se formatean a la hora local del navegador en la capa de utilidades (`utils/`).
* **Credenciales fuera del repositorio:** El archivo `.env` está excluido en `.gitignore`.

---

## 11. Limitaciones conocidas y roadmap

* **Diseño visual (UI/UX):** La interfaz actual es básica y funcional; está previsto refinar el diseño visual, la responsividad en dispositivos móviles y los estados de carga/feedback.
* **Módulos pendientes en UI:** Implementar las vistas de **movimientos de Kárdex** (entradas, ajustes manuales e historial), **evidencias fotográficas de OT** (subida a Cloudinary a través del backend) y descarga de **Reportes (PDF/Excel)**.
* **Gestión de perfil:** Implementar vista **"Mi perfil"** para permitir al usuario cambiar su propia contraseña.
* **Listados:** Añadir paginación y filtros avanzados en las tablas de órdenes de trabajo, productos y movimientos.
* **DevOps:** Contenerización con Docker y pipeline de CI/CD.

---

## Autor

**Salvador Velásquez** — [GitHub](https://github.com/Salvadorjvc) | [LinkedIn](https://www.linkedin.com/in/salvador-jovany-velaquez-cespedes-643666276/)

## Licencia

Este proyecto está bajo la licencia MIT.

```

```
