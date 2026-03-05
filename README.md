# 📦 PROYECTO-ENVIOS

Sistema de gestión logística para el manejo de envíos, guías, rutas, paquetes, usuarios y entregas. Desarrollado con **React + Vite**.

---

## 🗂️ Estructura del Proyecto

```
PROYECTO-ENVIOS/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── helpers/
│   ├── pages/
│   ├── router/
│   ├── services/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

---

## 🚀 Instalación y uso

```bash
# Clonar el repositorio
git clone <url-del-repositorio>

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev

# Construir para producción
npm run build
```

---

## 📋 Módulos y Funcionalidades

El sistema está dividido en los siguientes módulos, cada uno con sus respectivas historias de usuario:

---

### 1. 📄 Gestión de Guías (ORDEN)

| Funcionalidad | Descripción |
|---|---|
| Crear guía | Genera una guía de despacho desde una orden confirmada |
| Consultar guía | Permite buscar y visualizar el estado de una guía |
| Cancelar guía | Cancela guías en estado "pendiente" con registro de motivo |
| Asignar guía | Asigna la guía a un transportista disponible |

**Roles involucrados:** Coordinador de logística, Supervisor de almacén, Asistente administrativo, Agente de servicio al cliente, Administrador de operaciones, Planificador de rutas.

**Criterios clave:**
- Las guías solo pueden crearse si la orden está en estado `"confirmada"`.
- Al guardar, se genera un número único de guía vinculado a la orden.
- Las guías urgentes reciben prioridad alta de forma automática.
- Solo se pueden cancelar guías en estado `"pendiente"`.
- Al cancelar, se registra el motivo y el usuario responsable.
- El sistema notifica automáticamente al transportista asignado.

---

### 2. 👤 Gestión de Usuarios (USUARIO)

| Funcionalidad | Descripción |
|---|---|
| Registro | Alta de nuevos usuarios con validación de datos |
| Login | Autenticación segura con bloqueo por intentos fallidos |
| Consultas | Visualización de perfiles y listados de usuarios |
| Asignación | Gestión de roles y permisos por usuario |

**Roles involucrados:** Nuevo usuario, Administrador del sistema, Cliente corporativo, Supervisor de seguridad, Auditor externo.

**Criterios clave:**
- Contraseña mínima de 8 caracteres con mayúsculas, minúsculas y carácter especial.
- Bloqueo temporal tras 3 intentos de inicio de sesión fallidos.
- Enlace de recuperación de contraseña con validez de 24 horas.
- Registro de auditoría con fecha, hora e IP de cada intento de acceso.
- Historial de cambios de rol notificado por correo al usuario afectado.

---

### 3. ⭐ Calificaciones (CALIFICACION)

| Funcionalidad | Descripción |
|---|---|
| Calificar Servicio | El cliente evalúa el servicio de entrega (1–5 estrellas) |
| Calificar Mensajero | El cliente evalúa al mensajero que realizó el despacho |

**Criterios clave:**
- Solo disponible cuando el pedido está en estado `"entregado"`.
- Permite comentarios opcionales.
- El administrador puede filtrar, promediar y exportar calificaciones en Excel/CSV.
- Alertas automáticas de desempeño ante calificaciones bajas recurrentes de un mensajero.

---

### 4. 🗺️ Gestión de Rutas (RUTA)

| Funcionalidad | Descripción |
|---|---|
| Crear ruta | Registra nuevas rutas logísticas con origen, destino, distancia y tiempo |
| Consultar ruta | Busca rutas disponibles para asignación |
| Modificar ruta | Actualiza información de rutas existentes (sin entregas activas) |

**Criterios clave:**
- Se asigna un código único a cada ruta al guardarla.
- No se permiten rutas duplicadas.
- Las rutas con entregas activas no pueden modificarse.
- Se registra historial de cambios (quién, cuándo, qué).

---

### 5. 📦 Gestión de Paquetes (PAQUETE)

| Funcionalidad | Descripción |
|---|---|
| Registrar paquete | Alta del paquete con peso, dimensiones, tipo y valor declarado |
| Asignar paquete | Vincula el paquete a una guía de envío |
| Consultar paquete | Consulta estado, ubicación y guía asociada |
| Modificar paquete | Corrección de datos antes del despacho |

**Criterios clave:**
- El sistema genera un código único por paquete.
- La guía actualiza su peso total automáticamente al asignarse un paquete.
- No se puede modificar un paquete ya despachado.

---

### 6. 🚚 Gestión de Entregas (ENTREGA)

| Funcionalidad | Descripción |
|---|---|
| Transportar | Registra el inicio del transporte de una guía |
| Cambio de estado | Actualiza el estado del envío en tiempo real |
| Guardar historial | Consulta el historial completo de estados de una entrega |

**Estados válidos:** `pendiente` → `en tránsito` → `en zona de entrega` → `entregado` / `fallido`

**Criterios clave:**
- Cada cambio de estado registra fecha, hora y usuario.
- Los estados `"fallido"` deben incluir motivo registrado.
- El historial exportable en Excel o PDF incluye datos del mensajero y vehículo.

---

### 7. 🔧 Asignaciones (ASIGNACIÓN)

| Funcionalidad | Descripción |
|---|---|
| Asignar mensajero | Asigna personal disponible a una guía por zona |
| Asignar camión | Vincula el vehículo adecuado según capacidad |
| Consultar asignaciones | Auditoría de todas las asignaciones realizadas |
| Modificar asignación | Corrección o reasignación antes del despacho |

**Criterios clave:**
- Validación de capacidad del camión según peso y volumen.
- Notificación automática al mensajero o transportista afectado.
- Solo modificable si la guía no ha sido despachada.

---

### 8. 🏷️ Calificación de Producto (CALIFICAR CALIDAD DEL PRODUCTO)

| Funcionalidad | Descripción |
|---|---|
| Calificar calidad | El cliente evalúa la calidad del producto recibido |
| Consultar calificaciones | El administrador analiza el desempeño de proveedores |

**Criterios clave:**
- Solo disponible si el pedido está en estado `"entregado"`.
- Cálculo automático de promedio por producto.
- Exportable en Excel.

---

### 9. 🔍 Consulta General (CONSULTA)

Permite a usuarios autenticados consultar información general del sistema (órdenes, paquetes, rutas, entregas) con filtros por tipo de consulta y exportación de resultados.

---

## 🛠️ Tecnologías utilizadas

- **React** — Biblioteca de interfaz de usuario
- **Vite** — Entorno de desarrollo ultrarrápido
- **React Router** — Navegación entre páginas (`src/router/`)
- **ESLint** — Análisis estático de código

---

## 👥 Roles del sistema

| Rol | Descripción |
|---|---|
| Cliente | Realiza pedidos y califica el servicio |
| Coordinador de logística | Crea y gestiona guías y asignaciones |
| Mensajero | Registra y actualiza el estado de entregas |
| Administrador | Gestiona usuarios, roles y calificaciones |
| Auditor | Consulta registros y exporta información |
| Planificador de rutas | Gestiona rutas y asignación de transporte |

---

## 📌 Convenciones del proyecto

- Los archivos de páginas van en `src/pages/`
- Los servicios de conexión a API van en `src/services/`
- Los componentes reutilizables van en `src/components/`
- Las funciones auxiliares van en `src/helpers/`
