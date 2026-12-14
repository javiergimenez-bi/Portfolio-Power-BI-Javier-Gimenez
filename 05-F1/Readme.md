Análisis de Fórmula 1 · 2014–2024 · Hamilton vs Verstappen

Informe interactivo en Power BI sobre la última década de la Fórmula 1: cómo se ganó cada campeonato, quiénes son los pilotos y equipos que marcaron la era, y el cambio de dominio entre Lewis Hamilton / Mercedes y Max Verstappen / Red Bull.

Portada

Qué responde cada página
Página	Pregunta que responde
Temporadas	¿Cómo se construyó el campeonato de un año, carrera a carrera?
Pilotos	¿Cómo se compara un piloto con la historia de la categoría?
Constructores	¿Cómo se repartió el poder entre los equipos y quién fue campeón cada año?
Hamilton vs Verstappen	¿Cómo pasó el dominio de uno a otro y cómo fue el duelo de 2021?

Temporadas Pilotos Constructores Hamilton vs Verstappen

Hallazgos
Hamilton lidera los totales 2014–2024: 83 victorias, 148 podios y 73 poles, contra 63, 112 y 40 de Verstappen.
Pero el dominio cambió de manos en 2021. 53 de las 63 victorias de Verstappen son de 2021 a 2024; en esos mismos años Hamilton ganó 10.
2021 se definió en la última carrera: ambos llegaron empatados en puntos a Abu Dabi y Verstappen cerró con 395,5 contra 387,5.
Constructores 2014–2024: Mercedes 8 títulos, Red Bull 2 y McLaren 1. En 2021 el campeón de pilotos (Verstappen) y el de constructores (Mercedes) fueron de equipos distintos.
La cuota de puntos de cada equipo muestra mejor el traspaso de poder que los puntos crudos, porque el calendario pasó de 19 a 24 carreras y desde 2021 hay sprints.
Extra: bar chart race

Visualización animada hecha en Flourish con la evolución de los pilotos: Ver en Flourish

Modelo de datos

Esquema estrella con races como eje temporal:

races (año, ronda) → results, sprint_results, qualifying, driver_standings, constructor_standings
drivers → results, sprint_results, qualifying, driver_standings
constructors → results, sprint_results, qualifying, constructor_standings

Se cargaron solo las columnas necesarias. Tablas pesadas que el informe no usa (tiempos por vuelta, paradas en boxes) quedaron afuera para mantener el archivo liviano.

Medidas DAX destacadas

Puntos totales (carrera + sprint). La tabla de resultados no incluye los puntos de las carreras sprint; sin sumarlos, los totales de 2021 en adelante quedan cortos.

dax
Puntos Totales = SUM ( results[points] ) + SUM ( sprint_results[points] )

Cuota de puntos. Compara equipos entre años con calendarios distintos.

dax
% Cuota de Puntos =
VAR TotalTemporada =
    CALCULATE ( [Puntos Totales], REMOVEFILTERS ( constructors ) )
RETURN
    DIVIDE ( [Puntos Totales], TotalTemporada )

Poles. Se cuentan a partir de la posición de largada, porque la tabla de clasificación está incompleta en las temporadas anteriores a 2003 y subestima, por ejemplo, las poles de Schumacher (36 contra 68 reales).

dax
Poles = CALCULATE ( COUNTROWS ( results ), results[grid] = 1 )

Títulos. Se calculan desde la clasificación final de cada año.

dax
Títulos =
SUMX (
    VALUES ( races[year] ),
    VAR UltRonda = CALCULATE ( MAX ( races[round] ) )
    VAR IdCarrera = CALCULATE ( MAX ( races[raceId] ), races[round] = UltRonda )
    RETURN
        CALCULATE (
            COUNTROWS ( driver_standings ),
            driver_standings[raceId] = IdCarrera,
            driver_standings[position] = 1
        )
)
Decisiones de diseño
Paleta inspirada en Red Bull: fondo navy, rojo y amarillo como colores de acento.
Destacar uno, apagar el resto: en los gráficos con muchas series, el protagonista va en color y los demás en gris, para que la lectura sea inmediata.
Etiquetas al final de cada línea en lugar de leyendas.
Estructura repetida en todas las páginas: título, navegación, fila de indicadores y dos visuales principales.
Lo que aprendí con los datos
Los puntos con decimales (como los 12,5 del Gran Premio de Bélgica 2021, con carrera abreviada) se pierden si la columna se carga como número entero. Hay que declararla como decimal y usar la configuración regional en-US al importar.
Dos pilotos pueden compartir apellido (Max y Jos Verstappen): identificar siempre por nombre completo o por id.
Una dimensión incompleta (la tabla de clasificación) puede dar cifras verosímiles pero incorrectas; conviene validar contra totales conocidos.
Datos

Dataset Formula 1 World Championship (1950–2024), con estructura de la base Ergast. Período analizado: 2014–2024, con histórico completo en la página de Pilotos.
