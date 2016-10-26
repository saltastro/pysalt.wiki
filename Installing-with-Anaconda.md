These installation instructions are for installing pysalt with Anaconda and assume that iraf is already installed on the system.  They assume you are starting on new installation, but that you have created an iraf directory in your home directory and have created a login.cl in that directory using `mkiraf`.  If you have not installed iraf, we current suggest using the [astroconda](http://astroconda.readthedocs.io/en/latest/installation.html) channel for its installation.

     #set up astroconda for the download an
     conda config --add channels http://ssb.stsci.edu/astroconda

     #set up the virtual environment
     conda create --name pysalt python=2.7
     source activate pysalt 
   
     #install conda packages
     conda install astropy scipy matplotlib pyqt=4 iraf pyraf stsci
     conda install -c astropy aplpy ccdproc 
  
     # install pip packages
     pip install pyspectrograph pywcs pyfits pyephem

     #download development version pysalt and add to login.cl
     cd iraf
     printf '%s\n%s\n' 'reset pysalt     = home$pysalt/' 'task  pysalt.pkg = pysalt$pysalt.cl' >> login.cl
     git clone https://github.com/saltastro/pysalt.git

     #pyds9 is only needed for proptools and can be skipped for non-MOS users
     wget hea-www.harvard.edu/RD/download/pyds9/pyds9-1.6.tar.gz
     tar -xvf pyds9-1.6.tar.gz
     cd pyds9-1.6
     python setup.py install