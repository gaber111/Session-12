![Session 12 – CSS Transform, Transition and Animation](banner.jpg)

# Session 12 – CSS Transform, Transition and Animation

**A demo page for transforms, transitions and keyframe animations, built on the reference image.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-12/](https://gaber111.github.io/Session-12/)

## 📖 1. Project Overview

This session was about motion in CSS. The reference image from the lecture is used as the subject, and each effect is applied to it in its own labelled block so the results can be compared side by side.

There are three separate ideas on the page: `transform` for moving, scaling and rotating an element, `transition` for animating a change between two states, and `@keyframes` plus `animation` for a loop that runs on its own.

## 📁 2. Project Structure

```text
📦 Session-12
 ┣ 📜 NOTES.pdf
 ┣ 📜 OUTPUT.pdf
 ┣ 📜 index.html
 ┣ 📂 css/
 ┃ ┗ 📜 style.css
 ┣ 📂 img/
 ┃ ┗ 📜 t.png
```

### File Description

| File / Folder | Description |
| --- | --- |
| `NOTES.pdf` | Written notes for the session. |
| `OUTPUT.pdf` | Rendered output of the page. |
| `index.html` | Page markup. |
| `css/` | Stylesheets. |
| `img/` | Images used by the page. |

## 🛠️ 3. Concepts Used

### 3.1 2D transforms

Transforms change an element without touching the layout: it can be scaled, rotated, skewed or moved, and the elements around it stay where they are.

| Tag / Property | Description |
| --- | --- |
| `transform` | Applies the transform function list. |
| `scale() / rotate() / translate()` | The functions used on the page. |

```css
@keyframes sayed {
    0%   { transform: translate(0, 0); }
```

### 3.2 Keyframe animations

`@keyframes` defines the steps of an animation, and `animation` attaches it to an element with a duration and a repeat count.

| Tag / Property | Description |
| --- | --- |
| `@keyframes` | Declares the animation steps. |
| `animation` | Runs the keyframes on the element. |

```css
@keyframes sayed {
    0%   { transform: translate(0, 0); }
```

### 3.3 Pausing an animation

The animated element can be paused from CSS with `animation-play-state`, which is what the hover state on the page uses.

| Tag / Property | Description |
| --- | --- |
| `animation-play-state` | `running` or `paused`. |
| `:hover` | Starts and stops the animation. |

```css
.play-state {
    animation: grow 2s linear infinite;
    animation-play-state: paused;
}
```

### 3.4 Transitions

A transition animates a property change between two states, such as a hover, instead of snapping to the new value.

| Tag / Property | Description |
| --- | --- |
| `transition` | The property, duration and easing. |
| `:hover` | The state that triggers the change. |

```css
/* start transform + transition */
.t-translate,
.t-scale,
.t-mirror,
.t-rotate,
.t-skew {
    transition: 1s;
}
```

## ✅ 4. What I Learned

- The difference between a transition and an animation.
- Writing keyframes and controlling them from a hover state.
- That transforms do not move the surrounding layout.
- How easing changes the feel of the same motion.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure |
| CSS3 | transform, transition, @keyframes |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | ![Mobile](mobile.jpg) |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
