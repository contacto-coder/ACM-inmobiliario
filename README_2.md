# ACM Inmobiliario

Herramienta de Análisis Comparativo de Mercado (ACM) para asesores inmobiliarios de Mazatlán: se captura la propiedad, se agregan comparables, se calculan el precio por m², el rango y el precio sugerido, y se descarga el reporte en Excel y la presentación en PDF.

Es una sola página estática (`index.html`), sin servidor ni base de datos. Los análisis se guardan en el navegador de cada dispositivo (localStorage).

## Fuera de Claude

La versión original vive como artifact de Claude. Publicada aquí (por ejemplo en Vercel):

- Funcionan la captura, el cálculo, el reporte, el Excel y el PDF (descarga directa del navegador).
- No funcionan "Buscar comparables con IA" ni "Extraer comparables con IA": dependen de Claude y del conector Parallel Search. La página muestra un aviso en su lugar; los comparables se capturan a mano.

## Publicar

Vercel lo publica como sitio estático sin configuración: importa este repositorio en Vercel (Framework preset: Other, sin build).
