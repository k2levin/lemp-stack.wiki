startup bash script in **~/.bashrc**

```Bash
alias docker-local-up='cd /c/Docker/path && docker stack deploy -c docker-compose.yml local';
alias docker-local-down='cd /c/Docker/path && docker stack rm local';
alias ssh-local-php='winpty docker exec -it $(docker ps -f name=php -q) bash';
alias ssh-local-db='winpty docker exec -it $(docker ps -f name=db -q) sh';
alias ssh-local-npm='winpty docker exec -it $(docker ps -f name=npm -q) bash';
```
