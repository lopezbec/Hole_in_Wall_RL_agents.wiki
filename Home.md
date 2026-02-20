# Installing the environment
> ## Download page for [mlagents](https://docs.unity3d.com/Packages/com.unity.ml-agents@4.0/manual/Installation.html)
> > Installation is for MLAgents 1.1.0, using Pytorch 2.2.1

1. Make sure to have python 3.10.1 installed on the machine. Open up terminal and create a directory for the virtual environment.

_py -3.10 -m venv venv_

2. Go into the new directory, and activate the environment.

_.\venv\Scripts\activate_

3. If you see (venv) on the left side of the command prompts, then you are now in the virtual environment. Download the dependencies. 

Go to https://developer.nvidia.com/cuda/gpus to see if GPU is compatible with CUDA. Download the correct CUDA that works with Pytorch on the MLAgents documentation page. For example, the documentation says "pip3 install torch~=2.2.1 --index-url https://download.pytorch.org/whl/cu121", where we see cu121 means CUDA version 12.1.

For Windows, use the exe (local) installer and launch the downloaded file.
After successful installation of CUDA, download cuDNN. Download the compatible version, which you can reference here: https://docs.nvidia.com/deeplearning/cudnn/backend/latest/reference/support-matrix.html.

For CUDA toolkit 12.1, cuDNN 9.19.0 works. Download cuDNN for the correct CUDA version and choose exe (local). Finish installation through the downloaded file.


_pip3 install torch~=2.2.1 --index-url https://download.pytorch.org/whl/cu121_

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


To get the graphs, use this command. Again, the directory should be the same directory that contains your created venv folder.

_tensorboard --logdir results_     