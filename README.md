# CSS Shapes Laboratory

##  Project Purpose

This repository demonstrates how geometric shapes can be created using different CSS techniques.

The goal is to understand:

- How rendering logic works
- How specific properties generate shapes
- How geometry is calculated inside the browser

This is not about copying shapes.
This is about understanding *why* they work.

---

##  Covered Techniques

### 1. Box Model Based Shapes
- Square
- Circle

Core properties:
- width
- height
- border-radius

---

### 2. Border-Based Shapes
- Triangle

Core concept:
A zero-sized element where borders create visible geometry.

---

### 3. Clip-Path Shapes
- Chevron

Core concept:
Clipping using coordinate-based polygon system.

---

### 4. Gradient-Based Patterns
- Repeating radial gradient

Core concept:
Distance from center defines color stops.
The last stop defines repeat length.

---

##  How To Experiment

1. Open `index.html`
2. Modify values inside `style.css`
3. Observe how geometry changes
4. Break it intentionally and analyze why

---

##  Educational Goal

Students should:

- Understand the box model deeply
- Understand how borders create shapes
- Understand coordinate systems in CSS
- Understand gradient distance calculation
- Be able to recreate UI shapes without images

---

##  Possible Extensions

- Add trapezoid
- Add hexagon
- Add mask examples
- Add SVG pattern comparison
- Add CSS variables for interactive control

---

##  Author Intent

This project is structured as a teaching laboratory.
Each example contains explanatory comments directly in CSS.

The focus is on clarity, not visual polish.