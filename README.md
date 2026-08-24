<div align="center">

# Análisis Experimental de un Algoritmo Genético en JGAP

</div>

---

Este repositorio contiene el análisis experimental de un algoritmo genético implementado en **JGAP (Java Genetic Algorithms Package)** para el problema de cambio mínimo de monedas, desarrollado para la Actividad 2 de la asignatura **Computación Bioinspirada**.

## Contenido del repositorio

- `Codigo_Experimentos.zip` → Clases Java de experimentación sobre JGAP (función de aptitud original, función de aptitud mejorada, y los scripts de los experimentos A-E), más los datos crudos en CSV y el script Python de generación de gráficas
- `Desarrollo_Proyecto_Alejandro_De_Mendoza_Tovar.pdf` → Memoria académica completa: resumen ilustrativo del artículo, análisis del código fuente, metodología experimental, resultados y conclusiones
- `Infografia_Algoritmos_Geneticos.png` → Mapa conceptual ilustrado del artículo de algoritmos genéticos, en alta resolución
- `Figuras.zip` → Las 6 figuras generadas a partir de los datos experimentales (convergencia, sensibilidad paramétrica, calidad de soluciones, espacio de búsqueda, comparativo de funciones de aptitud, paisaje de fitness)
- `entrega_actividad2_algoritmos_geneticos.html` → Plantilla de correo de entrega usada para el envío al docente

## Arquitectura

```mermaid
flowchart TD
    A[JGAP - framework fuente] --> B[Compilacion]
    B --> C[CambioMinimoFuncionAptitud - funcion original]
    B --> D[AptitudMejorada - funcion propuesta]
    C --> E[Experimentos A-E]
    D --> E
    E --> E1[A - Desempeno]
    E --> E2[B - Sensibilidad a generaciones]
    E --> E3[C - Sensibilidad a poblacion]
    E --> E4[D - Convergencia]
    E --> E5[E - Alcanzabilidad del espacio]
    E1 --> F[CSV de resultados]
    E2 --> F
    E3 --> F
    E4 --> F
    E5 --> F
    F --> G[graficas.py - matplotlib]
    G --> H[Figuras]
    H --> I[Informe PDF]
```

## Hallazgos principales

- Se identificó un desajuste entre `MAX_MONTO` (10000) y el monto máximo realmente representable por el cromosoma (1910), lo que invalida buena parte del espacio de búsqueda nominal.
- La función de aptitud original carece de gradiente en la región infactible, lo que impide que el algoritmo genético reciba señal útil para guiar la búsqueda hacia soluciones válidas.
- Al introducir una penalización proporcional en la función de aptitud mejorada, la tasa de éxito pasó de 0% a 100% en montos de baja densidad de soluciones.
- Los experimentos A-E confirman que la mejora en la función de aptitud, y no solo el ajuste de parámetros (generaciones, tamaño de población), es la causa principal del aumento en la tasa de éxito.

## Ejecución

1. Descomprimir `Codigo_Experimentos.zip`.
2. Compilar las clases Java contra la librería JGAP.
3. Ejecutar las clases `Experimento`, `ExperimentoComparativo` y `ExperimentoRango` para generar los CSV de resultados.
4. Correr `graficas.py` para regenerar las figuras a partir de los CSV.

## Evidencias incluidas en el informe

- Mapa conceptual ilustrado del artículo de algoritmos genéticos.
- Tablas de resultados experimentales.
- 6 figuras construidas a partir de datos reales de ejecución.
- Código fuente comentado con los hallazgos señalados directamente sobre la implementación.

## Autor

Este trabajo fue desarrollado en el marco de la asignatura **Computación Bioinspirada**.

- ***Alejandro De Mendoza*** – [Perfil GitHub](https://github.com/AlejoTechEngineer)

---
