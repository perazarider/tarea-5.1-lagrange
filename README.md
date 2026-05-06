# tarea-5.1-lagrange
#   Codigo que implementa la interpolacion de Lagrange 
#   para ajustar un conjunto de datos de deformación en una viga
#
#           Autor:
#   Rider Alberto Peraza Ortega
#   Version 1.0 : 06/05/2026
#

import numpy as np
import matplotlib.pyplot as plt

# Definición de los puntos de interpolación (posición vs deformación)
x_points = np.array([0.5, 1.0, 1.5, 2.0])   # posición (m)
y_points = np.array([1.2, 2.3, 3.7, 5.2])   # deformación (mm)

# Función de interpolación de Lagrange
def lagrange_interpolation(x, x_points, y_points):
    n = len(x_points)
    result = 0
    for i in range(n):
        term = y_points[i]
        for j in range(n):
            if i != j:
                term *= (x - x_points[j]) / (x_points[i] - x_points[j])
        result += term
    return result

# Punto a evaluar
x_eval = 1.25
y_eval = lagrange_interpolation(x_eval, x_points, y_points)

print(f"Deformación estimada en x = {x_eval} m: {y_eval:.4f} mm")

# Puntos para graficar la interpolación
x_values = np.linspace(min(x_points), max(x_points), 200)
y_values = [lagrange_interpolation(x, x_points, y_points) for x in x_values]

# Graficar los puntos y la interpolación
plt.figure(figsize=(8,5))
plt.plot(x_values, y_values, label="Polinomio de Lagrange", color="blue")
plt.scatter(x_points, y_points, color="red", label="Datos originales")
plt.scatter(x_eval, y_eval, color="green", marker="x", s=100, label=f"Interpolación en {x_eval} m")
plt.xlabel("Posición (m)")
plt.ylabel("Deformación (mm)")
plt.title("Interpolación de Lagrange - Deformación en la viga")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("deformacion_viga_lagrange.png")
plt.show()
