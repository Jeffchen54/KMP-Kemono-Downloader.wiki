## Prerequisites:
* Windows 10/11
<br><br>
## Installations:
### 1. Python 3.10 or 3.11
> Download Python from either the Microsoft store or from the official Python website. 
>
> https://www.python.org/downloads/
>
> >![image](https://user-images.githubusercontent.com/78765964/216672481-24c882ad-771c-4689-892c-9b102abf97d5.png)
>![image](https://user-images.githubusercontent.com/78765964/216672506-085f1e16-529a-41ff-bc7e-b5f1e6022c7f.png)
>
> > https://apps.microsoft.com/store/detail/python-311/9NRWMJP3717K?hl=en-us&gl=us
>![image](https://user-images.githubusercontent.com/78765964/217980229-c7c16212-614d-4b6d-b719-e8af4807df68.png)

>
> It is recommended to download from the official Python website over downloading from the Microsoft store.
>
> To check if Python was properly installed, you can run 'python' in CMD or equivalent terminal which will bring up a python shell if python was installed properly as seen below:
>
> >![image](https://user-images.githubusercontent.com/78765964/217980302-fc14f22a-1bc5-44da-9656-46189da1860e.png)
> >![image](https://user-images.githubusercontent.com/78765964/217980462-b758228f-8763-45ae-914c-1cd0e588fcc9.png)

<br><br>
### 2. KMPDownloader
> There are 2 ways to download the current release of this repo
> The first method is from the code window. Click the green button labeled "code" and download either the ZIP or clone the repository. Make sure that you are on the branch which correlates to the latest release or main if there is no such branch.
> 
> >![image](https://user-images.githubusercontent.com/78765964/217980583-71efe279-0016-495b-b2e3-607a0c6d991c.png)
>
> The second method is to download the source code from the latest release:
>
> >![image](https://user-images.githubusercontent.com/78765964/217980785-812a5511-beeb-4733-8b5c-26acec3c7b41.png)
>
> For both methods, extract the downloaded files if they are zip and store it in a location you want to run the code from.
<br><br>
### 3. 7-Zip
> 7-Zip is optional; however, it is required in order to use the automatic unzipping feature of archive files.
> Install 7-Zip normally from https://www.7-zip.org/download.html, keep track of the directory 7-Zip files were installed to.
>
> > ![image](https://user-images.githubusercontent.com/78765964/217981301-6303e645-3ab1-4edf-a3ae-4f472be9f715.png)
>
> Afterwards, add the directory to your path. This can be done by searching 'path' in the Window's search bar.
>
> > ![image](https://user-images.githubusercontent.com/78765964/217981622-896a7a6b-dfc4-44bb-ac88-7e6fe1ea2d34.png)
>
> From the popup, click environmental variables. A window should open, from there, double click the line with the variable "PATH". Another window should open, click "New" and paste the line of the 7-Zip directory. Continuously click "OK" to close the menus.
>
> > ![image](https://user-images.githubusercontent.com/78765964/217981748-d572cdb4-9b4c-48fa-8283-f90c46c3c59c.png)
>
>To test if the path was configured properly, open CMD and type 7z, usage on 7z should appear.
>
> > ![image](https://user-images.githubusercontent.com/78765964/217981846-4386157e-8a60-42f1-9347-88018f211ddf.png)

<br><br>
### 4. Packages
There are 2 ways to install packages.
<br>
#### Recommended (VENV)
> Run install_requirements.bat. Note that you will have to be in venv before running the project. You can enter venv by entering "venv/Scripts/Activate" while in the project directory with the. Enter the command including the quotations. 

#### Unrecommended old approach
>Open CMD and type each of the lines below:
> > pip install -r requirements.txt
>
> Afterwards, you can test if all packages have been installed by running 'python KMPDownloader.py' on the command line within the directory KMPDownloader files exists in. You can open CMD within the directory by entering "cmd" within the search bar.
>
> > ![image](https://user-images.githubusercontent.com/78765964/220755791-0f0140e2-9099-4b94-a975-7a7a10e2c830.png)
>
<br><br>
## Patching:
NOTE: You may skip this step if you installed using the recommended approach above.
### 1. Patoolib
> Patching of Patoolib is required as it lacks the feature to ignore password protected files. Not implementing this patch means that the downloader will hang on zip files which are password protected.
> First, run 'pip show patool' in the CMD. Keep track of patool's location:
>
> > ![image](https://user-images.githubusercontent.com/78765964/217982322-0bf07740-1756-43ef-8502-32da0f9f1c91.png)
>
> Afterwards, press the Windows key and 'r' at the same time, this will open the run window. Paste the location in the box and click "OK".
>
> >![image](https://user-images.githubusercontent.com/78765964/217982419-0ea71d4d-5955-4c85-9105-2720a44223a6.png)
>
> Open the folder called 'patoolib'. Then open the folder called programs. From another file explorer window, go to the extracted KMPDownloader files and open the folder 'patch for patoolib'. Move all of files from 'patch for patoolib' into the 'programs' folder. A prompt should open saying that duplicate files exists, choose the option to replace the files in the destination.
>
> >  ![image](https://user-images.githubusercontent.com/78765964/217982884-4c3a3a08-d2a1-4678-92b6-59490603102b.png)
>
> In the image above, you will be dragging files from the top window into the bottom window.



