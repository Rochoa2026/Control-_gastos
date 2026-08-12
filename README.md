# Control de Gastos

Aplicación HTML/PWA para llevar control de gastos personales, familiares o de pequeños negocios.

## Archivos incluidos en la raíz

- `index.html`
- `manifest.json`
- `service-worker.js`
- `logo.png`
- `icon-512.png`
- `icon-384.png`
- `icon-192.png`
- `icon-180.png`
- `favicon.png`
- `favicon.ico`
- `README.md`
- `INSTRUCCIONES_GITHUB.txt`

Los íconos están en la raíz del repositorio, no dentro de carpeta de íconos.

## Funciones

- Agregar gastos.
- Editar gastos ya registrados.
- Borrar gastos.
- Adjuntar fotos, facturas, recibos, PDF o documentos.
- Mensaje al guardar: `Se agregó un nuevo gasto.`
- Categorías: comida, comida fuera de casa, snacks, entretenimiento, ropa, gasolina, colegios/colegiaturas, pago empleados, agua, luz eléctrica, teléfono/internet, alquiler, mantenimiento, salud/medicinas, transporte, compras varias y otro.
- Resumen general.
- Acumulado por mes.
- Gráfico por categoría.
- Filtros por mes, categoría y búsqueda.
- Exportar CSV.
- Exportar respaldo JSON.
- Importar respaldo JSON.
- Preparada como PWA para Android/Chrome.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube todos estos archivos directamente a la raíz del repositorio.
3. En GitHub entra a `Settings > Pages`.
4. En `Build and deployment`, selecciona:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Presiona `Save`.

GitHub generará una dirección como:

`https://TU_USUARIO.github.io/NOMBRE_REPOSITORIO/`

Abre esa dirección en Chrome Android y selecciona:

`⋮ > Instalar app` o `⋮ > Agregar a pantalla principal`.

## Respaldo de información

Los datos se guardan localmente en el navegador/dispositivo mediante `localStorage`. Exporta periódicamente el archivo `respaldo_control_gastos.json`.
