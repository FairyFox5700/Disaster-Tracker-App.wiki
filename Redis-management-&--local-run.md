## Start redis locally with docker
run this command:
`docker run --name redis -p 6379:6379 -d redis`

## ssh to container:

`docker exec -it redis sh`

## open redis cli

`redis-cli`

## get all hashed events

`hgetall hashDisasterEvent`

## clear all from redis ( BE CAREFUL!)

`flushall`