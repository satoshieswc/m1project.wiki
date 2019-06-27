## Paper n.1
### Datos Generales
**Titulo:** 
>Sales Forecasting using Regression and Artificial Neural Networks , [ Fuente ](https://www.researchgate.net/publication/280742365_Sales_Forecasting_Using_Regression_and_Artificial_Neural_Networks)

**Autor(es):** 
>Giang H. Nguyen , Jai Kedia, Ryan Snyder, R. Drew Pasteur, Robert Wooster, III

**Año de publicación:** 
>2013

### Resumen
> El objetivo del paper se basa en usar modelos de regresión y redes neuronales artificiales para poder predecir ventas. Dependiendo de factores como patrones de temporadas, registros de ventas, indicadores economicos.
>El proceso se basa en 4 fases :
1. Desestacionalizar el conjunto de datos
1. Elegir los indicadores económicos pertinentes utilizando diversas técnicas estadísticas
1. Realizar predicciones con Redes neuronales artificales
1. Estacionalizar las predicciones
1. Calcular los errores de las predicciones.
> El proceso de desestacionalizar se basa en el metodo LOESS. LOESS (Ponderado local de dispersión para redondeo) es un método de regresión que **une la regresión lineal con mínimos cuadrados con la flexibidad de la regresión no lineal** ;para encontrar los patrones, eliminando casos aislados. Con este método lo que se quiere es tener a los datos agrupados por conjuntos.
![Data aplicada con LOESS](https://raw.githubusercontent.com/satoshieswc/m1project/master/quarter1.png)

---
## Paper n.2
### Datos Generales
**Titulo:** 
>Optimization of Online Marketing - Sales forecasting with the application of linnear regression , [ Fuente ](https://arxiv.org/ftp/arxiv/papers/1705/1705.10553.pdfid=10.1371/journal.pone.0190960)

**Autor(es):** 

>Jan J. Juras,  Dr. Mark 


**Año de publicación:** 
>2017

### Resumen
> El presente paper tiene como objetivo el desarrollo de un sistemas de soporte de decisiones para mejorar el rendimiento de capañas de marketing basados en modelos heuristicos.
>El paper se basa en 2 criterios : **AIC (Criterio de Informacion Akaike)** y **BIC (Schwarz Criterio)** , por cada iteracion, ambos criterios se recalculan.
>El sistema se basa en 90 indicadores, de los cuales 56 son indicadores de correlacion y 18 sobre la industria y economía.

---
## Paper n.3
### Datos Generales
**Titulo:** 
> Machine Learning Models for Sales Time Series Forecasting , [Fuente](https://ieeexplore.ieee.org/abstract/document/8026204)

**Autor(es):** 

> Bohdan M. Pavlyshenko
 

**Año de publicación:** 
>2018

### Resumen
> En este paper se estudia el uso de modelos de Machine Learning para pronostico de ventas. El modelo que se usa es el de regresión.
>Para el caso de estudio, se usa el algoritmo de **Random Forest** . Como covariantes, se usan caracteristicas como: Promo, dia de la semana,dia del mes, mes.
Para caracteristicas categoricas, se han reemplazado por variables n binario.

> El sistema permite: 
* Localizar la información que proviene de los canales de comportamiento correspondientes, como la cara, el cuerpo y la voz.
* Las señales se eliminan y modelan para extraer información significativa, como las palabras que se dicen y los patrones de cómo se hablan.
*Finalmente, habiendo logrado una representación del comportamiento derivado de las señales, el aprendizaje automático se utiliza para hacer inferencias sobre estados mentales para apoyar la toma de decisiones humana o autónoma.

---
## Paper n.4
### Datos Generales
**Titulo:** 
> Contextual Predictors of Mental Health Service Use Among Children Opento Child Welfare , [ Fuente ](https://jamanetwork.com/journals/jamapsychiatry/article-abstract/482103)

**Autor(es):** 

> Michael S. Hurlburt PhD, Laurel K. Leslie MD, John Landsverk PhD

**Año de publicación:** 
>2004

### Resumen

> El objetivo principal de este paper es examinar como varian los patrones de uso de servicios de salud mental entre el bienestar local del niño y las agencias de salud mental

> Para este sistema se ha utilizado un conjunto de datos de 2823 de casos de niños de encuestas que incluyen varios paises.

> El sistema está modelado en una red neuronal multicapa entrenada con backpropagation y simulada en una red neuronal de avance.
