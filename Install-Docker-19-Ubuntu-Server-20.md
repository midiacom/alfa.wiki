1- Install Docker
```
sudo apt install docker.io
```

2 - Enable Docker in Startup 
```
sudo systemctl enable --now docker
```

3 - To run withou sudo
```
sudo usermod -aG docker SOMEUSERNAME`
```

4 - Enable Docker API as described in the home page of this project