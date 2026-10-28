# Análisis Exploratorio de Ventas — Supermarket Sales
**Herramientas:** Python · pandas · matplotlib · seaborn

## Descripción
Análisis exploratorio completo sobre 1,000 transacciones de una 
cadena de supermercados con 3 sucursales. El objetivo fue identificar 
patrones de ventas, comportamiento de clientes y oportunidades de mejora.

## Preguntas respondidas
- ¿Qué línea de producto genera más ingresos?
- ¿En qué mes y horario se vende más?
- ¿Qué método de pago prefieren los clientes?
- ¿Cuál sucursal tiene mejor rendimiento?

## Hallazgos principales
| Hallazgo | Resultado |
|----------|-----------|
| Línea más rentable | Food & Beverages — $56,145 |
| Mes más fuerte | Enero — $116,292 |
| Caída estacional | Febrero −16.4% |
| Método de pago top | Ewallet (345 transacciones) |
| Sucursal líder | Sucursal C — $110,569 |
| Satisfacción promedio | 6.97 / 10 |

## Visualizaciones
![Ventas por producto](graficas/ventas_por_producto.png)
![Tendencia mensual](graficas/tendencia_mensual.png)
![Métodos de pago](graficas/metodos_pago.png)
![Heatmap horarios](graficas/heatmap_horas.png)
![Calificaciones](graficas/calificaciones.png)

## Estructura del proyecto
proyecto_1_ventas/
├── datos/
│   ├── supermarket_sales.csv
│   └── ventas_limpio.csv
├── graficas/
│   ├── ventas_por_producto.png
│   ├── tendencia_mensual.png
│   ├── metodos_pago.png
│   ├── heatmap_horas.png
│   └── calificaciones.png
├── analisis.ipynb
└── README.md

## Autor
**Robert ALexis Robles** — Estudiante de Informática Administrativa, UNAH  
San Pedro Sula, Honduras