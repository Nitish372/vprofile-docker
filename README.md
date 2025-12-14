# vProfile - Dockerized Microservices Setup

This repository contains a fully containerized version of the vProfile application.

## 🔧 Services Included
- **vprodb** → MySQL 8 (initialized using db_backup.sql)
- **vprocache01** → Memcached
- **vpromq01** → RabbitMQ (default user/pass: guest/guest)
- **vproapp** → Tomcat app server (WAR deployed from multi-stage build)
- **vproweb** → Nginx reverse proxy routing to vproapp

## 🚀 How to Run
docker compose build
docker compose up -d


## 🌐 Endpoints

App:
- **Frontend (Nginx):** http://localhost  
- **Backend App:** http://localhost:8080  
- **RabbitMQ UI:** http://localhost:15672  
- **Memcached:** port 11211  
- **MySQL:** port 3306  

## 📦 Docker Hub Images
- `nitishhh/vprofileapp`
- `nitishhh/vprofiledb`
- `nitishhh/vprofileweb`
