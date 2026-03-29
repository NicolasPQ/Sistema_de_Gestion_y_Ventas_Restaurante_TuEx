<div align="center">
  <h1>🍽️ TuEx – Sistema de Gestión y Ventas</h1>
  <p>Software de escritorio para la gestión integral del Restaurante TuEx</p>

![C#](https://img.shields.io/badge/C%23-.NET-239120?style=flat-square&logo=csharp)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-Desktop-0078D4?style=flat-square&logo=windows)
![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?style=flat-square&logo=microsoftsqlserver)
![RDLC](https://img.shields.io/badge/RDLC-Reports-512BD4?style=flat-square)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-2022-5C2D91?style=flat-square&logo=visualstudio)

</div>

---

## 📌 Sobre el Proyecto

Software de gestión y ventas de escritorio desarrollado como trabajo académico para la asignatura de **Análisis y Diseño de Sistemas I** en la Universidad de Aquino Bolivia (UDABOL). La aplicación fue diseñada para digitalizar y estructurar las operaciones del restaurante TuEx, reemplazando procesos manuales de toma de pedidos y registro por un sistema centralizado con control de acceso por roles.

Permite gestionar órdenes por mesa, registrar el personal, controlar el inventario de insumos y proveedores, administrar el menú y generar reportes de ventas diarios, mensuales y anuales con gráficas integradas. Opera de manera completamente local.

> ⚠️ Este repositorio es de carácter público con fines de presentación. El código fuente completo está disponible en el repositorio privado del proyecto.

---

## 🖥️ Capturas del Sistema

### 🔐 Inicio de Sesión y Panel Principal

<table>
  <tr>
    <td align="center"><img src="./screenshots/login.png" width="380"/><br/><sub>Login</sub></td>
    <td align="center"><img src="./screenshots/inicio.png" width="380"/><br/><sub>Panel Principal</sub></td>
  </tr>
</table>

---

### 📊 Reportes

Reportes diarios, mensuales y anuales con gráfica de ventas por trabajador e historial de órdenes imprimible vía RDLC.

<table>
  <tr>
    <td align="center"><img src="./screenshots/reportes.png" width="380"/><br/><sub>Módulo de Reportes</sub></td>
    <td align="center"><img src="./screenshots/reporte_mensual.png" width="380"/><br/><sub>Reporte Mensual (Vista Previa)</sub></td>
  </tr>
</table>

---

### 👤 Usuarios y Trabajadores

Gestión de cuentas con roles (Administrador, Cajero, Chef) y administración del personal con horarios asignados.

<table>
  <tr>
    <td align="center"><img src="./screenshots/usuarios.png" width="380"/><br/><sub>Usuarios y Roles</sub></td>
    <td align="center"><img src="./screenshots/trabajadores.png" width="380"/><br/><sub>Trabajadores y Horarios</sub></td>
  </tr>
</table>

---

### 📦 Insumos

Control de inventario de ingredientes con vinculación a proveedores. Gestión de stock y datos de contacto de proveedores.

<table>
  <tr>
    <td align="center"><img src="./screenshots/insumos.png" width="760"/><br/><sub>Proveedores e Ingredientes</sub></td>
  </tr>
</table>

---

### 🍜 Menú y Clientes

Administración del menú por categoría (Sopas, Segundos, Bebidas) con vinculación de ingredientes por plato, y registro de clientes.

<table>
  <tr>
    <td align="center"><img src="./screenshots/menu.png" width="380"/><br/><sub>Menú</sub></td>
    <td align="center"><img src="./screenshots/clientes.png" width="380"/><br/><sub>Clientes</sub></td>
  </tr>
</table>

---

### 🪑 Mesas y Órdenes

Vista visual del salón con estado de cada mesa en tiempo real. Gestión completa de órdenes: crear, modificar, pagar e imprimir notas de venta.

<table>
  <tr>
    <td align="center"><img src="./screenshots/mesas.png" width="380"/><br/><sub>Mesas</sub></td>
    <td align="center"><img src="./screenshots/ordenes.png" width="380"/><br/><sub>Órdenes</sub></td>
  </tr>
</table>

---

## 🏗️ Arquitectura

El sistema fue construido sobre una **arquitectura de 3 capas** con acceso a datos mediante procedimientos almacenados en SQL Server:

| Capa         | Descripción                                           |
| ------------ | ----------------------------------------------------- |
| Presentación | Windows Forms – formularios, controles y lógica de UI |
| Negocio      | Clases de lógica de la aplicación y validaciones      |
| Datos        | Acceso a SQL Server vía ADO.NET y stored procedures   |

**Procedimientos almacenados incluidos:** `sp_DetalleOrden`, `sp_OrdenDiaria`, `sp_OrdenMensual`, `sp_OrdenAnual`.

---

## 🗄️ Modelo de Base de Datos

<table>
  <tr>
    <td align="center"><img src="./screenshots/diagrama_er.png" width="380"/><br/><sub>Diagrama Entidad-Relación (Notación Chen)</sub></td>
    <td align="center"><img src="./screenshots/modelo_fisico.png" width="380"/><br/><sub>Modelo Físico</sub></td>
  </tr>
</table>

---

## 🛠️ Stack Tecnológico

| Categoría            | Tecnología                          |
| -------------------- | ----------------------------------- |
| Lenguaje             | C# (.NET)                           |
| Tipo de Aplicación   | Desktop – Windows Forms             |
| Base de Datos        | Microsoft SQL Server                |
| Reportes             | Microsoft RDLC Report Designer 2022 |
| Control de Versiones | Git & GitHub                        |
| IDE                  | Visual Studio 2022                  |

---

## 📋 Módulos del Sistema

```
TuEx – Sistema de Gestión
├── 🔐 Autenticación     (Roles: Administrador, Cajero, Chef)
├── 📊 Reportes          (Diario, Mensual, Anual + gráficas RDLC)
├── 👤 Usuarios          (Cuentas del sistema + roles)
├── 👷 Trabajadores      (Personal + horarios)
├── 📦 Insumos           (Ingredientes + proveedores)
├── 🍜 Menú              (Sopas, Segundos, Bebidas + ingredientes)
├── 👥 Clientes          (Registro de clientes)
├── 🪑 Mesas             (Vista visual + estado en tiempo real)
└── 📋 Órdenes           (Crear, pagar, imprimir notas de venta)
```

---

## 👨‍💻 Autor

**Nicolas Parada Quevedo**  
Ingeniería de Sistemas – Universidad de Aquino Bolivia (UDABOL)  
Santa Cruz de la Sierra, Bolivia · 2023

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nicolas_Parada-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/nicolas-parada-quevedo-227337274)
[![GitHub](https://img.shields.io/badge/GitHub-NicolasPQ-181717?style=flat-square&logo=github)](https://github.com/NicolasPQ)
