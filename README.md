# CRM comercial · caso de estudio

Sistema interno de ventas que desarrollé para una pyme: lleva al cliente desde el primer mensaje hasta la venta, se conecta con su ERP (Odoo) y entrega los reportes que la gerencia necesita.

> **Confidencialidad.** El código y los datos reales son privados. Todas las imágenes de este documento salen de una **versión de demostración con datos ficticios** (clientes, asesores, montos y logo inventados).

## El problema

Las ventas vivían en chats, hojas de cálculo y reportes armados a mano: no había una vista única del embudo, los seguimientos se olvidaban y el reporte mensual tomaba horas.

## La solución

| Módulo | Qué hace |
|---|---|
| **Embudo comercial** | Asigna cada cliente interesado a un asesor, controla el tiempo de respuesta (SLA de 24 h) y recuerda los seguimientos pendientes. |
| **Cotizador** | Arma la cotización, la entrega en PDF y, al cerrar la venta, la envía a Odoo como pedido de venta. |
| **Reportes gerenciales** | Rendimiento por asesor, tasa de cierre, costo por lead y por venta, ROI de Google Ads y ventas por categoría. |
| **Reporte mensual al cliente** | PDF de varias páginas con resultados, embudo, rentabilidad publicitaria y desempeño individual. |
| **Seguridad** | Roles (dueño, coordinador, asesor), copias de seguridad automáticas y auditoría de cambios. |

## Capturas (datos ficticios)

### Embudo de ventas
![Embudo](capturas-crm/02-embudo.png)

### Panel de inicio para gerencia
![Inicio](capturas-crm/01-inicio.png)

### Rendimiento comercial
![Rendimiento comercial](capturas-crm/08-rendimiento-comercial.png)

### Reporte de servicio al cliente (pantalla)
![Servicio al cliente](capturas-crm/09-servicio-al-cliente.png)

### Seguimiento de cotizaciones
![Seguimiento](capturas-crm/03-seguimiento.png)

### Cotizaciones
![Cotizaciones](capturas-crm/05-cotizaciones.png)

## Reporte mensual en PDF (ejemplo con datos ficticios)

| | | |
|---|---|---|
| ![Página 1](reportes-ejemplo/reporte-pagina-1.png) | ![Página 2](reportes-ejemplo/reporte-pagina-2.png) | ![Página 5](reportes-ejemplo/reporte-pagina-5.png) |

El PDF completo está en [`reportes-ejemplo/reporte-ejemplo.pdf`](reportes-ejemplo/reporte-ejemplo.pdf).

## Tecnología

Node.js · Express · SQLite · WebSocket · JavaScript (sin paso de compilación) · API de Odoo · pruebas automatizadas con el ejecutor de Node.

## Qué demuestra

- Levantar un producto completo: modelo de datos, API, interfaz y reportes.
- Integrar sistemas existentes (ERP) sin que el equipo digite dos veces.
- Traducir las necesidades de la gerencia en indicadores claros.
- Cuidar la información: roles, respaldos, auditoría y datos de demostración separados de los reales.

---

*Este repositorio solo contiene imágenes y documentación de demostración, sin código fuente ni datos reales. Todos los derechos reservados.*
