Development & Local AI
The creation and iteration process for this project was assisted by a locally run AI (Qwen Code 4B), helping with code writing, structure, and refinement.

v2.0+ Features
Window
Visuals: Frosted, transparent glass with rounded corners and the Segoe UI Variable font.

App theme: Follows Windows Light or Dark mode, including when changed externally (such as through Settings).
Dragging: Works from any free area of the window.
Closing: Close button (×) in the corner or the Esc key. Esc closes the color picker first, then the save dialog, and finally the window.
Small screens: Height adapts to the screen's work area with a thin scrollbar and mouse wheel support. The window shifts up automatically if an open element extends past the edge.
Subtitle: Shows the current theme on the Theme tab and the active effect on the Lights tab.

Theme Tab
Light and Dark buttons: Highlights the currently active mode.
Immediate apply: Writes both Windows theme Registry values (apps and system) and notifies the system to update right away.

Lights Tab
Brightness
Slider (0–100%): Applies live to the LEDs.
Fan indicator: Spins slowly at 0% and faster at 100%.
Presets
Built-in presets: Includes 5 presets: Ocean (Oceano), Sunset (Pôr do sol), Neon, Rainbow (Arco-íris), and White (Branco).
Live apply: Clicking a preset applies it to the LEDs immediately.
Auto-detection: Automatically highlights the active preset when the current state matches one of them.
Save current: Saves the active state. Overwrites the entry if the name already exists.
Right-click menu on a preset: Update with current colors or Delete.

Effects & Colors
Effects: Solid color (Cor sólida), Breathing (Respiração), Rainbow (Arco-íris), Wave (Onda), Wheel (Roda), and Gradient (Gradiente).
Color palette: 39 swatches covering vibrant, light, dark, and gray tones.
Custom picker (+): Opens a custom color picker with a hue ring, saturation/brightness triangle, and hex code below.
Primary color: Shown for all effects except Rainbow.
Secondary color: Shown for Wave, Wheel, and Gradient.
Effect speed (1–10): Shown for Breathing, Rainbow, Wave, and Wheel.
Live updates: Every change applies to the LEDs in real time.

Windows Synchronization
Read on open: Reads current Windows lighting settings when opening the tab, including accent color usage if enabled.
Apply behavior: Enables Dynamic Lighting and disables accent color usage when applying.
Registry scope: Writes to both the global key and per-device settings.

Window Edge Glow
Ambient border: Soft blurred glow matching the selected color and effect—static, pulsing, sliding, spinning, or gradient.
Shared controls: LED brightness and effect speed also drive this edge glow.

Extra Commands
Run from a terminal or shortcut using Tema.exe /command:
/trocar-cor: Swaps red and blue channels in case colors appear inverted on the LEDs.
/vidro: Toggles between clear glass (default) and system acrylic.
/diagnostico: Saves a diagnostico-luzes.txt file on the Desktop with the lighting Registry structure.
