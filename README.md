# Breeze Light Fluorescent Yellow Cursor Theme

Recolored the KDE **Breeze Light** cursor theme so the pointer body became a
high-visibility fluorescent yellow, while keeping the dark Breeze outline, the
anti-aliasing and the accent colors intact.

<img style="align: center" src="social-preview.png" alt="logo for cursor theme." width=75%>
<img src="contact-sheet.png" alt="image showing what the modified cusor theme looks like." width=50%>



## What was done

Breeze ships the same cursor twice:

| directory            | format                              | used by                       |
|----------------------|-------------------------------------|-------------------------------|
| `cursors_scalable/`  | SVG (resolution independent)        | Plasma 6 / Qt 6.8+            |
| `cursors/`           | XCursor bitmaps (11 sizes, 12–72 px)| X11, XWayland, everything else |

Both were recolored, so the yellow pointer looks identical everywhere.

**SVG:** every `fill="#fff"` / `stop-color="#fff"` was changed to the yellow.

**XCursor:**

* the pixel format is **0xAARRGGBB, premultiplied alpha** — each pixel was
  unpremultiplied, recolored and re-multiplied, otherwise semi-transparent edge
  pixels came out washed out;
* the alpha channel was left **byte-for-byte identical**, so anti-aliasing and
  the hot spot are untouched;
* only the *light* part of each pixel was recolored. Dark pixels (the shadow /
  outline that makes Breeze visible) and saturated accent colors were left
  alone;
* file headers, image tables, offsets, sizes and animated frame delays were never
  modified — the result is byte-compatible with the original except for pixel
  color.

## Installing

```bash
mkdir -p ~/.local/share/icons
cp -r Breeze_Light_Yellow ~/.local/share/icons/
plasma-apply-cursortheme Breeze_Light_Yellow      # or pick it in System Settings
```

Or install `Breeze_Light_Yellow.tar.gz` from
**System Settings → Pointer Theme → Install from File…**

System Settings → search for **"Pointer Theme"** → pick *Breeze Light Yellow*.
If already-running apps do not update, log out and back in.

To go back: `plasma-apply-cursortheme Breeze` (or delete the folder).

## Acknowledgements

This theme is a derivative of [KDE's Breeze theme](https://github.com/KDE/breeze).

This theme's recoloring and packaging work was assisted by a local llm (Qwen4).
