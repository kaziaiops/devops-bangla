# Git for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Python, ar Docker shikhecho. Bhalo. Ekhon amra Git shikhbo. Git na jene DevOps kaj kora prai oshomvob, karon prottek software team Git babohar kore.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Git jinish ta ki

### Ekta shohoj golpo

Dhoro tumi ekta golpo lekhcho. Prothom din tumi 2 page lekhle, shei file ta save korle "golpo_v1" naam diye. Porer din aro likhle, "golpo_v2" naam diye save korle. Erokom kore tumi golpo_v3, golpo_v4 — onek gulo file banate thakba.

Ekhon dhoro, tumi jante chao — kobe ki change korechile? Ba dhoro, tumi ekta bhul likhe felle, ar age r moto kore fire jete chao. Ei onek gulo file khunje ber kora khub jhamela.

Git ei jhamela ta shomadhan kore. Git tomar file er protita change ke mone rakhe, kobe ki bodlano hoyeche, ke bodleche — shob. Tomake alada alada naam diye file rakhte hobe na. Git shob nijei track kore.

### Git ke ekta shobdo diye bolte gele

Git holo ekta Version Control System. Version Control mane holo — file er protita "version" ke mone rakha, jate tumi jekono shomoy purono version e fire jete paro, ba dekhte paro ki ki change hoyeche.

### Keno DevOps e Git eto guruttopurno

Ekta software team e onek jon manush ekshathe kaj kore, ekii code er upore. Jodi shobai alada alada file e kaj kore, ar sheshe eke opporer kaj mile na, boro jhamela hobe. Git diye shobai ekshathe, gochano bhabe kaj korte pare, ar keu bhul korle age r obosthay fire jaowa jay.

### Ei chapter e mone rakhar kotha

Git ekta tool ja file er protita change ke mone rakhe. Eta diye purono version e fire jaowa jay, ar ke ki bodleche dekha jay. Team kaj korar jonno eta khub dorkari.

### Interview e ki jigges kore

"Git ki?" Uttor: Git ekta Version Control System, jeta file er change gulo mone rakhe. Eta diye purono version e fire jaowa jay, ar team er shobai ekshathe kaj korte pare, kono jhamela chara.

## Chapter 2: Git install kora ar prothom shetup

### Install kora

Linux e Git install korte:

```
sudo apt update
sudo apt install git -y
```

### Install hoyeche kina check kora

```
git --version
```

### Nijer naam ar email shetup kora

Git ke jante hobe tumi ke, jate protita kaj tomar naam diye shove hoy. Ei duita command dao (nijer naam ar email diye):

```
git config --global user.name "Tomar Naam"
git config --global user.email "tomar@email.com"
```

--global mane ei shetting tomar computer er shob Git kaj e babohar hobe, protibar notun kore dite hobe na.

### Shetting dekha

```
git config --list
```

Ei command diye tumi shob shetting dekhte parba, thik moto shet hoyeche kina.

### Ei chapter e mone rakhar kotha

sudo apt install git diye install koro. git config --global diye nijer naam ar email shet koro, ekbar e jonno.

### Interview e ki jigges kore

"Git install korar por prothome ki korte hoy?" Uttor: git config --global diye nijer naam ar email shet korte hoy, jate protita commit tomar naam diye track hoy.

## Chapter 3: Repository — kaj shuru kora

### Repository ki

Repository (shongkhepe "repo") holo ekta folder, jeta Git track kore. Bhabo eta ekta khata, jekhane tumi tomar shob kaj ar shei kajer history rakho.

### Notun repository banano

Ekta folder banao, tarpor Git ke bolo ei folder ta track koro:

```
mkdir myproject
cd myproject
git init
```

git init command ta ei folder er bhitore ekta chhoto, lukano folder banay naam .git diye. Ei .git folder e Git tomar shob history rakhe.

### Obostha dekha

```
git status
```

Ei command khub beshi babohar hobe. Eta tomake bole — kon file e notun change ache, kon file already track hocche, kon ta hocche na.

### Ekta shohoj example

```
echo "Hello Git" > readme.txt
git status
```

Ei command dile, git status dekhabe "readme.txt" ekta notun file, jeta ekhono track kora hocche na.

### Ei chapter e mone rakhar kotha

Repository holo ekta folder jeta Git track kore. git init diye notun repository banano hoy. git status diye dekha jay ki obostha ache.

### Interview e ki jigges kore

"Repository ki?" Uttor: Repository holo ekta folder jeta Git track kore, ar tar bhitore shob file er change history thake.

## Chapter 4: Commit — kaj ke shove kora

### Commit ki

Commit holo ekta "photo" tomar code er, ekta nirdishto shomoy e. Bhabo tumi tomar golpo lekhar shomoy, protibar ekta boro change korle, ekta photo tule rakho. Pore je kono photo te fire jete paro.

### Duita dhap — Add ar Commit

Git e file ke commit korar age, prothome bolte hoy "ei file ta commit korbo" — eta ke bole staging. Tarpor ashol commit kora hoy.

Step 1 — Add (staging)

```
git add readme.txt
```

Eta bole "readme.txt ke porer commit e nao". Jodi onek file thake, shob ekshathe add korte:

```
git add .
```

Ei . mane "shob file".

### Step 2 — Commit

```
git commit -m "Prothom commit, readme file banano hoyeche"
```

-m mane "message" — ei commit ta ki karone kora hocche, chhoto kore lekha. Ei message ta khub guruttopurno, karon pore eta pore bujha jay ki change hoyeche.

### Ekta shohoj example — shob ekshathe

```
echo "Hello Git" > readme.txt
git add readme.txt
git commit -m "readme file banano hoyeche"
```

### Keno duita dhap — Add ar Commit alada

Eta ekta bhalo jinish, karon tumi shob file na diye, shudhu je file gulo ready shei gulo i commit korte paro. Dhoro tumi 3 ta file bodlecho, kintu 1 ta file er kaj ekhono shesh hoyni — tumi shudhu 2 ta file add kore commit korte paro.

### Bhalo commit message likhar niyom

"fixed bug" er bodole "login page er password check korar bug thik kora hoyeche" — ei rokom, kaj ta thik ki, shohoje bujha jay emon likho.

### Ei chapter e mone rakhar kotha

Commit holo code er ekta "photo", nirdishto shomoy e. git add diye file ke porer commit er jonno prostut kora hoy, git commit -m diye ashol commit kora hoy, message shoho.

### Interview e ki jigges kore

"git add ar git commit er modhye pethok ki?" Uttor: git add file ke "staging area" te nay, mane bole "ei file ta porer commit e jabe". git commit ashole shei change gulo ke Git er history te shthayi bhabe shove kore, ekta message shoho.

## Chapter 5: Commit history dekha

### Shob commit dekha

```
git log
```

Ei command dile, shob commit dekha jabe — kobe kora hoyeche, ke koreche, ki message deya hoyeche.

### Choto kore dekha

```
git log --oneline
```

Ei command diye protita commit ekta line e dekha jay, lomba na hoye.

### Ekta commit er bistarito dekha

```
git show <commit-id>
```

Commit ta chhoto ekta shongkha diye chena jay (jemon a1b2c3d), jeta git log e dekha jay. Ei ID diye ekta nirdishto commit er shob detail dekha jay.

### Duita commit er modhye pethok dekha

```
git diff
```

Ei command diye dekha jay ekhon porjonto ki notun change hoyeche, jeta ekhono commit kora hoyni.

### Ei chapter e mone rakhar kotha

git log diye shob commit dekha jay. git log --oneline diye choto kore dekha jay. git diff diye ekhono commit na kora change dekha jay.

### Interview e ki jigges kore

"Kibhabe dekhba ekta project e ki ki change hoyeche?" Uttor: git log diye shob commit er history dekha jay, ar git diff diye ekhono commit na kora notun change dekha jay.

## Chapter 6: Branch — alada alada rasta

### Ekta shohoj golpo

Dhoro tumi ekta golpo lekhcho. Golpo ta already shesh, ar sheta bhalo cholche. Kintu tumi ekta notun idea try korte chao — hoyto notun character add korte chao. Kintu jodi eta bhalo na hoy, tumi original golpo ta nosto korte chao na.

Ei jonno tumi ekta "copy" banao, notun idea shei copy te try koro. Bhalo hole, original golpo te jog koro. Na hole, copy ta fele dao, original ta thiki ache.

Ei "copy" ta i Git e Branch.

### Branch ki

Branch holo code er ekta alada "line", jekhane tumi notun kaj korte paro, original code ke chhuye na diye.

### Default branch — main

Prottek repository te shurute ekta branch thake, naam shadharonoto main (age ekhon eta master naam o hoto).

### Shob branch dekha

```
git branch
```

### Notun branch banano

```
git branch notun-feature
```

Ei branch e jaowa (switch kora)

```
git checkout notun-feature
```

### Banano ar switch kora — ekshathe

```
git checkout -b notun-feature
```

Ei command ekta notun branch banay, ar shathe shathe shei branch e chole jay.

### Keno branch eto dorkari

Team kaj e, prottek jon nijer nijer branch e kaj kore, jate keu jokhon kono notun feature banachhe, tokhon main branch ta (jeta production e cholche) nosto na hoy. Kaj shesh hole, shei branch er kaj main e jog kora hoy (porer chapter e dekhbo, merge diye).

### Ei chapter e mone rakhar kotha

Branch holo code er ekta alada "copy", jekhane notun kaj kora jay, original ke na chhuye. git branch diye notun branch banano jay, git checkout diye shei branch e jaoya jay. Default branch er naam shadharonoto main.

### Interview e ki jigges kore

"Branch keno babohar kora hoy?" Uttor: Branch diye tumi notun feature ba fix niye kaj korte paro, main code ke na chhuye. Kaj shesh hole, main branch e jog kora hoy. Eta team ke ekshathe, alada alada kaj korte dey, kono conflict chara.

## Chapter 7: Merge — duita rasta ke jora lagano

### Merge ki

Merge holo duita branch er kaj ke ekshathe jora lagano. Dhoro tumi ekta branch e notun kaj koreche, ekhon shei kaj ta main branch e niye ashte chao. Eta i merge.

### Kibhabe merge kora hoy

Prothome, jekhane merge korte chao (shadharonoto main), shei branch e jaoya lage:

```
git checkout main
```

Tarpor, arek branch er kaj ke ei branch e niye ashar command:

```
git merge notun-feature
```

Ei command er por, notun-feature branch e ja ja change hoyeche, shob main branch e jog hoye jabe.

### Ekta shohoj example, shuru theke shesh

```
git checkout -b notun-feature
echo "notun jinish" >> readme.txt
git add readme.txt
git commit -m "notun jinish jog kora hoyeche"
git checkout main
git merge notun-feature
```

### Merge hoye gele branch muche felte paro

```
git branch -d notun-feature
```

Ei -d mane delete — branch ta ar dorkar nai, karon kaj ta main e chole geche.

### Ei chapter e mone rakhar kotha

Merge diye duita branch er kaj ekshathe jora lagano hoy. Prothome jei branch e merge korte chao shei ta e jao, tarpor git merge <branch-naam> command dao. Kaj shesh hole branch muche fela jay.

### Interview e ki jigges kore

"Merge ki, ar kibhabe kora hoy?" Uttor: Merge diye ekta branch er kaj arek branch e (shadharonoto main e) niye ashaay. Prothome target branch e jete hoy (git checkout main), tarpor git merge <branch> command diye kaj jog kora hoy.

## Chapter 8: Conflict — jokhon duijon ekii jayga bodlay

### Shomossa ta ki

Dhoro duijon manush ekii file er ekii line change korlo, alada alada branch e. Jokhon merge korte jabe, Git bujhte parbe na kon change ta rakhbe. Eta i Conflict.

### Conflict dekhte kemon lage

Jokhon conflict hoy, file er bhitore erokom kichu ashe:

<<<<<<< HEAD Ei line ta main branch er ======= Ei line ta notun-feature branch er >>>>>>> notun-feature

Ei chihno gulo Git nijei jog kore dey, jate tumi dekhte paro kon jaygay duita alada version ache.

### Conflict thik kora

Ghabrabe na, eta khub shadharon ekta byapar, prottek Git babohar kari ei shomossay pore. Thik korte:

Prothome, file ta khulo. Dekho <<<<<<<, =======, ar >>>>>>> chihno gulo kothay ache. Decide koro kon version ta rakhbe, ba duitai rakhte chao kina. Chihno gulo (<<<<<<<, =======, >>>>>>>) muche fele, file ta thik moto lekho. Tarpor:

```
git add readme.txt
git commit -m "conflict thik kora hoyeche"
```

### Conflict emonbhabe ashte na deoar upay

Choto choto commit koro, ghono ghono. Jotoi lomba shomoy dhore alada branch e kaj korba, totoi conflict hoyar shombhabona beshi. Team er shathe kotha bolo, ke kon file e kaj korche.

### Ei chapter e mone rakhar kotha

Conflict hoy jokhon duijon ekii jaygay alada change korle. Git file er bhitore <<<<<<<, =======, >>>>>>> chihno diye dekhay kothay shomossa. File ta hate diye thik kore, abar add ar commit korte hoy.

### Interview e ki jigges kore

"Merge conflict ki, ar kibhabe thik korba?" Uttor: Merge conflict hoy jokhon duita branch ekii file er ekii jaygay alada change kore. Git file er bhitore duita version dekhay chihno diye. File ta hate diye thik kore, tarpor abar add ar commit korte hoy.

## Chapter 9: GitHub ki, ar keno lage

### Git ar GitHub — pethok ta bujho

Etokkhon amra shob kaj nijer computer e korlam. Kintu tomar computer noshto hoye gele, ba harie gele — shob kaj o harie jabe. Ar team kaj korar shomoy, tomar code onno der shathe share korte hobe kibhabe?

Ei jonno GitHub. GitHub holo ekta website jekhane tumi tomar Git repository ke online rakhte paro. Bhabo eta ekta cloud storage, kintu code er jonno.

Git ekta tool (tomar computer e chole), GitHub ekta website (jekhane tumi shei code online rakho). Duita alada jinish, kintu ekshathe kaj kore.

### GitHub e account banano

Prothome github.com e giye, ekta free account banao.

### GitHub e ekta repository banano

GitHub website e giye, "New Repository" button e click koro. Ekta naam dao, tarpor "Create" e click koro. GitHub tomake koyekta command dekhabe, jeta diye tumi nijer computer er code ke GitHub er shathe jog korba (porer chapter e dekhbo).

### Keno GitHub eto babohar hoy

Code ta safe thake, computer noshto hoyeo harabe na. Team er shobai ekshathe kaj korte pare. Kaj dekhano jay — jemon resume e, GitHub link diye nijer kaj dekhano hoy. Onek company GitHub e i shob code rakhe.

### Ei chapter e mone rakhar kotha

Git holo tool jeta tomar computer e chole. GitHub holo website jekhane shei code online rakha hoy. GitHub diye code safe thake, team kaj kora jay, ar nijer kaj dekhano jay.

### Interview e ki jigges kore

"Git ar GitHub er modhye pethok ki?" Uttor: Git holo ekta version control tool, jeta tomar computer e chole ar file er change track kore. GitHub holo ekta website, jekhane Git repository online rakha hoy, jate share kora jay ar backup thake.

## Chapter 10: Remote — nijer computer theke GitHub e pathano

### Remote ki

Remote mane holo GitHub e thaka tomar repository ta, tomar computer theke connect kora. Bhabo eta ekta thikana, jekhane tumi tomar code pathabe.

### Nijer computer er repository ke GitHub er shathe jog kora

GitHub e repository banar por, ekta link (URL) pabe, jeta erokom dekhte:

```
https://github.com/tomar-username/myproject.git
```

Ei command diye jog koro:

```
git remote add origin https://github.com/tomar-username/myproject.git
```

"origin" ekta naam, jeta Git shadharonoto GitHub er remote ke deoa hoy. Tumi onno naam o dite paro, kintu "origin" shobcheye common.

### Remote dekha

```
git remote -v
```

Eta dekhabe kon remote gulo jog kora ache.

### Push — code GitHub e pathano

Ekhon nijer commit gulo GitHub e pathate:

```
git push origin main
```

Ei command mane — "origin" (GitHub) e, "main" branch ta pathao.

### Prothom bar push korar shomoy

Prothom bar, GitHub tomar username-password (ba token) chaite pare. Eta thik moto dile, code upload hoye jabe. GitHub website e giye dekhte parba, code ta chole geche.

### Ei chapter e mone rakhar kotha

Remote holo GitHub er thikana, jeta tomar computer er shathe jog kora hoy. git remote add origin diye jog kora hoy. git push origin main diye code GitHub e pathano hoy.

### Interview e ki jigges kore

"git push ki kore?" Uttor: git push tomar computer er commit gulo ke, GitHub (ba onno remote) e pathay, jate code online thake ar team er shobai dekhte pare.

## Chapter 11: Clone ar Pull — GitHub theke neya

### Clone ki

Clone holo GitHub e thaka ekta repository ke, nijer computer e download kora, shob history shoho.

```
git clone https://github.com/kono-username/kono-project.git
```

Ei command dile, GitHub theke shei puro project ta (shob file, shob commit history) tomar computer e chole ashbe, ekta notun folder e.

### Keno Clone lage

Dhoro tumi ekta team e join korle, ar tader age theke chola ashchhe ekta project ache GitHub e. Tumi shudhu clone koro, ar shei project ta nijer computer e chole ashbe, kaj shuru korar jonno.

### Pull ki

Pull holo — jodi GitHub e notun kichu change hoyeche (jemon tomar teammate notun kaj push korche), tumi shei notun change gulo nijer computer e niye ashar upay.

```
git pull origin main
```

Ei command mane — "origin" (GitHub) theke, "main" branch er notun change gulo nao.

### Clone ar Pull er modhye pethok

Clone shudhu ekbar hoy — prothom bar jokhon tumi ekta project nijer computer e ante chao. Pull barbar hoy — jokhon tumi already project ta nijer computer e rekhecho, kintu GitHub e notun change ashche, tumi shei change gulo update korte chao.

### Ekta shohoj daily routine

Kaj shuru korar age:

```
git pull origin main
```

Kaj kore commit kora:

```
git add .
git commit -m "aj ki kaj hoyeche tar chhoto lekha"
```

Kaj GitHub e pathano:

```
git push origin main
```

Ei tinta command i ekjon DevOps engineer er din-protidin er kaj.

### Ei chapter e mone rakhar kotha

Clone diye GitHub theke ekta project prothom bar download kora hoy. Pull diye GitHub e thaka notun change gulo tomar computer e niye ashaay. Clone ekbar, Pull barbar.

### Interview e ki jigges kore

"Clone ar Pull er modhye pethok ki?" Uttor: Clone diye ekta repository prothom bar download kora hoy, shob history shoho. Pull diye already download kora repository te, GitHub er notun change gulo update kora hoy.

## Chapter 12: Pull Request — kaj joma deya ar review kora

### Shomossa ta ki

Team kaj e, tumi chao na je tomar kaj shorashori main branch e chole jak, kono check chara. Karon jodi bhul kichu thake, puro project noshto hote pare. Tai ekta upay lage — kaj ta age dekhano, review kora, tarpor main e jog kora.

### Pull Request (PR) ki

Pull Request holo ekta request, jekhane tumi bolo — "amar branch er kaj main e jog korte chai, ekbar dekhe nao". Team er onno keu ei kaj ta dekhe, comment kore, ar thik thakle "approve" kore. Tarpor shei kaj main e jay.

### Kibhabe Pull Request banano hoy

Prothome, nijer branch e kaj kore, GitHub e push koro:

```
git checkout -b notun-feature
(kaj koro, add-commit koro)
git push origin notun-feature
```

Tarpor GitHub website e jao, "Compare & pull request" button dekhbe. Click kore, ekta chhoto description lekho ki kaj korecho, tarpor "Create Pull Request" e click koro.

### Review process

Team er onno keu ashbe, tomar code dekhbe, comment korte pare "eta ei rokom korle bhalo hoto", ba shorashori "Approve" korte pare. Tumi comment onujayi change kore abar push korte paro, PR ta apni update hoye jabe.

### Merge kora

Shob thik thakle, "Merge Pull Request" button e click korle, tomar kaj ta main branch e chole jabe.

### Keno Pull Request eto important DevOps e

Real company kaj e, kono code shorashori main e jayna, PR chara. Ei process ta code ke bhalo rakhe, bhul age dhora pore, ar shobai jane ki change hocche.

### Ei chapter e mone rakhar kotha

Pull Request diye ekta branch er kaj main e jog korar age, review kora hoy. GitHub e branch push kore, "Create Pull Request" kore, team review kore, tarpor merge kora hoy. Real company kaj e eta prai shobshomoy babohar hoy.

### Interview e ki jigges kore

"Pull Request ki, ar keno babohar kora hoy?" Uttor: Pull Request holo ekta upay, kaj ke main branch e jog korar age, team ke review korte deya. Eta code quality bhalo rakhe, ar bhul age dhora pore, production e jaowar age.

## Chapter 13: .gitignore — kichu file bad deya

### Shomossa ta ki

Prottek project e kichu file thake, jeta Git e rakha uchit na — jemon password thaka file, ba boro boro temporary file jeta code na. Jodi ei file gulo bhulei commit hoye jay, boro shomossa hote pare.

### Shomadhan — .gitignore

.gitignore ekta chhoto text file, jekhane tumi bolo Git ke — "ei file/folder gulo kokhono track korba na".

### Ekta example

Project er root folder e ekta .gitignore file banao:

.env __pycache__ node_modules *.log

### Ei file ta ki bole

`.env` — password/secret thaka file, kokhono commit hobe na. __pycache__ — Python er temporary folder, dorkar nai. node_modules — boro boro library folder, dorkar nai (eta requirements diye abar banano jay). *.log — shob .log file bad, ei * mane "jekono naam".

### Keno eta khub guruttopurno

Jodi .env file bhulei GitHub e chole jay, ar tar bhitore password thake, jekeu shei password dekhte pabe. Ei jonno .gitignore prottek project e prothom theke i thakle bhalo.

### Ei chapter e mone rakhar kotha

.gitignore file diye Git ke bola hoy kon file/folder track korba na. Password thaka file, temporary file, boro library folder — egulo shadharonoto .gitignore e rakha hoy.

### Interview e ki jigges kore

".gitignore ki, ar keno lage?" Uttor: .gitignore ekta file jeta bole dey Git ke, kon file/folder track korba na. Eta password thaka file, temporary file egulo bhulei commit hoye jaowa theke bachay.

## Chapter 14: Bhul hole ki korba — undo kora

### Ghabrabe na

Git e prai shob bhul thik kora jay. Ei chapter e kichu shadharon shomossa ar shomadhan dekhbo.

### Last commit er message bodlate chao

```
git commit --amend -m "notun message"
```

Eta last commit er message ke bodle dey.

### File e change korle, kintu commit korar age mon bodle gele

Dhoro tumi ekta file bodleche, kintu ekhon chao age r moto hoye jak:

```
git checkout -- readme.txt
```

Eta readme.txt ke last commit er obosthay fire niye jabe.

### Add kora file ke abar unstage korte chao

Dhoro tumi git add korecho, kintu ekhon chao na oi file ta ei commit e jak:

```
git reset readme.txt
```

Eta file ta staging theke ber kore dey, kintu file er bhitorer change thake.

### Ekta puro commit ke undo korte chao

Jodi tumi commit kore felle, kintu ekhon mone hocche eta bhul chilo:

```
git revert <commit-id>
```

Ei command notun ekta commit banay, jeta age r commit ta ke ulta kore dey. Eta safe, karon history muche jay na, shudhu ekta notun "ulta" commit jog hoy.

### Ekta shabdhanbani

Ekta command ache git reset --hard, jeta shorashori shob change muche fele, kono trace na rekhe. Eta khub shoktishali ar bipojjonok, tai shurute eta babohar na kora i bhalo.

### Ei chapter e mone rakhar kotha

git checkout -- <file> diye ekta file er notun change bad deya jay. git reset <file> diye staging theke ber kora jay. git revert <commit-id> diye ekta puro commit ke safely ulta kora jay.

### Interview e ki jigges kore

"Kibhabe ekta commit undo korba, safely?" Uttor: git revert <commit-id> babohar kore. Eta notun ekta commit banay jeta age r commit er change ke ulta kore dey, kintu history muche felena, tai eta safe.

## Chapter 15: Ekta project — shob mile

Ei project ta korle, tumi ei boi er shob shekha jinish ekshathe practice korba.

### Step 1 — GitHub e ekta notun repository banao

Naam dao "my-first-project", public rakho.

### Step 2 — Nijer computer e clone koro

```
git clone https://github.com/tomar-username/my-first-project.git
cd my-first-project
```

### Step 3 — Ekta file banao, commit koro

```
echo "Amar prothom DevOps project" > README.md
git add README.md
git commit -m "README file jog kora hoyeche"
git push origin main
```

### Step 4 — Ekta notun branch banao

```
git checkout -b add-notes
```

### Step 5 — Notun branch e kaj koro

```
echo "Ekhane notun kichu note thakbe" > notes.txt
git add notes.txt
git commit -m "notes file jog kora hoyeche"
git push origin add-notes
```

### Step 6 — GitHub e giye Pull Request banao

"add-notes" branch theke "main" e Pull Request banao, description likho, ar nijer PR ta Merge koro.

### Step 7 — Local e abar main branch e giye pull koro

```
git checkout main
git pull origin main
```

### Ki dekhba

Ekhon dekhbe notes.txt file ta main branch e o chole eshechhe. Puro flow ta — branch banano, kaj kora, push kora, PR banano, merge kora — eta i real DevOps team er din-protidin er kaj.

### Ei chapter e mone rakhar kotha

Nijer hate ekta repository banao, branch banao, kaj koro, GitHub e push koro, Pull Request banao, merge koro. Ei ekta project e shob kichu ekshathe practice hobe.

## Chapter 16: Interview er proshno

### Shobcheye common proshno gulo

"Git ki?" — Ekta tool jeta file er change gulo mone rakhe, jate purono version e fire jaowa jay.

"Git ar GitHub er pethok ki?" — Git tool, computer e chole. GitHub website, jekhane code online rakha hoy.

"Branch keno babohar kora hoy?" — Notun kaj korar jonno, original code ke na chhuye.

"Merge conflict ki?" — Jokhon duijon ekii jaygay alada change kore, Git bujhte pare na kon ta rakhbe.

"Pull Request ki?" — Kaj ke main branch e jog korar age, team ke review korte deya.

"Clone ar Pull er pethok ki?" — Clone ekbar, prothom download. Pull barbar, notun change ante.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "Branch babohar kori, jate main code ke na chhuye notun kaj kora jay" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview e proshno gulo shohoj — Git vs GitHub, Branch, Merge conflict, Pull Request, Clone vs Pull. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Git ar GitHub er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Repository banate paro, commit korte paro. Branch banate ar merge korte paro. GitHub e code push ar pull korte paro. Pull Request diye team kaj korte paro. Bhul hole undo korte paro.

### Erpor ki

Ekhon Git, Docker, Linux, Networking, Python — shob mile geche. Porer step CI/CD — jekhane GitHub e code push korle, automatic bhabe test, build, ar deploy hoy. Ei gulo shob ekshathe mile ekta real DevOps pipeline banabe.

### Shobcheye boro kotha

Chapter 15 er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
