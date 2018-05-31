Welcome to the apacheds wiki!

## Installation 

1. 下載 image

	```sh
	docker pull hub.softleader.com.tw/apacheds
	```

1. 決定 & 建立 *<installation_directory>*, 確認需給予寫入權限後 cd 到該目錄, 如 `/ldap-server`

	```sh
	$ mkdir -p /ldap-server && chmod a+w /ldap-server && cd /ldap-server
	```

	> *<installation_directory>* 也是用來儲存 apacheds 資料的目錄

### Docker Compose

1. Copy `docker-compose.yml`

	```sh
	$ docker run -it --rm -v "$(pwd)":/data hub.softleader.com.tw/apacheds cp /docker-compose.yml /data
	```

1. 啟動
	```sh
	$ docker-compose up -d
	```

### Helm Chart

1. Copy `softleader-apacheds`

	```sh
	$ docker run -it --rm -v "$(pwd)":/data hub.softleader.com.tw/apacheds cp -r /softleader-apacheds /data
	```
1. 部署:

`./softleader-apacheds` 就是 chart 檔案, 裡面已經有一個包好的 `softleader-apacheds-1.0.0.tgz` 可以直接部署到 Kubernetes 上, 或是 copy `./softleader-apacheds/templates` 下的設定整合到你自己的 chart 中

## More

1. 看 docker 啟動 log

```sh
docker logs -f $(docker ps | grep apacheds | awk '{print $1}')
```