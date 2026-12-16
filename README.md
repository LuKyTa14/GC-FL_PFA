# GC-FL — Plataforma Web de Gestión Comercial (ERP para PyMEs)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)

**GC-FL** es una plataforma web de gestión comercial diseñada para digitalizar el circuito operativo esencial de pequeños comercios y PyMEs (**ventas, stock y caja**), priorizando una interfaz intuitiva y baja fricción operativa.

Desarrollado como Proyecto Final de la carrera **Analista en Informática Aplicada** (FICH - Universidad Nacional del Litoral).

---

## Funcionalidades Principales

### Usuarios, Seguridad y Entidades
* **Control de Acceso Basado en Roles (RBAC):** Permisos validados en servidor mediante decoradores personalizados para tres perfiles (*Vendedor*, *Administrativo* y *Administrador del Sistema*).
* **Gestión de Sesiones y Credenciales:** Expiración automática por inactividad (60 min) o al cerrar el navegador, y recuperación de contraseña vía SMTP.
* **Normalización Geográfica:** Validación en tiempo real de provincias y localidades consumiendo la **API Georef** del Estado Nacional.
* **Baja Lógica (Soft Delete):** Preservación de la integridad referencial ocultando clientes, proveedores o productos con historial transaccional sin eliminar sus registros.
* **Búsqueda y Exportación:** Filtros tolerantes a mayúsculas/minúsculas y exportación de listados a CSV.

### Compras e Inventario
* **Catálogo Único Multi-Sucursal:** Separación entre los metadatos del producto y su stock físico independiente por sucursal.
* **Auditoría de Precios:** Registro automático del historial de variaciones del precio de venta con fecha de vigencia.
* **Abastecimiento y Ajustes:** Ingreso de compras a proveedores con incremento automático de stock y herramienta de ajuste manual para control de inventario.

### Ventas (Punto de Venta - POS)
* **Operación Ágil:** Ventas a clientes registrados o *Consumidor Final*, aplicación de descuentos, guardado en borrador y cancelación en curso.
* **Pagos Combinados:** Cobro con múltiples medios de pago en simultáneo (efectivo, tarjetas, transferencia y cuenta corriente).
* **Inmutabilidad Histórica:** Congelamiento del precio unitario y subtotales al momento de la venta, con emisión de comprobantes internos en PDF.

### Contabilidad y Caja
* **Cuentas Corrientes:** Control de saldos deudores con registro de ventas a crédito y cobros mediante movimientos históricos inmutables.
* **Cierre de Caja (Arqueo Ciego):** Declaración del efectivo físico por sucursal y cálculo automático de diferencias (faltantes o sobrantes) discriminado por medio de pago.
* **Panel Gerencial:** Indicadores de ingresos mensuales, crédito pendiente y composición de medios de pago.

---

## Arquitectura y Stack Tecnológico

| Capa / Componente | Tecnología / Servicio |
| :--- | :--- |
| **Backend** | Python + Django (Patrón MVT) |
| **Frontend** | HTML5, Tailwind CSS, Lucide Icons, Vanilla JS |
| **Base de Datos** | PostgreSQL (gestionado en Supabase) |
| **Despliegue (PaaS)** | Render (Web Service + CI/CD con GitHub y `build.sh`) |
| **Configuración** | `python-decouple` (Variables de entorno) |
| **Servicios Externos** | API REST Georef (Argentina) / SMTP Gmail |

---

## Estructura del Proyecto

```text
GC-FL_PFA/
├── GC_Fl/             # Configuración principal de Django (settings, urls, wsgi)
├── core/              # Dashboard, vistas base y utilidades compartidas
├── users/             # Autenticación, roles (RBAC) y gestión de empleados
├── clientes/          # ABM de clientes y validación con API Georef
├── proveedores/       # ABM de proveedores
├── inventario/        # Catálogo maestro, stock por sucursal e historial de precios
├── compras/           # Registro de ingresos de mercadería
├── ventas/            # Punto de venta (POS), pagos combinados y comprobantes
├── contabilidad/      # Cuentas corrientes, cierres de caja y métricas
├── docs/              # Documentación oficial del PFC y diagramas de arquitectura
├── .env_ejemplo       # Plantilla de variables de entorno
├── build.sh           # Script de build y migraciones para Render
├── manage.py
└── requirements.txt
```

---

## Documentación Técnica y Diagramas

La documentación completa de ingeniería (requerimientos, 26 casos de uso, diseño de software, 20 casos de prueba y manual de usuario) se encuentra disponible en la carpeta `docs/`:

* **[Informe Oficial del Proyecto Final (PDF)](docs/Informe_PFC_GC-FL.pdf)**

### Diagrama de Clases
![Diagrama de Clases](docs/diagrama_clases.png)

### Modelo Relacional (Base de Datos)
![Modelo Relacional](docs/diagrama_BD.png)

---

## Autor

**Lucas Fanchin**  
Analista en Informática Aplicada — Facultad de Ingeniería y Ciencias Hídricas (FICH - UNL).
