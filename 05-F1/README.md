# Análisis de 【entity-Fórmula 1¦canonical_name=Fórmula 1】

**Autor:** Javier Giménez - Portfolio Power BI  
**Temporadas:** 2014 - 2024  
**Herramienta:** Power BI  
**Paleta:** 【entity-Red Bull¦canonical_name=Red Bull】 - Azul oscuro #00142A, Azul #0600EF, Rojo #DB0A40, Amarillo #FFCC02

## Descripción del proyecto

Análisis de la 【entity-Fórmula 1¦canonical_name=Fórmula 1】 en la era híbrida, desde 2014 hasta 2024.  
Se compara el dominio de 【entity-Mercedes¦canonical_name=Mercedes】 con 【entity-Hamilton¦canonical_name=Lewis Hamilton】 y el dominio de 【entity-Red Bull¦canonical_name=Red Bull】 con 【entity-Verstappen¦canonical_name=Verstappen】, con la evolución de puntos por carrera, el ranking histórico de pilotos y la evolución de puntos por equipo.

## Fuente de datos

- **Kaggle - Formula 1 Race Data:** races, drivers, constructors, circuits, driver_standings, constructor_standings, pit_stops, qualifying
- **F1Drivers_Dataset:** resumen histórico por piloto - campeonatos, victorias, podios, poles, puntos

El dataset original de pilotos estaba actualizado hasta 2022. Se corrigió manualmente el registro de 【entity-Max Verstappen¦canonical_name=Max Verstappen】 a 4 campeonatos [2021, 2022, 2023, 2024].

## Modelo de datos

**Tablas Dimensión:**
- races - raceId, year, round, circuitId, name, date
- drivers - driverId, forename, surname, code, nationality
- constructors - constructorId, name, nationality
- circuits - circuitId, name, location, country

**Tablas Hecho:**
- driver_standings - raceId, driverId, points, position, wins
- constructor_standings - raceId, constructorId, points, position, wins
- pit_stops - raceId, driverId, stop, lap, duration

**Relaciones:** Todas 1 a Muchos, dirección única.

**Medida DAX:**
- `Campeón` - Devuelve el piloto con el máximo de puntos del año seleccionado. Cambia solo cuando cambia el filtro de Año.

## Páginas del informe

### Página 1 - Portada
Portada con el Red Bull de Max Verstappen, título Análisis de Fórmula 1, subtítulo Temporadas 2014-2024 • Hamilton vs Verstappen y botones de navegación a Temporadas, Pilotos y Equipos.

### Página 2 - Temporadas
Evolución de puntos acumulados por carrera en la temporada seleccionada.
- Filtro de Año
- Tarjetas: Cantidad de Carreras, Campeón, Máximo de Puntos
- Gráfico de líneas: Puntos acumulados por carrera - Top 5 pilotos
- Ejemplo 2024: 24 carreras, 【entity-Verstappen¦canonical_name=Verstappen】 campeón, 437 puntos

### Página 3 - Pilotos
Ranking histórico de pilotos.
- Tabla: Piloto, Años de Campeonato, Campeonatos
- Gráfico de barras: Máximas Victorias en una Temporada
- Filtro de Activo

### Página 4 - Equipos
Evolución de puntos por equipo y año.
- Gráfico de líneas: Máximo de Puntos por Año y Equipo
- Equipos: 【entity-Ferrari¦canonical_name=Ferrari】, 【entity-McLaren¦canonical_name=McLaren】, 【entity-Mercedes¦canonical_name=Mercedes】, 【entity-Red Bull¦canonical_name=Red Bull】, Williams

## Archivos

- `F1_Javier_Gimenez.pbix` - Informe de Power BI
- `README.md` - Este archivo
- `Capturas/` - Capturas de pantalla de cada página

## Notas

- Los puntos en driver_standings y constructor_standings son acumulados, por eso en los gráficos se usa Máximo, no Suma.
- La columna Circuito_Ubicación en circuits se creó combinando location y country, sin latitud, longitud ni altitud.
