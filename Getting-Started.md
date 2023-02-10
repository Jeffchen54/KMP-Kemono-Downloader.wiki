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
> > https://apps.microsoft.com/store/detail/python-310/9PJPW5LDXLZ5
>![image](https://user-images.githubusercontent.com/78765964/216672414-9a8a9a45-ed83-40d4-b2f7-efbc687ef3e0.png)
>
> It is recommended to download from the official Python website over downloading from the Microsoft store.
>
> To check if Python was properly installed, you can run 'python' in CMD or equivalent terminal which will bring up a python shell if python was installed properly as seen below:
>
> >![image](https://user-images.githubusercontent.com/78765964/216672985-ce8dc03d-a7cf-4470-80b6-bdcde9206cc0.png)
> >![image](https://user-images.githubusercontent.com/78765964/216673010-722ec7ea-af1b-4a5e-9056-bd946c74219e.png)
<br><br>
### 2. KMPDownloader
> There are 2 ways to download the current release of this repo
> The first method is from the code window. Click the green button labeled "code" and download either the ZIP or clone the repository. Make sure that you are on the main branch.
> 
> >![image](https://user-images.githubusercontent.com/78765964/216674181-f0466f8a-49c0-4ce2-8ed5-1d1b76779753.png)
>
> The second method is to download the source code from the latest release:
>
> >![image](https://user-images.githubusercontent.com/78765964/216674482-4d8cc58d-b949-4c93-8a69-3806375405f4.png)
>
> For both methods, extract the downloaded files if they are zip and store it in a location you want to run the code from.
<br><br>
### 3. 7-Zip
> 7-Zip is optional; however, it is required in order to use the automatic unzipping feature of archive files.
> Install 7-Zip normally from https://www.7-zip.org/download.html, keep track of the directory 7-Zip files were installed to.
>
> > ![image](https://user-images.githubusercontent.com/78765964/216675137-88169565-381b-4d30-9b92-422ec36f3639.png)
>
> Afterwards, add the directory to your path. This can be done by searching 'path' in the Window's search bar.
>
> > ![image](https://user-images.githubusercontent.com/78765964/216675647-13f13167-ba7e-4617-9701-aea8b9e8464a.png)
>
> From the popup, click environmental variables. A window should open, from there, double click the line with the variable "PATH". Another window should open, click "New" and paste the line of the 7-Zip directory. Continuously click "OK" to close the menus.
>
> > ![image](https://user-images.githubusercontent.com/78765964/216676291-a091bf3b-f8a5-40ab-ad5e-773074294963.png)
>
>To test if the path was configured properly, open CMD and type 7z, usage on 7z should appear.
>
> > ![image](https://user-images.githubusercontent.com/78765964/216676350-37bfbefd-ce50-4faf-af56-27fcf432b4c2.png)
<br><br>
### 4. Packages
>Open CMD and type each of the lines below:
> > pip install requests
> >
> > pip install bs4
> >
> > pip install cfscrape
> >
> > pip install tqdm
> >
> > pip install patool
> >
> > pip install alive-progress
>
> Afterwards, you can test if all packages have been installed by running 'python KMPDownloader.py' on the command line within the directory KMPDownloader files exists in.
>
> > ![image](https://user-images.githubusercontent.com/78765964/216677490-158f137b-9475-4306-823a-9b3fbb6b4726.png)
> > ![image](https://user-images.githubusercontent.com/78765964/216677515-c869d641-1342-4cdc-8a4f-2a559ae6d587.png)
>
> Venv and/or docker instructions will be included in the future
<br><br>
## Patching:
### 1. Patoolib
> Patching of Patoolib is required as it lacks the feature to ignore password protected files. Not implementing this patch means that the downloader will hang on zip files which are password protected.
> First, run 'pip show patool' in the CMD. Keep track of patool's location:
>
> > ![image](https://user-images.githubusercontent.com/78765964/216678341-06002836-f558-4a9f-b1da-32156b46a4c9.png)
>
> Afterwards, press the Windows key and 'r' at the same time, this will open the run window. Paste the location in the box and click "OK".
>
> >![image](https://user-images.githubusercontent.com/78765964/216679624-f11ec885-cf3b-4520-86b6-2430b075ae8a.png)
>
> Open the folder called 'patoolib'. Then open the folder called programs. From another file explorer window, go to the extracted KMPDownloader files and open the folder 'patch for patoolib'. Move all of files from 'patch for patoolib' into the 'programs' folder. A prompt should open saying that duplicate files exists, choose the option to replace the files in the destination.
>
> >  ![image](https://user-images.githubusercontent.com/78765964/216679318-b16e7d94-52b9-4a29-a8d9-10add0ffc792.png)



