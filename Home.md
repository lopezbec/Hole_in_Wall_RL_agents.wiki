# Installing the environment

1. Make sure to have python 3.10.1 installed on the machine. Open up terminal and create a directory for the virtual environment.

_py -3.10 -m venv venv_

2. Go into the new directory, and activate the environment.

_.\venv\Scripts\activate_

3. If you see (venv) on the left side of the command prompts, then you are now in the virtual environment. Download mlagents. If there are any errors, you may need to install CUDA and cuDNN

_pip3 install torch -f https://download.pytorch.org/whl/torch_stable.html_

_pip install mlagents-envs_

_pip install mlagents_

***

# Running the Tests

Make sure you are back to the directory where the venv folder was placed. Create a folder for the config file here.

If using cuda:
_mlagents-learn --torch-device cuda config_folder/config_file.yaml --run-id=test_name_

***

Else:
_mlagents-learn config_folder/config_file.yaml --run-id=test_name_

***

Add --resume or --force to the commands to resume a test run or force the test run to restart.
***


To get the graphs, use this command. Again the directory should be the same directory that contains your created venv folder.

_tensorboard --logdir results_     