# Escenarios y estrategias de prueba 

## Estrategias de prueba
Para esta actividad en la version 3.41 de kraken se crearon 3 carpetas dentro de scenarios como se muestra a continuación.

![image](https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/assets/123895702/6d9ae269-834e-496e-90af-c28de9d4fdbb)

### Pool de datos genérico en linea aleatoria - 20 escenarios en Kraken

Se realizaron 20 escenarios en kraken, utilizando faker.js, faker es un data pool genérico y online que tiene datos organizados por categorías como nombres, correos y textos entre otros. Los Escenarios con faker se encuentran en el folder del repositorio `/kraken/3.41/features/scenarios/faker`.

### Pool de datos genérico en linea seudo aleatoria - 20 escenarios en Kraken

Se crearon 20 escenarios para usar mockaroo, Mockaroo es un generador de datos seudo aleatorio, genera datos basados en un esquema o modelo [articles-schema](https://mockaroo.com/schemas/530743). Se implementó una liberia de mockaroo [mockaroo-node](https://github.com/mockaroo/mockaroo-node) en el archivo steps.js, que facilita la la consulta y generación de datos. Los escenarios con mockaroo se encuentran en el folder del repositorio `/kraken/3.41/features/scenarios/mockaroo`.

### Pool de datos a priori - 20 escenarios en Kraken

Se crearon 20 escenarios para usar un json local `/kraken/3.41/articles-apriori.json`, los datos se generaron de antemano para realizar las pruebas. Los escenarios apriori se encuentran en el folder del repositorio `/kraken/3.41/features/scenarios/apriori`.
la forma de ejecutar estos features es la misma para todos los features de kraken, se debe sacar uno de los features hasta la carpeta **3.41\features**
y posteriormente ejecutar el comando **npx kraken-node run**

### Datos online generación aleatoria - 30 escenarios en Playwrite

Para las nuevas pruebas se hicieron 30 escenarios aleatorios con la herramienta de playwright, estos nuevos escenarios se pueden ver en Post must be created.feature, Post draft must be created.feature, y Probar Login.feature,etc. Cabe aclarar que se nos dijo que casos como la prueba del login era valido para hacer estos casos, la forma de ejecución de estos escenarios como el resto, son npm test dentro de la carpeta de playwright.
.features donde están las pruebas:
![imagen](https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/assets/63005873/d9d79b45-269f-4212-a31c-195770597097)


### Pool de datos genérico en linea seudo aleatoria - 20 escenarios en Playwrite

// TODO

### Pool de datos a priori - 20 escenarios en Kraken - 20 escenarios en Playwrite

// TODO

## Escenarios

Los escenarios implementados se encuentran definidos en el readme de este repositorio, https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas#casos-de-prueba

## Issues

Se reportaron 15 issues nuevos durante las pruebas de generacion de datos.
https://github.com/leinaro/MISW4103-Ghost-Pruebas-Automatizadas/issues