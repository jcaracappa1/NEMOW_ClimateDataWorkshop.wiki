## Linux installation instructions

The typical installation instructions for CDO can be found [here ](https://code.mpimet.mpg.de/projects/cdo/embedded/index.html#x1-30001.1). However, some systems like cloud HPC systems via Parallel Works or AZHOP only support Centos7. 

## Installation notes for Ubuntu

Installing from the package library is the easiest but might not be up to date `sudo apt-get install cdo`

Otherwise I've found installing via conda the easiest. Those instructions can be found [here](https://code.mpimet.mpg.de/projects/cdo/embedded/index.html#x1-40001.1.1) under 1.1.1.3. The only difference being to actually install the CDO libraries use: 
```
conda install -c conda-forge cdo
conda install -c conda-forge python-cdo
```

Then you will have to add the location that CDO is installed (usually in the miniconda folder) to the environment path for that system. Something like:
`export PATH="/path/to/dir:$PATH"`


## Installation guide for Centos7

Install prerequisites  
`yum install nco netcdf netcdf-devel hdf hdf-devel hdf5 hdf5-devel devtoolset-7`  
Enable updated compiler  
`scl enable devtoolset-7 bash`  
Install desired version of CDO from URL  
```bash
sudo wget -c wget -c https://code.mpimet.mpg.de/attachments/download/28013/cdo-2.2.0.tar.gz  
sudo tar -xvzf cdo-2.2.0.tar.gz  
cd cdo-2.2.0  
sudo ./configure --with-netcdf=/usr/local/NETCDF-C.4.7.0-gfortran --with-hdf5=/usr/local/HDF-1.10.5-gfortran FC=gfortran F77=gfortran  
sudo make  
sudo make install
```


