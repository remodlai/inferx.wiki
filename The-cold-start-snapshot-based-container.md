The cold start Time To First Token of a snapshot based container includes following parts:
1. Container startup: Normal container start up such as container file system preparation,container network registration.
2. Snapshot metadata loading: Loading snapshot metadata such as how many GPUs needed, GPU memory size 
3. Data loading: initialize GPU and load GPU data, pinned data and pageable data.
4. First request TTFT: process first request's TTFT. The first request TTFT after cold start latenccy will be higher than following requests.

The serving container has following states:
1. 
![state](https://github.com/user-attachments/assets/a205b7a9-e131-4101-9b0b-c83d39360c1e)
