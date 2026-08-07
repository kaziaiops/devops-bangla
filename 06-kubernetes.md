# Kubernetes for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Python, Docker, Git, ar CI/CD shikhecho. Darun. Ekhon amra Kubernetes shikhbo. Ei shobdo ta shunte kothin lage, kintu ami tomake dekhabo eta ashole totota kothin na, jodi shohoj kore bujhano hoy.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Kubernetes jinish ta ki

### Ekta shohoj golpo

Dhoro tumi ekta boro restaurant chalao. Prothome tomar ekta i cook chilo, ekta i chula. Shob thik cholchilo jotokkhon na customer beshi hoye gelo. Ekjon cook ar ekta chula diye ar cholenaa.

Ekhon tumi aro chula boshale, aro cook rakhle. Kintu notun shomossa — ke kon order nibe? Ekta cook oshustho hole ke tar jayga nibe? Koyta plate ready

thakbe shobshomoy? Ei shob niyontron korar jonno tomar ekjon manager lagbe, je shob dekhbe, kaj bhag kore debe, keu oshustho hole notun cook ane.

Kubernetes thik ei manager er kaj kore, kintu restaurant er bodole ei ta Docker container niye kaj kore.

### Ashol kotha

Mone ache Docker boi theke? Docker diye amra ekta container chalate parlam. Kintu real company kaj e, ekta na, shoto shoto container cholte pare, onek gulo computer (server) e chhoriye. Ke kon container ta kon server e chalabe? Ekta container bondho hoye gele, ke notun ekta chalu korbe? Traffic beshi hole, ke aro container banabe?

Ei shob "manager"-er kaj Kubernetes kore. Eta hazar hazar container ke, hazar hazar server er upor, nijei niyontron kore, manush ke hate kore kaj korte hoyna.

### Keno eta eto important

Choto project e, Docker Compose (mone ache Docker boi theke?) e i hoye jay. Kintu boro company (Netflix, Amazon er moto) e, jekhane onek hajar container cholche, ekta server bondho hoye gele — shob nijei thik hoye jete hobe, keu jeno teke na thake. Ei bhari kaj Kubernetes chhara sombhov na.

### Ei chapter e mone rakhar kotha

Kubernetes ekta "manager" system, jeta onek gulo Docker container ke, onek gulo server er upore, nijei niyontron kore. Container bondho hole notun ekta banay, traffic beshi hole aro container banay — shob automatic.

### Interview e ki jigges kore

"Kubernetes ki?" Uttor: Kubernetes ekta container orchestration tool, jeta onek Docker container ke, onek server-er (cluster-er) upore, automatic bhabe chalay, manage kore, ar shustho rakhe. Eta container crash korle notun ekta banay, ar traffic onujayi container-er shongkha komay-bariye.

## Chapter 2: Keno shudhu Docker diye hoyna

### Docker chhoto scale e bhalo

Mone ache Docker boi theke Docker Compose? Choto project e, ekta computer e, koyekta container chalano — eta Docker diyei hoye jay, kono shomossa nai.

### Boro scale e ki shomossa hoy

Dhoro tomar website e ek shathe 10 lakh manush ashe. Ekta server eto boro chap nite parbe na. Tomar 50 ta, 100 ta server lagbe. Ekhon proshno — konta container e kon server e cholbe? Ekta server bondho hoye gele, tar container gulo ke onno server e niye jabe? Traffic komle, container komabo kibhabe, jate kharoch bache? Notun code deploy korle, shob server e ekshathe kore, ba dhire

dhire kore?

Ei shob proshner uttor Docker nijei dey na — Docker shudhu ekta container chalay, kintu "koyta jaygay, kon server e" — eta bujhena.

### Kubernetes ei shob shomossa shomadhan kore

Kubernetes onek server ke ekshathe "cluster" hishebe dekhe, tarpor bole dey konta server e kon container jabe, ar keu bondho hoye gele automatic notun ekta banay.

### Ekta shohoj chobi

Docker — ekta container, ekta computer e.

Docker Compose — koyekta container, ekta computer e.

Kubernetes — shoto shoto container, onek gulo computer er upore, automatic manage kora.

### Kokhon Kubernetes lagbe, kokhon lagbe na

Choto project, personal kaj, shikhar jonno — Docker/Docker Compose i onek shomoy jotheshto. Boro company, onek traffic, high availability lagle — Kubernetes lage. Notun DevOps hishebe, prottek company Kubernetes chaite pare, tai shekha guruttopurno, kaj korle na o kora hok.

### Ei chapter e mone rakhar kotha

Docker ekta computer e container chalay. Kubernetes onek computer (server) er upore, hazar hazar container ke niyontron kore, keu bondho hole notun banay, traffic onujayi container bariye-komay.

### Interview e ki jigges kore

"Docker ar Kubernetes er modhye pethok ki?" Uttor: Docker ekta container banay ar chalay. Kubernetes onek container ke, onek server er upore (cluster e), automatic bhabe manage kore — container crash korle replace kore, traffic onujayi scale kore, ar deployment update kore.

## Chapter 3: Kubernetes er mul jinish gulo

### Kubernetes er duita boro shobdo

Ei duita shobdo prottek chapter e ashbe, tai bhalo kore bujhe nao.

Cluster — onek gulo computer (server), jara ekshathe kaj kore, ekta boro "team" hishebe. Kubernetes ei team ta niyontron kore.

Node — cluster-er ekta ekta computer. Jemon tomar cluster e 5 ta server thakle, protita server ke ekta Node bola hoy.

### Duita dhoroner Node

Control Plane Node — eta "manager" node, jeta shidhanto neya, kon container kothay jabe, decide kore. Bhabo eta ei restaurant er manager.

Worker Node — eta ashol kaj kora computer, jekhane ashole container gulo cholmman thake. Bhabo egulo restaurant-er cook ra.

### Ekta chobi mone rakhar jonno

Cluster (puro team) er bhitore: 1 ta (ba koyekta) Control Plane Node (manager) 5 ta, 10 ta, ba jotogulo Worker Node (kaj kora computer)

`kubectl` — Kubernetes er shathe kotha bolar upay

Docker e amra "docker" command babohar kortam. Kubernetes e babohar kori "kubectl" command. Eta bole "koo-bee-control-el" ba shudhu "kube-cuttle" — jekono bhabe uccharon korte paro, kaj ekii.

```
kubectl version
```

Ei command diye kubectl install ache kina check kora jay.

### Ei chapter e mone rakhar kotha

Cluster mane puro team of computer. Node mane ekta computer (Control Plane — manager, Worker — kaj kora). kubectl holo command jeta diye tumi Kubernetes ke command dao.

### Interview e ki jigges kore

"Cluster ar Node er modhye pethok ki?" Uttor: Cluster holo onek gulo Node (computer) er ekta group, jara ekshathe kaj kore. Node holo cluster-er ekta ekta computer. Control Plane Node shidhanto nay, Worker Node ashol kaj kore.

## Chapter 4: Pod — shobcheye chhoto unit

### Pod ki

Docker e amra sheekha, container ekta chhoto box, jekhane ekta application thake. Kubernetes e, container ke ekta arek chhoto box er bhitore rakha hoy, jar naam Pod.

Shohoj kore bolte gele — Pod holo ekta ba tar beshi container-er ekta chhoto group, jeta ekshathe cholte, ar ekshathe bondho hoy.

### Keno alada kore Pod lage, Container thakteo

Beshirbhag shomoy, ekta Pod e ekta i container thake — mane Pod ar container prai ekii jinish, ei porjonto. Kintu Kubernetes kokhono kokhono Pod er bhitore duita container o rakhe, jara khub kachhakachhi kaj kore, jemon ekta main application, arekta shei application er "helper". Ei shomoy Pod bujha jay eta ekta group.

### Ekta shohoj golpo

Bhabo Pod ekta tiffin box (mone ache Docker chapter er tiffin golpo?), jar bhitore ekta ba duita khabar er baksho thakte pare, kintu shobshomoy ekshathe khola hoy, ekshathe bondho hoy.

### Pod er ekta khub important boishishtho

Pod holo Kubernetes er "shobcheye chhoto" jinish, jeta tumi shorasori banao. Tumi shorasori container banao na Kubernetes e, tumi Pod banao, ar Pod-er bhitorei container thake.

### Pod-er life — temporary

`Mone ache container-o temporary chilo? Pod-o temporary` — kono karone Pod bondho hoye gele, Kubernetes shadharonoto notun ekta Pod banay, kintu purono Pod ta ferot ashe na. Data bachate volume lage (porer chapter gulote dekhbo, similar Docker-er moto).

### Ei chapter e mone rakhar kotha

Pod holo Kubernetes-er shobcheye chhoto unit, jar bhitore ekta ba tar beshi container thake. Beshirbhag shomoy, ekta Pod e ekta i container thake. Pod temporary — bondho hole notun ekta banano hoy.

### Interview e ki jigges kore

"Pod ki?" Uttor: Pod holo Kubernetes er shobcheye chhoto unit, jeta ekta ba tar beshi container-er ekta group. Kubernetes shorasori container manage kore na, Pod er madhyome kore. Beshirbhag shomoy ekta Pod-e ekta i container thake.

## Chapter 5: Nijer computer e Kubernetes shetup kora

### Real cluster boro ar khoroche

Real production Kubernetes cluster e onek server lage, jeta shikhar jonno onek beshi ar kharoch-shapekkho. Tai shikhar jonno, ekta chhoto "mini" Kubernetes nijer computer e chalano jay.

### Minikube — shikhar jonno best upay

Minikube ekta tool jeta tomar computer e ekta chhoto, ekta-node-wala Kubernetes cluster banay, shikhar jonno.

Install kora (Linux e)

```
curl -LO
https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

```
kubectl install kora
```

```
curl -LO "https://dl.k8s.io/release/stable.txt"
curl -LO "https://dl.k8s.io/$(cat stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl
```

### Minikube chalu kora

```
minikube start
```

Ei command ta pehle bar shomoy nite pare, karon eta ekta chhoto virtual computer banay (mone ache Docker boi-er VM chapter?). Shesh hole, tomar kache ekta chhoto Kubernetes cluster thakbe, nijer computer e.

### Check kora shob thik ache kina

```
kubectl get nodes
```

Ei command diye dekha jay cluster-e koyta node ache, ar shegulo "Ready" ache kina.

### Ei chapter e mone rakhar kotha

Minikube diye nijer computer e ekta chhoto Kubernetes cluster banano jay, shikhar jonno. minikube start diye cluster chalu kora hoy, kubectl get nodes diye dekha jay thik ache kina.

### Interview e ki jigges kore

"Shikhar jonno Kubernetes kibhabe local e chalabe?" Uttor: Minikube babohar kore, jeta ekta chhoto, single-node Kubernetes cluster nijer computer e banay, shikhar ar test korar jonno.

## Chapter 6: Pod banano ar dekha

### Ekta shohoj Pod chalano

```
kubectl run mypod --image=nginx
```

Ei command diye "mypod" naam ekta Pod banano hocche, jeta nginx image babohar korbe (mone ache Docker boi theke nginx?).

### Shob Pod dekha

```
kubectl get pods
```

Eta dekhabe koyta Pod cholche, ar tader obostha (Running, Pending, ityadi).

### Ekta Pod-er bistarito dekha

```
kubectl describe pod mypod
```

Ei command diye Pod-er shob detail dekha jay — kon node e cholche, ki kono problem hoyeche, ityadi.

Pod-er logs dekha (mone ache Docker theke docker logs?)

```
kubectl logs mypod
```

Ei command diye Pod-er bhitorer application ki bolche, dekha jay.

### Pod-er bhitore dhoka

```
kubectl exec -it mypod -- bash
```

Ei command diye, thik Docker-er docker exec-er moto, Pod-er bhitore dhuke command chalano jay.

### Pod muche fela

```
kubectl delete pod mypod
```

### Ei chapter e mone rakhar kotha

kubectl run diye Pod banano hoy. kubectl get pods diye shob Pod dekha jay. kubectl describe pod diye bistarito, kubectl logs diye Pod-er kotha shona, kubectl exec diye bhitore dhoka jay.

### Interview e ki jigges kore

"Ekta Pod-er shomossa kibhabe debug korba?" Uttor: kubectl describe pod diye Pod-er obostha ar event dekhbo, kubectl logs diye application-er output dekhbo, ar dorkar hole kubectl exec diye bhitore dhuke direct check korbo.

## Chapter 7: Deployment — Pod ke rokkha kora

### Shomossa ta ki

Mone ache, Pod temporary — bondho hole ferot ashe na? Jodi tumi shorasori ekta Pod banao, ar sheta kono karone bondho hoye jay, keu notun ekta banabe na, tomar application bondho i thakbe.

### Shomadhan — Deployment

Deployment holo ekta jinish jeta bole "ei rokom ekta Pod, ei koyta copy, shobshomoy cholte thako". Jodi ekta Pod bondho hoye jay, Deployment nijei notun ekta banabe, jate shobshomoy thik koyta Pod cholmman thake.

### Ekta shohoj Deployment banano

```
kubectl create deployment myapp --image=nginx
```

Ei command "myapp" naam ekta Deployment banabe, jeta nginx image diye ekta Pod chalabe, ar shei Pod ke shobshomoy chalu rakhbe.

### Deployment gulo dekha

```
kubectl get deployments
```

### Koyta copy (replica) chalabe, thik kora

```
kubectl scale deployment myapp --replicas=3
```

Ei command "myapp" Deployment ke bole "ekhon theke 3 ta copy chalao". Kubernetes ekhon 3 ta Pod chalabe, ar keu bondho hole, notun ekta banabe, jate shobshomoy 3 ta thake.

### Ekta Pod muche felle ki hoy — test kore dekho

```
kubectl get pods
kubectl delete pod <ekta-pod-naam>
kubectl get pods
```

Prothom bar 3 ta Pod dekhbe. Ekta muchle, ekta shomoy porei dekhbe abar 3 ta Pod ache — Kubernetes nijei notun ekta banie feleche.

### Keno Deployment eto important

Real production e, tumi kokhono shorasori Pod banao na, shobshomoy Deployment babohar koro, karon eta application ke "rokkha" kore rakhe — kono kaj bondho hole, nijei thik kore fele.

### Ei chapter e mone rakhar kotha

Deployment Pod ke rokkha kore, keu bondho hole notun ekta banay. kubectl create deployment diye Deployment banano hoy. kubectl scale diye koyta copy chalabe thik kora hoy. Production e shorasori Pod na kore, Deployment babohar kora hoy.

### Interview e ki jigges kore

"Pod ar Deployment er modhye pethok ki?" Uttor: Pod holo ekta chhoto, temporary running unit. Deployment ekta boro concept, jeta bole koyta Pod, kon image diye, shobshomoy chalu rakhte hobe. Deployment Pod bondho hole automatic notun ekta banay, tai production e shorasori Pod na kore Deployment babohar kora hoy.

## Chapter 8: Service — Pod ke khuje pawa

### Shomossa ta ki

Mone ache, Pod bondho hole notun ekta banano hoy (Deployment diye). Kintu shomossa — protita notun Pod-er IP address alada hoy. Jodi tumi ekta Pod-er IP diye onno kichur shathe jog korle, ar shei Pod bondho hoye notun ekta ashe, IP change hoye jay, ar jog kora ta bhenge jay.

### Shomadhan — Service

Service holo ekta shthir "naam" ba "thikana", jeta shobshomoy thik Pod gulo ke khuje pay, IP change holeo.

### Ekta shohoj golpo

Mone ache Docker boi theke Docker Network chapter, jekhane container-ke naam diye khoja jeto, IP na diye? Service thik shei kaj kore, kintu Kubernetes er jonno — protita Pod-er IP change holeo, Service shobshomoy thik Pod ta khuje pay.

### Service banano

```
kubectl expose deployment myapp --port=80 --target-port=80
```

Ei command "myapp" Deployment-er jonno ekta Service banabe, port 80 e.

### Service gulo dekha

```
kubectl get services
```

### Service-er kaj

Jokhon onno kono Pod ba application "myapp" service-er naam diye kotha bolte chaibe, Kubernetes shobshomoy thik Pod-e (jeta ekhon cholche) pathiye debe, IP change holeo kono shomossa hobena.

### Duita dhoroner common Service

ClusterIP — default, shudhu cluster-er bhitore babohar hoy, baire theke dekha jayna.

LoadBalancer — cluster-er baire theke o access kora jay, mane internet theke website e ashar moto (mone ache Networking boi theke Load Balancer?).

### Ei chapter e mone rakhar kotha

Service holo ekta shthir naam/thikana, jeta shobshomoy thik Pod ke khuje pay, IP change holeo. kubectl expose diye Service banano hoy. ClusterIP shudhu bhitore, LoadBalancer baire theke o access hoy.

### Interview e ki jigges kore

"Service keno lage Kubernetes e?" Uttor: Pod-er IP address change hote pare, jokhon notun Pod banano hoy. Service ekta shthir naam/thikana dey, jeta shobshomoy thik cholmman Pod-ke khuje pay, jate onno application-ke IP change howar jonno bhabte hobena.

## Chapter 9: ConfigMap ar Secret

### Mone ache Docker theke Environment Variable?

Docker boi-e amra sheekha, password ba shetting code-er bhitore na rekhe Environment Variable-e rakha uchit. Kubernetes-e eta duivabe kora hoy — ConfigMap ar Secret diye.

### ConfigMap — shadharon shetting rakhar jonno

ConfigMap-e shadharon, non-secret shetting rakha hoy, jemon ekta website-er theme color, ba kono URL.

```
kubectl create configmap myconfig --from-literal=APP_MODE=production
```

Ei command "myconfig" naam ekta ConfigMap banabe, jar bhitore APP_MODE=production rakha ache.

### Secret — sensitive jinish rakhar jonno

`Secret-e password, API key` — ei rokom sensitive jinish rakha hoy. Kaj ekii rokom, kintu Kubernetes Secret ke ektu beshi shabdhane rakhe (encode kore rakhe).

```
kubectl create secret generic mysecret --from-literal=DB_PASSWORD=mypass123
```

Ei command "mysecret" naam ekta Secret banabe.

### Dekhle ki hoy

```
kubectl get configmaps
kubectl get secrets
```

Eta gulo dekhale, tumi shudhu naam dekhbe, mul (value) shorasori dekhabena, biseshoto Secret-er khetre.

### Deployment-e ei gulo babohar kora

Ekta Deployment-e ConfigMap ba Secret-er mul ke Environment Variable hishebe pathano jay, thik Docker-er moto — application shei mul ta os.environ diye porte pare (mone ache Python boi theke?).

### Ei chapter e mone rakhar kotha

ConfigMap shadharon shetting rakhar jonno, Secret sensitive jinish (password, key) rakhar jonno. Duitai application-ke Environment Variable hishebe deya jay, code-er bhitore hardcode na kore.

### Interview e ki jigges kore

"ConfigMap ar Secret er modhye pethok ki?" Uttor: ConfigMap shadharon, non-sensitive shetting rakhe (jemon theme, URL). Secret sensitive tottho rakhe (jemon password, API key), ar Kubernetes eta ke beshi shabdhane rakhe (base64 encode kore). Duitai application-ke shetting/secret deya hoy, hardcode na kore.

## Chapter 10: Scaling — beshi copy chalano

### Manual Scaling — hate kore

### Mone ache Chapter 7 theke?

```
kubectl scale deployment myapp --replicas=5
```

Ei command diye tumi hate kore bolte paro koyta copy lagbe.

### Automatic Scaling — traffic onujayi

Manual scaling bhalo, kintu real life-e traffic shobshomoy ekii thake na — kokhono beshi, kokhono kom. Ei jonno ache Horizontal Pod Autoscaler (HPA).

### HPA ki kore

HPA nijei dekhe protita Pod koto CPU/memory babohar korche, ar shei onujayi Pod-er shongkha bariye-komay, kono manush er kaj chara.

```
kubectl autoscale deployment myapp --min=2 --max=10 --cpu-percent=80
```

Ei command "myapp" Deployment-ke bole — "kom pokkhe 2 ta, beshi holeo 10 ta copy rakho, ar jodi CPU babohar 80%-er beshi hoye jay, notun copy banao".

### Ekta shohoj golpo

Bhabo tumi ekta bekari-r malik. Shadharon din-e 2 ta cook thakle hoy. Kintu ekta boro utshob-er din, hotath onek order ashe — tumi shathe shathe aro cook add koro. Utshob shesh hole, abar kom cook e fire ashaao. HPA thik ei kaj ta automatic kore.

### Ei chapter e mone rakhar kotha

Manual scaling-e kubectl scale diye hate kore koyta copy lagbe bola hoy. Automatic scaling (HPA)-e Kubernetes nijei CPU/memory dekhe, traffic onujayi copy-r shongkha bariye-komay.

### Interview e ki jigges kore

"Kubernetes-e scaling kibhabe kaj kore?" Uttor: Manual-bhabe kubectl scale diye Deployment-er replica shongkha thik kora jay. Automatic-bhabe Horizontal Pod Autoscaler (HPA) babohar kore, jeta CPU/memory usage dekhe, thik kora limit-er modhye, nijei Pod-er shongkha bariye-komay.

## Chapter 11: YAML file diye shob likha

### Keno command diye na kore, file diye

Etokkhon amra shob command diye korlam (kubectl run, kubectl create). Kintu real DevOps kaj-e, shob ekta YAML file-e likha hoy, jate tumi bar bar ekii command na diye, ekta file diye shob kichu ekshathe banate paro (mone ache Docker Compose-o YAML file-e chilo?).

### Ekta shohoj Deployment YAML

deployment.yaml file-e:

apiVersion: apps/v1 kind: Deployment metadata: name: myapp spec: replicas: 3 selector: matchLabels: app: myapp template: metadata: labels: app: myapp spec: containers: - name: myapp-container image: nginx ports: - containerPort: 80

### Protita jinish ki mane

`apiVersion ar kind` — Kubernetes-ke bole "eta ekta Deployment".

```
metadata: name: myapp — Deployment-er naam.
```

```
spec: replicas: 3 — koyta copy chalabe.
```

template — protita Pod kemon hobe, tar shetting.

containers — kon image babohar korbe, kon port khola thakbe.

### Ei file diye Deployment banano

```
kubectl apply -f deployment.yaml
```

Ei command diye ei file-e ja lekha ache, thik shei rokom Deployment tairi hobe.

### Change korle abar apply kora

Jodi file-e kono change koro (jemon replicas: 5 kore dile), abar shudhu ei command dile:

```
kubectl apply -f deployment.yaml
```

Kubernetes bujhbe ki change hoyeche, ar shei onujayi update kore debe.

### Ekta shohoj Service YAML

service.yaml file-e:

```
apiVersion: v1
kind: Service
```

metadata: name: myapp-service spec: selector: app: myapp ports: - port: 80 targetPort: 80 type: LoadBalancer

### Ei file diye o apply kora

```
kubectl apply -f service.yaml
```

### Keno YAML file bhalo

Command-line-e likhle, kaj ta pore mone thakena, ar arek jon dekhtew parbe na tumi ki korecho. YAML file-e likhle, eta ke Git-e (mone ache Git boi theke?) rakha jay, jate shob kichu track kora jay, ar team-er shobai dekhte pare.

### Ei chapter e mone rakhar kotha

Real kaj-e, kubectl command na kore, YAML file-e Deployment ar Service likha hoy. kubectl apply -f file.yaml diye file theke resource banano hoy. YAML file Git-e rakha jay, jate shob track kora jay.

### Interview e ki jigges kore

"kubectl command ar YAML file-er modhye keno YAML bhalo?" Uttor: YAML file-e lekha shob kichu track kora jay, Git-e rakha jay, ar team-er shobai dekhte pare. kubectl apply -f diye file theke resource banano ba update kora jay, eta reproducible ar reliable, shudhu command-line-e likha theke.

## Chapter 12: Namespace — kaj ke bhag kora

### Shomossa ta ki

Dhoro ekta boro company-r ekii cluster-e, koyekta team kaj kore — ekta team "payment" application niye, arekta team "user-login" application niye. Shob Pod, Deployment ekshathe mile gele, gochano thakena.

### Shomadhan — Namespace

Namespace holo ekta "alada ghor", jeta diye ekii cluster-er bhitore, alada alada team-er kaj alada rakha jay.

### Shob Namespace dekha

```
kubectl get namespaces
```

### Notun Namespace banano

```
kubectl create namespace payment-team
```

### Ekta Namespace-er bhitore kaj kora

```
kubectl run mypod --image=nginx --namespace=payment-team
```

Ei command "mypod" ke "payment-team" Namespace-er bhitore banabe, onno Namespace-er shathe mishbe na.

### Ekta Namespace-er shob dekha

```
kubectl get pods --namespace=payment-team
```

### Keno Namespace guruttopurno

Boro company-e, ekii cluster-e "development", "testing", ar "production" — ei tin rokom Namespace shadharonoto thake, jate test-er kaj bhulei production-ke na chhuye jay.

### Ei chapter e mone rakhar kotha

Namespace ekta cluster-ke, alada alada "ghor"-e bhag kore, jate onek team ba onek dhoroner kaj (dev, test, production) alada rakha jay. kubectl get namespaces diye dekha jay, --namespace= diye kaj korar jayga thik kora hoy.

### Interview e ki jigges kore

"Namespace ki, ar keno lage?" Uttor: Namespace ekta cluster-ke logical bhabe bhag kore, jate onek team ba onek environment (dev, test, production) alada rakha jay, ekshathe mile na jay.

## Chapter 13: Shomossa hole ki korba

### Pod-er obostha dekha

```
kubectl get pods
```

`Ei command-e "Status" column-e dekhbe` — Running (thik cholche), Pending (shuru hoyeni ekhono), CrashLoopBackOff (bar bar bondho hoye jachhe), ityadi.

### Bistarito dekha

```
kubectl describe pod <pod-naam>
```

Eta dekhabe Pod-er shob event, keno shomossa hocche tar clue.

### Logs dekha

```
kubectl logs <pod-naam>
```

Application ki error dicche, dekha jay.

### Common shomossa

"Pod Pending obosthay atke ache" — shadharonoto node-e jayga (resource) nai, ba image download hocche na, seta check koro.

"CrashLoopBackOff dekhacche" — mane Pod shuru hoye, application-e error hoye, bar bar bondho hocche. kubectl logs diye ki error, dekho.

"Service kaj korche na" — Service-er selector, Deployment-er labels-er shathe thik mile ache kina check koro.

### Ekta shohoj troubleshooting flow

Prothome kubectl get pods diye status dekho. Status shondehjonok hole kubectl describe pod diye event dekho. Application-er bhitorer shomossa hole kubectl logs diye dekho. Ekdom bhitorer obostha dekhte hole kubectl exec -it diye dhuko.

### Ei chapter e mone rakhar kotha

kubectl get pods diye status dekho, kubectl describe pod diye detail, kubectl logs diye application-er output, kubectl exec diye bhitore dhoka jay. Ei order-e check korle beshirbhag shomossa dhora pore.

### Interview e ki jigges kore

"Ekta Pod CrashLoopBackOff dekhale ki korba?" Uttor: Prothome kubectl logs diye application ki error dicche dekhbo. Tarpor kubectl describe pod diye event ar reason dekhbo. Shadharonoto eta application-er bhitorer bug, ba misconfigured environment variable/resource limit-er karone hoy.

## Chapter 14: AWS e Kubernetes — EKS

### Mone ache Docker boi theke ECS ar EKS?

Docker boi-e amra chhoto kore EKS-er naam sheekhechilam. EKS mane Elastic Kubernetes Service — AWS-er nijer, managed Kubernetes service.

### Keno EKS babohar kora hoy

Nijer Kubernetes cluster-ke server-e boshano, manage kora, security patch deya — eta onek kaj. EKS-e AWS ei shob "Control Plane"-er kaj nijei kore dey, tumi shudhu tomar application niye chinta korba.

### EKS cluster banano — bhasha level-e

Real EKS cluster banano ektu jotil, alada tool (jemon eksctl ba Terraform) lage. Ekhon shudhu dharona ta bujhe rakho:

```
eksctl create cluster --name my-cluster --region ap-southeast-1
```

Ei rokom ekta command diye (eksctl tool babohar kore) ekta EKS cluster banano hoy. AWS nijei Control Plane server manage kore, tumi shudhu Worker Node ar

application niye kaj korba.

### EKS-e connect kora

Cluster banano hoye gele, kubectl-ke bole dite hoy shei cluster-er shathe kotha bolte:

```
aws eks update-kubeconfig --name my-cluster --region ap-southeast-1
```

Ei command-er por, tumi shadharon kubectl command (jemon kubectl get pods) diyei EKS cluster-er shathe kaj korte parba, thik jemon nijer computer-e Minikube-e korte.

### ECS ar EKS — abar mone koriye dei

ECS shohoj, AWS-er nijer system, choto-medium project-er jonno bhalo. EKS Kubernetes babohar kore, aro shoktishali ar industry-standard, kintu shekha ar manage kora ektu kothin.

### Ei chapter e mone rakhar kotha

EKS holo AWS-er managed Kubernetes service, jekhane AWS Control Plane manage kore, tumi shudhu application niye kaj koro. aws eks update-kubeconfig diye kubectl-ke EKS cluster-er shathe jog kora hoy, tarpor shadharon kubectl command-i babohar kora jay.

### Interview e ki jigges kore

"EKS ki?" Uttor: EKS (Elastic Kubernetes Service) holo AWS-er managed Kubernetes service, jekhane AWS Control Plane-er dayitto nay, user shudhu Worker Node ar application deploy korar upor mon dey. Eta nijer Kubernetes cluster manually shetup kora theke onek shohoj.

## Chapter 15: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Nijer computer-e (Minikube diye) ekta chhoto application deploy korbo, Deployment ar Service banie, YAML file diye, tarpor scale korbo.

### Step 1 — Minikube shuru koro

```
minikube start
```

### Step 2 — Deployment YAML likho

```
deployment.yaml:
```

```
apiVersion: apps/v1
kind: Deployment
```

metadata: name: web-app spec: replicas: 2 selector: matchLabels: app: web-app template: metadata: labels: app: web-app spec: containers: - name: web-app-container image: nginx ports: - containerPort: 80

### Step 3 — Service YAML likho

```
service.yaml:
```

apiVersion: v1 kind: Service metadata: name: web-app-service spec: selector: app: web-app ports: - port: 80 targetPort: 80 type: LoadBalancer

### Step 4 — Apply koro

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Step 5 — Check koro

```
kubectl get pods
kubectl get deployments
kubectl get services
```

### Step 6 — Scale koro

```
kubectl scale deployment web-app --replicas=5
kubectl get pods
```

Ekhon dekhbe 5 ta Pod cholche, 2 ta na.

### Step 7 — Ekta Pod bondho kore test koro

```
kubectl delete pod <ekta-pod-naam>
kubectl get pods
```

Dekhbe Kubernetes automatic notun ekta Pod banie feleche, jate 5 ta i thake.

### Step 8 — Shob poriskar koro

```
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

### Ki shikhle ei project theke

Deployment kibhabe Pod ke rokkha kore. Service kibhabe Pod ke khuje pay, IP change holeo. Scaling kibhabe kaj kore, hate ba automatic. YAML file diye shob kichu reproducible bhabe kora jay.

### Ei project ke resume e kibhabe dekhabe

"Deployed a containerized web application on Kubernetes using Deployment and Service resources, configured horizontal scaling, and validated self-healing behavior by manually terminating pods." — erokom ekta line, GitHub-e YAML file-er link shoho — eta interview-e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta Deployment ar Service banao, scale koro, ekta Pod muche fele test koro Kubernetes nijei thik kore kina. Ei ekta project-e shob important dhorona ekshathe practice hobe.

## Chapter 16: Interview er proshno

### Shobcheye common proshno gulo

"Kubernetes ki?" — Ekta container orchestration tool, jeta onek container ke onek server-er upore automatic manage kore.

`"Docker ar Kubernetes-er pethok ki?"` — Docker container banay ar chalay. Kubernetes onek container-ke onek server-er upore manage kore, automatic scaling ar self-healing shoho.

"Pod ki?" — Kubernetes-er shobcheye chhoto unit, ekta ba tar beshi container-er group.

"Deployment ki?" — Pod ke rokkha kore, keu bondho hole notun ekta banay, koyta copy chalabe thik kore.

"Service ki?" — Ekta shthir naam/thikana, jeta shobshomoy thik Pod ke khuje pay, IP change holeo.

`"ConfigMap ar Secret-er pethok ki?"` — ConfigMap shadharon shetting rakhe, Secret sensitive jinish (password) rakhe.

"Scaling kibhabe kaj kore?" — Manual-bhabe kubectl scale, automatic-bhabe Horizontal Pod Autoscaler (HPA), jeta CPU/memory dekhe nijei copy-r shongkha bariye-komay.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "Deployment babohar kori, jate ekta Pod bondho hole, application-ta bondho hoye na thake, Kubernetes nijei notun ekta banay" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — Pod vs Deployment vs Service, Docker vs Kubernetes, scaling, ConfigMap vs Secret. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Kubernetes-er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Cluster, Node, Pod-er dhorona bujho. Deployment diye Pod ke rokkha korte paro. Service diye Pod-ke khuje pete paro. ConfigMap ar Secret diye shetting/secret manage korte paro. Scaling korte paro, hate ba automatic. YAML file diye shob kichu likhte paro. AWS-e EKS kibhabe kaj kore, shetao jano.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, ar Kubernetes — shob jano. Ei gulo mile ekta puro DevOps engineer-er toolkit. Porer step Terraform — jeta diye VPC, ECS, EKS, shob AWS resource "code" diye likhe banano jay, hate kore AWS Console-e click na kore. Tarpor Monitoring (Prometheus, Grafana) — jeta diye system-er health shobshomoy dekha jay.

### Shobcheye boro kotha

Chapter 15-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
