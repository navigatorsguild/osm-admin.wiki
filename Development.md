## Install Rust
See Rust [installation instructions](https://www.rust-lang.org/tools/install)

## Install Docker
See  docker[installation instructions](https://docs.docker.com/get-docker/)

## Install pgAdmin
See pgAdmin [installation instructions](https://www.pgadmin.org/download/)

## Install osmium
See osmium [installation instructions](https://osmcode.org/osmium-tool/)

## Install osmosis
See osmosis [installation instructions](https://wiki.openstreetmap.org/wiki/Osmosis/Installation)

## Download Planet.osm
- Download the [planet.osm](https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf) directly or by [torrent](https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf.torrent). This is a very large file.

## Prepare or Download Regional Extracts
```bash
# Small area, good for fast integration tests
$ osmium getid -r -t data/planet-latest.osm.pbf r365307 -o data/malta-boundary-latest.osm
$ osmium extract -p data/malta-boundary-latest.osm -o data/malta-latest.osm.pbf data/planet-latest.osm.pbf

# Relatively small but adds some complexity 
$ osmium getid -r -t planet-latest.osm.pbf r1473946 -o israel-boundary-latest.osm
$ osmium extract -p israel-boundary-latest.osm -o israel-latest.osm.pbf planet-latest.osm.pbf

# Densely mapped area, good for estimating the duration for planet.osm
$ osmium getid -r -t planet-latest.osm.pbf r51477 -o germany-boundary-latest.osm
$ osmium extract -p germany-boundary-latest.osm -o germany-latest.osm.pbf planet-latest.osm.pbf

```