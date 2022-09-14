The components with a different name, but same dimensions of package, can be created as a _Family Table_.
In the _Family Table_ we have to add the variants:
- _Alias_ (file name).
- `Common Name` (i.e. the family of the electrical part and the name of the Generic instance for Creo); it must be the same for each instance of the family: use `*`.
- `DESCRIPTION` (it has to match Wingst).
- `HEIGHT` dimension (it can be found in Wingst in the row "Geometry.Height").

![capres1](https://user-images.githubusercontent.com/53296021/190203834-d810d1cb-8513-4146-9f5c-fbabf17bf488.png)

Every time we add a variant on the _Family Table_, we have to add it also in the [List of Family Tables for capacitors and resistors](https://github.com/icub-tech-iit/mechatronics/wiki/List-of-Family-Tables-for-Capacitors-and-Resistors).


>**TIP:** using a dedicated website to convert an Excel table to Markdown makes life easier:  
[tablesgenerator.com](https://www.tablesgenerator.com/markdown_tables) is a good one, for instance.
>- Open the _Family Table_ in Creo.
>- Temporarily delete the `Common Name` column.
>- Select the table and copy (`Ctrl+C`). 
>- Open the website in a browser and click `File` -> `Paste table data` -> click on the blank box -> `Ctrl+V`.  
   Also `Ctrl+V` directly on the table should work. Pay attention to be working under the Markdown tab, since other languages are available for conversions.
>- Click the `Generate` button. 
>- Copy the result and paste it in the GitHub page.

In case you have to create a new Generic, you can open the part `capacitors_and_resistors.prt` and click `File` -> `Save As` -> New part.  
Things to check and modify accordingly to @icub-tech-iit/silo-electr where needed:

-  The dimension of the footprint (same for all family parts).

![capres2](https://user-images.githubusercontent.com/53296021/190203890-161ca489-a3d0-49d8-b42a-4ac250ac1f6a.png)

- The maximum tolerance dimensions of the package (same for all family parts).

![capres3](https://user-images.githubusercontent.com/53296021/190203927-bb4bbd65-a78b-4af0-8d05-90b2ec32f8dd.png)

- Pay attention that the `Common Name` of the Generic is the name of the "family" without the `.prt` extension, in case change it with a rename plugged "renamed in session" and changing the name

![capres4](https://user-images.githubusercontent.com/53296021/190203982-ebd49d4d-0f36-4d69-aa83-4baf6ae3ae62.png)

>**NOTE:** please reduce small surfaces as much as possible. Use cosmetics features for low interest details.