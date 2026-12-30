# Aliadas · Plataforma SaaS B2B de Pedidos por WhatsApp, Catálogo y Rutas

> **Hackatón Diciembre 2026 · Fase 4 (El MVP)**  
> Gestión comercial y operativa para micro-distribuidoras, comerciales y agentes (Alimentación, Bebidas, Ferretería/Herramientas y Suministros).

## 1. El Valor
- **Recuperación de pedidos recurrentes:** Panel semanal por ruta y día con recordatorios automáticos aprobados por WhatsApp Business API.
- **De WhatsApp libre a pedido validado en 1 clic:** IA que interpreta mensajes naturales, cruza con el catálogo real, convierte cajas a kilos/unidades y aplica IVA.
- **Catálogo móvil y propuestas PDF en 60s:** Edición de precios/fotos desde el teléfono y envío de catálogos personalizados con marca propia.
- **Sin cambiar de ERP:** Importación/exportación directa con Excel y FactuSOL.

## 2. El Camino (Flujo Operativo)
1. **Carga inicial:** Volcado CSV/Excel de catálogo, tarifas y rutas (o inicialización limpia multi-sector).
2. **Ciclo semanal (`Esta semana`):** Identificación de clientes que tocan hoy y envío de recordatorios.
3. **Captura en `Bandeja WhatsApp`:** Recepción del mensaje del cliente y generación automática del borrador de pedido.
4. **Validación y `Hoja de reparto`:** Confirmación en 1 clic, exportación al ERP y generación de hoja de carga por ruta.

## 3. Las Piezas (Arquitectura)
- **Frontend Responsive (Web + Móvil):** Vistas de control semanal, bandeja omnicanal, CRM por rutas, catálogo con filtros (`Sin foto` / `Sin precio`) y automatizaciones.
- **Backend & Persistencia Cloud Multi-Tenant:** Autenticación de usuarios, aislamiento por empresa y modo plantilla limpia multi-vertical.
- **Capa IA & Mensajería:** Webhook WhatsApp Business Cloud API (Meta) + Parser LLM estructurado contra inventario.
- **Motor Documental PDF:** Renderizado dinámico de hojas de reparto y propuestas comerciales con branding del distribuidor.

## 4. Evidencia de Piloto Real + Versión Multi-Sector
- **Piloto activo (`Dulces Soluciones`):** 595 referencias de catálogo, 54 clientes (42 activos + 12 captación) y 5 rutas semanales operativas.
- **Instancia limpia (`White-label`):** Estructura preparada para implantar en horas en distribuidoras de herramientas, bebidas y suministros.
