Here are the steps needed to merge with the most updated dev/gfdl version of MOM6.

    git checkout dev/gfdl

This dev/gfdl is the local branch "copy" of remote dev/gfdl branch. 

    git pull https://github.com/NOAA-GFDL/MOM6.git dev/gfdl

by doing this, you have synchronized the content of local _dev/gfdl_ branch with remote _dev/gfdl_ branch.

    git checkout shoebox
    git merge dev/gfdl

now you have merged your local _dev/gfdl_ branch **into** your local working branch, _shoebox_. 

If we need a submodule update (new commits), do also the following

    git submodule update

If compiling failed after following the above steps: try

    git submodule init
    git submodule update

Now update changes in local branch to remote branch on GitHub:

    git push https://github.com/hlkong/MOM6.git branch_name_on_GitHub


# 

Based on [Sina Khani's  Neverland Wiki](https://github.com/sinakhani/Neverland/wiki)