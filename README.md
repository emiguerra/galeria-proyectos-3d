# Proyectos 3D — Taller de Interacción (Escuela de Diseño UDP, Examen 2026-2)

Galería web interactiva que muestra en 3D los proyectos de los estudiantes del taller.
Las piezas giran en una órbita central; al pasar el cursor sobre una se resalta y muestra su ficha
(título, integrantes y descripción).

## Uso
Abrir `index.html` (o la URL de GitHub Pages). Controles:
- **Arrastrar** para rotar la cámara · **scroll** para acercar.
- **Pausar giro** y **orientar piezas** (botones arriba a la derecha).

## Estructura
- `index.html` — la galería (three.js).
- `proyectos.json` — datos de cada proyecto (título, integrantes, descripción, color, rotación).
- `models/` — modelos 3D optimizados (`.glb`).

Hecho con [three.js](https://threejs.org).
