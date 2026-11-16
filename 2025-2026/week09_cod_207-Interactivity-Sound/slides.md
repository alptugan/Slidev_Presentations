---
background: /cover_audiovisual.png
title: Week 09 Sound Interactivity
exportFilename: "week09-COD207-Sound"
class: text-center
highlighter: shiki
lineNumbers: true
info: |
    ## Özyeğin University Course Presentation
    Lecturer Alp Tuğan

    Access all week contents @[Github/alptugan](https://github.com/alptugan/Slidev_Presentations)
drawings:
    persist: true
aspect-ratio: 16/9
css: unocss
download: true
# export options
# use export CLI options in camelCase format
# Learn more: https://sli.dev/guide/exporting.html
export:
    format: pdf
    timeout: 30000
    dark: true
    withClicks: false
    withToc: true
# controls whether texts in slides are selectable
selectable: true
codeCopy: true
# favicon, can be a local file path or URL
favicon: "https://www.alptugan.com/v6/favicon-192.png"
themeConfig:
    primary: "#ffcc00"
transition: fade-out
theme: seriph
src: ./pages/header.md
---

---
layout: default
---
# Table of Contents

<Toc :columns="2" />




---
image: /giphy-3097233655.gif
layout: image-left
backgroundSize: 100%
class: pt-50
---

# Loading Sound
Loading sound is same as loading image or a font file. 

Check following example code → [link](https://editor.p5js.org/alptugan/sketches/Sq18VXR4pF)

[P5JS Sound Reference](https://p5js.org/reference/p5.sound/)

---
layout: two-cols
class: pt-0
---
# In-class Exercise
Replace the audio file and add buttons to play, stop, and pause the song.

::right::

```javascript {1|3-5|7-11|13-15|17|18-20|22-24|26-29|all}{maxHeight:'500px'} 
var song; // Declare variable

async function setup() {
  createCanvas(400, 400); // Canvas size

  song = await loadSound("sound-file-name.mp3");  // load sound into the variable

  song.loop(); // enable loop for the sound. 
}

function draw() {
  background(220); // set background color
}

function keyPressed() {
  if(key == 'p') {
    song.play();  // play the song
  }
  
  else if(key == 's') {
    song.stop(); // stop the song
  }
  
  else if(key == 'a') {
    song.pause(); // pause the song
    
  }  
}
```

---
layout: two-cols-header
---

# Make It Sound Reactive

::left::

<iframe src="https://editor.p5js.org/alptugan/full/2jLvSej-l" width="400" height="422"></iframe>


::right::

1. Click on yellow background
2. Hit `p` to play `s` to stop sound


[Link to source code](https://editor.p5js.org/alptugan/sketches/2jLvSej-l)


---
layout: two-cols-header
---

# Speed of Sound

::left::

1. Click on the canvas
2. Follow instruction written on the canvas.
3. Review the code to learn how to change playback rate of loaded sound.
4. [Review the source code](https://editor.p5js.org/alp.tugan/sketches/dXqb0d_ws)


::right::

<iframe src="https://editor.p5js.org/alp.tugan/full/dXqb0d_ws" width="400" height="442"></iframe>


---
layout: two-cols-header
---

# Microphone as Input


::left::

1. Use Google Chrome or any Chrome based browser like Microsoft Edge, Brave, etc...
2. Watch the video if you cannot enable sound input.
3. Check the sound input using the [code](https://editor.p5js.org/alptugan/sketches/n17bluGt-).


::right::

<video style="margin-left:20px;width:90%" src="https://media-host.alptugan.workers.dev/Creative-Coding/tutorial-audio-enable-p5js.mp4" controls></video>


---
layout: section
---

# Case Studies

---
layout: image-left
image: /audi.jpg
backgroundSize: 70%
---

# Audiovisual Composition
Autonomous agent wanders around the canvas and generates sound whenever it hits the canvas sides.

[See it in action](https://editor.p5js.org/alp.tugan/sketches/HqsVkX5N_)

---
layout: image-left
image: /tinker.jpg
backgroundSize: 90%
---
# Audioreactive Game

1. Enable microphone access on your browser when prompted.
2. You can use the link in the code as a template. 
3. Instead of rectangles, you can use your own illustrations as image files.

[link](https://editor.p5js.org/alptugan/sketches/qve95nqTF)

---
layout: two-cols-header
---

# Mouse Theremin

::left::

<img src="/theremin-music-instrument-5.jpg" style="width: 100%; height: 400px; object-fit: contain;" />

::right::

<iframe src="https://editor.p5js.org/alptugan/full/moceJw9h-" width="400" height="400"></iframe>

[Open sketch in the p5.js editor](https://editor.p5js.org/alptugan/sketches/moceJw9h-)

---
layout: two-cols-header
---

# Sound Reactive Generative Art

::left::

1. [Open sketch in the p5.js editor](https://editor.p5js.org/alptugan/sketches/aZ3-JEbhB)
2. Review the code.
3. Use Chrome Internet Browser app.

::right::

<img src="/sketch-preview.jpg" style="width: 100%; height: 400px; object-fit: contain;" />

---
src: ./pages/break.md
hide: false
---


---
layout: center
class: pl-12 pr-12
---

# Tutorials

<div style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; align-items: center; margin-bottom: 1rem;">
  <img src="/audiovisual-tutorial-01.jpg" alt="Audiovisual tutorial preview 1" style="width: 100%; height: 220px; object-fit: contain;" />
  <img src="/audiovisual-tutorial-02.jpg" alt="Audiovisual tutorial preview 2" style="width: 100%; height: 220px; object-fit: contain;" />
  <img src="/audiovisual-tutorial-03.jpg" alt="Audiovisual tutorial preview 3" style="width: 100%; height: 220px; object-fit: contain;" />
</div>

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.5rem; text-align: left; font-size: 0.9em;">
  <div>🔗 <a href="https://openprocessing.org/sketch/1741359">Audiovisual 01</a> The tutorial showcases how to use microphone input to modify the parameters of visuals on canvas.</div>
  <div>🔗 <a href="https://openprocessing.org/sketch/1743284">Audiovisual 02</a> Similar to the preivous tutoria with different cyclic motion.</div>
</div>

---
layout: image-left
image: /example.png
backgroundSize: 100%
class: mt-50
---

# Example Implementation

🔗 [link](https://openprocessing.org/sketch/1744738)

🔗 [Kick Drum](https://editor.p5js.org/alptugan/sketches/onEolBo_Y)

---
layout: image-left
image: /inclass.png
backgroundSize: 100%
class: pt-50
---
# In-class Practice
Save As Fork, and complete the code to make every image and sound interactice as the Floppy Disk image.

🔗 [Museums of Sound](https://openprocessing.org/sketch/2420517)



---
layout: default
class: text-left
---

# Tutorial: Coding Train
🔗 [link](https://deploy-preview-1767--codingtrain.netlify.app/tracks/sound/sound/1-loading-and-playing) Coding Train website for sound related tutorials.
 
<img src='/codingtrain.jpg' />


---
src: /pages/assignment.md
hide: false
---