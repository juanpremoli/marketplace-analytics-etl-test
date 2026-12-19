# Mercado Analytics ETL Test

## Descripción

Prototipo de ingeniería de datos orientado a la
extracción y análisis de información de publicaciones
de productos mediante las APIs autorizadas de Mercado Libre.

Esta variante está destinada a validar la integración
en el modo de aplicación de prueba.

## Objetivos

- Validar la autenticación mediante OAuth 2.0 y PKCE.
- Consultar información de publicaciones autorizadas.
- Validar los endpoints y sus estructuras de datos.
- Procesar información mediante un pipeline ETL.
- Generar indicadores analíticos.

## Arquitectura prevista

Mercado Libre API → Python ETL → PostgreSQL → BI

## Tecnologías previstas

- Python
- REST APIs
- OAuth 2.0
- PKCE
- PostgreSQL
- SQL

## Estado del proyecto

En desarrollo. Actualmente se está preparando la
validación de acceso a las APIs de Mercado Libre.

El pipeline ETL completo todavía no está operativo.

## Seguridad

La integración respetará los permisos y condiciones
de uso de Mercado Libre.

Las credenciales y los tokens de acceso no se
almacenarán en el repositorio público.
