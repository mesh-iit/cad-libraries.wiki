On the overall robot assembly we should not mount the original assembly, but an "envelope" that will have a link to the original undergoing the changes, but will result as a single part.
Here is below how to proceed to create it:

1. Create the envelope by double click of the "default Envelope Rep" command.

![env02](https://user-images.githubusercontent.com/53296021/190186041-71c3ba1d-65b7-40b7-b5ee-f4295b5eddd5.jpg)

2. Create the envelope with part name as "boardName_MPCA" using as "Envelope name" the name "ENV_BOARD" as we decided last time.

![env03](https://user-images.githubusercontent.com/53296021/190186811-fe54a130-0108-462f-a4fb-702515ebb33c.JPG)

use the "start part" standard

![start-part02](https://user-images.githubusercontent.com/53296021/190186993-8431926e-eb73-40d5-934a-4130c8dc59d6.png)

3. Remember to add all Datums we'll need... for example all "MATE_CONN" sysco

![env04](https://user-images.githubusercontent.com/53296021/190187169-5e233b41-1919-4aaf-b32c-49e04b6a525a.png)

4. Use "autocollect" feature

![env05](https://user-images.githubusercontent.com/53296021/190187254-3d0c8537-52d0-438d-bc16-920aae4cb5bd.png)

5. select "solidify resulting geometry"

![env06](https://user-images.githubusercontent.com/53296021/190187358-2788f685-efca-47de-8f08-df93e538038e.png)

6. After move selection to "manual update"

![env07](https://user-images.githubusercontent.com/53296021/190187448-16b19502-9e2b-4cd9-b426-bfb2e5cf81e5.png)

7. Create the envelope
You will find the envelope in the end of the tree

![env08](https://user-images.githubusercontent.com/53296021/190187583-24492c8f-5b8a-42b3-b7ae-c12afb90ccf3.JPG)

This part is exactly the part you will have to go and assemble on the robot.

![final](https://user-images.githubusercontent.com/53296021/190187862-f5895fef-8d71-4576-b419-c09a1186e3ab.JPG)

8. Assign the mass of the assembly to the envelope.
    - First, save the mass of the PCA assembly to an external file, following the [official Creo help webpage](https://support.ptc.com/help/creo/creo_pma/r10.0/chinese_tw/index.html#page/simulate/simulate/guide_assgn_massprops.html) under the section _Subassembly_, if needed. It is suggested to leave the default name and location unchanged.
    - Then, with the envelope part active, follow the commands `File, Prepare, Model Properties, Mass properties (change)`.
    - Switch the drop down menu to _Fully assigned_, browse your file - unless the default name was too long and got truncated, it should be detected automatically - and the clic `OK`.

<p align="center">
  <img  src=    "./pictures/assign_mass_prop.png"
        width=  "">
</p>




