# Scott Scale 930 (2023) bottom bracket access cover

[Español](README.md) · **English**

A 3D-printable replacement cover for the internal cable routing opening on the underside of the frame near the bottom bracket. Print **one part**. The flat face points outwards and a continuous rounded snap lip runs around the inside.

> **Original SCOTT kit 297133** · [EAN 7615523830282](https://r2-bike.com/SCOTT-Cable-Guide-Kit-Downtube-Cover-Scale-Carbon-2023)
>
> The [2023 Scale manual, p. 9](https://asset-misc.scott-sports.com/Sca/Scale_Manual_A4_2023_BIKE_SCOTT-Sports_EN_2027701_4.pdf#page=9) lists the cable guide and downtube cover kit for carbon frames as `SCO CABLE GUIDE KIT DT COV.SCALE CB 23`. The STL reproduces only the bottom bracket access cover.

**[Download the print-ready STL](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/download/v3.0.0/scott-scale-930-cover-v3-49x39.stl)** · [Editable Blender model](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/download/v3.0.0/scott-scale-930-cover-v3.blend) · [Download the full project](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/archive/refs/tags/v3.0.0.zip)

![Inside of the V3 cover in print orientation, showing a continuous rounded lip facing up](images/cover.png)

## Fit

The designer printed V3 and confirmed a good fit on **one 2023 Scott Scale 930 carbon frame, size M**. Fit on other sizes, model years and bikes has not been verified. Long-term durability has not been tested.

Measure the opening and its recess before printing. **49 × 39 mm is the outer footprint** of the cover. The opening that receives the lip is smaller.

| Reference | Size |
| --- | ---: |
| STL dimensions, length × width × height | 49 × 39 × 7 mm |
| Approximate reference opening in the frame | 40 × 30 mm |
| Neck | 39.6 × 29.6 mm |
| Widest point of the retention lip | 41.3 × 31.3 mm |
| Base thickness | 1.6 mm |
| Insertion depth from the seating face | 5.4 mm |

![Side profile with the flat base below the neck and rounded retention lip](images/side-profile.png)

## Printing

1. Open [the STL](print/scott-scale-930-cover-v3-49x39.stl) in your slicer. If you downloaded the ZIP, extract it first and look in `print/`.
2. Use **millimetres at 100% scale**. Check for a size of 49 × 39 × 7 mm. If it differs, check the import units before slicing.
3. Place the **flat outer face on the bed**, with the lip facing up as in the first render.
4. For FDM printing, start with **flexible 95A TPU**, a 0.4 mm nozzle, 0.20 mm layers and three walls. Choose temperature and speed for your printer and filament. Check that the lip is continuous in the layer preview.

These are suggested settings. The lip needs to flex during installation. A rigid material may make fitting difficult.

## Before riding

- Remove stringing and check that the edge is smooth.
- Locate the cable housing running diagonally across the opening. The reported fit does not establish internal clearance. Check that the lip does not pinch or move the housing and that the cable works normally.
- Align the cover with the recess and press gently with your fingers. Do not use tools. If it resists, remove it and check the dimensions.
- Check that the entire rim sits evenly, the cover stays in place and the cranks turn freely. Remove the cover before riding if it shifts, rubs or presses on the cable housing.

## Editing the model

Open [the Blender file](source/scott-scale-930-cover-v3.blend) in **Blender 5.3**, the version used for verification. It contains one object with a Geometry Nodes modifier named **Cotas (mm)**.

- **Largo exterior** and **Ancho exterior** control overall length and width.
- **Hueco largo**, **Hueco ancho** and **Radio hueco** control the opening length, width and corner radius. **Holgura** is clearance per side. A 40 mm opening with 0.20 mm clearance produces a 39.6 mm neck.
- **Altura cuello** changes the neck height. **Vuelo labio** adjusts the lip overhang on each side. Change one dimension at a time and test the fit.

Save a copy. Export the selected object as STL with **Apply Modifiers** on, scale 1.0 and **Scene Unit** off. This file already uses one geometry unit per millimetre. Check the dimensions again in your slicer.

[Machine-readable dimensions and files](model.json) · [V3 release and SHA-256 checksums](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/tag/v3.0.0)

## Share a fit report

If you try a different size, [open an issue](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/issues/new) with the model year, frame size, opening dimensions, material and fit. Keep serial numbers and personal details out of photos.

## License and credit

Independent community design. Scott and Scale are used solely to identify compatibility. The project is not affiliated with or certified by the manufacturer.

The model, STL, renders and documentation are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Full license](LICENSE). You can use, adapt and share them, including commercially. When redistributing the material, credit the creator, retain the license link and indicate changes. Provided without warranty.

Suggested attribution for the original version

> [Scott Scale 930 bottom bracket access cover, V3](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover) by [@felipediaz141-ui](https://github.com/felipediaz141-ui), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
