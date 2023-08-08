## Linux installation instructions

The typical installation instructions for CDO can be found [here ](https://code.mpimet.mpg.de/projects/cdo/embedded/index.html#x1-30001.1). However, some systems like cloud HPC systems via Parallel Works or AZHOP only support Centos7. 

## Example installation guide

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


