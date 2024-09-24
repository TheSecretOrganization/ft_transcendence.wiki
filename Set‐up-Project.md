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
Install your venv:
 ```
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r django/conf/requirements.txt
```
If `python3` doesn't work, try with `python`.

## Start the project
```
docker compose up
```
For developpement start with the watch flag:
```
docker compose up -w
```
To rebuild the containers use:
```
docker compose up --build
```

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
It migth happens that you'll get a warning about oprhans process, if so use:
```
docker compose --remove-orphans
```

