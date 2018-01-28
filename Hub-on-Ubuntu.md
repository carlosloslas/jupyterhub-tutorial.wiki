
Notes on the installation & configuration of Jupyterhub on Ubuntu

# Installation

* installed Ubuntu 16.04.3 LTS on Virtualbox
* installed Miniconda3 with all of the default configurations

`bash Miniconda3-latest-Linux-x86_64.sh`

* installed with conda
  * jupyterhub: `conda install -c conda-forge jupyterhub`
  * jupyter notebook: `conda install notebook`
* installed dockerspawner with pip

`pip install dockerspawner`

* installed docker

`sudo apt-get install docker.io`

# Configuration

Notes on the configuration of the Jupyterhub server

