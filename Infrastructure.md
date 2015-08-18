### installing GDAL on RHEL 6
- `yum install hdf5 hdf5-openmpi` from epel
- manually install netcdf from http://rpm.pbone.net/index.php3/stat/4/idpl/25667835/dir/redhat_el_6/com/netcdf-4.1.1-3.el6.5.x86_64.rpm.html
- `yum install gdal` should now work


### installing opencpu on RHEL 6
- install [netpbm](http://rpmfind.net//linux/RPM/centos/6.7/x86_64/Packages/netpbm-10.47.05-11.el6.x86_64.html) and [netpbm-progs](http://rpmfind.net//linux/RPM/centos/6.7/x86_64/Packages/netpbm-progs-10.47.05-11.el6.x86_64.html) 
- follow steps in [opencpu buildscript](https://github.com/jeroenooms/opencpu-server/blob/master/rpm/buildscript.sh) to build a RPM from source