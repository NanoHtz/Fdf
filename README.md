<!-- ===================== BANNER ===================== -->
<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/fdf/banner.svg" alt="Fdf banner">
</p>

<p align="center"><i>🗺️ FdF — Visualizador de mapas de alturas en 3D con proyección isométrica usando MiniLibX, algoritmo de Bresenham, zoom, rotaciones y gradientes de color.</i></p>

<p align="center">
    <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/fdf/fdf.gif"
       alt="Demostración del proyecto FdF" width="800">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/125.png" alt="fdf nota" height="120">
</p>

---

## Índice
- [Resumen](#resumen)
- [¿Para qué?](#para-que)
- [Explicación](#explicacion)
- [Compilación](#compilacion)
- [Uso](#uso)
- [Controles](#controles)
- [Pruebas](#salida)

---
<a id="resumen"></a>
## ✅ Resumen del proyecto<br>

**FdF** carga un **mapa de alturas** (`.fdf`) y lo renderiza en una **ventana** usando **MiniLibX**.  
Cada número del fichero representa la altitud (`z`) de un punto en una malla regular; opcionalmente, cada punto puede tener un **color** en hexadecimal (`z,0xRRGGBB`).  
El programa dibuja los **segmentos** entre puntos adyacentes con **Bresenham** y, en la parte bonus, permite **interacción**: zoom, rotación, traslación, escala de alturas, cambio de vista, paletas de color y rotación automática.

> Este proyecto sigue la **Norma oficial de 42** para estilo en C (Norminette).
> En todos los proyectos de 42, el uso de la gran mayoría de bibliotecas está prohibido, siendo nuestro propio desarrollo libft el sustituto de las funciones básicas.
> - Código legible.
> - Funciones pequeñas (<25 líneas).
> - 4 parámetros por función.
> - Nombres claros en `snake_case` y en inglés.
> - 1 responsabilidad por función.
> - Variables declaradas al inicio del bloque (máximo 5 por función).

---

<a id="para-que"></a>
## 🧩 ¿Para qué?

**¿Qué se aprende?**
- **Algoritmos clásicos**: **Bresenham** para líneas y proyección **isométrica**.
- **Transformaciones geométricas**: rotaciones/traslaciones/escalados en 3D.
- **Parsing robusto**: lectura de ficheros `.fdf`, validación y manejo de colores (`0xRRGGBB`).
- **Diseño de engine** sencillo: doble buffer, *repaint* tras eventos, separación de estado y vista.

---

<a id="explicacion"></a>
<details>
  <summary><h3>📝 Explicación</h3></summary>

**Qué hace por dentro (a alto nivel):**
- **Lee el mapa**: convierte el mapa en una única línea, cambiando los `\n` por espacios; cada número es una altura (`z`) y, opcionalmente, lleva su propio color.
- **Prepara la escena**: centra la malla, aplica un **zoom** y una **escala de alturas** para que sea visible.
- **Coloca la cámara**: rota el modelo y aplica la **proyección isométrica** para verlo “en 3D”.
- **Traza líneas**: une cada punto con sus vecinos usando un algoritmo entero (Bresenham), evitando dientes de sierra y sin usar *floats*.
- **Pinta en una imagen**: dibuja todo en memoria y luego lo vuelca a la ventana (sin parpadeos).
- **Responde al usuario**: el teclado permite mover, rotar, hacer zoom, cambiar la vista o el color.

**Conceptos que pone en práctica:**
- **Geometría básica**: traslaciones, escalados y rotaciones.
- **Proyección**: cómo pasar de 3D a 2D de forma estable y legible.
- **Rasterización**: dibujar segmentos con precisión y rendimiento.
- **Diseño simple de engine**: separar datos, vista y eventos.

**Resultado esperado:**  
Un mapa legible, estable, con controles básicos para explorar el relieve y con colores que ayuden a interpretar alturas. Es una herramienta didáctica y una buena carta de presentación de tus bases en C y gráficos.

</details>

---


<a id="compilacion"></a>
## 🛠️ Descarga y Compilación
⬇️ Descarga
```bash
git clone https://github.com/NanoHtz/fdf.git
cd fdf
```
La libft y get_next_line ya vienen incluidas en `Inc/`. Solo necesitas la **MiniLibX** de 42 Paris en la raíz del proyecto:
```bash
git clone https://github.com/42paris/minilibx-linux.git
make -C minilibx-linux
```
🏗️ Makefile
```bash
make          # compila ./fdf
make bonus    # compila ./fdf con los controles bonus
make clean    # borra .o
make fclean   # borra .o y binarios
make re       # recompila desde cero
```

<a id="uso"></a>
## ▶️ Uso
Utiliza el formato `./fdf` + ruta al mapa:
```bash
./fdf maps/42.fdf
./fdf maps/MGDS_HIMALAYA_OCEAN1_S.fdf
```
Tienes muchos mapas de ejemplo en `maps/`, incluidos algunos incorrectos (`empty_map.fdf`, `invalid_numbers.fdf`, `letters.fdf`…) para probar los errores.

<a id="controles"></a>
## 🎮 Controles (bonus)

| Acción | Teclas |
|--------|--------|
| Mover | `←` `→` `↑` `↓` |
| Zoom | `Z` / `X` |
| Rotar en X | `W` / `S` |
| Rotar en Y | `A` / `D` |
| Escala de alturas | `K` / `J` |
| Cambiar paleta de color | `N` |
| Vista sin proyección isométrica | `T` |
| Rotación automática | `Espacio` |
| Reiniciar vista | `R` |
| Salir | `Esc` o cerrar la ventana |

<a id="salida"></a>
## 🧪 Pruebas
Comprueba que no hay fugas, también con los mapas incorrectos:
```bash
valgrind --leak-check=full --show-leak-kinds=all ./fdf maps/42.fdf
```
