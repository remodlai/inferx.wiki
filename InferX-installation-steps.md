
## Install InferX container runtime
   1. Download runtime package
```sh
      cd /opt
      curl -O https://inferx.net:8000/public/runtime/inferx.0.1.0.tgz
```    
   2. untar the package
     * tar zxvf inferx.0.1.0.tgz
## clone the InferX
   * git clone git@github.com:inferx-net/inferx.git
## run the inferx service with docker compose
   *  cd inferx
   *  make run  