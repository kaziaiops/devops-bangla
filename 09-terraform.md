# Terraform for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Networking, Docker, Git, CI/CD, Kubernetes, ar Bash Scripting shikhecho. Darun, tumi onek durot esheche. Ekhon amra Terraform shikhbo — eta diye AWS-er shob jinish (server, network, shob) "code" likhe banano jay, hate kore AWS Console-e click na kore.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Terraform jinish ta ki

### Ekta shohoj golpo

Dhoro tumi ekta bari banate chao. Duita upay ache. Prothom upay — tumi shorasori giye, ekta ekta kore init, brick lagao, deyal tulo, kono naksha chara, mone-mone. Dwitiyo upay — tumi age ekta naksha (blueprint) banao,

jekhane lekha thake koyta room, kon jaygay ki, koto boro. Tarpor ei naksha dekhe, mistri ra bari banay.

Naksha thakle ki shubidha? Jodi bari-ta bhenge o jay, ba arekta erokom bari banate hoy, tumi shudhu naksha-ta abar babohar korte paro. Ar naksha dekhle jekeu bujhbe bari-ta kemon hobe, na dekhe o.

AWS-e server, network banano-o thik ei rokom. Tumi AWS Console-e giye, click kore kore shorasori banate paro (prothom upay). Ba tumi ekta file-e lekhte paro, "amar ekta erokom server lagbe, erokom network lagbe" — ei naksha-ta diye Terraform nijei shob banie debe (dwitiyo upay).

Terraform ei dwitiyo upay-ta-i kore. Eta ekta tool jeta diye tumi cloud-er (jemon AWS) resource gulo, code hishebe likhe, banate paro.

### Keno eta eto important

`Mone ache Kubernetes boi theke YAML file? Terraform-o thik shei rokom` — tumi ekta file-e lekho ki lagbe, ar Terraform shei onujayi banie dey. Ekbar likhle, sheta abar babohar kora jay, Git-e (mone ache Git boi theke?) rakha jay, ar team-er shobai dekhte pare ki banano hoyeche.

### Ei chapter e mone rakhar kotha

Terraform ekta tool jeta diye cloud resource (server, network) code hishebe likhe banano jay, hate kore Console-e click na kore. Eta ekta naksha-r moto, jeta abar babohar kora jay, ar shobai dekhte pare.

### Interview e ki jigges kore

"Terraform ki?" Uttor: Terraform ekta Infrastructure as Code (IaC) tool, jeta diye cloud resource (jemon AWS-er server, network) ekta text file-e likhe, automatic bhabe banano jay, hate kore Console-e click na kore.

## Chapter 2: Infrastructure as Code — mul dhorona

### Infrastructure as Code (IaC) ki

IaC mane holo — infrastructure (server, network, database — shob) ke code hishebe rakha, thik jemon software code rakha hoy.

### Purono upay (manual) e ki shomossa hoto

Dhoro tumi AWS Console-e giye, hate kore ekta server banale. Kaj shesh. Kintu 6 mash pore, jodi keu jigges kore "ei server ta kibhabe banano hoyeche?", ba jodi arekta thik erokom server dorkar hoy — tumi mone korte parba na thik ki ki setting diyechile. Ar jodi bhul kore mucheo fela, abar shob hate kore korte hobe.

### IaC-e ki shubidha

Reproducible — ekbar code likhle, jotobar iccha, thik ekii rokom server banano jay. Track kora jay — code Git-e (mone ache Git boi theke?) thake, ke ki change korlo dekha jay. Document hoye jay — code-i dekhale bujha jay ki ache, alada kore lekha lage na. Druto — 50 ta server banate hate kore ek ghonta lagle, code diye 5 minute-e hoye jay.

### Ekta shohoj comparison

Manual — AWS Console-e giye, 10 ta click kore ekta server banano, protibar-i notun kore.

IaC (Terraform) — ekta file-e lekha, "amar ekta server lagbe, erokom shize-r", ar terraform apply likhle, shei server-ta automatic tairi hoye jay, jotobar iccha.

### Keno DevOps job-e IaC eto guruttopurno

`Boro company-e, hajar hajar server, network` — shob hate kore manage kora oshomvob. Prottek DevOps job posting-e Terraform-er naam thake, karon eta bina industry-standard tool infrastructure manage korar jonno.

### Ei chapter e mone rakhar kotha

Infrastructure as Code (IaC) mane infrastructure-ke code hishebe rakha, hate kore click na kore. Eta reproducible, track kora jay, ar druto. Terraform ei IaC-er shobcheye popular tool.

### Interview e ki jigges kore

"Infrastructure as Code (IaC) ki, ar keno guruttopurno?" Uttor: IaC mane cloud infrastructure (server, network) ke text file-e code hishebe likha, manual click na kore. Eta infrastructure ke reproducible, track-jogyo, ar druto banay, ar team-er shobai dekhte pare ki ache.

## Chapter 3: Terraform install kora

Install kora (Linux e)

Terraform download korte, ei command gulo dao:

```
sudo apt update
sudo apt install -y gnupg software-properties-common
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o
/usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg]
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee
/etc/apt/sources.list.d/hashicorp.list
sudo apt update
sudo apt install terraform
```

### Install hoyeche kina check kora

```
terraform version
```

Eta likhle Terraform-er version dekhabe, thik moto install hoye thakle.

### AWS-er shathe jog kora

Terraform-ke AWS-e kaj korar jonno, AWS credential lage (mone ache Python boi theke boto3 chapter?). Shohoj upay holo AWS CLI diye configure kora:

```
aws configure
```

Eta tomake AWS Access Key ar Secret Key jigges korbe.

### Ekta shohoj folder banano

Terraform kaj korar jonno, ekta alada folder banano bhalo:

```
mkdir myterraform
cd myterraform
```

### Ei chapter e mone rakhar kotha

Terraform install korte apt install terraform diye korte hoy. terraform version diye check kora hoy. AWS-er shathe kaj korte, aws configure diye credential shet korte hoy age theke.

### Interview e ki jigges kore

"Terraform-ke AWS-er shathe kaj korte ki lagbe?" Uttor: AWS credential (Access Key, Secret Key) lagbe, jeta aws configure diye shet kora jay, ba Terraform-er provider block-e shorasori deya jay (kintu eta nirapod na, environment variable ba AWS CLI diye kora bhalo).

## Chapter 4: Prothom Terraform file

### File-er extension

Terraform file-er naam .tf diye shesh hoy, jemon main.tf. Ekta folder-e onek .tf file thakte pare, Terraform shobgulo ekshathe pore.

### Ekta shohoj file banano

main.tf file banao, bhitore likho:

```
terraform {
required_providers {
aws = {
source = "hashicorp/aws"
version = "~> 5.0"
}
}
}
```

```
provider "aws" {
region = "ap-southeast-1"
}
```

### Protita ongsho ki mane

`terraform { ... }` — Terraform-ke bole "ei provider-ta lagbe, ei version-er kachhakachhi".

`provider "aws" { ... }` — bole "AWS babohar korbo, ei region-e (ap-southeast-1 mane Singapore)".

### Keno provider dorkar

Mone ache Python boi theke import? Thik shei rokom, Terraform-ke bolte hobe "kon cloud-er shathe kotha bolbe" — eta-i provider. AWS chhara-o Azure, Google Cloud-er provider ache, kintu amra AWS shikhbo, karon tomar guide-o AWS-centric.

### Ei chapter e mone rakhar kotha

Terraform file .tf extension-e thake. terraform { } block-e provider ki lagbe bola hoy. provider "aws" { } block-e AWS babohar korar shetting deya hoy, jemon region.

### Interview e ki jigges kore

"Terraform file-er extension ki, ar provider block ki kore?" Uttor: Terraform file .tf extension-e thake. provider block Terraform-ke bole kon cloud (AWS, Azure, ityadi) babohar korbe, ar kon region-e resource banabe.

## Chapter 5: Provider — kon cloud babohar korbe

### Provider-ke aro bhalo kore bujha

Provider holo ekta "plugin" jeta Terraform-ke shekhay kibhabe ekta nirdishto cloud (AWS, Azure, GCP) ba service-er shathe kotha bolte hoy. Prottek cloud-er nijer provider ache.

### AWS provider — amra ja babohar korbo

```
provider "aws" {
region = "ap-southeast-1"
}
```

Multiple region babohar kora (advanced, dharona rakhle hobe)

Kokhono kokhono ekta project-e duita region babohar korte hoy. Terraform-e eta "alias" diye kora hoy:

```
provider "aws" {
region = "ap-southeast-1"
```

```
}
```

```
provider "aws" {
alias = "us"
region = "us-east-1"
}
```

Ekhon shudhu prothom, main provider-ta niye kaj korbo, alias porer dhap-e dorkar hole shikhba.

### Provider install kora

Prothom bar terraform init (porer chapter-e dekhbo) chalale, Terraform nijei AWS provider-ke download kore ane, tomake kichu alada kore korte hobena.

### Ei chapter e mone rakhar kotha

Provider ekta "plugin" jeta Terraform-ke shekhay kibhabe ekta cloud-er shathe kotha bolte hoy. AWS provider-e region deya hoy, jekhane resource banano hobe. terraform init command-e provider automatic download hoy.

### Interview e ki jigges kore

"Provider ki?" Uttor: Provider holo Terraform-er ekta plugin, jeta ekta nirdishto cloud (jemon AWS, Azure) ba service-er shathe kotha bolar niyom jane. Provider block-e region ar credential-shomporkito shetting deya hoy.

## Chapter 6: Resource — ki banabe

### Resource ki

Resource holo ashol jinish ja tumi banate chao — ekta server, ekta network, ekta storage bucket. provider bole "kon cloud", resource bole "ki banabo".

### Ekta shohoj resource — S3 bucket

Mone ache Python boi theke S3? Ekta S3 bucket banano khub shohoj, tai eta diye shuru kori:

```
resource "aws_s3_bucket" "my_bucket" {
bucket = "amar-prothom-terraform-bucket-12345"
}
```

### Protita ongsho ki mane

`resource` — bole "ekta resource banabo".

`"aws_s3_bucket"` — resource-er dhoron, mane ei ta ekta S3 bucket.

`"my_bucket"` — eta amar dewa ekta naam, Terraform-er bhitore ei resource ta chena jabe ei naam diye (shorasori AWS-e ei naam jabena, eta shudhu Terraform-er nijer jonno).

`bucket = "..."` — ashol bucket-er naam, jeta AWS-e dekha jabe. Ei naam-ta unique hote hobe, tai ekhane ekta random shongkha jog kora hoyeche.

### Resource-er format mone rakhar upay

```
resource "resource-r-dhoron" "amar-deya-naam" {
shetting1 = "mul1"
shetting2 = "mul2"
}
```

### Ekta bhalo obhyash — comment likha

```
# Ei bucket-ta backup file rakhar jonno
resource "aws_s3_bucket" "backup_bucket" {
bucket = "amar-backup-bucket-12345"
}
```

```
# diye Bash script-er moto comment likha jay (mone ache Bash boi theke?).
```

### Ei chapter e mone rakhar kotha

Resource holo ashol cloud jinish ja tumi banate chao (server, bucket, network). resource "dhoron" "naam" { shetting } format-e likha hoy. Resource-er dhoron (jemon aws_s3_bucket) Terraform-ke bole ki banabe.

### Interview e ki jigges kore

"Terraform-e resource block ki?" Uttor: Resource block ashol cloud infrastructure define kore, jemon ekta server ba storage bucket. Format: resource "resource_type" "naam" { configuration }. resource_type bole ki dhoroner jinish banano hobe.

## Chapter 7: init, plan, apply — tinta mul command

Ei tinta command Terraform-er hridoy. Bhalo kore mone rakho.

```
terraform init — shuru kora
```

```
terraform init
```

Ei command-ta prottek notun project-e ekbar chalate hoy. Eta provider (jemon AWS) download kore, ar Terraform-ke shuru korar jonno prostut kore. Eta chalale, .terraform naam ekta lukano folder banabe, jekhane provider rakha thakbe.

`terraform plan` — ki hobe age theke dekha

```
terraform plan
```

Ei command-ta bole "jodi ami apply kori, tahole ki ki tairi hobe, ki ki bodlabe" — kintu ashole kichu banabena, shudhu dekhabe. Eta khub kajer, karon apply korar age tumi jante paro ki ghotbe.

```
terraform apply — ashole banano
```

```
terraform apply
```

Ei command-ta ashol kaj kore — Terraform ja plan korche, seta AWS-e ashole tairi kore. Chalanor por, Terraform ekbar jigges korbe "yes" bolo kina, tarpor kaj shuru korbe. tumi likhbe yes ar Enter chapbe.

### Tinta command-er order

Prothome terraform init (ekbar, project shuru korar shomoy). Tarpor terraform plan (dekhar jonno). Tarpor terraform apply (banar jonno). Notun kono change korle, abar plan ar apply korte hoy.

### Ekta shohoj example, shuru theke shesh

```
terraform init
terraform plan
terraform apply
```

Prothom command provider ready kore. Dwitiyo command dekhay ki hobe. Tritiyo command ashole banay.

### Ei chapter e mone rakhar kotha

terraform init diye project shuru kora hoy, provider download hoy. terraform plan diye ki hobe age theke dekha jay, kichu banano hoy na. terraform apply diye ashol resource banano hoy.

### Interview e ki jigges kore

"terraform plan ar terraform apply-er modhye pethok ki?" Uttor: terraform plan shudhu dekhay ki ki resource tairi/bodol/mucha hobe, ashole kichu korena. terraform apply ashol kaj kore, plan-e ja dekhano hoyeche, sheta bastobe banay.

## Chapter 8: Variable — mul bar bar na likha

### Shomossa ta ki

Dhoro tomar main.tf file-e region "ap-southeast-1" onek jaygay lekha ache. Jodi tumi region bodlate cha, protita jaygay giye bodlate hobe. Eta jhamela.

### Shomadhan — Variable

Mone ache Bash boi ba Python boi theke variable? Terraform-eo variable ache — ekbar mul shet kora, jotobar iccha babohar kora.

variables.tf file banano

```
variable "region" {
default = "ap-southeast-1"
}
```

```
variable "bucket_name" {
default = "amar-terraform-bucket-12345"
}
```

### Variable babohar kora main.tf-e

```
provider "aws" {
region = var.region
}
```

```
resource "aws_s3_bucket" "my_bucket" {
bucket = var.bucket_name
}
```

var.region ki mane — var. mane "ei variable-ta babohar koro", ar region shei variable-er naam.

### Variable-e default na diye, run-korar shomoy deya

```
variable "region" {
description = "AWS region jekhane resource banabe"
}
```

Ekhon terraform apply command dile, Terraform nijei jigges korbe "region-er mul ki dibe?".

`terraform.tfvars file` — shob mul ekshathe rakha

Onek variable thakle, shob mul ekta file-e rakha jay:

```
region = "ap-southeast-1"
bucket_name = "amar-terraform-bucket-12345"
```

Ei file-er naam terraform.tfvars, ar Terraform eta automatic khuje pay, apply korar shomoy.

### Ei chapter e mone rakhar kotha

Variable diye mul bar bar na likhe, ekbar shet kore, var.naam diye jekhane iccha babohar kora jay. terraform.tfvars file-e shob mul ekshathe rakha jay, Terraform automatic pore.

### Interview e ki jigges kore

"Terraform-e variable keno babohar kora hoy?" Uttor: Variable diye ekta mul (jemon region, bucket naam) ekbar define kore, code-er onek jaygay babohar kora jay, na likhe bar bar. Eta code-ke shohoj-e change-jogyo kore, ar duplicate lekha bad dey.

## Chapter 9: Output — banano jinish-er tottho dekha

### Output ki

Jokhon Terraform ekta resource banay (jemon ekta server), sheta-r kichu tottho (jemon IP address) thake, jeta tumi dekhte cha. Output diye eta dekha jay.

### Ekta shohoj example

```
output "bucket_name" {
value = aws_s3_bucket.my_bucket.bucket
}
```

aws_s3_bucket.my_bucket.bucket ki mane — resource-er "dhoron.naam" diye, tar bhitorer "bucket" naam-er tottho ta nao.

apply korar por output dekha

```
terraform apply
```

Ei command shesh hole, output-e likha jinish gulo screen-e dekhabe.

### Onno shomoy output dekhte

```
terraform output
```

Ei command diye, apply na kore-o, age r banano resource-er output dekha jay.

### Ekta real DevOps example — server-er IP dekha

```
output "server_ip" {
value = aws_instance.web_server.public_ip
}
```

Ei output "web_server" naam-er EC2 resource-er "public_ip" (mone ache Networking boi theke Public IP?) ta dekhabe, jate apply korar por-i tumi jante paro server-e kibhabe connect korba.

### Ei chapter e mone rakhar kotha

Output diye banano resource-er tottho (jemon IP address, bucket naam) dekha jay. output "naam" { value = resource.dhoron.resource_naam.field } format-e likha hoy. terraform output diye je-kono shomoy dekha jay.

### Interview e ki jigges kore

"Terraform-e output block ki kore?" Uttor: Output block, banano resource-er kono tottho (jemon server-er IP address) baire dekhay, jate apply korar por-i tumi shei tottho jante paro, alada kore AWS Console-e na giye.

## Chapter 10: State file — Terraform kibhabe mone rakhe

### Shomossa ta ki

Dhoro tumi terraform apply diye ekta server banale. Ekhon tumi shei server-ta bodlate ba muche felte cha. Terraform kibhabe janbe kon server-ta age banano

hoyeche?

### Shomadhan — State file

Terraform ekta chhoto file rakhe, naam terraform.tfstate, jekhane lekha thake — Terraform ki ki banano hoyeche, ar tader ekhon obostha ki. Ei file-ta Terraform-er "smriti" (memory).

### State file kotha keno khub important

Jokhon tumi terraform plan ba terraform apply chalao, Terraform state file dekhe bujhe — "ei resource ta age hoyeche, notun kore banate hobena", ba "ei resource-ta plan-e ache kintu state-e nai, mane notun banate hobe".

### Ekta shabdhanbani

State file-ta kokhono hate diye bodlano ba muche fela uchit na. Jodi state file harie jay, Terraform bhule jabe ki banano hoyeche, ar bhul kore duplicate resource banate pare, ba age r resource-ke "harano" bhabte pare.

### Team kaj-e state file kothay rakha uchit

Choto kaj-e, state file nijer computer-e thakle chole. Kintu team kaj-e, shobai-ke ekii state file dekhte hobe, tai eta shadharonoto S3 bucket-e (mone ache?) rakha hoy, ekta shared jaygay, jate shobai ekii "smriti" babohar kore. Eke bole "remote state".

Ekta shohoj example — remote state (dharona, bistarito porer kaj)

```
terraform {
backend "s3" {
bucket = "amar-terraform-state-bucket"
key = "myproject/terraform.tfstate"
region = "ap-southeast-1"
}
}
```

### Ei chapter e mone rakhar kotha

State file (terraform.tfstate) Terraform-er "smriti", jekhane ki banano hoyeche mone rakha thake. Eta hate diye bodlano uchit na. Team kaj-e, state file S3 (ba erokom shared jaygay) rakha hoy, jate shobai ekii state dekhe.

### Interview e ki jigges kore

"Terraform state file ki, ar keno guruttopurno?" Uttor: State file Terraform-er "smriti", jekhane current infrastructure-er obostha rakha thake — ki banano hoyeche, tader configuration ki. Terraform ei file dekhe bujhe je notun kaj korte hobe naki age r resource-e change korte hobe. Team kaj-e eta shared jaygay (jemon S3) rakha hoy, jate shobai ekii state dekhe.

## Chapter 11: EC2 server banano

### Mone ache Networking ar Docker boi theke EC2?

Ekhon amra ashol kaj korbo — Terraform diye ekta AWS EC2 server (mone ache Networking boi theke, ekta VM) banabo.

### Ekta shohoj EC2 resource

```
resource "aws_instance" "web_server" {
ami = "ami-0abcdef1234567890"
instance_type = "t2.micro"
```

```
tags = {
Name = "amar-prothom-terraform-server"
}
}
```

### Protita ongsho ki mane

ami — kon "template" theke server banabe (mone ache Docker boi theke Image-er dhorona? EC2-r "ami" ektu shei rokom, kintu shorborer jonno). Ei ami ID AWS-er region onujayi alada hoy, tai actual kaj korar age shorik AWS Console theke shothik ami ID nite hobe.

`instance_type` — server koto shoktishali hobe. t2.micro chhoto, kom kharoch, notun shikhoker jonno bhalo (AWS-er "free tier"-e o thake).

tags — server-ke ekta naam deya, jate AWS Console-e o easily chena jay.

### Variable diye aro shundor kore likha

```
variable "ami_id" {
default = "ami-0abcdef1234567890"
}
```

```
variable "instance_type" {
default = "t2.micro"
}
```

```
resource "aws_instance" "web_server" {
ami = var.ami_id
instance_type = var.instance_type
```

```
tags = {
Name = "amar-prothom-terraform-server"
}
}
```

### Server-er IP dekhar jonno output jog kora

```
output "server_public_ip" {
value = aws_instance.web_server.public_ip
}
```

### Ei kaj-ta ekshathe chalano

```
terraform init
terraform plan
terraform apply
```

apply shesh hole, output-e server-er IP dekhabe, ar shei IP diye SSH kore (mone ache Networking boi theke SSH?) dhoka jay.

### Ei chapter e mone rakhar kotha

aws_instance resource diye EC2 server banano hoy. ami diye template, instance_type diye server-er shize thik kora hoy. output diye server-er IP dekha jay, apply korar por.

### Interview e ki jigges kore

"Terraform diye EC2 instance kibhabe banabe?" Uttor: aws_instance resource babohar kore, jekhane ami (kon image) ar instance_type (koto shoktishali) deya hoy. terraform apply chalale, resource ta ashole tairi hoy, ar output diye server-er IP dekha jay.

## Chapter 12: VPC banano

### Mone ache Networking boi theke VPC?

Networking boi-e amra shikhechilam, VPC holo AWS-er bhitore nijer private network. Ekhon Terraform diye eta banabo.

### Ekta shohoj VPC resource

```
resource "aws_vpc" "my_vpc" {
cidr_block = "10.0.0.0/16"
```

```
tags = {
Name = "amar-terraform-vpc"
}
}
```

`cidr_block` — mone ache Networking boi theke CIDR? Eta bole VPC-te koto IP address thakbe.

### Subnet banano

```
resource "aws_subnet" "public_subnet" {
vpc_id = aws_vpc.my_vpc.id
cidr_block = "10.0.1.0/24"
```

```
tags = {
Name = "amar-public-subnet"
}
}
```

vpc_id = aws_vpc.my_vpc.id ki mane — eta bole "ei subnet ta, upor-e banano my_vpc-er bhitore thakbe". aws_vpc.my_vpc.id mane "my_vpc naam-er VPC resource-er ID ta nao".

### Ekta guruttopurno dhorona — resource eke oporer shathe jora

Lokkho koro, subnet-er vpc_id-e amra shorasori VPC-er ID lekhini, tar bodole aws_vpc.my_vpc.id likhechi. Eta Terraform-ke bole "prothome VPC banao, tarpor shei VPC-er ID diye subnet banao" — order ta Terraform nijei bujhe fele, code dekhei.

### Internet Gateway jog kora

```
resource "aws_internet_gateway" "my_igw" {
vpc_id = aws_vpc.my_vpc.id
```

```
tags = {
Name = "amar-igw"
}
}
```

Mone ache Networking boi theke Internet Gateway? Eta VPC-ke internet-er shathe jog kore.

### Ei chapter e mone rakhar kotha

aws_vpc diye VPC, aws_subnet diye subnet, aws_internet_gateway diye Internet Gateway banano hoy. Ekta resource arekta-r shathe jog korte, shorasori ID na likhe, resource.dhoron.naam.id format babohar kora hoy, Terraform nijei order bujhe fele.

### Interview e ki jigges kore

"Terraform-e ekta resource, arekta resource-er upor kibhabe nirbhor kore?" Uttor: Ekta resource-er attribute (jemon aws_vpc.my_vpc.id) arekta resource-er configuration-e reference dile, Terraform bujhe jay prothom resource-ta age banate hobe, tarpor dwitiyo-ta. Eta ekta dependency banay, ja porer chapter-e aro bistarito dekhbo.

## Chapter 13: Dependency — ekta jinish arekta-r upor nirbhor kora

### Dependency ki

Mone ache CI/CD boi theke needs: (mone ache pipeline-er order)? Terraform-eo, kokhono kokhono ekta resource, arekta resource banano na hoya porjonto shuru hotei parbena — eta-i dependency.

### Implicit Dependency — Terraform nijei bujhe

Ager chapter-e amra dekhechi, jokhon ekta resource, arekta resource-er attribute (jemon aws_vpc.my_vpc.id) babohar kore, Terraform nijei bujhe fele order-ta. Eke bole "implicit" (na bola, kintu bujha jay) dependency.

### Explicit Dependency — shorasori bole deya

Kokhono kokhono duita resource-er modhye shorasori kono attribute-er shomporko nai, kintu tobuo tumi chao ekta age hok, arekta pore. Tokhon depends_on babohar kora hoy:

```
resource "aws_instance" "web_server" {
ami = var.ami_id
instance_type = var.instance_type
```

```
depends_on = [aws_internet_gateway.my_igw]
}
```

Ei depends_on = [aws_internet_gateway.my_igw] bole — "web_server banar age, my_igw shesh hote hobe", even jodi kono shorasori attribute-er shomporko na thake.

Terraform Graph — dependency dekha (advanced, dharona)

```
terraform graph
```

Ei command diye, ekta chobi (graph) dekhano jay, kon resource kar upor nirbhor kore, kintu eta dekhte alada tool lage. Ekhon shudhu ei command-ta ache eta jene rakho.

### Keno dependency bujha guruttopurno

Jodi Terraform bhul order-e resource banay (jemon subnet age, VPC pore), eta fail korbe, karon subnet-er jonno VPC age theke lagbe. Terraform ei order-ta nijei thik kore, jodi tumi code-e resource gulo eke oporer shathe reference korao, thik jemon amra VPC-Subnet-IGW korechilam.

### Ei chapter e mone rakhar kotha

Implicit dependency hoy jokhon ekta resource, arekta-r attribute reference kore — Terraform nijei order bujhe. Explicit dependency (depends_on) babohar kora hoy jokhon shorasori kono attribute-shomporko nai, kintu order thik rakha lage.

### Interview e ki jigges kore

"Terraform-e implicit ar explicit dependency-er modhye pethok ki?" Uttor: Implicit dependency automatic hoy, jokhon ekta resource arekta-r attribute (jemon ID) reference kore. Explicit dependency depends_on diye manually bola hoy, jokhon duita resource-er modhye shorasori kono attribute-shomporko nai, kintu order thik thakte hobe.

## Chapter 14: Change kora ar Destroy kora

### Ekta resource-er configuration bodlano

Dhoro tumi tomar t2.micro server-ke, ekta boro shize-e (jemon t2.small) bodlate cha.

```
resource "aws_instance" "web_server" {
ami = var.ami_id
instance_type = "t2.small"
}
```

Ekhon shudhu:

```
terraform plan
```

Terraform dekhabe "ei server-ta bodlate hobe" (ba kichu khetre, purono ta muche notun banate hobe, resource dhoron onujayi). Tarpor:

```
terraform apply
```

Kaj hoye jabe.

```
terraform destroy — shob muche fela
```

Jokhon tomar ar dorkar nai (jemon shikhar por), tumi shob resource ekbare muche felte paro:

```
terraform destroy
```

Eta jigges korbe "shotti muchte cha?", yes likhle, Terraform-er banano shob resource AWS theke muche felbe.

### Keno destroy khub important shikhar shomoy

AWS-e server chalu rakhle kharoch hoy, ghonta ghonta dhore. Shikhar por, terraform destroy diye shob muche felle, aar kharoch hobena. Eta ekta bhalo obhyash, protibar practice sheshe destroy kora.

Nirdishto ekta resource-ke destroy kora (shob na kore)

```
terraform destroy -target=aws_instance.web_server
```

Ei -target= diye, shudhu ei ekta resource-ke muche fela hoy, baki shob thake.

### Ekta shabdhanbani

destroy command khub shoktishali, bhul kore production-er resource destroy hoye gele boro khoti hote pare. Production-e ei command khub shabdhane babohar kora uchit, ba team-er approval niye.

### Ei chapter e mone rakhar kotha

Code bodle terraform plan ar terraform apply diye resource update kora hoy. terraform destroy diye shob resource muche fela hoy, shikhar por eta kore kharoch bachano bhalo obhyash.

### Interview e ki jigges kore

"terraform destroy ki kore, ar eta kokhon babohar korba?" Uttor: terraform destroy Terraform-er banano shob resource-ke AWS theke muche fele. Shikhar shomoy practice sheshe eta chaliye kharoch bachano hoy. Production-e eta khub shabdhane, ba specific -target diye babohar kora uchit.

## Chapter 15: Module — code punoray babohar kora

### Shomossa ta ki

Dhoro tomar kachhe ekta VPC-Subnet-IGW-er code ache, jeta tumi 5 ta alada project-e babohar korte cha. Protibar shei code-ta notun kore likhle, shomoy o loss, ar bhul-o hoyar shombhabona.

### Shomadhan — Module

Module holo Terraform code-er ekta "package", jeta ekbar likhe, jotobar iccha, alada alada jaygay babohar kora jay. Mone ache Python boi theke module (utils.py)?

### Ekta shohoj module structure

`modules/vpc/main.tf` — ekhane VPC banar shob code thakbe.

### Main project theke module babohar kora

```
module "my_network" {
source = "./modules/vpc"
cidr_block = "10.0.0.0/16"
}
```

source = "./modules/vpc" bole "ei module-ta oi folder-e paoya jabe". cidr_block ekta variable, jeta module-ke deya hocche.

### Keno module eto kajer

Team-er ekjon "VPC banar shothik upay" ekbar likhe rakhle, baki shobai shudhu module babohar korbe, alada kore VPC-r shob detail bhabte hobena, thik jemon Docker Hub theke image babohar korar moto (mone ache Docker boi theke?).

### Public module — onner banano module babohar kora

Terraform Registry (registry.terraform.io) e onek ready-made module ache, jemon VPC banar jonno already-lekha module:

```
module "vpc" {
source = "terraform-aws-modules/vpc/aws"
version = "5.0.0"
```

```
name = "my-vpc"
cidr = "10.0.0.0/16"
```

```
}
```

Ei module ta amazon-er official na, kintu community-r banano, ar bishwastho, khub common company kaj-e babohar hoy.

### Ei chapter e mone rakhar kotha

Module diye Terraform code punoray (repeatedly) babohar kora jay, notun kore na likhe. module "naam" { source = "..." } diye babohar kora hoy. Terraform Registry-e onek ready-made module paoya jay.

### Interview e ki jigges kore

"Terraform Module ki, ar keno babohar kora hoy?" Uttor: Module holo Terraform code-er ekta reusable package. Eta ekbar likhe, alada alada project-e ba jaygay babohar kora jay, code duplicate na kore. Eta team-er kaj-ke consistent ar bhul-kom rakhe.

## Chapter 16: Shomossa hole ki korba

### Common shomossa ar shomadhan

`"Error: provider not found"` — terraform init abar chalao, provider download hoyeche kina check koro.

"Resource already exists" — hoyto shei resource age theke i AWS-e ache, kintu Terraform-er state-e nai. Eta jotil ekta obostha, shabdhane dekho ki hoyeche.

"Invalid resource configuration" — .tf file-er syntax check koro, jemon bracket, quote thik jaygay ache kina.

"State lock error" — jodi ekjon-er terraform apply cholte thake, arekjon shathe shathe chalate gele eta hote pare, ekjon shesh hoya porjonto opekkha koro.

`terraform validate` — code thik ache kina check kora

```
terraform validate
```

Ei command diye, apply na kore, .tf file-er syntax thik ache kina check kora jay.

`terraform fmt` — code shundor kore shajano

```
terraform fmt
```

Ei command diye code-er indentation ar formatting automatic thik kore dey, shundor dekhte.

plan-er output bhalo kore pora

terraform plan-er output-e "+" chinho mane notun kichu banano hobe, "-" mane mucha hobe, "~" mane bodlano hobe. Ei chinho gulo dekhei bujha jay ki ghotbe

apply korle.

### Ei chapter e mone rakhar kotha

terraform validate diye code-er syntax check kora hoy. terraform fmt diye code shundor kore shajano hoy. plan-er output-e +, -, ~ chinho dekhe bujha jay ki ghotbe.

### Interview e ki jigges kore

"Terraform apply korar age kibhabe check korba shob thik ache?" Uttor: terraform validate diye syntax check kori, tarpor terraform plan diye dekhi ki ki resource banano/bodlano/mucha hobe, +, -, ~ chinho dekhe bujhi kon dhoroner change hobe. Shob thik lagle, apply kori.

## Chapter 17: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Terraform diye ekta VPC, ekta subnet, ekta EC2 server banabo, variable ar output babohar kore.

### Step 1 — Folder banao

```
mkdir terraform-project
cd terraform-project
```

### Step 2 — variables.tf likho

```
variable "region" {
default = "ap-southeast-1"
}
```

```
variable "vpc_cidr" {
default = "10.0.0.0/16"
}
```

```
variable "subnet_cidr" {
default = "10.0.1.0/24"
}
```

```
variable "instance_type" {
default = "t2.micro"
}
```

```
variable "ami_id" {
description = "AMI ID nijer region onujayi diye dio"
}
```

### Step 3 — main.tf likho

```
terraform {
required_providers {
aws = {
source = "hashicorp/aws"
version = "~> 5.0"
}
}
}
```

```
provider "aws" {
region = var.region
}
```

```
resource "aws_vpc" "my_vpc" {
cidr_block = var.vpc_cidr
```

```
tags = {
Name = "project-vpc"
}
}
```

```
resource "aws_subnet" "my_subnet" {
vpc_id = aws_vpc.my_vpc.id
cidr_block = var.subnet_cidr
```

```
tags = {
Name = "project-subnet"
}
}
```

```
resource "aws_internet_gateway" "my_igw" {
vpc_id = aws_vpc.my_vpc.id
```

```
tags = {
Name = "project-igw"
}
}
```

```
resource "aws_instance" "web_server" {
ami = var.ami_id
instance_type = var.instance_type
subnet_id = aws_subnet.my_subnet.id
```

```
tags = {
Name = "project-server"
}
```

```
depends_on = [aws_internet_gateway.my_igw]
}
```

### Step 4 — outputs.tf likho

```
output "vpc_id" {
value = aws_vpc.my_vpc.id
}
```

```
output "server_ip" {
value = aws_instance.web_server.public_ip
}
```

### Step 5 — Chalao

```
terraform init
terraform validate
terraform plan
terraform apply
```

apply korar shomoy, tomar ami_id variable-er jonno jigges korbe (karon eta-r kono default nai) — tomar region-er ekta thik AMI ID diye dio.

### Step 6 — Output dekho

```
terraform output
```

### Step 7 — Poriskar koro

```
terraform destroy
```

### Ki shikhle ei project theke

VPC, subnet, EC2, sob code diye, ekshathe, order onujayi banano jay. Variable diye reusable code lekha jay. Output diye guruttopurno tottho (IP address) dekha jay. depends_on diye order shorasori bola jay.

### Ei project ke resume e kibhabe dekhabe

"Provisioned a complete AWS network (VPC, subnet, internet gateway) and EC2 instance using Terraform, with parameterized variables and output values for infrastructure automation." — erokom ekta line, GitHub-e code-er link shoho — eta interview-e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta VPC, subnet, ar EC2 server banao Terraform diye, variable ar output babohar kore. Ei ekta project-e shob important dhorona ekshathe practice hobe.

## Chapter 18: Interview er proshno

### Shobcheye common proshno gulo

"Terraform ki?" — Ekta Infrastructure as Code tool, jeta diye cloud resource code hishebe likhe banano jay.

`"Terraform-er tinta mul command ki ki?"` — init (shuru kora), plan (dekha ki hobe), apply (ashole banano).

"State file ki?" — Terraform-er "smriti", ki banano hoyeche mone rakhar jonno.

"Variable keno babohar kora hoy?" — Mul bar bar na likhe, ekbar shet kore, jekhane iccha babohar korar jonno.

"Module ki?" — Terraform code-er reusable package, notun kore na likhe, alada jaygay babohar kora jay.

"terraform destroy ki kore?" — Terraform-er banano shob resource-ke muche fele, kharoch bachate shikhar shomoy babohar kora hoy.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "State file babohar kori, jate Terraform bujhte pare, ei resource-ta age theke ache naki notun banate hobe" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — init/plan/apply, State file, Variable, Module, Destroy. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Terraform-er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Terraform install ar shetup korte paro. Provider ar resource likhte paro. init, plan, apply babohar korte paro. Variable ar output diye code-ke shundor rakhte paro. State file bujho. VPC, Subnet, EC2 server Terraform diye banate paro. Module babohar korte paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, ar Terraform — shob shikhe felecho. Ei gulo mile ekta puro DevOps engineer-er toolkit. Porer step Monitoring (Prometheus, Grafana) — jeta diye server-er health (CPU, RAM, ityadi) shobshomoy dekha jay, chobi-r moto kore. Tumi ei porjonto je bhitti banaye chho, eta niye ekhon job-er jonno prostuti nite paro.

### Shobcheye boro kotha

Chapter 17-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
