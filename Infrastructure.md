## CentOS / RHEL Docker-based install

NOTE: automate this after all the steps have been made explicit (for poor man's alternative to docker-compose)

Dependencies: Python 2.7, Docker

AFAICT, we can't use docker-compose on RHEL6 yet, have to wait until we upgrade to RHEL7.

### Build docker images 

In the `docker` directory, build the base images first by running the following, in order:

0. `docker pull centos:7`
1. `docker build -t miracle/min -f min.Dockerfile .`
2. `docker build -t miracle/base -f base.Dockerfile .`
3. `docker build -t miracle/r -f r.Dockerfile .`

Next, build the DeployR, Radiant, Django, and Nginx docker images and pull a base image for the DB:

1. `cd deployr; docker build -t comses/miracle.deployr .`
2. `cd django; docker build -t comses/miracle.django .`
3. `cd nginx; docker build -t comses/miracle.nginx .`
4. `cd radiant; docker build -t comses/miracle.radiant .`
5. `docker pull sameersbn/postgresql:9.4-3`

This can also be done via `docker-compose build` if [docker-compose](https://docs.docker.com/compose/install/) is available.

## RHEL 6 installs

### Radiant

Link miracle project root `/miracle/projects` to `/srv/shiny-server/miracle`

### DeployR

Link miracle project root `/miracle/projects` to `/miracle/projects` (symlinked to `/home/deployr/deployr/7.4.1/deployr/external/data/public` by the Dockerfile)

Set server context to https://deployr.comses.net/deployr

### Celery
Celery needs to be run as the nginx user currently because the nginx upload process stores the uploaded file, owned by nginx. The entire permissions and user scheme here needs to be revisited, clarified, and cleaned up.

This also means that uploaded files need to be manually converted to be owned by the "miracle" user. Or we can have nginx be uid 1000 to match the Docker containers.


### set up postgres <-> docker container linkages
http://stackoverflow.com/questions/31249112/allow-docker-container-to-connect-to-a-local-host-postgres-database

### Connect to host port from docker container

1. Find ip address of `docker0` interface on the host. Use `ifconfig` or `sudo ip addr show docker0`. It is normally `172.17.0.1` or `172.17.42.1` or similar
2. Edit `postgresql.conf` file, and change `listen_addresses` to `172.17.0.1,localhost`
3. Edit `pg_hba.conf` file, and add a line to IPv4 location connections
```
host all all 172.17.0.1/16 md5
```
4. Restart database
5. Edit `radiant` container file `base/tools/data/manage_ui.R` line 457, change host to the `docker0` address, and user/pass/port as required
6. Poke a hole in the firewall, something like `iptables -I INPUT -p tcp -s 172.17.0.0/16 -d 172.17.42.1 --dport 5432 -j ACCEPT`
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

## Incompatibility between Docker (>= 1.10) and OpenStack instances due to MTU settings

* To find current MTU settings on host, run `ifconfig`. Default for Compute Canada Cloud seems to be 1450
* Docker (>= 1.10) sets a default MTU of 1500. To change it, quote https://rahulait.wordpress.com/2016/02/28/modifying-default-mtu-for-docker-containers/

    - Copy `/lib/systemd/system/docker.service` to `/etc/systemd/system/docker.service`. This is a good practice than modifying the original file itself.

```
    $ cp /lib/systemd/system/docker.service /etc/systemd/system/docker.service
```

    - Modify the copied file and specify `--mtu=1450`. Note that we have two `-` before mtu:

```
    $ vi /etc/systemd/system/docker.service
    <tuncated>
    ExecStart=/usr/bin/docker daemon -H fd:// –mtu=1450
    <truncated>
```

    - Reload the daemon and restart docker. Make sure to restart docker after you do daemon-reload.

```
    $ sudo systemctl daemon-reload
    $ sudo service docker restart
```

* If you upgrade Linux kernel, remember to reinstall image extras

```
    sudo apt-get install linux-image-extra-$(uname -r)
```


