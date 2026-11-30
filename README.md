# Doña Lú Coffee · Reportes de campañas

Cliente: **Doña Lú Coffee** (Diana Zamudio, Nicolás Rivera) · Finca Danubio, Arabia, Risaralda · Agencia: We Rock.
En línea: https://werockagencia.github.io/donalu-reportes/ (repo público, noindex).
Cuenta publicitaria Meta: Doña Lú Coffee (1466893352049572) · WhatsApp de ventas 322 470 2667.

## Reportes
| Corte | Período | Estado de la pauta | Carpeta |
|---|---|---|---|
| 30 nov 2026 | Sáb 28 – lun 30 nov (Black Weekend y kits de Navidad) | Todas las campañas pausadas el 30 nov, a la espera de los comentarios del cliente | `reportes/2026-11-30/` |

Cada carpeta trae `index.html` (fuente) y el PDF que se envía al grupo para dejar trazabilidad.

## Datos
- `data/AAAA-MM-DD_campanas.csv`: nivel campaña (conversaciones, gasto, costo por conversación, impresiones, alcance, presupuesto).
- `data/AAAA-MM-DD_desgloses.csv`: por día, edad, sexo y plataforma.
- Ventas: las reporta el cliente en el grupo de WhatsApp. Al corte del 30 nov había 1 venta confirmada.

## Cómo hacer un corte nuevo
1. En Ads Manager, nivel campaña, rango con fin exclusivo `&date=AAAA-MM-DD_AAAA-MM-DD`. Desgloses: `&time_breakdown=days_1`, `&demographics_breakdown=age|gender`, `&impression_breakdown=publisher_platform`. Ordenar por nombre (`&sort=name~1` / `~0`) cuando la tabla no deja hacer scroll.
2. Guardar los CSV en `data/`.
3. Copiar el último `reportes/<fecha>/index.html`, actualizar cifras y exportar el PDF:
   ```bash
   D="C:/Users/USER - 001/Desktop/We Rock/DonaLu-reportes/reportes/<fecha>"
   "/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer --allow-file-access-from-files --virtual-time-budget=10000 --print-to-pdf="$D/DonaLu_Reporte_Campanas_<fecha>.pdf" "file:///$D/index.html"
   ```
4. Revisar las páginas (pdftoppm) antes de enviar. Nada sale al cliente sin el OK de David.

## Identidad
Manual Ed. 02: Bitter, Archivo y Saira Stencil; verde #0F3B26, costal #D3BD93, papel #EEE5D2, tinta #1B1915, barro #9A4A2E. Wordmark en `assets/wordmark.svg` (trazado de We Rock, no el vector oficial).
