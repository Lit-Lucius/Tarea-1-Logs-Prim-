# Algoritmo de Prim: cola binomial vs. cola de Fibonacci

Implementación en C++ del algoritmo de Prim (árbol cobertor mínimo) con dos colas de prioridad hechas desde cero, más experimentos para comparar su rendimiento. Tarea 1 del curso CC4102.

## Tecnologías

C++17, Make y Python (NumPy, pandas, Matplotlib) para los gráficos.

## Cómo ejecutar

En Linux o WSL:

```bash
cd "Tarea1 Logs"
make clean   # borra el binario, los objetos y los CSV incluidos
make
./main SerieA          # una serie; sin argumentos corre las cuatro
python3 graficos.py    # usa los CSV; guarda los PNG en la carpeta actual
```

`graficos.py` solo grafica las series cuyo CSV exista. Más detalles en [`Tarea1 Logs/README.md`](Tarea1%20Logs/README.md).

## Resultados (Serie A)

Tiempo total promedio de 10 repeticiones, con |V| = 2^20 (`results_SerieA.csv`; depende del equipo usado):

| Aristas | Binomial (ms) | Fibonacci (ms) |
|---|---|---|
| 2^20 | 3918 | 2460 |
| 2^21 | 4905 | 3793 |
| 2^22 | 6027 | 4749 |
| 2^23 | 6853 | 5606 |
| 2^24 | 8401 | 7200 |
