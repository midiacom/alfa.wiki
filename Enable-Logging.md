By default the log of **mongo** **mosquito** and **nginx** are disabled.

To enable the log you need to edit the docker-compose.yml file at root directory.

In each container you want to enable log remove the line

```
    logging:
      driver: none    
```