Creo _ECAD-MCAD Collaboration_ is an interactive environment for native ECAD tools, Creo Parametric, and Creo View ECAD. ECAD and MCAD users can propose and share design changes and synchronize the mechanical and the electrical aspects of an ECAD assembly design. Deletion, modification, movement of assembly components and changes to the board outline constitute a design change. 

The incremental EDMD IDX file includes the content of the incremental design change and a record of the change history. Use this incremental EDMD IDX file to propose and review design changes in a workflow across Creo Parametric and the native ECAD tools.
Below is a typical _ECAD-MCAD Collaboration_ workflow:

![ecad-mcad](https://user-images.githubusercontent.com/53296021/190178638-24bdb614-e058-4f69-b0e5-869ef100762c.png)

> **NOTE:** Before starting to apply this guide in Creo Parametric, please check that _Creo View ECAD Validate_ is installed in your PC.

## MCAD Designer sends design Baseline to ECAD
In order to start a collaboration with ECAD, the first task is to create a IDX Baseline from Creo Parametric.
In _Preliminary Mechanical Assembly PCA_, go to `File` -> `Save As` -> `Save a Copy`.  
The Save a Copy dialog box opens:

![save-a-copy](https://user-images.githubusercontent.com/53296021/190178749-f04f3bb2-a90c-4a37-9267-935f1b1051dd.png)

- Select proper destination folder.
- Select Type `EDMD (*.idx)`.
- Enter New file name and press `OK`.

![baseline-idx](https://user-images.githubusercontent.com/53296021/190178873-3ed84802-3e32-4a36-9f73-3a431b4cf9a9.png)

## ECAD Designer accepts Baseline and proposes Design Changes
The ECAD user receives the baseline IDX file sent by the MCAD designer and performs the following steps:
- Imports the IDX file into a native ECAD tool.
- Add components in the design. When the ECAD designer places the components, they are added with the correct reference designators. The MCAD designer does not have to manually add the reference designator on each component.
- Saves an incremental IDX file of the modified design and sends it as proposal to the MCAD designer.

![incremental-idx](https://user-images.githubusercontent.com/53296021/190178922-c18267a8-7131-44ff-9806-f5970640279b.png)

## MCAD Designer accepts/rejects ECAD proposal
> **NOTE:** _Creo View ECAD Validate_ will ask the user to complete the _User Info_ until he does so. It is highly recommended to fill in the fields like this:
> - User Login: -
> - User Email: `iit e-mail address or other personal business e-mail`
> - User Name: `Name Surname`
> - User Phone: -

The MCAD designer performs the following steps when the ECAD designer sends the incremental IDX file with the marked changes:
- Open the _Preliminary Mechanical Assembly PCA_ in Creo Parametric.
- Click ![ecad-collaboration-tn (1)](https://user-images.githubusercontent.com/53296021/190179014-1ff696ab-4dd2-4556-b238-069b2347a742.png) `ECAD Collaboration`.
- Click ![launch-validate-tn (1)](https://user-images.githubusercontent.com/53296021/190179142-9a0500b7-0515-45f9-aa83-f5e62bccd16b.png) `Launch Validate` in the _ECAD-MCAD Collaboration_ tab.  _Creo View ECAD Validate_  opens in a separate window.
- Load the IDX file received from the ECAD designer in  _Creo View ECAD Validate_ .

![ecad-validate](https://user-images.githubusercontent.com/53296021/190179248-11e40662-f36b-4037-87b5-daa5e58c0b00.png)

- Validate the proposed design changes that are displayed as transactions in the Transactions List of  _Creo View ECAD Validate_  with cross select and preview.
- Right-click a validated transaction in the Transactions List or click `Edit` -> `Revise State` on the menu bar to set the transaction to one of the following states:
  - `Set as Accept`—Sets the transaction state as **Accepted**. The changed object associated with the selected transaction is displayed in green in the assembly design.
  - `Set as Reject`—Sets the transaction state as **Rejected**. The changed object associated with the selected transaction is displayed in the Creo Parametric database color.
  - `Set as Undecided`—Sets the transaction state to an unresolved state, neither accepted nor rejected.
  - `Set as Deleted`—Excludes the selected transaction from the collaboration. <br>
  >**NOTE:** it is a good practice to insert a brief explanation when you perform one of the above actions. 
![ok-tn](https://user-images.githubusercontent.com/53296021/190179555-1b6394d5-43b4-4319-9136-f7331c8fb065.png) `OK` and ![cancel-tn](https://user-images.githubusercontent.com/53296021/190179446-aaf08a7c-409e-444e-aab6-a3b1e940e009.png) `Cancel` are available on the _ECAD-MCAD Collaboration_ tab when you set the transaction state to Accept or Reject in  _Creo View ECAD Validate_ .
- Click `File` -> `Save` in  _Creo View ECAD Validate_  to save the transaction states to the IDX file.
- Click `File` -> `Close` in  _Creo View ECAD Validate_ .
- Click ![ok-tn](https://user-images.githubusercontent.com/53296021/190179763-8aa7a7bb-3715-4bd9-806e-bcef4d319553.png) `OK` on the _ECAD-MCAD Collaboration_ tab to commit the accepted design objects to the assembly database and quit the collaborative session. The objects that were displayed in green when accepted are displayed in the Creo Parametric database color.

The ECAD Changes Notification dialog box informs you about the update of the ECAD assembly and the ECAD log file with the changes. It also informs you that some objects can fail or are suppressed during the assembly update. It prompts you to confirm the update.
The Board Update - Break of Dependency dialog box informs you about the break in dependencies and the redefinition of features.

- Click `OK` on these dialog boxes to confirm the update of the assembly.

![mech-proposal](https://user-images.githubusercontent.com/53296021/190180051-61332a5e-d675-42ca-b026-ad3c9f5a0ec7.png)

![ecad-validate-user-info](https://user-images.githubusercontent.com/53296021/190179981-a57c61dd-0b0a-4526-866d-eba78fdb2cbd.png)

## MCAD Designer propose a change
The MCAD designer performs the following steps when sending an incremental IDX file with the changes to the ECAD designer:
- Open the _Preliminary Mechanical Assembly_ PCA in Creo Parametric and perform changes in the model.
- Click ![ecad-collaboration-tn (2)](https://user-images.githubusercontent.com/53296021/190180150-9b6ea5d1-6ae1-4590-831a-c510c5f411ad.png) `ECAD Collaboration`.
- Select <u>what is changed in the graphic area</u> or in the model tree and click ![propose-tn](https://user-images.githubusercontent.com/53296021/190180308-d4da0260-44f3-4039-8e7d-7f274b0baed1.png)`Propose`.
- The Save a Copy dialog box opens: select the destination folder and the IDX file name and press `OK`.

![propose-changes](https://user-images.githubusercontent.com/53296021/190180424-a0cd6f4a-83cf-4e21-ab14-ef852135ed47.png)

## Electronic Engineer Finalize Design Changes
ECAD and MCAD proposal process can be iterated more than once.
When the design is completed, the ECAD Designer generates an incremental IDX containing the final proposal and MCAD Designer accepts it:
- Open the Mechanical preliminary Assembly PCA in Creo Parametric.
- Click ![ecad-collaboration-tn (2)](https://user-images.githubusercontent.com/53296021/190180530-617a1ddf-b99e-4eb5-8724-e2eedb471257.png) `ECAD Collaboration`.
- Click ![launch-validate-tn](https://user-images.githubusercontent.com/53296021/190180632-1d323ff6-5e13-4934-9f34-9746eb2a9e29.png) `Launch Validate` in the _ECAD-MCAD Collaboration_ tab.  _Creo View ECAD Validate_  opens in a separate window.
- Load the IDX file received from the ECAD designer in  _Creo View ECAD Validate_ .
- Validate the proposed design changes that are displayed as transactions in the Transactions List of  _Creo View ECAD Validate_  with cross select and preview.
- Right-click a validated transaction in the Transactions List or click `Edit` -> `Revise State` on the menu bar to set the transaction to one of the following states:
  - Set as Accept—Sets the transaction state as Accepted. The changed object associated with the selected transaction is displayed in green in the assembly design. <br>
  >**NOTE:** it is a good practice to insert a brief explanation when you perform this action.
- Click `File` -> `Save` in  _Creo View ECAD Validate_  to save the transaction states to the IDX file.
- Click `File` -> `Close` in  _Creo View ECAD Validate_ .
- Click `OK` on the _ECAD-MCAD Collaboration_ tab to commit the accepted design objects to the assembly database and quit the collaborative session. The objects that were displayed in green when accepted are displayed in the Creo Parametric database color.
- Click `OK` on these dialog boxes to confirm the update of the assembly.

![uzcb](https://user-images.githubusercontent.com/53296021/190180782-922ad929-aa7d-42ad-9b1a-1cc0414597c0.png)
