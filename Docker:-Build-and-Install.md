# Docker

## Build the image
You have to run following commands to produce the required docker image file:

1. `grunt build:docker`: This will produced the necessary zip file of restyaboard which will be used in the generation of the docker images.
2. `docker build -t docker-hub-name/restyaboard:0.63 .`: Builds the image file and the tag the created image as `docker-hub-name/restyaboard:0.63`
3. Login in docker hub via shell and push the image `docker push docker-hub-name/restyaboard:0.63`. This will upload all layers to docker hub. 


## Install

The restyaboard platform will be available through docker hub and the specified name.

To easily startup the application you can use following compose:

```
version: '2'
services:
  restyaboard:
    image: docker-hub-user/restyaboard:0.63
    volumes:
       - /var/opt/restya/media:/usr/share/nginx/html/media
    environment:
      - POSTGRES_HOST=postgres
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=admin
      - POSTGRES_DB=restyaboard
      - SMTP_DOMAIN=domain
      - SMTP_USERNAME=user
      - SMTP_PASSWORD=pass
      - SMTP_SERVER=server
      - SMTP_PORT=465
      - TZ=Etc/UTC
    depends_on:
      - postgres
    restart: always

  postgres:
    image: postgres:9-alpine
    environment:
      - POSTGRES_HOST=postgres
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=admin
      - POSTGRES_DB=restyaboard
    restart: always
```
