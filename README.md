# mandel

A small Java Swing explorer for the Mandelbrot set. Move the sliders and the picture redraws.

## Run it

You need a JDK (any recent version).

```
javac *.java
java mandelbrot
```

## Controls

The window shows a 1200 × 900 render with five sliders beside it.

| Slider | What it does |
| --- | --- |
| Real, Complex | Set the starting value `z₀` of the iteration, from -2 to 2. At 0 and 0 you get the classic Mandelbrot set. Other values give related fractals. |
| X offset, Y offset | Pan the view. |
| Zoom | Scale the view. Lower values zoom in. |

## How it works

Each pixel is mapped to a point `c` in the complex plane. The program iterates `z → z² + c` up to 150 times, starting from the `z₀` set by the sliders, and stops early once `|z|` passes 2. The number of iterations that were left over becomes the pixel's grey level, so points that never escape (the set itself) are drawn black. A red mark shows the origin.

[`Complex.java`](Complex.java) is a minimal mutable complex number (add, square, magnitude). [`mandelbrot.java`](mandelbrot.java) holds the window, the sliders and the rendering loop.

## Limitations

The image is rendered one pixel at a time on the main thread and the whole frame redraws on every slider change, so dragging a slider can feel slow.
