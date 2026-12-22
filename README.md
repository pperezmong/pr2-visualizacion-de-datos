# ¿Enferman igual las mujeres y los hombres?

Visualización interactiva sobre las diferencias de salud entre mujeres y hombres en Estados Unidos: siete hipótesis puestas a prueba y un explorador de 59 indicadores, estado por estado.

**Ver la visualización: https://pperezmong.github.io/pr2-visualizacion-de-datos/**

![Portada: un signo de apertura y otro de cierre de interrogación dibujados con los propios datos](docs/portada.png)

Práctica final de Visualización de datos (M2.859), Máster universitario en Ciencia de datos, UOC. Autora: Paula Pérez Monge.

## Resultados

No enferman igual: en la enfermedad suelen salir peor las mujeres y en la muerte, los hombres. Las siete hipótesis se escribieron con su condición antes de analizar los datos. Tres se confirman y cuatro no.

| | Hipótesis | Se da por buena si… | Resultado |
|:--|:--|:--|:--|
| 1 | Ellas enferman, ellos mueren | El patrón se cumple en al menos el 80 % de los estados | **Se confirma:** 50 de 51 estados |
| 2 | El mapa del problema no es el mapa de la brecha | Hay poca relación entre los dos en la mayoría de los 59 indicadores | **Se confirma:** 34 indicadores en puntos y 43 en proporción (27 con las dos medidas a la vez) |
| 3 | Brechas que se cierran por el lado equivocado | En más de la mitad de los estados donde la brecha en alcohol o tabaco se reduce, el consumo de las mujeres no baja | **No se confirma:** 43 % en alcohol y 0 % en tabaco |
| 4 | El sexo no es la mayor desigualdad | El origen separa más que el sexo en al menos el 70 % de las comparaciones | **No se confirma:** 57,5 % (población afroamericana) y 56,1 % (hispana) |
| 5 | En el Sur, más ventaja para ellas | La ventaja de las mujeres ante la muerte es al menos un 10 % mayor en el Sur | **No se confirma:** 29 % en el Sur y 36 % en el resto |
| 6 | Sin seguro, más brecha | La correlación entre la falta de seguro médico y la brecha en mala salud percibida es de al menos 0,3 | **No se confirma:** 0,02 en 2023 |
| 7 | Brechas reales y aparentes | Al menos el 30 % de las brechas no supera el margen de error | **Se confirma:** 40,9 % |

Son 51 estados porque se cuenta el Distrito de Columbia. Los datos describen diferencias, no sus causas.

## Qué contiene

- **Apertura.** 1.090 comparaciones, una por punto. Primero dibujan la pregunta y después se colocan a cada lado de la línea de igualdad.
- **Juego.** Seis casos para adivinar quién sale peor, que enseñan a leer el eje.
- **Siete pruebas.** Un gráfico por hipótesis, que cambia a medida que avanza el texto.
- **Explorador.** Un estado frente a los demás en los 59 indicadores, o un indicador en todos los estados, con sus márgenes de error.
- **Método, glosario y descarga** de las brechas calculadas.

En la barra superior se puede elegir un estado: queda señalado en todos los gráficos y cada prueba explica cómo le va.


## Estructura

```
index.html            Estructura y textos
css/estilos.css       Sistema visual
js/base.js            Datos, formatos, colores, teclado, tablas y escenas
js/apertura.js        Nube de puntos inicial
js/intuicion.js       Juego de los seis casos
js/prueba1.js a 7.js  Un fichero por hipótesis
js/explorador.js      Explorador por estado y por indicador
js/principal.js       Barra, resultados y definiciones
js/libs/              D3 7.9.0
datos/                Datos que lee la página (generados) y CSV descargable
tipografia/           Archivo y Faustina
preparacion/          Código en R que genera los datos
  fuentes/            Fichero original de los CDC, población, límites y clasificación manual
  salida/             Tablas intermedias y resultados de las hipótesis
docs/                 Decisiones de diseño, portada y prueba de daltonismo
```

Las decisiones de diseño, el motivo de cada gráfico y las limitaciones están en [docs/decisiones_de_diseno.md](docs/decisiones_de_diseno.md).

## Rehacer los datos

Con R 4.1 o posterior (probado con 4.4.3) y los paquetes `readr`, `dplyr`, `tidyr`, `stringr`, `jsonlite` y `sf`, desde la carpeta `preparacion/`:

```
Rscript 01_preparar_datos.R         # limpieza, reorganización y variables derivadas
Rscript 02_contrastar_hipotesis.R   # criterios de las siete hipótesis
Rscript 03_exportar_web.R           # ficheros que lee la página
Rscript 04_comprobar_textos.R       # las cifras de los textos siguen siendo ciertas
```

El primer script se detiene si alguna comprobación falla: número de filas, valores perdidos, duplicados o indicadores sin clasificar.

## Accesibilidad

- El par violeta y naranja se distingue con los tipos habituales de daltonismo y en escala de grises ([prueba](docs/prueba_daltonismo.png)). Además, ellas son círculos y ellos, cuadrados.
- Los gráficos se recorren con las flechas del teclado y cada dato se anuncia a los lectores de pantalla. Cada prueba ofrece también sus datos en una tabla.
- Se respeta la preferencia de reducir el movimiento.
- Sin infracciones automáticas de WCAG 2.2 AA en escritorio ni en móvil (axe-core 4.10).

## Fuentes y licencias

| Elemento | Origen | Licencia |
|:--|:--|:--|
| Indicadores | CDC, [U.S. Chronic Disease Indicators](https://catalog.data.gov/dataset/u-s-chronic-disease-indicators), 22/09/2026 | Dominio público |
| Población | U.S. Census Bureau, [NST-EST2025](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-state-total.html), tabla NST-EST2025-POP. Se tomó de la copia que publica el Estado de Hawái; la suma de los estados coincide con los totales de cada región y del país | Dominio público |
| Límites de los estados | U.S. Census Bureau, 1:20.000.000, edición de 2022 ([citysdk](https://github.com/uscensusbureau/citysdk)); coinciden con los de 2024 | Dominio público |
| Código | Este repositorio | [MIT](LICENSE) |
| D3 7.9.0 | [d3js.org](https://d3js.org) | ISC |
| Archivo y Faustina | Omnibus-Type | SIL Open Font License |
