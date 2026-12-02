# My Magic Camera

### What if a camera could make the real world disappear?

My Magic Camera is a real-time computer vision experiment that turns a simple camera into an invisibility system.

The idea is straightforward: capture a background, detect a selected color in the live camera feed, and replace those pixels with the background. The result is an illusion in which an object appears to disappear.

But the interesting part isn't the illusion.

It's the system behind it.

My Magic Camera explores how color-space transformations, pixel classification, mathematical morphology, and image compositing can work together to solve a visual problem without relying on a pre-trained AI model.

**The goal: understand the pixels, build the algorithm, and turn the mathematics into something people can experience.**

[Live Demo](https://my-magic-camera.vercel.app/)

---

## The Problem

A camera captures everything in a scene as pixels. It does not inherently understand which pixels belong to a particular object.

To create an invisibility effect, the system needs to identify the object, separate it from the surrounding scene, and reconstruct what should appear behind it.

This creates three fundamental challenges:

- How do we distinguish the selected object from the background?
- How do we create a stable mask despite imperfect color detection?
- How do we reconstruct the missing visual information convincingly?

My Magic Camera approaches these problems through classical computer vision.

## The Core Idea

The system captures an empty scene as a reference background.

When a selected-color object enters the camera, the algorithm identifies its pixels and replaces them with the corresponding pixels from the captured background.

The output is:

\[
O(x,y)=M(x,y)B(x,y)+(1-M(x,y))I(x,y)
\]

Where:

- \(O\) is the output image.
- \(B\) is the captured background.
- \(I\) is the live camera frame.
- \(M\) is the invisibility mask.

The mask determines which pixels disappear.

The entire effect depends on constructing that mask accurately.

---

## How the Computer Vision Pipeline Works

### 1. Camera Input and Background Capture

The application obtains a live camera stream and captures a reference background.

\[
B(x,y)=I_{t_0}(x,y)
\]

Here, \(t_0\) represents the moment the background is captured.

The background becomes the reference used to reconstruct the scene behind the selected object.

### 2. RGB to HSV Transformation

RGB represents colors using red, green, and blue intensities.

However, color detection directly in RGB can be sensitive to changes in illumination.

The application converts pixels into HSV:

\[
RGB\rightarrow HSV
\]

HSV separates color information into:

- Hue: dominant color.
- Saturation: color intensity.
- Value: brightness.

This makes it possible to identify a selected color using a hue tolerance while also checking saturation and brightness.

### 3. Color Segmentation

For every pixel, the algorithm calculates its circular hue distance from the selected color:

\[
d_H=\min(|H-H_c|,360^\circ-|H-H_c|)
\]

The pixel is classified as part of the selected object when:

\[
d_H\leq\tau
\]

\[
S\geq0.314
\]

\[
V\geq0.314
\]

The result is a binary mask:

\[
M_0(x,y)\in\{0,255\}
\]

This is the first approximation of the object.

### 4. Mathematical Morphology

Raw color segmentation can produce noisy masks.

The application uses a \(3\times3\) neighborhood to perform erosion and dilation.

The implemented sequence is:

\[
M_3=D(D(E(M_0)))
\]

Erosion removes small foreground detections.

Dilation restores and expands detected regions.

Together, these operations help create a more continuous mask.

### 5. Mask Feathering

A sharp binary boundary can make the effect look artificial.

The mask is blurred to create a gradual transition between the live image and the reconstructed background.

\[
M_f=G_\sigma*M_3
\]

Where \(G_\sigma\) represents a Gaussian-like smoothing filter.

### 6. Background Reconstruction

The final image is generated through alpha compositing:

\[
O(x,y)=M_f(x,y)B(x,y)+(1-M_f(x,y))I(x,y)
\]

When the mask is fully active, the captured background replaces the live pixel.

When the mask is inactive, the original camera pixel remains visible.

The result is a real-time invisibility illusion.

---

## System Architecture

```text
                 CAMERA STREAM
                       |
                       v
              BACKGROUND CAPTURE
                       |
                       v
                 LIVE FRAME
                       |
                       v
                RGB -> HSV
                       |
                       v
               COLOR SEGMENTATION
                       |
                       v
                 BINARY MASK
                       |
                       v
             EROSION + DILATION
                       |
                       v
                 MASK BLUR
                       |
                       v
             BACKGROUND REPLACEMENT
                       |
                       v
               FINAL CAMERA OUTPUT
```

The application uses separate working canvases for image processing, mask generation, and final rendering.

This keeps intermediate image data separate from the output and makes the processing pipeline easier to reason about.

---

## Engineering and Performance

The image-processing operations traverse the frame a fixed number of times.

For an image of width \(W\) and height \(H\):

\[
N=WH
\]

Color segmentation:

\[
T_{\text{segmentation}}=O(WH)
\]

Morphological processing:

\[
T_{\text{morphology}}=O(WH)
\]

Overall:

\[
\boxed{T(W,H)=O(WH)}
\]

The algorithm has linear time complexity with respect to the number of pixels.

The implementation processes the mask at a configured rate of 20 FPS, independently of the rendering loop.

This distinction matters: rendering a frame and calculating a new mask are separate operations.

---

## Features

- Real-time camera input
- Background capture and reconstruction
- HSV-based color segmentation
- Adjustable color tolerance
- Morphological mask processing
- Feathered image compositing
- Camera switching
- Color sampling
- Photo capture
- FPS telemetry
- Browser-based interactive experience

---

## Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript | Image-processing logic |
| HTML5 Canvas | Pixel manipulation and rendering |
| Browser Camera APIs | Live camera input |
| HSV Color Space | Color-based segmentation |
| Mathematical Morphology | Mask refinement |
| Alpha Compositing | Background reconstruction |
| Vercel | Web deployment |

The current implementation uses custom JavaScript image-processing functions rather than OpenCV.

---

## Limitations

The system detects colors, not object identities.

Consequently, objects with similar colors may also disappear.

The quality of the effect depends on:

- Background stability
- Lighting conditions
- Camera movement
- Color similarity
- Mask accuracy

The algorithm does not understand the semantic meaning of an object. It classifies pixels based on their visual properties.

These limitations create opportunities for further engineering.

---

## What Comes Next?

The next challenge is moving beyond fixed color detection.

Potential directions include:

- Adaptive color segmentation under changing illumination
- Background alignment and camera-motion compensation
- Temporal mask stabilization
- More advanced object segmentation
- Comparing classical computer vision with neural-network-based approaches

The important question is not simply whether an effect works.

It is how reliably it works, why it fails, and what mathematical or engineering changes improve it.

---

## Project Philosophy

My Magic Camera began with a simple question:

**Can we make something that feels like magic using only the information contained in an image?**

The answer is a system built from color transformations, pixel-level decisions, mathematical morphology, and image reconstruction.

The project is an exploration of how fundamental computer vision concepts can become interactive technology.

The ambition is to keep moving from understanding individual pixels to building systems that understand the world more intelligently.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

