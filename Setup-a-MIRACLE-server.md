The MIRACLE server itself is fully reproducible. It can be set up on a private server or any modern cloud facilities such as Amazon EC2 and Microsoft Azure following a few simple steps. MIRACLE works on any operating systems that support Docker (version 0.11.2 or later) and `docker-compose`.

* Install Docker and `docker-compose`.
* Download the MIRACLE source code using `git clone https://github.com/comses/miracle`.
* Create configuration files based on `docker-compose.yml.example` and `django/miracle/settings/local.py.example`.
* Change all passwords, keys and secrets used in the app, and change NGINX settings according to requirements. A detailed list of the changes required can be found [here](https://github.com/comses/miracle).
* Build and run the system using `./build.sh`. This will build and instantiate the containers with all required software. The first build takes 10 to 20 minutes depending on hardware, but subsequent startup should only take about 15 seconds.
