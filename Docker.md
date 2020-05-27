## Format 

```console
docker ps --format '{{.Names}} container is using {{.Image}} image'

docker ps --format 'table {{.Names}}\\t{{.Image}}\\t{{.RunningFor}} ago\\t{{.Status}}\\t{{.Command}}'

docker ps -q | xargs docker inspect --format '{{ .Id }} - {{ .Name }} - {{ .NetworkSettings.IPAddress }}'

docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'

docker ps --all --format "table {{.ID}}\t{{.Names}}\t{{.CreatedAt}}\t{{.Status}}\t{{.RunningFor}}"
```
```console
docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.CreatedAt}}\t{{.Ports}}" | (read -r; printf "%s\n" "$REPLY"; sort -k 3 -r)

## 
docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.CreatedAt}}\t{{.Ports}}" | (read -r; printf "%s\n" "$REPLY"; sort -k 2)

```

https://examples.javacodegeeks.com/devops/docker/docker-list-containers-examples-docker-ps/  

Placeholder	Meaning  
.Command	Print command used to start the container  
.CreatedAt	Print the time when the container was created  
.ID	Print Container ID  
.Image	Print Image ID  
.Label	Print value of a specific label assigned to this container  
.Labels	Print all labels assigned to container  
.Mounts	Print names of all volumes mounted within this container  
.Names	Print container names  
.Ports	Print all exposed ports  
.RunningFor	Print the time elapsed since the container was started  
.Size	Print container disk size  
.Status	Print current container status  


## Delete all images

```console
docker rmi $(docker images -a -q)
```


