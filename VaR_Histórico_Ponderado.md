# VaR Histórico Ponderado

## MARCO TEÓRICO

El VaR Histórico presenta limitaciones importantes. Es altamente sensible a la ventana histórica elegida, lo que puede afectar la representatividad de los datos. Supone que el comportamiento pasado se repetirá en el futuro, lo cual no siempre es válido en mercados dinámicos. Además, puede reaccionar lentamente a cambios repentinos en la volatilidad y no ofrece una visión continua de la distribución de pérdidas. También es incapaz de modelar eventos extremos no presentes en la historia utilizada.

Para superar algunas de sus limitaciones, se han desarrollado mejoras como el VaR Histórico ponderado por volatilidad, que otorga mayor peso a datos recientes por entender que son más representativos del nivel de riesgo actual. Es habitual definir una forma funcional en que las observaciones pasadas pierden
peso exponencialmente. En el caso de utilizar el modelo exponencial, el peso (*weight*) de cada escenario
es 

![Modelo_exponencial_pesos](Imágenes/Modelo_exponencial_pesos.png)


$\lambda$ estará entre 0% y 100%. Valores más próximos a 100% son
poco discriminantes, mientras que valores más bajos dan más peso a
las observaciones más recientes en detrimento de las más lejanas en
el tiempo.

La posición relativa de la observación en el vector de escenarios.
El escenario más reciente es el 1, y el más antiguo n

# CÓDIGO

Para acceder al documento con el código, clica [aquí](Calculo_VaR_Histórico_Ponderado.ipynb)

A partir del código del cálculo del VaR Histórico, creo un dataframe para manejar el P&L junto a sus pesos. Invierto el orden de los retornos, de manera que el más reciente pasa a arriba (i=1)

```
df_var = pd.DataFrame({'PnL': lista_pnl_cartera}, index=log_retornos.index)
df_var = df_var.sort_index(ascending=False)
``` 

Defino el parámetro $\lambda$ =0,94 por ser el valor óptimo para datos diario y un estándar en la industria financiera. Una vez establecida la $\lambda$ calculo el peso de cada escenario a través del modelo exponencial. 

``` 
lam = 0.94  # Factor de decaimiento 
n = len(df_var)

df_var['i'] = np.arange(1, n + 1) 

df_var['Peso'] = (lam ** (df_var['i'] - 1)) * ((1 - lam) / (1 - lam ** n))
``` 
Ordeno de peor a mejor los escenarios para buscar las pérdidas en la cola izquierda. Comenzando desde el escenario más reciente, recorro hacia atrás sumando los pesos, hasta que el peso acumulado supera o iguala al 1%. Ese valor es el VaR Histórico Ponderado.

``` 
df_var_ordenado = df_var.sort_values(by='PnL', ascending=True).copy()


df_var_ordenado['Peso_Acumulado'] = df_var_ordenado['Peso'].cumsum()

escenario_var = df_var_ordenado[df_var_ordenado['Peso_Acumulado'] >= 1-nivel_confianza].iloc[0]

VaR_ponderado_diario = -escenario_var['PnL']
``` 
De forma similar al VaR Histórico se obtiene el CVaR Histórico Ponderado.

``` 
peores_escenarios = df_var_ordenado[df_var_ordenado['PnL'] <= -VaR_ponderado_diario]

ESF_ponderado_diario = -np.average(peores_escenarios['PnL'], weights=peores_escenarios['Peso'])
``` 

# ANLÁLISIS Y CONCLUSIONES

El VaR Histórico asumiendo ponderaciones es de 13.206,50€, un valor mucho menor que el VaR Histórico del apartado anterior. El VaR Histórico estaba influido por shocks de los últimos 15 años, como el desplome del COVID-19 en 2020, la crisis de deuda soberana europea o volatilidad de años pasados. Para ese modelo, las crisis ocurridas hace años tienen exactamente el mismo peso y la misma probabilidad de repetirse mañana que lo que pasó ayer. Con el nuevo modelo se da más peso a los datos recientes, por lo que un VaR tres vees menor sugiere que el mercado actual está en una época de calma y baja volatilidad. Las acciones de la cartera han estado cotizando con rendimientos relativamente estables las últimas semanas.

De forma complementaria, el CVaR de 14,086.40€ nos indica las pérdidas medias una vez se excede el VaR, capturando el riesgo de forma más eficiente a corto plazo. 

