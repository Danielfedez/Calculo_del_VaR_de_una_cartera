# VaR Histórico Ponderado

## MARCO TEÓRICO

...

# CÓDIGO

Para acceder al documento con el código, clica [aquí](Calculo_VaR_Histórico_Ponderado.ipynb)

A partir del código del cálculo del VaR Histórico, creo un dataframe para manejar el P&L junto a sus pesos. Invierto el orden de los retornos, de manera que el más reciente pasa a arriba (i=1)

```
df_var = pd.DataFrame({'PnL': lista_pnl_cartera}, index=log_retornos.index)
df_var = df_var.sort_index(ascending=False)
``` 

Defino el parámetro $\lambda$ =0,94 por ser el que, estadísticamente, mejor refleja la mayoría de carteras. Una vez establecida la $\lambda$ calculo el peso de cada escenario a través del modelo exponencial. 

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
