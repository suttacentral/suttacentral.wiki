When upgrading the version of ArangoDB, it does not automatically upgrade the database.

After docker-compose has updated the container (i.e. after you've run `make run-dev`), you either need to delete the data volume so ArangoDB starts afresh, or run the following to have it upgrade the database:

```
docker-compose stop sc-arangodb
docker-compose run sc-arangodb arangod --database.auto-upgrade
docker-compose start sc-arangodb
```