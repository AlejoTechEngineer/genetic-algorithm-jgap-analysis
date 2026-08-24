<div align="center">

# 🧬 Análisis Experimental de un Algoritmo Genético en JGAP

### *Función de Aptitud, Espacio de Búsqueda y Convergencia — Computación Bioinspirada*

[![Asignatura](https://img.shields.io/badge/Asignatura-Computación%20Bioinspirada-blueviolet.svg)]()
[![Status](https://img.shields.io/badge/Status-Completado-success.svg)]()
[![Framework](https://img.shields.io/badge/Framework-JGAP-orange.svg)]()
[![Java](https://img.shields.io/badge/Java-8+-007396.svg?logo=openjdk&logoColor=white)]()

**[Descripción](#-descripción-del-proyecto) • [Alcance del Análisis](#-alcance-del-análisis) • [Arquitectura](#️-arquitectura) • [Contenido](#-contenido-del-repositorio) • [Hallazgos](#-hallazgos-principales) • [Ejecución](#️-ejecución) • [Autor](#-autor)**

<img src="https://img.shields.io/badge/Problema-Cambio%20M%C3%ADnimo%20de%20Monedas-blue?style=flat-square" alt="Problema"/>
<img src="https://img.shields.io/badge/Experimentos-A%20a%20E-green?style=flat-square" alt="Experimentos"/>
<img src="https://img.shields.io/badge/Figuras-6-red?style=flat-square" alt="Figuras"/>
<img src="https://img.shields.io/badge/Idioma-Español-lightgrey?style=flat-square" alt="Idioma"/>

</div>

---

## 📋 Tabla de Contenidos

- [🎯 Descripción del Proyecto](#-descripción-del-proyecto)
- [📐 Alcance del Análisis](#-alcance-del-análisis)
- [🏗️ Arquitectura](#️-arquitectura)
- [📁 Contenido del Repositorio](#-contenido-del-repositorio)
- [💡 Hallazgos Principales](#-hallazgos-principales)
- [▶️ Ejecución](#️-ejecución)
- [🔍 Evidencias Incluidas en el Informe](#-evidencias-incluidas-en-el-informe)
- [🛠️ Herramientas Utilizadas](#️-herramientas-utilizadas)
- [📂 Estructura del Proyecto](#-estructura-del-proyecto)
- [👨‍💻 Autor](#-autor)

---

## 🎯 Descripción del Proyecto

Este repositorio contiene el análisis experimental de un **algoritmo genético implementado en
JGAP (Java Genetic Algorithms Package)** aplicado al problema de **cambio mínimo de monedas**,
desarrollado para la **Actividad 2** de la asignatura **Computación Bioinspirada**.

El trabajo parte de la función de aptitud original propuesta en el artículo de referencia,
identifica sus limitaciones mediante experimentación directa sobre el código, y propone y valida
una función de aptitud mejorada capaz de resolver los casos donde la original fallaba.

### 🌟 ¿Por qué este análisis es relevante?

- 🐞 **Bug real detectado por experimentación**: se identificó un desajuste entre `MAX_MONTO`
  (10000) y el monto máximo realmente representable por el cromosoma (1910), reduciendo el
  espacio de búsqueda nominal a una fracción de lo esperado.
- 📉 **Diagnóstico de la causa raíz**: la función de aptitud original carece de gradiente en la
  región infactible, dejando al algoritmo sin señal para guiar la búsqueda hacia soluciones
  válidas.
- 🧪 **Validación experimental rigurosa**: 5 experimentos (A-E) sobre desempeño, sensibilidad a
  generaciones, sensibilidad a población, convergencia y alcanzabilidad del espacio de búsqueda.
- 📈 **Mejora medida y cuantificada**: la función de aptitud mejorada, con penalización
  proporcional, eleva la tasa de éxito de **0% a 100%** en montos de baja densidad de soluciones.
- 📊 **Evidencia reproducible**: datos crudos en CSV, script de generación de gráficas y las 6
  figuras resultantes, todo trazable desde el experimento hasta el informe.

---

## 📐 Alcance del Análisis

<div align="center">

| Función de Aptitud | Experimentos (A-E) | Resultado |
|:---|:---|:---|
| `CambioMinimoFuncionAptitud` (original) | A — Desempeño general | Sin gradiente en región infactible |
| `AptitudMejorada` (propuesta) | B — Sensibilidad a generaciones | Penalización proporcional al error |
| Comparativo original vs. mejorada | C — Sensibilidad a población | 0% → 100% de éxito en montos de baja densidad |
| — | D — Convergencia | Curvas de convergencia por función de aptitud |
| — | E — Alcanzabilidad del espacio | Confirmación del límite real del cromosoma (1910) |

</div>

---

## 🏗️ Arquitectura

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

---

## 📁 Contenido del Repositorio

<table align="center">
  <tr>
    <th>Archivo</th>
    <th>Descripción</th>
  </tr>
  <tr>
    <td><code>Codigo_Experimentos.zip</code></td>
    <td>☕ Clases Java de experimentación sobre JGAP (función de aptitud original, función de aptitud mejorada y los scripts de los experimentos A-E), más los datos crudos en CSV y el script Python de generación de gráficas</td>
  </tr>
  <tr>
    <td><code>Desarrollo_Proyecto_Alejandro_De_Mendoza_Tovar.pdf</code></td>
    <td>📄 Memoria académica completa: resumen ilustrativo del artículo, análisis del código fuente, metodología experimental, resultados y conclusiones</td>
  </tr>
  <tr>
    <td><code>Infografia_Algoritmos_Geneticos.png</code></td>
    <td>🖼️ Mapa conceptual ilustrado del artículo de algoritmos genéticos, en alta resolución</td>
  </tr>
  <tr>
    <td><code>Figuras.zip</code></td>
    <td>📊 Las 6 figuras generadas a partir de los datos experimentales (convergencia, sensibilidad paramétrica, calidad de soluciones, espacio de búsqueda, comparativo de funciones de aptitud, paisaje de fitness)</td>
  </tr>
  <tr>
    <td><code>entrega_actividad2_algoritmos_geneticos.html</code></td>
    <td>✉️ Plantilla de correo de entrega usada para el envío al docente</td>
  </tr>
</table>

> ℹ️ El repositorio versiona **únicamente el código fuente, el informe final, las figuras y la
> infografía**. Los documentos editables (`.docx`) y la carpeta de trabajo de la actividad quedan
> excluidos vía `.gitignore`.

---

## 💡 Hallazgos Principales

- **Desajuste `MAX_MONTO` vs. cromosoma**: `MAX_MONTO` está fijado en 10000, pero el cromosoma
  solo puede representar hasta 1910, invalidando buena parte del espacio de búsqueda nominal.
- **Ausencia de gradiente en región infactible**: la función de aptitud original no distingue
  entre soluciones "casi correctas" e "igual de incorrectas" cuando el monto es infactible,
  dejando al algoritmo genético sin dirección de búsqueda.
- **Penalización proporcional como solución**: al reemplazar la penalización binaria por una
  proporcional al error, la tasa de éxito pasó de **0% a 100%** en los montos de baja densidad de
  soluciones donde la función original fallaba sistemáticamente.
- **La mejora es de la función de aptitud, no de los hiperparámetros**: los experimentos B y C
  muestran que ajustar generaciones o tamaño de población no compensa la falta de gradiente; el
  cambio decisivo está en cómo se mide la aptitud, no en cuánto se itera.

---

## ▶️ Ejecución

1. Descomprimir `Codigo_Experimentos.zip`.
2. Compilar las clases Java contra la librería **JGAP**.
3. Ejecutar las clases `Experimento`, `ExperimentoComparativo` y `ExperimentoRango` para generar
   los CSV de resultados de los experimentos A-E.
4. Correr `graficas.py` (Python + matplotlib) para regenerar las 6 figuras a partir de los CSV.

---

## 🔍 Evidencias Incluidas en el Informe

<details>
<summary><b>📸 Ver detalle de evidencias</b></summary>

- 🗺️ Mapa conceptual ilustrado del artículo de algoritmos genéticos.
- 📊 Tablas de resultados experimentales (experimentos A-E).
- 🖼️ 6 figuras construidas a partir de datos reales de ejecución.
- 💻 Código fuente comentado con los hallazgos señalados directamente sobre la implementación.

</details>

---

## 🛠️ Herramientas Utilizadas

<div align="center">

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![JGAP](https://img.shields.io/badge/JGAP-Genetic_Algorithms-orange?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## 📂 Estructura del Proyecto

```
genetic-algorithm-jgap-analysis/
│
├── 📄 Desarrollo_Proyecto_Alejandro_De_Mendoza_Tovar.pdf   # Informe final
├── ☕ Codigo_Experimentos.zip                               # Clases Java + CSV + graficas.py
├── 📊 Figuras.zip                                           # 6 figuras experimentales
├── 🖼️ Infografia_Algoritmos_Geneticos.png                   # Mapa conceptual
├── ✉️ entrega_actividad2_algoritmos_geneticos.html          # Plantilla de entrega
└── 📄 README.md
```

---

## 👨‍💻 Autor

<div align="center">

**Alejandro De Mendoza**

Este trabajo fue desarrollado en el marco de la asignatura **Computación Bioinspirada**.

[![GitHub](https://img.shields.io/badge/GitHub-AlejoTechEngineer-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AlejoTechEngineer)

</div>

---

<div align="center">

### 🧬 *Del artículo a la evidencia: cuando el gradiente de la aptitud, y no solo el algoritmo, decide si la evolución encuentra la solución*

</div>
