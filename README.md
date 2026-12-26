# sprint8-final-project
# NovaRetail+ — Análisis Exploratorio y Correlaciones (EDA)

Proyecto de análisis de datos en Jupyter Notebook desarrollado como estudiante en formación para explorar el comportamiento de clientes, ingresos y abandono en **NovaRetail+** (15,000 registros y 12 columnas, sin valores nulos iniciales).

## ¿Qué hay en este repositorio?
- `notebook/` (o raíz): Jupyter Notebook con limpieza de tipos (`Int64`, `string`, `float`), validaciones, visualizaciones y pruebas estadísticas.
- `README.md`: Resumen del flujo, hallazgos principales y limitaciones.

## Resumen del flujo de trabajo
1. **Limpieza y validación inicial:** Verificación de tipos, rangos y variables binarias (`miembro_premium` ~14%, `abandono` ~15%) y categóricas (`tipo_dispositivo`, `region`).
2. **Exploración visual:** Matriz de correlación (Pearson) y *scatterplots* selectivos sobre los pares con mayor señal (evitando un *pairplot* saturado).
3. **Pruebas de asociación:** Contraste con Pearson, Spearman, correlación punto-biserial y V de Cramér (con corrección de sesgo).
4. **Interpretación y cierre:** Lectura de negocio, supuestos, limitaciones y próximos pasos.

## Hallazgos clave (no causales)
- **`compras_mes` vs. `ingreso_anual`:** Correlación muy alta (`r = 0.9671`, `rho = 0.9675`, `p = 0.0000`). Me genera alerta de posible colinealidad o dependencia muy directa antes de modelar.
- **`gasto_publicidad_dirigida` vs. `visitas_mes`:** Relación positiva moderada (`r ≈ 0.58`, `rho ≈ 0.56` en la inspección visual), útil como hipótesis de adquisición, no como prueba de ROI causal.
- **`visitas_mes` y `gasto_publicidad_dirigida` vs. `ingreso_anual`:** Vínculos más modestos (`r = 0.3371` y `r = 0.1975`), con dispersión alta y una masa visible de ceros en `ingreso_anual`.
- **`miembro_premium` vs. `abandono`:** Asociación débil pero consistente (`V de Cramér corregida = 0.1199`, `p = 0.0000`); en punto-biserial, `miembro_premium` frente a `ingreso_anual` muestra `r_pb = 0.0931` (`p = 0.0000`).
- **Atributos con impacto marginal o no concluyente:** `satisfaccion`, `edad`, `nivel_ingreso`, `region` y `tipo_dispositivo` muestran asociaciones bajas o no significativas en este corte (recordando que con 15,000 filas pueden salir valores *p* chicos sin efecto práctico).

## Limitaciones y supuestos
- **Correlación ≠ causalidad:** Ningún coeficiente prueba causa-efecto.
- **Calidad y escalas:** `ingreso_anual` concentra ceros relevantes y `nivel_ingreso` presenta una escala muy distinta sin correlación lineal clara con el ingreso anual.
- **Desbalance:** Tanto `miembro_premium` como `abandono` están desbalanceados, por lo que conviene leer diferencias de grupos con cautela.

## Próximos pasos
- Auditar la definición de `ingreso_anual` y el origen/unidades de `nivel_ingreso` para descartar colinealidad o fuga de variables.
- Segmentar usuarios con `ingreso_anual == 0` frente a compradores activos y analizar cohortes de membresía.
- Plantear pruebas A/B o análisis de embudo antes de escalar pauta o entrenar modelos predictivos.

## Cómo ejecutarlo
1. Clona el repositorio y abre el notebook en Jupyter / VS Code.
2. Instala dependencias habituales (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`).
3. Ejecuta las celda
