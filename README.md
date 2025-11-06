# React Native Quality Pipeline

Este proyecto React Native incluye:
- Pruebas automatizadas con Jest
- Linter con ESLint
- Auditoría de dependencias con npm audit
- Flujo CI/CD para permitir merge de dev a main solo si todo pasa

## Instalación
1. Instala Node.js y npm
2. Ejecuta `npm install` para instalar dependencias

## Scripts disponibles
- `npm test` — Ejecuta pruebas automatizadas
- `npm run lint` — Ejecuta el linter
- `npm audit` — Verifica vulnerabilidades de dependencias

## Flujo de trabajo
1. Haz push a la rama `dev`
2. El pipeline ejecuta pruebas, linter y auditoría
3. Si todo pasa, permite el merge a `main`

---
Este README se actualizará conforme se agreguen más detalles.