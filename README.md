# 🔬 Microscope Lab

A one-page web app for USB microscopes, made for kids.

**Use it:** https://richardatct.github.io/microscope-lab/

Plug in a USB microscope, open the page in Chrome or Edge, and allow the camera.

## Features

- **Live view and Snap.** Press the button or the space bar.
- **Names.** Type what you are looking at, and each photo gets that name.
- **Time-lapse.** Take a photo every few seconds or minutes, then turn the photos into a video.
- **Experiment ideas.** 15 experiment cards with steps and a question to think about.
- **Focus helper.** A live sharpness meter that shows when the picture is sharpest.
- **Calibrate and measure.** Click two millimetre marks on a ruler. Then measure things in mm or µm, see the magnification, and add a scale bar to photos.
- **Picture controls.** Brightness and warmth sliders, and an Auto colour button that removes a colour cast.
- **Import.** Switch the microscope to USB mode and import the photos from its memory card.
- **Save folder.** Optionally save every photo and video as files in a folder you choose.

## Privacy

Everything stays on your computer. Photos are stored in your browser and, if you choose, in a folder on your disk. Nothing is uploaded.

## Run it locally

The camera needs `https://` or a local address. From this folder:

```
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open http://127.0.0.1:8765 in Chrome.

## Browser support

Chrome and Edge support every feature. Safari and Firefox work, but cannot save to a folder. Use ⬇ Download instead.
