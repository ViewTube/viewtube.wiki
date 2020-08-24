The recommended installation method is Docker. Updating will be less of a hassle.

# General

## Generating VAPID keys


# Docker
For self-hosting with docker, the following three docker images are required.
1. The frontend: `mauriceo/viewtube`
2. The api: `mauriceo/viewtube-api`
3. The database: `mongodb`

Note: There is a [full docker-compose example](#full-example) at the bottom of the page.

The api should be accessible from a different url than the frontend.
For example: [viewtube.io](https://viewtube.io) for the frontend, [api.viewtube.io](https://api.viewtube.io) for the api.

## The frontend
Image: `mauriceo/viewtube`  
Default port: 8066

### Parameters
- VIEWTUBE_API_URL: Your url of the api
- VIEWTUBE_VAPID: Your VAPID public key (See: [Generating VAPID keys](#generating-vapid-keys))

### Docker-compose example
```yml
version: "3"

services:
  viewtube-web:
    container_name: viewtube-web
    restart: unless-stopped
    image: mauriceo/viewtube:latest
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./data:/data
    networks:
      - web
    environment:
      - VIEWTUBE_API_URL=https://api.viewtube.io/
      - VIEWTUBE_VAPID=<YOUR_VAPID_KEY>
    ports:
      - 8066:8066
```

## Full example