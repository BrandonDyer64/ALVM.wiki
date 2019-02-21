### `OpenWindow(title: string, width: int, height: int)`

### `SetMSAA(samples: int)`
Sets the samples to be used for anti-aliasing. 0 means no anti aliasing. Default is 4.

### `IsWindowOpen(): bool`

### `CreateRaster(scale: int)`
Initializes a raster to be used with `SetColor` and `DrawRaster`

### `SetProjection(left: double, right: double, bottom: double, top: double)`
Sets the orthographic projection of the window. Must be called before `OpenWindow`

### `DrawRect(x, y, width, height, red, green, blue)`
Draws a rectangle to the canvas. If no custom projection is used then (0,0) is the top left of the screen and one unit is one pixel

### `DrawLine(x1, y1, x2, y2, red, green, blue)`
Draws a line from point 1 to point 2.

### `DrawRaster()`
Draws the raster to the canvas

### `Clear()`
Clears the canvas. This should be called at the beginning of a frame

### `Display()`
Displays the canvas to the screen

## Example

### Rectangle

```angelscript
void Main() {
  // Create window
  Canvas::OpenWindow("Hello, World!", 1280, 720);
  // Main loop
  while(Canvas::IsWindowOpen()) {
    // Render
    Canvas::Clear();
    Canvas::DrawRect(320, 180, 640, 360, 1.0, 1.0, 1.0);
    Canvas::Display();
  }
}
```