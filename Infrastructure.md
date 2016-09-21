## Install via docker-compose

docker-compose is the easiest way to run the application - follow steps in the [README](https://github.com/comses/miracle#setup). Prebuilt images for DeployR and Radiant are available at https://hub.docker.com/r/comses/.

## Incompatibility between Docker (>= 1.10) and OpenStack instances due to MTU settings

* To find current MTU settings on host, run `ifconfig`. Default for Compute Canada Cloud seems to be 1450
* Docker (>= 1.10) sets a default MTU of 1500. To change it, quote https://rahulait.wordpress.com/2016/02/28/modifying-default-mtu-for-docker-containers/

  1 Copy `/lib/systemd/system/docker.service` to `/etc/systemd/system/docker.service`. This is a good practice than modifying the original file itself.

```
    $ cp /lib/systemd/system/docker.service /etc/systemd/system/docker.service
```

  2 Modify the copied file and specify `--mtu=1450`. Note that we have two `-` before mtu:

```
    $ vi /etc/systemd/system/docker.service
    <tuncated>
    ExecStart=/usr/bin/docker daemon -H fd:// –mtu=1450
    <truncated>
```

  3 Reload the daemon and restart docker. Make sure to restart docker after you do daemon-reload.

```
    $ sudo systemctl daemon-reload
    $ sudo service docker restart
```

* If you upgrade Linux kernel, remember to reinstall image extras

```
    sudo apt-get install linux-image-extra-$(uname -r)
```