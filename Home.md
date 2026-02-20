# Installing the environment

1. Make sure to have python 3.10.1 installed on the machine. Open up terminal and create a directory for the virtual environment.

py -3.10 -m venv venv

2. Go into the new directory, and activate the environment.

.\venv\Scripts\activate

3. If you see (venv) on the left side of the command prompts, then you are now in the virtual environment. Download mlagents. If there are any errors, you may need to install CUDA and cuDNN

pip install mlagents

# Running the Tests

Make sure you are back to the directory where the venv folder was placed. Create a folder for the config file here.

mlagents-learn --torch-device cuda config_folder/config_file.yaml --run-id=quick_test 


To get the graphs, use this command. Again the directory should be the same directory that contains your created venv folder.

tensorboard --logdir results       