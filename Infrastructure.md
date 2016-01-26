## RHEL 6 installs

### set up postgres <-> docker container linkages
http://stackoverflow.com/questions/31249112/allow-docker-container-to-connect-to-a-local-host-postgres-database

### GDAL

Needed for geodjango: imports from `django.contrib.gis.gdal` fail otherwise, preventing startup.

For some reason, netcdf libraries are missing (yum fails to resolve it) even though `gdal` exists in the epel repositories (and pgdg94 repos). 

- `yum install hdf5 hdf5-openmpi` from epel
- manual RPM install: [netcdf](http://rpm.pbone.net/index.php3/stat/4/idpl/25667835/dir/redhat_el_6/com/netcdf-4.1.1-3.el6.5.x86_64.rpm.html)
- `yum install gdal` should now work

### [opencpu](https://github.com/jeroenooms/opencpu-server#readme)

Building source RPMs is laborious. Docker install recommended.
- manual RPM install: [netpbm](http://rpmfind.net//linux/RPM/centos/6.7/x86_64/Packages/netpbm-10.47.05-11.el6.x86_64.html) and [netpbm-progs](http://rpmfind.net//linux/RPM/centos/6.7/x86_64/Packages/netpbm-progs-10.47.05-11.el6.x86_64.html) 
- follow steps in [opencpu buildscript](https://github.com/jeroenooms/opencpu-server/blob/master/rpm/buildscript.sh) to build a RPM from source

### opencpu docker install

- `sudo yum install docker-io docker-io-logrotate docker-io-vim`
- `sudo service start docker`
- `sudo docker run -p 8004:8004 opencpu/base`

Currently on RHEL 6 this generates a broken server that only responds with
```
Failed to set rlimit. ENOSYS

In call:
rlimit_wrapper("rlimit_as", hardlim, softlim, pid, verbose)
```

See http://stackoverflow.com/questions/26317626/opencpu-failed-to-set-rlimit-enosys for a similar problem but for Ubuntu (appears that disabling AppArmor fixed it). Could be SELinux or other virtualization issue. 