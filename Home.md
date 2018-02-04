Welcome to the DistrictBuilder wiki!

# Development Setup

There are great notes on the README about how to set up a build in vagrant. Setting up the build environment directly through docker is also possible:

```
./scripts/update
./scripts/load_development_data
docker-compose exec django ./manage.py createsuperuser

# while the load command above runs, you can
# run this to start up the rest of the processes:
docker-compose up -d
docker-compose ps
```

The development setup consists of several services, the two most important being:
 * the website (django), which you can access from http://localhost:8000
 * geoserver: http://localhost:9091/geoserver/web

Tests can be run from the django console (at the time of this writing, most tests do not pass):

    docker-compose exec django ./manage.py test