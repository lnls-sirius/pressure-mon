# CONS - Barchart WEB OPIs
### Create React App
This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Dependencies
https://github.com/JeffersonLab/epics2web

## Build
Prefer using docker to build. Tested with:
```
...
    image: node:13.10.1-stretch
...
```

## Development server 

You can start a development server from a container with the following command:

```
docker compose -f docker-compose.dev.yml up --build
```

The development server will be available at http://localhost:3000. The server will automatically reload if you make changes to the code.