If you are running ALFA inside a Raspberry you will need to install docker-compose using the alternative pip install method.

Before proceed install libffi-dev as a dependency 

```
sudo pip install docker-compose
```

after install the docker-compose using pip

```
sudo pip install docker-compose
```

# MongoDB

In docker-compose.yml file you will need to change the image of MongoDB. Instead of 

```
image: mongo
```

use 

```
image: andresvidal/rpi3-mongodb3
```