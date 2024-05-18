# Impactos de Factores Socio-económicos en el Desarrollo de Enfermedades Mentales

## Modelo Multidimensional:
![Modelo Multidimencional Proyecto BI 2 (1)](https://github.com/CALIXTICO/BI-Proyecto2/assets/78048582/a482d104-f39c-4464-ad5c-f434935f24fb)
https://lucid.app/lucidchart/d79cefb4-648a-4a48-aadb-c128537785ca/edit?view_items=lTsAT4QrGOea&invitationId=inv_20ea4213-0ec3-4962-8270-43f945497da0

El modelo anterior presenta 2 tablas de hechos:
* **DiagnosticoIndividuo:** Granularidad a nivel de persona. Se utiliza este nivel de granularidad pues se desea con esta tabla de hechos facilitar el análisis de factores que inciden en el desarrollo de enfermedades mentales a nivel individual (para fines de esta investigación, se tomarán los trastornos de la personalidad como enfermedades mentales). Las medidas que presenta son porcentajeServiciosCubiertos (no aditiva), numProblemasVivienda (semi-aditiva), numActividadesFrecuentes (no aditiva), y tiempoTotalActividadesFrecuentes (no aditiva). Los hechos son edad, sexo, estadoCivil, cabezaHogar, estudianteBecado, estudianteEndeudado, enfermedadesMentales, y trastornosPersonalidad.

* **DiagnosticoHogar:** Grabularidad a nivel de una vivienda. Se utiliza este nivel de granularidad para analizar los factores que hacen más probable la existencia de enfermedades mentales en un hogar, y en qué tipo de hogares hay más casos de enfermedades mentales. Las métricas que presenta son porcentajeServiciosCubiertos (no aditiva), y numProblemasVivienda (semi-aditiva), mientras que los hechos son numCasosEnfermedadesMentales y numCasosTrastornosPersonalidad.

En lo que a Historias de Variación Lenta respecta, el único caso en el que se consideró posible y pertinente implementar uno de los tipos de historia fue para la dimensión Localidad para el atributo población, dado que es la unica dimensión de la que se tienen datos para la misma localidad en dos momentos diferentes. Como se sabe que solo hay datos en dos momentos, dado que son 2 encuestas, se utilizó un tipo 2 para representar la historia.


Tableros de Control:
[Tableros](https://uniandes-my.sharepoint.com/:u:/g/personal/n_londonoc_uniandes_edu_co/ETv3H_Svdd1Ghmq1l77a1zgBauuxe5xcO8jiCxW3iJk9Yg?e=ta4Wpa)

