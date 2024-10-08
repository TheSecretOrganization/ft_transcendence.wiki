## Install Docker
* Windows - WSL: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* Mac: [OrbStack](https://orbstack.dev/download)

## Clone the project
```
git clone git@github.com:TheSecretOrganization/ft_transcendence.git
cd ft_transcendence
```

## Create Python Venv
Make sure you have Python installed:
```
python3 --version
```
To create and activate the virtual environment:
 ```
python3 -m venv venv
source venv/bin/activate
```
Once the virtual environment is active, upgrade pip and install the required dependencies:
```
pip install --upgrade pip
pip install -r django/conf/requirements.txt
```
If you encounter issues with missing dependencies, ensure `python3-venv` is installed.

**Note:** If `python3` doesn't work, try with `python`.

## Set-up Env file
```
cp .env.template .env
```
**Do not push** the `.env` file to version control.

## Configure 42oauth env variables
### Create a 42 application
Go to [42 applications page](https://profile.intra.42.fr/oauth/applications) then register a new one. For all the first fields, they are up to you. For the `Redirect URI` field, the value *must* be `https://localhost:4443/authorize`. Leave the scope as default.

### Set env variables
On your application page copy the `UID` to `OAUTH_UID` and the `SECRET` to `OAUTH_SECRET` in the `.env` file.


## Start the project
To start the project, simply run:
```
docker compose up
```
For **development mode**, where Docker watches for file changes and reloads, use:
```
docker compose up -w
```
If you’ve made changes to the Dockerfile or dependencies (like adding new packages), it’s necessary to **rebuild** the containers with:
```
docker compose up --build
```
**Tip:** Rebuilding the containers ensures that Docker applies all changes to dependencies or the Docker configuration itself. If you haven’t modified the Docker configuration, a rebuild isn’t necessary.

## Stop the project
To stop the containers just press `Ctrl + c`.
To down the container use:
```
docker compose down
```
If you want to remove the volumes use:
```
docker compose --volumes
```
 It might happen that you’ll get a warning about orphaned processes. To correct this use:
```
docker compose --remove-orphans
```

