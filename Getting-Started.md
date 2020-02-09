This page provides all necessary information for you to get started using and developing the Neural Network Translator.

# 1. Set up the project and environment
##  1.1. Required Software
The following software components and dependencies are needed:
* GIT: https://www.git-scm.com
* Anaconda Python 2019.07: https://www.anaconda.com/download
# 1.2. Installation Process
### 1.2.1. Install Anaconda Python 2019.07
### 1.2.2. Clone GIT repository
- Navigate to the desired target directory
- Open Git Bash:
- `git clone https://github.com/pg020196/Neural-Network-Translator.git`
### 1.2.3. Set Up Python Environment
There are multiple ways to set up the python environment, either with the provided requirements.txt file or with the conda-environment.yml files. The whole project is based on Python 3.7. Unfortunately some componentes, in specific the Microsoft CNTK framework, are not available for Python 3.6. Therefore, the proof of concept for the CNTK framework requires a special environment, which is also provided.
The environments can be set up as follows:
#### a) Set up the environment using the provided `nnt_requirements.txt`
- Start Anaconda Prompt and execute the following commands:

  `conda create -n nnt pip python=3.7`

  `conda update -n base -c defaults conda`

  `activate nnt`

  `python -m pip install --upgrade pip==19.2.1`

- Open Anaconda Navigator and install Jupyter Notebook in version **6.0.0**

- Open Anaconda Prompt and navigate to `setup\`

- Install NNT-Requirements: `pip install -r nnt_requirements.txt`
#### b) Set up the environment using the provided `nnt_environment.yml`
- Open Anaconda Prompt and execute the following command: `conda env create -f nnt_environment.yml`
- Activate new environment: `activate nnt`
#### c) Set up the environment for the CNTK Jupyter Notebook
Note: This is only required if you want to run the PoC CNTK Jupyter Notebook from the samples
- Open Anaconda Prompt and execute the following command: `conda env create -f nnt_36_cntk_environment.yml`
- Activate new environment: `activate nnt_36_cntk`

# The project's structure

# Where and how to start?

# An exemplary project