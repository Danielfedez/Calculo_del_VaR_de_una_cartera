# VaR Histórico

## MARCO TEÓRICO
Se basa en la premisa de que la distribución de los rendimientos futuros de un activo o cartera será similar a la distribución observada en el pasado, sin asumir ninguna forma específica para dicha distribución. Este método utiliza datos históricos para proyectar posibles pérdidas futuras, ordenando los rendimientos de menor a mayor y seleccionando el rendimiento correspondiente al percentil definido por el nivel de confianza deseado (por ejemplo, 5 % o 1 %).

En esta sección calcularé el VaR Histórico, así como otras métricas, de una cartera formada por 4 activos (Telefónica, Santander, Repsol y Airbus). La elección de estos componentes es totalmente arbitraria, más allá del hecho de que cotizan en el IBEX35. Asumiré que el valor de mi cartera es de 1.000.000€ y que mi posición en cada activo es la misma, es decir, un 25% del total. Escogeré una serie de precios de cierre de 15 años y un nivel de confianza para el VaR del 99%. Todos estos valores son perfectamente modificables. 

## CÓDIGO


Para acceder al documento con el código, clica [aquí](Calculo_VaR_Histórico.ipynb)

```
import datetime as dt
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import yfinance as yf
```





Escojo los activos de la cartera, el capital total de la cartera y el capital invertido en cada posición. También establezco el rango de tiempo para aplicar el VaR, definiendo una fecha inicial (*startDate*) y una fecha final (*endDate*) dinámicas.

```
activos = ['TEF.MC', 'SAN.MC', 'REP.MC', 'AIR.MC']

valor_total_cartera_deseado = 1000000 

dinero_por_activo = valor_total_cartera_deseado / len(activos)

num_acciones = dinero_por_activo / precios_hoy

años = 15
endDate = dt.datetime.now()
startDate = endDate - dt.timedelta(days=365 * años)
```

Descargo los datos de Yahoo Finance en tiempo real gracias a la librería `yfinance` y creo un *dataframe* con los precios de cierre.


```
data_raw = yf.download(activos, start=startDate, end=endDate, group_by='activo')

adj_close_df = pd.DataFrame()

for activo in activos:
    if activo in data_raw.columns.levels[0]:
        sub_df = data_raw[activo]
        # Buscamos si se llama 'Adj Close' o 'adjclose' o 'Close'
        col_cierre = [
            c for c in sub_df.columns if 'close' in c.lower()
        ]
        if col_cierre:
            adj_close_df[activo] = sub_df[col_cierre[0]]

adj_close_df = adj_close_df.dropna()
```

Calculo los rendimientos logarítmicos diarios.

```
log_retornos = np.log(adj_close_df / adj_close_df.shift(1))
log_retornos = log_retornos.dropna()
```

Tomo el último precio real de cada activo para simular las ganancias y pérdidas teóricas diarias de la cartera, las cuales recojo en la lista `lista_pnl_cartera`.

```
precios_hoy = adj_close_df.iloc[-1]

lista_pnl_cartera = []

for fecha, rendimientos_dia in log_retornos.iterrows():

    # Exponencio los retornos logarítmicos para pasarlos a tasas simples
    rendimiento_simple = np.exp(rendimientos_dia)

    # Precio teórico de cada acción en este escenario
    precios_teoricos = precios_hoy * rendimiento_simple

    # Valor teórico total de la cartera en este escenario
    valor_cartera_teorico = (num_acciones * precios_teoricos).sum()

    # Pérdida o ganancia (P&L) de este escenario comparado con hoy
    pnl_escenario = valor_cartera_teorico - valor_total_cartera_deseado

    lista_pnl_cartera.append(pnl_escenario)


pnl_historico_cartera = pd.Series(lista_pnl_cartera)
```

Defino el nivel de confianza al 99% y calculo el percentil 1% de la distribución de rendimientos.

```
nivel_confianza = 0.99
percentil_var = (1 - nivel_confianza) * 100  # 1%
VaR_diario = -np.percentile(pnl_historico_cartera, percentil_var)
```

Otros parámetros de interés.

```
# CVaR (CONDITIONAL VALUE AT RISK O EXPECTED SHORTFALL)
peores_escenarios = pnl_historico_cartera[pnl_historico_cartera <= -VaR_diario]
ESF_diario = -peores_escenarios.mean()

# EAR (EARNINGS AT RISK)
EaR_diario = np.percentile(pnl_historico_cartera, intervalo_confianza * 100)

##CEaR (CONDITIONAL EARNINGS AT RISK O EXPECTED GAIN)
mejores_escenarios = pnl_historico_cartera[pnl_historico_cartera >= EaR_diario]
CEaR = mejores_escenarios.mean()

# COEFICIENTE DE ASIMETRÍA
asimetria = pnl_historico_cartera.skew()

# CURTOSIS
curtosis = pnl_historico_cartera.kurt()
```
Obtengo el valor numérico de las métricas de riesgo.  

```
print(f'Intervalo de confianza: {intervalo_confianza*100} %')
print(f'VaR: {round(VaR_diario,2)}€')
print(f'ESF: {round(ESF_diario,2)}€')
print(f'EaR: {round(EaR_diario,2)}€')
print(f'Coeficiente de asimetría: {asimetria}')
print(f'Curtosis: {curtosis}')
```

Represento el histograma de pérdidas y ganancias para la cartera.

```
plt.figure(figsize=(10, 6))
plt.hist(pnl_historico_cartera, bins=50, density=True, edgecolor='white', alpha=0.75)
plt.xlabel('Retorno económico de la cartera (Euros)')
plt.ylabel('Frecuencia')
plt.title(f'Distribución Histórica de Pérdidas y Ganancias ({nivel_confianza*100:,.0f}%)')
plt.axvline(
    -ESF_diario,
    color='r',
    linestyle='dashed',
    linewidth=2,
    label=f'CVaR: {ESF_diario:,.2f} €',
)
plt.axvline(
    -VaR_diario,
    color='orange',
    linestyle='dashed',
    linewidth=2,
    label=f'VaR:{VaR_diario:,.2f} € ',
)

plt.axvline(
    pnl_historico_cartera.mean(),
    color='g',
    linestyle='dashed',
    linewidth=2,
    label=f'Media: {pnl_historico_cartera.mean():,.2f}€',
)
plt.axvline(
    EaR_diario,
    color='c',
    linestyle='dashed',
    linewidth=2,
    label=f'EaR:  {EaR_diario:,.2f} €',
)
plt.axvline(
    CEaR,
    color='b',
    linestyle='dashed',
    linewidth=2,
    label=f'CEaR:  {CEaR:,.2f} €',
)


plt.plot([], [], ' ', label=f'Asimetría: {asimetria:.4f}')
plt.plot([], [], ' ', label=f'Curtosis: {curtosis:.4f}')

plt.legend(loc='upper left', fontsize=10, frameon=True, facecolor='white', edgecolor='gray', shadow=True)
margen = 60000
plt.xlim(-VaR_diario - margen, EaR_diario + margen)
plt.show()
```
Para el *BackTesting* calculo el número de días que exceden tanto el VaR como el EaR, y lo comparo con el número que el modelo precide que debería ser al nivel de confianza escogido.
```
días_exceden_VaR = peores_escenarios.count()
días_exceden_EaR = mejores_escenarios.count()
días_predicción_modelo = len(pnl_historico_cartera)*(1-nivel_confianza)
```


## ANÁLISIS Y CONCLUSIONES

En esta simulación los valores de las métricas de riesgo han sido los siguientes:

![VaR_1.png](Imágenes/VaR_Histórico.png)

A partir del valor del VaR, y teniendo en cuenta el horizonte temporal escogido, se deduce que habrá pérdidas de, como mínimo,
40.521,29€ el 1% de las ocasiones, así que el inversor debe tener suficiente capital para hacer frente a escenarios extremos. El promedio de las pérdidas que superan este umbral (CVaR) asciende a 59.231,19€, con una pérdida máxima de 149.311,66€ (14,93% del valor de la cartera). Contrariamente, las ganancias superarán como mínimo 40.500,19€ el 1% de las
ocasiones (EaR), con un promedio de 55.465,45€ pasado este umbral y una ganancia máxima de 174.655,33€ (17,47% del total). 

La distribución histórica de rendimientos diarios es similar a una normal. El rendimiento medio diario esperado de la cartera se sitúa en 449,81€, por tanto, en rendimiento positivo. Se trata de un comportamiento lógico en carteras diversificadas de renta variable a largo plazo como la analizada. 


A simple vista se intuye simetría, pero varios indicadores cuantitativos revelan cierto sesgo hacia la izquierda. Por un lado, los valores tan similares del VaR y el EaR muestran que las potenciales pérdidas el 1% de las veces son ligeramente superiores a las ganancias en otro 1% de ocasiones, de forma que casi se compensan. No obstante, el CVaR es significativamente mayor que el CEaR. La cartera, pese a tener pequeños retornos positivos recurrentes, está expuesta puntualmente a caídas abruptas y de mayor impacto que los repuntes. Este comportamiento es esperable en índices como el IBEX35 o EuroStoxx 50. 


Por otro lado, el coeficiente de asimetría negativo pero cercano a cero confirma esta ligera tendencia hacia los rendimientos negativos. Además, la curtosis superior a 3 indica que la distribución es fuertemente leptocúrtica, por lo que sufre de colas pesadas, lo cual casa con las caídas y repuntes abruptos pero poco frecuentes comentados en el párrafo anterior. Al analizar un horizonte temporal de 15 años, es lógico que los rendimientos hayan presentado volatilidades elevadas ante eventos extremos, como el Covid-19 o shocks geopolíticos recientes, reflejándose en las *fat tails*.


Para comprobar que el modelo predice correctamente los márgenes de pérdidas y
ganancias, he realizado una prueba de *Backtesting*. El estudio abarca un total de 3.833 días laborables. Un nivel de confianza del 99% implica que el 1% de las ocasiones se excederá el umbral del VaR, y otro 1% el del EaR. Eso corresponde a tener excedencias
entre 38 y 39 días a lo largo de los 15 años para cada métrica. Se comprueba que son 39 los días que se excede el VaR y también 39 los que exceden el EaR. El modelo ha sido capaz de estimar precisamente los escenarios de interés, siendo de gran utilidad para estimar el riesgo de la cartera ante eventos extremos.



En caso de error en los días estimados, el modelo no sería válido y debería modificarse. Algunas propuestas serían acortar el horizonte temporal de la serie, modificar el nivel de confianza (por ejemplo 95%) o calcular el VaR Histórico con pesos discriminantes, dando más relevancia a eventos recientes, u otros modelos de VaR, como el VaR Monte Carlo o el VaR Paramétrico.




