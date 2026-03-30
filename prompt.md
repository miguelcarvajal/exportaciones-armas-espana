# Demo 05: De dato a mapa — Exportaciones de armas de España
## Caso de uso: Convertir un CSV con datos geográficos en un mapa interactivo mundial

**Contexto**: Tienes un CSV con las exportaciones de armas de España por país destino (primer semestre 2024). Incluye importes en euros, situación de conflicto del país comprador y usuario final. Quieres un mapa mundial donde cada país destino tenga un círculo proporcional al importe, coloreado según su situación de conflicto.

**Material**: `exportaciones_armas_espana_2024_S1.csv` (exportaciones de armas, Secretaría de Estado de Comercio)

---

## Prompt para Antigravity

```
Lee el archivo exportaciones_armas_espana_2024_S1.csv de esta carpeta. Son exportaciones de armas de España por país destino en el primer semestre de 2024. Las columnas son:
- pais_destino: nombre del país
- bloque: agrupación geopolítica (UE OTAN, OTAN no UE, UE no OTAN, Otros)
- exportaciones_realizadas_euros: importe real exportado
- exportaciones_autorizadas_euros: importe autorizado
- pct_autorizado_ejecutado: porcentaje ejecutado
- usuario_final_principal: quién recibe las armas (FFAA, empresa, etc.)
- pct_ffaa: porcentaje destinado a fuerzas armadas
- situacion_conflicto: estado del país (Sin conflicto registrado, Conflicto armado activo, Tensión/crisis, Post-conflicto, etc.)

Crea una página web con un MAPA MUNDIAL INTERACTIVO usando Leaflet.js (carga desde CDN) que visualice estas exportaciones.

MAPA:
- Tiles: CartoDB Positron (fondo minimalista gris claro)
- Centro inicial: coordenadas 20°N, 0°E, zoom 2 (vista mundial)
- Por cada país destino, coloca un CÍRCULO en sus coordenadas:
  · Radio proporcional al importe exportado (escala logarítmica para que los pequeños se vean)
  · Radio mínimo 5px, máximo 40px
  · Color según situación de conflicto:
    - Rojo (#E74C3C) = Conflicto armado activo
    - Naranja (#F39C12) = Tensión/crisis
    - Azul (#3498DB) = Sin conflicto registrado
    - Gris (#95A5A6) = Post-conflicto
    - Morado (#9B59B6) = Otros/sin clasificar
  · Opacidad 0.7, borde blanco 2px

INTERACTIVIDAD:
- Hover sobre un círculo: tooltip con nombre del país + importe en formato europeo
- Clic en un círculo: popup con datos completos (país, bloque, importe exportado, importe autorizado, % ejecutado, usuario final, situación)
- Los popups deben tener tipografía limpia y datos bien formateados

PANEL LATERAL (a la izquierda del mapa):
- Título: "Exportaciones de armas de España" + subtítulo "Primer semestre 2024"
- Cifras clave en cajas:
  · Total exportado (suma)
  · Número de países destino
  · % que va a zonas en conflicto
  · País con más exportaciones
- Leyenda de colores con las situaciones de conflicto
- Filtros checkbox para mostrar/ocultar por situación de conflicto
- Al filtrar, los círculos aparecen/desaparecen con animación

DISEÑO:
- Layout: panel lateral 300px fijo + mapa ocupa el resto
- Fondo panel: blanco con borde derecho 1px #EAEAEA
- Tipografía: Georgia para títulos, system sans-serif para datos
- Cifras grandes en monospace
- Responsive: en móvil, el panel va arriba del mapa

NOTA TÉCNICA: Necesitas una tabla de coordenadas (latitud, longitud) para cada país. Inclúyela directamente en el JavaScript como un objeto/diccionario. Los nombres de países del CSV están en español y mayúsculas — mapéalos correctamente.

FUENTE al pie: "Datos: Secretaría de Estado de Comercio, Informe semestral 2024-I | Elaboración propia"

Todo en un solo archivo HTML autocontenido. Leaflet y los tiles se cargan desde CDN (requiere internet).
```

## Qué demuestra
- De CSV tabular a visualización geográfica interactiva
- Leaflet.js: herramienta estándar para mapas en periodismo de datos
- Codificación visual (tamaño + color) para comunicar dos dimensiones de los datos
- Filtros interactivos para exploración por el lector
- Caso real de periodismo de investigación (comercio de armas)

## Prompt alternativo: Mapa de renta por barrios

Si prefieres un mapa local en vez de mundial:
```
Crea un mapa de Murcia con Leaflet.js que muestre la renta media por barrio/código postal. Usa los datos de rentas_barrios_murcia.md. Colorea cada zona con una escala de verde (más renta) a rojo (menos renta). Al hacer clic en una zona, muestra los datos completos del barrio.
```

## Prompts de iteración

Líneas de conexión desde Madrid:
```
Añade líneas curvas (arcos) desde Madrid hasta cada país destino. El grosor de la línea debe ser proporcional al importe. Color igual que los círculos. Las líneas deben dibujarse con una animación al cargar la página, como si "viajaran" desde Madrid.
```

Modo "solo conflictos":
```
Añade un botón "Solo zonas en conflicto" que al pulsarlo oculte todos los círculos azules y grises, y haga zoom automático para encuadrar solo los países en conflicto. Al pulsar otra vez, vuelve a la vista normal.
```

Top 10 sidebar:
```
En el panel lateral, añade una sección "Top 10 destinos" con barras horizontales proporcionales al importe. Cada barra coloreada según la situación de conflicto del país. Al hacer hover sobre una barra, resalta el círculo correspondiente en el mapa.
```

Timeline por bloques:
```
Debajo del mapa, añade un gráfico de barras apiladas que muestre el total exportado por bloque geopolítico (UE OTAN, OTAN no UE, UE no OTAN, Otros). Usa los colores de la leyenda pero en tonos pastel.
```

## Tiempo estimado: 5-7 minutos (generación) + iteraciones
