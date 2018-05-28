Welcome to the apacheds wiki!

## Installation 

1. 下載 image

	```sh
	docker pull hub.softleader.com.tw/apacheds
	```

1. 決定 & 建立 *<installation_directory>* 並 cd 到開目錄, 如 `/ldap-server`

	```sh
	$ mkdir -p /ldap-server && cd /ldap-server
	```

1. Copy `docker-compose.yml`

	```sh
	$ docker run --rm -v "$(pwd)":/data hub.softleader.com.tw/apacheds \
		cp /docker-compose.yml /data
	```

1. 啟動
	```sh
	$ docker-compose up -d
	```

