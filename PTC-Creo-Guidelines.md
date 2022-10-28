# Table of contents
- [Assigned vs Computed mass properties](#assigned-vs-computed-mass-properties)
- [Borrow a Creo license for offline usage](#borrow-a-creo-license-for-offline-usage)
- [Create a new material for shared library](#create-a-new-material-for-shared-library)
- [Save file with Commercial license](#save-file-with-commercial-license)

# Assigned vs Computed mass properties
In Creo generally you can check the mass properties of an assembly or a part using the function `Analysis > Mass Properties`.
See the dedicated [help page for Creo 7.0](https://support.ptc.com/help/creo/creo_pma/r7.0/usascii/index.html#page/fundamentals/fundamentals/fund_five_sub/To_Analyze_Mass_Properties.html).

If the assembly contains **at least one part** that has `Assigned` mass properties, then you will see the radio button 'Computed'/'Assigned'.

![assigned-computed-mass](https://user-images.githubusercontent.com/8970230/168286392-f0862849-4380-4f8e-8572-28de685f7a52.JPG)

> **In our assemblies sometimes we use components that have `Assigned` mass properties (e.g. shrinkwaps), because of this it is important to select the button 'Assigned' when computing the mass properties for this kind of assemblies.**

# Borrow a Creo license for offline usage
1. Right-click any Creo shortcut.
1. Select _open file location_.
1. A folder will open. Type "borrow" in the search bar.
1. Launch _parametric_borrow.bat_.
![image](https://user-images.githubusercontent.com/84333301/119127000-09c67980-ba34-11eb-9a0b-a5df21679f9d.png)
1. Select the desidered borrowing period in days.

# Create a new material for shared library
1. Open an existing part or create a new one.
1. In the Model Tree, right-click Materials, click `Edit Materials`. A new window will appear. Click `Create new solid material` (liquid material is also an option, although quite rare).  
    <p align="center">
    <img  src=    "./pictures/new-material.png"
          title=  "new-material.png"
          width=  "">
    </p>
1. Fill in the required info. _Name_, _Description_, _Density_, _Poisson's Ratio_, _Young's Modulus_ are **mandatory** fields. The `Name` must respect _{a naming convention TBD}_, it must contain only alphanumeric characters, hyphens or underscores (like standard Creo files). Please **use lower case letters only** to help with alphabetic sorting. The `Description` must be filled in with a short description of the material and the source which the numeric data have been taken from, like datasheet or the name of an online material database (e.g.: [matweb](https://www.matweb.com/), [campusplastics](https://www.campusplastics.com/)). Please **check the unit of measurement** of the numeric fields. Optionally, the Appearance section can be adjusted to give a realistic color and texture to the material. Once ready, click `Save to Library`.
    <p align="center">
    <img  src=    "./pictures/material-definition.png"
          title=  "material-definition.png"
          width=  "">
    </p>
1. Choose an easy-to-reach local path to temporarily store your material file. Desktop recommended. Please keep the name you decided during the Material Definition phase.
1. In GitHub, go to your own fork of `cad-libraries`, then navigate `/config/materials`. (If you never forked `cad‑libraries` before, this is a good chance to do so!)
Click `Add file`, `Upload files`.
    <p align="center">
    <img  src=    "./pictures/upload-files.png"
          title=  "upload-files.png"
          width=  "">
    </p>
1. Here, drag and drop your file, insert a comment for your commit, select _Create a new branch for this commit and start a pull request_ and rename the branch that will be associated to the pull request as you prefer. Please note that you can submit more than one material in the same commit or add more commits to the same PR branch if you need to. Once ready, click `Propose changes`.
    <p align="center">
    <img  src=    "./pictures/propose-pr.png"
          title=  "propose-pr.png"
          width=  "">
    </p>
1. In the pull request, choose a reviewer. Any @icub-tech-iit/silo-mech member will do. Also, please check that the pull request is targeting the master branch of the official `cad-libraries` repo (aka the upstream repo).
1. If you are the reviewer, check that the mandatory fields are filled in and have realistic values - order of magnitude.
1. Merge or close pull request depending on the discussion with the reviewer.

If the pull request is succesfully merged, the new material will become available in the official `cad-libraries` path, ready to be used in Creo.
    <p align="center">
    <img  src=    "./pictures/material-added.png"
          title=  "material-added.png"
          width=  "">
    </p>

# Save file with Commercial license
Sometimes to work with non-educational partners we have to save our files with the commercial license. For this purpose follow these simple steps.

![image](https://user-images.githubusercontent.com/53296021/129549076-d330ce52-198a-46c1-9219-217a056a868e.png)

![image](https://user-images.githubusercontent.com/53296021/129540219-ab29c985-8850-4c97-b031-38eb09924500.png)

![image](https://user-images.githubusercontent.com/53296021/129542292-e498badb-ecb5-4b14-be6a-0df127ffc9c6.png)

Now save the part and remember to un-check the license `EDU_Com Convert`.