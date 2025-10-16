# Enterprise Challenge - Proyecto de Pruebas de Rendimiento

Este repositorio contiene los planes de prueba, datos, fragmentos de configuración y resultados de informes para la evaluación de rendimiento de los servicios del sistema.

---

# ACLARACIÓN

Luego de varios intentos, y por el bien de mi humilde computador, decidí solo ejecutar una carga de 30.000 usuarios (6 loops de 5.000). Los informes estan desarrollados en base a la respuesta del sistema a esa carga.

---

## Estructura del proyecto

```text
Enterprise-challenge/ 
├── README.md 
├── planes-de-prueba/ 
│   └── plan-de-pruebas-principal.jmx 
├── config/ 
│    ├── dev.properties 
│    ├── staging.properties 
│    └── production.properties 
├── datos/ 
│   ├── payment_methods.csv 
│   ├── products.csv 
│   ├── regions.csv
│   └── users.csv 
└── informes/ 
    ├── resumen-ejecutivo.pdf
    └── analisis-tecnico.pdf

Contenido de carpetas
planes-de-prueba/
Contiene los planes de prueba de JMeter y fragmentos reutilizables.

plan-de-pruebas-principal.jmx: Plan completo de prueba que ejecuta todos los escenarios de usuario.

config/
Archivos de propiedades específicos para cada entorno:

dev.properties – Configuración para ambiente de desarrollo.

staging.properties – Configuración para ambiente de staging.

production.properties – Configuración para ambiente de producción.

datos/
Archivos CSV con datos de prueba:

users.csv – Credenciales de usuarios.

products.csv – Información de productos.

payment_methods.csv – Información de métodos de pago.

regions.csv – Distribución geográfica simulada.

informes/
Contiene los resultados de las pruebas y paneles de monitoreo.

resumen-ejecutivo.pdf – Documento con resumen ejecutivo de resultados.

analisis-tecnico.pdf – Informe detallado de análisis estadístico, capacidad y cuellos de botella.


Recomendaciones

Validar que las rutas de los archivos CSV coincidan con los paths definidos en JMeter.

Ejecutar las pruebas de carga desde un ambiente aislado para evitar interferencias con entornos de producción.

Ajustar los parámetros de usuarios concurrentes y RPS según los límites definidos en los requisitos de rendimiento.