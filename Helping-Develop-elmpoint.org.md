Here's a quick rundown of the makeup of the code, how to set it up on your machine, and how to contribute best.

## Contents

1. [Code Explanation](#code-explanation)
1. [Contribution Guidelines](#contribution-guidelines)
1. [Installation](#installation)

## Code Explanation

The project, in its current iteration, is a containerized project, and each root folder represents one container. At least for local use, the project can be built using [Docker Compose](https://docs.docker.com/compose/). `/docker-compose.yml` contains all the information you need to get the full project up and running.

### Containers

These are the containers that make up the project:

#### nginx

Nginx is the http proxy used here, to combine the different sections and provide some protection. Currently, it is simply a few routes that proxy to the other containers.

#### web

This is the main container: a Node.js express server. It contains all static files and any custom server processing. It is served on the root of the website.

#### ghost

Ghost is a service similar to wordpress, but it's simpler to use. It will be used for the desired "dynamic" portion of the website, in which you can post and edit without coding knowledge. Ghost is currently served on /gh/ on the website.

#### db

This is the database used by ghost to store site data.

## Contribution Guidelines
Thanks for wanting to help out here! The codebase is quickly developing and changing, so to make sure you don't step on anybody's toes, first have a look at any [active project](https://github.com/hingobway/elmpoint.org/projects) for one of the To-Do tasks. This should ensure you stay out of everyone's way. If there is nothing there, feel free to take a look at general [issues](https://github.com/hingobway/elmpoint.org/issues) to solve.

## Installation
Here is the initial setup process before you can begin developing on your machine.

### 1. Download Software
You'll need [Docker](https://www.docker.com/get-started) to run this project. Whatever edition works, but make sure you have Docker Compose installed.

Then, clone the source and you're ready to move on.

### 2. Preparation & Configuration
This project uses one root configuration file, which is currently just a standard `.env` file at the root. To get this file, with whatever tokens you may need, [message @hingobway](https://twitter.com/hingobway).

Also, Ghost will require configuration to run. If you are authorized to receive tokens, a JSON file containing Ghost configuration can also be sent to you to save some time with that.

The static application files (js & css) need to built for the website to work properly. This is fully prepared already, so you can do this by running the following (must be inside `web/`):
```sh
# Gulp once for prep
$ gulp all

# Watch for changes and gulp on changes
$ gulp watch
```

### 3. Starting the application
You should be in the root directory of the project in bash/git bash. Here are a few useful commands:

```sh
# To start the application:
$ docker-compose up -d

# To stop the application:
$ docker-compose down

# To stop the application and delete all storage (clear ghost site data):
$ docker-compose down -v

# To view logs for a particular container:
$ docker-compose logs -f [container name]
# For example,
$ docker-compose logs -f web
```

Changes you make to any files in the repo will automatically propagate in its container, with the exception of Docker configuration files (Dockerfile or docker-compose.yml) and any environment configuration variables in `/.env`. For changes to either of those, you can reload the full project with:
```sh
$ docker-compose up -d --build
```

### 4. Finalizing Setup
Almost everything should work out of the box, with the exception of Ghost. Ghost must be configured in full as configuration is stored in a docker volume (persistent unless you force remove it, like above). This takes a few steps:

a. Go to `http://localhost/gh/` and run through the initial setup--the only thing that matters is your own user account.

b. Go to the ghost configuration panel at `http://localhost/gh/ghost`. Choose `Labs` in the sidebar, then under `Import Content` choose the provided ghost configuration file and click `Import`.

c. Download [the Attila theme](/zutrinken/attila/archive/master.zip). Go to `Design` in the sidebar and choose `Upload a theme`. Then select that zip.

d. Go to `General` and upload the `Publication logo`. The icon can be found at `http://localhost/images/logo-512.png` (in the repo, [`/web/public/images/logo-512.png`](/hingobway/elmpoint.org/blob/master/web/public/images/logo-512.png).)

> **NOTE:** Depending on what edition of Docker you have, Docker may not be running on localhost. If you get nothing when you go to localhost, try running `docker-machine ip` in your terminal and use that IP address instead.

That's about it! Enjoy tinkering and improving.
