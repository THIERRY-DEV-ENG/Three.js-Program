# threejs-basic

A **minimal Three.js starter project** that demonstrates the core concepts of 3D rendering on the web using **pure Three.js** and **Visual Studio Code**.

This project is designed for beginners who want to clearly understand **how Three.js works under the hood** before moving to advanced setups like React Three Fiber.

---

## 🚀 What This Project Does

* Renders a **3D rotating cube** in the browser
* Uses the **core Three.js pipeline**:

  * Scene
  * Camera
  * Renderer
  * Geometry
  * Material
  * Mesh
  * Light
  * Animation loop

This is the foundation of **all Three.js applications**.

---

## 📁 Project Structure

```
threejs-basic/
│
├── index.html   # Entry point (HTML shell)
├── main.js      # Three.js logic (scene, camera, animation)
└── style.css    # Basic styling (fullscreen canvas)
```

---

## 🧠 Core Concepts Covered

* Three.js Scene setup
* Perspective Camera
* WebGL Renderer
* Basic Geometry (Box)
* Materials & Lighting
* Animation loop using `requestAnimationFrame`
* Responsive resizing

---

## 🛠️ Requirements

Make sure you have:

* **Visual Studio Code**
* A modern web browser (Chrome, Edge, Firefox)
* **Live Server** VS Code extension (recommended)

---

## ▶️ How to Run the Project

1. Open the project folder in **VS Code**
2. Install the **Live Server** extension (if not installed)
3. Right-click on `index.html`
4. Select **Open with Live Server**
5. Your browser will open and display a rotating 3D cube

---

## 📦 How Three.js Is Loaded

This project uses **ES Modules** via CDN:

```js
import * as THREE from 'https://unpkg.com/three@0.158.0/build/three.module.js'
```

No build tools or bundlers are required.

---

## 🧩 How the App Works (High-Level)

1. Create a **scene** (the 3D world)
2. Create a **camera** (the viewer)
3. Create a **renderer** (WebGL engine)
4. Add a **mesh** (geometry + material)
5. Add **light** for depth and realism
6. Animate objects inside a render loop

---

## ⚠️ Common Mistakes to Avoid

* Opening the HTML file directly without Live Server
* Forgetting `type="module"` in `index.html`
* Using too many lights (performance issues)
* Animating outside the render loop

---

## 🔜 Next Steps

After understanding this project, you can:

* Add mouse or scroll interaction
* Animate the camera instead of objects
* Load external 3D models (GLTF / GLB)
* Add smooth animations using GSAP
* Migrate to **React Three Fiber**

---

## 🎯 Goal of This Project

This project is not about flashy visuals.

It is about **clarity, fundamentals, and control** — the skills required to build **serious 3D web applications** that scale and last.

---

## 📜 License

This project is open for learning and experimentation.

---

Happy building 🚀
