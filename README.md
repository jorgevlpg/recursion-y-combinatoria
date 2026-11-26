# Recursión y Combinatoria

**Materia:** Lógica Matemática y Matemáticas Discretas, Universidad Iberoamericana CDMX (Otoño 2026)
**Alumno:** Jorge

## Contenido
- `Recursion_y_combinatoria.ipynb`: notebook de la clase con los algoritmos implementados en Python, ya ejecutado.

## Qué se implementó
1. **Factorial** recursivo: caso base `0! = 1! = 1` y caso recursivo `n! = n · (n-1)!`.
2. **Permutaciones** con DFS recursivo (`dfs_permutaciones`), siguiendo el pseudocódigo del notebook.
3. **Combinaciones** con DFS recursivo (`dfs_combinaciones`), eligiendo solo de `inicio` en adelante para no repetir.

Cada algoritmo se comprueba contra la librería estándar de Python (`math.factorial`, `itertools.permutations`, `itertools.combinations`) y contra las fórmulas `n!` y `n! / (r!(n-r)!)`.
