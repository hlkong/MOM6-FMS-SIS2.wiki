Here are the steps needed to merge with the most updated dev/gfdl version of MOM6:

      git checkout dev/gfdl
      git pull https://github.com/NOAA-GFDL/MOM6.git dev/gfdl
      git checkout shoebox
      git merge dev/gfdl

where _shoebox_ is my own branch. 

If we need a submodule update (new commits), do also the following

      git submodule update

# 

Citated from [Sina Khani's  Neverland Wiki](https://github.com/sinakhani/Neverland/wiki)