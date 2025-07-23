# Python and Visual Studio
This page describes what is required to create a virtual environment in VS Code and how to install packages into the environment

## Create a Virtual Environment in Visual Studio

* Open Visual Studio
* Open Command Pallet (View > Comand Pallet) and search for - Python:Create Environment
* Create a workspace - Create a workspace

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/877b8b17-0302-47b3-b680-f62b881bdc6f" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/a1958467-a0d8-47ab-9f99-324389a5e3f8" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/affbb4a7-d863-40ae-bb3b-98a980375c26" />

* To create a new virtual environment, create a folder on your local (C:\Git) for example
* Virtual environments are simply directories on  your system (want them in a location that is logical - like the location of a python project that requires this environment
1. Open up the command prompt
2. Navigate into the new directory
3. Rename dev to REST-API

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/9013012d-c910-4c04-ba42-2eff4751a976" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/5b38ab40-f333-40d0-80db-41ac1184f501" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/4448116d-3715-4310-b6f6-868847ecc92e" />

### How to Activate a  virtual environment 
1. Need to activate the virtual environment by running : **env\Scripts\activate**
2. Type in powershell : **Get-ExecutionPolicy**
3. Check if the policy is **Restricted** or not
4. Set execution policy to **Unrestricted**

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/220d3863-06e2-49cd-bb1a-ee773321c126" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/c5a76880-8a6d-47f4-a56d-f54863f49ba6" />
<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/003f6737-3c09-49db-9739-848b53e47809" />


### How to Deactivate a virtual environment 
1. Type in powershell : **deactivate**

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/dcb749bf-775b-4189-81d1-55b03636a834" />


## How to install packages into virtual environment (Flask)
* Usually install all dependencies into a virtual environment using a 'requirements.txt' file

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/b4d3f3ab-e696-4ac6-b4d4-82c75a90eb73" />

### Install Flask Server - in activated virtual environment
1. Open up terminal in VS Code
2. Type pip install Flask  : **python -m pip install flask**
3. Change interpreter in Visual Studio
4. Choose the recommended one
5. To run the flask server in VS Code - need the last slide - snippet of code
6. Need to create a root which is essentially an end point
7. This is kind of a location on our API that we can go to get some kind of data

<img width="950" height="400" alt="image" src="https://github.com/user-attachments/assets/df412599-d294-4d29-9f60-d3fd329a560c" />
<img width="1349" height="656" alt="image" src="https://github.com/user-attachments/assets/9fb126e8-f895-453e-87a2-6edcd255920c" />
<img width="1404" height="961" alt="image" src="https://github.com/user-attachments/assets/11028e5d-6522-4482-ab04-78b6801d09dd" />
<img width="1446" height="965" alt="image" src="https://github.com/user-attachments/assets/835f4fb4-de0c-4a1b-b635-4cd9fa440e96" />
<img width="600" height="450" alt="image" src="https://github.com/user-attachments/assets/57a40f24-e8a4-41ef-acfa-162273e231d5" />


8. Root is waht comes after  the /  in the url
9. Run the server
10. Go to command prompt in Python and type : **Python main.py**
11. The  main.py file should exist outside your virtual environment
12. The development Flask Server has been started up

<img width="1044" height="718" alt="image" src="https://github.com/user-attachments/assets/a5f7630b-6baa-4a55-b0bd-94a84e8a094a" />
<img width="1383" height="998" alt="image" src="https://github.com/user-attachments/assets/6f3c7287-f824-45ce-8fc4-7f6ed4e9c065" />








