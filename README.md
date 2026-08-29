# Auditorías Cosecha 25/26 — Dashboard

Panel de control de calidad de cosecha (pérdidas de grano, recupero y valorización)
para Estancia San Luis, campaña 2025/26.

## Cómo se actualiza

Los datos se leen **en vivo** desde una Google Sheet:

- Planilla: <https://docs.google.com/spreadsheets/d/1tQobZbLsqz9N2O2zt2bgQEiKmXR-BEjXbXnQ1muZo5g/edit>
- Editás / agregás filas en la planilla → recargás el dashboard → se actualiza.
- La planilla tiene que estar compartida como **"Cualquiera con el enlace: Lector"**.
- Si la planilla no está disponible, el panel usa una copia embebida de respaldo
  (las 77 filas con las que se publicó).

### Columnas de la planilla

`id, fecha (AAAA-MM-DD), zona, encargado, establecimiento, superficie, cultivo,
contratista, cosechadora, marca, plataforma, pies, pmg, humedad, tolerancia,
perdida_inicial, perdida_final, resultado`

Se calculan solos:

- `diferencia = perdida_inicial - perdida_final`
- `kg_recuperados = superficie × diferencia`

`resultado` esperado: `CONFORME`, `CORREGIDO` o `NO CONFORME`.

`data.csv` de este repo es la plantilla/semilla con la estructura exacta.

## Publicación

`index.html` es un único archivo autónomo (incluye Chart.js embebido). Se sirve
por GitHub Pages desde la raíz de `main`.

Para apuntar a otra fuente de datos sin tocar el código:
`index.html?csv=<URL_de_un_CSV>`
