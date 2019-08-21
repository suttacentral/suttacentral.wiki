# Setup

You need to be able to SSH into the server, which requires an existing user create an account for you and add your SSH public key.

I add entries to /etc/hosts for the IP addresses of the servers, `staging` and `production`

# Process

First ssh in

```
ssh blake@staging
```

```
cd /opt/suttacentral
sudo git pull
```

## (Re)build containers

```
# Only needed if frontend files have changed
make rebuild-frontend
# Particularly if requirements.txt has changed, rebuild flask
docker-compose build sc-flask
```

You can also rebuild everything but this isn't normally needed
```
make rebuild-all
```

## Run containers

```
make run-prod-no-logs
```

If weird things happen you can view logs, with commands like:
```
# For all containers
docker-compose logs --tail 100 --follow
# Or for only one container
docker logs sc-frontend --tail 100 --follow
```

## Load Data

If data has changed, then run the following:

```
make load-data
make index-elasticsearch
make reload-uwsgi
```

For the nuclear option, run this beforehand:
```
make delete-database
make migrate
```


# Typical

```
ssh blake@staging
cd /opt/suttacentral
sudo git pull
make rebuild-frontend
make run-prod-no-logs
make load-data
make index-elasticsearch
make reload-uwsgi
```

# Nuclear Reset

```
ssh blake@staging
cd /opt/suttacentral
make rebuild-all
make delete-database
make migrate
make load-data
make index-elasticsearch
make reload-uwsgi
```