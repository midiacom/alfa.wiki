You can run VMS and SRC in many edge nodes. To enble the edge node to join the warm you need to

1. Install docker in the edge node

2. The Docker API in the new edge node must be enabled

3. In the edge node swarm manager run
`docker swarm join-token worker` it will show a command line that must be runned inside the new edge node

4. In host machine run 
```
docker node ls
```

5. Get the id and in the web api create the new edge node

6. Open the port 2375 in the new node. If ubuntu you can run 
```
sudo ufw allow 2222
```