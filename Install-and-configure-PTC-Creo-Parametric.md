Before installing PTC Creo:
- Connect your PC to the IIT LAN, if you are out of the institute use a VPN connection

- Contact MESH mechanical team for the version to be installed. This is very important for compatibility and file exchange (reminder for silo-mech: `cad-mechanics` [`README`](https://github.com/icub-tech-iit/cad-mechanics/blob/master/README.md))

- if you plan to work with the iCub robot, [clone](https://git-scm.com/docs/git-clone) the [`cad-libraries`](https://github.com/icub-tech-iit/cad-libraries) repository (see the [wiki manual](https://github.com/icub-tech-iit/cad-libraries/wiki/Clone-the-repository))

## Install PTC Creo
- Download the correct installer from 
`\\iiticubstor01.iit.local\common\drivers_and_software\ptc`. Check the [README](https://github.com/icub-tech-iit/cad-mechanics#ptc-creo-version) to select the correct PTC Creo version.

![image](https://user-images.githubusercontent.com/53296021/76629718-089be180-653f-11ea-9269-64dcca154a02.png)

**NOTE**: The help center is not mandatory, download only the PTC Creo installer ( "_win64" )

![image](https://user-images.githubusercontent.com/53296021/76630139-c7580180-653f-11ea-8623-0654e0c8677b.png)

- Unzip it into a folder and lunch `setup.exe`

![image](https://user-images.githubusercontent.com/53296021/76648907-ea92a900-655f-11ea-9e19-f9eda1762d78.png)

- In the new window select `install new software` and then  `Next`

![image](https://user-images.githubusercontent.com/53296021/76649038-24fc4600-6560-11ea-966c-164f7405f89b.png)

- Accept the software license agreement and press  `Next`

![image](https://user-images.githubusercontent.com/53296021/76649266-9805bc80-6560-11ea-913a-66c340961258.png)

- Copy the license server address `7788@iitlicwge005.iit.local` in the `Source` field
	- the license should become available (see image)
	- press `Next`

![image](https://user-images.githubusercontent.com/53296021/76649668-71945100-6561-11ea-9370-73c4bb7b8771.png)

- In the next windows select `Customize`

![image](https://user-images.githubusercontent.com/53296021/76649850-bfa95480-6561-11ea-96f0-8ba08b09f958.png)

**VERY IMPORTANT**: keep only the English language in all the sub-modules (remove all other languages, remove Italian if it is selected)

**Only for mechanical team**: is advisable to select all the options that you can find in the sub-modules, for other people, is possible keep the selection as default (except the language that must be English only).

![image](https://user-images.githubusercontent.com/53296021/76650107-36dee880-6562-11ea-80b9-a99f8e84cf3f.png)
![image](https://user-images.githubusercontent.com/53296021/76650119-3c3c3300-6562-11ea-902c-04ec97c55930.png)
![image](https://user-images.githubusercontent.com/53296021/76650134-4100e700-6562-11ea-8cd3-413802f9f63b.png)
![image](https://user-images.githubusercontent.com/53296021/76650141-44946e00-6562-11ea-8c7b-31121e690189.png)
![image](https://user-images.githubusercontent.com/53296021/76650149-4827f500-6562-11ea-83a6-b990ac8b1d54.png)

- Eventually select the right box press OK to start the installation.

![image](https://user-images.githubusercontent.com/53296021/76650210-65f55a00-6562-11ea-912b-86cdc79577c6.png)

- Now you can [configure the `cad-libraries`](https://github.com/icub-tech-iit/cad-libraries/wiki/Configure-PTC-Creo-with-cad-libraries) repository to work with PTC Creo.
