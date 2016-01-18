1. Create and start every container but the `django` container
2. Wait a few seconds (on my computer I sometimes need to wait up to 5s) for the postgres service to be ready in the `db` container before starting the `django` container
3. Go to the Deployr website and add a user with username `DEFAULT_DEPLOYR_USER` and password `DEFAULT_DEPLOYR_PASSWORD`
4. Go into the `radiant` container and add all the R dependencies necesssary to run the LUXE example app
5. Go into the `django` container and start `redis-server` and a celery worker (`celery -A miracle worker -l debug` for helpful error messages otherwise just use `celery -A miracle worker -l info`). You may also want to load the LUXE or RHEA example on the command line with the `load_project` Django management task. Since neither of these archives are in the docker container right now you will have to add them.

The command for copying the LUXE example into the Django container should look something like:

```
docker cp miracle/luxedemo.packrat.tar.gz miracle_django_1:/code
```

The container name `miracle_django_1` may be different from you container since the first part of the name is based on the directory name `docker-compose` was called in.