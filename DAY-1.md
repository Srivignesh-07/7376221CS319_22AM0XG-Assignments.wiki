## # Basic Docker commands

## Display system-wide information
```
docker info
```
![Screenshot 2024-08-13 094915](https://github.com/user-attachments/assets/22a0f0bb-eb82-4856-a91c-a31961d261c4)
---
## Docker version
```
docker version
```
![Screenshot 2024-08-13 095450](https://github.com/user-attachments/assets/b57669d1-31e3-4808-a275-0b2be2428420)
---
## Docker help
```
docker--help
```
![Screenshot 2024-08-13 095638](https://github.com/user-attachments/assets/dd93d403-827b-433a-a00e-7cfd618f1431)
---
## Docker login
```
docker login
```
![Screenshot 2024-08-13 095848](https://github.com/user-attachments/assets/8029173a-4663-4066-9aee-d1e073f25e2e)
---
## Docker image search
```
docker search <image name>
```
![Screenshot 2024-08-13 100029](https://github.com/user-attachments/assets/d04506f9-e5fc-414b-84a5-96fa9d80f5b6)
---
## Docker image pull
```
docker pull <image-name>
```
![Screenshot 2024-08-13 100326](https://github.com/user-attachments/assets/00582cf4-a516-43af-9774-ef5f5db31c11)
---
## Docker images
```
docker images
```
![Screenshot 2024-08-13 100659](https://github.com/user-attachments/assets/c57280c2-6791-4bfa-9e1b-5e9be00436a9)
---
## Docker run 
```
docker run -itd <image-name>
```
![Screenshot 2024-08-13 101138](https://github.com/user-attachments/assets/fccd201f-f45f-400d-9166-52dbe3ca26b3)
---
##Docker ps
```
docker ps
```
![Screenshot 2024-08-13 101319](https://github.com/user-attachments/assets/ae4898a9-d4bd-4858-af47-3af32dc75a6f)
---
## Docker stop
```
docker stop <Container-ID>
```
![Screenshot 2024-08-13 101512](https://github.com/user-attachments/assets/5e2ef1bf-98bd-4c47-8d3c-07b3491cb978)
---
## Docker restart
```
docker restart <Container-ID>
```
![Screenshot 2024-08-13 101702](https://github.com/user-attachments/assets/64238ac2-739a-4472-b8d4-72a32805d718)
---
## Docker logs
```
docker logs <Container-ID>
```
![Screenshot 2024-08-13 101926](https://github.com/user-attachments/assets/d4f3ee10-0a8c-40a0-ace6-eabd58525369)
---
Docker start
```
docker start <Container-ID>
```
![Screenshot 2024-08-13 102018](https://github.com/user-attachments/assets/b8527403-50f0-4dfb-b5d5-eac6a4c32217)
---
## Docker rm
```
docker rm <container-id>
```
![Screenshot 2024-08-13 102601](https://github.com/user-attachments/assets/a1d90b33-f4dc-4beb-92d6-d0469d1d588a)
---
## Docker run-itd
```
docker run -itd -p 7000:80 nginx
```
![Screenshot 2024-08-13 102800](https://github.com/user-attachments/assets/0e90ecdf-322f-4529-8db0-be12634862ed)

![Screenshot 2024-08-13 102907](https://github.com/user-attachments/assets/b5c26475-638b-4ec7-ab32-2b3a23210759)
---
## Docker inspect
```
docker inspect <image name>
```
![Screenshot 2024-08-13 103431](https://github.com/user-attachments/assets/4074707b-0461-466e-83e0-e0636c41bba4)
---
## Docker save
```
docker save -o <tar file name> <image name>
```
![Screenshot 2024-08-13 103750](https://github.com/user-attachments/assets/0c2f485d-c05c-4af4-974f-d4ee226184da)
---
## Docker load
```
docker load -i <Tar file name>
```
![Screenshot 2024-08-13 103911](https://github.com/user-attachments/assets/b4de832d-544f-4897-950a-d5c52e1a02ef)
---
## Docker execute
```
docker exec -it <Container-ID> /bin/bash
```
![Screenshot 2024-08-13 104335](https://github.com/user-attachments/assets/c7c45c84-e1ed-4240-a1c7-d937a4415650)
---
## Docker rename
```
docker rename <old_name> <new_name>
```
![Screenshot 2024-08-13 104615](https://github.com/user-attachments/assets/eca504cf-b77e-4584-98da-e1a694de9160)
---
## Docker history
```
docker history <image name>
```
![Screenshot 2024-08-13 104721](https://github.com/user-attachments/assets/e67a97f6-c921-4213-8cbb-c3470620ca54)
---
## Docker system prune
```
docker system prune
```
![Screenshot 2024-08-13 104812](https://github.com/user-attachments/assets/df94d704-6f10-4176-8013-7f4e181a96f3)
---
## Docker logout
```
docker logout
```
![Screenshot 2024-08-13 104908](https://github.com/user-attachments/assets/e3deffd1-d6e7-438c-ad2f-6d954af9407c)
---
```
docker push <image name>
```
![Screenshot 2024-08-13 113057](https://github.com/user-attachments/assets/1b68bc07-e2c2-4f88-9c01-abe6eabb65ef)
---

# Writing a Simple FastAPI code in Python And Creating a Docker image

![Screenshot 2024-08-13 112241](https://github.com/user-attachments/assets/fafaba3a-fbe2-400d-8255-9f426e30a8ac)
![Screenshot 2024-08-13 112225](https://github.com/user-attachments/assets/ae1b95d0-0f1e-47fe-99cc-3fa6aa4046fb)
![Screenshot 2024-08-13 112158](https://github.com/user-attachments/assets/75eba0c7-d949-4b03-aa15-f31a5a8aa085)
![Screenshot 2024-08-13 112214](https://github.com/user-attachments/assets/6c90b44a-70a2-4bd2-a65d-4629eb3048f6)
---
```
docker compose version
```
![Screenshot 2024-08-13 142927](https://github.com/user-attachments/assets/aedc367b-256c-4d2f-8007-220a75c1b1a7)
---
```
common commands
```
![Screenshot 2024-08-13 144527](https://github.com/user-attachments/assets/97ca65cb-7528-4801-aa69-40dc29c4902f)
---
```
Management commands
```
![Screenshot 2024-08-13 144619](https://github.com/user-attachments/assets/63a728c9-536c-4de8-89d7-7d62ee6d0b23)
---
```
commands
```
![Screenshot 2024-08-13 144713](https://github.com/user-attachments/assets/353f64ec-7d6a-4b09-bdac-bc0aecda57f8)
---
```
docker compose up
```
![Screenshot 2024-08-13 151323](https://github.com/user-attachments/assets/11ecf1fd-f006-4ee5-8e12-d306549ce944)
---
```