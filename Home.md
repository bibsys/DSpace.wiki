[![Python 3.11](https://img.shields.io/badge/python->=3.11-blue.svg)](https://www.python.org/downloads/release/python-3116/)
# DSpace@UCLouvain

Here you'll find some information about the additions made to DSpace 7 by the Uclouvain:

1. [UCLouvain's contribution structure](https://github.com/bibsys/DSpace/wiki/UCLouvain's-contribution-structure)
2. [Authority additions](https://github.com/bibsys/DSpace/wiki/Authority-additions#authority-additions)
3. [Scripts](https://github.com/bibsys/DSpace/wiki/Scripts#scripts)
4. [DSpace Development environment setup](https://github.com/bibsys/DSpace/wiki/DSpace-Development-environment-setup)

## How to start
```bash
# Build image, tag it and deploy docker stack
cd [DSPACE_DIR]
docker build -f Dockerfile .
docker image tag [created_image_id] test/dspace-cris
docker compose -f docker-compose-back.yml up -d
# Setup DSpace database with sample data
./scripts/setup/setup.sh
```
Once the script is succeded, you could connect to the HAL browser interface using `http://localhost:8080`. User credentials are :
| role | login | password |
| :--- | ----- | -------- |
| admin | admin@dspace.com | admin |

## Requirements
* `jq` shell command
* python `>=3.11`
  - `requests` package