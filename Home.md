This wiki documents how to install MOM6 on UChicago Research Computing Center (RCC).

***

**1. Clone and download the full modules of MOM6, including FMS and SIS2**

* Create a fork from [NOAA-GFDL/MOM6-examples](https://github.com/NOAA-GFDL/MOM6-examples)

* Download MOM6 - *read the following bullet point for more updated instruction!*

      git clone --recursive https://github.com/hlkong/MOM6-examples.git local_name_of_MOM6

     where _local_name_of_MOM6_ is just whatever you want to call your local copy of MOM6. I'll just name it MOM6, to be concise, in the following text. 

* It's now suggested that you directly download from [NOAA-GFDL/MOM6-examples](https://github.com/NOAA-GFDL/MOM6-examples), because it seems that my fork has outdated as of 11/24/2019. In this case, simply use the following command, instead of the above one:

      git clone --recursive https://github.com/NOAA-GFDL/MOM6-examples.git local_name_of_MOM6

* make _build_ directory under MOM6

      cd MOM6
      mkdir build

#

**2. Compile FMS**

* load the modules that would be used to compile, e.g. FORTRAN

    a) if the installation is on midway1, then do

      module unload intel intelmpi
      module load netcdf-fortran/4.4+intel-15.0
      module load intelmpi/5.0+intel-15.0

    b) if the installation is on midway2 (which is my case), then do

      module unload intel intelmpi
      module load netcdf-fortran/4.4.4+intel-16.0
      module load intelmpi/5.1+intel-16.0

* create _Makefile_ 

      mkdir -p build/intel/shared/repro/
      (cd build/intel/shared/repro/; rm -f path_names; \
      ../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
      ../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/ncrc-intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)

     after which you should have _build/intel/shared/repro/Makefile_. 

* create _env_ file

     The compiling command provided from [MOM6-examples/wiki/Getting-started](https://github.com/NOAA-GFDL/MOM6-examples/wiki/Getting-started) does not create the _env_ file needed for further compiling, so we need to manually create one:

      vim build/intel/env

     and then depending on whether you are on midway1 or midway2, paste the code from above a) or b) into _env_. 

* build the FMS library

      (cd build/intel/shared/repro/; source ../../env; make NETCDF=3 REPRO=1 FC=mpiifort CC=mpicc libfms.a -j)

     notice the differences from [MOM6-examples/wiki/Getting-started](https://github.com/NOAA-GFDL/MOM6-examples/wiki/Getting-started): here we need to add two more commands, `FC=mpiifort CC=mpicc`. 

     Now you've successfully compiled FMS!

#

**3. Compile MOM6 in ocean-only mode (without SIS2)**

   I'm using only the ocean component of MOM6 so I'll just post the related steps. For how to compile the SIS2 component please refer to the original [MOM6-examples/wiki/Getting-started](https://github.com/NOAA-GFDL/MOM6-examples/wiki/Getting-started). 

* create _Makefile_ for MOM6 ocean component

      mkdir -p build/intel/ocean_only/repro/
      (cd build/intel/ocean_only/repro/; rm -f path_names; \
      ../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
      ../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/ncrc-intel.mk -o '-I../../shared/repro' -p MOM6 -l '-L../../shared/repro -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names)

* If you have loaded the netcdf module with version later than netcdf-4.0.1, as shown above in a) or b), you will need to modify the _ncrc-intel.mk_ file

      vim src/mkmf/templates/ncrc-intel.mk

     to add the following line 

      LIBS += -lnetcdff -lnetcdf -lhdf5_hl -lhdf5 -lz

     below the following block of code

      ifeq ($(NETCDF),3)
        # add the use_LARGEFILE cppdef
        ifneq ($(findstring -Duse_netCDF,$(CPPDEFS)),)
          CPPDEFS += -Duse_LARGEFILE
        endif
      endif


* compile MOM6 ocean component

      (cd build/intel/ocean_only/repro/; source ../../env; make NETCDF=3 REPRO=1 LD=mpiifort FC=mpiifort CC=mpicc MOM6 -j)

     again, `LD=mpiifort FC=mpiifort CC=mpicc` needs to be added, compared to [MOM6-examples/wiki/Getting-started](https://github.com/NOAA-GFDL/MOM6-examples/wiki/Getting-started). 

# 

Were the above steps executed successfully, you should be able to fine the the ocean executable: `build/intel/ocean_only/repro/MOM6`. Congratulations!


