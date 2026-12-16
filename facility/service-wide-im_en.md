---
eyebrow: Service
title: Widefield Fluorescence Imaging
subtitle: Upright widefield fluorescence imaging of fixed samples.
hero_image: img/wide_beads.jpeg
hero_caption: Green fluorescence beads sample · Smartphone photo through the ocular · FIL
---

> [!IMPORTANT]
> This setup is currently under construction; technical specifications and instrument availability are subject to change. Please contact us for up-to-date information.

:::figures
### Leica DM RXA2 frame
image: img/wide_im/frame_1.jpeg
source: https://github.com/fluoimlab/Wide-Im
source_label: GitHub repo of the project
size: 30rem
:::

Upright widefield epifluorescence microscope built on a Leica DM RXA2 frame. The whole field of view is illuminated at once and imaged onto a monochrome camera, which makes widefield imaging the fastest and simplest way to acquire multichannel images of fixed cells, tissue sections and other thin samples.

## Setup parameters

| Parameter              | Value                                                |
| ---------------------- | ---------------------------------------------------- |
| Microscope frame       | Leica DM RXA2, upright                               |
| Objectives             | 10x 0.40, 20x 0.70, 40x 1.25, 63x 1.40               |
| Excitation wavelengths | 405 nm, 488 nm, 540 nm                               |
| Emission filter cubes  | A (UV/Blue), I3 (Blue/Green), N2.1 (Green/Red)       |
| Camera                 | Basler Ace 2R Pro (a2A5320-23umPRO), monochrome      |
| Sensor                 | Sony IMX542 CMOS, 5320x3032 px (16.1 Mpx), 14.58x8.31 mm |
| Camera pixel size      | 2.74 μm                                              |
| Control software       | Micro-Manager, pymmcore-plus, pymmcore-gui           |

### Objectives

| Objective | Magnification | NA | Immersion | Working distance |
|---|---|---|---|---|
| HC PL APO 10x/0.40 CS | 10x | 0.40 | Dry | 2.20 mm |
| HC PL APO 20x/0.70 IMM CORR CS | 20x | 0.70 | Water, glycerol, oil | 0.26 mm |
| HCX PL APO 40x/1.25-0.75 OIL CS | 40x | 1.25–0.75 | Oil | 0.10 mm |
| HCX PL APO 63x/1.40-0.60 OIL CS | 63x | 1.40–0.60 | Oil | 0.10 mm |

## Illumination

| Channel | Filter centre wavelength | Typical dyes |
|:-:|:-:|:-:|
| Violet/DAPI | 390 nm | DAPI, Hoechst |
| Cyan/GFP | 475 nm | FITC, GFP, Alexa 488 |
| Green/Cy3 | 542 nm | TRITC, RFP, Alexa 555 |
| Red/Cy5 | 632 nm | Alexa 633 |

:::figures
### Spectral output of the Lumencor Lynx light engine
image: img/wide_im/m_spec_lynx.png
source: https://github.com/fluoimlab/Wide-Im
source_label: GitHub repo of the project
size: 50rem
:::

> [!NOTE]
> The spectra are approximate: they are based on the published spectra of similar models (Lumencor Aura II and Spectra III).

## Detection

| Cube | Excitation range | Excitation filter | Dichroic mirror | Emission filter | Typical dyes |
|---|---|---|---|---|---|
| A | UV | BP 340–380 | 400 | LP 425 | DAPI, Hoechst |
| I3 | Blue | BP 450–490 | 510 | LP 515 | FITC, GFP, Alexa 488 |
| N2.1 | Green | BP 515–560 | 580 | LP 590 | Cy3, TRITC |


> [!WARNING]
> There is currently no filter cube for the red excitation channel.

:::figures
### Cube A
image: img/wide_im/spec_a.png
source: https://github.com/fluoimlab/Wide-Im
source_label: GitHub repo
size: 50rem

### Cube I3
image: img/wide_im/spec_i3.png
source: https://github.com/fluoimlab/Wide-Im
source_label: GitHub repo
size: 50rem

### Cube N2.1
image: img/wide_im/spec_n21.png
source: https://github.com/fluoimlab/Wide-Im
source_label: GitHub repo
size: 50rem
:::

Wiring, firmware, the Micro-Manager configuration and the manuals of all components are available in the [GitHub repo](https://github.com/fluoimlab/Wide-Im) of the project. The hardware is released under the CERN Open Hardware License.
