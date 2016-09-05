# Need

Quite often the applications using Mongo as a DB, needs to implement features like elastic search on a particular data set. For instance, "search for recipes" from a cookbook application, where we expect to see suggestion as soon as we type few letters in the search box.

# solution

**Elasticsearch docker image**

### run mongo in container & mean app
docker run --restart=always --name mongo-rnd -p 27017:27017 -v /opt/mongo_rnd:/data/db -d mongo:3.2.9 --auth
docker run --restart=always  -p 127.0.0.1:9000:9000 -d --name meanapp --link mongo-rnd:mongo-rnd 33c0a07e8f66
