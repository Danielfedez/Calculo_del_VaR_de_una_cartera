# INTRODUCCIÓN Y MOTIVACIÓN

¡Hola! Mi nombre es Daniel y soy graduado en Física. Recientemente he decidido orientarme hacia el sector bancario, especializándome en gestión de riesgos a través del máster en Mercados Financieros, Gestión de Carteras y Sistemas de Inversión. En la asignatura de Gestión de Riesgos Financieros he visto algunas métricas útiles para calibrar la exposición de una cartera y estimar potenciales pérdidas. 

El propósito de este proyecto es reforzar los conocimientos adquiridos en la asignatura a través del análisis de una cartera en Python. Además, dado que busco activamente un centro de prácticas para comenzar en septiembre, esta iniciativa puede serme de utilidad para consolidar una base de cálculo y programación con la que gestionar los proyectos que me asignen. Para ello, calcularé y analizaré métricas relevantes como el Value at Risk (VaR), Expected Shortfall (ES) y Earnings at Risk (EaR). También estudiaré la simetría y curtosis de la distribución de rendimientos de la cartera, y ratios como Sharpe y Sortino.

# VALUE AT RISK (VaR)

Es una herramienta fundamental en la gestión del riesgo de mercado que permite cuantificar la pérdida máxima esperada de una cartera de inversión en un horizonte temporal determinado y con un nivel de confianza específico. Esta medida proporciona una evaluación cuantitativa del comportamiento extremo en la distribución de rendimientos, facilitando la identificación y control del riesgo financiero.
El VaR se utiliza principalmente para evaluar el riesgo asociado a carteras financieras, apoyando la toma de decisiones en la gestión de riesgos mediante una estimación clara y cuantificable del posible impacto adverso en el valor de los activos.

Sin embargo, el VaR presenta limitaciones importantes que deben ser consideradas. Entre ellas se encuentran las dificultades para capturar eventos extremos no previstos, la dependencia de supuestos estadísticos que pueden no cumplirse en la práctica y la posible subestimación del riesgo en situaciones de mercado inusuales. Estas limitaciones implican que el VaR debe ser utilizado como una herramienta complementaria dentro de un marco más amplio de gestión de riesgos, y no como una medida única o definitiva.

En este proyecto calcularé el VaR por cuatro metodologías distintas, cada una con sus fortalezas y limitaciones.

- [VaR Histórico sin ponderar](VaR_Histórico.md)
- [VaR Histórico ponderado (CVaR)](VaR_Histórico_Ponderado.md)
- VaR Monte Carlo
- Var Paramétrico