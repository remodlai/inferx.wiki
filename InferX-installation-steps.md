
## Install InferX container runtime
   1. Download/untar runtime package
```sh
cd /opt
curl -O https://inferx.net:8000/public/runtime/inferx.0.1.0.tgz
tar zxvf inferx.0.1.0.tgz
```    
   2. create or update the docker configuration: /etc/docker/daemon.json as [example](https://github.com/inferx-net/inferx/blob/main/doc/daemon.json). please add the section:

```
        "inferx": {
            "path": "/opt/inferx/bin/inferx"
        }
```        
   3. Restart docker service

```sh
sudo systemctl restart docker
sudo systemctl restart docker.service
docker run --rm --runtime=quark hello-world
```

## clone the InferX
   * git clone git@github.com:inferx-net/inferx.git
## run the inferx service with docker compose
   *  cd inferx
   *  make run  