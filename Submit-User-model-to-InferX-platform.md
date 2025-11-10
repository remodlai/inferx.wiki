After deploying the InferX platform following the [deployment guide](https://github.com/inferx-net/inferx/wiki/InferX-platform-v0.1.5-beta10-deployment), you can submit user models to the platform.

## Create API Key

1. In the InferX dashbord, click "Apikey" and input username and password created in Keycloak. If deployment is based on Keycloak database image, the default username is "testuser1" and password is "test".
2. In the Apikey page, input apikey name under textbox under "Add Apikey" and then click button "Add Apikey name".
3. Then the new API Key will generated for the user



## Set API Key
1. Open local file path of https://github.com/inferx-net/inferx/blob/main/config/models.txt
2. Edit IFERX_APIKEY with the generated apikey such as "97146956-2fd9-4b7e-8308-835d81dff85e"
3. Open a bash terminal and copy and paste 

```sh
export KEYCLOAK_URL="http://localhost:1260/authn"
export INFX_GATEWAY_URL="http://localhost:4000"
export IFERX_APIKEY="d485cf31-c313-426f-a3a8-116a7fa97d44"
```
### Go to curent repo config folder

```sh
cd inferx/config
```

### Create tenant: Copy and paste
```sh
/opt/inferx/bin/ixctl create public.json
```
### Create namespace: Copy and paste
```sh
/opt/inferx/bin/ixctl create TinyLlama_namespace.json
```

### Download model from Hugging Face
In the example, `TinyLlama/TinyLlama-1.1B-Chat-v1.0` is downloaded to the default cache folder `/opt/inferx/cache`. After download, there should be a folder structure like `/opt/inferx/cache/hub/models--TinyLlama--TinyLlama-1.1B-Chat-v1.0`.

### Update TinyLlama-1.1B-Chat-v1.0.json (if needed)
The default configuration mounts `/opt/inferx/cache` as the HuggingFace cache directory. If you've stored your models elsewhere, update the `mounts` => `hostpath` field in the JSON configuration to point to your models folder.

### Submit the model 
```sh
/opt/inferx/bin/ixctl create TinyLlama-1.1B-Chat-v1.0.json
```
### Snapshotting
When submission is complete, InferX will start snapshotting. You can monitor the new pod being created at the Pods page (`http://[inferxhost]:81/listpod`).

### Snapshot ready
After the snapshot is complete, the new model will appear on the Models page (`http://[inferxhost]:81/listfunc`) and be ready to serve inference requests.