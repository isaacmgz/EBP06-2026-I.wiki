# Arquitectura del backend

## Tipo de arquitectura
Arquitectura por capas

## Capas

- Controller: maneja las peticiones HTTP
- Service: contiene la lógica de negocio
- Repository: acceso a la base de datos
- Model/Entity: representación de los datos

## Flujo general

Cliente → Controller → Service → Repository → Base de datos

## Objetivo

Separar responsabilidades para mejorar mantenibilidad, escalabilidad y claridad del sistema.