---
eyebrow: Послуги
title: Широкопольна флуоресцентна візуалізація
subtitle: Широкопольна флуоресцентна візуалізація фіксованих зразків.
hero_image: img/wide_beads.jpeg
hero_caption: Зразок зелених флуоресцентних мікросфер · фото смартфоном через окуляр · FIL
---

> [!IMPORTANT]
> Установка перебуває в процесі створення; технічні характеристики та доступність приладу можуть змінюватися. Звертайтеся до нас за актуальною інформацією.

:::figures
### Шасі Leica DM RXA2
image: img/wide_im/frame_1.jpeg
source: https://github.com/fluoimlab/Wide-Im
source_label: Репозиторій проєкту на GitHub
size: 30rem
:::

Широкопольний епіфлуоресцентний мікроскоп на основі шасі Leica DM RXA2. Усе поле зору освітлюється одночасно й детектується на монохромну камеру, тому широкопольна мікроскопія — найшвидший і найпростіший спосіб отримати багатоканальні зображення фіксованих клітин, зрізів тканин та інших тонких зразків.

## Параметри установки

| Параметр                | Значення                                             |
| ----------------------- | ---------------------------------------------------- |
| Шасі мікроскопа         | Leica DM RXA2                                        |
| Об'єктиви               | 10x 0.40, 20x 0.70, 40x 1.25, 63x 1.40               |
| Довжини хвиль збудження | 405 нм, 488 нм, 540 нм                               |
| Кубики фільтрів         | A (UV/Blue), I3 (Blue/Green), N2.1 (Green/Red)       |
| Камера                  | Basler Ace 2R Pro (a2A5320-23umPRO), монохромна      |
| Сенсор                  | Sony IMX542 CMOS, 5320x3032 пікс. (16,1 Мпікс), 14,58x8,31 мм |
| Розмір пікселя камери   | 2,74 мкм                                             |
| Програмне забезпечення  | Micro-Manager, pymmcore-plus, pymmcore-gui           |

### Об'єктиви

| Об'єктив | Збільшення | NA | Імерсія | Робоча відстань |
|---|---|---|---|---|
| HC PL APO 10x/0.40 CS | 10x | 0.40 | Суха | 2,20 мм |
| HC PL APO 20x/0.70 IMM CORR CS | 20x | 0.70 | Вода, гліцерин, олія | 0,26 мм |
| HCX PL APO 40x/1.25-0.75 OIL CS | 40x | 1.25–0.75 | Олія | 0,10 мм |
| HCX PL APO 63x/1.40-0.60 OIL CS | 63x | 1.40–0.60 | Олія | 0,10 мм |

## Освітлення

| Канал | Центральна довжина хвилі фільтра | Типові барвники |
|:-:|:-:|:-:|
| Violet/DAPI | 390 нм | DAPI, Hoechst |
| Cyan/GFP | 475 нм | FITC, GFP, Alexa 488 |
| Green/Cy3 | 542 нм | TRITC, RFP, Alexa 555 |
| Red/Cy5 | 632 нм | Alexa 633 |

:::figures
### Спектр випромінювання освітлювача Lumencor Lynx
image: img/wide_im/m_spec_lynx.png
source: https://github.com/fluoimlab/Wide-Im
source_label: Репозиторій проєкту на GitHub
size: 50rem
:::

> [!NOTE]
> Спектри наближені: вони побудовані за опублікованими спектрами подібних моделей (Lumencor Aura II та Spectra III).

## Реєстрація

| Кубик | Діапазон збудження | Фільтр збудження | Дихроїчне дзеркало | Емісійний фільтр | Типові барвники |
|---|---|---|---|---|---|
| A | УФ | BP 340–380 | 400 | LP 425 | DAPI, Hoechst |
| I3 | Синій | BP 450–490 | 510 | LP 515 | FITC, GFP, Alexa 488 |
| N2.1 | Зелений | BP 515–560 | 580 | LP 590 | Cy3, TRITC |


> [!WARNING]
> Наразі немає кубика фільтрів для червоного каналу збудження.

:::figures
### Кубик A
image: img/wide_im/spec_a.png
source: https://github.com/fluoimlab/Wide-Im
source_label: Репозиторій на GitHub
size: 50rem

### Кубик I3
image: img/wide_im/spec_i3.png
source: https://github.com/fluoimlab/Wide-Im
source_label: Репозиторій на GitHub
size: 50rem

### Кубик N2.1
image: img/wide_im/spec_n21.png
source: https://github.com/fluoimlab/Wide-Im
source_label: Репозиторій на GitHub
size: 50rem
:::

Схеми підключення, прошивка, конфігурація Micro-Manager та інструкції до всіх компонентів доступні в [репозиторії проєкту на GitHub](https://github.com/fluoimlab/Wide-Im). Апаратну частину поширено за ліцензією CERN Open Hardware License.
