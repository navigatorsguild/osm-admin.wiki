# Experiment

Before using this software in production it is a good idea to experiment with it in a sand-boxed environment and to get familiar with its behavior. This page explains how to set up an experimentation sandbox on a Mac laptop.

## Install Docker
See  docker [installation instructions](https://docs.docker.com/get-docker/)

## Install pgAdmin
See pgAdmin [installation instructions](https://www.pgadmin.org/download/). pgAdmin will be handy in examining the results of imports. 

## Clone osm-admin repository
```bash
$ git clone https://github.com/navigatorsguild/osm-admin.git
$ cd osm-admin
```

## Download extracts
Download regional extracts from http://download.geofabrik.de/index.html. It is also possible to download [planet.osm](https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf) directly or by [torrent](https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf.torrent) and prepare extracts alone. This is a very large file. 

```bash
$ curl http://download.geofabrik.de/europe/malta-latest.osm.pbf -o malta-latest.osm.pbf
```

## Run PostgreSQL database
It is possible to use a vanilla PostgreSQL for experimentation, however this repository comes with a Dockerfile for a database already initialized with an `openstreetmap` database and `openstreetmap` user. 

First we build the database
```bash
$ docker build db -t osm-test-db
```

Now we create the volume for PostgreSQL data and the network we will use to access it. Note that docker volumes are much faster than volumes bound to host filesystem. You may need to increase the docker managed disk space in Docker Desktop Settings/Resources.

```bash
$ docker volume create osm-test-db-vol
$ docker network create osm-test-net
```

Now we can run the database
```bash
$ docker run \
  --network osm-test-net \
  --name osm-test-db \
  -v osm-test-db-vol:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=openstreetmap \
  -e POSTGRES_HOST_AUTH_METHOD=trust \
  -p 5432:5432 \
  -d osm-test-db

# verify the database is actually running...

$ until docker exec -it osm-test-db pg_isready -U postgress
do
  echo "Waiting for osm-test-db"
  sleep 1
done
```

Now let's create the volume for the `osm-admin` container and will run our first import.
```bash
$ docker volume create osm-test-vol
$ echo "" >  ./pg_restore.log
$ echo "" >  ./pg_restore.error.log
$ chmod go-rwx ./db/pgpass

$ docker run --rm --name osm-admin -it \
  --network osm-test-net \
  -v ${PWD}/db/pgpass:/root/.pgpass \
  -v osm-test-vol:/var/lib/osm/ \
  -v ${PWD}/pg_restore.log:/var/log/osm/pg_restore.log \
  -v ${PWD}/pg_restore.error.log:/var/log/osm/pg_restore.error.log \
  -v ${PWD}/malta-latest.osm.pbf:/var/lib/osm/input/malta-latest.osm.pbf \
  navigatorsguild/osm-admin \
  --verbose \
  import \
  --input /var/lib/osm/input/malta-latest.osm.pbf \
  --input-format pbf \
  --output /var/lib/osm/output/test-dump \
  --host osm-test-db \
  --port 5432 \
  --database openstreetmap \
  --user openstreetmap \
  --no-password

```




 