
# Quick start

This guide takes you though on, how you will be able to setup **Flair BI** on your machine and start querying your data.

## Steps to follow

### Step 1

Clone the [flair-tools](https://github.com/viz-centric/flair-tools) repository and `cd` into it.

```sh
# Clone
git clone https://github.com/viz-centric/flair-tools.git
# Go into that directory
cd ./flair-tools
```

### Step 2 

`Optional`

Start the reverse proxy by running the below command. This step is required if you are would like to encypt the traffic from the browser to Flair BI. 

```sh
docker-compose -f traefik.yml pull
docker-compose -f traefik.yml up -d
```

### Step 3

`Mandatory`

Start the flair application by running the following command

```sh
docker-compose -f flair-app.yml pull
docker-compose -f flair-app.yml up -d
```

Wait approximately 5 minutes before all containers start. Make sure all the docker containers are up and running.

> **Note**: The `latest` tag is pulled down for each docker image

## Cleaning up the environment

Run the following commands
```sh
docker-compose -f flair-app.yml down
docker-compose -f traefik.yml down
```

## Deleting old images

For fetching the latest docker images please fo the following

```sh
docker rmi <image you want to delete>
```

## Access the application

If the application is started with the reverse proxy, app will be available at: [https://localhost/flairbi/#/](https://localhost/flairbi/#/), if not at [http://localhost:8002/#/](http://localhost:8002/#/)

```yaml
Credentials:
    Username: flairadmin
    Password: admin
```

> **Note**: 
> If the application dosent seem to show up, please check if the docker containers are working as expected. If any of them are down, please raise an ISSUE in github and we will fix it for you as always :smile:
> You can also contact us at [admin@vizcentric.com]()

## Enable SSL 

It is possible to enable SSL connection between services that use gRPC, such as bi - engine - cache. In order
to do so, please enable `GRPC_SSL_ENABLED` properties to `true` in `flair-app.yml`.

## Next steps

Now that you have got the application up and running, you can go ahead and [create a connector](https://github.com/viz-centric/flair-bi/wiki/Setting-up-connectors) so that you can start visualizing data.
