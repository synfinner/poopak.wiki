# Setup

Setting up Poopak with Docker is relatively easy. Building on Docker 19.03.8 and Docker Compose 1.25.0 passed and did not cause any issues.

## Install/Run

### Clone the repo

Once you have installed Docker and Docker Compose, simply clone the repo: 

```
git clone https://github.com/synfinner/poopak
```

### Deploy

`cd` into the cloned repo and use Docker Compose to deploy Poopak:

```
docker-compose up
```

Optionally, you may want to run Poopak as daemon. This can be done via: 

```
docker-compose up -d
```