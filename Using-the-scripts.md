# Script to generate .pdf and .step documentation
This procedure will show how to automatically obtain .pdf and .step production files starting from a list of desired files.

## Enabling PowerShell scripts

First of all, it's necessary to enable the execution of PowerShell scripts on the current PC. 
1. Start `Windows PowerShell ISE (x86)` with the "Run as Administrator" option.
1. Enable running unsigned scripts by entering:

> `Set-ExecutionPolicy RemoteSigned`

  and then confirm with the option "yes to all". This will allow running unsigned scripts that you write on your local computer and signed scripts from the Internet.

**Important**: this operation has to be done only once, and then Windows will remember the setting.


## Writing the required code list

The scripts are in a subfolder inside [cad-mechanics](https://github.com/icub-tech-iit/cad-mechanics) called [powershell_scripts](https://github.com/icub-tech-iit/cad-mechanics/tree/master/powershell_scripts). Typically, the workflow starts from a list of required components whose production files (both .pdf and .step) are requested. Inside the folder [powershell_scripts](https://github.com/icub-tech-iit/cad-mechanics/tree/master/powershell_scripts) there is a .txt file called [input_codes.txt](https://github.com/icub-tech-iit/cad-mechanics/blob/master/powershell_scripts/input_codes.txt).


<p align="center">
<img height="160" src="https://user-images.githubusercontent.com/15085666/89540118-ec098a00-d7fc-11ea-8fa6-ffa048512428.png">
</p>

This file must be compiled, writing the names of the required files, excluding the extension.

<p align="center">
<img height="160" src="https://user-images.githubusercontent.com/15085666/89540507-676b3b80-d7fd-11ea-8ad2-82f578df16d4.png">
</p>

This file will be a piece of input information for the script.

**Important**: in the example above, we are considering a three-item list whose corresponding CAD files can be found in the search paths specified inside the script [export_docs.ps1](https://github.com/icub-tech-iit/cad-mechanics/blob/master/powershell_scripts/export_docs.ps1), at line 93:

> `$folders = '\projects\icub\icub1_icub2','\projects\icub\icub3' | foreach { $root_dir + $_ }`

If the files are not included in the specified search paths, this line must be **CAREFULLY** modified (ASK before).

## Running the script

1. Start `Windows PowerShell ISE (x86)` (is not necessary Administrator mode)
1. From the toolbar: `file/open` and locate the [export_docs.ps1](https://github.com/icub-tech-iit/cad-mechanics/blob/master/powershell_scripts/export_docs.ps1) script in [powershell_scripts](https://github.com/icub-tech-iit/cad-mechanics/tree/master/powershell_scripts)

<p align="center">
<img height="600" src="https://user-images.githubusercontent.com/15085666/89542934-9afb9500-d800-11ea-8069-ba3dfd01b293.png">
</p>

3. Click on the "play" button.

<p align="center">
<img height="600" src="https://user-images.githubusercontent.com/15085666/89543432-37be3280-d801-11ea-99b8-f9d494523511.png">
</p>

The script will run and generate an `auto_trail.txt` file inside a subfolder in the [output_dir](https://github.com/icub-tech-iit/cad-mechanics/tree/master/output_dir) folder.
This subfolder will have a "talking" name showing its creation date, so it will be easy to identify it. 

<p align="center">
<img height="100" src="https://user-images.githubusercontent.com/15085666/89544879-ee6ee280-d802-11ea-98d9-ec5eb36fef16.png">
</p>

In this case, the subfolder has been created the 6th of August 2020, at 16:22 and 38 seconds.

## Creating the .pdf and .step files

1. Open Creo and click on "Play Trail File" button
1. Locate `auto_trail.txt` inside the aforementioned subfolder

<p align="center">
<img height="600" src="https://user-images.githubusercontent.com/15085666/89546074-6f7aa980-d804-11ea-8ba0-d3d9f8bf8154.png">
</p>

3. The trail file will run and inside the aforementioned subfolder will generate required .step and .pdf files.

<p align="center">
<img height="300" src="https://user-images.githubusercontent.com/15085666/89546495-f760b380-d804-11ea-8a1e-c83334eac8c1.png">
</p> 

## Cleaning the output_dir temp
After having produced the required documentation, **it is strictly forbidden** to commit the files generated in the [output_dir](https://github.com/icub-tech-iit/cad-mechanics/tree/master/output_dir) folder, that must be cleaned at the end of the process.