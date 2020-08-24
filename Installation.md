The recommended installation method is Docker. Updating will be less of a hassle.

# General

## Generating VAPID keys
VAPID keys are necessary to send push notifications.
You can use a tool like [Vapid key generator](https://tools.reactpwa.com/vapid)

Or you can clone the repo, install the dependencies and run:  
`./node_modules/.bin/web-push generate-vapid-keys`

## Youtube Cookies
Youtube rate-limits IPs pretty quickly. You can provide your own cookies to circumvent this issue.

### Get your Youtube cookie
- navigate to Youtube in a web browser
- open up dev tools (opt+cmd+j on mac)
- go to the network tab
- click on a request on the left
- scroll down to "Request Headers"
- find the "cookie" header and copy its entire contents

### Get your Youtube identifier
You can find this by going to a video's watch page, viewing the source,
and searching for "ID_TOKEN"

# Docker
For self-hosting with docker, the following three docker images are required.
1. The frontend: `mauriceo/viewtube`
2. The API: `mauriceo/viewtube-api`
3. The database: `mongodb`

The API should be accessible from a different url than the frontend.
For example: [viewtube.io](https://viewtube.io) for the frontend, [api.viewtube.io](https://api.viewtube.io) for the api.

## Frontend
Image: `mauriceo/viewtube`  
Default port: 8066

### Environment variables
| Variable | Explanation |
| --- | --- |
| VIEWTUBE_API_URL | Your url of the api |
| VIEWTUBE_VAPID | Your VAPID public key (See: [Generating VAPID keys](#generating-vapid-keys)) |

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
      - ./data:/data
    networks:
      - web
    environment:
      - VIEWTUBE_API_URL=https://api.viewtube.io/
      - VIEWTUBE_VAPID=<YOUR_PUBLIC_VAPID_KEY>
    ports:
      - 8066:8066
```

## API & DB
Images: 
- `mauriceo/viewtube-api`
- `mongo`

Default port: 3030

### Environment variables
| Variable | Explanation |
| --- | --- |
| VIEWTUBE_DATABASE_HOST | The hostname + port of the database (in this case: viewtube-mongodb:27017) |
| VIEWTUBE_JWT_SECRET | Your secret key for the access tokens (for example a guid) |
| VIEWTUBE_JWT_EXPIRATION_TIME | The time it takes for the access token to expire in seconds |
| VIEWTUBE_CURRENT_DOMAIN | The base domain which ViewTube is running on (for example viewtube.io) |
| VIEWTUBE_ALLOWED_DOMAINS | Domains the API is accessible from |
| VIEWTUBE_DATA_DIRECTORY | The data directory, preferably a docker volume |
| VIEWTUBE_PUBLIC_VAPID | Your VAPID public key, must be the same as in the frontend (See: [Generating VAPID keys](#generating-vapid-keys)) |
| VIEWTUBE_PRIVATE_VAPID | Your VAPID private key |
| VIEWTUBE_YOUTUBE_COOKIE | Your Youtube cookie (optional, see: [Youtube cookies](#youtube-cookies)) |
| VIEWTUBE_YOUTUBE_IDENTIFIER | Your Youtube identifier (optional) |

### Docker-compose example
```yml
version: "3"

services:
  viewtube-api:
    container_name: viewtube-api
    restart: unless-stopped
    image: mauriceo/viewtube-api:latest
    links:
      - viewtube-mongodb
    depends_on:
      - viewtube-mongodb
    volumes:
      - /etc/localtime:/etc/localtime:ro # Your server time has to be correct, for the access token generation to work
      - ./data:/data
    ports:
      - 3030:3030
    environment:
      - VIEWTUBE_DATABASE_HOST=viewtube-mongodb:27017
      - VIEWTUBE_JWT_SECRET=<YOUR_SECRET_KEY>
      - VIEWTUBE_JWT_EXPIRATION_TIME=43200
      - VIEWTUBE_CURRENT_DOMAIN=viewtube.io
      - VIEWTUBE_ALLOWED_DOMAINS=http://viewtube.io,http://viewtube.eu,https://viewtube.io,https://viewtube.eu
      - VIEWTUBE_DATA_DIRECTORY=/data
      - VIEWTUBE_PUBLIC_VAPID=<YOUR_PUBLIC_VAPID_KEY>
      - VIEWTUBE_PRIVATE_VAPID=<YOUR_PRIVATE_VAPID_KEY>
      - VIEWTUBE_YOUTUBE_COOKIE=
      - VIEWTUBE_YOUTUBE_IDENTIFIER=

  viewtube-mongodb:
    container_name: viewtube-mongodb
    restart: unless-stopped
    volumes:
      - ./data/db:/data/db
    image: mongo
```