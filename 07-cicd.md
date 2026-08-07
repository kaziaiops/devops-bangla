# CI/CD for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Python, Docker, ar Git shikhecho. Darun. Ekhon amra CI/CD shikhbo. Ei chhoto teen ta okkhor — CI/CD — DevOps kaj er hridoy bola jay. Company ra tomake DevOps engineer hishebe rakhe, mul kaj ta i hocche ei CI/CD pipeline banano ar rokhonabekkhon kora.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: CI/CD jinish ta ki

### Ekta shohoj golpo

Dhoro tumi ekta bekari te kaj koro. Age, prottek din tumi hate kore atta mekhe, hate kore roti banate, hate kore chulay dite hoto. Onek shomoy lagto, ar kokhono kokhono bhul hoye jeto — kono ekta roti pura hoye jeto, keu khoyal korto na.

Ekhon dhoro, tumi ekta machine boshale, jeta atta mekhe, roti banaye, chek kore dekhe roti thik hoyeche kina, ar shesh e box e bhore dey — shob nijei, tumi shudhu upokoron dile hobe. Eta i automation.

CI/CD holo software banor jonno ei rokom ekta automation. Developer code lekhe, tarpor ekta system nijei shei code ke check kore (bhul ache kina), tarpor nijei shei code ke server e chaliye dey — shob manush er hate na kore, machine kore dey.

### Duita bhag — CI ar CD

CI/CD ashole duita alada dhap.

CI mane Continuous Integration — mane "shobar kaj ke bar bar ekshathe jora lagano, ar check kora". Jokhon keu notun code likhe, seta automatic check hoy — bhul ache kina, purono kaj noshto hoyeche kina.

CD mane Continuous Deployment (ba Continuous Delivery) — mane "check kora kaj ke automatic server e pathano". Jokhon CI shesh hoy ar shob thik thake, CD nijei shei code ke live server e niye jay, jate manush shei notun kaj babohar korte pare.

### Keno eta eto guruttopurno

Age, developer ra manually code test korto, manually server e upload korto. Eta shomoy khay, ar bhul hoyar shombhabona onek beshi — kono ekta step bhule gele, shob noshto hoye jete pare. CI/CD ei shob step ke automatic kore dey, tai kaj druto hoy, ar bhul kom hoy.

### Ekta din-protidin er example

Dhoro tumi ekta website e ekta notun button jog korle. Purono niyome: tumi nijei check korba button ta thik cholche kina, tarpor nijei server e upload korba. Notun (CI/CD) niyome: tumi code GitHub e push korle, ekta system nijei check kore "button ta thik cholche", tarpor nijei website e live kore dey. Tomake kichu korte hoyna, shudhu code likhe push korle hoy.

### Ei chapter e mone rakhar kotha

`CI/CD holo software banor kaj ke automatic kora` — code check kora (CI), ar tarpor server e pathano (CD). Eta hate kore kaj kora theke druto ar bhul-kom.

### Interview e ki jigges kore

"CI/CD ki?" Uttor: CI/CD holo software development er duita automatic dhap — CI (Continuous Integration) code ke automatic check kore, ar CD (Continuous Deployment) shei code ke automatic server e pathay. Eta manual kaj kome, ar bhul kom hoy.

## Chapter 2: CI ki — kaj gulo automatic check kora

### Shohoj kore bolte gele

CI (Continuous Integration) mane holo — jokhon keu notun code GitHub e push kore, ekta system automatic bhabe shei code ke check kore. Check korar mane — code ta thik moto run hoy kina, age r kaj noshto hoyeche kina.

### Keno "Continuous" (protinioto) bola hoy

Karon eta ekbar na, protibar hoy. Prottek chhoto push er por i check hoy, dine hoyto onek bar. Eta jotoi ghono ghono hoy, totoi bhul druto dhora pore.

### CI e ki ki check kora hoy

Test chalano — code er jonno lekha test gulo (mone ache Python boi theke pytest?) automatic chalano hoy, dekha hoy shob thik ache kina.

Code style check kora — code ta thik niyome lekha hoyeche kina, seta o check kora hoy kichu tool diye.

Build kora — code ta thik moto "build" hoy kina, mane software banano jay kina kono error chara.

### Ekta shohoj example

Dhoro tomar ekta calculator app ache. Tumi ekta notun function jog korle "vaag" (divide) korar jonno. CI system nijei ei function ta test korbe — dhoro test e lekha ache "10 ke 2 diye vaag korle 5 hobe". CI ei test ta chalabe, dekhbe uttor thik ashche kina. Thik hole "pass", na hole "fail" dekhabe.

### CI fail korle ki hoy

Jodi kono test fail kore, CI system tomake janiye dey — jemon GitHub e ekta lal chihno dekhabe, ba email pathabe. Tumi bujhte parba kothay bhul hoyeche, ar shei code ta main branch e jete parbe na jotokkhon na thik koro.

### Keno eta khub kajer

Bhul code ta bar bar server porjonto pouchate parbe na, karon CI age i dhore fele. Team er shobai jane, kar code thik ar kar ta na. Bhoy chara notun kaj kora jay, karon CI ache dekhar jonno kono kichu bhenge gele.

### Ei chapter e mone rakhar kotha

CI mane hocche protibar code push korle, automatic check kora — test chalano, style check kora, build kora. Bhul hole system tomake jananoy, ar shei code main e jete pare na jotokkhon na thik hoy.

### Interview e ki jigges kore

"CI ashole ki check kore?" Uttor: CI shadharonoto test chalay (code thik kaj kore kina), code build kore (kono error chara banano jay kina), ar kichu shomoy code style o check kore. Shob thik thakle CI "pass" kore, na hole "fail" dekhay.

## Chapter 3: CD ki — kaj gulo automatic deploy kora

### Shohoj kore bolte gele

CD (Continuous Deployment ba Continuous Delivery) mane holo — CI shesh hoyar por (mane code thik ache dekha hoyar por), shei code ke automatic bhabe server e niye jaoya, jate manush notun kaj babohar korte pare.

### Deploy mane ki

Deploy mane holo — notun code ta ashol server e (jekhane manush website/app babohar kore) chaliye deya. Aager rokom noshto na kore, notun ta thik moto boshiye deya.

Continuous Delivery ar Continuous Deployment — chhoto pethok

Duita shobdo prai ekii, kintu ekta chhoto pethok ache.

Continuous Delivery — code ready thake deploy howar jonno, kintu ekjon manush "OK" bolar por i deploy hoy. Mane ekta chhoto manual step ache.

Continuous Deployment — kono manush er "OK" lagena, CI pass korle automatic i deploy hoye jay.

Beshirbhag choto-medium company Continuous Delivery babohar kore, karon production e deploy korar age ekjon manush ekbar check kore neya bhalo shabhash.

### Ekta shohoj example

Dhoro tomar calculator app er "vaag" function ta CI te pass korlo, mane test shob thik. Ekhon CD ei notun code ta ashol website e boshiye dibe, jate manush notun "vaag" feature ta babohar korte pare.

### Deploy korar koyekta common upay

`Blue-Green Deployment` — duita server rakho, ekta "blue" (purono version cholche), ekta "green" (notun version). Notun version thik moto cholche dekhle, traffic ke blue theke green e ghuriye dao. Kono bhul hole, shorasori blue te fire jaoya jay.

Rolling Deployment — dhire dhire, ekta ekta kore server e notun version boshano, shob server ekshathe na kore. Eta risk kome.

### Keno CD eto kajer

Notun feature druto manush er kache pouchay. Manual deploy korar shomoy bhul (jemon vule kono step chhere jaoya) hoy na. Company ra din e onekbar-o deploy korte pare, ei jonno modern software eto druto notun jinish ante pare.

### Ei chapter e mone rakhar kotha

CD mane hocche CI pass howar por, code ke automatic server e boshano. Continuous Delivery e ekjon manush "OK" bole deploy hoy, Continuous Deployment e shorasori automatic hoy. Blue-Green ar Rolling — duita common deploy korar upay.

### Interview e ki jigges kore

"Continuous Delivery ar Continuous Deployment er pethok ki?" Uttor: Continuous Delivery e, code ready thake deploy howar jonno kintu ekjon manush er approval lage, deploy shorasori automatic hoy na. Continuous Deployment e kono manual approval lage na, CI pass korlei automatic deploy hoye jay.

## Chapter 4: Pipeline — puro flow ta ekshathe

### Pipeline ki

Pipeline mane holo — CI ar CD er shob dhap ke, ekta lomba line er moto shajano, jekhane ekta dhap shesh hole porerta shuru hoy. Bhabo eta ekta factory line — ekta jayga theke kacha maal dhuke, koyekta dhap pere, sheshe ready product ber hoy.

### Ekta shohoj pipeline er dhap

Code push — developer GitHub e code push kore. Build — code ke chalanor moto kore banano hoy (jemon Docker image banano, mone ache Docker boi theke?). Test — shob test automatic chole, dekha hoy kono bhul ache kina. Deploy — shob thik thakle, code ta server e boshano hoy. Notify — team ke janano hoy shob shesh, thik hoyeche naki bhul hoyeche.

### Ekta dhap fail korle ki hoy

Pipeline er ekta dhap fail korle, poroborti dhap gulo cholena. Jemon test fail korle, deploy hobena — karon bhul code deploy hole boro shomossa hote pare.

### Ekta chobi mone rakhar jonno

### Code push -> Build -> Test -> Deploy -> Notify

Ei arrow gulo bujha guruttopurno — protita dhap ager dhap er upor nirbhor kore. Build fail korle test hobena, test fail korle deploy hobena.

### Keno "pipeline" ei naam ta babohar kora hoy

Karon panir pipe er moto — ekta prantho theke pani dhoke, koyekta jayga diye jay, arek prantho theke ber hoy. Software code o thik shei rokom — GitHub theke shuru hoye, koyekta dhap pere, sheshe production server e pouche jay.

### Ei chapter e mone rakhar kotha

Pipeline holo CI/CD er shob dhap eke opporer por shajano. Ekta shohoj pipeline: code push, build, test, deploy, notify. Kono dhap fail korle,

porerta cholena, bhul code server porjonto jete pare na.

### Interview e ki jigges kore

"CI/CD Pipeline ki?" Uttor: Pipeline holo koyekta dhap (build, test, deploy) eke opporer por shajano, jekhane ekta dhap shesh hole ba pass korle i porer dhap shuru hoy. Kono dhap fail korle, pipeline theme jay, ar bhul code aro shamne jay na.

## Chapter 5: GitHub Actions ki

### Shohoj kore bolte gele

GitHub Actions holo GitHub er nijer ekta feature, jeta diye tumi CI/CD pipeline banate paro, shorasori GitHub er bhitorei. Mane, tomar code o GitHub e, tomar pipeline o GitHub e — shob ekii jaygay.

### Keno GitHub Actions eto popular

Free — choto project er jonno free, ar company o beshi kom kharoch e babohar korte pare. Shohoj — GitHub already babohar kori, tai notun kono tool shikhte hobena, GitHub er bhitorei shob. Onek dhoroner shohayota — Docker, AWS, Python, prai shob kichu r shathe kaj kore.

### Ki lage GitHub Actions babohar korte

Ekta GitHub repository lage. Ar ekta chhoto file, jeta bole dey ki ki kaj automatic hobe. Ei file ta thake .github/workflows/ folder er bhitore, ar eta YAML format e lekha hoy (mone ache Python boi te YAML dekhechile?)

### Workflow ki

Ekta workflow holo ekta puro pipeline er niyom, ekta file e lekha. Jokhon kono nirdishto ghotona hoy (jemon code push), ei workflow ta chole.

### Ekta khub shohoj workflow er dhorona

Dhoro tumi bolte chao: "jokhon keu main branch e code push kore, tokhon automatic bhabe test chalao". Eta i ekta workflow — ekta trigger (kobe cholbe), ar kichu kaj (ki korbe).

### Ei chapter e mone rakhar kotha

GitHub Actions holo GitHub er nijer CI/CD tool, jeta diye tumi shorasori GitHub e pipeline banate paro. Eta free, shohoj, ar GitHub er bhitorei kaj kore. Workflow ekta YAML file e lekha hoy, .github/workflows/ folder e.

### Interview e ki jigges kore

"GitHub Actions ki?" Uttor: GitHub Actions holo GitHub er built-in CI/CD tool, jeta diye code push, pull request, ba onno ghotonar upor bhitti kore automatic kaj (test, build, deploy) chalano jay, shorasori GitHub theke.

## Chapter 6: GitHub Actions e prothom workflow

### Folder banano

Nijer repository te, ei rokom ekta folder banao:

```
mkdir -p .github/workflows
```

Ei -p mane, jodi .github folder na thake, seta o banie feleo.

### Prothom workflow file

.github/workflows/ folder er bhitore ekta file banao, naam hello.yml:

name: Hello Workflow on: [push] jobs: say-hello: runs-on: ubuntu-latest steps: - name: Print message run: echo "Hello from GitHub Actions"

### Protita line ki mane

`name: Hello Workflow` — ei workflow tar naam.

`on: [push]` — kobe eta cholbe. Ekhane bola hocche, jokhon keu code push kore.

`jobs:` — ki ki kaj hobe, shei talika.

`say-hello:` — ekta job er naam, tumi je ichha naam dite paro.

`runs-on: ubuntu-latest` — ei kaj ta ekta Ubuntu Linux computer e cholbe (GitHub ei computer ta free e dey).

`steps:` — ei job er bhitorer dhap gulo.

`run: echo "Hello from GitHub Actions"` — ei command ta chalao.

### Ei workflow ta test kora

Ei file ta GitHub e push koro:

```
git add .github/workflows/hello.yml
git commit -m "prothom GitHub Actions workflow"
git push origin main
```

GitHub website e giye, "Actions" tab e click koro. Dekhbe tomar workflow ta cholche, ar sheshe "Hello from GitHub Actions" lekha ashbe.

### Ki ghotlo etar bhitore

GitHub tomar push ta dekhlo, bujhlo "on: [push]" mane ei workflow cholte hobe. GitHub nijei ekta free Ubuntu computer chalu korlo (cloud e), shei computer e echo command ta chalalo, tarpor computer ta bondho kore dilo.

### Ei chapter e mone rakhar kotha

.github/workflows/ folder e, ekta .yml file e workflow lekha hoy. name, on (kobe cholbe), jobs, ar steps (ki korbe) — ei gulo mul jinish. push korle GitHub Actions tab e giye dekha jay eta cholche kina.

### Interview e ki jigges kore

"Ekta GitHub Actions workflow file kothay rakha hoy?" Uttor: .github/workflows/ folder er bhitore, YAML format e (.yml extension diye).

## Chapter 7: Workflow er bhitorer jinish gulo

on — kobe cholbe

on: [push]

Eta bole "jokhon push hoy" tokhon cholbe. Aro kichu common option:

```
on:
push:
branches: [main]
```

Eta bole shudhu "main" branch e push hole cholbe, onno branch e na.

```
on:
pull_request:
```

Eta bole "jokhon ekta Pull Request banano hoy" (mone ache Git boi theke?), tokhon cholbe.

jobs — ki ki kaj hobe

Ekta workflow e onek job thakte pare, ar tara ekshathe (parallel) cholte pare:

jobs: test: runs-on: ubuntu-latest steps: - run: echo "Test cholche" build: runs-on: ubuntu-latest steps: - run: echo "Build cholche"

Ekhane "test" ar "build" duita alada job, duitai ekshathe shuru hobe.

steps — protita dhap

Ekta job er bhitore onek gulo step thakte pare, ar era eke opporer por, order onujayi cholbe:

```
steps:
- name: First step
run: echo "Ekhane prothom kaj"
- name: Second step
run: echo "Ekhane dwitiyo kaj"
```

uses — onner banano action babohar kora

Prottek shomoy nijer command lekha lage na, onek bhalo bhalo "action" already banano ache, jeta babohar kora jay:

```
steps:
- uses: actions/checkout@v4
```

Ei uses: actions/checkout@v4 line ta khub common — eta tomar code ta GitHub theke, shei workflow er computer e niye ashe, jate seta niye kaj kora jay. Prai shob workflow e ei line ta prothome thake.

### Python shetup korar example

steps: - uses: actions/checkout@v4 - name: Setup Python uses: actions/setup-python@v5 with: python-version: '3.12' - name: Install packages run: pip install -r requirements.txt

Ei with: er bhitore, action ke kichu extra tottho deya hoy, jemon "python-version: '3.12'" mane "3.12 version chai".

### Ei chapter e mone rakhar kotha

on diye kobe workflow cholbe thik kora hoy. jobs e ki ki kaj hobe (parallel-e cholte pare). steps e protita dhap order onujayi cholbe. uses diye onner banano ready-made action babohar kora jay, jemon checkout ba python shetup korar jonno.

### Interview e ki jigges kore

"actions/checkout ki kore?" Uttor: Eta workflow er computer e, tomar GitHub repository er code ta download kore niye ashe, jate porer step gulo shei code niye kaj korte pare. Prai shob workflow e ei prothom step ta thake.

## Chapter 8: Test automatic chalano

### Keno eta guruttopurno

CI er mul kaj i holo test chalano. Ei chapter e dekhbo kibhabe ekta Python project er test automatic chalano jay, protibar code push korle.

### Dhoro tomar ekta shohoj Python project ache

Ekta test.py file ache, jekhane pytest diye test lekha (mone ache Python boi theke?):

def add(a, b): return a + b

def test_add(): assert add(2, 3) == 5

### Workflow file lekha

.github/workflows/test.yml:

name: Run Tests on: [push] jobs: test: runs-on: ubuntu-latest steps: - uses: actions/checkout@v4 - name: Setup Python uses: actions/setup-python@v5 with: python-version: '3.12' - name: Install dependencies run: pip install pytest - name: Run tests run: pytest

### Ei workflow ta ki kore

Prothome code ta niye ashe (checkout). Tarpor Python setup kore. Tarpor pytest install kore. Sheshe pytest command chaliye shob test check kore.

### Test fail korle ki hoy

Jodi kono test fail kore, GitHub Actions ta lal chihno dekhabe, ar workflow "failed" dekhabe. Tumi Actions tab e click kore, thik kon test ta fail hoyeche, ar ki error hoyeche, shob dekhte parba.

### Ekta guruttopurno kotha

Test fail hole, sheta ke thik na kore, kokhono production e deploy kora uchit na. Ei jonno onek team, ekta rule rakhe — jodi test fail kore, Pull Request merge kora jabe na, jotokkhon na thik hoy.

### Ei chapter e mone rakhar kotha

Test automatic chalate, workflow e Python setup kore, dependency install kore, tarpor pytest chalano hoy. Test fail korle, GitHub Actions lal chihno dekhay, ar shei kaj main branch e jaoya uchit na, jotokkhon na thik hoy.

### Interview e ki jigges kore

"CI pipeline e test kibhabe automatic chalano hoy?" Uttor: Workflow file e, code checkout kore, dorkari environment (jemon Python) setup kore, tarpor test-command (jemon pytest) chalano hoy. Test fail korle pipeline "fail" hoy, ar deploy dhap ta cholena.

## Chapter 9: Docker image automatic banano

### Keno eta lage

Mone ache Docker boi theke? Amra shikhechilam docker build diye image banano jay. CI/CD e, ei image banano ta o automatic kora hoy, jate protibar notun code ashle, notun image o automatic ready thake.

### Ekta shohoj workflow

.github/workflows/docker-build.yml:

name: Build Docker Image on: [push] jobs: build: runs-on: ubuntu-latest steps: - uses: actions/checkout@v4 - name: Build Docker image run: docker build -t myapp:latest .

Ei workflow ta code niye ashe, tarpor docker build command diye image banay.

### Image ke Docker Hub ba ECR e push kora

Mone ache Docker boi theke Registry chapter? Image banano hoyar por, seta ke ekta jaygay push o kora jay, jate onno jaygay theke neya jay.

- name: Login to Docker Hub run: docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }} - name: Build and push run: | docker build -t myusername/myapp:latest . docker push myusername/myapp:latest

${{ secrets.DOCKER_USERNAME }} ki

Ei duita curly bracket ({{ }}) er bhitorer jinish ta ekta "secret" theke ashche — mane password/username ta shorasori code e lekha nai, GitHub er ekta

nirapod jaygay rakha ache. Porer chapter e amra dekhbo eta kibhabe shet kora hoy.

### Ekta guruttopurno kotha

Password ba username kokhono shorasori workflow file e lekha uchit na, karon ei file ta shobai dekhte pare. Shobshomoy secrets babohar koro (porer chapter e bistarito).

### Ei chapter e mone rakhar kotha

Workflow e docker build command diye image banano jay, docker push diye registry te pathano jay. Password/username shorasori file e na likhe, secrets babohar kora hoy.

### Interview e ki jigges kore

"CI/CD pipeline e Docker image kibhabe banano hoy?" Uttor: Workflow er bhitore, docker build command diye image banano hoy, tarpor docker push diye registry (Docker Hub ba AWS ECR) te pathano hoy. Login korar jonno secrets babohar kora hoy, password ke code e na rekhe.

## Chapter 10: AWS e automatic deploy kora

### Shomossa ta ki

Etokkhon amra image banalam. Ekhon shei image ta AWS e (mone ache Docker boi theke ECS?) automatic chalate hobe, jate CI/CD er "CD" bhag ta shesh hoy.

### Ekta shohoj deploy workflow er dhap

Code checkout kora. Docker image build kora. AWS ECR e login kora. Image ke ECR e push kora. ECS ke bola "notun image ta babohar koro".

### AWS er shathe jog howa

Prothome, workflow ke AWS credential dite hobe (secrets diye, porer chapter e dekhbo):

- name: Configure AWS credentials uses: aws-actions/configure-aws-credentials@v4 with: aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }} aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }} aws-region: ap-southeast-1

### ECR e login kora

- name: Login to Amazon ECR uses: aws-actions/amazon-ecr-login@v2

### Image build kore ECR e push kora

- name: Build and push image run: | docker build -t myapp . docker tag myapp:latest 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:latest docker push 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:latest

### ECS ke notun image babohar korte bola

- name: Update ECS service run: aws ecs update-service --cluster mycluster --service myservice --force-new-deployment

Ei command ta ECS ke bole "notun image ta esheche, notun kore shuru koro". ECS nijei purono container gulo bondho kore, notun image diye notun container chalu korbe.

### Puro flow ta ekshathe dekha

Developer code push kore -> CI test chalay -> shob pass korle Docker image banano hoy -> ECR e push hoy -> ECS ke bola hoy notun image babohar korte -> manush notun kaj dekhte pay, kono manual kaj chara.

### Ei chapter e mone rakhar kotha

AWS e deploy korte: AWS credential configure kora, ECR e login kora, image build-tag-push kora, tarpor ECS ke "force-new-deployment" bole notun image babohar korte bola. Ei puro flow ta ekshathe hole, code push theke live howa porjonto shob automatic.

### Interview e ki jigges kore

"CI/CD diye AWS e kibhabe automatic deploy koro?" Uttor: Workflow e AWS credentials configure kori, Docker image build kore ECR e push kori, tarpor aws ecs update-service command diye ECS ke boli notun image babohar korte. Eta code push theke live howa porjonto puro process ke automatic kore.

## Chapter 11: Secret ar Environment Variable nirapode rakha

### Shomossa ta ki

Ager duita chapter e amra dekhlam password, AWS key — ei shob dorkar hoy. Kintu ei shob jinish shorasori workflow file e likhle, GitHub e shobai dekhte pabe, boro security shomossa.

### Shomadhan — GitHub Secrets

GitHub Secrets holo ekta nirapod jayga, jekhane tumi password, API key, ityadi rakhte paro, ar workflow shei jayga theke shudhu babohar korte pare, kintu keu shorasori dekhte pare na.

### Secret kibhabe add korba

GitHub repository te giye, "Settings" e jao. Bam pashe "Secrets and variables" -> "Actions" e click koro. "New repository secret" button e click koro. Naam dao (jemon AWS_ACCESS_KEY_ID), ar mul ta (value) dao. "Add secret" e click koro.

### Secret workflow e babohar kora

${{ secrets.AWS_ACCESS_KEY_ID }}

Ei format ta babohar kore, tumi workflow file e shei secret ta babohar korte paro, kono password shorasori na likhe.

### Ekta shohoj example

```
env:
DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

```
steps:
- name: Deploy
run: python deploy.py
```

Ei workflow, DATABASE_URL naam ekta environment variable banabe, jar mul ta GitHub Secrets theke ashbe. deploy.py script ta ei variable ta babohar korte parbe.

### Keno eta khub guruttopurno

Jodi password shorasori workflow file e likha thake, ar ei file ta public repository te thake, jekeu ei password dekhte pabe, ar khoti korte parbe. Secrets diye eta shomadhan hoy, karon secret er mul ta kokhono file e dekha jay na, ekhono logs e o na.

### Ei chapter e mone rakhar kotha

GitHub Secrets babohar kore password, API key, AWS credential rakha hoy, nirapode. ${{ secrets.NAAM }} format diye workflow e babohar kora hoy. Kokhono password shorasori workflow file e likhba na.

### Interview e ki jigges kore

"CI/CD pipeline e password/secret kibhabe nirapode rakhba?" Uttor: GitHub Secrets (ba onno CI/CD tool er similar feature) babohar kore. Secret gulo GitHub e nirapode rakha hoy, ar workflow ${{ secrets.NAAM }} format diye babohar kore, kono shomoy shorasori file e na likhe.

## Chapter 12: Shomossa hole ki korba

### Workflow er logs dekha

GitHub repository te "Actions" tab e jao, jei workflow ta run hoyeche shei ta te click koro. Protita step e click korle, shei step er shob output (logs) dekha jabe.

### Common shomossa

"Workflow cholenai" — dekho on: thik moto lekha hoyeche kina, ar file ta thik .github/workflows/ folder e ache kina, .yml extension shoho.

"Step fail hoyeche" — shei step er logs khule dekho ki error message ashche. Shadharonoto eta bujhaye dey ki bhul hoyeche.

"Secret khuje pachhena" — Secret er naam thik moto lekha hoyeche kina check koro, ${{ secrets.NAAM }} e, GitHub Settings e je naam diyecho thik shei naam.

"AWS command fail hoyeche" — AWS credentials thik moto shet kora hoyeche kina, ar shei credential er thik onujoy (permission) ache kina check koro.

### YAML file er syntax niye shabdhan

YAML file e indentation (space) khub guruttopurno. Jemon:

```
jobs:
test:
steps:
- run: echo "hello"
```

Ei "space" gulo thik na hole, workflow file ta bujhte parbe na, error dibe. Copy-paste korar shomoy eta khoyal rakho.

### Local e test kora

Boro workflow banar age, choto choto kore test koro. Ekta shohoj echo command diye dekho workflow ta cholche kina, tarpor dhire dhire boro kaj jog koro.

### Ei chapter e mone rakhar kotha

Actions tab e giye logs dekhe shomossa khuje ber kora jay. YAML file e indentation (space) thik rakha khub guruttopurno. Choto kore shuru kore, dhire dhire boro workflow banano bhalo.

### Interview e ki jigges kore

"GitHub Actions workflow fail korle kibhabe debug korba?" Uttor: Actions tab e giye, shei workflow run e click kore, kon step ta fail hoyeche shei ta khuje ber kore, tar logs (output) porbo, ar shei error onujayi thik korbo.

## Chapter 13: Jenkins — arek dhoroner CI/CD tool

### Jenkins ki

GitHub Actions chhara o onek CI/CD tool ache. Jenkins ekta khub purono ar popular tool, onek boro company ekhono babohar kore. GitHub Actions notun ar

shohoj, Jenkins purono kintu onek flexible ar shoktishali.

### GitHub Actions ar Jenkins er pethok

GitHub Actions GitHub er bhitore i thake, alada kore install korte hoyna. Jenkins alada kore ekta server e install korte hoy, nijei manage korte hoy.

GitHub Actions e workflow YAML file e lekha hoy. Jenkins e "Jenkinsfile" naam ekta file e lekha hoy, jeta ektu alada bhasha babohar kore.

### Ekta shohoj Jenkinsfile

pipeline { agent any stages { stage('Test') { steps { sh 'pytest' } } stage('Deploy') { steps { sh 'python deploy.py' } } } }

Ei file ta dekhte GitHub Actions theke alada, kintu concept ekii — stages (dhap) gulo order onujayi cholbe.

### Keno duita i jana bhalo

Kono company GitHub Actions babohar kore, kono company Jenkins. Notun kaj e giye, jekono ekta dekhle, tumi jeno bujhte paro, ei jonno duita r basic dhorona jana bhalo.

### Ei chapter e mone rakhar kotha

Jenkins ekta purono, shoktishali CI/CD tool, alada server e install kora lage. Jenkinsfile e pipeline lekha hoy. GitHub Actions notun ar shohoj, GitHub er bhitorei thake. Duitar mul dhorona (dhap by dhap kaj) ekii.

### Interview e ki jigges kore

"Jenkins ar GitHub Actions er modhye pethok ki?" Uttor: Jenkins ekta alada, nijei manage korar CI/CD tool, Jenkinsfile diye pipeline lekha hoy. GitHub Actions GitHub er built-in tool, YAML diye workflow lekha hoy, alada server lagena. Duitar mul kaj ekii — code automatic test-build-deploy kora.

## Chapter 14: Ekta project — shob mile

Ei project ta korle, tumi ei boi er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Ekta shohoj Python application banabo, ekta CI/CD pipeline banabo jeta automatic test chalabe, tarpor Docker image banabe, tarpor AWS ECR e push korbe.

### Step 1 — Ekta shohoj app banao

app.py file e:

def add(a, b): return a + b

```
if __name__ == "__main__":
print(add(2, 3))
```

### Step 2 — Test file banao

test_app.py file e:

from app import add

def test_add(): assert add(2, 3) == 5

### Step 3 — Dockerfile banao

```
FROM python:3.12-slim
WORKDIR /app
COPY . .
CMD ["python", "app.py"]
```

### Step 4 — GitHub Secrets shet koro

GitHub Settings e giye, AWS_ACCESS_KEY_ID ar AWS_SECRET_ACCESS_KEY add koro (mone ache Chapter 11?).

### Step 5 — Workflow file banao

.github/workflows/pipeline.yml:

name: Full CI/CD Pipeline on: [push] jobs: test: runs-on: ubuntu-latest steps: - uses: actions/checkout@v4 - name: Setup Python uses: actions/setup-python@v5 with:

python-version: '3.12' - name: Install pytest run: pip install pytest - name: Run tests run: pytest

build-and-push: needs: test runs-on: ubuntu-latest steps: - uses: actions/checkout@v4 - name: Configure AWS credentials uses: aws-actions/configure-aws-credentials@v4 with: aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }} aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }} aws-region: ap-southeast-1 - name: Login to ECR uses: aws-actions/amazon-ecr-login@v2 - name: Build and push image run: | docker build -t myapp . docker tag myapp:latest 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:latest docker push 123456789.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:latest

### Ekta notun jinish lokkho koro — needs: test

Ei "needs: test" line ta bole — "build-and-push" job ta shudhu tokhoni shuru hobe jokhon "test" job ta pass kore. Eta pipeline er order thik rakhe, mone ache Chapter 4 er "arrow" gulo?

### Step 6 — Code push koro ar dekho

```
git add .
git commit -m "CI/CD pipeline shetup"
git push origin main
```

GitHub Actions tab e giye dekho, prothome "test" job cholbe, pass korle "build-and-push" job shuru hobe.

### Ki test korba

Test pass hocche kina dekho. Docker image ECR e successfully push hocche kina, AWS Console e giye check koro. Ekta test ke iccha kore fail koriye dekho, "build-and-push" job ta cholche na (mane pipeline thik moto kaj korche).

### Ei project ke resume e kibhabe dekhabe

"Built a CI/CD pipeline using GitHub Actions that automatically runs tests, builds a Docker image, and pushes to AWS ECR on every push to main branch." — erokom ekta line, GitHub e code ar workflow file er link shoho — eta interview

e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta puro CI/CD pipeline banao — test chalano, Docker image banano, ECR e push kora, shob ekshathe. needs: babohar kore dhap gulor order thik rakho. Ei ekta project e shob important dhorona ekshathe practice hobe.

## Chapter 15: Interview er proshno

### Shobcheye common proshno gulo

`"CI/CD ki?"` — CI code ke automatic check kore (test, build), CD shei code ke automatic server e pathay.

"CI ar CD er modhye pethok ki?" — CI mane check kora (test chalano). CD mane deploy kora (server e boshano).

"GitHub Actions ki?" — GitHub er built-in CI/CD tool, YAML file e workflow lekha hoy .github/workflows/ e.

"Pipeline ki?" — Koyekta dhap (build, test, deploy) order onujayi shajano, ekta fail korle porerta cholena.

"Secret kibhabe nirapode rakhba?" — GitHub Secrets babohar kore, kokhono password shorasori workflow file e likhba na.

"Continuous Delivery ar Continuous Deployment er pethok ki?" — Delivery e manush er "OK" lage deploy korar age, Deployment e shorasori automatic hoy.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "GitHub Secrets babohar kori, jate password ba API key kokhono shorasori code e na thake, ar keu dekhte na pare" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview e proshno gulo shohoj — CI vs CD, Pipeline, GitHub Actions, Secrets, Delivery vs Deployment. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon CI/CD er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

CI ar CD er pethok bujho. GitHub Actions e workflow likhte paro. Test automatic chalate paro. Docker image automatic banate ar push korte paro. AWS e automatic deploy korte paro. Secret nirapode rakhte paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, ar CI/CD — shob jano. Ei gulo mile ekta puro DevOps engineer er toolkit. Porer step Kubernetes — jekhane onek container, onek server, complex system manage kora shekha hoy. Tarpor Terraform, jeta diye infrastructure (VPC, ECS, shob) code diye banano hoy.

### Shobcheye boro kotha

Chapter 14 er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
