# CampusCoffee (WS 25/26)

## Prerequisites

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) or a compatible open-source alternative such as [Rancher Desktop](https://rancherdesktop.io/).
* Install the [Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21&os=any&arch=any) and [Maven 3.9](https://maven.apache.org/install.html) either via the provided [`mise.toml`](mise.toml) file (see [getting started guide](https://mise.jdx.dev/getting-started.html) for details) or directly via your favorite package manager.
* Install a Java IDE. We recommend [IntelliJ](https://www.jetbrains.com/idea/), but you are free to use alternatives such as [VS Code](https://code.visualstudio.com/) with suitable extensions.

## Build application

First, make sure that the Docker daemon is running.
Then, to build the application, run the following command in the command line (or use the Maven integration of your IDE):

```shell
mvn clean install
```
**Note:** In the `dev` profile, all repositories are cleared before startup, the initial data is loaded (see [`LoadInitialData.java`](application/src/main/java/de/seuhd/campuscoffee/LoadInitialData.java)).

You can use the quiet mode to suppress most log messages:

```shell
mvn clean install -q
```

## Start application (dev)

First, make sure that the Docker daemon is running.
Before you start the application, you first need to start a Postgres docker container:

```shell
docker run -d -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:17-alpine
```

Then, you can start the application:

```shell
cd application
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
**Note:** The data source is configured via the [`application.yaml`](application/src/main/resources/application.yaml) file.

## REST API

You can use `curl` in the command line to send HTTP requests to the REST API.

### POS endpoint

#### Get POS

All POS:
```shell
curl http://localhost:8080/api/pos
```
POS by ID:
```shell
curl http://localhost:8080/api/pos/1 # add valid POS id here
```

#### Create POS

```shell
curl --header "Content-Type: application/json" --request POST --data '{"name":"New Café","description":"Description","type":"CAFE","campus":"ALTSTADT","street":"Hauptstraße","houseNumber":"100","postalCode":69117,"city":"Heidelberg"}' http://localhost:8080/api/pos
```

#### Update POS

Update title and description:
```shell
curl --header "Content-Type: application/json" --request PUT --data '{"id":4,"name":"New coffee","description":"Great croissants","type":"CAFE","campus":"ALTSTADT","street":"Hauptstraße","houseNumber":"95","postalCode":69117,"city":"Heidelberg"}' http://localhost:8080/api/pos/4 # set correct POS id here and in the body
```


<br><br><br><br>


Sorry for bad formatting but I did not know how to properly format a README file
#### Local Development & API Testing Guide

This section documents the exact commands that we used to run the application locally and to test the REST API POST/GET as required in Aufgabe 3.2
1. Start PostgreSQL using Docker - after making sure Docker Desktop is running, we then start a PostgreSQL container:

```shell
docker run -d --name campus-postgres `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=postgres `
  -e POSTGRES_DB=postgres `
  -p 5432:5432 postgres:17-alpine
```

To verify that the database is running we use: 
```shell
docker ps
```

<br>
2. Start the application (dev profile)

```shell
$ cd application
$ mvn spring-boot:run
```

This launches the Spring Boot backend on http://localhost:8080

<br>
3. Create a new POS entry (POST request)
A new Point of Sales (POS) entry can be created with the following JSON structure.

```shell
$ curl.exe -X POST "http://localhost:8080/api/pos" `
  -H "Content-Type: application/json" `
  -d "{
    \"name\": \"Bäckerei Kohlmann\",
    \"description\": \"Bakery in Neuenheimer Feld\",
    \"type\": \"BAKERY\",
    \"campus\": \"INF\",
    \"street\": \"Im Neuenheimer Feld\",
    \"houseNumber\": \"370\",
    \"postalCode\": 69120,
    \"city\": \"Heidelberg\"
  }"
```
<br>
4. Verify the POS was stored (GET request)
$ curl.exe "http://localhost:8080/api/pos"

what we got --> 

```shell
C:\Users\soldi>curl.exe "http://localhost:8080/api/pos"
[{"id":1,"createdAt":"2025-11-06T12:51:08.445339","updatedAt":"2025-11-06T12:51:08.445339","name":"Schmelzpunkt","description":"Great waffles","type":"CAFE","campus":"ALTSTADT","street":"Hauptstraße","houseNumber":"90","postalCode":69117,"city":"Heidelberg"},{"id":2,"createdAt":"2025-11-06T12:51:08.475767","updatedAt":"2025-11-06T12:51:08.475767","name":"Bäcker Görtz ","description":"Walking distance to lecture hall","type":"BAKERY","campus":"INF","street":"Berliner Str.","houseNumber":"43","postalCode":69120,"city":"Heidelberg"},{"id":3,"createdAt":"2025-11-06T12:51:08.486198","updatedAt":"2025-11-06T12:51:08.486198","name":"Café Botanik","description":"Outdoor seating available","type":"CAFETERIA","campus":"INF","street":"Im Neuenheimer Feld","houseNumber":"304","postalCode":69120,"city":"Heidelberg"},{"id":4,"createdAt":"2025-11-06T12:51:08.496482","updatedAt":"2025-11-06T12:51:08.496482","name":"New Vending Machine","description":"Use only in case of emergencies","type":"VENDING_MACHINE","campus":"BERGHEIM","street":"Teststraße","houseNumber":"99a","postalCode":12345,"city":"Other City"}]
```


This is the JSON file that we did POST to and then we did GET, we got it as a JSON file.

