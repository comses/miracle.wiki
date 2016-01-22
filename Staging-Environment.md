1. Rename `django/miracle/settings/local.py.example` to `local.py`, and change the passwords, urls and keys
2. Rename `docker-compose.yml.example` to `docker-compose.yml`, and change the passwords and local paths for socket file (line 47)
3. Build all Docker images using `docker-compose build`
4. Start all containers using `docker-compose up`. The `django` container is likely to fail to start. Wait a few seconds (for the `postgres` service to be ready in the `db` container) before starting the `django` container again (`docker start miracle_django_1`, note that the container name may be different on your system)
5. Go to the Deployr website and add a user with username `DEFAULT_DEPLOYR_USER` and password `DEFAULT_DEPLOYR_PASSWORD` as specified in `local.py`
6. Go into the `radiant` container and add all the R dependencies necessary to run the LUXE example app
7. Go into the `django` container and start `redis-server` and a celery worker (`celery -A miracle worker -l debug` for helpful error messages otherwise just use `celery -A miracle worker -l info`). You may also want to load the LUXE or RHEA example on the command line with the `load_project` Django management task. Since neither of these archives are in the docker container right now you will have to add them.

The command for copying the LUXE example into the Django container should look something like:

```
docker cp miracle/luxedemo.packrat.tar.gz miracle_django_1:/code
```

The container name `miracle_django_1` may be different from you container since the first part of the name is based on the directory name `docker-compose` was called in.