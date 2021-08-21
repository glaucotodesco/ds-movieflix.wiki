Line Command:

docker run -p 5432:5432 --name  dsmovieflix-pg12 -e POSTGRES_PASSWORD=1234567 -e POSTGRES_DB=dsmovieflix postgres:12-alpine