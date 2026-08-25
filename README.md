# 🤖 Automatización de Captación de Clientes con n8n

Sistema de **captación automática de clientes potenciales (Lead Generation)** desarrollado con **n8n**, que permite buscar negocios registrados en Google Maps/Google Places, recopilar su información y organizar automáticamente los prospectos para posteriores acciones comerciales.

El objetivo del proyecto es automatizar gran parte del proceso de prospección comercial, evitando tener que buscar manualmente negocio por negocio.

---

## 🚀 ¿Qué hace este proyecto?

El workflow permite introducir criterios de búsqueda como:

- Tipo de negocio
- Ciudad
- País
- Categoría
- Cantidad de resultados

A partir de estos datos, el sistema realiza búsquedas de negocios y genera una base estructurada de potenciales clientes.

### Flujo general

```text
                    ┌──────────────────┐
                    │   Usuario /      │
                    │ Formulario n8n   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Parámetros de    │
                    │ búsqueda         │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Google Maps /    │
                    │ Google Places    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Extracción de    │
                    │ información      │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Limpieza y       │
                    │ normalización    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Eliminación de   │
                    │ duplicados       │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Base de leads    │
                    └────────┬─────────┘
                             │
                ┌────────────┼────────────┐
                ▼            ▼            ▼
          Google Sheets    CRM       Automatización
