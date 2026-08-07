# Linux Shekhar Complete Boi

## Shurur Kotha

Ei boi ta tomar jonno, je ekdom kichu jane na. Ami dhore nichhi tumi Linux er naam shunecho kintu kokhono use koroni. Kono somossa nai. Amra ekdom prothom theke shuru korbo, dhire dhire.

Protita jinis ami tinbhabe bujhabo:

Prothome bolbo jinis ta ki, ekta shohoj example diye. Tarpor bolbo eta keno dorkar, ashol kaje kibhabe lage. Sheshe dekhabo kibhabe nije hate korba, command likhe.

Ekta onurodh — shudhu pore jeyo na. Protita command nijer hate type koro. Linux hate na chalale shekha jay na, thik jemon shatar shudhu boi pore shekha jay na.

Cholo shuru kori.

## Chapter 1: Linux ashole ki

### Shohoj kothay

Tomar phone e jemon Android ache, computer e jemon Windows ache — Linux thik sherokom ekta operating system. Operating system mane holo shei mul software jeta puro computer chalay, tomar shob app ke jayga dey, keyboardmouse ke kaj koray.

Tahole Windows thakte Linux keno? Karon prithibir prai shob boro server — mane jeshob shoktishali computer diye Facebook, YouTube, Google chole — shegulo Linux diyei chole. Amazon er cloud (AWS), Docker, Kubernetes —

shobkichur niche Linux.

Ekta example dei. Dhoro ekta boro restaurant ache. Shamne shundor jhokjhoke dining room jekhane customer boshe — eta holo Windows, dekhte shundor, use kora shohoj. Ar pechoner rannaghor jekhane ashol kaj hoy, jekhane chef ra kaj kore — eta holo Linux. Ekjon shadharon manush dining room ei khushi, kintu je restaurant chalay take rannaghor jante hoy.

Tumi DevOps engineer hote chao, mane tumi shei lok je rannaghor shamlay. Tai tomake Linux jantei hobe.

### Linux er kichu naam

Linux er onek gulo version ache, egulo ke bole distribution ba shongkhepe “distro”. Jemon:

Ubuntu — shobcheye popular, shekhar jonno shobcheye shohoj. Amra eta i use korbo.

Aro ache CentOS, Debian, Red Hat, Fedora. Egulo ektu alada kintu mul jinis eki. Ekta shikhle baki gulo shohoj lage.

### Ei chapter e mone rakhar kotha

Linux ekta operating system, thik Windows er moto. Kintu server ar cloud er duniyay Linux i raja. DevOps korte hole Linux jana baddhotamulok. Amra Ubuntu diye shikhbo.

## Chapter 2: Terminal — Linux er shathe kotha bolar jayga

### Shohoj kothay

Windows e tumi shob kaj mouse diye click kore koro. Kintu Linux server e shad-

haronoto kono chobi-wala screen thake na, shudhu ekta kalo window thake jekhane tumi likhe command dao. Ei kalo window take bole terminal.

Prothome odbhut lagbe. Mone hobe, mouse diye click korlei to hoy, likhte hobe keno? Kintu ekbar obhyash hole dekhbe terminal diye onek druto kaj hoy. Ar server e to mouse nai-i, tai terminal chara upay nai.

Terminal e tumi ekta line likho, Enter chapo, Linux shei kaj ta kore dey. Ei lekha command take bole command. Ar je jaygay tumi likho, shei line take bole command line.

### Ekta example

Dhoro tumi terminal e likhle:

```
date
```

Enter chaple Linux tomake ajker tarikh ar shomoy dekhabe. Ei `date` holo ekta command. Ebhabe shoto shoto command ache, protita r alada kaj.

### Prompt ki

Terminal khulle tumi erokom kichu dekhbe:

```
user@computer:~$
```

Eta ke bole prompt. Eta tomake janachhe je Linux tomar command er jonno opekkha korche. `$` chinho tar pore tumi likhbe. Bhoy peyo na, eta shudhu ekta shongket je “likho ekhane”.

### Ei chapter e mone rakhar kotha

Terminal holo shei kalo window jekhane tumi likhe Linux ke command dao. Server e kaj korte hole terminal chara upay nai. Bhoy na peye type kora shuru koro.

## Chapter 3: File ar Folder — shobkichu gochano thake jevabe

### Shohoj kothay

Tomar phone e jemon chobi ek jaygay, gaan arek jaygay thake — Linux e o shob file gochano thake folder er bhitore. Linux e folder ke bole directory. Mane directory ar folder eki jinis, shudhu naam alada.

Linux er shob file ar directory ekta gacher moto shajano. Ei gacher gora ba shurur jayga take bole root, ar eta lekha hoy `/` diye. Ekhan thekei shob shuru.

Ekta example dei. Dhoro tomar barir thikana erokom: desh > shohor > elaka > bari. Linux e o file er thikana erokom:

```
/home/user/documents/notes.txt
```

Ekhane `notes.txt` holo file, ar sheta ache `documents` directory te, jeta ache `user` er bhitore, jeta ache `home` er bhitore, jeta shuru hoyeche `/` (root) theke. Ei puro thikana take bole path.

### Kichu gurutwopurno directory

Linux e koyekta directory prai shobshomoy thake, eder kaj jana bhalo:

`/home` — ekhane shob user er nijer jinishpotro thake. Tomar file ekhane.

`/etc` — ekhane thake configuration file, mane bibhinno software kibhabe cholbe tar setting.

`/var` — ekhane thake log file, mane ki ki ghotche tar record.

`/tmp` — osthayi file, kichukhon por muche jay.

`/usr` — bibhinno program ar software thake ekhane.

Ekhon egulo mukhosto korar dorkar nai. Kaj korte korte mone theke jabe.

### Ei chapter e mone rakhar kotha

Linux e folder ke bole directory. Shob file ekta gacher moto shajano, jar shuru `/` (root) theke. Ekta file er puro thikana ke bole path.

## Chapter 4: Prothom koyekta Command — cholafera kora

Ekhon amra ashol kaj shuru korbo. Ei command gulo diye tumi Linux er bhitore ghoraghuri korba, thik jemon phone e ek folder theke arek folder e jao.

### pwd — ami ekhon kothay

`pwd` mane “print working directory”. Eta tomake bole dey tumi ekhon kon directory te acho.

```
pwd
```

Likhe Enter chaple dekhbe kichu ekta ashbe, jemon `/home/user`. Mane tumi ekhon oi jaygay acho. Jokhoni hariye jabe, `pwd` diye jene nao kothay acho.

### ls — ekhane ki ki ache

`ls` mane “list”. Eta dekhay bortoman directory te ki ki file ar folder ache.

```
ls
```

Aro bistarito dekhte chaile:

```
ls -l
```

Eta protita file er pashe aro tottho dekhabe — ke baniyeche, koto boro, kobe banano. Ar lukano file dekhte chaile:

```
ls -la
```

Ei `-l` ar `-a` ke bole option ba flag. Era command er kaj ektu bodle dey. Prai shob command ei dhoroner flag ney.

### cd — ek jayga theke arek jaygay jawa

`cd` mane “change directory”. Eta diye tumi ek directory theke arek directory te jao.

```
cd documents
```

Eta tomake `documents` directory er bhitore niye jabe. Pechone fire jete chaile, mane ek dhap upore:

```
cd ..
```

Ei `..` mane “ager directory”. Ar shorashori nijer home e firte chaile shudhu:

```
cd
```

Likhlei hobe.

### Ekta choto onushilon

Terminal khule ei kaj gulo koro eke eke:

Prothome `pwd` diye dekho kothay acho. Tarpor `ls` diye dekho ki ki ache. Tarpor kono ekta folder e `cd` diye dhuko, abar `pwd` diye dekho ebar kothay acho. Sheshe `cd ..` diye fire esho.

Ei kaj ta koyekbar korlei tomar hat obhyosto hoye jabe.

### Ei chapter e mone rakhar kotha

`pwd` bole tumi kothay acho. `ls` dekhay ki ki ache. `cd` diye ek jayga theke arek jaygay jao. `cd ..` diye ek dhap pechone jao.

## Chapter 5: File ar Folder banano, shorano, muche fela

Ebar tumi nije file ar folder banabe, naam bodlabe, muchbe. Egulo rojkar kaj.

### mkdir — notun folder banano

`mkdir` mane “make directory”.

```
mkdir myfolder
```

Eta `myfolder` name ekta notun folder banabe. `ls` diye dekho, shottii toiri hoyeche.

### touch — khali file banano

```
touch notes.txt
```

Eta `notes.txt` name ekta khali file banay. Pore ete lekha jabe.

### cp — file copy kora

`cp` mane “copy”.

```
cp notes.txt backup.txt
```

Eta `notes.txt` er ekta copy banabe `backup.txt` name. Mul file ta thekei jabe.

### mv — file shorano ba naam bodlano

`mv` mane “move”. Eta dui kaj kore — file shorano, ar naam bodlano.

```
mv notes.txt mynotes.txt
```

Eta `notes.txt` er naam bodle `mynotes.txt` kore debe. Ar kono folder e shorate chaile:

```
mv mynotes.txt myfolder/
```

Eta file take `myfolder` er bhitore niye jabe.

### rm — file muche fela

`rm` mane “remove”. Shabdhan, eta ekbar muchle ferot ashe na. Windows er recycle bin er moto kichu nai.

```
rm backup.txt
```

Folder muchte chaile ektu alada:

```
rm -r myfolder
```

Ei `-r` mane folder er bhitorer shobkichushoho muche felo.

Ekta boro shotorkota: kokhono `rm` `-rf` `/` likho na. Eta puro system muche felar chesta kore. Eta ekta bikhyato bhoyongkor bhul. Mone rakho, `rm` diye ja muchbe ta ar firbe na, tai bhebe chinte mucho.

### Ekta choto onushilon

Ekta folder banao `mkdir practice` diye. Bhitore dhuko `cd practice`. Ekta file banao `touch test.txt`. Copy koro, naam bodlao, tarpor muche felo. Ebhabe hat paka koro.

### Ei chapter e mone rakhar kotha

`mkdir` folder banay, `touch` khali file banay, `cp` copy kore, `mv` shoray ba naam bodlay, `rm` muche fele. Muche felar age shobshomoy dubar bhabo, karon ferot ashe na.

## Chapter 6: File er bhitore ki ache — pora ar lekha

File to banale, ekhon tar bhitore ki ache sheta dekhte hobe, ar likhteo hobe.

### cat — puro file ekbare dekha

`cat` diye ekta file er puro lekha screen e dekha jay.

```
cat notes.txt
```

Choto file er jonno eta thik ache. Kintu file onek boro hole shob ekshathe bheshe jabe, pora jabe na.

### less — boro file dhire dhire pora

Boro file porte `less` bhalo.

```
less bigfile.txt
```

Eta file ta page by page dekhay. Tir chinho (arrow key) diye upor-nich korte parbe. Ber hote chaile `q` chapo.

### head ar tail — shuru ba shesh dekha

Shudhu file er prothom koyek line dekhte:

```
head notes.txt
```

Shudhu shesh koyek line dekhte:

```
tail notes.txt
```

Ekta darun kajer jinis:

```
tail -f logfile.txt
```

Ei `-f` mane “follow”. Eta file ta khule boshe thake, ar notun kichu jog hole shathe shathe dekhay. Server er log dekhar shomoy eta khub kaje lage — mane ki ghotche ta live dekha.

### nano — shohoj text editor

File e likhte chaile nano shobcheye shohoj.

```
nano notes.txt
```

Eta ekta editor khulbe jekhane tumi shorashori likhte parbe, thik notepad er moto. Lekha sheshe save korte `Ctrl + O` chapo, tarpor Enter. Ber hote `Ctrl +` `X`.

Arekta editor ache jar naam vim, sheta onek shoktishali kintu shurute kothin. Ekhon nano diyei cholo, pore vim shikhlei hobe.

### Ei chapter e mone rakhar kotha

`cat` puro file dekhay, `less` boro file dhire poray, `head` shuru dekhay, `tail` shesh dekhay, `tail -f` live dekhay. Likhte chaile `nano` shobcheye shohoj.

## Chapter 7: Khuje ber kora — find ar grep

Onek file er bhitor theke kichu khuje ber kora DevOps er rojkar kaj. Duto darun tool ache er jonno.

### find — file khuje ber kora

Dhoro tomar onek folder er bhitore kothao ekta file ache, kintu kothay mone nai. `find` diye khuje ber koro.

```
find . -name notes.txt
```

Ekhane `.` mane “ekhan theke shuru kore khojo”, ar `-name notes.txt` mane ei name file khojo. Eta shob folder ghete file ta kothay ache dekhiye debe.

### grep — lekhar bhitore shobdo khoja

`grep` holo shobcheye kajer ekta tool. Eta file er bhitore kono nirdishto shobdo ba lekha khuje ber kore.

```
grep "error" logfile.txt
```

Eta `logfile.txt` er bhitore joto jaygay “error” lekha ache, shob line dekhabe. Dhoro ekta server er log e hajar hajar line, kintu tumi shudhu error gulo dekhte chao — `grep` diye ek second e ber kore felbe.

Ekta mojar bepar, tumi ek command er folafol arek command e pathate paro `|` chinho diye (eta ke bole pipe):

```
cat logfile.txt | grep "error"
```

Eta o eki kaj kore. Ei pipe jinis ta Linux er ekta shoktishali dharona — ek tool er folafol arek tool e dhele dewa.

### Ei chapter e mone rakhar kotha

`find` diye file khuje ber koro naam diye. `grep` diye file er bhitore shobdo khuje ber koro. `|` (pipe) diye ek command er folafol arek command e pathao.

## Chapter 8: Permission — ke ki korte parbe

Eta ektu notun lagbe, kintu khub gurutwopurno. Interview te prai shobshomoy jigges kore.

### Shohoj kothay

Linux e protita file ar folder er ekta niyom thake — ke eta porte parbe, ke likhte parbe, ke chalate parbe. Ei niyom ke bole permission.

Keno eta dorkar? Dhoro ekta server e onek manush kaj kore. Tumi chao na je shobai tomar file bodle feluk ba muche feluk. Tai permission diye thik kora hoy ke ki korte parbe.

### Tin dhoroner kaj

Linux tin dhoroner onumoti dey:

read mane porar onumoti, shongkhepe `r`. write mane lekha ba bodlanor on- umoti, shongkhepe `w`. execute mane chalanor onumoti (program er jonno), shongkhepe `x`.

### Tin dhoroner manush

Ar ei onumoti gulo tin dol er jonno alada kore dewa hoy:

owner — je file ta baniyeche. group — ekta dol jader eki odhikar. others — baki shobai.

### Dekhte kemon

`ls -l` dile tumi dekhbe protita file er shurute erokom kichu:

```
-rwxr-xr--
```

Eta porar niyom: prothom okkhor bad dao. Tarpor tin tin kore bhag koro.

Prothom tin `rwx` — owner porte, likhte, chalate parbe. Porer tin `r-x` — group porte ar chalate parbe, likhte parbe na. Shesh tin `r--` — others shudhu porte parbe.

### chmod — permission bodlano

`chmod` diye permission bodlano jay. Er ekta shohoj shongkhar niyom ache.

Protita onumoti r ekta shongkha: read = 4, write = 2, execute = 1. Jog kore hishab hoy.

Jemon `7` mane 4+2+1 = pora, lekha, chalano — shob onumoti. `5` mane 4+1 = pora ar chalano. `4` mane shudhu pora.

Tai tumi jokhon likho:

```
chmod 755 myfile
```

Er mane — owner pay 7 (shob), group pay 5 (pora+chalano), others pay 5 (pora+chalano). Ei `755` khub common, prai i use hoy.

Arekta common: `chmod 644` mane owner pora+lekha, baki ra shudhu pora.

### chown — malik bodlano

`chown` diye file er owner bodlano jay.

```
chown user2 myfile
```

Eta file tar malik baniye debe `user2` ke. Ei kaj korte shadharonoto barti kho- mota lage (porer chapter e sudo dekho).

### Ei chapter e mone rakhar kotha

Permission thik kore ke file porte, likhte, chalate parbe. Tin dol: owner, group, others. `chmod` diye permission bodlao, shongkhay read=4, write=2, execute=1. `chmod 755` mone rakho, khub kaje lage.

## Chapter 9: sudo ar Root — shobcheye khomotashali user

### Shohoj kothay

Linux e ekjon bishesh user ache jar naam root. Ei root shob korte pare — jekono file bodlate, muchte, notun software boshate, shob. Eke bola jay Linux er prodhan ba administrator.

Kintu root hoye shobshomoy kaj kora bipojjonok. Karon ekta bhul command puro system nosto kore dite pare, keu thamanor nai. Tai shabhabik kaje amra shadharon user hishebe thaki, ar jokhon barti khomota lage tokhon `sudo` use kori.

### sudo — shamoyik barti khomota

`sudo` mane “super user do”. Kono command er age `sudo` lagale sheta root er khomota niye chole, shudhu oi ekbarer jonno.

```
sudo apt update
```

Ekhane software update korte barti khomota lage, tai `sudo` lagano hoyeche. `sudo` dile shadharonoto tomar password chaibe.

Kokhon `sudo` lagbe? Jokhon kono kaj korte giye “permission denied” lekha ashbe, bujhbe ei kaje barti khomota lagche, tokhon shamne `sudo` lagiye abar chesta koro.

### Ekta shotorkota

`sudo` onek shoktishali, tai shabdhane use koro. Bishesh kore `sudo` `rm` diye kichu muchte gele doshbar bhabo. Root er khomota mane kono badha nai, tai bhuleru kono khoma nai.

### Ei chapter e mone rakhar kotha

root holo Linux er shorbo-shoktiman user. Rojkar kaje amra shadharon user thaki, barti khomota lagle command er age `sudo` lagai. “permission denied” dekhle `sudo` lagbe bujhe nao.

## Chapter 10: Software boshano — Package Manager

### Shohoj kothay

Tomar phone e jemon Play Store ba App Store theke app namao, Linux e o temon ekta jayga theke software namano jay. Ei bebosthake bole package manager. Ubuntu te er naam `apt`.

Software ke Linux e bole package. Ar `apt` holo shei tool jeta package khuje ene boshiye dey.

### Dorkari command gulo

Prothome shobshomoy talika update kore nao, mane kothay kon notun software ache ta jene nao:

```
sudo apt update
```

Notun software boshate:

```
sudo apt install git
```

Eta `git` namer software boshabe (eta pore khub kaje lagbe). Jekono software er naam boshiye dilei hobe.

Kono software shorate chaile:

```
sudo apt remove git
```

Lokkho koro, protita te `sudo` lagche, karon software boshano-shorano barti khomota r kaj.

### Ei chapter e mone rakhar kotha

`apt` holo Ubuntu er package manager, phone er app store er moto. `sudo apt` `update` diye talika halnagad koro, `sudo apt install naam` diye software boshao, `sudo apt remove naam` diye shorao.

## Chapter 11: Choloman Program dekha ar thamano — Process

### Shohoj kothay

Linux e joto program cholche, protita cholonto program ke bole process. Jemon ekhon tomar terminal cholche, sheta o ekta process. Ekta web server cholche, sheta o process.

Majhe majhe kono program atke jay ba beshi jayga kheye fele. Tokhon kon process cholche dekha, ar dorkar hole thamano — eta jana dorkar.

### ps ar top — ki ki cholche dekha

Ki ki process cholche dekhte:

```
ps aux
```

Eta ekta lomba talika debe shob cholonto program er. Ektu beshi hoye jay.

Aro shundor bhabe, live dekhte:

```
top
```

Eta ekta live porda khole jekhane dekha jay kon program koto CPU ar memory khachhe, upor theke niche shajano. Ber hote `q` chapo.

Aro shundor ekta version ache `htop`, kintu sheta alada boshate hoy (`sudo apt` `install htop`).

### kill — atke jawa program thamano

Kono process thamate chaile tar ekta number lage, jake bole PID (process ID). `ps` ba `top` e ei number dekha jay. Tarpor:

```
kill 1234
```

Ekhane `1234` holo shei program er PID. Eta program take thamte bole. Jodi na thame, jor kore thamate:

```
kill -9 1234
```

Ei `-9` mane kono kotha na shune jor kore bondho. Shesh upay hishebe eta use koro.

### Ei chapter e mone rakhar kotha

Cholonto protita program ke bole process. `ps aux` ba `top` diye dekho ki cholche. `top` live dekhay ke beshi CPU-memory khachhe. Atke gele `kill PID` diye thamao,

na thamle `kill -9 PID`.

## Chapter 12: Service chalano — systemctl

### Shohoj kothay

Server e kichu program shobshomoy chalu thakte hoy, jemon web server, database. Ei shobshomoy chalu thaka program gulo ke bole service. Ubuntu te service chalano-thamanor tool holo `systemctl`.

### Dorkari command

Kono service chalu ache kina dekhte:

```
systemctl status nginx
```

Ekhane `nginx` ekta web server er naam (example). Eta dekhabe service ta cholche na bondho.

Chalu korte:

```
sudo systemctl start nginx
```

Bondho korte:

```
sudo systemctl stop nginx
```

Ar computer chalu holei ei service nije nije chalu hok, emon set korte:

```
sudo systemctl enable nginx
```

### Ei chapter e mone rakhar kotha

Shobshomoy chalu thaka program ke bole service. `systemctl status` diye dekho cholche kina, `start` diye chalao, `stop` diye thamao, `enable` diye set koro jate computer chalu holei nije chalu hoy.

## Chapter 13: Log dekha — ki ghotche bujha

### Shohoj kothay

Server e kichu golmal hole shobcheye age dekhte hoy log. Log holo ekta record — kokhon ki ghoteche tar likhito hishab. Kono program keno bondho holo, kothay error holo — shob log e lekha thake.

DevOps er ordhek kaj i holo log pore shomossa khuje ber kora. Tai eta bhalo kore shekha dorkar.

### Log kothay thake

Beshirbhag log thake `/var/log` directory te. Okhane giye `ls` dile onek log file dekhbe.

```
cd /var/log
ls
```

### journalctl — system er log dekha

Ubuntu te system er log dekhar ekta shohoj tool ache:

```
journalctl -xe
```

Eta shamprotik log dekhay, notun gulo sheshe. Kono nirdishto service er log dekhte:

```
journalctl -u nginx
```

### Ager shekha kaje lagano

Mone ache age shekha `tail -f` ar `grep`? Log er shathe egulo darun kaje lage.

Live log dekhte:

```
tail -f /var/log/syslog
```

Log er bhitor shudhu error khujte:

```
grep "error" /var/log/syslog
```

Dekhle to, choto choto shekha jinis kibhabe ekshathe jora lage? Eta i Linux er shoundorjo.

### Ei chapter e mone rakhar kotha

Log holo ki ghoteche tar record, beshirbhag thake `/var/log` e. Shomossa khu- jte log pora DevOps er mul kaj. `journalctl` diye system log dekho, `tail -f` diye

live dekho, `grep` diye error khuje ber koro.

## Chapter 14: Durer Server e dhoka — SSH

### Shohoj kothay

Etokkhon tumi nijer computer e kaj korchile. Kintu ashol DevOps kaje server thake dure, cloud e. Shei durer server e dhukte hole dorkar SSH.

SSH mane “Secure Shell”. Eta ekta nirapod upay durer kono server e dhuke setake nijer terminal theke chalanor. Bhabo, tumi Bangladesh e boshe America r ekta server niyontron korcho, jeno sheta tomar shamnei ache.

### Kibhabe dhuko

```
ssh user@serveraddress
```

Ekhane `user` holo oi server er baboharkarir naam, ar `serveraddress` holo server er thikana (ekta IP number ba naam). Jemon:

```
ssh ubuntu@13.234.56.78
```

Enter dile password ba ekta bishesh key chaibe. Thikthak hole tumi ekhon oi durer server er bhitore. Ekhon joto command debe, shob oi server e cholbe, tomar nijer computer e na.

Ber hote chaile:

```
exit
```

### Key diye dhoka

Cloud e, jemon AWS e, shadharonoto password er bodole ekta key file diye dhukte hoy, jeta beshi nirapod:

```
ssh -i mykey.pem ubuntu@13.234.56.78
```

Ei `-i mykey.pem` mane “ei key file ta use koro”. AWS server banale ei key file tomake dewa hobe.

### Ei chapter e mone rakhar kotha

SSH diye durer server e nirapode dhuke setake chalano jay. `ssh user@thikana` diye dhuko. Cloud e shadharonoto key file lage, tokhon `ssh` `-i` `key.pem` `user@thikana`. Ber hote `exit`.

## Chapter 15: Choto Automation — Bash Script

Eta ei boi er shobcheye mojar chapter. Ekhane tumi shikhbe kibhabe onekgulo command ekshathe jure ekta program banate hoy, jeta nije nije kaj kore.

### Shohoj kothay

Dhoro ekta kaj tomake roj korte hoy — koyekta command eke eke chalate hoy. Barbar type kora klantikor. Tar bodole tumi shei command gulo ekta file e likhe rakhte paro, tarpor shudhu shei file chalalei shob kaj hoye jay. Ei file ke bole script, ar Linux e eta ke bole bash script.

Automation mane i eta — manush barbar ja kore, sheta ekbar script e likhe rakha, tarpor mesin ke diye korano. DevOps er mul kotha i eta.

### Prothom script

Ekta file banao `nano hello.sh` diye. Bhitore likho:

```
#!/bin/bash
echo "Hello, ami amar prothom script chalachhi"
date
```

Prothom line `#!/bin/bash` ta ekta niyom, eta bole dey eta ekta bash script. `echo` mane screen e kichu lekha dekhano. `date` to agei jano.

Save kore ber hou (`Ctrl+O`, Enter, `Ctrl+X`). Ekhon file take chalanor onumoti dao (mone ache permission?):

```
chmod +x hello.sh
```

Tarpor chalao:

```
./hello.sh
```

Dekhbe tomar lekha ar tarikh duto i eseche. Tumi tomar prothom program baniye felle.

### Variable — tottho joma rakha

Script e tumi jinis joma rakhte paro variable e:

```
#!/bin/bash
name="Rahim"
echo "Shagotom, $name"
```

Ekhane `name` ekta variable, tate “Rahim” joma ache. `$name` likhle shei jomano jinis ber hoye ashe.

### if — short dekha

Script ke shiddhanto nite shekhano jay:

```
#!/bin/bash
if [ -f notes.txt ]; then
```

```
echo "file ta ache"
else
```

```
echo "file ta nai"
fi
```

Ekhane `-f` `notes.txt` check korche file ta ache kina. Thakle ekta kotha, na thakle arekta.

### for — barbar kora

Eki kaj onekbar korte:

```
#!/bin/bash
for i in 1 2 3 4 5; do
```

```
echo "eta number $i"
done
```

Eta 1 theke 5 porjonto pachbar likhbe. Bhabo, shoto shoto file er naam bodlano lagle ei for koto kaje lagbe.

### Ekta ashol kajer script

Ebar shob jora lagai. Ei script ta disk kototuku bhore geche dekhe, beshi bhorle shabdhan kore:

```
#!/bin/bash
usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
if [ $usage -gt 80 ]; then
```

```
echo "Shabdhan! Disk $usage% bhore geche"
else
```

```
echo "Thik ache, disk $usage% babohar hochhe"
fi
```

Eta ektu jotil lagte pare, kintu bhoy nai. Eta ashole disk er obostha ber kore, 80% er beshi hole shabdhan kore. Ei dhoroner script i ashol DevOps kaje use hoy.

### Ei chapter e mone rakhar kotha

Bash script holo onek command ekshathe jure banano ekta program, jeta nije nije kaj kore. `echo` diye lekha dekhao, variable e tottho jomao, `if` diye short

dekho, `for` diye barbar koro. Automation i DevOps er pran.

## Chapter 16: cron — shomoy dhore nije nije kaj korano

### Shohoj kothay

Ager chapter e script banale. Kintu script ta ke chalabe? Tumi to roj rat 2 tay jege chalate parbe na. Ekhanei ashe cron. Cron holo Linux er ekta ghori-wala shahajjokari, je tumi je shomoy bolbe thik shei shomoy tomar script nije nije chaliye debe.

### Kibhabe set koro

`cron` er talika khulte:

```
crontab -e
```

Ete ekta file khulbe, jekhane tumi niyom likhbe. Niyom ta dekhte erokom:

```
0 2 * * * /home/user/myscript.sh
```

Ei line ta bolche — protidin rat 2 tay (minute 0, ghonta 2) ei script ta cha- lao. Shurur pachta ghor holo shomoyer hishab: minute, ghonta, din, mash, shoptaher bar. Ar `*` mane “shobshomoy”.

Shurute ei shomoyer hishab ektu kothin lage. Ekta shohoj upay ache — crontab.guru name ekta website ache jekhane shomoy boshiye dekha jay ki hobe. Tobe sheta porer kotha, apatoto dharona ta bujhlei hobe.

### Ei chapter e mone rakhar kotha

Cron diye script ke nirdishto shomoye nije nije chalano jay. `crontab -e` diye talika kholo, tarpor shomoy ar script er thikana likho. Ete kore tomake ar jege thakte hoy na, mesin nije i kaj kore.

## Shesh Kotha: Ekhon tumi kothay

Obhinondon. Tumi ekhon Linux er ekdom zero theke intermediate porjonto ese gecho. Ekbar bhabo, shurute terminal dekhe bhoy lagto, ekhon tumi script likhte paro, durer server chalate paro, log pore shomossa khujte paro.

### Tumi ekhon ki ki paro

Cholafera kora (pwd, ls, cd), file niye kaj kora (mkdir, cp, mv, rm), file poralekha (cat, less, nano), khoja (find, grep), permission bujha (chmod), barti khomota newa (sudo), software boshano (apt), process dekha-thamano (ps, top, kill), service chalano (systemctl), log pora (journalctl, tail, grep), durer server e dhoka (ssh), ar shobcheye boro kotha, script likhe automation kora.

Egulo i ekjon DevOps engineer er rojkar hatiyar.

### Ekta boro onushilon — shob ekshathe

Shekha paka korte ei project ta koro:

Ekta free AWS EC2 server banao (Ubuntu). SSH diye setate dhuko. Bhitore ekta script likho jeta disk er obostha dekhe, 80% er beshi bhorle ekta log file e shabdhanbani likhe rakhe. Tarpor cron diye set koro jeno proti ghontay script ta nije nije chole.

Ei ekta project e tumi ei boi er prai shob shekha jinis ekshathe use korba — ssh, script, permission, cron, log, shob. Eta korte parle bujhbe tumi shottii shikhecho.

### Erpor ki

Linux er porer dhap holo networking aro gobhire, tarpor Git, tarpor Docker. Kintu sheshob porer boi. Apatoto ei Linux ta hate paka koro, barbar onushilon koro. Bhit mojbut hole uporer shob tola shohoje uthbe.

Tumi bhalo korba. Lege thako.
