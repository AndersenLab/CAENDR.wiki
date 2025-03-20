# Overview

This document describes how to run the CaeNDR project locally.

FIRST, please perform all required setup steps in ["Getting Started"](Getting-Started)!  If you cannot get something to run here, please make sure it's not a setup problem!

There are a few components of the site you might want / need to run:

| Component | Application | Description | Link |
| --- | --- | --- | --- |
| Database Proxy | Docker | Local connection to the GCP database. Must be started & stopped. REQUIRED to run the site! | [Read more](#database-proxy-docker) |
| Site Module    | VSCode (Flask App) | The CaeNDR front-end site / web app. | [Read more](#site-module) |
| Other Modules  | VSCode | Other independent modules involved in the CaeNDR project. | [Read more](#other-modules) |


# Environment Variables

| Variable | Description | Sample Value(s) |
| --- | --- | --- |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to the GCP service account JSON file; see (here). | `~/.gcp/{ NAME_OF_FILE }.json` |
| `ENV` | The GCP environment to run the project relative to. | `development`, `qa`, `main` |


## Setting Environment Variables

Run the following in your terminal window:
```bash
export GOOGLE_APPLICATION_CREDENTIALS=~/.gcp/NAME_OF_THE_SERVICE_ACCOUNT_FILE.json
export ENV=development
```

You may need to do this for each window for multiple apps.



# Database Proxy (Docker)

## Starting the Database Proxy

Before starting the proxy, make sure to set the environment variables. (link)

Open one terminal window and run:
```
cd src/modules/site
make clean
make configure
make cloud-sql-proxy-start
```

Check that the cloud-sql-proxy docker container is running:
```
$ docker ps
```

Expected Result:
```
CONTAINER ID   IMAGE                                            COMMAND                  CREATED       STATUS        PORTS                    NAMES
9413d4f448f0   gcr.io/cloudsql-docker/gce-proxy:1.28.1-alpine   "/cloud_sql_proxy -i…"   3 weeks ago   Up 23 hours   0.0.0.0:5432->5432/tcp   caendr-cloud-sql-proxy-1
```
Please note that the CONTAINER_ID will be different on your machine. 

Keep this docker container running while running the site below.



## Stopping the Database Proxy

Once you are done working on the site and no longer need the database, then close the connection:

```
make cloud-sql-proxy-stop
```

if this does not stop the container, do this: 
```
docker ps
```

Expected Result:
```
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS          PORTS                    NAMES
75ef941c1e64   gcr.io/cloudsql-docker/gce-proxy:1.28.1-alpine   "/cloud_sql_proxy -i…"   29 minutes ago   Up 29 minutes   0.0.0.0:5432->5432/tcp   caendr-cloud-sql-proxy-1
```

Find the CONTAINER_ID (first column) and stop the container manually with:
```
$ docker kill 75ef941c1e64
```





# Site Module






# Other Modules

## Running modules locally
-------------------------------------------------------------------
Set ENV and GOOGLE_APPLICATION_CREDENTIALS environment variables:
```bash
export MODULE_DB_OPERATIONS_CONNECTION_TYPE=localhost
export MODULE_DB_TIMEOUT=3
export ENV={ENV_TO_DEPLOY}
export GOOGLE_APPLICATION_CREDENTIALS={PATH_TO_GCP_CREDENTIALS}
```

If the module requires a connection to the Cloud SQL instance, you will need to keep the [Google Cloud SQL proxy](https://cloud.google.com/sql/docs/mysql/quickstart-proxy-test#macos-64-bit) running in the background:
```bash
./cloud_sql_proxy -instances=${GOOGLE_CLOUD_PROJECT_ID}:${GOOGLE_CLOUD_REGION}:${MODULE_DB_OPERATIONS_INSTANCE_NAME} -dir=/cloudsql &
```
or
```bash
make cloud-sql-proxy-start
```

Then switch to a different terminal prompt and change to the module's src directory:
```bash
make run
```



***



## To make changes to the NEW site-v2 templates*
Open a second terminal window 
```
export GOOGLE_APPLICATION_CREDENTIALS=~/.gcp/NAME_OF_THE_SERVICE_ACCOUNT_FILE.json
export ENV=development
cd src/modules/site-v2
make configure
make dot-env
make venv
code ../../..
```

The last command will open Visual Studio Code at the root of the project. From the DEBUG->List of options, select "Run Site-v2 (requires a local Postgres instance or cloud-sql-proxy)" and click "Play'.