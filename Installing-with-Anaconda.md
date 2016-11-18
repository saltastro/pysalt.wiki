These installation instructions are for installing pysalt with Anaconda and assume that iraf is already installed on the system.  They assume you are starting on new installation, but if you already have iraf installed, you can skip the installation of that.  If you have not installed iraf, we current suggest using the [astroconda](http://astroconda.readthedocs.io/en/latest/installation.html) channel for its installation.

     #set up astroconda for the download an
     conda config --add channels http://ssb.stsci.edu/astroconda

     #set up the virtual environment
     conda create --name pysalt python=2.7
     source activate pysalt 
   
     #install conda packages
     conda install astropy scipy matplotlib pyqt=4 iraf pyraf stsci pyds9
     conda install -c astropy aplpy ccdproc 
  
     # install pip packages
     pip install pyspectrograph pywcs pyfits==3.3 pyephem

     #download development version pysalt and add to login.cl in your home directory
     mkdir iraf
     cd iraf
     mkiraf 
     [hit enter when asked]
     printf '%s\n%s\n' 'reset pysalt     = home$pysalt/' 'task  pysalt.pkg = pysalt$pysalt.cl' >> login.cl
     git clone https://github.com/saltastro/pysalt.git