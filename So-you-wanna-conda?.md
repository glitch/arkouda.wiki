Purpose:
------------
I like to use Conda in a similar way that I use Git.  You can use Conda to manage python environments like you use Git branches since they are light-weight.  We will set up a base environment in conda with all of the necessary python packages via conda & pip, and then we’ll clone the environment so we have a back-up copy of it.  Every time we need to experiment with a new python package or version upgrade we can clone that base environment just like we might make a Git branch for experimenting with a new coding implementation.

Anaconda or Miniconda
--------------------------------
You can install the full version of Anaconda https://www.anaconda.com/products/individual
Or use the Miniconda version: https://docs.conda.io/en/latest/miniconda.html
Either one is fine.

Once it is set up we will make our conda base environment and start installing the various required packages.

`##### Pre-requisites #####`
Set up conda-forge as an additional software repository.  Note: conda-forge is greedy, it wants to be the repo you turn to first instead of the default anaconda so we’ll fix that.

Install it via:   conda config --add channels conda-forge
Now edit your ~/.condarc file and set defaults back to the first position.  It should look like this:
```
channels:                                                                                                                                                                   	- defaults                                                                                                                                                                	- conda-forge  
```

## Conda environment creation
```
# Create a conda environment based on python 3.7.9
conda create --name ak-base python=3.7.9
conda activate ak-base
```

### From standard conda repo
```
conda install numpy==1.19.2
conda install h5py
conda install pyzmq
conda install pandas==1.2.2
conda install pytest
conda install mypy
conda install pexpect
conda install pyfiglet
```
h5py also triggers install of hdf5 and numpy so we don’t have to do those separately.

### Alternate, minimal one-liner
```
conda install pyzmq h5py pandas pytest mypy pexpect pyfiglet
```

### From conda-forge repo
```
# NOTE: If you want all of the sphinx stuff managed via pip, you can leave these off for now and see
# the ALTERNATIVE section listed below
conda install pytest-env sphinx sphinx-argparse sphinx-autoapi
```

#### FUTURE: SKIP FOR NOW
```
# If & when we update to typguard 2.11.1 you can do it in conda
# For typeguard if you want pure conda you need to update setup.py
# Alternatively you can use pip and not have any file changes
# CONDA::update setup.py to 'typeguard>=2.10.0,<=2.11.1'
conda install typeguard=2.11.1
```
### Now we use PIP
```
pip install zmq
pip install typeguard==2.10.0
pip install sphinx-rtd-theme
pip install sphinxcontrib-chapeldomain
```

#### ALTERNATIVE: All Sphinx with pip
```
pip install sphinx sphinx-argparse sphinx-autoapi sphinx-rtd-theme sphinxcontrib-chapeldomain
```

## CLONE OUR ENVIRONMENT #####
It’s a good idea to “clone” your conda environment at this point.
The syntax looks like this:
```
conda create --name my_new_env --clone source_env
```
So….
```
conda create --name ak-work --clone ak-base
```
This will make a copy of ak-base named ak-work that we can experiment in.  If something goes sideways in our environment (say we install a package like matplotlib which we decide we don’t want later) we can always make a new clone off of our ak-base environment.  I keep ak-base squirreled off to the side and use it as the source for future clones.

I.e.
```
conda create --name test-my-stuff --clone ak-base
```
### Activating your Conda env
Once you have a conda env created you’ll need to activate it with “conda activate <env-name>”
I.e.
```
conda activate ak-base
conda activate ak-work
```

###  SIDE QUEST: Install Chapel
If you haven’t done so, it’s time to install Chapel.  Arkouda currently depends on version 1.23.0.
Get the code here:  https://github.com/chapel-lang/chapel/releases/tag/1.23.0
Follow the quickstart here:  https://chapel-lang.org/docs/usingchapel/QUICKSTART.html

You will need to add a few env vars to your ~/.bashrc and add them to your path
I.e. Something like the following, !! Adjust CHPL_HOME to match your installation !!
```
export CHPL_HOME=~/opt/chapel-current                                                                                                                                     export PATH=$PATH:$CHPL_HOME/bin/linux64-x86_64
```

You’ll need to source your ~/.bashrc to make it take effect, and we’ll need to reactivate our conda env
```
source ~/.bashrc
which chpl
conda activate ak-work
```

### MINI BOSS!
Typing `conda activate` gets really annoying after a while.  Since we are already adding stuff to our bashrc consider adding an alias like `ca` so we can be lazy later.  In your ~/.bashrc add
```
alias ca='conda activate'
```
Now source your ~/.bashrc again and try it out
```
ca ak-work
```

### Resume the MAIN QUEST:  Arkouda
Github repos you will need
If your network blocks ssh, make sure you use https when cloning
> https://github.com/mhmerrill/arkouda

While you’re at it, you may as well fork the repo so you can have full control over side-branches etc.
Follow the github forking instructions 

If you forked adjust the command below as necessary, if you went with the main repo you can cut&paste
```
git clone https://github.com/mhmerrill/arkouda.git
```

### Build Arkouda
```
cd ~/projects/arkouda  # Or wherever you cloned it too
conda activate ak-work  # (if not already activated)  :: or `ca ak-work` if you set up the alias
```

Edit Makefile.paths if not done already, add the following
```
$(eval $(call add-path,/home/kyle/miniconda3/envs/ak-base))  
make  ## Takes between 10-20 minutes... about 18 for my laptop
```

Makefile.paths should be pointed to a conda env you don’t plan to delete.  You may need to adjust this file over time if you are changing versions of pyzmq/zmq h5py/hdf5.   If you manually installed those libs you can also leave Makefile.paths empty and use ENV vars to point to the appropriate zma and hdf5 paths.


You should now have successfully built Arkouda
