# SWO Workshops

Este repositorio contiene guias de laboratorio para workshops practicos orientados a modernizacion de aplicaciones en Azure.

Los laboratorios cubren dos escenarios complementarios:
- Migrar una aplicacion web desde IIS local hacia Azure App Service.
- Integrar procesamiento inteligente de documentos con Azure AI Document Intelligence.

## Talleres Disponibles

### 1. Migracion de IIS a Azure App Service
- Objetivo: publicar en Azure un sitio web que actualmente corre en IIS local.
- Duracion estimada: 30 a 45 minutos.
- Nivel sugerido: inicial a intermedio.
- Guia: [Guia-Laboratorio-IIS-a-App-Service.md](Guia-Laboratorio-IIS-a-App-Service.md)

### 2. Procesamiento Inteligente de Documentos
- Objetivo: configurar y validar analisis de facturas usando Azure AI Document Intelligence.
- Duracion estimada: 20 a 30 minutos.
- Nivel sugerido: inicial a intermedio.
- Guia: [Guia-Laboratorio-Procesamiento-Inteligente-Documentos.md](Guia-Laboratorio-Procesamiento-Inteligente-Documentos.md)

## Relacion Recomendada Entre Laboratorios

Se recomienda realizar primero el laboratorio de migracion a App Service y luego el de procesamiento inteligente de documentos.

Esto permite reutilizar la aplicacion ya publicada en Azure como base para la integracion de Document Intelligence.

## Informacion General

- Requiere acceso a una suscripcion de Azure y credenciales de laboratorio.
- Sigue las convenciones de nombres indicadas en cada guia para evitar conflictos.
- No compartas secretos ni claves en archivos locales, chat o correo.
- Ejecuta cada fase en el orden propuesto para facilitar la validacion final.

## Como Empezar

1. Revisa el objetivo de cada taller y define la ruta que deseas seguir.
2. Abre la guia correspondiente y completa las fases en orden.
3. Valida el criterio de exito indicado al final de cada laboratorio.
4. Si haras ambos talleres, comienza por la migracion de IIS a App Service.
