# AR & VR Web Experiences with A-Frame and AR.js

Semester assignment on **Augmented Reality (AR)** and **Virtual Reality (VR)** in the browser.
It contains:

1. An **AR scanner** that recognizes printed or on-screen markers through the webcam and
   shows 3D content, a video and a 3D model on top of them.
2. A **VR scene** that can be explored in the browser: a forest environment with animated,
   textured objects and background sound.
3. A **Unity** part (graphical environment).

> A large part of the starting code was provided by the course instructor.

![A-Frame](https://img.shields.io/badge/A--Frame-WebVR-EF2D5E)
![AR.js](https://img.shields.io/badge/AR.js-1.7.7-blue)
![Unity](https://img.shields.io/badge/Unity-3D-black?logo=unity)
![Status](https://img.shields.io/badge/status-coursework-lightgrey)

## Table of Contents

- [Technologies](#technologies)
- [Repository Structure](#repository-structure)
- [Part 1a – Augmented Reality](#part-1a--augmented-reality)
- [Part 1b – Virtual Reality](#part-1b--virtual-reality)
- [Part 2 – Unity](#part-2--unity)
- [Getting Started](#getting-started)
- [Known Issues](#known-issues)
- [Author](#author)

## Technologies

- **[A-Frame](https://aframe.io/)** 0.9.2 (AR) and 1.3.0 (VR): HTML-based framework for 3D/VR scenes
- **[AR.js](https://ar-js-org.github.io/AR.js-Docs/)** 1.7.7: marker-based augmented reality in the browser
- **aframe-extras** (model loaders and animation mixer), **aframe-event-set-component**,
  **aframe-environment-component** and **aframe-teleport-controls**
- **HTML / JavaScript**
- **Unity** for the graphical environment
- A local web server such as **XAMPP**

## Repository Structure

```
.
├── ar_scanner.html                     # AR scene: scans the markers and shows the content
├── ar_markers.html                     # Page that displays the markers to be scanned
├── WEB-VR.html                         # VR scene (forest environment, animated objects, sound)
│
├── pattern-panathinaikosarisgod-1664835586.patt   # Marker pattern files used by AR.js
├── pattern-j.patt
├── pattern-tsagiera.patt
├── pattern-biblio.patt
│
├── panathinaikosarisgod-1664835586     # Marker image (JPEG)
├── j.jpg                               # Marker image
├── tsagiera.jpg                        # Marker image
├── biblio.png                          # Marker image
│
├── Quantstamp12SecondVideo.mp4         # Sample video
├── click.ogg                           # Click sound effect
├── armchair.jpg                        # Sample image of a marker on an armchair
├── city.jpg                            # 360° city panorama
├── download.jpg, download__1_.jpg,     # Textures (metal frame, stripes, wood, bricks)
│   images.jpg, images__1_.jpg
├── ergasia2.unity                      # Unity scene (Part 2)
└── README.md
```

## Part 1a – Augmented Reality

`ar_scanner.html` uses the webcam to detect markers. `ar_markers.html` lists the marker
images, so that one device can display them while another scans them.

| Marker | Pattern file | What it shows |
|--------|--------------|---------------|
| `panathinaikosarisgod-1664835586` | `pattern-panathinaikosarisgod-1664835586.patt` | A semi-transparent box containing a rotating torus knot |
| `j.jpg` | `pattern-j.patt` | A video. A custom `vidhandler` component plays it when the marker is visible and pauses it when the marker is lost |
| Hiro (built-in preset) | – | An animated 3D glTF model |

Notes:

- `ar_markers.html` presents `tsagiera.jpg` as the marker for the 3D model, but `ar_scanner.html`
  currently attaches the model to the **Hiro** marker. `pattern-tsagiera.patt` is ready for this.
- `pattern-biblio.patt` and `biblio.png` are not used by the current scene.
- A click handler starts the video, which is required on iOS.

## Part 1b – Virtual Reality

`WEB-VR.html` is an A-Frame scene with:

- a **forest** environment with fog (`aframe-environment-component`),
- three **animated objects** (a box, a cone and a cylinder) that slide back and forth and carry image textures,
- a **hover effect** that changes the opacity of the objects when the mouse enters, leaves or clicks them (`aframe-event-set-component`),
- **background audio**,
- a **text label** with the author's name,
- **mouse cursor** interaction (`cursor="rayOrigin: mouse"`).

## Part 2 – Unity

A small 3D scene with a graphical user interface, built in Unity (`ergasia2.unity`).

- A **sphere** with physics (gravity and collider) that starts high above the ground and falls.
- A **UI slider** labelled *brightness* that controls the brightness of a light in the scene.
- A **counter** text that shows how many copies (clones) of the sphere have been created.
- A camera, two directional lights and a plane that acts as the ground.

The scene uses three C# scripts (slider and light control, sphere prefab, counter). They must
be in the project's `Assets` folder, otherwise Unity shows "Missing Script".

## Getting Started

### Prerequisites

- A modern browser (Chrome or Firefox) and a webcam for the AR part
- A local web server, for example [XAMPP](https://www.apachefriends.org/) or Python's built-in server
- Unity (for Part 2)

> Browsers allow camera access only on **`localhost` or HTTPS**. Opening the HTML files
> directly from disk, or from a plain `http://` address on your network, will not work.

### Run the AR scanner

1. Put the project folder in your web server's root (for XAMPP: `C:\xampp\htdocs\WEB-AR\`) or start a server in it:

   ```bash
   python -m http.server 8000
   ```

2. In `ar_scanner.html`, change the marker paths to relative ones, because they currently point to a folder on the original computer:

   ```html
   <a-marker type="pattern" preset="custom" url="pattern-panathinaikosarisgod-1664835586.patt">
   <a-marker vidhandler preset="custom" type="pattern" url="pattern-j.patt">
   ```

3. Open `http://localhost:8000/ar_markers.html` on one screen (or print the markers), then
   open `http://localhost:8000/ar_scanner.html`, allow camera access and point the camera at a marker.

### Run the Unity scene

1. Open (or create) a Unity project and copy `ergasia2.unity`, together with its `.meta` file and the C# scripts, into the `Assets` folder.
2. Open `ergasia2.unity` in the Unity Editor and press **Play**.

### Run the VR scene

Open `http://localhost:8000/WEB-VR.html` in the browser. Move the mouse to look around and
point at the objects.

## Known Issues

**AR (`ar_scanner.html`)**

- The marker `url` attributes use an absolute Windows path (`C:\xampp\htdocs\WEB-AR\...`) and only work on the original machine.
- The video source is a **YouTube link**, which an HTML `<video>` element cannot play. Use a video file such as `Quantstamp12SecondVideo.mp4` instead.
- The model tag is written `a-glrf-model` / `glrf-model`; the correct names are `a-gltf-model` / `gltf-model`, so the model will probably not load.
- `cdn.rawgit.com` is no longer a maintained service. Use another CDN, such as jsDelivr, for AR.js.

**VR (`WEB-VR.html`)**

- Some markup is malformed: a typographic quote in the `autoplay` attribute, stray text in the `event-set` attributes, a `</a-box>` tag closing an `<a-cylinder>`, and `<a-camera>` / `<a-cursor>` placed outside `<a-scene>`. These can stop the hover effects and the camera from working.
- `<a-sound>` points to a YouTube URL, which cannot be played. Use an audio file instead.
- `dist/aframe-environment-component.min.js` is referenced but not included in the repository. The same component is also loaded from unpkg.
- `aframe-teleport-controls` is loaded but not used in the scene.

**Unity**

- The scene file refers to its scripts by ID, so the `.cs` files and their `.meta` files must be included in the repository.
- The scene's meta file must be named `ergasia2.unity.meta` (the same name as the scene plus `.meta`) so that Unity keeps the scene's identity.

## Author

**Giannis Stamoulakatos** – [@giannistamoulakatos](https://github.com/giannistamoulakatos)

The AR and VR starting code is by the course instructor.
