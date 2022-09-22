This paragraph shows the necessary steps to create a new electronic component for the Creo library. New components must be saved in the most suited subfolder of [cad‑libraries/libraries/electronics](https://github.com/icub-tech-iit/cad-libraries/tree/master/libraries/electronics).

## Things to know before starting
The following details should be available before starting the design of a new library component:
- The _Alias_ to name the file with.
- The datasheet with the [footprint](https://en.wikipedia.org/wiki/Footprint_(electronics)) of the component (usually this datasheet can be found in [Wingst](http://wingst.icub.iit.local/magazzino.php)).
- The 3D model or the datasheet with the dimensions of the component.
- The position of the origin of the component in the electronics library counterpart.
- How to use search a component in Wingst (see: [How to search a component in Wingst](https://github.com/icub-tech-iit/cad-libraries/wiki/How-to-search-a-component-in-Wingst)).

The file name must be decided in accordance with the electronic team.

## Step by step guide
1. Open an issue to track the development of the new electrical component ([Issue: New commercial ECAD component](https://github.com/icub-tech-iit/cad-libraries/issues/new?assignees=&labels=libraries-request+-+ECAD&template=new-electrical-component.md&title=ECAD+-+%5BALIAS%5D+-+%5BIIT-CODE%5D+-+%5Bshort+description%5D) link).

opening a ticket is mandatory in the following cases:
- Plug components
- component we need positioning on the mechanical layout ( Baseline )
- Components with particularly complicated shape

When is not mandatory:
- for resitances or capacitor
- simple components that are normally placed by the electronic designer 
- test point, label or other minor comp.


2. Create a new part using the default template and the right file name (refer to the naming convention above).
As an example:

![comp01](https://user-images.githubusercontent.com/53296021/190193674-1d07cf8f-f20c-4c32-84d0-7f278df1bf7e.png)

3. Make sure the ***origin*** of the component matches the one chosen by the electronic team. _Example:_

![comp02](https://user-images.githubusercontent.com/53296021/190193784-5bd5d95b-9719-4f32-bbc1-ecbb31087184.png)

    The little yellow dot shows the ***origin*** chosen by the electronics in the center of the pad of the `pin 1`. This is where the ***origin*** of the Creo model must be.

    >**TIP:** generally the coordinate system is defined with the `z-axis` coming out of the monitor and the `x-axis` towards the right (ask if in doubt). The `y-axis` goes accordingly to form a right-handed coordinate system.
    In most cases the ***origin*** is in the center of the `pin 1` or in the simmetry line of the component, if there is any.
    Different locations shall be confirmed by the electronic team.  

![comp03](https://user-images.githubusercontent.com/53296021/190193878-ad96e617-1cf7-4e8b-b1ef-1b111dda6fe8.png)

4. Select the correct plane to start modeling. The base of the component must be the `xy-plane`:

![comp04](https://user-images.githubusercontent.com/53296021/190193976-564d76fc-3659-44d3-bb49-b42c26e7ca61.png)

![comp05](https://user-images.githubusercontent.com/53296021/190193989-40ba919c-3ed0-4bb9-84c8-04a2252b5e96.png)
    
5. Search for the footprint drawing in the component datasheet.  

![comp06](https://user-images.githubusercontent.com/53296021/190194079-aeadf3a9-cae6-457d-a3ce-0bc4895e9a76.png)

6. Create a sketch to define the component footprint.
Pay attention to compare the origin of the electrical component with the coordinate system of your model during the sketch of the footprint.  

![comp07](https://user-images.githubusercontent.com/53296021/190194154-1b2173e5-1b0f-409b-ae9d-8a3531ffaa75.png)

7. Import the model from the internet ( see [HERE](https://github.com/icub-tech-iit/cad-libraries/wiki/Download-ECAD-part-and-use-it) for more details ) or draw it from scratch. See the section _Model your part or download the 3D model_ below.

    >**TIP:** it is a good practice to create a middle plane to ease the assembling of the mate plug connector, unless one of the starting planes is already in the middle of the component.

![comp08](https://user-images.githubusercontent.com/53296021/190194229-316398ee-5d6d-4d9e-9a41-72062cdb9fd6.png)

8. Check that the component units are correct.

![comp09](https://user-images.githubusercontent.com/53296021/190195137-70fedb9f-ef8e-4ec2-a47b-40ceb6d8f055.png)

9. Color the `pin 1` in red.

![comp10](https://user-images.githubusercontent.com/53296021/190195074-6ad5609c-2327-4126-9eb3-c6c45212c988.png)

10. Fill in the following parameters:
    - `TIPO` = ELTR.
    - `DESCRIPTION` =  same as Wingst.
    - Set `ELTR_COMP_MAT` as the material for the model. The `MATERIAL` parameter will be updated automatically.
11. Save the model in the right subfolder of [cad‑libraries/libraries/electronics](https://github.com/icub-tech-iit/cad-libraries/tree/master/libraries/electronics).

## ATTENTION!!!
TO create resistor or capacitor read the follow page:

[How to create capacitors and resistor using a family table](https://github.com/icub-tech-iit/cad-libraries/wiki/How-to-create-capacitors-and-electrical-resistors)




## Mandatory coordinate system for plug components
When generating a plug component, it is mandatory to add a coordinate system called `MATE_CONN` with proper origin and orientation in both the plug component itself and its respective PCA connector. This will simplify the placement using Creo constraints.

![comp-15](https://user-images.githubusercontent.com/53296021/190198942-1743f1f3-1801-44b5-92e0-560eaccaa82a.png)
![comp16](https://user-images.githubusercontent.com/53296021/190198954-6c30afa1-1376-4bf1-9c78-e84883124ea0.png)

With regard to the "on board" component, it is good practice to include a cosmetic of the plug component footprint as follows:

Create a copy geometry inside the components of the corrispettive plug component:

![copygeom2](https://user-images.githubusercontent.com/53296021/190201137-0ba37c25-cc23-4405-bfa7-a056be5ee9f1.JPG)

Use the sys MATE_CONN to fix the geometry

![copygeom3](https://user-images.githubusercontent.com/53296021/190201255-873d049b-6b32-4688-bcef-d2c8ac5fb863.JPG)

Copy all surfaces of the plug ( you can select a surface and keeping pressed SHIFT select an an adjacent surface, use CTRL to add other surfaces)

![copygeom4](https://user-images.githubusercontent.com/53296021/190201660-78b7a344-c4b9-4d67-bb34-6be919502105.JPG)

rename the features of the copy with plug_"filename"

![copygeom6](https://user-images.githubusercontent.com/53296021/190201848-ccc13379-9ad5-4539-8f90-5b977a078c99.JPG)

Create a layer called "PLUGS," add the plug surfaces and keep them hidden as defaults.

![copygeom8](https://user-images.githubusercontent.com/53296021/190202013-032865ca-39a8-4d7e-99b5-d38ec58eb14c.JPG)
![image](https://user-images.githubusercontent.com/53296021/190202896-ec0cb749-4ad0-432d-ad0f-85dede464315.png)
