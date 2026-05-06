## Windows

Siga la guía oficial, en https://docs.conda.io/projects/conda/en/stable/user-guide/install/windows.html

## Ubuntu y Archlinux

Basado en https://docs.conda.io/projects/conda/en/stable/user-guide/install/linux.html

```shell
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
~/miniconda3/bin/conda init
source ~/.bashrc
pip install virtualenvwrapper
conda update conda
conda update --all
```