# Análisis BI de Ventas

Este proyecto aplica conceptos básicos de Business Intelligence utilizando **Excel** para analizar datos de ventas.  
Se construyeron gráficos y tablas que permiten evaluar el negocio desde distintos ángulos: métodos de pago, evolución mensual, distribución regional y detalle de transacciones.

## Gráficos y explicaciones

### Gráfico de Barras: Ventas Totales por Método de Pago
![Ventas por método de pago](img/grafico_barras.png)  
Este gráfico permite comparar el total de ventas según el método de pago utilizado por los clientes.  
Cada barra representa el monto acumulado de ventas realizadas con tarjeta, efectivo, transferencia u otras formas de pago.  
Gracias a esta visualización, es posible identificar rápidamente cuál es el método de pago más utilizado y cómo se distribuyen los ingresos.

---

### Gráfico de Líneas: Evolución Mensual de Ventas
![Evolución mensual](img/grafico_lineas.png)  
Este gráfico muestra cómo evolucionaron las ventas a lo largo de los diferentes meses.  
Permite identificar tendencias, picos y valles, así como patrones estacionales o el impacto de campañas de marketing.  
Es fundamental para evaluar la salud del negocio a lo largo del tiempo y tomar decisiones estratégicas basadas en datos históricos.

---

### Gráfico de Torta: Distribución de Ventas por Región
![Distribución por región](img/grafico_torta.png)  
Este gráfico muestra cómo se reparten las ventas entre las distintas regiones geográficas.  
Cada porción representa el porcentaje del total de ventas correspondiente a una región específica.  
Es útil para decidir dónde enfocar estrategias de marketing regional, expandir operaciones o atender zonas de bajo rendimiento.

---

### Tabla Detallada: Transacciones Individuales
![Tabla de transacciones](img/tabla.png)  
La tabla proporciona un desglose completo de las transacciones registradas en el sistema.  
Incluye fecha, producto, cantidad, precio unitario, total por transacción, región y método de pago.  
Es especialmente útil para análisis específicos, como revisar ventas de un producto determinado o evaluar el comportamiento de clientes por región.

---

## Funciones utilizadas en Excel

Durante el análisis se aplicaron distintas funciones para procesar y resumir la información:

- **BUSCARV** → para relacionar ventas con clientes, productos y regiones.  
- **SUMAR.SI / SUMAR.SI.CONJUNTO** → para calcular totales filtrados por condiciones.  
- **CONTAR.SI / CONTAR.SI.CONJUNTO** → para contar transacciones según criterios.  
- **Funciones estadísticas**:  
  - **MEDIANA** → identificar el valor central de las ventas mensuales.  
  - **DESVEST** → medir la variabilidad de las ventas.  
  - **PROMEDIO** → calcular la media mensual de ventas.  

---

## Análisis de Calidad de Datos

Durante la importación de las tablas desde archivos CSV se evaluó la calidad de los datos:

- **Valores faltantes**: algunos clientes tenían valores booleanos en el campo *apellido*.  
- **Fechas**: se normalizaron al formato **dd/mm/aaaa**.  
- **Duplicados**: no se encontraron en identificadores ni campos clave.  
- **Columnas**: nombres claros y coherentes.  
- **Texto**: sin errores ortográficos ni inconsistencias graves.  
- **Precios y cantidades**: razonables, sin valores negativos ni exagerados.  
- **Fechas fuera de rango**: no se detectaron registros futuros.  
- **Categorías**: presentan sinónimos o variaciones que requieren estandarización.  

**Conclusión**: la calidad general es buena, pero se recomienda continuar con la limpieza y unificación de categorías para garantizar la integridad del análisis.

---

## Contenido
- **Excel**: Tablas con fórmulas y gráficos.  

## Tecnologías
- Microsoft Excel  

## Insights clave
- **Mercado Pago y Transferencia** concentran más del 50% de las ventas, mostrando preferencia por métodos digitales.  
- **Buenos Aires** lidera tanto en cantidad de clientes como en volumen de ventas.  
- Las ventas mensuales muestran estabilidad con un promedio cercano a $9.400.  
- Regiones como **NOA y NEA** presentan baja participación, lo que sugiere oportunidades de expansión comercial.  
