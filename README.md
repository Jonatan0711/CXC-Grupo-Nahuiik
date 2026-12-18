# Dashboard de Cuentas por Cobrar — Grupo Nahuiik

Repositorio privado para versionar el dashboard de Cuentas por Cobrar desplegado actualmente en Vercel.

## Proyecto de producción

- Proyecto Vercel: `grupo-nahuiik-cuentas-por-cobrar`
- URL: https://grupo-nahuiik-cuentas-por-cobrar-jahr0711-7650.vercel.app
- Entorno: producción
- Estado del deployment de referencia: READY

## Objetivo de esta migración

Recuperar y respaldar el código fuente exacto de producción antes de conectar GitHub con Vercel. No se debe activar un despliegue automático desde este repositorio hasta que contenga una copia funcional y validada de la aplicación actual.

## Estructura objetivo

```
.
├── index.html
├── assets/
├── src/
│   ├── dashboard/
│   ├── clientes/
│   ├── facturas/
│   ├── cobranza/
│   └── reportes/
└── README.md
```

La estructura es una propuesta de organización; no representa archivos que ya hayan sido recuperados.

## Funcionalidades que deben preservarse

- Resumen ejecutivo de cartera.
- Análisis por cliente y antigüedad de saldos.
- Facturas y filtros.
- Gestión de cobros y seguimiento.
- Importación de información.
- Reporte ejecutivo imprimible / exportable a PDF.

## Flujo de trabajo previsto

1. Recuperar el código exacto del deployment de producción.
2. Validar localmente que la copia conserva las funciones y los datos actuales.
3. Publicar el código en la rama `main`.
4. Conectar este repositorio al proyecto Vercel existente.
5. Validar cada cambio en Preview.
6. Promover a Production únicamente después de aprobar la prueba.

## Precaución

La información de cobranza actualmente guardada en el almacenamiento local del navegador no equivale a una base de datos compartida. No se deben introducir credenciales, datos sensibles ni archivos de clientes en el repositorio.
