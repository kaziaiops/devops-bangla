# Docker for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi ami lekhchi ekdom shohoj bhashay, jeno tumi ekbar porlei bujhte paro. Kono kothin shobdo thakle, ami shathe shathei bujhiye debo.

Tumi age Linux ar Python shikhecho. Bhalo. Ekhon amra Docker shikhbo. Docker ekta khub dorkari jinish DevOps kaj e.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Docker jinish ta ki

### Ekta shohoj golpo

Dhoro tumi tomar bondhu ke ekta tiffin box dile, jar bhitore bhat, tarkari, shob already ready kora ache. Tomar bondhu shudhu box ta khulbe, ar khete parbe. Take alada kore chal, tel, moshla kichu jogar korte hobe na.

Docker thik ei tiffin box er moto kaj kore, kintu khabar er bodole software er jonno.

### Asholei ki hoy

Ekta software chalate onek jinish lage — jemon nirdishto version er Python, kichu library, kichu shetting. Ei shob jinish alada alada computer e alada rokom thakte pare. Tai ekta software ekjaygay thik chole, arek jaygay cholena.

Docker ei shob jinish (software + shob dorkari jinish) ke ekta "box" e bhore fele. Ei box er naam Container. Ei container jekono computer e niye gele, thik ekii bhabe cholbe. Karon box er bhitore shob already ache.

### Docker keno shekha uchit

Tumi jokhon DevOps job korba, tokhon tumi company-r software ke ei "box" e bhorbe, jate seta jekono jaygay — tomar computer, bondhur computer, cloud server — shob jaygay thik ekii rokom cholte pare.

### Ei chapter e mone rakhar kotha

Docker ekta software ke tar dorkari shob jinish shoho ekta "box" (container) e bhore rakhe. Ei box jekono computer e niye gele thik ekii bhabe cholbe.

### Interview e ki jigges kore

"Docker ki?" Uttor: Docker ekta tool jeta software ke tar dorkari shob jinish shoho ekta container e bhore rakhe, jate seta jekono computer e thik ekii bhabe cholte pare.

## Chapter 2: Container ar Virtual Machine — pethok

### Ekta shohoj golpo

Dhoro ekta boro bari ache. Ei barir bhitore tumi duivabe alada alada ghor banate paro.

Prothom upay — protita ghor er jonno alada ekta chhoto bari banano, jar nijer chhad, nijer rannaghor, nijer shob kichu ache. Eta onek shomoy lagbe banate, ar onek jayga o lagbe.

Dwitiyo upay — ekta boro barir bhitore shudhu deyal diye ghor bhag kora. Protita ghor er nijer jinish thakbe, kintu chhad ekta i, foundation ekta i.

Prothom upay ta holo Virtual Machine (VM). Dwitiyo upay ta holo Container.

### Ashol kotha

VM protita bar tar nijer ekta shompurno operating system banay. Eta shoktishali, kintu boro (onek GB jayga nay), ar chalu hote shomoy lage (minute).

Container ekta computer er operating system i share kore, shudhu upore alada alada box banay. Eta choto (kom jayga nay), ar khub druto chalu hoy (second e).

### Chobi ta mone rakho

### VM — protita nijer alada OS

### Container — shobar jonno ekta i OS, upore alada box

### Kokhon kon ta lagbe

Container beshirbhag DevOps kaj e lage, karon eta druto ar halka.

VM lage jokhon kono karone shompurno alada OS dorkar hoy.

### Ei chapter e mone rakhar kotha

VM protita alada nijer OS banay, tai bhari ar dhire. Container ekta OS share kore, tai halka ar druto. Docker container niye kaj kore, tai halka ar druto.

### Interview e ki jigges kore

"Container ar VM er modhye pethok ki?" Uttor: VM protita alada nijer OS chalay, tai bhari. Container computer er OS share kore, tai onek halka ar druto shuru hoy.

## Chapter 3: Docker install kora

### Install korar command

Linux e Docker install korte ei duita line likho:

```
sudo apt update
sudo apt install docker.io -y
```

### Install hoyeche kina check kora

```
docker --version
```

Eta likhle Docker er version dekhabe, jodi thik moto install hoye thake.

### Docker chalu ache kina dekha

```
sudo systemctl status docker
```

Chalu na thakle:

```
sudo systemctl start docker
```

sudo chara Docker chalanor upay

Ekhon protibar docker likhle age sudo dite hocche. Eta biroktikor. Ei ekta command diye eta thik kore felo:

```
sudo usermod -aG docker $USER
```

Ei command dewar por, computer theke log out kore abar log in koro. Tarpor sudo chara i Docker chalate parba.

### Prothom test

```
docker run hello-world
```

Eta ekta choto test chalabe. Jodi "Hello from Docker!" lekha ashe, tahole shob thik moto install hoyeche.

### Ei chapter e mone rakhar kotha

sudo apt install docker.io diye install koro. docker run hello-world diye test koro, thik moto cholche kina dekhar jonno.

### Interview e ki jigges kore

"Kibhabe bujhba Docker thik moto install hoyeche?" Uttor: docker run hello-world command diye — eta ekta test message dekhale bujhbo shob thik ache.

## Chapter 4: Image ar Container

### Ekta shohoj golpo

Dhoro tomar kache ekta cake banor recipe ache — kagoje lekha, ki ki lagbe, kibhabe banate hobe. Ei recipe ta nijei kono cake na. Kintu ei recipe theke tumi jotobar iccha cake banate paro.

Docker e — Recipe ta holo Image. Ashol cake ta holo Container.

### Mane ki

Image — ekta "template", jate lekha thake software chalanor jonno ki ki lagbe.

Container — Image theke ashole chalu kora ekta jinish. Ekta image theke tumi onek container banate paro, thik jemon ekta recipe theke onek cake banano jay.

### Shob image dekha

```
docker images
```

### Shob cholonto container dekha

```
docker ps
```

### Shob container dekha, bondho gulo shoho

```
docker ps -a
```

### Notun container chalano

```
docker run ubuntu
```

Eta "ubuntu" image theke ekta notun container chalu korbe. Jodi image ta tomar computer e na thake, Docker nijei internet theke niye ashbe.

### Container er bhitore dhoka

```
docker run -it ubuntu bash
```

Ei command diye tumi container er bhitore dhukte parba, thik jemon tumi ekta ghore dhuko. Ber hote:

```
exit
```

### Container bondho ar chalu kora

Bondho korte:

```
docker stop mycontainer
```

Abar chalu korte:

```
docker start mycontainer
```

Muche felte:

```
docker rm mycontainer
```

### Ekta guruttopurno kotha

Container bondho hole, tar bhitore ja notun likhe chhile, shei shob shadharonoto hariye jay. Porer chapter e amra dekhbo eta kibhabe bachano jay.

### Ei chapter e mone rakhar kotha

Image holo template, Container holo image theke chalu kora ashol jinish. docker images diye image dekho, docker ps diye container dekho, docker run diye notun container chalao.

### Interview e ki jigges kore

"Image ar Container er modhye pethok ki?" Uttor: Image holo ekta template, jeta shudhu bhitore pore thake. Container holo shei template theke chalu kora ekta ashol, cholonto jinish. Ekta image theke onek container banano jay.

## Chapter 5: Dockerfile — nijer image banano

### Ekta shohoj golpo

Etokkhon amra onner banano image (ubuntu, hello-world) babohar korlam. Ekhon amra shikhbo nijer software er jonno nijer image kibhabe banabo.

Dockerfile — eta ekta chhoto text file, jate dhap dhap kore lekha thake image ta kibhabe banate hobe.

### Ekta shohoj example

```
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

### Protita line ki mane

`FROM python:3.12-slim` — ei line ta bole "Python already lagano ekta image diye shuru koro".

`WORKDIR /app` — container er bhitore /app naam ekta ghor banao, ar shekhane thako.

`COPY . .` — tomar computer er file gulo container er bhitore niye jao.

`RUN pip install -r requirements.txt` — dorkari jinish install koro.

`CMD ["python", "app.py"]` — container chalu hole ei command ta chalao.

### Duita shobder pethok — RUN ar CMD

```
RUN — image banar shomoy ekbar chole. Jemon software install kora.
```

`CMD` — container chalu howar shomoy chole, protibar. Eta application shuru korar command.

### Image banano

```
docker build -t myapp:1.0 .
```

Ei command diye Dockerfile theke image banano hoy. myapp:1.0 mane image tar naam.

### Image theke container chalano

```
docker run myapp:1.0
```

`.dockerignore` — kichu file bad deoa

Kokhono kokhono tumi chao na kichu file image er bhitore jak, jemon .git folder. Ei jonno ekta .dockerignore file banao:

__pycache__ .git

Ei jinish gulo ekhon ar image er bhitore jabe na.

### Ei chapter e mone rakhar kotha

Dockerfile e lekha thake image ta kibhabe banate hobe. FROM diye kon base babohar korba, COPY diye file niye jao, RUN diye install koro, CMD diye chalanor command dao. docker build -t naam . diye image banao.

### Interview e ki jigges kore

"RUN ar CMD er modhye pethok ki?" Uttor: RUN image banar shomoy ekbar chole, jemon install kora. CMD container chalu howar shomoy protibar chole, eta application shuru korar command.

## Chapter 6: Port — bhitorer jinish baire dekhano

### Ekta shohoj golpo

Container ekta bondho ghorer moto. Bhitore ki cholche, seta baire theke shadharonoto dekha jay na. Jodi tomar container er bhitore ekta website cholche, tumi browser e sheta dekhte parba na, jotokkhon na ekta "dorja" khulo.

Ei "dorja khola" kei bole Port mapping.

### Command ta

```
docker run -p 8080:80 nginx
```

Ei -p 8080:80 mane — "tomar computer er 8080 number ke, container er 80 number er shathe jog koro".

Ekhon browser e localhost:8080 likhle, container er bhitorer website ta dekhte parba.

### Mone rakhar shohoj upay

-p ei_shongkha:oi_shongkha

Bam pashe — tomar computer er number Dan pashe — container er bhitorer number

### Ekbar aro ekta example

```
docker run -p 3000:3000 myapp
```

Ekhon tomar computer er 3000 number diye, container er bhitorer application ta dekha jabe.

### Ei chapter e mone rakhar kotha

Port mapping diye container er bhitorer software ke baire theke dekha jay. -p tomar_number:containerer_number ei format e likhte hoy.

### Interview e ki jigges kore

"Port mapping ki, ar keno lage?" Uttor: Container ekta bondho jinish, bhitorer software shadharonoto baire theke dekha jay na. Port mapping (-p flag) diye ekta "dorja" khola hoy, jate baire theke container er bhitorer software dekha jay.

## Chapter 7: Volume — data ke bachano

### Shomossa ta ki

Ager chapter e bolechi, container bondho hole, bhitorer notun data hariye jay. Eta ekta boro shomossa, jemon dhoro tumi ekta database container chalale, ar sheta bondho hoye gele shob data hariye gelo.

### Shomadhan — Volume

Volume ekta upay jate data ke container er baire rakha jay. Tahole container bondho hole o data thake.

### Command ta

```
docker run -v /home/user/mydata:/app/data myapp
```

Ei -v /home/user/mydata:/app/data mane — "tomar computer er ei jaygar shathe, container er bhitorer ei jaygata jog koro".

Ekhon container application ja likhbe /app/data e, seta ashole tomar computer er /home/user/mydata te shove hobe.

### Shohoj upay — Named Volume

Tumi nijer computer er path na diye, Docker ke nijer moto rakhte dite paro:

```
docker volume create mydata
docker run -v mydata:/app/data myapp
```

### Volume gulo dekha

```
docker volume ls
```

### Keno database e volume onek dorkari

Database e onek dorkari tottho thake. Volume na thakle, container restart hole shob data hariye jabe. Tai database container chalale, volume babohar kora prai baddhotamulok.

### Ei chapter e mone rakhar kotha

Volume diye data ke container er baire rakha hoy, jate container bondho hole o data na hariye jay. -v flag diye eta kora hoy. Database e volume shobshomoy babohar kora uchit.

### Interview e ki jigges kore

"Container bondho hole data kibhabe bachaba?" Uttor: Volume babohar kore. Volume data ke container er baire rakhe, tai container bondho ba muche gele o data thake.

## Chapter 8: Environment Variable — shetting dewa

### Shomossa ta ki

Onek shomoy software ke kichu shetting dorkar hoy, jemon database password. Kintu ei password ta shorashori code er bhitore lekha uchit na, karon eta khub bipojjonok — jodi code ta GitHub e chole jay, shobai password dekhte pabe.

### Shomadhan — Environment Variable

Environment Variable holo ekta upay, software ke shetting dewar, code er bhitore na likhe.

### Command ta

```
docker run -e DATABASE_URL=mydb.com -e DEBUG=false myapp
```

-e diye ekta shetting dewa hoy. Software ei shetting ta pore babohar korte pare.

### Onek shetting hole — .env file

Onek -e likhle command onek lomba hoye jay. Tar bodole ekta chhoto file e shob shetting rakha jay:

```
.env file e:
DATABASE_URL=mydb.com
DEBUG=false
```

```
Tarpor:
```

```
docker run --env-file .env myapp
```

### Ekta boro shabdhanbani

.env file ta kokhono GitHub e push korba na. Eta te secret password thake.

### Ei chapter e mone rakhar kotha

Environment Variable diye software ke shetting dewa hoy, code er bhitore na likhe. -e flag ba .env file diye eta kora hoy. Eta password rakhar nirapod upay.

### Interview e ki jigges kore

"Password ke nirapode kibhabe rakhba Docker e?" Uttor: Environment Variable babohar kore, code er bhitore hardcode na kore.

## Chapter 9: Duita container ke kotha bolano

### Shomossa ta ki

Dhoro tomar duita container ache — ekta website, ekta database. Duita ke eke opporer shathe kotha bolte hobe. Kibhabe?

### Shomadhan — Docker Network

### Ekta network banao

```
docker network create mynetwork
```

### Container ke shei network e jog koro

```
docker run --name myapp --network mynetwork myapp-image
docker run --name mydb --network mynetwork postgres
```

### Ekhon ki hoy

Ekhon myapp container theke mydb ke IP number diye na, shudhu "mydb" naam diye khuje pawa jabe. Docker nijei bujhe felbe kon container ta.

### Keno eta bhalo

IP number mone rakha kothin, ar IP number change o hote pare. Naam diye khoja onek shohoj ar nirbhorjoggo.

### Ei chapter e mone rakhar kotha

Docker Network diye duita container eke opporer shathe kotha bolte pare. Container ke naam diye khoja jay, IP number lage na.

### Interview e ki jigges kore

"Duita container kibhabe eke oporer shathe kotha bole?" Uttor: Duita container ke ekta common network e rakhle, tara eke oporke naam diye khuje pay, IP number lage na.

## Chapter 10: Docker Compose — shob ekshathe

### Shomossa ta ki

Ekta real application e onek container lage — website, database, hoyto aro kichu. Protita alada alada docker run command diye chalano onek jhamela.

### Shomadhan — Docker Compose

Docker Compose diye tumi ekta file e shob container er kotha likhe rakho, ar ekta command diye shob chalao.

docker-compose.yml file

version: "3.8" services: web: build: . ports: - "8080:80" db: image: postgres environment: - POSTGRES_PASSWORD=mypass

### Ei file ta ki bole

services — koyekta container er naam ar shetting.

web — eta amader nijer Dockerfile theke banano hobe, port 8080:80 khola thakbe.

db — eta postgres image babohar korbe, password shet kora thakbe.

### Chalano

```
docker-compose up
```

### Bondho kora

```
docker-compose down
```

### Background e chalano

```
docker-compose up -d
```

### Keno eta eto kaje lage

Ekta command diye puro application (website + database, shob) chalu, ekta command diye shob bondho. Notun team member ke shudhu bolte hobe docker-compose up, ar shob nijei chole jabe.

### Ei chapter e mone rakhar kotha

Docker Compose diye onek container ekta file e likhe, ekta command diye chalano jay. docker-compose up diye shuru, docker-compose down diye bondho.

### Interview e ki jigges kore

"Docker Compose ki?" Uttor: Docker Compose diye onek container ekta file e (docker-compose.yml) likha hoy, ar ekta command diye shob ekshathe chalano jay.

## Chapter 11: Image ke choto rakha

### Keno choto image bhalo

Boro image (jemon 1 GB) download hote, upload hote shomoy neya lage. Choto image (jemon 100 MB) druto ar bhalo.

### Upay 1 — Slim/Alpine base image

Prai protita image er ekta "slim" version thake, jeta choto:

### FROM python:3.12-slim

Eta shudhu dorkari jinish rakhe, extra kichu rakhe na.

### Upay 2 — .dockerignore babohar kora

Mone ache Chapter 5 theke? .dockerignore diye dorkar nai emon file gulo bad deya jay, image choto thake.

### Upay 3 — kom line e beshi kaj kora

Kharap upay:

```
RUN apt update
RUN apt install curl
RUN apt install git
```

Bhalo upay, ekshathe:

### RUN apt update && apt install -y curl git

### Image size dekha

```
docker images
```

Ei command er pashe image er size o dekha jay.

### Ei chapter e mone rakhar kotha

Image choto rakhte: slim/alpine base image babohar koro, .dockerignore diye extra file bad dao, ar kom line e kaj koro.

### Interview e ki jigges kore

"Docker image kibhabe choto rakhba?" Uttor: Slim/alpine base image babohar kore, .dockerignore diye dorkar-na-hoya file bad diye, ar ekshathe kaj kore kom line likhe.

## Chapter 12: Registry — image rakhar jayga

### Shomossa ta ki

Tumi image nijer computer e banale. Kintu ei image ta arek server e, ba tomar bondhur computer e kibhabe pathaba?

### Shomadhan — Registry

Registry ekta jayga jekhane image rakha hoy. Ekhan theke jekeu shei image download korte pare.

### Docker Hub

`Docker Hub shobcheye common registry. ubuntu, python` — ei image gulo etokkhon amra Docker Hub theke i neyechilam.

### Login kora

```
docker login
```

### Nijer image ke tag kora

```
docker tag myapp:1.0 myusername/myapp:1.0
```

### Upload kora

```
docker push myusername/myapp:1.0
```

### Arek computer theke neya

```
docker pull myusername/myapp:1.0
```

### Company kaj e — AWS ECR

Company kaj e, image gulo shadharonoto public na rekhe, private jaygay rakha hoy. AWS er ei jaygar naam ECR.

### Ei chapter e mone rakhar kotha

Registry (jemon Docker Hub, AWS ECR) e image rakha hoy jate onno jaygay theke neya jay. docker push diye upload, docker pull diye download.

### Interview e ki jigges kore

"Docker image ke kibhabe onno jaygay pathaba?" Uttor: Registry babohar kore (jemon Docker Hub ba AWS ECR). docker push diye upload kora hoy, docker pull diye download kora hoy.

## Chapter 13: Problem hole ki korba

### Container er kotha shona — logs

Container ki bolche dekhte:

```
docker logs mycontainer
```

Live dekhte:

```
docker logs -f mycontainer
```

### Container er bhitore dhoka

```
docker exec -it mycontainer bash
```

Ei command diye ekta cholonto container er bhitore dhuka jay, thik dorja diye ghore dhukar moto.

### Container er obostha dekha

```
docker ps -a
```

Eta dekhabe container ta cholche naki bondho hoye geche.

### Common shomossa

"Container shuru hoyei bondho hoye jachhe" — docker logs diye dekho ki error ashche.

"Port e dhukte parchi na" — -p flag thik dewa hoyeche kina check koro.

"Data hariye jachhe" — Volume thik moto lagano hoyeche kina check koro.

### Poriskar kora

Bondho container gulo muche felte:

```
docker container prune
```

### Ei chapter e mone rakhar kotha

docker logs diye container ki bolche dekho. docker exec -it diye bhitore dhuko. docker ps -a diye obostha dekho.

### Interview e ki jigges kore

"Container problem hole kibhabe debug korba?" Uttor: Prothome docker logs diye error dekhbo. Tarpor docker ps -a diye obostha check korbo.

## Chapter 14: Nirapotta — shabdhan thaka

### Kichu shohoj niyom

Password code er bhitore na rekhe Environment Variable e rakho. Mone ache Chapter 8?

Onner banano image babohar korar age, dekho eta bishwastho jayga theke ashche kina. Docker Hub e "Official Image" lekha thakle sheta bhalo, karon sheta check kora ache.

.dockerignore file e password ba secret thaka file gulo add koro, jate bhulei image e chole na jay.

Shudhu dorkari port khola rakho, extra port khola rakho na.

### Root user niye ekta kotha

Default e, container root user hishebe chole, jeta risky. Nijer moto ekta shadharon user banano bhalo shabhash:

```
FROM python:3.12-slim
RUN useradd -m myuser
USER myuser
```

### Ei chapter e mone rakhar kotha

Password code e na rekhe Environment Variable e rakho. Bishwastho image babohar koro. Shudhu dorkari port khola rakho. Root er bodole shadharon user babohar koro.

### Interview e ki jigges kore

"Docker ke nirapod rakhar jonno ki korba?" Uttor: Password code e na rekhe Environment Variable e rakho, bishwastho base image babohar koro, ar root er bodole shadharon user diye container chalao.

## Chapter 15: AWS e Docker

### AWS e Docker chalanor duita jinish

`ECR` — image rakhar jayga (mone ache Chapter 12 theke?)

### ECS — image ke ashole chalanor jayga

### ECS ki kore

ECS tomar container ke production e chalay. Jodi ekta container bondho hoye jay, ECS nijei notun ekta chalu kore dey.

### Kichu shobdo

Task Definition — bole dey container ta kibhabe chalate hobe (kon image, koto memory).

Service — container ke shobshomoy chalu rakhar dayitto neya jinish.

Fargate — ekta shohoj upay, jekhane tumi server niye chinta korte hobe na, Docker container ta shudhu chalale hobe.

### Shohoj kore bolte gele

Prothome image banao, ECR e push koro. Tarpor ECS ke bolo shei image ta chalate. Ei-i puro kaj.

### Ei chapter e mone rakhar kotha

ECR e image rakha hoy. ECS diye shei image production e chalano hoy. Fargate babohar korle server niye chinta korte hoy na.

### Interview e ki jigges kore

"AWS e Docker container kibhabe chalao?" Uttor: Prothome ECR e image push kori, tarpor ECS diye shei image ke chalai. Fargate babohar korle server manage korte hoy na.

## Chapter 16: Ekta project — shob mile

### Ekta shohoj project banabo

Ekta website ar ekta database, dutai Docker diye chalabo.

### Step 1 — Dockerfile likho

```
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

### Step 2 — docker-compose.yml likho

version: "3.8" services: web: build: . ports: - "5000:5000" db: image: postgres environment: - POSTGRES_PASSWORD=mypass volumes: - pgdata:/var/lib/postgresql/data

```
volumes:
pgdata:
```

### Step 3 — chalao

```
docker-compose up -d
```

### Step 4 — test koro

```
curl localhost:5000
```

### Ki dekhba

Website ta cholche kina check koro. docker-compose down kore abar up korle, database er data thake kina dekho (volume thik ache kina).

### Ei chapter e mone rakhar kotha

Nijer hate ekta website + database Dockerize koro. Ei ekta project e shob kichu ekshathe practice hobe.

## Chapter 17: Interview er proshno

### Shobcheye common proshno gulo

"Docker ki?" — Software ke tar dorkari jinish shoho ekta box e rakha, jate jekhane niye jao thik ekii bhabe cholbe.

"Image ar Container er pethok ki?" — Image template, Container image theke chalu kora ashol jinish.

"Docker ar VM er pethok ki?" — VM protita alada OS chalay, bhari. Container OS share kore, halka.

"Data kibhabe bachaba?" — Volume babohar kore.

"Docker Compose ki?" — Onek container ekta file e likhe, ekta command diye chalanor upay.

"Nirapotta r jonno ki korba?" — Password code e na rekhe Environment Variable e rakhbo.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "Volume babohar kori, jate container bondho hole data na hariye jay" — eta bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview e proshno gulo shohoj — Image vs Container, Docker vs VM, data bachano, Docker Compose, nirapotta. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Docker er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Image ar Container bujho. Nijer Dockerfile likhte paro. Port ar Volume babohar korte paro. Docker Compose diye onek container chalate paro. AWS e Docker kibhabe chole, shetao jano.

### Erpor ki

Ekhon shomoy Git bhalo kore shekha, tarpor CI/CD, tarpor Kubernetes.

### Shobcheye boro kotha

Chapter 16 er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
