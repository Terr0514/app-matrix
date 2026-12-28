# Clase Matrix

Programa de consola que implementa una clase **`Matrix`** con memoria dinámica: constructor parametrizado, **constructor de copia**, acceso y escritura de elementos (`GET`/`SET`), y **sobrecarga de operadores** (`*`, `*=`, `=`).

## Salida de ejemplo

```
5   5   5
5   5   5
5   5   5

8   8   8
8   8   8
8   8   8

120   120   120
120   120   120
120   120   120
```

## Cómo funciona

- La matriz se reserva dinámicamente como `float **Mat`.
- El **constructor de copia** crea una copia profunda (evita el problema de la doble liberación).
- El **destructor** libera cada fila y el arreglo de punteros.
- El `operator*` multiplica dos matrices; en el ejemplo, una matriz de 5's por una de 8's da 120 (5 · 8 · 3 columnas).

## Estructura del proyecto

```
app-matrix/
├── main.cpp
├── matrix.h/.cpp     # Clase Matrix
└── appMatrix.pro
```

## Requisitos

- C++ (consola)

## Compilar y ejecutar

```bash
g++ -std=c++11 main.cpp matrix.cpp -o matrix
./matrix
```

## Estado

Compila y ejecuta correctamente.

## Autor

Paco Woo — Práctica de la materia de **Graficación**.
