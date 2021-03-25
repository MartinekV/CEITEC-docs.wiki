## This tutorial will help you
- setup your own machine on GCP for deep learning purposes
- run code on it
- upload data to it

## 1. Machine setup

a) in GCP, go to [Compute Engine - VM instances](https://console.cloud.google.com/compute/instances?hl=nb&project=ceitec&instancessize=50) 

![image](https://user-images.githubusercontent.com/30112906/109552358-f4dfe700-7ad1-11eb-9814-a9706651af1d.png)

b) click on create instance

c) go to the marketplace and search for 'deep learning VM'

![image](https://user-images.githubusercontent.com/30112906/109542759-ca882c80-7ac5-11eb-8b42-ffc7dc7a2a3d.png)

d) select this one and click launch

![image](https://user-images.githubusercontent.com/30112906/109542895-f7d4da80-7ac5-11eb-8431-4781b1ee2e52.png)

e) Deployment name - name your instance so you can recognize it in the future (for example vlasta-dl-0, this will result in a machine called vlasta-dl-0-vm)

f) Framework - choose your preferred library to be pre-installed on the machine. To keep our machines unified we will use the "PyTorch 1.7 + fast.ai 2.1 (CUDA 11.0)" option.
![PyTorch 1.7 + fast.ai 2.1 (CUDA 11.0)](https://i.imgur.com/ShY07mF.png)

g) tick the box for 'Install NVIDIA GPU driver automatically'

h) Optional - if you work with jupyter notebook, tick the 'Enable access to JupyterLab'

i) Optional - adjust the CPU's, GPU's, Memory, Zone (US-based zone is OK for our computing purposes.) etc... to better suit your computing needs. When upgrading, consider the estimated price in the top right corner of the website. The price of the default config is cca 300$/month on non-stop runtime. 

j) Click deploy and wait for all the loaders to stop spinning (you may see some warnings but it's safe to ignore them)

k) go to Compute engine - VM instances. You can see your machine running. This is the place where you will be getting all your information about your instance. 

### l) **!!!IMPORTANT!!!** - when you are done working with your instance, stop it to save our precious GCP credit. (For example, stop it overnight if there are no computations running, but you don't have to stop it for your coffee breaks) Start it again when you are ready to continue.

![image](https://user-images.githubusercontent.com/30112906/109544982-86e2f200-7ac8-11eb-99c5-b055b0fc218c.png)

## 2. Running code

Once you are in the console or notebook update to the following versions of packages:
* console: 
** `pip install fastai==2.2.7`
** `pip install biopython==1.78`
* **or** notebook: `!pip install fastai==2.2.7`
** `!pip install fastai==2.2.7`
** `!pip install biopython==1.78`

If, in the future, you run into problems that might be caused by versions of packages you can compare your `!pip freeze` output with the original [vm-requirements.txt](https://github.com/MartinekV/CEITEC-docs/blob/master/vm-requirements.txt).
(we can also check if the packages on the VM from the Marketplace has changed for newly created VMs)

### CONSOLE

a) in the VM instances tab, click on SSH connect

![image](https://user-images.githubusercontent.com/30112906/109547067-3f119a00-7acb-11eb-8524-7f4dd23e1a06.png)

b) you are now in the command line of the virtual machine. You can pull repos, create files, setup venv, run python scripts via 'python3 script.py', etc...

c) bonus tip - list the installed libraries with 'pip freeze'. If you are not satisfied with the versions, want additional packages etc.. you can use pip to adjust them and they will preserve even after stopping the instance (but deleting it and creating a new one will set everything back to default)

### JUPYTER

a) open your cloud shell 

![image](https://user-images.githubusercontent.com/30112906/109548203-a3812900-7acc-11eb-96a7-18b3e7ad3873.png)

b) run the following command and authorize. Substitute PROJECT_ID for the name of the project (probably 'ceitec'), ZONE for the zone your instance is running in (for example 'us-west1-b'), and INSTANCE_NAME for the name (for example 'vlasta-dl-0-vm'). You can get all this info from the 'VM instances' tab under Computing Engine.

    gcloud compute ssh --project PROJECT_ID --zone ZONE INSTANCE_NAME -- -L 8080:localhost:8080

c) click the web preview, and select port 8080

![image](https://user-images.githubusercontent.com/30112906/109548702-4639a780-7acd-11eb-866d-ac074482204a.png)

d) you are now in the jupyter lab running on the virtual machine, you can create .ipynb and .py files, run them etc...

e) bonus tip - basically the same as before - you can adjust your packages by running pip commands. in notebooks, you can do it with prefixing the cell with the '!' symbol

![image](https://user-images.githubusercontent.com/30112906/109549283-0e7f2f80-7ace-11eb-8291-5fa20f63449e.png)

## 3. Uploading data

### CONSOLE - manual (suitable for personal files and quick experiments)

a) go to your VM console (point 2.a in this tutorial). There you can manually upload files by selecting 'upload file' in the console menu

![image](https://user-images.githubusercontent.com/30112906/109549999-04a9fc00-7acf-11eb-886d-25469cd7427f.png)

b) try it with any file and run 'ls' command to see it uploaded on your machine. 

### CONSOLE - GCP bucket (suitable for shared data among multiple people and long-term data)

a) create a [bucket](https://console.cloud.google.com/storage/browser?hl=nb&project=ceitec&prefix=)

b) upload your file to it

c) go to your VM console (point 2.a in this tutorial) and run this command, replacing the capital words with the data about your bucket

    gsutil cp gs://BUCKET_NAME/OBJECT_NAME SAVE_TO_LOCATION

for example, this downloads the file to the current folder: 

    gsutil cp gs://vlasta-bucket/data.csv .

d) your file is now on the virtual machine

e) reminder - don't forget to delete your unused buckets once in a while

### JUPYTER - manual

a) You can uploade your files directly via this button

![image](https://user-images.githubusercontent.com/30112906/109540124-5d26cc80-7ac2-11eb-90f7-2d9ece583450.png)

### JUPYTER - GCP bucket

a) Add a terminal window

![image](https://user-images.githubusercontent.com/30112906/109551351-beee3300-7ad0-11eb-99b8-6a8f329e2d32.png)

b) run this command, replacing the capital words with the data about your bucket

    gsutil cp gs://BUCKET_NAME/OBJECT_NAME SAVE_TO_LOCATION

for example, this downloads the file to the current folder: 

    gsutil cp gs://vlasta-bucket/data.csv .

## 4. Command-line interface
If you want to manipulate VM from your command-line interface using aliases/macros instead of going through the browser start-up and connect every time, have a look at [ Peter's guide](https://docs.google.com/document/d/1X-RrR6GbF6iDQanav3PGx2SBtSSJGUiSNUVpQhodRa8/edit?usp=sharing)

## 5. Fun facts
- our current project limit on number of GPU's running is 360. This number can be increased if we decide to become a bitcoin farm.
- the AI platform in GCP enables to create jupyter notebook machine in a few clicks. This service offers less customizability but can be suitable for quickly creating new machines and running jupyter notebooks.
- if you like watching loaders, you'll love GCP!

## TODO's
- how much do we pay for a stopped machine?
- is the chosen image (Deep learning VM from the marketplace for 300$/month) financially sustainable for the whole team?
- We will all use the same GPU type, which one? 
  Tesla K80 ($295.20 per month, $0.404 per hour), 
  Tesla P100 ($811.31 per month, $1.111 per hour), 
  Tesla V100 ($1332.53 per month, $1.825 per hour)
