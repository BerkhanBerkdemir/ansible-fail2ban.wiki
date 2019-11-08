This guide will assume that you have enough permission to run `pip` and
`docker`, already in the cloned project directory.

## Create virtual environment

Creating a virtual environment is not a requirement but will speed you up

```bash
virtualenv venv
source venv/bin/activate
```

## Install project dependencies

This project mainly uses `pip`, and required dependencies are defined in
`requirements.txt`. You can easily install dependencies with following command

```bash
pip install -r requirements.txt
```

## Running tests

> Molecule requires Docker as a driver.

This project uses [Molecule][molecule] to test role behavior. You can also test
the behavior of the role with

```bash
molecule test
```

### Testing with different opearting systems and/or versions

`DOCKER_IMAGE` and `DOCKER_TAG` are defined in the
`/molecule/default/molecule.yml`. Those environment variables will allow you to
set the operating system and/or version. For example,

```bash
DOCKER_IMAGE=centos DOCKER_TAG=7 molecule test
```

With that, you can easily test CentOS 7 machines. Please check for further
operating system support on [Docker Hub][hub-docker].

[molecule]: https://molecule.readthedocs.io
[hub-docker]: https://hub.docker.com/search?q=&type=image&category=os
