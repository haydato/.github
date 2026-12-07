<img src="haydato-icon.svg" width="72" height="72" alt="Logo de Haydato">

# Haydato

Haydato ofrece una API para integrar datos tributarios, de identidad y de tipo de cambio de Perú en tiendas, sistemas de facturación y ERP. Los conectores de esta organización llevan la consulta RUC a las herramientas que usa cada equipo.

[Portal de Haydato](https://haydato.com/) · [Documentación de la API](https://haydato.com/documentacion) · [Descargar OpenAPI](https://haydato.com/openapi.json)

## Prioridad de desarrollo

**Odoo Enterprise** es la línea principal del conector ERP. El módulo consulta el RUC desde Contactos y muestra la razón social, el estado y la condición sin cambiar el nombre del contacto. Trabajamos en una rama por versión mayor, con manifiestos y pruebas separados por serie. Usa la rama que coincide con tu instalación.

[Repositorio de Odoo](https://github.com/haydato/haydato-odoo) · [16.0](https://github.com/haydato/haydato-odoo/tree/16.0) · [17.0](https://github.com/haydato/haydato-odoo/tree/17.0) · [18.0](https://github.com/haydato/haydato-odoo/tree/18.0) · [19.0](https://github.com/haydato/haydato-odoo/tree/19.0) · [20.0](https://github.com/haydato/haydato-odoo/tree/20.0)

## Repositorios prioritarios

| Repositorio | Qué encontrarás |
| --- | --- |
| [Odoo Enterprise](https://github.com/haydato/haydato-odoo) | Módulo de Contactos, ramas por versión y procedimiento de validación. |
| [Catálogo de integraciones](https://github.com/haydato/haydato-integraciones) | Punto de entrada a conectores, descargas e instrucciones. |
| [WordPress](https://github.com/haydato/haydato-wordpress) | Plugin para consultar RUC desde la administración de WordPress. |
| [WooCommerce](https://github.com/haydato/haydato-woocommerce) | Extensión para acceder a la consulta fiscal desde un pedido. |
| [VTEX IO](https://github.com/haydato/haydato-vtex-io) | Cliente TypeScript para consultar RUC desde el servidor de una aplicación de tienda. |

## Primera consulta

1. Crea una cuenta en Haydato y copia la clave de API desde el panel.
2. Coloca la clave en la configuración de servidor de tu conector.
3. Consulta un RUC autorizado y revisa los datos fiscales devueltos.

[Guía de primera consulta](https://haydato.com/#primera-consulta) · [Endpoint de RUC](https://haydato.com/documentacion#endpoint-ruc)
