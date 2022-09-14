## Model your part or download the 3D model
For complex geometry, it is recommended to download the 3D model from the manufacturer website, if available.

_Example:_ the component we need to create is the Wingst code `288`.
Knowing the manufacturer, Molex, and its code, `53261‑0471`, you can search for "molex 53261‑0471".

![comp11](https://user-images.githubusercontent.com/53296021/190197910-060adadd-5911-4b28-8127-73c16c2aacb5.png)

The most critical aspect is to define the right position and orientation for the downloaded 3D model coordinate system.
Open the original file in Creo and <u>check that the system position and orientation match the electrical counterpart</u>. If this is not the case, a correction must be made accordingly. Refer to the section _Change the 3D model coordinate system_ below, if needed.

>**TIP:** STEP is the go-to file format for the download. Download of Creo/ProE files is not recommended.

Please note that, even if the coordinate system is in the right position, the downloaded 3D must not be used as is but imported in the model where the footprint has been sketched instead. This is also important for the useful parameters to be present.

If the model shape is very easy (resistor, capacitor, etc.), it has to be modeled in Creo with his upper bound tolerance dimensions (see: [How to create capacitors and electrical resistors](https://github.com/icub-tech-iit/mechatronics/wiki/How-to-create-capacitors-and-electrical-resistors)).

## Change the 3D model coordinate system
Here is a quick and easy way to change the coordinate system in an imported CAD file:
- Download the STEP file.
- Open it in Creo.
- Create a new coordinate system in the right position.
- Click `File` -> `Save As` -> `STEP (*stp)` [under Type] -> select the new coordinate system in the Export STEP options -> `Export`.

![comp12](https://user-images.githubusercontent.com/53296021/190198026-70d9d04b-d447-4ed6-8371-d0105c4186d8.png)

- Open the part with the sketched footprint and import the STEP just created.

![comp13](https://user-images.githubusercontent.com/53296021/190198075-6c4dfb8e-7835-4bca-92af-7caffe5eea48.png)

- Check the position of the pins and of the footprint.

![comp14](https://user-images.githubusercontent.com/53296021/190198122-3be6d538-1728-49c7-b4f2-14e41869f232.png)

