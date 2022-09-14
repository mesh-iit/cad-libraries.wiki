## Creating the Mechanical Assembly MPCA
ECAD assembly mode provides a dedicated environment for creating and managing ECAD assemblies. In an ECAD assembly, the board is created in the context of the assembly and IDs are created automatically for all objects relevant to ECAD. These objects include hole features, ECAD areas, and components. 

You can create a Mechanical Assembly PCA as shown following:

![step-100](https://user-images.githubusercontent.com/53296021/190167958-01ff8a41-50a1-4ab0-aa47-84d537c4eb17.jpg)

The Create Component dialog box opens. Click `assembly` and select `ECAD` from the Sub-type list.
Remember to remove the selection from `use default template`
Click OK and on the following screen select the appropriate template:

![step-101](https://user-images.githubusercontent.com/53296021/190168084-ac6ceaa0-7c2d-47d8-9fda-3bdb8ec5ded9.jpg)

your electronic assembly is ready

## Creating the Board Shape

To create the board, open the ECAD assembly e click on the button "create board" directly inside the assembly:
see the picture below for the details:

![step-3](https://user-images.githubusercontent.com/53296021/190168334-b9e619b1-9ac9-4a51-a8b0-948c3c93f2e5.jpg)

follow the same steps to use the right template when you created the assembly:

![step-5](https://user-images.githubusercontent.com/53296021/190168378-6cf4b3c9-742e-4c0a-8f6f-59619577b0f8.jpg)

In the Model Tree, notice the following icons:
-   _Mechanical Assembly MPCA_.
-  _Board Shape MPCB_.

![step-6](https://user-images.githubusercontent.com/53296021/190168534-3107d5f7-b461-4755-a035-9e4763bbf085.jpg)

## Defining the board geometry
In an open _Mechanical Assembly MPCA_, perform one of the following actions:
- Click ![button-1](https://user-images.githubusercontent.com/53296021/190169142-9d6c8d3f-87b5-400c-90d9-3657d90be4c8.png) `Create/Edit Board`.
- In the Model Tree, select the board part, right-click and choose `Activate`.

> _there are two ways to proceed:_
> _Activate the prt directly from the assembly or open the prt._
> _In any case, the PWB-Profile can only be created from the ECAD assembly._

The Model tab appears and the board opens in the graphics window.
- Choose a tool from the Shapes group to create the first board segment.

![step-8](https://user-images.githubusercontent.com/53296021/190169299-b8073ddc-9fb3-4e4e-a59c-be89f20cc549.JPG)

The PWB-profile of the circuit board must be created in the X,Y plane with the Z axis facing you.
This will avoid problems when working with programmes such as PADS

![step-9](https://user-images.githubusercontent.com/53296021/190169396-283616aa-d7a0-4804-89fc-80cdccfde7fc.JPG)

- To create additional board segments or geometry, use the tools in the Shapes, Engineering, Bends, and Editing groups. 

![step-10](https://user-images.githubusercontent.com/53296021/190169506-c48af5c6-1fb6-4479-a6cf-5f0c56dc1552.JPG)

![step-11](https://user-images.githubusercontent.com/53296021/190169533-657dc367-1327-4c26-b95f-ecd9e9743be8.JPG)

ATTENTION!!!
As you can see in the ECAD assembly, the programme automatically generates the origin of the board in the bottom left-hand corner.

![step-12](https://user-images.githubusercontent.com/53296021/190169657-d1f32f67-6d32-46a7-badf-3c92660699fb.JPG)

In order to have a stronger change control, you should edit the board origin and make it match the basic co-ordinate system of the PRT model.

![step-13](https://user-images.githubusercontent.com/53296021/190169753-b591724f-7d21-4da2-bee8-b229d0cbf650.JPG)

![step-14](https://user-images.githubusercontent.com/53296021/190169780-0f924a42-309c-4034-9748-5e6282092a32.JPG)

## Setting board Parameters and general rules
- Check that the Parameter `BOARD_THICKNESS` is properly compiled with the thickness of the board (e.g. 1.6).
- Check that the `Material` is properly set in the model tree (e.g. VT-FR4).
- Use the same description you can find in Wingst

![step-15](https://user-images.githubusercontent.com/53296021/190169922-29c6b8e4-e23a-4c01-9931-98fbbc768121.JPG)

## Inserting holes
In the board model, if you need to define holes for fixing purposes, you shall use the `Hole` feature.

![step-17](https://user-images.githubusercontent.com/53296021/190170071-8484a7b7-0239-4c47-9f44-3e0388fb2835.JPG)

![inserting-hole](https://user-images.githubusercontent.com/53296021/190170896-9efcf52c-ee2d-4ffe-8022-1c6f1d504832.png)

Holes are transferred to ECAD design, so you must specify if they are plated or not. To do this, the Family table `HOLE-PCB` is available ( see also "Placing components" section ):

![step-18](https://user-images.githubusercontent.com/53296021/190170814-8dbc6049-0d55-4827-8750-14e63453b88c.JPG)

![inserting-hole2](https://user-images.githubusercontent.com/53296021/190171064-60191133-5968-4177-9796-44f4398206e7.png)

choose the appropriate hole to assemble on the board assy

![step-19](https://user-images.githubusercontent.com/53296021/190171156-ebcc9ca6-bad0-4256-8c58-1cede954b4ce.JPG)

Each instance of this Family table includes information about hole diameter, plating, keep-out and copper area. <br>
Go to _Mechanical Assembly MPCA_ level and for each hole place (as component) an instance of the `HOLE-PCB` Family table, choosing from the following list:

![step-16](https://user-images.githubusercontent.com/53296021/190171241-8b0b4f44-bd83-49d0-8235-24d9cadd8453.JPG)

Use the flexibility feature to define the right PCB thickness of the surfaces of the hole

![step-20](https://user-images.githubusercontent.com/53296021/190171308-d00d8ddb-b09c-44a5-9725-4a917c7ac227.JPG)

![step-21](https://user-images.githubusercontent.com/53296021/190171326-68ac4fc6-9228-419f-96a4-5eed7f9afd68.JPG)

use the axe and the top plane to place the hole overlapped the feature hole

![step-22](https://user-images.githubusercontent.com/53296021/190171424-ca1a244b-2996-4193-b6a8-825c57b2b680.JPG)

According to Electronic teams , define the right ECAD_REF_DES to identify the holes ( usually are H1, H2, H3.... etc)

![step-23](https://user-images.githubusercontent.com/53296021/190171491-8a726e46-6e17-42d6-bff7-8ae0adb3c1f6.JPG)

## Inserting ECAD areas
ECAD areas are 2D closed loop areas used for reserving space. Placement and user defined areas can have a height restriction as well. ECAD areas aid in design work by conveying specific restrictions or functions in the designated area. ECAD areas are created as cosmetic features on the board part.

Placement keep-in and keep-out areas and user defined areas can have a closed 3D volume, represented by a quilt. Use these quilts to perform a clearance and interference check to determine whether an ECAD component violates the restrictions for the keep-in, keep-out and user defined areas, even if the component is entirely within the keep-out volume.

Remember the following characteristics of keep-in and keep-out areas:
- In the ECAD Area tab, use the Name box in the Properties tab to name ECAD area features.
- You can display place restriction and user defined areas as 3D volumes provided the value of their height is greater than 0.0. Redefine the feature attributes and select or clear the 3D Volume option.

To Add or Edit an ECAD Area, choose one of the following options:
- Click ![image](./img/create-edit-board-thumbnail.png) `Create/Edit Board`.
- In the Model Tree, select the board part and right-click and choose `Activate`.

The ECAD Area tab opens.

![step-24](https://user-images.githubusercontent.com/53296021/190171577-60b99d28-95cb-4ec4-b2e1-8d62d0625343.JPG)

The following ECAD areas are available for reserving space:
- `Place restriction region`.
  - **Keep-in**—Restricts placed components inside this region. You can specify a height above, below, or on both sides of the board to create a volume. The default height is zero.
  - **Keep-out**—Restricts component to lay outside this region. You can specify a height above, below, or on both sides of the board to create a volume. The default height is zero.
  - **Region**—Groups components with the same function.

- `Route restriction region`.
  - **Keep-in**—Reserves space specifically for routing. No drilling is allowed in this region, for example.
  - **Keep-out**—Reserves space where no routing is allowed.

- `VIA restriction region`.
  - **Keep-out**—Reserves space where you cannot create VIA holes.

- `Flexible restriction region`—Provides a region that is not rigid. Informs an ECAD user working in 2D or 2.5D where the board is flexible and not rigid. This option is available only in an ECAD assembly.

- `User defined restriction region`—Reserves space for a user defined area. The type and color of the area is set by a *.csv file containing a list of company defined areas. This option is available only in an ECAD assembly.

ECAD areas are defined by a normal sketch and are created in the same way as you create a curve on a surface.

it is good practice to activate the hatching to better identify the areas in 3D, in any case it is advisable to leave these features normally HIDE in the model tree.

![step-25](https://user-images.githubusercontent.com/53296021/190171979-2fec483b-0507-4c96-8492-b8d5fa35f38a.JPG)

leaving the box 'Trim to boudaries...' ticked. the keep out will be automatically created following the main profile

![step-26](https://user-images.githubusercontent.com/53296021/190172047-ae03b635-5ccb-46bc-93b0-bf9ad96e1b59.JPG)

![step-27](https://user-images.githubusercontent.com/53296021/190172075-80702528-07cb-4a13-8157-95f58825f788.JPG)

## Placing components
With the _Mechanical Assembly MPCA_ open, the main command to place components in Creo is `Assemble`:

![step-28](https://user-images.githubusercontent.com/53296021/190172125-a4790b9b-9364-473e-bc40-d9fe8890bf74.JPG)
 
`Assemble` can be used in two ways:

- assemble will use standard Creo assembly constraint type.
- assemble-relative-to-board will use **Top** or **Bottom** board sides + offset coordinates.

![placing-components_2](https://user-images.githubusercontent.com/53296021/190172890-f44116b0-1b8f-4335-b8cb-7cb75fda39ab.png)

Use the correct method for your specific case.

## ECAD Model Tree Parameters
After placing a component in an ECAD assembly or subassembly, you must assign its reference designator.
- Add in the model tree the ECAD parameter called `ECAD_REF_DES`.
- Assign to each component a _STRING_ value matching with the electrical schematic design.

![step-29](https://user-images.githubusercontent.com/53296021/190173206-a407233e-95e1-4b10-9c31-c2e83902c746.JPG)

## Best practice to add mechanical parts

Could be happen that in an electronic board we need to assemble mechanical parts in addition to electronic components, such as heat sinks or hardware.
In this case, it is preferable to place the mechanical elements at the top of the model tree.
The "hole" components should also be inserted at the top of the model shaft since they are considered mechanical components

![step-30](https://user-images.githubusercontent.com/53296021/190173271-e70bb78d-3c12-4f94-aa02-0573afffb485.jpg)

However, it is very important to agree with the electronics team on the right circuit references (ECAD_REF_DES) to be included both in schematics and in the ECAD assembly

![step-31](https://user-images.githubusercontent.com/53296021/190173307-5222ac26-1a38-4f0f-88c8-b6f0048cdeda.jpg)

## Now you are ready to start the ECAD Collaboration


