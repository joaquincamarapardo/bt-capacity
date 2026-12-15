# BT Team Capacity — Aplicación web

Aplicación web completa para la gestión y visualización de la capacidad del equipo BT de DXC Technology.

## 🌐 Acceso
**https://bt-capacity.web.app/**

(La antigua dirección de GitHub Pages redirige automáticamente a esta.)

Requiere cuenta Google autorizada por el administrador.

---

## 📁 Estructura de archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Login con Google + hub de navegación |
| `firebase-config.js` | Configuración Firebase (no modificar) |
| `planner.html` | Calendario mensual editable en tiempo real |
| `admin.html` | Gestión de altas y bajas · Team Roster |
| `dashboard.html` | Reportes y dashboards de capacidad |
| `i18n.js` | Traducciones ES/EN de la interfaz y selector de idioma |

---

## 🚀 Primeros pasos

### 1. Importar datos del Excel
La primera vez hay que importar el Excel actual a Firebase:
1. Acceder a la app con Google
2. Servir el repo en local y abrir `herramientas-locales/import-excel.html` (no se publica)
3. Arrastrar el archivo `Capacity_BT_2026.xlsx`
4. Esperar a que complete la importación (~1 minuto)

A partir de ahí todos los datos se gestionan desde la app web.

### 2. Gestión del equipo
- **Altas** → `admin.html` → pestaña Alta
- **Bajas** → `admin.html` → pestaña Baja
- **Ver Roster** → `admin.html` → pestaña Team Roster

### 3. Actualizar disponibilidad
- Ir a `planner.html`
- Seleccionar el mes
- Hacer clic en cualquier celda y escribir el valor:
  - Número (ej. `8`) → horas disponibles
  - `H` → Festivo
  - `L` → Vacaciones
  - `S` → Baja
  - `T` → Formación
  - `M` → Maternidad
  - `propd` → Jornada flexible
  - `LD` → Libre disposición
  - `HPY` → Vacaciones año anterior
- Los cambios se guardan automáticamente en Firebase

---

## 🔧 Tecnologías

- **Frontend:** HTML + CSS + JavaScript (sin frameworks)
- **Base de datos:** Google Firebase Firestore
- **Autenticación:** Google Firebase Auth
- **Hosting:** Firebase Hosting (`bt-capacity.web.app`)
- **Gráficos:** Chart.js

---

## 🔑 Configuración Firebase

- **Proyecto:** bt-capacity
- **Project ID:** bt-capacity
- **Auth domain:** bt-capacity.firebaseapp.com
- **Región:** europe-west

---

## 🌍 Idiomas

La interfaz está en español (por defecto) e inglés. El selector ES/EN está en la barra superior de cada página y la elección se guarda en el navegador. Los textos están en `i18n.js` (claves `es` y `en`); los datos, códigos y nombres de equipo no se traducen. Las exportaciones (Excel/CSV) salen en el idioma seleccionado. Los correos de bienvenida se envían siempre en español.

---

## 🚀 Despliegue

Cada push a `main` ejecuta el workflow `Test & Deploy` (`.github/workflows/test-and-deploy.yml`):
1. Corre los tests de Playwright.
2. Si pasan, publica en Firebase Hosting (canal `live`) con la cuenta de servicio guardada en el secreto `FIREBASE_SERVICE_ACCOUNT_BT_CAPACITY`.

No hace falta desplegar a mano. No se publican los archivos excluidos en `firebase.json` (`ignore`).

---

## 👤 Administrador

**Joaquin Camara** · BT Team Lead

Para dar acceso a nuevos usuarios: Firebase Console → Authentication → Users → Add user.
