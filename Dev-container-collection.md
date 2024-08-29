## For Development
[devcontainer.json](https://github.com/user-attachments/files/15881023/devcontainer.json)
For `docker-compose.txt` the extension has to be changed to `yml`. (Upload file type rules of github in this wiki)
[docker-compose.txt](https://github.com/user-attachments/files/15881032/docker-compose.txt)

Update all container at once 
```
docker images | awk '(NR>1) && ($2!~/none/) {print $1":"$2}' | grep ikarusproject/* | xargs -L1 docker pull
```
After that run
```
docker system prune
```

