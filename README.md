# Benchmark de Algoritmos de Ordenamiento

**Curso:** Diseño de Algoritmos y Sistemas — Unidad 2  
**Actividad:** Post-Contenido 1  
**Programa:** Ingeniería de Sistemas — Universidad de Santander (UDES)  
**Año:** 2026

---

## Descripción del experimento

Se valida empíricamente la complejidad teórica de tres algoritmos de
ordenamiento mediante mediciones con Java Microbenchmark Harness (JMH).
Se analiza la razón de crecimiento T(2n)/T(n) para confirmar el orden
asintótico de cada algoritmo y se identifican discrepancias entre el
modelo teórico y el comportamiento real debidas a efectos de compilación
JIT, localidad de caché y calentamiento de la JVM.

Los algoritmos evaluados son:

- **InsertionSort** — complejidad teórica Θ(n²)
- **MergeSort** — complejidad teórica Θ(n log n)
- **HeapSort** — complejidad teórica Θ(n log n)

---

## Requisitos

- Java 17+ (OpenJDK o GraalVM)
- Maven 3.8+

Verificar instalación:

```bash
java --version
mvn --version
```

---

## Instrucciones de build y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/<usuario>/castellanos-post1-u2.git
cd castellanos-post1-u2/sorting-benchmark

# 2. Compilar y empaquetar
mvn clean package -q

# 3. Ejecutar benchmarks (aprox. 15-20 min)
java -jar target/sorting-benchmark-1.0.0.jar -rf json -rff resultados.json

# 4. Los resultados quedan en resultados.json y en results/resultados.csv
```

---

## Resultados medidos

Tiempos promedio en microsegundos (μs/op), 20 muestras por configuración
(2 forks × 10 iteraciones), error relativo < 10%.

| n     | InsertionSort (μs) | MergeSort (μs) | HeapSort (μs) |
| ----- | ------------------ | -------------- | ------------- |
| 500   | 16.779             | 12.644         | 7.383         |
| 1000  | 55.248             | 29.054         | 18.486        |
| 2000  | 213.515            | 78.927         | 79.763        |
| 4000  | 883.826            | 230.413        | 207.959       |
| 8000  | 3235.550           | 545.765        | 471.214       |
| 16000 | 13440.452          | 1228.393       | 1035.668      |

---

## Análisis de razones T(2n)/T(n)

| n → 2n       | Razón IS | Pred. O(n²) | Razón MS | Razón HS | Pred. O(n log n) |
| ------------ | -------- | ----------- | -------- | -------- | ---------------- |
| 500 → 1000   | 3.29     | 4.0         | 2.30     | 2.50     | ≈2.10            |
| 1000 → 2000  | 3.86     | 4.0         | 2.72     | 4.31     | ≈2.10            |
| 2000 → 4000  | 4.14     | 4.0         | 2.92     | 2.61     | ≈2.05            |
| 4000 → 8000  | 3.66     | 4.0         | 2.37     | 2.27     | ≈2.05            |
| 8000 → 16000 | 4.15     | 4.0         | 2.25     | 2.20     | ≈2.03            |

### Análisis por algoritmo

**InsertionSort (O(n²)):**  
Las razones T(2n)/T(n) oscilan entre 3.29 y 4.15, convergiendo hacia el
valor teórico de 4.0 a medida que n crece. Las desviaciones observadas
para n pequeño (3.29 en el par 500→1000) se explican por el efecto de
calentamiento del compilador JIT: para arrays pequeños, el JIT aún no ha
optimizado completamente el bytecode, lo que introduce variabilidad en
los tiempos. A partir de n = 2000 las razones se estabilizan alrededor
de 4.0, confirmando empíricamente la complejidad Θ(n²).

**MergeSort (O(n log n)):**  
Las razones convergen desde 2.30 hacia 2.25, en línea con la predicción
teórica de 2 + 2/log(n) que tiende a 2 desde arriba. La razón elevada
de 2.72 en el par 1000→2000 se atribuye a efectos del recolector de
basura (GC) de la JVM: MergeSort reserva arrays auxiliares en cada
llamada recursiva, lo que genera presión sobre el heap y puede provocar
pausas de GC que inflan el tiempo medido puntualmente. Para n ≥ 4000
las razones se estabilizan y confirman O(n log n).

**HeapSort (O(n log n)):**  
Las razones presentan mayor variabilidad (2.50, 4.31, 2.61, 2.27, 2.20)
que MergeSort para los mismos valores de n. La razón anómala de 4.31 en
el par 1000→2000 indica una transición de comportamiento relacionada con
el tamaño de la caché L2: cuando el array supera el tamaño de caché,
HeapSort comienza a generar fallos de caché frecuentes por sus accesos
no secuenciales a posiciones 2i+1 y 2i+2. Para n ≥ 4000 las razones
convergen a valores entre 2.20 y 2.27, confirmando O(n log n).

---

## Análisis de constantes ocultas: MergeSort vs HeapSort

Ambos algoritmos son Θ(n log n), pero para n = 16000 los tiempos
absolutos difieren:

| Algoritmo | T(16000) μs | Factor relativo |
| --------- | ----------- | --------------- |
| HeapSort  | 1035.668    | 1.0x (base)     |
| MergeSort | 1228.393    | 1.19x más lento |

Contrario a lo esperado en hardware de escritorio moderno, HeapSort
resultó ligeramente más rápido que MergeSort para este conjunto de
datos. Esto se atribuye a que la JVM optimizó agresivamente los accesos
al heap mediante compilación JIT, reduciendo el impacto de los fallos
de caché. MergeSort, al reservar arrays auxiliares en cada llamada
recursiva, genera mayor presión sobre el recolector de basura, lo que
introduce latencia adicional que supera la penalización de caché de
HeapSort para este tamaño de n. La notación asintótica O(n log n) no
captura estas diferencias porque abstrae las constantes multiplicativas
y los costos de gestión de memoria.

---

## Conclusión: selección de algoritmo según n

| Rango de n     | Algoritmo recomendado | Justificación                                                   |
| -------------- | --------------------- | --------------------------------------------------------------- |
| n < 500        | InsertionSort         | Overhead mínimo, eficiente para arrays casi ordenados           |
| 500 ≤ n < 8000 | HeapSort              | O(n log n) con O(1) espacio, sin presión de GC                  |
| n ≥ 8000       | HeapSort / MergeSort  | Ambos equivalentes; preferir HeapSort si la memoria es limitada |

Para uso general en producción se recomienda `Arrays.sort()` de la
biblioteca estándar de Java, que implementa TimSort (híbrido de
MergeSort e InsertionSort) con optimizaciones adicionales de la JVM.
