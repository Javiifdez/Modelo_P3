# Simulación de Evacuación — Edificio G (UFV)

Proyecto de simulación de evacuación por incendio mediante Discrete Event Simulation (DES) en MATLAB/SimEvents.

## Archivos

- **`Modelo_completo.slx`** — Modelo Simulink principal. Contiene los subsistemas de cada planta (P-1, P0, P1, P2, entrepiso y pasarela) con las entidades, servidores, colas y rutas de evacuación.
- **`init_escenarios.mlx`** — Script de inicialización. Define el número de ocupantes por zona según el escenario seleccionado. Debe ejecutarse antes de lanzar la simulación.

## Cómo ejecutar

1. Abrir MATLAB 2025b y navegar hasta la carpeta del proyecto.
2. Ejecutar `init_escenarios.mlx` y establecer la variable `E` al escenario deseado (1, 2, 3 o 4).
3. Abrir y ejecutar `evacuacion_edificioG.slx`.
4. Los tiempos de evacuación por salida se registran en el **Simulation Data Inspector**.

## Escenarios

| `E` | Descripción |
|:---:|---|
| 1 | Día normal (mañana) |
| 2 | Baja afluencia |
| 3 | Puertas abiertas |
| 4 | Puertas cerradas |
