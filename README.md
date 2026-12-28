<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-still.webp">
  <img src="assets/hero.webp" width="100%" alt="Erke Samal, written in golden pins that stand above a field of blue pins moving in waves.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/desk-still.webp">
  <img src="assets/desk.webp" width="100%" alt="A desk with a lamp, a stack of four books, an old laptop with the step response of a motor on the screen, a microscope and a robot arm that draws a curve in a notebook.">
</picture>

I like real problems with real users, especially where software, hardware and physics meet. I learn best from problems, including the hard ones.

## Why I don't call myself an engineer yet

I want to become an engineer, and I am careful with that word.

I find it hard to use for myself, or for anyone, without deep education and really difficult work behind it. A lot of what gets called engineering is putting ready parts together. I do that too, and it is useful, but it is not what I mean.

What I mean is someone who knows why a thing holds, not only that it holds. Someone who can start from the physics, do the maths, build it, and then answer for it when other people depend on it. Someone who can say where it will break before it does.

I am not there. So I treat the word as a bar and not as a title: I study the parts I don't understand, I take problems that are too hard for me, and I try to finish things that real people use. When I have built something truly difficult and can explain it down to the bottom, I will think about the word again.

## Under the lid

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cpu3d-still.webp">
  <img src="assets/cpu3d.webp" width="90%" alt="A 3D processor on a motherboard that opens in the air: heat spreader, cores and cache, substrate, gold contacts, memory.">
</picture>
</p>

I want to know what happens all the way down, past the metal lid. So here is the same processor again, cut in half, and one subtraction followed to the bottom.

<p align="center">
<img src="assets/cpu.svg" width="100%" alt="A section drawing of a processor in its socket. Below it, one subtraction is followed from C++ to machine code, logic gates, a circuit of four transistors and the electrons in one of them.">
</p>

It goes from the line of C++ to the bytes the compiler really makes from it, the gates that subtract one bit, the four transistors inside a gate, and the electrons that move when the voltage says so. In (c), b arrives inverted and the first c is 1: that is how adding becomes subtracting.

## One machine, one subject

At school these are separate lessons. In a machine they are one thing, and it stops working if you take any of them out.

<p align="center">
<img src="assets/machine.svg" width="100%" alt="A blueprint of a robot arm that carries a gear to a shaft. On the right: the gear as a camera sees it, a table with the angle and torque of this moment, the motor current and the step response of a joint.">
</p>

The robot has to put one missing gear in its place. The camera sees some pixels, and a neural network has to say "this is a gear". Now the robot knows what and where, but not how to reach it. That is a triangle: two sides are its own links, the third is the distance, and the angle of the elbow comes out.

```math
\cos\gamma = \frac{L_1^2 + L_2^2 - d^2}{2 L_1 L_2}
```

An angle is still only a number. To hold the gear there, the motor has to push against its weight, and the further the arm reaches, the harder it gets. Torque in a motor comes from current, so the physics question turns into an electronics question.

```math
\tau = m g \, r = k_t I
```

The arm never lands exactly where it should. It measures the error, corrects it, and does this again many times a second.

```math
u(t) = K_p \, e + K_i \int e \, dt + K_d \, \frac{de}{dt}
```

Engineering is the part that makes all of this work together, on a real table, with real parts that are never perfect.

## One signal, all the way through

The same idea without the table. Follow one movement from left to right.

<p align="center">
<img src="assets/chain.svg" width="100%" alt="A plate in the style of an old engraving. A point on a circle draws a wave, the wave becomes samples, the samples pass a small network, and a robot arm moves in a circle.">
</p>

A point goes around a circle, and its height draws a sine. The sine is a wave, the same maths for sound, light and radio. A chip measures the wave many times a second and turns it into numbers. A network multiplies those numbers by its weights and bends the result a little, layer after layer. What comes out tells a motor how to turn, and the arm goes around a circle again.

I like that nothing in this chain is magic. Every step is something a person can learn.

## Maqros

My C++ and math books are mostly PDF and DjVu, and the reader I liked was made mainly for EPUB. So I made a website that opens all of them and keeps my notes in one place, ready for Obsidian and Anki.

<p align="center">
  <a href="https://github.com/Erke-Samal/Maqros">
    <picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/maqros-still.webp">
  <img src="assets/maqros.webp" width="100%" alt="Maqros open on an old laptop, next to a stack of books: the library, an EPUB with a highlight, and PDF pages with formulas and figures.">
</picture>
  </a>
</p>

The desk is a 3D scene. The laptop shows real screenshots of the app.

- It opens EPUB, PDF and DjVu in the browser and remembers the page.
- Highlights and notes export to Obsidian, Markdown and Anki.
- Books are stored in 4 MB parts, and an upload either finishes completely or leaves nothing behind.
- Reading statistics are counted in SQL that I can open and read, without an ORM.

`React 19` `Vite` `Node.js` `Express 5` `PostgreSQL` `foliate-js` `PDF.js` `DjVu.js`

[Code and screenshots](https://github.com/Erke-Samal/Maqros) · [How it works inside](https://github.com/Erke-Samal/Maqros/blob/main/docs/ARCHITECTURE.md)

## A game about the modern world

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/war-still.webp">
  <img src="assets/war.webp" width="100%" alt="A table with a relief map of Europe and Asia, flags of many countries on pins, wooden unit blocks, a red front line, cargo ships and a signed treaty.">
</picture>
</p>

A grand strategy game that starts on 1 January 2027 and has no script after that. You are not a country, you are a person: the president of Kazakhstan. The rest of the world is on the same map with its own interests. You trade with it, sign treaties, and sometimes you have to fight. You can lose power and the game goes on.

The enemy on the map above is invented, and so is its front line.

I started it because I wanted a strategy game where things are connected. A decision about prices should reach families, then the news, then the next election. Any number on the screen should answer one question: *why?*

### How it is put together

<p align="center">
<img src="assets/arch.svg" width="100%" alt="A flowchart of how the game is put together: the window and the console on top, the world in the middle, data files below. Solid lines are built, dashed lines are only designed.">
</p>

- **The world** is a C++ library that holds the whole simulation and knows nothing about graphics. It can be tested without a window, and a test fails if anyone mixes the two.
- **The window** draws the world and sends commands, but never changes anything itself. So the screen can be rewritten without touching the rules.
- **Commands** are small records of every action, by a player or by a computer country. They give replays, a chronicle of your story, and the same rules for everybody.
- **Fixed ticks** move time one hour at a time, with whole numbers only and one seed for chance. The same game run twice ends in exactly the same world, so a bug can be repeated.
- **A log of causes** remembers what caused every change. This is what answers "why?".
- **Data files** hold countries, goods, laws and units, so new content needs no new build.
- **The console** runs the same world with no window at all: fifty years of history as a test of speed and common sense.

It is early. Solid lines in the drawing are in place: the separate core, the window, the console, the texts and the tests. Dashed lines are the design I am building towards. It is also my way to learn C++ properly.

`C++20` `CMake` `vcpkg` `SDL3` `Dear ImGui` `TOML` `doctest`

## Private projects

These are closed for now, so there are no names here.

**Research on language models**, with a co-author. Most of it is measuring honestly: is the difference real, or is it noise?<br>
`Python` `NumPy` `pandas` `SciPy` `statsmodels` `Jupyter`

**A matching service** that runs day and night. Two texts become two arrows, and the angle between them says how similar they are.<br>
`C++20` `CMake` `SQLite` `systemd` `GitHub Actions`

**A drone for fields**, on paper and in calculations so far. Healthy leaves reflect a lot of near-infrared light, so one fraction shows where plants are in trouble.<br>
`Python` `Monte Carlo` `CAD` `ArduPilot` `Pixhawk`

**A robotics course** around one small robot. Every part is explained by the physics behind it: current, torque, sound, feedback.<br>
`Arduino` `L298N` `HC-SR04` `PWM` `PID`

## Toolbox

| | I have built with | I have met or am studying |
| :-- | :-- | :-- |
| **Languages** | C++, Python, JavaScript, TypeScript, SQL, Bash | Assembly |
| **Web** | React, Vite, Node.js, Express | UX/UI |
| **Data** | PostgreSQL, SQLite, NumPy, pandas, SciPy | statistics, calibration |
| **AI** | LLM APIs, tokenizers | PyTorch, CUDA |
| **Systems** | Linux, CMake, vcpkg, Docker, systemd, GitHub Actions | computer architecture, cybersecurity |
| **Electronics and robots** | Arduino, motor drivers, ultrasonic sensors | ArduPilot, Pixhawk, PID control, CAD |
| **Maths** | | discrete maths, algebra, analysis, geometry, olympiad problems |

---

<sub>**Pictures.** The desk, the laptop and the map table are ray traced in a browser with [three.js](https://threejs.org) and [three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer). Objects, textures and light: [Poly Haven](https://polyhaven.com), CC0. Robot: Franka Emika Panda from [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie), Apache-2.0, also turned into the line drawings. Borders: UN Geospatial. The boundaries and names shown on the map do not imply official endorsement or acceptance by the United Nations. Relief, rivers and cities: Natural Earth. Flags: Wikimedia Commons. Paper: [ambientCG](https://ambientcg.com), CC0. Fonts: Old Standard, osifont, Nimbus.</sub>
