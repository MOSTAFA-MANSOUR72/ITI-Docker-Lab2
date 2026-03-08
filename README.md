# ITI-Docker-Lab3

## Problem 1:

1- create networks & a simple flask app 
<img width="1363" height="237" alt="Screenshot from 2026-03-08 22-41-40" src="https://github.com/user-attachments/assets/2c6b94b7-0b85-4534-bf3e-4415b88433a6" />
2- create nginx container on net1
<img width="1363" height="48" alt="Screenshot from 2026-03-08 22-43-03" src="https://github.com/user-attachments/assets/3ef739de-b09e-4fa9-bba0-1a5f3147ae84" />
3- create the flask container
<img width="1363" height="70" alt="Screenshot from 2026-03-08 22-44-04" src="https://github.com/user-attachments/assets/93928a3f-baf9-4668-a265-f120a5f6549f" />
4- create maria db
<img width="1365" height="71" alt="Screenshot from 2026-03-08 22-45-03" src="https://github.com/user-attachments/assets/a3bccbe8-4575-4444-8238-e2c093f11e37" />
verify:
<img width="1365" height="167" alt="Screenshot from 2026-03-08 22-45-30" src="https://github.com/user-attachments/assets/fb9a7dc6-aeb7-4414-afc5-6900e9ef10d0" />
<img width="1365" height="679" alt="Screenshot from 2026-03-08 22-46-21" src="https://github.com/user-attachments/assets/bf4522b6-de44-4d7c-9d7a-ec8e1cd1c64f" />
<img width="1365" height="679" alt="Screenshot from 2026-03-08 22-46-36" src="https://github.com/user-attachments/assets/f5086da6-e69c-45bf-b530-02087b80c6ab" />


## problem 2:

1- create project folder structure:
<img width="1365" height="169" alt="image" src="https://github.com/user-attachments/assets/e5ce1e58-c8a8-422e-9c9c-7b14bd906a36" />

- docker-compose fil:
```
version: "3.9"

services:

  nginx:
    image: nginx:latest
    container_name: nginx_server
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - webnet
    depends_on:
      - mysql

  mysql:
    image: mysql:8
    container_name: mysql_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: mydb
      MYSQL_USER: user
      MYSQL_PASSWORD: userpass
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - webnet

volumes:
  mysql_data:

networks:
  webnet:
```

- Running:
  <img width="1365" height="169" alt="Screenshot from 2026-03-08 23-53-15" src="https://github.com/user-attachments/assets/c67726a7-7316-4dbb-9fd8-175247def6f8" />


## problem 3:

1- create flask project with provided yml and flask content
<img width="1365" height="164" alt="Screenshot from 2026-03-08 23-43-17" src="https://github.com/user-attachments/assets/53910d61-dac4-44c5-bd23-3fe0fede104a" />

2- running docker compose 
<img width="1365" height="615" alt="Screenshot from 2026-03-08 23-44-27" src="https://github.com/user-attachments/assets/db5f114d-7fdc-4d4a-8890-7e7eab5dfb7d" />
