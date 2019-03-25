If static pages have changed, run:
```
make rebuild-static-pages
```
This command requires some environment setup, basically create a non-dockerized Node install and add the appropriate packages. Or get another dev to run the command. The freshly generated static pages should be added to git repository.


Next the docker image needs to be updated:

```
docker-compose build sc-frontend
```

After that a normal `make run-prod` should result in the new assets appearing live.