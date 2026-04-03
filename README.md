# Stream Bingo

## Presentaiton

This app is a website that create bingo grids tieded to a twitch stream.

It consist of a node backend (using nestjs) and an angular frontend. The communication is mainly done using websocket

## How to run

backend : `yarn dev`
Frontend : `yarn run`

You can also build a compiled version for front and back with `yarn build`

## Configuration

For the backend you need to provide a configuration file in `<backend_path>/config/` with the following entires:

```yaml
hostname: <host.name>
base_url: https://<host.name>

discord:
  client_id: ''
  client_secret: 
  target_uri: 'https://<host.name>/auth/redirect/discord'
google:
  client_id: ''
  client_secret: ''
  target_uri: 'https://<host.name>/auth/redirect/google'

db:
  type: postgres
  host: <host>
  port: <port>
  username: <username>
  password: '<password>'
  database: <database>

cors:
  origin: <host.name>

cookie:
  secret: '<cookie secret>'
```
