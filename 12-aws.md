# AWS for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps ar cloud architect hishebe kaj korchi. Ei boi tomar guide-er shobcheye bhitti-shroop boi, karon tomar guide shuru theke-i AWS-centric. Ei jonno ei boi-ta ami shobcheye bistarito kore likhchi, jate tumi shudhu "ki ache" na, "kibhabe kaj kore, ar keno" — eta-o bhalo bhabe bujho.

Tumi age Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, Terraform, ar Monitoring shikhecho. Ei shob boi-e, AWS-er chhoto chhoto ongsho (EC2, S3, VPC, EKS) niye ektu ektu bola hoyeche, kintu ekta full picture chilo na. Ei boi-e amra shob-i ekshathe, ekdom shuru theke, bistarito kore dekhbo.

### Ei boi kibhabe pora uchit

Onno boi-gulor cheye ei boi-ta ektu boro, karon AWS-e onek gulo service ache, ar prottek-i DevOps kaj-e important. Protita chapter tobuo choto rakhar chesta korechi, ekta jinish e kaj kore. Prottek chapter-er shesh-e ekta choto

summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na. AWS-e kaj korar shomoy, "Free Tier" (porer chapter-e bistarito) babohar koro, jate kharoch na hoy.

Cholo shuru kori.

## Chapter 1: AWS jinish ta ki

### Ekta shohoj golpo

Dhoro, tomar ekta dokan khulte hobe. Ekta upay — tumi nijer jomi kino, nijer building banao, bijli-r line lagao, shob nijer khoroche, nijer taka diye. Eta onek kharoch, onek shomoy, ar jodi dokan-er dorkar kome jay (jemon shudhu Eid-er shomoy beshi customer), baki shomoy jomi-building khali pore thake.

Arek upay — tumi ekta boro shopping mall-e ekta dokan bhara nao. Bijli, pani, security — shob mall-i deay, tumi shudhu bhara dao. Jotodin dorkar, totodin bhara dao, dorkar na thakle chhere dao. Eid-er shomoy beshi jayga lagle, aro ekta room bhara nao, tarpor abar chhere dao.

AWS holo ei "shopping mall"-er moto, kintu computer-er jonno. AWS (Amazon Web Services) holo Amazon-er ekta service, jekhane tumi server, storage, database — shob "bhara" nite paro, taka diye, jokhon dorkar tokhon babohar korar jonno. Nijer computer/server kena lagena, nijer building banano lagena.

### AWS ashole ki dey

`Server (mone ache EC2, porer chapter-e dekhbo)` — computer bhara neya, jekhane software chalano jay. Storage (S3) — file rakhar jayga, mone ache Python boi-e amra S3 chhuye dekhechilam. Database (RDS) — database bhara neya, nijer install-manage na kore. Network (VPC) — nijer private network banano AWS-er bhitore. Ar aro shoto rokom service, ei boi-e amra guruttopurno gulo dekhbo.

### Keno company-ra AWS babohar kore, nijer server na kine

Kharoch kome — jotota lage, totota-i taka dite hoy, extra kena lagena. Druto shuru kora jay — nijer server kinte, boshate hoyto koyek shoptaho lagto, AWS-e minute-e ekta server ready hoye jay. Scale kora shohoj — traffic beshi hole, druto aro server jog kora jay, kome gele komano jay. Kono jaygay-i ache — 100+ desh-e AWS-er data center ache, kachhakachhi jaygay server rakha jay.

### AWS-er poriman

AWS-e 200+ service ache. Ghabra na, tomar shobgulo shikhar dorkar nai. Ei boi-e ami DevOps-er jonno shobcheye guruttopurno 15-20 ta service niye kotha bolbo, jeta prottek DevOps job-e lagbei.

### Ei chapter e mone rakhar kotha

AWS holo Amazon-er ekta cloud service, jekhane server, storage, database — shob "bhara" neya jay, taka diye, jokhon dorkar tokhon babohar korar jonno. Nijer server kena, boshano lagena. Kharoch kome, druto shuru kora jay, ar traffic onujayi scale kora jay.

### Interview e ki jigges kore

"AWS ki, ar keno company-ra eta babohar kore?" Uttor: AWS holo Amazon-er cloud computing platform, jeta server, storage, database, network — shob "on-demand" (jokhon dorkar tokhon) bhara neyar shubidha dey. Eta company-r nijer hardware kena, boshano, manage kora-r jhamela komay, kharoch kome, ar traffic onujayi druto scale kora jay.

## Chapter 2: Cloud Computing — mul dhorona

### Cloud Computing ki

Cloud Computing mane holo, internet-er madhyome computing resource (server, storage, database) babohar kora, nijer computer-e na rekhe. "Cloud" naam ta esheche karon eta ekta abstract dhorona, tumi jano na thik kon building-e, kon computer-e tomar data ache, kintu internet diye access korte paro.

### Tin dhoroner cloud service — mone rakhar moto

IaaS (Infrastructure as a Service) — shudhu server/storage-r moto basic jinish bhara neya, baki shob (OS, software) nijei manage kora. Mone ache Docker boi theke VM? EC2 eta-i, ekta khali server dey, tumi nijer moto software boshao.

PaaS (Platform as a Service) — server-o thake, kintu OS/runtime-o ready thake, tumi shudhu code deo. Jemon AWS-er Elastic Beanstalk.

SaaS (Software as a Service) — puro software-i ready, tumi shudhu babohar koro. Jemon Gmail, ba Google Docs — kono server-er chinta-i korte hobena.

### Ekta shohoj golpo — tinta upoma

IaaS — dhoro tumi ekta khali flat bhara nile, jekhane shudhu deyal-chhad ache, furniture nije kinte hobe. PaaS — furniture-shoho flat bhara nile, tumi shudhu ese thaka shuru koro. SaaS — hotel room bhara nile, sheba-shoho shob ready, tumi shudhu babohar koro.

AWS-e amra shobcheye beshi IaaS ar kichu PaaS niye kaj korbo

DevOps kaj-e, amra shobcheye beshi EC2 (IaaS), S3 (IaaS-er moto storage), ar ECS/EKS (PaaS-er kachhakachhi, karon container manage kore dey) niye kaj korbo.

### Public, Private, ar Hybrid Cloud

Public Cloud — AWS, Azure, Google Cloud-er moto, shobar jonno khola, shared infrastructure. Private Cloud — ekta company-r nijer, alada rakha cloud,

shudhu tader jonno. Hybrid Cloud — duitar mix, kichu resource nijer data center-e, kichu public cloud-e.

Amra ei boi-e AWS (public cloud) niye kaj korbo, karon eta-i shobcheye common.

### Ei chapter e mone rakhar kotha

Cloud Computing mane internet-er madhyome computing resource babohar kora. IaaS (basic infra), PaaS (platform-o ready), SaaS (puro software ready) — tinta dhoron. AWS-e DevOps kaj-e amra shobcheye beshi IaaS ar kichu PaaS niye kaj korbo.

### Interview e ki jigges kore

"IaaS, PaaS, ar SaaS-er modhye pethok ki?" Uttor: IaaS-e shudhu basic infrastructure (server, storage) dewa hoy, OS/software nijei manage korte hoy (jemon EC2). PaaS-e platform-o ready thake, code shudhu deay lage (jemon Elastic Beanstalk). SaaS-e puro software-i ready, babohar-i korte hoy shudhu (jemon Gmail).

## Chapter 3: AWS Account banano ar Console-e prothom probesh

### AWS Account banano

aws.amazon.com e giye "Create an AWS Account" e click koro. Email, password diye account banao. Credit/debit card lagbe (verification-er jonno, kintu Free Tier-e kharoch hobena, jodi shabdhane babohar koro). Phone number diye verify koro.

### AWS Free Tier ki

AWS notun account-ke 12 mash-er jonno kichu service free diye, jate tumi shikhte paro, kharoch chara. Jemon: EC2-r ekta chhoto server (t2.micro), 750 ghonta protimash, free. S3-r 5 GB storage, free. RDS-r ekta chhoto database, free.

### Ekta boro shabdhanbani — Free Tier-o shesh hote pare

Free Tier-er ekta limit ache (jemon 750 ghonta protimash). Jodi tumi eta paar kore jao, ba jodi kono resource Free Tier-er antorbhukto na hoy, tomar bill ashbe. Tai shobshomoy shabdhan theke, ar kaj shesh hole resource delete kore dio (mone ache Terraform boi theke destroy?).

### Console-e login kora

aws.amazon.com/console e giye, email/password diye login koro. Ei "Console" holo AWS-er web interface, jekhane click kore shob service dekha-babohar kora jay.

### Console-er ekta shohoj tour

Upore, "Services" ba search bar-e, service-er naam likhle (jemon "EC2"), shorasori shei service-r page-e jaowa jay. Upor-dan-pashe, region dropdown thake (porer chapter-e bistarito), jekhane tumi dekhte paro kon region-e ekhon kaj korcho.

### Billing Alert shet kora — khub important, prothome-i koro

AWS Console-e, "Billing" e giye, "Billing preferences"-e giye, "Alert" shet koro, jate jodi bill ekta nirdishto poriman-er beshi hoye jay, tumi email pao. Eta prothom din-i shet kore rakha uchit, jate bhulei bill beshi hoye gele tumi jante paro.

### Ei chapter e mone rakhar kotha

aws.amazon.com theke account banano hoy, Free Tier-e 12 mash kichu service free thake, kintu limit paar hole bill ashe. Console-e email/password diye login kora hoy, ar billing alert shet kora prothome-i khub guruttopurno.

### Interview e ki jigges kore

"AWS Free Tier ki?" Uttor: AWS Free Tier notun account-ke 12 mash-er jonno, kichu service (jemon t2.micro EC2, 5GB S3) shimito poriman-e free babohar korte dey, jate notun user-ra shikhte pare, kharoch chara. Limit paar hole, bill ashte pare, tai shabdhane rakha uchit.

## Chapter 4: Region ar Availability Zone

### Region ki

Region holo prithibi-r ekta jayga, jekhane AWS-er data center thake. Jemon "ap-southeast-1" mane Singapore, "us-east-1" mane Virginia (USA).

### Keno onek region ache

Manush-er kachhakachhi server thakle, website druto lode hoy (mone ache Networking boi theke CDN-er dhorona?). Kono desh-er ain onujayi, data shei desh-e-i rakhte hoy (data residency), tai onek desh-e alada region lage.

### Kon region babohar korba

Tomar user kothay, shei onujayi region bebe koro. Bangladesh-er kachhakachhi user hole "ap-southeast-1" (Singapore) shohoj upay.

### Availability Zone (AZ) ki

Prottek region-er bhitore, koyekta "Availability Zone" thake — bhabo ei gulo, ekii shohor-er bhitorer alada alada building, jekhane alada bijli, alada network line ache. Jemon ap-southeast-1a, ap-southeast-1b, ap-southeast-1c.

### Keno AZ guruttopurno

Jodi ekta AZ-e shomossa hoy (jemon bijli chole gelo), arekta AZ thik moto chole. Tai important application-ke, ekta AZ-e na rekhe, koyekta AZ-e chhoriye rakha hoy — eke bole "High Availability" (mone ache Networking boi theke?).

### Ekta shohoj chobi

Region: ap-southeast-1 (Singapore) - AZ: ap-southeast-1a - AZ: ap-southeast-1b - AZ: ap-southeast-1c

Prottek AZ-e ekta kore server rakhle, ekta bondho hoye gele, baki gulo shoja cholte thakbe.

### Ei chapter e mone rakhar kotha

Region holo prithibi-r ekta jayga (jemon Singapore), jekhane AWS-er data center. Availability Zone (AZ) region-er bhitore alada alada, alada bijli/network-shoho building. Onek AZ-e resource chhoriye rakhle, High Availability paoa jay.

### Interview e ki jigges kore

"Region ar Availability Zone-er modhye pethok ki?" Uttor: Region holo ekta boro bhougolik jayga (jemon Singapore, US East). Availability Zone (AZ) region-er bhitore alada alada data center, jara alada bijli/network line babohar kore. Onek AZ-e resource chhoriye rakhle, ekta AZ-e shomossa hole-o baki gulo cholte thake — eta-i High Availability.

## Chapter 5: IAM — ke ki korte parbe

### IAM ki

IAM (Identity and Access Management) holo AWS-er system, jeta thik kore ke (ba ki) AWS-er ki ki resource-e access pabe. Mone ache Linux boi theke permission ar sudo?

### Root user — shobcheye khomotashali, kintu babohar korba na

Jokhon tumi account banale, "Root User" hishebe login korle. Ei user-er shob khomota ache, kintu eta rojkar kaj-e babohar kora bipojjonok — jodi password churi hoy, shob khoyaite pare. Best practice — root user diye shudhu ekbar shuru-r shomoy login koro, tarpor IAM diye alada user banao.

### IAM User banano

AWS Console-e "IAM" service-e giye, "Users" e giye, "Create user" e click koro. Naam dao, permission dao (porer ongsho-e dekhbo).

### IAM Policy — kon kaj korar onumoti

Policy holo ekta document, jekhane lekha thake ke ki korte parbe. Jemon "S3-te shob file dekhte parbe, kintu muchte parbena".

Ekta shohoj policy example (JSON format-e, mone ache Python boi theke JSON?)

{ "Version": "2012-10-17", "Statement": [ { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "*" } ] }

Ei policy bole — "Allow" (onumoti), "s3:GetObject" (S3-theke file porte), "Resource": "*" (jekono S3 bucket-e).

### IAM Role — user na, service-ke onumoti deya

Role ekta IAM user-er moto, kintu eta manush-ke na, AWS-er ekta service-ke deya hoy. Jemon, EC2 server-ke S3-te dhukar onumoti dite, EC2-ke ekta "Role" jog kora hoy.

### Group — onek user-ke ekshathe permission deya

Dhoro tomar team-e 5 jon developer, shobar-i ekii permission lage. Protita user-ke alada kore permission na diye, ekta "Group" banao, group-e permission dao, tarpor shob user-ke group-e jog koro.

### MFA — extra security

MFA (Multi-Factor Authentication) mane password chhara-o, ekta extra code (jemon phone-er app theke) dite hobe login korte. Eta khub important, biseshoto root user-er jonno.

### Ekta khub guruttopurno principle — Least Privilege

Least Privilege mane, ekjon user/role-ke shudhu totota-i permission dao, jotota-tar kaj-er jonno lage, ekta beshi na. Eta security-r ekta mul niyom, interview-e prai shomoy jigges hoy.

### Ei chapter e mone rakhar kotha

IAM diye AWS-e access control kora hoy. Root user shudhu shuru-r shomoy babohar koro, rojkar kaj-e IAM User banao. Policy bole ki permission, Role service-ke permission deya-r jonno, Group onek user-ke ekshathe permission deya-r jonno. Least Privilege — shudhu dorkari permission-i dao.

### Interview e ki jigges kore

"IAM User ar IAM Role-er modhye pethok ki?" Uttor: IAM User holo ekjon manush ba application-er jonno banano identity, jar nijer login credential thake. IAM Role holo permission-er ekta set, jeta ekta AWS service (jemon EC2) ke temporarily deya hoy, kono permanent credential chara. Role beshi nirapod, karon eta "assume" kora hoy, ar temporary.

## Chapter 6: AWS CLI — command diye AWS chalano

### Keno CLI lage

Etokkhon amra Console (website) diye kaj korlam. Kintu real DevOps kaj-e, script (mone ache Bash boi theke?) diye AWS-ke automatic bhabe command deya hoy, browser click na kore. Ei jonno AWS CLI (Command Line Interface).

Install kora (Linux-e)

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o
"awscliv2.zip"
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```

### Install hoyeche kina check kora

```
aws --version
```

### Credential shet kora

```
aws configure
```

Eta jigges korbe: Access Key ID, Secret Access Key, Default region name, Output format. Ei Access Key ar Secret Key, IAM-e giye, tomar user-er jonno banano jay ("Security credentials" tab-e).

### Ekta shohoj CLI command

```
aws s3 ls
```

Ei command tomar shob S3 bucket-er talika dekhabe.

```
aws ec2 describe-instances
```

Ei command tomar shob EC2 server-er tottho dekhabe.

### Keno CLI real DevOps kaj-e eto guruttopurno

Mone ache CI/CD boi theke? Amra dekhechilam GitHub Actions-e aws command babohar kore, deployment automate kora hoy. Bash script-e (mone ache Bash boi theke?) o AWS CLI command diye, automation script likha hoy. Terraform-o (mone ache?) bhitore AWS CLI-r moto credential babohar kore.

### Ei chapter e mone rakhar kotha

AWS CLI diye, browser click na kore, command diye AWS-ke chalano jay. aws configure diye credential shet kora hoy, tarpor aws s3 ls-er moto command diye kaj kora jay. Eta script-e (Bash, CI/CD) automation-er jonno khub babohar hoy.

### Interview e ki jigges kore

"AWS CLI keno babohar kora hoy, Console thakteo?" Uttor: CLI diye script/automation-e (Bash, CI/CD pipeline) AWS-ke command deya jay, manually click na kore. Eta repeatable, druto, ar automation-er jonno essential, jekhane Console shudhu manual, ekbar-ekbar kaj-er jonno bhalo.

## Chapter 7: EC2 — nijer server banano

### EC2 ki

EC2 (Elastic Compute Cloud) holo AWS-er "server bhara deya" service. Mone ache Docker boi theke VM? EC2 holo AWS-e ekta Virtual Machine bhara neya.

### EC2 Instance banano — Console diye

AWS Console-e "EC2" e giye, "Launch Instance" e click koro. Naam dao. AMI (Amazon Machine Image) bebe koro — eta bole kon OS diye server shuru hobe (jemon Ubuntu, Amazon Linux). Instance Type bebe koro — koto shoktishali server (jemon t2.micro, Free Tier-er jonno). Key Pair banao — eta diye pore SSH kore dhukba (mone ache Networking boi theke SSH?). Security Group shet koro (porer chapter-e bistarito). "Launch Instance" e click koro.

### AMI ki, bistarito

AMI holo ekta "template", jekhane OS, ar kichu pre-installed software thake. Mone ache Docker boi theke Image? AMI-o similar dhorona, kintu EC2 server-er jonno.

### Instance Type ki

Instance Type bole server koto shoktishali (koto CPU, koto RAM). Common gulo: t2.micro — Free Tier, chhoto kaj-er jonno. t2.medium — ektu boro kaj-er jonno. m5.large — production-grade kaj-er jonno.

### Key Pair — SSH-r jonno chabi

EC2 banar shomoy, ekta ".pem" file download hobe. Eta diye tumi pore SSH kore server-e dhukba (mone ache Networking boi theke ssh -i?):

```
ssh -i mykey.pem ubuntu@<server-ip>
```

Ekta shabdhanbani — .pem file harale, notun server chhara upay nai (prai)

Ei file-ta khub shabdhane rakho, harale ba muche gele, purono server-e dhoka onek jhamela hoye jay.

### CLI diye EC2 banano

```
aws ec2 run-instances --image-id ami-0abcdef1234567890 --instance-typet2.micro --key-name mykey
```

Ei command Console-e click kora shob kaj-i ekta line-e kore fele.

### Ei chapter e mone rakhar kotha

EC2 holo AWS-er server bhara deya service. AMI diye OS/template bebe kora hoy, Instance Type diye server-er shoktishalita bebe kora hoy, Key Pair diye SSH-r jonno chabi banano hoy. CLI diye o EC2 banano jay, script-e automate korar jonno.

### Interview e ki jigges kore

"EC2 ki, ar AMI ki?" Uttor: EC2 (Elastic Compute Cloud) holo AWS-er virtual server bhara deya service. AMI (Amazon Machine Image) holo ekta template, jekhane OS ar kichu software pre-installed thake, jeta diye EC2 instance shuru kora hoy.

## Chapter 8: EC2-r shathe kaj kora, bistarito

Instance-e SSH kore dhoka (mone ache Networking boi theke?)

```
ssh -i mykey.pem ubuntu@52.63.12.34
```

### Instance stop, start, terminate kora

Console-e ba CLI-e:

```
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 start-instances --instance-ids i-0123456789abcdef0
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

### Stop ar Terminate-er pethok — khub important

Stop — server bondho hoy, kintu data (EBS volume-e, porer chapter) thake, abar start korle fire ashe. Kharoch — CPU-r jonno kharoch bondho, kintu storage-er kharoch cholte thake.

Terminate — server puropuri muche fela hoy, data-o (jodi na volume-ke alada rakha thake) muche jay. Eta ferot ashena.

User Data — server shuru howar shomoy automatic script chalano

EC2 banar shomoy, "User Data" field-e ekta script (mone ache Bash boi theke?) deya jay, jeta server shuru hoyar shomoy-e automatic chalbe:

```
#!/bin/bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
```

Ei script, server shuru hole, nijei nginx install kore chalu kore fele, kono manual kaj chara.

### Elastic IP — sthir IP address

Mone ache Networking boi theke Public IP? EC2-r default public IP, server stop-start korle bodle jay. Jodi tomar shobshomoy ekii IP lage, "Elastic IP" nite hoy, jeta sthir thake.

### Tag — server-ke chena-r jonno naam deya

Mone ache Terraform boi theke tags? EC2-o Console/CLI diye tag deya jay, jate onek server-er modhye chena jay kon-ta ki kaj-er.

### Ei chapter e mone rakhar kotha

Stop mane server bondho, data thake, abar chalano jay. Terminate mane puropuri muche fela, ferot ashena. User Data diye server shuru howar shomoy automatic script chalano jay. Elastic IP diye sthir IP address rakha jay.

### Interview e ki jigges kore

"EC2 instance stop kora ar terminate kora-r modhye pethok ki?" Uttor: Stop korle instance bondho hoy kintu tar data (EBS) thake, abar start korle fire ashe, shudhu CPU-r kharoch bondho hoy. Terminate korle instance-ta puropuri muche jay, ferot ashena, jodi na alada kore volume rakha hoy.

## Chapter 9: EBS — EC2-r storage

### EBS ki

EBS (Elastic Block Store) holo EC2-r "hard disk". Mone ache Docker boi theke Volume? EBS-o similar — eta EC2-r data rakhe, alada bhabe, jate EC2 bondho/notun hole-o data thake.

### EC2 banar shomoy, EBS automatic jog hoy

Jokhon tumi EC2 banao, ekta default EBS volume already jog thake, jekhane OS ar tomar file thake.

### Alada EBS volume jog kora

Kokhono kokhono, extra storage lage, alada kore ekta EBS volume banano jay, ar EC2-r shathe jog kora jay:

```
aws ec2 create-volume --availability-zone ap-southeast-1a --size 20
--volume-type gp3
```

Ei command, 20 GB-r ekta notun volume banabe.

### EBS Snapshot — backup neya

Snapshot holo EBS volume-er ekta "photo", ekta nirdishto shomoy-e. Jodi kono karone EBS-er data noshto hoy, snapshot theke abar restore kora jay.

```
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 --description
"Backup nilam"
```

### Ekta shohoj golpo

Bhabo, EC2 holo tomar computer, ar EBS holo tar hard disk. Snapshot holo, ekta nirdishto shomoy-e, oi hard disk-er puro ekta copy tule rakha, jate pore dorkar hole, notun ekta disk-e restore kora jay.

EBS-r dhoron gulo (bistarito jantei hobena, dharona rakho)

gp3 — general purpose, shobcheye common, beshirbhag kaj-er jonno bhalo. io2 — khub druto, database-er moto guruttopurno kaj-er jonno.

### Ei chapter e mone rakhar kotha

EBS holo EC2-r "hard disk", jekhane data rakha hoy. EC2 banar shomoy default EBS thake, dorkar hole aro jog kora jay. Snapshot diye EBS-er backup neya jay, jate data noshto hole restore kora jay.

### Interview e ki jigges kore

"EBS Snapshot ki, ar keno lage?" Uttor: EBS Snapshot holo ekta EBS volume-er, ekta nirdishto shomoy-er backup/copy. Jodi kono karone volume-er data noshto hoy ba muche jay, snapshot theke abar notun volume-e restore kora jay. Eta regular backup strategy-r ekta mul upadan.

## Chapter 10: VPC — nijer private network

### Mone ache Networking boi theke VPC?

Networking boi-e amra bistarito VPC dekhechilam. Ei chapter-e ami shudhu mone koriye debo, ar Console-e kibhabe banano hoy dekhabo, karon VPC AWS-er network-er hridoy.

### VPC ki, chhoto kore mone koriye deya

VPC holo AWS-er bhitore tomar nijer private network. Ete CIDR (network-er shize), subnet (public/private), Internet Gateway, NAT Gateway, Route Table — shob thake (mone ache Networking boi theke bistarito?).

### Console diye VPC banano

AWS Console-e "VPC" e giye, "Create VPC" e click koro. IPv4 CIDR block dao (jemon 10.0.0.0/16). Naam dao.

### Subnet banano

"Subnets" e giye "Create subnet" e click koro. VPC bebe koro, Availability Zone bebe koro (mone ache Chapter 4?), CIDR dao (jemon 10.0.1.0/24).

### Internet Gateway jog kora

"Internet Gateways" e giye, notun ekta banao, tarpor VPC-r shathe "Attach" koro.

### Route Table thik kora

"Route Tables" e giye, public subnet-er route table-e, "0.0.0.0/0" (mane shob internet traffic) ke Internet Gateway-r dike point koro.

### Default VPC — AWS nijei ekta diye

Prottek AWS account-e, ekta "Default VPC" already thake, jate tumi shorasori-i EC2 banate paro, kono VPC nijei na banie. Kintu real production kaj-e, nijer custom VPC banano best practice, security ar organization-er jonno.

### Ei chapter e mone rakhar kotha

VPC AWS-e nijer private network banar jonno. Console-e VPC, Subnet, Internet Gateway, Route Table — protyekta step diye banano jay. Default VPC already thake, kintu production-e custom VPC banano bhalo practice. (Bistarito bujhte, Networking boi dekho.)

### Interview e ki jigges kore

"Default VPC ar Custom VPC-r modhye pethok ki?" Uttor: Default VPC AWS nijei protyek account-e ready diye rakhe, shohoj-e shuru korar jonno, shudhu ekta public subnet-shoho basic setup. Custom VPC nijer hate banano hoy, jate CIDR, subnet-er shongkha, security — shob nijer moto kore control kora jay, production-grade setup-er jonno.

## Chapter 11: Security Group ar NACL, bistarito

### Mone ache Networking boi theke?

Ei duita ami Networking boi-e bistarito dekhiyechi. Ekhane chhoto kore mone koriye debo, ar Console-e kibhabe kaj kora hoy dekhabo.

### Security Group — EC2-r firewall

Console-e "Security Groups" e giye, "Create security group" e click koro. Naam dao. "Inbound rules" e giye, jemon "SSH, port 22, Source: My IP" jog koro (jate shudhu tomar IP theke SSH kora jay). "Outbound rules" shadharonoto default-i "shob allow" thake.

### EC2 banar shomoy Security Group bebe kora

EC2 "Launch Instance" korar shomoy, "Security Group" section-e, ager banano security group bebe kora jay, ba notun banano jay.

### Ekta shohoj example — web server-er jonno Security Group

`Inbound: Port 22 (SSH)` — shudhu tomar IP theke. Port 80 (HTTP) — shobar theke. Port 443 (HTTPS) — shobar theke.

### NACL — subnet-level firewall

Console-e "Network ACLs" e giye dekha jay, VPC-r subnet-gulor jonno kon NACL lagano ache. Mone ache Networking boi theke, NACL stateless ar Security Group stateful?

### Ei chapter e mone rakhar kotha

Security Group EC2-r nijer firewall (stateful), NACL subnet-level firewall (stateless). Console-e Security Group-e Inbound/Outbound rule diye, kon port-e kar-theke traffic dhukbe thik kora hoy. (Bistarito bujhte, Networking boi dekho.)

### Interview e ki jigges kore

"Ekta production web server-er jonno, Security Group-e ki ki rule rakhba?" Uttor: SSH (port 22) shudhu nijer/office-er IP theke, HTTP (port 80) ar HTTPS (port 443) shobar-jonno khola (jate shobai website dekhte pare), ar baki shob port bondho, jate attack surface kom thake.

## Chapter 12: S3 — file rakhar jayga

### Mone ache Python boi theke S3?

Python boi-e amra boto3 diye S3-e file upload kora dekhechilam. Ekhon amra Console diye, ar bistarito bujhbo.

### S3 ki

S3 (Simple Storage Service) holo AWS-er file rakhar jayga. Eta "object storage" — mane, file gulo "object" hishebe rakha hoy, ekta traditional hard disk-er moto na, kintu function similar.

### Bucket ki

Bucket holo S3-r "top-level folder", jekhane tumi file rakho. Bucket-er naam globally unique hote hoy — mane, prithibi-r kono S3 user, ekii naam-er bucket dutobar banate parbena.

### Console diye Bucket banano

AWS Console-e "S3" e giye, "Create bucket" e click koro. Naam dao (unique hote hobe). Region bebe koro.

### File upload kora

Bucket-e giye, "Upload" e click kore, file bebe koro.

### Public ba Private rakha

Default-e, notun bucket "Private" thake, mane shudhu tumi (ba onumoti-prapto keu) dekhte parbe. Jodi website-er static file (jemon image) rakhte cha, jeta shobar-i dorkar, "Public" korte hoy, kintu shabdhane, karon bhul kore sensitive data public korle boro shomossa.

### Keno DevOps-e S3 eto babohar hoy

Backup rakha — mone ache Bash boi theke backup script? Website-er static file (image, CSS, JS) rakha ar dewa. Log file rakha (mone ache CloudWatch, porer chapter?). Terraform-er state file rakha (mone ache Terraform boi theke?).

### Ei chapter e mone rakhar kotha

S3 holo AWS-er "object storage", file rakhar jonno. Bucket holo file rakhar jayga, naam globally unique hote hoy. Default-e private thake, dorkar hole public kora jay (shabdhane).

### Interview e ki jigges kore

"S3 bucket-er naam globally unique keno rakhte hoy?" Uttor: Karon S3-er naming system worldwide shared — S3 URL-e (jemon bucketname.s3.amazonaws.com) bucket-er naam-i unique identifier hishebe kaj kore, tai duito bucket-er ekii naam thakle, S3 bujhtE parbena kon bucket-er kotha.

## Chapter 13: S3-r bistarito babohar

### Storage Class — kharoch bachanor upay

`S3-e onek dhoron-er "storage class" ache, kharoch onujayi: Standard` — beshi babohar hoya file-er jonno, druto access. Infrequent Access — kom babohar hoya file, kintu tobuo dorkar hole druto lage. Glacier — khub kom access hoya, purono backup-er jonno, khub shosta, kintu access korte shomoy lage (ghonta lagte pare).

### Versioning — file-er purono version rakha

Mone ache Git boi theke commit history? S3-e "Versioning" on korle, ekii file-er notun version upload korle, purono version-o thake, muche jay na. Eta khub kajer, jodi bhul kore file overwrite hoye jay.

### Lifecycle Policy — automatic purono file shorano

Dhoro tomar log file 30 din por-i r dorkar nai, shudhu record-er jonno rakhte cha, kom kharoch-e. "Lifecycle Policy" diye eta automatic kora jay — "30 din por, Standard theke Glacier-e sore jak".

### CLI diye S3 babohar kora

```
aws s3 cp myfile.txt s3://my-bucket/
```

```
aws s3 ls s3://my-bucket/
```

```
aws s3 rm s3://my-bucket/myfile.txt
```

### Static Website Hosting — S3 diye website-o chalano jay

S3-e ekta simple feature ache, jekhane tumi HTML/CSS file rekhe, shorasori ekta website hosting korte paro, kono server chara-i.

### Ei chapter e mone rakhar kotha

Storage Class diye kharoch bachano jay (Standard, Infrequent Access, Glacier). Versioning diye purono file-er version rakha jay. Lifecycle Policy diye automatic purono file, shosta storage-e sorano jay. S3 diye shorasori static website-o hosting kora jay.

### Interview e ki jigges kore

"S3-e Lifecycle Policy ki, ar keno babohar kora hoy?" Uttor: Lifecycle Policy diye, ekta rule banano jay jeta bole, nirdishto shomoy por, file-ke ekta shosta storage class-e (jemon Glacier) automatic sorie deya hobe, ba muche fela hobe. Eta kharoch bachanor ekta shohoj, automatic upay.

## Chapter 14: RDS — managed database

### Mone ache Python boi theke MySQL/PostgreSQL?

Python boi-e amra shikhechilam kibhabe MySQL/PostgreSQL-er shathe code diye connect kora hoy. Kintu database-ta kothay chole, ke setup kore, backup neya — ei shob AWS-e RDS diye shohoj hoy.

### RDS ki

RDS (Relational Database Service) holo AWS-er "managed" database service. Mane, tumi nijei database software install-manage na kore, AWS eta kore dey — patch update, backup, ityadi.

### RDS-e ki ki database paoa jay

MySQL, PostgreSQL, MariaDB, ar Amazon-er nijer Aurora (ektu aro shoktishali version).

### Console diye RDS banano

AWS Console-e "RDS" e giye, "Create database" e click koro. Engine bebe koro (jemon PostgreSQL). Instance size bebe koro (Free Tier-e ekta chhoto size ache). Username/Password shet koro.

### RDS ar shorasori EC2-e database chalanor pethok

`EC2-e database` — tumi nijei install, patch, backup, replication — shob manage koro.

`RDS` — AWS eta shob-i kore dey, tumi shudhu database babohar koro, connection string diye.

### Keno RDS DevOps kaj-e onek jaygay babohar hoy

Kom kaj — backup, patch, ityadi manual korte hoy na. Reliable — AWS automatic backup rakhe, ar shomossa hole automatic notun instance-e switch korte pare (Multi-AZ feature).

Connection kora, Python theke (mone ache?)

import psycopg2

```
conn = psycopg2.connect(
host="mydb.xxxxx.ap-southeast-1.rds.amazonaws.com",
user="admin",
password="yourpassword",
dbname="mydb"
)
```

### Ei chapter e mone rakhar kotha

RDS holo AWS-er managed database service, jekhane backup, patch — shob AWS nijei kore. MySQL, PostgreSQL — bibhinno dhoron-er database paoa jay. EC2-e nijer database chalale, shob nijeke manage korte hoy, RDS-e kom kaj.

### Interview e ki jigges kore

"RDS keno babohar korba, EC2-e database install korar bodole?" Uttor: RDS "managed" service, tai backup, patching, replication — shob AWS nijei kore, jeta manual DevOps kaj kome. Eta reliable-o beshi, karon Multi-AZ deployment diye, ekta database instance fail korle, automatic backup instance-e switch hoy.

## Chapter 15: Load Balancer ar Auto Scaling

### Mone ache Networking boi theke Load Balancer?

Networking boi-e amra ALB (Layer 7) ar NLB (Layer 4) dekhechilam. AWS-e Load Balancer setup kora, ar Auto Scaling-er shathe jog kora ekhon dekhbo.

### Console diye Load Balancer banano

AWS Console-e "EC2" e giye, bam pashe "Load Balancers" e giye, "Create Load Balancer" e click koro. "Application Load Balancer" bebe koro (mone ache ALB, Layer 7, HTTP-r jonno?). VPC/subnet bebe koro. "Target Group" banao — ei ta bole load balancer kon EC2 server-gulor modhye traffic bhag korbe.

### Auto Scaling Group ki

Mone ache Kubernetes boi theke Horizontal Pod Autoscaler? Auto Scaling Group (ASG) EC2-r jonno ei-i kaj kore — traffic onujayi, server-er shongkha nijei bariye-komay.

### Console diye Auto Scaling Group banano

"Launch Template" banao — kon AMI, instance type, shob bole dey, protyek notun server ei template diye banabe. "Auto Scaling Group" banao — minimum, maximum, ar desired instance shongkha dao.

### Ekta shohoj example

minimum: 2 maximum: 10 desired: 3

Ei shet-e, shobshomoy kom-pokkhe 2 ta, beshi-holeo 10 ta server thakbe, ar shurute 3 ta server diye shuru korbe.

### Scaling Policy — kokhon bariye-komabe, thik kora

CPU usage 70%-er beshi hole, notun server jog koro. CPU usage 30%-er kom hole, ekta server komiye dao.

### Load Balancer + Auto Scaling — ekshathe kibhabe kaj kore

Load Balancer traffic-ke shob server-er modhye bhag kore. Auto Scaling Group dekhe traffic beshi holo kina, notun server banay. Notun server automatic Load Balancer-er Target Group-e jog hoye jay, traffic pete shuru kore.

### Ei chapter e mone rakhar kotha

Load Balancer traffic-ke shob server-er modhye bhag kore. Auto Scaling Group traffic onujayi, server-er shongkha automatic bariye-komay, minimum-maximum-desired shongkha diye control kora. Duita ekshathe, high availability ar efficient kharoch dey.

### Interview e ki jigges kore

"Load Balancer ar Auto Scaling Group kibhabe ekshathe kaj kore?" Uttor: Load Balancer, asha traffic-ke onek EC2 server-er modhye bhag kore. Auto Scaling Group, traffic ba CPU usage dekhe, dorkar hole notun server banay ba komay. Notun banano server automatic Load Balancer-er target hoye jay, tai traffic thik moto shob server-e bhag hoy, shobshomoy.

## Chapter 16: Route 53 — DNS

### Mone ache Networking boi theke DNS?

Networking boi-e amra DNS-er mul dhorona shikhechilam. AWS-er nijer DNS service-er naam Route 53.

### Route 53 ki

Route 53 holo AWS-er DNS service, jeta diye tumi tomar domain (jemon myapp.com) ke, thik server-er IP-r shathe jog koro.

### Console diye "Hosted Zone" banano

AWS Console-e "Route 53" e giye, "Hosted zones" e giye, "Create hosted zone" e click koro. Domain naam dao.

### A Record jog kora

Mone ache Networking boi theke A record? "Create record" e giye, "A" record bebe kore, IP address dao, jekhane domain-ta point korbe.

### Ekta shohoj example

myapp.com -> 52.63.12.34 (ekta EC2 server-er IP)

### Load Balancer-er shathe jog kora — Alias record

Jodi ekta Load Balancer-er shathe domain jog korte cha (mane IP na, karon Load Balancer-er IP bodlate pare), "Alias" record babohar kora hoy, jeta shorasori Load Balancer-ke point kore.

### Health Check — Route 53-r ekta feature

Route 53 niyomito check korte pare, tomar server "up" ache kina. Jodi na thake, tumi shathe shathe alert pete paro (mone ache Monitoring boi theke Alertmanager?).

### Ei chapter e mone rakhar kotha

Route 53 AWS-er DNS service, domain-ke IP/Load Balancer-er shathe jog kore. A record diye IP, Alias record diye Load Balancer point kora hoy. Health Check diye server-er obostha check kora jay.

### Interview e ki jigges kore

"Route 53 ki, ar keno lage?" Uttor: Route 53 AWS-er managed DNS service, jeta domain naam (jemon myapp.com) ke IP address ba Load Balancer-er shathe jog kore, jate user domain type korle thik server-e pouche. Eta health check-o kore, server down thakle notify korte pare.

## Chapter 17: CloudWatch — AWS-er nijer monitoring

### Mone ache Monitoring boi theke Prometheus/Grafana?

Amra Prometheus ar Grafana shikhechilam, jeta shudhu AWS-er jonno na, jekono jayga-r monitoring-er jonno babohar hoy. CloudWatch holo AWS-er nijer, built-in monitoring service, jeta AWS resource-er jonno already ready thake, kono alada shetup chara-i.

### CloudWatch ki dekhay

EC2-r CPU usage, network traffic (mone ache Monitoring boi theke Metric?). RDS-r database connection, storage. Lambda-r (porer chapter) run-korar shomoy, error.

### Console-e CloudWatch dekha

AWS Console-e "CloudWatch" e giye, "Metrics" e giye, kon service-er metric dekhte cha bebe koro.

CloudWatch Alarm — Alertmanager-er moto (mone ache?)

"Alarms" e giye, "Create alarm" e click koro. Metric bebe koro (jemon CPU Utilization). Threshold dao (jemon 80%-er beshi). Notification (email) shet koro.

### Ekta shohoj example — CPU beshi hole alert

Metric: CPUUtilization Threshold: > 80% for 5 minutes Action: Send email

### CloudWatch Logs — application-er log rakha

Mone ache Bash boi theke log file? CloudWatch Logs-e, EC2/Lambda-r application-er log automatic pathano jay, jate ekii jayga theke shob log dekha jay.

### CloudWatch ar Prometheus/Grafana — kokhon konta

CloudWatch — AWS-er nijer resource-er jonno khub shohoj, alada shetup lagena. Prometheus/Grafana — beshi flexible, custom metric, multi-cloud, ba onek beshi detailed dashboard lagle bhalo.

Beshirbhag company duitai babohar kore, alada alada kaj-e.

### Ei chapter e mone rakhar kotha

CloudWatch AWS-er built-in monitoring, alada shetup chara-i EC2, RDS, Lambda-r metric dekhay. CloudWatch Alarm diye threshold paar hole notification pathano jay. CloudWatch Logs-e application-er log rakha jay.

### Interview e ki jigges kore

"CloudWatch ar Prometheus/Grafana-r modhye kokhon konta babohar korba?" Uttor: CloudWatch, AWS-er nijer resource-er jonno already-integrated, shohoj shetup — choto-medium project-e ba shudhu AWS-focused monitoring-e bhalo. Prometheus/Grafana beshi customizable, multi-cloud/on-premise-o support kore,

ar boro company-te detailed custom dashboard lagle beshi babohar hoy.

## Chapter 18: ECR — Docker image rakhar jayga

### Mone ache Docker boi theke ECR?

Docker boi-e amra ECR-er chhoto poricoy peyechilam. Ekhon bistarito dekhbo.

### ECR ki

ECR (Elastic Container Registry) holo AWS-er private Docker image registry. Mone ache Docker boi theke Docker Hub? ECR similar, kintu private, ar AWS-er service-gulor (ECS, EKS) shathe khub bhalo mile jay.

### Console diye Repository banano

AWS Console-e "ECR" e giye, "Create repository" e click koro. Naam dao.

CLI diye login, tag, push kora (mone ache Docker boi theke bistarito?)

```
aws ecr get-login-password --region ap-southeast-1 | docker login --username
AWS --password-stdin 123456789.dkr.ecr.ap-southeast-1.amazonaws.com
```

```
docker tag myapp:1.0 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:1.0
```

```
docker push 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:1.0
```

### Image Scanning — security check

ECR-e "Scan on push" on korle, image push korar shomoy, AWS automatic vulnerability check kore (mone ache Docker boi theke Security chapter?).

### Ei chapter e mone rakhar kotha

ECR AWS-er private Docker image registry, ECS/EKS-er shathe bhalo mile. docker login, docker tag, docker push diye kaj kora hoy. Image scanning diye push korar shomoy security check kora jay.

### Interview e ki jigges kore

"ECR ar Docker Hub-er modhye pethok ki?" Uttor: Docker Hub public registry, onek open-source image free-e paoa jay. ECR AWS-er private registry, company-r nijer image nirapode rakhar jonno, ar AWS-er ECS/EKS-er shathe khub shohoj-e integrate hoy, alada authentication setup onek shomoy lagena.

## Chapter 19: ECS — Docker container chalano

### Mone ache Docker boi theke ECS?

Docker boi-e amra ECS-er basic dhorona dekhechilam. Ekhon Console diye kibhabe banano hoy dekhbo.

### ECS-er mul teen ta jinish, mone koriye deya

Task Definition — kon image, koto CPU/memory, kon port. Task — ekbar chalu kora Task Definition. Service — Task-ke shobshomoy chalu rakhar dayitto neya.

### Console diye Task Definition banano

AWS Console-e "ECS" e giye, "Task Definitions" e giye, "Create new Task Definition" e click koro. ECR theke image URL dao. CPU/memory dao. Port dao.

### Cluster banano

"Clusters" e giye, "Create Cluster" e click koro. "Fargate" bebe koro (mone ache Docker boi theke, server manage korte hoyna?).

### Service banano

Task Definition-theke, "Create Service" e click koro. Koyta task (copy) cholbe, dao. Load Balancer jog koro (mone ache Chapter 15?).

### Ekta shohoj flow, shob mile

Docker image build koro -> ECR-e push koro -> ECS Task Definition banao, shei image diye -> ECS Cluster-e Service chalao, Fargate diye -> Load Balancer jog koro, jate internet theke access kora jay.

### Ei chapter e mone rakhar kotha

ECS-e Task Definition (blueprint), Task (running instance), Service (shobshomoy chalu rakha) — ei tinta mul dhorona. Fargate diye server manage korte hoyna. Load Balancer jog kore internet-theke access kora hoy.

### Interview e ki jigges kore

"ECS Fargate ki, ar keno babohar kora hoy?" Uttor: Fargate ECS-er ekta launch type, jekhane tumi shorasori EC2 server manage korte hoyna — tumi shudhu bolo koto CPU/memory lagbe container-er jonno, AWS nijei server manage kore. Eta shikhar ar choto-medium project-er jonno onek shohoj, server management-er chinta korte hoyna.

## Chapter 20: EKS — Kubernetes AWS-e

### Mone ache Kubernetes boi theke EKS?

Kubernetes boi-e amra EKS-er chhoto poricoy peyechilam. Ei ta ei boi-er shobcheye guruttopurno chapter-gulor ekta, karon EKS AWS ar Kubernetes-er milon, ar modern DevOps job-e khub-i common.

### EKS ki

EKS (Elastic Kubernetes Service) holo AWS-er managed Kubernetes service. Mone ache Kubernetes boi theke Control Plane ar Worker Node? EKS-e, AWS Control

`Plane-er dayitto nay` — server boshano, patch, high-availability — shob AWS kore. Tumi shudhu Worker Node ar application niye kaj koro.

### ECS ar EKS — abar mone koriye deya

`ECS` — AWS-er nijer, shohoj system, kom flexible, kintu shikhte-manage korte shohoj. EKS — Kubernetes babohar kore, industry-standard, aro shoktishali, kintu shekha ar manage kora ektu kothin.

### Keno onek company EKS bebe kore

Kubernetes multi-cloud (AWS, Azure, Google Cloud-e ekii moto kaj kore), tai company-r "vendor lock-in" (ekii cloud-e atke thaka) er bhoy kome. Kubernetes-er bishal community, onek ready-made tool (mone ache Helm, Monitoring boi theke?). Job market-e, Kubernetes/EKS-er experience khub value kora hoy.

### Keno choto project-e ECS-i jotheshto

EKS shekha ar manage kora onek beshi complex. Choto-medium project-e, ECS-i shohoj-e kaj hoye jay, biseshoto Fargate diye.

### Ei chapter e mone rakhar kotha

EKS AWS-er managed Kubernetes service, Control Plane AWS manage kore. ECS shohoj, kom flexible; EKS complex, kintu industry-standard ar multi-cloud-friendly. Boro company-te EKS beshi babohar hoy, choto project-e ECS-i onek shomoy jotheshto.

### Interview e ki jigges kore

"EKS ar ECS-er modhye kokhon konta bebe korba?" Uttor: Choto-medium project, druto shuru, kom complexity lagle ECS (biseshoto Fargate) bhalo. Multi-cloud strategy, industry-standard tooling, boro-scale, complex orchestration lagle EKS bebe kora hoy, karon eta Kubernetes-er upor base kora, jeta shob cloud-e portable.

## Chapter 21: EKS-r bistarito shetup

`eksctl` — EKS banar shobcheye shohoj tool

Mone ache Terraform boi theke eksctl-er chhoto naam? eksctl holo ekta command-line tool, jeta diye EKS cluster ekta command-e banano jay.

```
eksctl install kora
```

```
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
```

### EKS Cluster banano

```
eksctl create cluster --name my-cluster --region ap-southeast-1
--nodegroup-name my-nodes --node-type t3.medium --nodes 2
```

Ei ekta command, AWS-e ekta puro EKS cluster banabe, Control Plane, Worker Node-shoho. Eta shomoy nite pare (15-20 minute-er moto).

kubectl-ke EKS-er shathe jog kora (mone ache Kubernetes boi theke?)

```
aws eks update-kubeconfig --name my-cluster --region ap-southeast-1
```

Ei command-er por, shadharon kubectl command (mone ache?) diyei EKS-er shathe kaj kora jay:

```
kubectl get nodes
kubectl get pods
```

Application deploy kora EKS-e (mone ache Kubernetes boi theke YAML?)

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Node Group ki

Node Group holo EKS-er Worker Node-gulor ekta group. eksctl create cluster command-e, --nodegroup-name diye ei-i banano hoyeche.

### Fargate Profile — EKS-e-o server chara chalano jay

Mone ache ECS Fargate? EKS-eo, "Fargate Profile" babohar kore, Worker Node manually manage na kore, container chalano jay.

### ALB Ingress Controller — EKS-er Load Balancer jog kora

Mone ache Kubernetes boi theke Service? EKS-e, "ALB Ingress Controller" install kore, Kubernetes Service-ke, AWS-er Application Load Balancer-er shathe automatically jog kora jay, jate internet theke access kora jay.

### Cluster muche fela, kaj shesh hole

```
eksctl delete cluster --name my-cluster --region ap-southeast-1
```

### Ekta boro shabdhanbani — EKS-er kharoch

EKS Control Plane-er nijer-i ekta hourly kharoch ache (Free Tier-e o na), plus Worker Node-er kharoch alada. Tai shikhar shomoy, kaj shesh hole shathe shathe delete kore fela guruttopurno.

### Ei chapter e mone rakhar kotha

eksctl diye ekta command-e EKS cluster banano jay. aws eks update-kubeconfig diye kubectl-ke jog kora hoy, tarpor shadharon kubectl command-i babohar kora jay. EKS-o Fargate support kore. Kaj shesh hole eksctl delete cluster diye kharoch bachao.

### Interview e ki jigges kore

"EKS cluster kibhabe banabe ar tar shathe kibhabe connect korba?" Uttor: eksctl create cluster command diye ekta cluster banano jay, jeta Control Plane ar Worker Node shob shetup kore. Tarpor aws eks update-kubeconfig diye, kubectl-ke shei cluster-er shathe jog kora hoy, tarpor shadharon kubectl command (get pods, apply -f) diyei kaj kora jay.

## Chapter 22: Lambda — server chara code chalano

### Lambda ki

Lambda holo AWS-er "serverless" service. Mane, tumi kono server (EC2) banao na, shudhu code deo, ar shei code, ekta ghotona (event) hole, AWS nijei chalay.

### Ekta shohoj golpo

Bhabo, EC2 holo ekta shobshomoy khola dokan, jekhane tumi bhara dicho, customer thakuk ba na thakuk. Lambda holo — kono customer ashle-i, "duty-e" ekta lok ashe, kaj kore, tarpor chole jay, tomar taka lage shudhu shei shomoy-tuku-r jonno.

Ekta shohoj Lambda function (Python-e, mone ache Python boi theke?)

def lambda_handler(event, context): print("Ekta notun file S3-e upload hoyeche") return { 'statusCode': 200, 'body': 'Success' }

### Console diye Lambda banano

AWS Console-e "Lambda" e giye, "Create function" e click koro. Runtime bebe koro (jemon Python 3.12). Code likho ba upload koro.

### Trigger — kokhon Lambda cholbe

Lambda nijei kichu korena, jotokkhon na kono "trigger" hoy. Common trigger: S3-e notun file upload hole. API Gateway diye, ekta URL-e request ashle. CloudWatch-e, nirdishto shomoye (mone ache Bash boi theke cron?).

### Keno DevOps-e Lambda kajer

Choto automation script (jemon, S3-e file ashle, resize kora). Scheduled task (jemon, protidin rat-e purono log file check kora). Kharoch — kaj na thakle, ekdom-i kharoch nai, EC2-r moto shobshomoy chalu rakhar dorkar nai.

### Ei chapter e mone rakhar kotha

Lambda holo serverless — kono server na banie-i, code chalano jay, ekta "trigger" hole. Trigger S3 upload, API request, ba scheduled time hote pare. Kharoch shudhu run-howar shomoy-er jonno-i hoy, EC2-r moto 24/7 na.

### Interview e ki jigges kore

"Lambda ar EC2-r modhye pethok ki?" Uttor: EC2 ekta shobshomoy chalu thaka server, jar jonno shobshomoy kharoch hoy, chahida thakuk ba na thakuk. Lambda serverless — code shudhu ekta "trigger" hole run hoy, ar run howar shomoy-tuku-r jonno-i kharoch hoy, choto, event-based kaj-er jonno khub efficient.

## Chapter 23: CloudFormation — AWS-er nijer IaC

### Mone ache Terraform boi theke IaC?

Terraform boi-e amra shikhechilam, Infrastructure as Code mane infrastructure-ke code hishebe rakha. CloudFormation holo AWS-er nijer IaC tool, Terraform-er moto-i kaj kore, kintu shudhu AWS-er jonno.

### Terraform ar CloudFormation-er pethok

Terraform — multi-cloud (AWS, Azure, GCP shob-e kaj kore), HashiCorp company banaieche. CloudFormation — shudhu AWS-er jonno, Amazon nijei banaieche, AWS-er notun feature-gulo-r shathe druto compatible hoy.

Ekta shohoj CloudFormation template (YAML-e, mone ache?)

```
Resources:
MyBucket:
Type: AWS::S3::Bucket
Properties:
BucketName: amar-cloudformation-bucket-12345
```

Ei template, ekta S3 bucket banabe.

### Chalanor upay

```
aws cloudformation create-stack --stack-name my-stack --template-bodyfile://template.yaml
```

### Keno amra Terraform beshi shikhlam, CloudFormation na

Job market-e Terraform beshi popular, multi-cloud shikkha company-r jonno flexible. Kintu kono company jodi shudhu AWS-i babohar kore, ar AWS-er notun feature druto lagbe, tara CloudFormation bebe korte pare. Dutai jana, ekta bhalo extra shokti.

### Ei chapter e mone rakhar kotha

CloudFormation AWS-er nijer IaC tool, Terraform-er moto kaj kore, kintu shudhu AWS-er jonno. Terraform multi-cloud, industry-e beshi popular, kintu

CloudFormation-o jana bhalo, biseshoto shudhu-AWS company-te.

### Interview e ki jigges kore

"Terraform ar CloudFormation-er modhye pethok ki?" Uttor: CloudFormation AWS-er nijer IaC tool, shudhu AWS-er jonno kaj kore, AWS-er notun feature-er shathe druto compatible hoy. Terraform multi-cloud (AWS, Azure, GCP), HashiCorp-er banano, industry-e beshi popular, karon company-ke ekii tool diye onek cloud manage korte dey.

## Chapter 24: Cost — kharoch niyontron kora

### Keno cost management guruttopurno

AWS-e bhul kore server chalu rekhe delle, ba boro instance babohar korle, bill onek beshi hoye jete pare. DevOps engineer-er kaj-er ekta boro ongsho, kharoch-o niyontron kora.

### AWS Cost Explorer — kharoch dekhar tool

AWS Console-e "Cost Explorer" e giye, dekha jay kon service-e koto kharoch hocche, mash-onujayi.

### Budget shet kora

AWS Console-e "Budgets" e giye, ekta monthly limit shet koro. Jodi shei limit-er kachhakachhi jao, email alert pabe (mone ache Chapter 3-e billing alert-o dekhechilam?).

### Kharoch bachanor common upay

Babohar na-hoya EC2/RDS instance bondho ba muche felo, biseshoto shikhar por (mone ache Terraform-er destroy?). Free Tier-er shima mone rekhe, tar modhye thako. Reserved Instance ba Savings Plan — jodi shobshomoy ekta server lagbe, age theke commit korle, kharoch onek kome jay. S3-e Lifecycle Policy (mone ache Chapter 13?) babohar kore, purono file shosta storage-e sorao. Right-sizing — beshi shoktishali (ar kharoch-shapekkho) instance na bebe kore, dorkar onujayi choto instance bebe koro.

### Ekta shohoj tips — "tag" diye kharoch track kora

Mone ache Terraform boi theke tags? Prottek resource-e, kon project/team-er kharoch, seta bujhar jonno tag deya bhalo obhyash. Eta Cost Explorer-e, kharoch team/project onujayi bhag kore dekhte shahajjo kore.

### Ei chapter e mone rakhar kotha

Cost Explorer diye kharoch dekha, Budget diye limit shet kora hoy. Babohar na-hoya resource bondho/muche fela, right-sizing, ar Reserved Instance-er moto upay diye kharoch kome. Tag diye kharoch track kora jay.

### Interview e ki jigges kore

"AWS-e kharoch kibhabe niyontron rakhba?" Uttor: Cost Explorer diye niyomito kharoch check kora, Budget shet kore alert nawa, babohar na-hoya resource (EC2, RDS) bondho/muche fela, S3-e Lifecycle Policy babohar kora, right-sizing (dorkar onujayi instance type bebe kora), ar shobshomoy-lagbe-emon resource-e Reserved Instance bebe kora.

## Chapter 25: Shomossa hole ki korba

### EC2-e SSH korte na parle

Security Group-e port 22 khola ache kina check koro. Key Pair (.pem file) thik ache kina check koro. Instance "running" obostha-y ache kina Console-e dekho.

### Website access hocchena

Security Group-e port 80/443 khola ache kina check koro (mone ache Networking/Docker boi theke?). Load Balancer thik moto configure kora ache kina dekho. Route 53-e DNS thik jayga-y point korche kina check koro (mone ache Chapter 16?).

### Bill hotath beshi hoye gele

Cost Explorer-e giye, kon service-e beshi kharoch hocche dekho. Babohar na-hoya EC2/RDS cholche kina check koro.

### CloudWatch Alarm ashche na

Alarm-er threshold thik ache kina check koro. Notification (email) thik shet kora ache kina dekho.

Terraform/CloudFormation apply fail korle (mone ache Terraform boi theke?)

Permission (IAM) thik ache kina check koro — script-er user/role-er shei kaj-er onumoti ache kina. Resource limit (jemon koyta VPC ekta account-e banano jay, tar shima) paar hoye geche kina dekho.

### Ekta shohoj troubleshooting habit

AWS-e kono shomossa hole, prothome Console-e giye, resource-er "Status" ar "Events"/"Logs" dekho (mone ache CloudWatch Logs?). Onek shomoy error message-i shorasori bole dey ki bhul hoyeche.

### Ei chapter e mone rakhar kotha

SSH shomossa hole Security Group ar Key Pair check koro. Website access shomossa hole Security Group, Load Balancer, Route 53 check koro. Bill beshi hole Cost Explorer dekho. Terraform/CloudFormation fail korle IAM permission check koro.

### Interview e ki jigges kore

"Tomar deploy kora website access hocchena, kibhabe debug korba?" Uttor: Prothome check korbo Security Group-e thik port (80/443) khola ache kina. Tarpor EC2/ECS/EKS instance "running" ache kina dekhbo. Load Balancer thik target-e traffic pathacche kina check korbo. Sheshe Route 53-e DNS thik server/load-balancer-ke point korche kina dekhbo.

## Chapter 26: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Ekta VPC, EC2 web server, S3 bucket, ar CloudWatch alarm banabo, real-world AWS setup-er practice korar jonno.

Step 1 — VPC ar Subnet banao (mone ache Networking/Terraform boi theke?)

Console-e giye, ekta VPC banao (10.0.0.0/16), ekta public subnet (10.0.1.0/24), Internet Gateway jog koro.

### Step 2 — Security Group banao

SSH (port 22, nijer IP theke) ar HTTP (port 80, shobar theke) allow koro.

### Step 3 — EC2 Instance banao

Ubuntu AMI, t2.micro, User Data-te ekta script (mone ache Chapter 8?) dao:

```
#!/bin/bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
```

### Step 4 — S3 Bucket banao

Ekta bucket banao, backup rakhar jonno.

### Step 5 — CloudWatch Alarm shet koro

EC2-r CPU Utilization-er upor, 80%-er beshi hole email alert shet koro (mone ache Chapter 17?).

### Step 6 — Test koro

Server-er public IP diye browser-e giye, nginx-er default page dekho. SSH kore server-e dhuko, dekho thik cholche kina.

### Step 7 — Billing dekho

Cost Explorer-e giye, ekhon porjonto koto kharoch hoyeche dekho (Free Tier-e thakle, 0-er kachhakachhi thakar kotha).

### Step 8 — Poriskar koro, kharoch bachate

Kaj shesh hole, EC2 terminate koro, S3 bucket muche felo.

### Ki shikhle ei project theke

`VPC, Security Group, EC2` — shob ekshathe kibhabe kaj kore. User Data diye automatic setup kibhabe hoy. CloudWatch diye monitoring/alert kibhabe kaj kore. Billing/Cost Explorer kibhabe check kora hoy.

### Ei project ke resume e kibhabe dekhabe

"Deployed a web server on AWS EC2 within a custom VPC, configured Security Groups following least-privilege principles, and set up CloudWatch alarms for proactive monitoring." — erokom ekta line, screenshot ba GitHub-e Terraform code-er link shoho — eta interview-e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta VPC, EC2, S3, ar CloudWatch alarm banao, shob ekshathe. Ei ekta project-e shob important AWS dhorona ekshathe practice hobe. Kaj shesh hole shobshomoy resource muche felo, kharoch bachate.

## Chapter 27: Interview er proshno

### Shobcheye common proshno gulo

"AWS ki?" — Amazon-er cloud computing platform, jekhane server, storage, database "on-demand" bhara neya jay.

"EC2 ki?" — AWS-er virtual server bhara deya service.

"S3 ki?" — AWS-er object storage service, file rakhar jonno.

"IAM ki?" — AWS-er access control system, ke ki korte parbe thik kore.

"VPC ki?" — AWS-er bhitore nijer private network.

"RDS ki?" — AWS-er managed database service.

`"ECS ar EKS-er pethok ki?"` — ECS shohoj, AWS-er nijer container service; EKS Kubernetes babohar kore, complex kintu industry-standard.

"Lambda ki?" — Serverless, code shudhu event hole run hoy, server manage korte hoyna.

"Load Balancer keno lage?" — Traffic-ke onek server-er modhye bhag korar jonno, high availability-r jonno.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "IAM-e Least Privilege babohar kori, jate ekjon user/service-er, tar kaj-er jonno je-tuku

dorkar, shudhu shei-tuku access thake, extra kono khomota na thake" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ekta boro tips — real project dekhao

Interview-e, prottek proshno-r uttor-e, jodi paro nijer Chapter 26-er project-er kotha jog koro — "amar ekta project-e ami erokom-i korechilam" — eta tomake alada kore dekhabe.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — EC2, S3, IAM, VPC, RDS, ECS vs EKS, Lambda, Load Balancer. Shudhu uttor na, "keno" o bolo, ar nijer project-er reference dao.

## Shesh Kotha

Obhinondon. Tumi ekhon AWS-er shob guruttopurno service, shohoj bhashay, bistarito shikhe felecho.

### Tumi ekhon ki ki paro

IAM diye access control korte paro. EC2-e server banate ar manage korte paro. VPC diye nijer network banate paro. S3-e file rakhte ar manage korte paro. RDS diye database chalate paro. Load Balancer ar Auto Scaling babohar korte paro. Route 53 diye DNS manage korte paro. CloudWatch diye monitoring korte paro. ECR/ECS diye Docker container chalate paro. EKS diye Kubernetes AWS-e chalate paro. Lambda diye serverless kaj korte paro. Cost track ar niyontron korte paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, Terraform, Monitoring, ar AWS — shob shikhe felecho. Ei shob mile ekta shompurno, shokto DevOps engineer-er toolkit, junior/entry-level role-er jonno khub bhalo ekta bhitti. Ekhon shomoy — ei shob knowledge-ke, real project-e (prottek boi-er sheshe-r project-gulo) hate-kolome ekshathe joRa lagie, ekta boro portfolio project banano, GitHub-e rakha, resume-e tule dhora, ar interview-er jonno prostuti neya.

### Shobcheye boro kotha

Chapter 26-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na. Ar kaj shesh hole, shobshomoy resource delete korte bhulba na, kharoch bachate.

Tumi parba. Lege thako.
