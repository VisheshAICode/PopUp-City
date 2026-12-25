# Pop-Up City

**I opened a book. A whole city stood up.**

A closed book lies on a wooden desk. It opens, and a paper city rises out of it, row by row: hills, a palace, a temple, a turning Ferris wheel, houses, a bridge with a little train, sailing boats. Then the paper sun turns over, there is a moon on its back, the windows light up and paper lanterns float into the night.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 12 folded paper rows with hinges, and a springy wobble when they stand up
- Every sheet is drawn by code: palace, temple, two streets of houses, a viaduct, a train, boats, trees, kites, birds and lanterns
- Real paper look: white cut edges, paper fibres, soft shadows between the layers, and sun that shines through the sheets
- Day and night: windows switch on one by one, warm lamps hide between the rows, and 44 lanterns lift off
- A macro lens effect, so the city looks like a small object on a real desk

## Technologies

Python, NumPy, ModernGL (OpenGL 3.3, GLSL), Pillow and pygame-ce. The paper was drawn with Cairo.

## Dependencies

Python 3.10 or newer, a graphics card that supports OpenGL 3.3, and the packages in `requirements.txt`.

## Installation

Unzip `PopUp_City.zip`, open a terminal in the `PopUp_City` folder and run:

```bash
pip install -r requirements.txt
```

## Run it

```bash
python main.py
```

| Option | What it does |
|---|---|
| `--size 1080 1112` | Window or picture size. A smaller size runs faster |
| `--frames out` | Save all 570 frames to the folder `out` |
| `--frames out --only 0 245 500` | Save only these frames |

The window has no sound: the music in the reel was made separately.

## Controls

| Control | What it does |
|---|---|
| `O` | Open the book again |
| `D` | Jump to the day |
| `N` | Jump to the night |
| `Space` | Pause |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `S` | Save a picture |
| `Esc` | Quit |

## Project structure

```
PopUp_City/
├── main.py            window, camera and controls
├── city.py            where every sheet stands and how it moves
├── cut.py             draws the paper sheets (optional)
├── studio.py          paper, sun, lamps, desk and lens
├── paper/             the finished sheets
├── requirements.txt
└── README.md
```

## How it works

1. `cut.py` draws every sheet as a picture with a transparent background, plus a second "glow" picture that marks the windows.
2. `city.py` puts each sheet on a hinge. The angle goes from flat to upright on a spring curve.
3. `studio.py` draws each sheet four times, a hair apart. The inner copies are white, and that is what you see as the paper edge.
4. At night, ten hidden lamps and the nearest lanterns light the paper around them.

## Make it yours

- Your own book title: the function `book` in `cut.py`
- Colours: the palette `LAV, LILAC, PINK, PEACH ...` in `cut.py`
- Order and timing: the list `ROWS` in `city.py`
- After a change in `cut.py`: `pip install cairocffi`, then `python cut.py`
