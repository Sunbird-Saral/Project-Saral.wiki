## [Backend Devops](https://github.com/Sunbird-Saral/Project-Saral/blob/v1-develop/v1.0/backend/README.md) ##

## Sample Docker stack file for deployment

```
version: '3.7'
services:
  saral-backend:
    image: ${organisation}/${image}:${tag}
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
    environment:
      PROFILE: dev
      PORT: 3005
      MONGODB_URL: mongodb://saral-mongodbhost-xxx:27017/saralv1db
      JWT_SECRET: SARALDATA_NODE
    ports:
    - "3005:3005"

    networks:
      - app

networks:
  app:
    driver: overlay
    external: true
```