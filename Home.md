# Workflow with Docker-Compose
Welcome to the docker-cms-7-apache wiki! Here we will document a developer workflow using docker and docker-compose. There are only two dependencies for this workflow; install docker and docker-compose. We are currently using docker compose v2 and this requires docker compose vs 1.6 or above.

## Set Up
Clone, or fork this repository to a local directory. The repository contains three files that define your environment; docker-compose.yml, Dockerfile and apache-config.conf. 

The apache-config.conf file is the default Apache configuration file for this environment. Important configurations include the document root, "/var/www/html/docroot" and "allowoverride all" needed for mode rewrite and many CMS setups. 

The main setup for the PHP webhead and apache is defined in the Dockerfile. This file must keep this specific name for Docker to notice it and build the docker image. Once the Docker image is build it will not build it again. The Dockerfile in this repository extends a PHP supported docker images and adds extensions like vim, curl, composer, Drupal console and drush among other things.

Docker Compose is a text file in the yaml syntax used to define a full stack for your project. This allows for building and maintaining a multi-container docker setup with internal linking for a closed stack experience. For more information on compose read its documentation: https://docs.docker.com/compose/overview/

## Build/Start Your Stack
If this is the first time you start your stack it will build the Dockerfile and pull other images reference in the compose file. After the first time bringing up your stack all other stacks will start much quicker. Use the  docker-compose command to bring up your stack.

    docker-compose up

If you do not already have a mysql and html folder they will be created. You can now add the Drupal/Wordpress code base to a html/docroot folder.

Configure your settings file with MySQL, and Redis. Mysql will use the host as "db" and the database and user info defined in the docker-compose file. Redis uses port 6375 and Solr uses host "solr" with path of /solr/drupal

SSH into your PHP container by listing the containers

    docker ps

Use the container name to execute bash in the container

    docker exec -it YOUR_DOCKER_NAME /bin/bash

Importing your db from outside the container

    docker exec -i CONTAINERNAME mysql -u root -pmysql wordpress < ./backup.sql


