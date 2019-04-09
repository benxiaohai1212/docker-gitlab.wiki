Welcome to the docker-gitlab wiki!

docker-compose 执行备份：
```
docker-compose run --rm gitlab app:rake gitlab:backup:create
```
docker-compose 恢复备份：
```
docker-compose run --rm gitlab app:rake gitlab:backup:restore # List available backups
docker-compose run --rm gitlab app:rake gitlab:backup:restore BACKUP=1417624827 # Choose to restore from 1417624827
```