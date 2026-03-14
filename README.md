# 🐦 GRIAF – Gestión de Reportes de Impactos con Aves y Fauna

**Sistema de registro y análisis de impactos de aves y fauna con aeronaves.**  
Aeropuerto Internacional de El Salvador "San Óscar Arnulfo Romero y Galdámez" · AIES-SOARG · CEPA · 2026

---

## 📋 Descripción

GRIAF es una aplicación web de página única (**SPA**) desarrollada en HTML5, CSS3 y JavaScript puro, sin dependencias de servidor ni base de datos. Permite registrar, gestionar y analizar incidentes de impacto con aves y fauna en operaciones aeroportuarias.

---

## ✨ Características

| Módulo | Descripción |
|--------|-------------|
| 🔐 **Login con roles** | Administrador y Digitador con permisos diferenciados |
| 📋 **Base de Datos** | Registro completo con 29 campos por incidente |
| 📊 **Dashboard** | 9 gráficas estadísticas interactivas |
| 🛫 **Aerolíneas** | Reporte de incidentes por aerolínea |
| 📥 **Importar Excel** | Carga de datos desde archivos `.xlsx` / `.xlsm` |
| 📤 **Exportar Excel** | Exportación con nombre personalizado |
| 👥 **Gestión de Usuarios** | CRUD de usuarios con roles (solo Admin) |
| 💾 **Guardado con nombre** | Al guardar/importar solicita nombre del archivo |

---

## 🗂️ Estructura del Proyecto

```
griaf-project/
├── index.html          # Página principal (HTML puro)
├── css/
│   └── styles.css      # Estilos completos de la aplicación
├── js/
│   ├── data.js         # Constantes, columnas y base de datos inicial
│   ├── users.js        # Gestión de usuarios y roles
│   ├── charts.js       # Gráficas con Chart.js y estadísticas
│   ├── table.js        # Tabla de datos, filtros, CRUD y paginación
│   ├── io.js           # Importar/Exportar Excel y modal de guardado
│   └── app.js          # Login, navegación y arranque de la app
├── assets/
│   └── cepa_logo.png   # Logo oficial CEPA
├── .gitignore
└── README.md
```

---

## 🚀 Cómo usar

### Opción 1 – Abrir directamente
Descarga el repositorio y abre `index.html` en cualquier navegador moderno.  
> ⚠️ Para que las imágenes y módulos JS carguen correctamente, usa un servidor local (ver Opción 2).

### Opción 2 – Servidor local (recomendado)
```bash
# Con Python 3
cd griaf-project
python3 -m http.server 8080
# Abrir: http://localhost:8080
```

### Opción 3 – GitHub Pages
1. Sube el repositorio a GitHub
2. Ve a **Settings → Pages**
3. Selecciona rama `main` y carpeta `/root`
4. ¡Listo! La app estará disponible en `https://tu-usuario.github.io/griaf-project`

---

## 🔐 Credenciales por defecto

| Usuario | Contraseña | Rol |
|---------|-----------|-----|
| `admin` | `admin2026` | Administrador |
| `digitador` | `digit2026` | Digitador |

> El Administrador puede crear y gestionar usuarios adicionales desde el menú **Usuarios**.

---

## 📦 Dependencias externas (CDN)

| Librería | Versión | Uso |
|----------|---------|-----|
| [SheetJS (xlsx)](https://sheetjs.com) | 0.18.5 | Importar/Exportar Excel |
| [Chart.js](https://chartjs.org) | 4.4.0 | Gráficas del Dashboard |
| [Google Fonts](https://fonts.google.com) | — | Fuentes Rajdhani + Source Sans 3 |

No se requiere instalación de Node.js, npm ni ningún backend.

---

## 🖥️ Campos del Formulario de Registro

El formulario está organizado en **5 secciones**:

1. **Datos Generales** – Fecha, hora, N° expediente, quién informó, supervisor, turno  
2. **Condiciones del Vuelo** – Luminosidad, condición climática, vuelo, aeronave, matrícula, pista, fase, altura  
3. **Impacto y Especie** – Consecuencias, especie, tamaño, cantidad  
4. **Aeronave Afectada** – Partes golpeadas/dañadas, piloto avisado, aterrizaje forzoso, ingestión  
5. **Resultado y Seguimiento** – Fotografía, estatus final, mes, acciones correctivas, observaciones  

---

## 📊 Gráficas del Dashboard

- Tipo de Aeronave
- Fase de Vuelo
- Luminosidad
- Estado de Reportes
- **Ingestión por Motor** *(nuevo)*
- **Aterrizaje Forzoso** *(nuevo)*
- **Parte de Aeronave Dañada** *(nuevo)*
- **Parte de Aeronave Golpeada** *(nuevo)*
- **Tipo de Ave / Especie** *(nuevo)*

---

## 👨‍💻 Desarrollado por

**Noé López**  
AIES-SOARG · CEPA · El Salvador · 2026

---

## 📄 Licencia

Este software es de uso interno institucional. Todos los derechos reservados © CEPA 2026.
