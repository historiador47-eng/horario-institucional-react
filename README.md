# horario-institucional-react

Proyecto listo para ejecutar (Vite + React + Tailwind).

## Características
- Editor de horarios por grado y por docente
- Validación de conflictos (un docente no puede impartir dos clases al mismo tiempo)
- Persistencia en localStorage
- Exportación a JSON y XLSX (desde la interfaz)
- Gráficos de carga por docente con Chart.js
- Scripts: `npm run dev`, `npm run build`, `npm run preview`, `npm run setup`

## Uso rápido
1. Descomprime el ZIP y entra al directorio:
```bash
cd horario-institucional-react
```
2. Ejecuta el script de setup (instala dependencias y arranca la app):
```bash
npm run setup
```

3. O instala manualmente y ejecuta:
```bash
npm install
npm run dev
```

La app estará disponible en la URL que muestre Vite (por defecto http://localhost:5173).

## Publicación
- Incluye workflow para GitHub Pages en `.github/workflows/deploy.yml` (requiere que conectes el repositorio a GitHub y configures `GITHUB_REPOSITORY` si deseas usarlo).
