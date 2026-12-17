- [CAD system](#cad-system)
- [Component coding](#component-coding)
    + [Code length](#code-length)
    + [Commercial components coding standard](#commercial-components-coding-standard)
      - [Technical standards](#technical-standards)
    + [Components with long codes](#components-with-long-codes)
    + [Description for commercial parts](#description-for-commercial-parts)
    + [Custom parts and assemblies coding](#custom-parts-and-assemblies-coding)
      - [Project identifier (`AAA`)](#project-identifier---aaa--)
      - [Assembly identifier (`BBB`)](#assembly-identifier---bbb--)
      - [Model type identifier (`CC`)](#model-type-identifier---cc--)
      - [Optional string coding (`EEE`)](#optional-string-coding---eee--)
  * [Other guidelines](#other-guidelines)
- [CAD documentation standards](#cad-documentation-standards)
  * [Standard parts](#standard-parts)
    + [Part description](#part-description)
    + [Tolerance classes](#tolerance-classes)
      - [Dimensional tolerance classes](#dimensional-tolerance-classes)
      - [Geometric tolerance classes](#geometric-tolerance-classes)
    + [Standard part for commercial components](#standard-part-for-commercial-components)
      - [Mass properties of commercial parts](#mass-properties-of-commercial-parts)
  * [Standard assembly](#standard-assembly)
    + [Assembly description](#assembly-description)
  * [Other standard files](#other-standard-files)
- [Possible categories](#possible-categories)
    + [Special cases and examples](#special-cases-and-examples)
      - [Categories for custom components made by external companies](#categories-for-custom-components-made-by-external-companies)
      - [Categories for frame-less motors](#categories-for-frame-less-motors)
      - [Categories for strain wave (a.k.a. Harmonic Drive) speed reducers](#categories-for-strain-wave--aka-harmonic-drive--speed-reducers)
      - [Categories for worm gear speed reducers](#categories-for-worm-gear-speed-reducers)
      - [Categories for lead screws and ball screws](#categories-for-lead-screws-and-ball-screws)
    + [Reworked components](#reworked-components)
      - [Reworked commercial component](#reworked-commercial-component)
      - [Simultaneous minor modification of a reworked component and custom parts](#simultaneous-minor-modification-of-a-reworked-component-and-custom-parts)
      - [Modification of a cast part](#modification-of-a-cast-part)
      - [Length-based flexible elements](#length-based-flexible-elements)
    + [Sheet-metal assembly with commercial inserts (e.g. PEM)](#sheet-metal-assembly-with-commercial-inserts--eg-pem-)
    + [Sheet-metal assembly with custom inserts](#sheet-metal-assembly-with-custom-inserts)
    + [Cover with helicoils and threaded holes](#cover-with-helicoils-and-threaded-holes)
    + [Plastic components with helicoils and threaded holes](#plastic-components-with-helicoils-and-threaded-holes)
    + [Modified commercial motor](#modified-commercial-motor)
- [Materials](#materials)
- [Revision management](#revision-management)
    + [New part code vs. advancing the part revision number](#new-part-code-vs-advancing-the-part-revision-number)
    + [New assembly code vs. advancing the assembly revision number](#new-assembly-code-vs-advancing-the-assembly-revision-number)
    + [Special cases revision management](#special-cases-revision-management)
    + [Component without drawings' revision management](#component-without-drawings--revision-management)
- [Skin patches generation procedure](#skin-patches-generation-procedure)
- [Annotation feature creation procedure](#annotation-feature-creation-procedure)
- [Tools creation procedure](#tools-creation-procedure)
- [Production documentation](#production-documentation)
    + [Sharing documentation with external suppliers and IIT mechanical workshop](#sharing-documentation-with-external-suppliers-and-iit-mechanical-workshop)
- [Drawing conventions](#drawing-conventions)
    + [Drawings templates](#drawings-templates)
    + [Part drawings](#part-drawings)
    + [Revision tables](#revision-tables)
    + [Sheet metal components drawing conventions](#sheet-metal-components-drawing-conventions)
    + [Drawing conventions for reworked components](#drawing-conventions-for-reworked-components)
    + [Drawing conventions for mirrored parts](#drawing-conventions-for-mirrored-parts)
- [Robot assembly coding](#robot-assembly-coding)
- [External Collaborations](#external-collaborations)

# CAD system
The mechanical design and documentation of the projects of the iCub-Tech Facility shall be performed with Creo Parametric by PTC. Ask the office for the current Creo version in use.

# Configuration, Libraries and standard files
The PTC Creo [Start In](https://www.ptc.com/en/support/article/CS23977) folder must be set to the location where the [`cad-libraries`](https://github.com/icub-tech-iit/cad-libraries) repository has been cloned. This ensures that the correct `search_path.pro` and `config.pro` files are used. More specifically:

- The [`libraries`](https://github.com/icub-tech-iit/cad-libraries/tree/master/libraries) folder contains the CAD models of all commercial components used in our assemblies, including electronics, fasteners, motors, and gears.
- The [`materials`](https://github.com/icub-tech-iit/cad-libraries/tree/master/config/materials) folder contains the material definitions that can be applied to CAD models.
- The [`proe_drawing_formats`](https://github.com/icub-tech-iit/cad-libraries/tree/master/config/proe_drawing_formats) folder stores the drawing frames used for technical documentation.
- The [`standard_files`](https://github.com/icub-tech-iit/cad-libraries/tree/master/config/standard_files) folder contains the default `Start Parts` and `Assembly Templates` that must be used to generate all CAD models.

Additional information is provided in the following sections.

# Component coding
This section describes the mechanical CAD components coding standard for the iCub Facility projects.
This coding scheme shall be used in all the design and development activities of the project as it is mandatory to maintain file traceability.
The coding allows the definition of a unique alphanumeric code for each file produced in the design process from part files to assembly drawings.
Proper coding is also mandatory to avoid issues with the department's ERP software (WinGST), which relies on the consistency of component coding.
There are two types of items: `custom` components or assemblies and `commercial` available components.
These two types of items require two types of coding that are described hereafter.

### Code length
The total length of the code must never exceed **33 characters**.

### Commercial components coding standard
The code for commercial components is composed as follows:

`AAA_BBB`

where `AAA` is the producer name (eventually shortened) and `BBB` is the producer code.

Exceptions: Screws and fasteners, Misumi components, bearings.

Any spacing within the producer code `BBB` shall be replaced by a `-` (hyphen). If it contains a `.` (dot) or `(` and `)` (parenthesis), then it shall be replaced by an `_` (underscore).
Example: `M 2.5` should be `M-2_5`.

#### Technical standards
For standard commercial components and fasteners we use the `ISO` standard, when not available we use the `DIN` standard.

### Components with long codes
It is possible that the commercial code of the component to be codified is longer than the available part code characters (limited to 34 in Creo Parametric).
In this case, there are two options:
- The last four characters of the part code are replaced by `_VCC`, where CC is a two-digit number indicating a specific variant of a given product.
  - example: `faulhaber_2224u024sr_22ekv_v01`
- We use a short name for the manufacturer.
  - List of shorted manufacturers:
    - Harmonic Drive -> `H-DRIVE`
    - Kollmorgen     -> `KMORGEN`

Further information regarding the product code shall be integrated into the part description, and/or within the ERP/PLM software being used for the production of components.

### Description for commercial parts
For mechanical parts especially, it is advised to use the following structure whenever possible:

`[General description], [measures], [optional: material], [optional: other features]`

- About _General description_. If a ISO or DIN norm is available, it should be put here. Avoid spaces between letters and numbers in the norm, as in `ISO2338B`.
  - e.g.: `Parellel Key DIN6885A`.
  - for rolling-element bearings, refer to descriptions used in https://www.skf.com/group.
- About _measures_. If a standard is available, use it; otherwise, use `[Dimension]=[Value]`. `mm` it is best omitted whenever the unit is millimeters. Avoid inserting unnecessary spaces between values and `x` or `=` or units. This makes it easier to search for items by description in the database. Use dot (`.`) as decimal separator. 
  - e.g.: `M3x10` for screws.
  - e.g.: `16.5x1.5` for o-rings.
  - e.g.: `7x11x2.5` for rolling-element bearings.
  - e.g.: `d1=2.5 d2=4 d3=6.5 b1=3 b2=0.75` for flanged bearings made by Igus.
- About _optional: material_. It may be omitted when the material is obvious or does not create ambiguity whatsoever.
  - e.g.: can be omitted for regular carbon-steel rolling-element bearings (for stainless steel it should be specified, instead).
  - e.g.: can be omitted for Harmonic drive gearboxes.
- About _optional: other features_. Insert here other possible distinguishing features.
  - e.g.: shield on both sides` for bearings.

e.g.: `Parellel Key DIN6885A, 6x6x28, stainless steel`.

### Custom parts and assemblies coding
All custom components and assemblies shall be coded as follows:

`AAA_BBB_CC_DDD_EEE`

where:

* `AAA` is a short (5 letters or less) acronym describing the project
* `BBB` is an incremental number identifying the main assembly to which the part or assembly belongs
* `CC` is a type identifier (that explains what the file is)
* `DDD` is an incremental part or assembly group identification number
* `EEE` is an optional string that is used to help identify main assemblies (see below).

#### Project identifier (`AAA`)  
Some currently used project codes are:
* `ICUB3`
* `CER`
* `ECUB`

Furthermore specific identifiers are used for the following special cases:
* `IC` - Commons coding  
The commons coding shall be employed in the cases in which parts can be used on multiple projects (e.g. force-torque sensors, some electronic assemblies, and the iCub heads).
In these cases, the component is common to multiple projects hence shall be codified with the commons coding style.
The commons coding prefix is IC.
* `IG` - Gadgets coding  
Some parts and assemblies are optional add-ons for the robot and, as such, are not placed inside the full-featured robot assembly. These components are referred to as "gadgets" and are coded with the IG prefix.
* `IT` - Tools coding  
These are custom parts and assemblies that help mount and dismount robot components, test or debug solutions as a setup, prepare or mechanically transform other parts. They are not typically part of the robot assembly and should not be accounted for in the BOM. See the dedicated section to learn the tools creation procedure.

#### Assembly identifier (`BBB`)
The active codes and assemblies are listed on the main assemblies list page. Whenever a new project or setup is issued the code shall be added to the projects/setups list.  

#### Model type identifier (`CC`)
Currently used type identifiers (`CC` part of the code) are:

* `P` for parts
* `M` for mirrored parts (TBD)
* `G` for sub-assemblies
* `A` for top-level assemblies
* `R` for reworked components (see section)
* `SK` for skeleton model


#### Optional string coding (`EEE`)
These last characters are occasionally used mainly to quickly identify the main robot sub-assemblies. They are useful but not mandatory and should be used only for really high-level functional sub-assemblies (head, lower body, upper body...).

## Other guidelines
**Component codes shall be unique**.
Assigning the same code to a part and to an assembly, although possible within the Creo Parametric workflow shall never be done, as this creates failures when transferring the BOM to the ERP software.

# CAD documentation standards
This section presents the set of rules to be followed for the right definition of CAD files.
The proper definition of CAD files is of the utmost importance for the production phase of the robot.
Indeed, the production phase of the robot is partially automatic and automatic processes heavily rely on the correct definition of part and assembly information.

## Standard parts
Each 3D model file contains a series of additional data besides the geometric information.
The additional data are stored in the default start parts, and are inherited automatically every time a new part or assembly is created from these:

* [start part](https://github.com/icub-tech-iit/cad-mechanics/blob/master/config/standard_files/start_part.prt.1)
* [start assembly](https://github.com/icub-tech-iit/cad-mechanics/blob/master/config/standard_files/start_asm.asm.1)
* [sheetmetal start part](https://github.com/icub-tech-iit/cad-mechanics/blob/master/config/standard_files/sheetmetal_start_part.prt.1)
* [reworked start part](https://github.com/icub-tech-iit/cad-mechanics/blob/master/config/standard_files/reworked_start_part.prt.1)
* [ECAD start part](https://github.com/icub-tech-iit/cad-mechanics/blob/master/config/standard_files/start_asm_ecad.asm.1)
* [start part commercial](https://github.com/icub-tech-iit/cad-libraries/blob/master/config/standard_files/start_part_commercial.prt.1).

The standard parts contain views, mass properties settings, and default parameters settings.

Sheet metal components need a start part on their own because they require a metal carpentry technological process, that is completely different from CNC and 3D printed components processes (material removal or additive printing techniques).

The complete list of parameters of the start parts is listed in the following table (some start parts have fewer parameters).

|Symbolic constant|Default value|Type|Comments|
|--- |--- |--- |--- |
|TIPO|XXXX|String|Category of the part (see section)|
|DESIGNED|XXX|String|Acronym of the group designing the part|
|DRAWN|XXXXXXXXX|String|The name of the designer|
|TREATMENT|-|String|The treatment (if any) to be applied to the part|
|REV|0|String|Revision of the part (alphanumeric: A1, A2, A3, …)|
|DESCRIPTION|XXXXXXXXXXXXXXXXX|String|Informative description of the part|
|MATERIAL|ERGAL70|String|The material assigned to the part.|
|DENOMINAZIONE|XXXXXXXXXXXXXXXXX|String|Additional parameter maintained for backward compatibility|
|SUB_DESCRIPTION||String|(optional) sub-description of the part|
|TOL_DIM_CLASS|m|String|Dimensional tolerance class|
|TOL_GEOM_CLASS|K|String|Geometric tolerance class|

The `DENOMINAZIONE` and `MATERIAL` parameters are compiled automatically by CreoParametric and are filled by the system at the first regeneration of the part.  
The material of the start part is set to ERGAL70\. Standard materials can be loaded from the material [library folder](https://github.com/icub-tech-iit/cad-mechanics/tree/master/config/materials).

**Note**: The part description and revision fields will be used for the preparation of the project BOM. It is of the utmost importance that the fields are filled properly and with meaningful content.

### Part description

The `DESCRIPTION` parameter shall be compiled as described in section 2.1 of the NASA GSFC X-673-64-1F, ENGINEERING DRAWING STANDARDS MANUAL.  
Prescriptions are as follows:

> <cite>**Drawing Title**  
> General information for the selection or development of a drawing title is as  
> follows:  
> a. The title should be as brief as possible but should contain sufficient information to categorize the part properly and to distinguish it from other similar parts.  
> b. The drawing title shall consist of the following:  
>   1\. Identifying a noun or a noun phrase.  
>   2\. The most significant modifier or modifying phrase.  
>   3\. The next most significant modifier or modifying phrase.  
>   The noun or noun phrase establishes a basic concept of an item. The modifiers serve to narrow the area of concept established by the basic name. A modifier is separated from the noun or noun phrase by a comma and from any preceding modifier by a comma. The type designator and/or any additional modifiers required to further identify an item are separated from the first part of the title by a dash. Where applicable, the word “ASSEMBLY” shall be used as the last word of the noun phrase.  
>     EXAMPLES:  
>       “Beam, Hoisting, Guided Missile”  
>       “Cover, Protective, Rocket Motor—Forward Section”  
>       “Cabinet, Electrical Equipment—CY-147”                
>       “Transportation—Dolly Assembly, Earth Satellite”  
> c. The noun, or noun phrase, is never abbreviated. Abbreviations are used in the modifiers only when space is limited. [...]  
> d. When one drawing supersedes another, the new drawing, when practical, has the same title.  
> e. Parentheses are not used to enclose any portion of the drawing title.  
> [...]</cite>

### Tolerance classes

For filling the dimensional and geometric tolerance classes parameters refer to the "General ISO Geometrical Tolerances" standard ISO 2768.

#### Dimensional tolerance classes

The dimensional tolerance classes for linear dimensions are reported for reference in the following table.

||f (fine)|m (medium)|c (coarse)|v (very coarse)|
|--- |--- |--- |--- |--- |
|0.5 up to 3|±0.05|±0.1|±0.2|-|
|>3 up to 6|±0.05|±0.1|±0.3|±0.5|
|>6 up to 30|±0.1|±0.2|±0.5|±1.0|
|>30 up to 120|±0.15|±0.3|±0.8|±1.5|
|>120 up to 400|±0.2|±0.5|±1.2|±2.5|
|>400 up to 1000|±0.3|±0.8|±2.0|±4.0|
|>1000 up to 2000|±0.5|±1.2|±3.0|±6.0|
|>2000 up to 4000|-|±2.0|±4.0|±8.0|

Permissible deviations in mm for ranges in nominal lengths for tolerance class designators.

**Note**: these values shall be written in lower case.

#### Geometric tolerance classes

||H|K|L|
|--- |--- |--- |--- |
|<= 10|0.02|0.05|0.1|
|>10 up to 30|0.05|0.1|0.2|
|>30 up to 100|0.1|0.2|0.4|
|>100 up to 300|0.2|0.4|0.8|
|>300 up to 1000|0.3|0.6|1.2|
|>1000 up to 3000|0.4|0.8|1.6|

**Note**: these values shall be written in the UPPER case.

### Standard part for commercial components

The commercial components must be imported (or designed) using the dedicated start part [start_part_commercial.prt](https://github.com/icub-tech-iit/cad-libraries/blob/master/config/standard_files/start_part_commercial.prt.1).
In this part, we must fill the parameters `DESIGNED`, `DRAWN`, `DESCRIPTION` and `TIPO`. Refer to the section `Standard parts` for a description.

#### Mass properties of commercial parts

For commercial parts the mass properties are defined by adopting the following procedure:
- take the mass from the datasheet
- compute the volume of the Creo part
- calculate an `average density` as mass/volume
- if necessary, remove all the materials assigned to the part
- assign the `average density` to the material `PTC_SYSTEM_MTRL_PROPS`
![image](https://user-images.githubusercontent.com/8970230/128321970-caba5247-eb14-4b21-9477-aff26c7dc6d4.png)

- check that the mass properties calculation is defined by `Geometry`
![image](https://user-images.githubusercontent.com/8970230/128322336-b9dfd3fb-c3bc-4c69-b850-0d493cb2548d.png)

- -> **finally check that the mass of the Creo part is correct**
- NOTE: check that the radio buttons `Computed` or `Assigned` are not available

![image](https://user-images.githubusercontent.com/8970230/128323158-2a975bb0-b498-4675-ba67-3af0e743dce4.png)

![image](https://user-images.githubusercontent.com/8970230/128323250-af6b15df-70f8-4e71-8806-d00cf3058779.png)

- **NOTE: it is forbidden to assign any material to the part unless the precise material code is defined in the component datasheet**.

## Standard assembly

The standard assembly contains views, mass properties settings, and default parameters settings.  
The parameters of the start assembly are listed in the following table.

|Symbolic constant|Current value|Properties|Comments|
|--- |--- |--- |--- |
|`DESCRIPTION`||String|Informative description of the part|
|`SUB_DESCRIPTION`||String|(optional) sub-description of the assembly|
|`DESIGNED`|`XXXX`|String|Acronym of the group designing the assembly|
|`DRAWN`|`XXXXXXXX`|String|The name of the designer|
|`REV`|`0`|String|Revision of the part (alphanumeric: A1, A2, A3, …)|
|`DENOMINAZIONE`||String|Additional parameter maintained for backward compatibility|
|`TIPO`|`ASM`|String|Category of the part (see section)|

### Assembly description

The `DESCRIPTION` parameter shall be compiled as described in section 2.1 of the NASA GSFC X-673-64-1F, ENGINEERING DRAWING STANDARDS MANUAL (see Standard Part section for details).

> **NOTE: It is forbidden to commit assembly files with hidden parts**.

## Other standard files

Other standard parts are available for:

*   the creation of simulation bodies for mechanisms

# Possible categories

The `TIPO` parameter contains important information regarding the category of the component. This property is recovered automatically from the BOM files, generally for managing the production process.  
The list of possible categories is listed hereinafter:

||CATEGORY|Description|Notes|
|--- |--- |--- |--- |
|1|FAST|Fasteners (screws, nuts, rings, washers, helicoils, etc.)|Part category|
|2|MOTR|Electric motors|Part category|
|3|TRAS|Mechanical transmissions (gearboxes, belts, Harmonic Drives)|Part category|
|4|BEAR|Bearings (ball bearings, linear guides, balls screws, etc.)|Part category|
|5|CUST|Custom mechanical parts (metal, polymers, etc.)|Part category / Assembly category|
|6|PLAS|Freeform custom plastic parts (3D printing, moulding)|Part category / Assembly category|
|7|COMM|Generic commercial components|Part category|
|8|SHTM|Sheet metal parts|Part category / Assembly category|
|9|COVR|Covers (generally plastics)|Part category / Assembly category|
|10|ELTR|Electronics and electric CAD placeholders|Placeholder category|
|11|COSM|Cosmetic CAD placeholders|Placeholder category|
|12|TEX|Textile components / sensitive covers|Placeholder category|
|13|ASM|Assemblies|Assembly category|
|14|REWK|Reworked components|Assembly category|

The values defined in the previous convention were:

*   `COMMERCIALE`: used for commercial components
*   `NO_COMMERCIALE`: used for non-commercial components

These values are to be considered obsolete and shall not be used.

**Note:** the difference between `COVR` and `PLAS` components can be resumed hereafter:
* `PLAS`: plastic assemblies (or parts) where the colour doesn't matter;
* `COVR`: painted plastic assemblies (or parts), with various associated colour variants.

### Special cases and examples

There are special cases when a single component is split into several parts in the CAD model. In these cases, a primary component shall be assigned the respective part category (like `MOTR`, `TRAS`, etc.) whereas all other components shall be assigned a placeholder category (like `COSM`). The following examples below are shown as a reference to address these cases.

- **NOTE EXCEPTION**: For commercial components, if the suppliers have distinct codes for split parts and they are bought separately, then all the individual parts should be assigned the respective part category (like `MOTR`, `TRAS`, etc.).

#### Categories for custom components made by external companies

Custom components made by external companies shall have a category equal to `CUST`.

#### Categories for frame-less motors

Motor Rotors: `COSM`  
Motor Stators: `MOTR`

**NOTE**: For distinct supplier codes, use `MOTR` for both stator and rotor.

#### Categories for strain wave (a.k.a. Harmonic Drive) speed reducers

Circular-spline (A): `TRAS`  
Wave generator (B): `COSM`  
Flex-spline (C): `COSM`

**NOTE**: For distinct supplier codes, use `TRAS` for all components.

#### Categories for worm gear speed reducers

Worm: `COSM`  
Gear: `TRAS`

**NOTE**: For distinct supplier codes, use `TRAS` for both components.

#### Categories for lead screws and ball screws

If the screw/nut combination is sold as a single item the following coding convention shall be employed.  
Screw: `TRAS`  
Nut: `COSM`

**NOTE**: For distinct supplier codes, use `TRAS` for all components.

#### Categories for ball joints

It is convenient to separate the ball from its housing for this kind of component, so that it is possible to assemble it with a ball joint for Creo Mechanism, for example.
Housing: `BEAR`
Ball: `COSM`

**NOTE**: The alias of the ball shall be the same of the housing with `_B` added at the end. See `DIN-ISO12240-1_E_4` for reference.

#### Categories for minor components sold as a part of a kit
When purchasing an item, sometimes minor, separate items come together with it. We can think of them being part of a kit.

Main item: assign the most appropriate category
Minor items: `COSM`

**NOTE**: The alias of the minor component(s) shall recall the more important one's with `_<minor-item>` added at the end. The description shall follow a similar pattern mentioning "<minor-item> part of the kit". See the heatsink `CONNECTTECH_XHG325` and related image below for reference.


<p align="center">
  <img width="1000" alt="immagine" src="https://github.com/user-attachments/assets/f01d5632-a0f3-45d3-ad36-b099a6fb3efc" />
</p>

### Reworked components

Special care shall be taken for what concerns the assignment of categories to components to be reworked or modified.  
In this case, a `REWK` assembly shall be created.  
Some reference examples for common cases are reported hereafter. Some comments have been added to exemplify how these files can be treated in the production phase.

Reworked assemblies shall be created with "material removal features" from the model of the original component (to preserve the fidelity of the mass properties, and to avoid corrupting the model of the base commercial component).

**Note 1**: Family tables representations for reworked components shall be avoided because it corrupts the automatic BOM parsing procedure.  
**Note 2**: The automatic BOM parsing procedure is also corrupted by the case of having a reworked assembly containing a part with the same "alias", even if the files have obviously a different extension (I.E. `CER_010_R_003.asm` rework assembly containing a `CER_010_R_003.prt` reworked component). **This case must be avoided**.

#### Reworked commercial component

The reworking operations shall be inserted at the assembly level, while the base component shall be a part of the sub-assembly.

|**Code**|**Cat.**|**Production phase behaviour**|
|--- |--- |--- |
|`RC_IIT_023_R_014` (assembly)|`REWK`|Send drawings to the supplier|
|> `HPC_ZPG_0-4_100` (commercial gear part)|`TRAS`|Order the commercial component|

#### Simultaneous minor modification of a reworked component and custom parts

The example below is particularly tricky and is shown for reference.

|**Code**|**Cat.**|**Production phase behaviour**|
|--- |--- |--- |
|`RC_IIT_007_G_054` (assembly)|`ASM`|Send drawings to the supplier|
|> `1224N012S_30B20_10-1-256` (motor part)|`MOTR`|Order the commercial component|
|> `RC_TLR_007_P_029` (custom part)|`CUST`|Order the custom component to supplier|
|> `RC_TLR_010_R_027` (pin assembly)|`REWK`|Send the drawings to the supplier|
|>> `DRILL_BIT_0-5` (commercial part)|`COMM`|Order the commercial component|

#### Modification of a cast part

The reworking operations shall be documented at the assembly level, while the base component shall be a part of the sub-assembly.

|**Code**|**Cat.**|**Production phase behaviour**|
|--- |--- |--- |
|`RC_IIT_022_R_005` (assembly)|`REWK`|Send drawings to the supplier|
|> `RC_IIT_022_P_005` (freeform part)|`PLAS`|Have the custom component manufactured|

#### Length-based flexible elements
Mechanical cables, tendons, related sheaths and the like are elements better dealt with as reworked components. Usually, the rework operation consists in cutting a piece of a standard commercial item like a wire coil, for example. This cut is easily quantified by a length value. For this reason, this type of rework shall contain two elements:

<p align="center">
<img src="./pictures/rework-flex.png">
</p>

1. A bulk item representing the starting commercial item. Usually, this part can be found in `cad-libraries`; if not, read _NOTE 1_. You are given the possibility to input the needed length when using `Assemble` and then with `Edit Definition`. Keep an eye on the corresponding measure of unit in WinGST, very often it is _meters_. This item shall appear in the BOM of the reworked component.
2. An embedded part, which serves for graphical purpose and weight. Embedded parts in Creo have no corresponding file since they are saved along with the assembly itself, more guidance on this feature in _NOTE 3_. Assembled by Default, you can name it as you like. This part shall **not** appear in the BOM of the reworked component, just be aware to leave the corresponding box unticked when generating the list.

<p align="center">
<img height="420" src="./pictures/embedded-comp-bom.png">
</p>


For complex geometries, it is recommended to assemble also the reworked component by default and model the embedded part with external references on the upper assembly.  
Be aware that, despite this duality in the representation, the reworked object is one and the same.

> _NOTE 1:_ If the bulk item is not available, create it following the [issue template](https://github.com/icub-tech-iit/cad-libraries/issues/new?assignees=&labels=libraries-request+-+GENERIC&projects=&template=new-generic-component.md&title=%5Bmanufacturer%5D+-+%5Bpart+number%5D+-+%5Bshort+description%5D). Be sure it matches the properties in WinGST.  
_NOTE 2:_ Some items, like tendon sheaths, are cut in length but managed as pieces in WinGST. In this case the length shall be pointed out in a drawing, see `IC_021_R_011` for reference.  
_NOTE 3:_ See Creo Help sections [Working with Embedded Components](https://support.ptc.com/help/creo/creo_pma/r9.0/usascii/index.html#page/assembly/asm/Working_with_Embedded_Components.html#) and [Creating an Embedded Component in an Assembly](https://support.ptc.com/help/creo/creo_pma/r9.0/usascii/index.html#page/assembly/asm/creating_embedded_component_in_an_assembly.html#).

### Sheet-metal assembly with commercial inserts (e.g. PEM)

The drawings of the sheet metal assembly are to be sent directly to the supplier.  
Any commercial insert shall be purchased and added by the supplier. These shall have the `FAST` category but shall be ignored.  
All the internal parts shall have the `COSM` category in order to have them ignored.
The `REV`parameter of the `COSM` part and of the `SHTM` assembly must be the same, every modification both at the assembly level (E.G. PEM replacement) or at the part level (E.G. cosmetic part modification) leads to an increase in the revision of both of them.

|Code|Cat.|Production phase behaviour|
|--- |--- |--- |
|RC_IIT_023_G_013 (assembly)|SHTM|Send drawings to the sheet-metal supplier|
|> RC_IIT_023_P_004 (sheet-metal part)|COSM|Do not do anything|

**Note:** the drawing shall be associated with the sheet-metal assembly (`CER_028_G_041` in the example above).

### Sheet-metal assembly with custom inserts

The drawings of the sheet metal assembly are to be sent directly to the supplier.  
Any custom insert shall be added as an additional model to the assembly drawing.  
All the internal parts shall have the `COSM` category in order to have them ignored.
The `REV`parameter of the `COSM` part and of the `SHTM` assembly must be the same, every modification both at the assembly level (E.G. PEM replacement) or at the part level (E.G. cosmetic part modification) leads to an increase in the revision of both of them.

|Code|Cat.|Production phase behaviour|
|--- |--- |--- |
|RC_IIT_023_G_013 (assembly)|SHTM|Send drawings to the sheet-metal supplier|
|> RC_IIT_023_P_004 (sheet-metal part)|COSM|Do not do anything|


**Note:** the drawing shall be associated with the sheet-metal assembly (`RC_IIT_023_G_013` in the example above).

### Cover with helicoils and threaded holes

The drawings of the cover and its 3D model are to be sent to the supplier.  
The modifications in the cover part can be done at the assembly level, thus sparing one additional level of assembly nesting.

|**Code**|**Cat.**|**Production phase behaviour**|
|--- |--- |--- |
|`RC_IIT_017_G_013` (cover assembly)|`COVR`|Send drawings to the cover supplier|
|> `RC_IIT_017_P_023` (cover part)|`COSM`|Order the cover to the supplier|
|> `HELICOIL_M2_L1-5D` (insert part)|`FAST`|Do not do anything (the supplier will provide the fastener)|

### Plastic components with helicoils and threaded holes

The drawings of the plastic component and its 3D model are to be sent to the supplier.  
The modifications in the plastic component part can be done at the assembly level, thus sparing one additional level of assembly nesting.

|**Code**|**Cat.**|**Production phase behaviour**|
|--- |--- |--- |
|`RC_IIT_001_G_360` (plastic assembly)|`COVR`|Send drawings to the cover supplier|
|> `RC_IIT_001_P_360` (plastic part)|`COSM`|Order the cover to the supplier|
|> `HELICOIL_M2-5_L1-5D` (insert part)|`FAST`|Do not do anything (the supplier will provide the fastener)|

### Modified commercial motor

Motors that are modified after the purchase shall be represented as reworked components.  
Modified motors shall not be represented with family table variants as this causes problems with the WinGST BOM parser.

# Materials
For materials we use the following standards:
- For steel, we use the `AISI` standard.
- For aluminium, we use the `ANSI/AA` standard and the `ISO2107` for the temper designations.

# Revision management

As for the parts and assemblies, everyone has to comply with the agreed revision management protocol.  
Whenever a part or assembly is modified the revision index shall be incremented.  
The revision index is an alphanumeric code composed of a capital letter (A-Z) and a natural number from 1 to 9.  
The revision index sequence will therefore be something like `0`, `A1`, `A2`, `A3`, ..., `A9`, `B1`, `B2`, ... etc

### New part code vs. advancing the part revision number

During the design process, engineers regularly have to decide on whether a new part or change meets the `Form, Fit and Functional` requirements. This methodology concerns both design and BOM components. In order to determine whether to create a new part number or revise before any modification, the engineer should consider the Form, Fit and Functional (FFF) requirements:
- Form is the shape, size, dimensions, mass or other visual parameters which uniquely characterise an item. This defines the “look” of the part or item. Sometimes weight, balance and centre of mass are considerations in ‘form.’
- Fit is the ability of an item to physically interface with all other components. This also includes tolerances modifications.
- Function refers to the action or actions that an object has been designed to perform.

When an engineer assesses the proposed change of a component, they should consider how the change will affect the component. Based on the consideration relative to FFF, the engineer can:

- Create a new component with a new part number (ALIAS):
  - If Form, Fit or Function is affected by the proposed change of the component then the component is not interchangeable therefore a new component should be created. This may be an evolution or derivation of an existing component but should use a new Alias. 

- Revise the component: 
  - If the proposed changes do not affect Form, Fit or Function, then it is typically sufficient to revise that component where the Alias would not change.
  - For example a change to improve manufacturability or correcting a defect would probably warrant a revision.
  - Any new revision must be compatible with all of its previous revision.

Various real-life scenarios exist where following the rules are not always possible but the Form, Fit and Function (FFF) methodology provides a basic robust concept whenever possible. 

### New assembly code vs. advancing the assembly revision number

Every assembly modification needs to be tracked, therefore when an assembly needs to be changed it will either change revision or code. The general rule to be used is that an assembly is to be revised if its bill of materials changes; two cases can occur:

*   one of the parts it comprises changes its code or,
*   the number of components it comprises changes.

In the case, a component of the assembly changes revision the assembly shall not be revised. If the assembly changes substantially in functionality it shall be given a new code.

### Special cases revision management

There are some special cases that require a different revision management logic.
* Sheet-metal assemblies with PEM and inserts
* Plastic assemblies with helicoils and/or reworking actions
* Cover assemblies with helicoils and/or reworking actions.

Briefly, all the special "assemblies" contain a `COSM` part. In these specific cases, `REV` parameter of the `COSM` part and of the `SHTM`/`PLAS`/`COVR` assembly must be the same, every modification both at the assembly level (E.G. PEM replacement) or at the part level (E.G. part modification) leads to an increase in the revision of **both of them**.

### Component without drawings' revision management

Not all components have an associated drawing: typically, these components are `PLAS` and `COVR` components without helicoils nor reworking actions.
In this case, is really useful to add an embossed text related to the `REV` parameter to easily distinguish different revisions of the same component.

**Note:** Only `REV` parameter has to be embossed, other details (such as component code, WinGST code etc) must be omitted.

<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/15085666/96892140-a5394100-1489-11eb-8e5c-fd1f93d63ddd.png">
</p>

<p align="center">
<img height="350" src="https://user-images.githubusercontent.com/15085666/96892306-cf8afe80-1489-11eb-941b-3182169b14e8.png">
</p>

This practice is really convenient and must be applied to `COVR`/`PLAS` components with an associated drawing too, embossing the text over the `COSM` part, because it has the same `REV` parameter of the `COVR`/`PLAS` assembly as previously established.

# Skin patches generation procedure

- The skin patches are components of the TEX (textile) category representing the dielectric compressible and the conductive layers of the robot. They are obviously different for each robot model, in this case, the procedure is referred to as **iCub 2.9**. They are included in the CAD in such a way to have consistency both with the BOM and with the real dimensions, weight and shape of the robot, but they are not meant to be used to create the production flatten quilt: the manufacturer shall design the patches by himself.
- They are modelled by inheriting the geometry from the plastic cover shells, and subsequently placing them inside the assemblies following the same logic as any other part.
- The name convention follows the same standard as any other part.

It is more clear by seeing a practical example:

- The textile skin patch for the left forearm is generated from the cover assembly of the left forearm, where at the moment we have an assembly that contains the two plastic covers shells and is "free-floating".

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/158838641-8ffaaa87-514a-4cb9-8fab-480ef1a966c8.png">
</p>

- The component `RC_IIT_031_P_005` is the left forearm skin patch: it is generated in assembly and is placed inside the assembly using the “default” constraint.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159462259-a48bb465-87f8-44c6-8421-aeb3d67c958e.png">
</p>

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/161021649-b2d058ca-6529-4be6-b3a6-ead45a7826c1.png">
</p>

- From this sub-assembly, the skin can be modelled by copying the appropriate surfaces from the cover components. Once copied the geometry is, its update can be set to the `No Dependency` state.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159466557-5a5fd99b-a4c6-411b-b3be-759327bb6eae.png">
</p>

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/158838932-a56b4ab9-c6f8-469c-8866-911cc26d672a.png">
</p>

- The copied surface can now be thickened to the desired value, 3 mm in this case.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/158839370-6cc2532a-1111-4a8a-a5fe-6688a82d970a.png">
</p>

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159466720-8d971292-9ae2-479c-bef0-fb46ec6fa822.png">
</p>

- The material must be assigned to the part to inherit the mass properties, the default one is `generic_textile_material`.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159464956-33ea0403-ec62-4900-b6d7-347a307f793d.png">
</p>

This is the final result:

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159466123-1d84198c-88a2-4ce1-94c3-223fda6e62b4.png">
</p>

- Every set of skin patches has its colour variants, but they are not managed at a CAD level. They are directly managed by the production department, via WinGST management software.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/15085666/159472481-d924294e-f0d0-4a54-8b42-31448112bcfe.png">
</p>

- The detailed documentation has to be produced by the suppliers after IIT will have sent them the STEP files of the covers where the skin patch will be installed.

# Annotation feature creation procedure
Annotation features are a useful way to add text information to an assembly while having it as an element of the Model Tree. Some examples of prescriptions that can be given with these features: _use thread locker, use IT_xxx_P_yyy tool to assemble, glue with &lt;insert-glue-name-here&gt;_, etc.

In order to create an annotation feature:
1. Check that all the automatically generated annotations for threads are **hidden**. Those hinder all the other useful information when annotations are displayed. If not hidden, follow these brief steps; toggle `Annotation Display` on.

   <p align="center">
   <img height="350" src="./pictures/thread-annotations.png">
   </p>

   Switch the selection filter to `Annotation`, enclose all the annotations in a selection rectangle. right clic, `Hide`.

   <p align="center">
   <img height="350" src="./pictures/hide-annotations.png">
   </p>
   
   Remember to `Save Status` afterwards.

1. Choose a plane to be used for the next annotation under the tab `Annotate`. Use the `Annotation Plane Manager` to edit, create or delete annotation planes. Use the command `Active Annotation Plane` to orient the view according to the current annotation plane.

    <p align="center">
    <img  src="./pictures/annotate-tab.png">
    </p>

1. Use the command `Annotation Feature` (tab `Annotate`), then select the type of note that will be hosted inside the annotation feature. Most of the times, you will want to use a standard leader note.

    <p align="center">
    <img src="./pictures/standard-leader-note.png">
    </p>

1. Insert your text. Begin the sentence with a verb in imperative form, if possible.

    <p align="center">
    <img height="350" src="./pictures/note-example.png">
    </p>

> **Notes:**
> -  Since annotation features are elements of the Model Tree, they must be placed according to the assembly sequence. In particular, sometimes a best practice is to have the annotation feature appeare before the component it refers to (e.g. "use thread locker" for screws). 
> -  It is recommended to rename each feature with a meaningful label, e.g. *USE_THREAD_LOCKER_1*.
> -  Each annotation feature can potentially host multiple notes, however it is advisable to use just one note per annotation feature for most cases.

# Tools creation procedure
`IT IS STRICTLY FORBIDDEN TO ASSEMBLE THE TOOLS IN THE ASSEMBLY WHERE ARE USED.`

In order to create a tool follow this procedure.
1. Before creating a tool, check if the assembly identified (i.e. `BBB`) belongs to one of the families defined in the tool folder [README](https://github.com/icub-tech-iit/cad-mechanics/blob/master/projects/tools/README.md).
 - If you need to create a new family, first send a message on the Teams `Silo Mechanics` channel.
2. Create the tool as a standard part.
1. Fill the part parameters as usual, paying particular attention to the following points.
- The description follows this structure:  
> `tool_tag`, `tool_target`, `additional notes`
- `tool_tag` can assume the values `tool cust` or `tool comm`, depending on the target object being custom or commercial.
- `tool_target` is the main object for which the tool is tailored. It is the drawing alias, in the case of `tool cust`. It is the manufacturer (shortened) + P/N, in case of `tool comm`.
- `additional notes` are left free to the user to better define the tool. It is recommended to keep them brief.

Here is an example:  
_tool comm, SKF 618/4, outer ring interf._

- The tool category (i.e. TIPO) follows the standard rules (CUST, PLAS, etc).

4. Check the material and mass properties of the tool.
1. Add a reference to the tool in the assembly where it is used, following the `Assembling Notes` guidelines (Annotation feature).
1. Prepare the tool production documentation.
1. Add a label to the tool.
	- For 3D printed tools it is mandatory to add the Alias on the part itself (and revision).
	- For other parts a printed label is sufficient.
1. Save the tool in the dedicated [tools folder](https://github.com/icub-tech-iit/cad-mechanics/tree/master/projects/tools).
1. Add the tool to WINGST.

NOTES:
- For tools composed by more than one part it is mandatory to create an assembly that contains all the components. In this case, the assembly Alias becomes the tool tag to be added in the assembly where the tool is used.

# Production documentation

Documents used for producing the robots must be properly maintained and kept up to date.  
The types of files to be exported are specified hereinafter for all the admissible categories. In some cases, it's necessary to realize components' drawings, in other cases 3D file is enough.
Special care shall be taken for sheet-metal assemblies.

||Cat|Description|
|--- |--- |--- |
|1|FAST|No drawings|
|2|MOTR|No drawings|
|3|TRAS|No drawings|
|4|BEAR|No drawings|
|5|CUST|Drawings must be done|
|6|PLAS|Drawings must be done only when the plastic component has helicoils|
|7|SHTM|Drawings must be done|
|8|COMM|No drawings|
|9|ELTR|No drawings|
|10|COSM|No drawings|
|11|ASM|No drawings|
|12|REWK|Drawings must be done|

### Sharing documentation with external suppliers and IIT mechanical workshop
There is a proper procedure, that can be found at the following [link](https://github.com/icub-tech-iit/procedures/wiki/Sharing-documentation-with-external-suppliers-and-IIT-MWS).

For IIT MWS we must use the standard Excel table `BOM.xlsx` stored in the directory [`production_BOM`](../tree/master/production_BOM).

The yellow fields evidenced in the following picture are **optional**.

<p align="center">
<img height="420" src="https://user-images.githubusercontent.com/8970230/109136848-da67df80-7758-11eb-8a1a-a1f2b2954122.png">
</p>

NOTE: For really small workshop jobs, if only 1 or 2 pieces for 3D printed objects are required, we can avoid using the Excel table.

# Drawing conventions

All drawings shall be compiled according to the ISO 128 standard on technical drawings.  
All drawings shall employ the EU projection system.

The code of a part/assembly and the code of its drawing shall be identical.

### Dates in drawings
Every date that appears in a drawing shall have the format `gg-Mon-yy`, where:
- `gg` is the day;
- `Mon` is the abbreviated month in letters (the first letter shall be Capital);
- `yy` is the year, last two digits only.

Take `16-Jul-20` as an example. Please use only hyphens (`-`) as separators. Here is a table with all the allowable values for the abbreviated months:

| Month | Abbreviation |
|-----------|--------------|
| January | Jan |
| February | Feb |
| March | Mar |
| April | Apr |
| May | May |
| June | Jun |
| July | Jul |
| August | Aug |
| September | Sep |
| October | Oct |
| November | Nov |
| December | Dec |

### Drawings templates

Templates for drawings (sizes A0 to A4) are stored in this [repository folder](https://github.com/icub-tech-iit/cad-mechanics/tree/master/config/proe_drawing_formats).  
The drawing templates or "drawing formats" contain tables whose fields are updated automatically from part parameters.  
All drawings shall thus employ the standard formats.

We choose **not** to realize assembly drawings, but **only** part drawings (with the exception of the above mentioned special cases).

Open source parts drawings shall employ drawing templates with the proper license indication.  
These are the ones whose name starts with `robocub`.

Closed source parts drawings shall employ drawing templates without the open source license.  
These are the ones whose name starts with `icub`.

### Part drawings

The main drawing table shall be compiled with all the necessary information.

Required fields are listed hereafter.

|**Parameter**|**meaning**|
|--- |--- |
|MATERIAL|material assigned to the part|
|DWG_NAME|the name of the drawing file|
|SCALE|scale value of the drawing|
|SHEET|sheet number (i.e. for two sheets of the same drawing: 1/2, 2/2, …)|
|DATE|drawing creation date|
|MASS|mass value|
|TREATMENT|treatment assigned to the part|
|UNDIM. ROUNDS|(optional) undimensioned rounds in the part |
|UNDIM CHAMFERS| (optional) undimensioned chamfers in the part |
|ISSUED|the group abbreviation issuing the drawing (e.g. IIT for the iCub Facility)|
|DRAWN|the name of the designer|
|CHECKED|the name of the person checking the assembly|
|APPROVED|the name of the person approving the design|
|REV.|revision of the document (see the section on revisions)|
|DIMENSIONAL TOLERANCE CLASS|Dimensional tolerance class|
|GEOMETRIC TOLERANCE CLASS|Geometric tolerance class|
|ROUGHNESS|Part roughness|
|DESCRIPTION|Description and eventually sub-description of the part|

Most of the parameters (with the exception of `TREATMENT`, `UNDIM. ROUNDS`, `UNDIM CHAMFERS`, `ISSUED`, `DRAWN`, `CHECKED`, `APPROVED` and `REV.`) are filled automatically.

### Revision tables

In the case of part revision, it is mandatory to update drawings and add a revision table.  
The revision table is stored in the `./public/config/tables/` folder.  
The new revision table shall be positioned in the upper part of A4 drawings and in the upper-right corner of drawings in other formats.  
The required parameters are the following (always of the string type).

|**Parameter**|**meaning**|
|--- |--- |
|Reviewer|the group that creates the document revision|
|Description|revision description|
|Zone|(optional) the zone in the drawing where this revision is visible|
|Date|the revision date|
|Drawn|who draws the revision|
|Checked|who checks the revised document|

People reading the drawing shall be helped to quickly identify changed features.  
For this purpose, in the drawing, the revision symbol shall be added close to the dimensions or the features that have changed.

### Sheet metal components drawing conventions

It is mandatory to:

*   show main dimensions in bent views only (see "D" detail in Fig.1)
*   show a flat view must be shown in all parts with many bends ( created by a mandatory variant of the part called `xx_xxx_000_P_000_flat.prt`) (see "A" detail in Fig.1 and Fig.2)
*   show maximum dimensions inside brackets in flattened views
*   show a 3D view in the case of bushes or rivets mounting (see "B" detail in Fig.1) with balloons and BOM table
*   set the parts name as default to show the correct material in the drawing format

Holes dimensions can be represented in the flattened view; hole dimensions shall not be given with respect to features after bends.

It is recommended to:

*   indicate the rolling direction of the material to guarantee the strength of the bent part in the desired direction (see fig.5)
*   add a standard note such as:
    *   NOTES:  
        - The flattened part view is only indicative.  
        - FINISHING: Remove all burrs and sharp edges.  
        - If not otherwise indicated the minimum bend radius is 0.8mm. The radius dimension shown is the maximum dimension admissible. :  
        - In case the bushes are included, use PEM self-clinching or equivalent in accordance with the IIT technical office  
             Repulse the bushes ref.xx according to supplier specification "</div>

<p align="left">
<img height="500" src="https://user-images.githubusercontent.com/15085666/97007302-7e3e4600-1541-11eb-8886-070a21225dad.png">
</p>

**Fig. 1**

<p align="left">
<img height="300" src="https://user-images.githubusercontent.com/15085666/97007321-86968100-1541-11eb-8de7-12e2fc72eeee.png">
</p>

**Fig. 2**

<p align="left">
<img height="500" src="https://user-images.githubusercontent.com/15085666/97007352-93b37000-1541-11eb-92f8-9554e56ed228.png">
</p>

**Fig. 3**

<p align="left">
<img height="300" src="https://user-images.githubusercontent.com/15085666/97007392-a037c880-1541-11eb-82cf-c171f52fafe5.png">
</p>

**Fig. 4**

<p align="left">
<img height="500" src="https://user-images.githubusercontent.com/15085666/97007433-aded4e00-1541-11eb-8283-4397162e53c4.png">
</p>

**Fig. 5**

### Drawing conventions for reworked components
It is mandatory to add a general note in the drawing which declares the _manufacturer_ and the _part number_ the custom piece is reworked from.
For example:
> - Rework from commercial bar: SIT, HTD BAR14-3M/AL

Alternatively, it is possible to use a BOM table.

### Drawing conventions for mirrored parts

In cases where the mirrored parts are sent for production along with the original parts, a separate drawing file for the mirrored part is not strictly necessary.
However, it is important to specify that the production of the mirror-symmetric part should be followed by referring to the drawing of the original part by:
- creating a text note in the drawing file of the original part (see figure below for example)
- adding a note in the product documentation (`BOMforMWS.xlsx` or other related documents)  

The designer shall prepare separate drawings for mirrored parts only for cases when deemed useful by the designer.

![image info](./pictures/mirrordrawing.png)

# Robot assembly coding

Robot assembly coding shall be performed according to the robot assembly variants description.

*   The iCub variants are described in the [iCub variants page](https://github.com/icub-tech-iit/cad-mechanics/tree/master/projects/icub)
*   The R1 variants are documented in the [R1 variants page](https://github.com/icub-tech-iit/cad-mechanics/tree/master/projects/cer)

# External Collaborations

When working with external collaborators, especially with surface-based 3D models like covers, we prefer to receive the following files from external designers:
- Surface-based 3D models define the maximum volume (i.e. the internal skin) of the robot covers.  
- `OPTIONAL`: Solid 3D models that define the desired results (only for reference).  

The IIT internal designers shall then design solid covers based on the provided surfaces. The surfaces can be imported in the parts using an import feature. The import feature in this case must be unique and must be the first feature of the model tree.
