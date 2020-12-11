# Docker Installation

## Docker Images
kuunika/terminology-service-client 

[Terminology Service Front End](https://hub.docker.com/r/kuunika/terminology-service-client)

kuunika/terminology-service

[Terminology Service Backend](https://hub.docker.com/r/kuunika/terminology-service)



## Environment Variables
```bash
OCL_API_KEY=Token 309cfade009ec48fe585f3336309d009986ec74d
OCL_API=https://api.openconceptlab.org/
OCL_CATEGORIES_API_URL=orgs/mw-terminology-service/sources/mw-terminology-service-categories/
```

## Creating Docker Container
```bash
#Backend
docker run -d -p 3001:3001 --env-file path/to/env kuunika/terminology-service:latest 
#Frontend
docker run -d -p 80:80 kuunika/terminology-service-client:latest
```