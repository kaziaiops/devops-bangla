# Bash Scripting for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux shikhecho — pwd, ls, cd, cat, grep ei shob command jano. Ekhon amra shikhbo ei command gulo ke jora lagie, ekta "script" banano, jeta nijei kaj kore jay, tomake bar bar command likhte hobena.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Bash Script jinish ta ki

### Ekta shohoj golpo

Dhoro tumi roj shokale ekii kaj koro — ghum theke uthe, dat majho, cha banao, khobor kagoj poro. Protidin ei kaj gulo ekii order-e koro, mone rakhar dorkar hoyna, hate-i hoye jay.

Ekhon dhoro, tumi ekta chhoto kagoj-e ei shob kaj order onujayi likhe rakhle: "1. Dat majho, 2. Cha banao, 3. Khobor kagoj poro". Ekhon jekeu ei kagoj ta porlei bujhbe ki korte hobe, order onujayi.

Bash Script thik ei kagoj-er moto, kintu computer-er jonno. Eta ekta file, jekhane Linux command gulo, order onujayi likha thake. Ei file ta chalale, computer prottek command ta ekta ekta kore, thik order-e, nijei kore jay.

### Keno DevOps-e eta eto dorkari

Mone ache Linux boi theke? Amra shikhechilam pwd, ls, cd, mkdir ei shob command. DevOps kaj-e, tomake ei rokom onek gulo command bar bar korte hobe — jemon "server-er disk koto bhorlo, check koro" ba "purono log file gulo muche felo". Ei kaj gulo protidin, ba protighonta, hate kore kora onek shomoy khay. Bash Script diye ei shob kaj automatic kore fela jay.

### Script file-er extension

Bash script file-er naam shadharonoto .sh diye shesh hoy, jemon myscript.sh. Eta ekta niyom, mustard na hole o beshirbhag shomoy eta babohar hoy.

### Ei chapter e mone rakhar kotha

Bash Script holo ekta file, jekhane Linux command gulo order onujayi likha thake. Eta chalale, computer prottek command nijei, order onujayi, kore jay. Eta DevOps-er rojkar kaj automatic korar mul upay.

### Interview e ki jigges kore

"Bash Script ki?" Uttor: Bash Script ekta text file, jekhane Linux command gulo order onujayi likha thake. Eta chalale, computer shob command gulo nijei execute kore, ekta ekta kore hate na likhe.

## Chapter 2: Prothom script — Hello World

### Ekta file banano

```
nano hello.sh
```

Eta ekta file khulbe, jekhane tumi likhte parba.

### Bhitore likho

```
#!/bin/bash
echo "Hello, ami amar prothom script chalachhi"
```

Save korte Ctrl+O chapo, tarpor Enter. Ber hote Ctrl+X.

### Prothom line ta ki mane

`#!/bin/bash` — ei line ta ekta niyom, eta bole "eta ekta bash script, bash diye chalao". Eta protita script-er ekdom prothom line-e likha uchit.

echo ki kore

echo command ta screen-e kichu lekha dekhay. Mone ache Linux boi theke?

### Script-ke chalanor onumoti deya

Chalanor age, script-ke "execute" korar onumoti dite hobe (mone ache permission chapter?):

```
chmod +x hello.sh
```

### Script chalano

```
./hello.sh
```

Ei . / mane "ei directory-r bhitorer" script ta chalao. Screen-e dekhbe "Hello, ami amar prothom script chalachhi" lekha ashbe.

### Ekta shohoj bhul jeta shobai kore

Shurute, onek shomoy manush bhule jay chmod +x korte, ar tokhon "Permission denied" error dekhay. Eta dekhle, mone koro — chmod +x diye onumoti dite hobe.

### Ei chapter e mone rakhar kotha

Script-er prothom line #!/bin/bash likha uchit. echo diye screen-e lekha dekhano hoy. chmod +x diye script-ke chalanor onumoti deya hoy, tarpor ./script-naam.sh diye chalano hoy.

### Interview e ki jigges kore

"Ekta bash script chalanor age ki korte hobe?" Uttor: chmod +x script.sh diye script-ke execute korar onumoti dite hobe, tarpor ./script.sh diye chalano jabe.

## Chapter 3: Variable — mul rakha

### Variable ki

Variable holo ekta "baksho", jar bhitore ekta mul rakha jay, ar pore shei baksho-r naam diye mul ta babohar kora jay. Mone ache Python boi theke? Bash-eo ekii dhorona.

### Ekta shohoj example

```
#!/bin/bash
naam="Rahim"
echo "Shagotom, $naam"
```

Ei script chalale dekhbe "Shagotom, Rahim" lekha ashbe.

### Kichu niyom mone rakhar moto

naam="Rahim" likhar shomoy, = chinho-r duipashe kono space deya jabena. naam = "Rahim" likhle eta kaj korbena, error dibe.

Variable-er mul babohar korte, naam-er age $ chinho dite hoy: $naam.

### Command-er result variable-e rakha

Onek shomoy tumi ekta command-er result, ekta variable-e rakhte chaibe:

```
current_dir=$(pwd)
echo "Ami ekhon achi: $current_dir"
```

Ei $(pwd) mane "pwd command-ta chalao, ar tar result ta nao". Ei style ta khub kaje lage, karon ei diye onek command-er result, porer kaj-e babohar kora jay.

### Ekta guruttopurno kotha

Bash-e shob variable-i text (string) hishebe dhora hoy, jodi na tumi shongkha diye kaj korte cha (porer chapter e dekhbo).

### Ei chapter e mone rakhar kotha

Variable holo ekta naam, jar bhitore mul rakha jay. naam="mul" likhle banano hoy, = er duipashe space debena. $naam diye mul ta babohar kora hoy. $(command) diye ekta command-er result variable-e rakha jay.

### Interview e ki jigges kore

"Bash-e variable kibhabe banano hoy?" Uttor: naam="mul" likhle, kono space chara. Babohar korte $naam likhte hoy. Ekta command-er output rakhte $(command) syntax babohar kora hoy.

## Chapter 4: Input neya — user-er kach theke jana

### Shomossa ta ki

Ekhon porjonto amra script-e shorasori mul likhe rekhechilam. Kintu onek shomoy, script chalanor shomoy user-er kach theke ekta tottho jante hoy, jemon "tomar naam ki?"

```
read command
```

```
#!/bin/bash
echo "Tomar naam ki?"
read naam
echo "Shagotom, $naam"
```

read naam command ta user-er lekha ta niye, naam variable-e rakhbe.

### Ekii line-e proshno ar input neya

```
#!/bin/bash
read -p "Tomar naam ki? " naam
```

```
echo "Shagotom, $naam"
```

Ei -p mane "prompt" — proshno ta ar read command ta ekshathe likha hoye gelo.

Password-er moto input neya (screen-e na dekhano)

```
#!/bin/bash
read -sp "Password dao: " password
echo ""
echo "Password neya hoyeche"
```

Ei -s mane "silent" — user ja type korche, seta screen-e dekhabena, thik password field-er moto.

### Ekta shohoj example — DevOps-er moto

```
#!/bin/bash
read -p "Kon server-e check korbe? " server_name
echo "Ami $server_name check korchi..."
```

### Ei chapter e mone rakhar kotha

read command diye user-er kach theke input neya jay. read -p diye proshno ar input ekshathe neya jay. read -s diye password-er moto lukano input neya jay.

### Interview e ki jigges kore

"Bash script-e user-er kach theke input kibhabe nao?" Uttor: read command babohar kore. read -p diye proshno ar input ekshathe neya jay, ar read -s diye password-er moto shongbedonshil input neya jay, jeta screen-e dekhaya.

## Chapter 5: If-else — shiddhanto neya

### Keno eta dorkari

DevOps script-e prottek shomoy shiddhanto nite hoy, jemon "jodi disk 80%-er beshi bhore jay, tahole shabdhan koro". Ei rokom shiddhanto neyar upay holo if-else.

### Ekta shohoj example

```
#!/bin/bash
usage=85
```

```
if [ $usage -gt 80 ]; then
echo "Shabdhan! Beshi babohar hocche"
else
echo "Thik ache"
fi
```

### Protita line ki mane

`if [ $usage -gt 80 ]; then` — jodi usage-er mul 80-er cheye beshi hoy, tahole. -gt mane "greater than" (beshi).

`echo "Shabdhan!..."` — jodi shorto thik hoy, ei line chalbe.

```
else — na hole.
```

```
echo "Thik ache" — shorto thik na hole, ei line chalbe.
```

fi — if block-er shesh, "if" ke ulta kore likha, eta bole dey block ta ekhane shesh.

### Space niye ekta guruttopurno shabdhanbani

Bash-e [ ] bracket-er bhitore, protita jinish-er duipashe space dite hoy. [ $usage -gt 80 ] thik, kintu [$usage -gt 80] bhul hobe, error dibe.

```
elif — koyekta shorto check kora
```

```
#!/bin/bash
usage=92
```

```
if [ $usage -ge 90 ]; then
echo "Bipojjonok! Onek beshi bhore geche"
elif [ $usage -ge 70 ]; then
echo "Shabdhan, kachhakachhi bhore jachhe"
else
echo "Thik ache"
fi
```

Ei script upor theke niche check kore. Prothome dekhbe 90-er cheye beshi kina, na hole 70-er cheye beshi kina, tarpor onno kichu na hole "Thik ache".

### Ei chapter e mone rakhar kotha

if [ shorto ]; then ... else ... fi diye shiddhanto neya hoy. [ ] bracket-er bhitore protita jinish-er duipashe space lagbe. elif diye koyekta shorto ekshathe check kora jay.

### Interview e ki jigges kore

"Bash-e if-else kibhabe likha hoy?" Uttor: if [ shorto ]; then command fi format-e likha hoy. Bracket-er bhitore space rakha khub guruttopurno, na hole error hobe. Multiple shorto check korte elif babohar kora hoy.

## Chapter 6: Comparison — tulona kora

### Shongkha tulona korar chinho

Bash-e shongkha tulona korar jonno alada shobdo babohar hoy, onno bhasha-r moto == > < likhle hobena.

`-eq` — shomaan kina (equal) -ne — shomaan noy kina (not equal) -gt — beshi kina (greater than) -lt — kom kina (less than) -ge — beshi ba shomaan (greater or equal) -le — kom ba shomaan (less or equal)

### Ekta shohoj example

```
#!/bin/bash
age=20
```

```
if [ $age -ge 18 ]; then
echo "Boyosh hoyeche"
else
echo "Ekhono boyosh hoyni"
fi
```

### Text (string) tulona korar chinho

Shongkha-r jonno -eq, -gt babohar hoy, kintu text-er jonno alada chinho lage:

= — duita text shomaan kina != — duita text shomaan noy kina

```
#!/bin/bash
status="running"
```

```
if [ "$status" = "running" ]; then
echo "Server cholche"
else
echo "Server bondho"
fi
```

and, or — koyekta shorto ekshathe

```
#!/bin/bash
cpu=85
memory=90
```

```
if [ $cpu -gt 80 ] && [ $memory -gt 80 ]; then
echo "CPU ar Memory duitai beshi"
fi
```

```
if [ $cpu -gt 80 ] || [ $memory -gt 80 ]; then
echo "CPU ba Memory jekono ekta beshi"
fi
```

&& mane "and" (duitai shotti hote hobe), || mane "or" (jekono ekta shotti hole hobe).

### Ei chapter e mone rakhar kotha

Shongkha tulona korte -eq, -ne, -gt, -lt, -ge, -le babohar kora hoy. Text tulona korte = ar != babohar kora hoy. && diye "ar", || diye "ba" bola hoy, duita shorto ekshathe check korar jonno.

### Interview e ki jigges kore

"Bash-e shongkha ar text tulona kora ki alada?" Uttor: Hyan, shongkha-r jonno -eq, -gt ei rokom shobdo babohar hoy. Text-er jonno = ar != babohar hoy. Duitar niyom mishiye fella error hobe.

## Chapter 7: Loop — barbar kaj kora

### Keno loop lage

`Mone ache Python boi theke loop? Bash-eo ekii dhorona` — ekta kaj barbar korte, protibar alada mul diye.

for loop — ekta talika niye kaj kora

```
#!/bin/bash
for server in web-01 web-02 db-01; do
echo "Check korchi: $server"
done
```

`Ei script "web-01", "web-02", "db-01"` — protita naam niye, ekbar kore echo command ta chalabe.

### Shongkha diye for loop

```
#!/bin/bash
for i in 1 2 3 4 5; do
echo "Number: $i"
done
```

Range diye loop (aro shohoj)

```
#!/bin/bash
for i in {1..5}; do
echo "Number: $i"
done
```

Ei {1..5} mane "1 theke 5 porjonto".

while loop — shorto shotti thaka porjonto cholte thaka

```
#!/bin/bash
count=1
```

```
while [ $count -le 5 ]; do
echo "Count: $count"
count=$((count + 1))
done
```

Ei $((count + 1)) ki mane — Bash-e shongkha jog-biyog korte $(( )) babohar korte hoy. Eta bole "count-er mul-er shathe 1 jog koro".

### Ekta shabdhanbani — infinite loop

while loop lekhar shomoy shabdhan thako, jeno shorto-ta ekshomoy false na hoy. Jodi count=$((count + 1)) line ta bhule jao, loop kokhono thambena, eke bole infinite loop.

### Ekta real DevOps example

```
#!/bin/bash
servers=("web-01" "web-02" "db-01")
```

```
for server in "${servers[@]}"; do
echo "Server $server check kora hocche..."
done
```

Ei "${servers[@]}" mane "servers naam-er array-r shob upadan".

### Ei chapter e mone rakhar kotha

for loop diye ekta talika ba range niye kaj kora hoy. while loop diye ekta shorto shotti thaka porjonto kaj kora hoy. $(( )) diye Bash-e shongkha-r hishab kora hoy. while loop-e count barano bhule gele infinite loop hoy.

### Interview e ki jigges kore

"for loop ar while loop-er modhye kokhon konta babohar korba?" Uttor: for loop babohar kori jokhon ekta nirdishto talika ba range niye kaj korte hobe, koybar cholbe seta age theke jana. while loop babohar kori jokhon kotobar cholbe seta age theke jani na, kintu ekta shorto shotti thaka porjonto cholte hobe.

## Chapter 8: Function — kaj ke naam deya

### Keno function lage

Mone ache Python boi theke function? Bash-eo, ekta kaj bar bar korte hole, ekta function banano bhalo, protibar shei kaj-er code na likhe.

### Ekta shohoj function

```
#!/bin/bash
```

```
check_server() {
echo "Server check kora hocche: $1"
}
```

check_server "web-01" check_server "db-01"

### Function-er bhitore ki hocche

`check_server() { ... }` — eta ekta function banachhe naam check_server diye.

`$1` — eta function-ke deya prothom argument (mone ache porer chapter-e bistarito dekhbo). check_server "web-01" likhle, "web-01" ta function-er bhitore $1 hishebe pabe.

### Function theke mul ferot deya

Bash-e function shorasori mul "return" korena, jemon Python-e hoy. Kintu echo diye "print" kore, tarpor shei output ta variable-e rakha jay:

```
#!/bin/bash
```

```
get_status() {
if [ $1 -gt 80 ]; then
echo "High"
else
echo "Normal"
fi
}
```

```
result=$(get_status 90)
echo "Status: $result"
```

Ekhane $(get_status 90) mane "get_status function-ta 90 diye chalao, ar tar output ta nao".

### Ekta shohoj real example

```
#!/bin/bash
```

```
greet() {
echo "Hello, $1! Aj tomar kaj: $2"
}
```

greet "Karim" "server check kora"

### Ei chapter e mone rakhar kotha

Function diye ekta kaj-ke naam deya jay, jate bar bar likhte hobena. function_naam() { ... } diye function banano hoy. $1 diye function-ke deya prothom argument pawa jay. echo diye "output" deya jay, ar $(function_naam) diye shei output nowa jay.

### Interview e ki jigges kore

"Bash-e function kibhabe result ferot dey?" Uttor: Bash-e function shorasori "return" korena Python-er moto. Function-er bhitore echo diye output print kora hoy, ar shei output ke $(function_naam) syntax diye baire-e ekta variable-e rakha jay.

## Chapter 9: File niye kaj kora

### File ache kina check kora

```
#!/bin/bash
```

```
if [ -f "notes.txt" ]; then
echo "File ta ache"
```

```
else
echo "File ta nai"
fi
```

-f mane "eta ekta file, ar eta ache kina check koro".

### Folder ache kina check kora

```
#!/bin/bash
```

```
if [ -d "myfolder" ]; then
echo "Folder ta ache"
else
echo "Folder ta nai"
fi
```

-d mane "eta ekta directory, ar eta ache kina check koro".

File-e likha (write)

```
#!/bin/bash
```

```
echo "Ekta notun line" >> log.txt
```

>> mane "ei text-ta file-er shesh-e jog koro". Mone ache Python boi theke append mode?

File-ke notun kore likha (purono content muche)

```
echo "Notun content" > log.txt
```

> (ekta i chinho) mane "purono shob muche, notun kore likho". Ekta i > ar duita >> — pethok ta mone rakho, karon > diye bhulei purono data muche felte paro.

### File line by line pora

```
#!/bin/bash
```

```
while read line; do
echo "Line ta holo: $line"
done < myfile.txt
```

Ei < myfile.txt mane "myfile.txt-ta ei loop-e pathao, line by line".

### Ekta real example — log file-e error khoja

```
#!/bin/bash
```

```
while read line; do
if [[ $line == *"ERROR"* ]]; then
echo "Error paoya geche: $line"
fi
done < app.log
```

Ei *"ERROR"* mane "je kono jaygay 'ERROR' shobdo ta thakle".

### Ei chapter e mone rakhar kotha

-f diye file ache kina, -d diye folder ache kina check kora hoy. > diye notun kore likha hoy (purono muche), >> diye shesh-e jog kora hoy. while read line diye file line by line pora hoy.

### Interview e ki jigges kore

"Bash-e > ar >> er modhye pethok ki?" Uttor: > diye file-ta notun kore likha hoy, purono content muche jay. >> diye notun content, purono content-er shesh-e jog kora hoy, kichu muchena. Log file-e likhar shomoy shadharonoto >> babohar kora hoy.

## Chapter 10: Command-er output kaje lagano

### Pipe — ekta command-er output arekta-r input banano

Mone ache Linux boi theke pipe (|)? Bash script-eo eta khub kaje lage.

```
#!/bin/bash
```

```
ps aux | grep nginx
```

Ei command "ps aux"-er output ta "grep nginx"-e pathacche, jate shudhu "nginx" shobdo-wala line dekhay.

Command-er result variable-e rakha (mone ache Chapter 3?)

```
#!/bin/bash
```

```
count=$(ps aux | grep nginx | wc -l)
echo "Koyta nginx process cholche: $count"
```

wc -l mane "koyta line ache, gono koro".

### Ekta real DevOps example — disk check kora

```
#!/bin/bash
```

```
usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
echo "Disk babohar hoyeche: $usage%"
```

```
if [ $usage -gt 80 ]; then
echo "Shabdhan! Disk beshi bhore geche"
fi
```

### Ei command-ta ki kore, dhap-e dhap-e

`df /` — root folder-er disk-er obostha dekhay. tail -1 — shudhu shesh line-ta nao (jekhane ashol tottho thake). awk '{print $5}' — 5th column-ta nao (jekhane percentage thake). tr -d '%' — % chinho-ta muche felo, shudhu

shongkha rakho.

Ei rokom koyekta command-ke pipe diye jora lagie, ekta boro kaj kora hoy — eta i real DevOps script-er ekta common pattern.

### Ei chapter e mone rakhar kotha

Pipe (|) diye ekta command-er output arekta command-e pathano hoy. $(command) diye command-er result variable-e rakha hoy. Onek command-ke pipe diye jora lagie, complex kaj (jemon disk check kora) kora hoy.

### Interview e ki jigges kore

"Ekta bash script-e disk usage kibhabe check korba?" Uttor: df command diye disk-er tottho ana hoy, tarpor tail, awk, tr — ei rokom command diye pipe (|) kore, shudhu percentage shongkha ta ber kora hoy, ar shei shongkha ta if condition diye check kora hoy.

## Chapter 11: Argument — script-ke bahir theke tottho deya

### Argument ki

Argument mane holo, script chalanor shomoy, script-ke kichu extra tottho deya, script-er bhitore na likhe.

### Ekta shohoj example

```
#!/bin/bash
```

```
echo "Prothom argument: $1"
echo "Dwitiyo argument: $2"
```

Ei script-ta chalao:

```
./myscript.sh Rahim Dhaka
```

Output ashbe: "Prothom argument: Rahim" ar "Dwitiyo argument: Dhaka".

`$1, $2` — argument-er number

$1 mane prothom argument, $2 mane dwitiyo argument, ei rokom cholte thake.

`$0` — script-er nijer naam

```
echo "Script-er naam: $0"
```

`$#` — koyta argument deya hoyeche

```
#!/bin/bash
```

```
echo "Total argument: $#"
```

```
./myscript.sh a b c chalale, output "Total argument: 3" ashbe.
```

`$@` — shob argument ekshathe

```
#!/bin/bash
```

```
echo "Shob argument: $@"
```

```
for arg in "$@"; do
echo "Argument: $arg"
done
```

### Ekta real DevOps example

```
#!/bin/bash
```

```
server_name=$1
action=$2
```

```
echo "Server: $server_name, Action: $action"
```

```
if [ "$action" = "restart" ]; then
echo "$server_name restart kora hocche..."
fi
```

Ei script chalate:

```
./manage.sh web-01 restart
```

### Ei chapter e mone rakhar kotha

Script-ke chalanor shomoy deya tottho ke argument bole. $1, $2 diye prothom, dwitiyo argument pawa jay. $0 script-er naam, $# koyta argument, ar $@ shob argument dekhay.

### Interview e ki jigges kore

"Bash script-e argument kibhabe pawa jay?" Uttor: $1, $2 diye protita argument (order onujayi) pawa jay. $# diye koyta argument deya hoyeche, ar $@ diye shob argument ekshathe pawa jay.

## Chapter 12: Exit Code — kaj shesh naki bhul hoyeche

### Exit Code ki

`Mone ache CI/CD boi theke sys.exit(1)? Bash-eo ekii dhorona ache` — protita command ba script, kaj shesh hole ekta "code" dey, jeta bole shob thik hoyeche naki bhul hoyeche.

0 mane shob thik, onno kono shongkha mane kono na kono shomossa hoyeche.

### Age r command-er exit code dekha

```
#!/bin/bash
```

```
ls /home
echo "Exit code chilo: $?"
```

$? mane "ekdom age r command-er exit code".

### Nijer script-e exit code deya

```
#!/bin/bash
```

```
if [ ! -f "config.txt" ]; then
echo "Error: config.txt file-ta nai"
exit 1
fi
```

```
echo "Shob thik ache, cholte thako"
```

exit 1 mane "script-ta ekhon bondho koro, ar bolo je ekta shomossa hoyeche". exit 0 (ba kichu na likhe shesh hole) mane "shob thik".

### Keno exit code eto important CI/CD-e

Mone ache CI/CD boi theke? Ekta CI/CD tool (jemon GitHub Actions) dekhe script-er exit code, ei diye bujhe kaj-ta "pass" hoyeche naki "fail". 0 mane pass, onno kichu mane fail.

### Ekta shohoj example — combine kora

```
#!/bin/bash
```

```
read -p "Server-er naam dao: " server
```

```
if [ -z "$server" ]; then
echo "Error: kono naam deya hoyni"
exit 1
fi
```

```
echo "Server $server check kora hocche..."
```

Ei -z mane "eta khali (empty) kina check koro".

### Ei chapter e mone rakhar kotha

Exit code bole script-er kaj thik hoyeche naki bhul hoyeche. 0 mane thik, onno shongkha mane bhul. $? diye age r command-er exit code dekha jay. exit 1 likhle script-ta bondho hoye jay, ar bole dey shomossa hoyeche.

### Interview e ki jigges kore

"Bash-e exit code ki, ar keno guruttopurno?" Uttor: Exit code holo ekta shongkha (0-255) jeta bole ekta command/script shesh-e thik cholechhilo naki bhul hoyeche. 0 mane shofol, onno shongkha mane bhul. CI/CD tool gulo ei exit code dekhei bujhe pipeline-er ekta dhap "pass" hoyeche naki "fail".

## Chapter 13: Real DevOps script — kichu example

Ei chapter-e ami tomake kichu shotti-kar DevOps script dekhabo, jeta age r shob chapter-er jinish mile banano.

### Example 1 — Disk check kore shabdhan kora

```
#!/bin/bash
```

```
usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
```

```
if [ $usage -gt 80 ]; then
echo "Shabdhan! Disk $usage% bhore geche"
else
echo "Thik ache, disk $usage% babohar hocche"
fi
```

### Example 2 — Purono log file khoja ar muche fela

```
#!/bin/bash
```

```
log_folder="/var/log/myapp"
days_old=7
```

```
find "$log_folder" -type f -mtime +$days_old -name "*.log" -delete
```

```
echo "$days_old din-er cheye purono log file mucha hoyeche"
```

find command-ta khuje ber kore, ar -delete diye muche fele. Mone ache Linux boi theke find?

### Example 3 — Koyekta server check kora

```
#!/bin/bash
```

```
servers=("web-01" "web-02" "db-01")
```

```
for server in "${servers[@]}"; do
echo "Checking $server..."
ping -c 1 "$server" > /dev/null 2>&1
```

```
if [ $? -eq 0 ]; then
echo "$server: Online"
else
echo "$server: Offline"
fi
done
```

`Ei /dev/null 2>&1 ki` — eta bole "output ar error message ke lukiye felo, screen-e dekhaba na, amra shudhu exit code niye matha ghamai". ping-er por $? diye check kora hocche ping shofol hoyeche kina.

### Example 4 — Ekta application restart kora, log rekhe

```
#!/bin/bash
```

```
log_file="/var/log/restart.log"
timestamp=$(date '+%Y-%m-%d %H:%M:%S')
```

```
echo "[$timestamp] Restart shuru hocche" >> "$log_file"
```

```
systemctl restart myapp
```

```
if [ $? -eq 0 ]; then
echo "[$timestamp] Restart shofol hoyeche" >> "$log_file"
else
echo "[$timestamp] Restart e shomossa hoyeche" >> "$log_file"
fi
```

### Ei chapter e mone rakhar kotha

`Real DevOps script-e` — disk check, log cleanup, server ping check, application restart — ei rokom kaj gulo shadharon. Ei shob script-e if, loop, variable, exit code — ei boi-er shob shekha jinish mile babohar hoy.

### Interview e ki jigges kore

"Ekta real-world bash script-er example dao je tumi likhecho ba likhte paro." Uttor: Ekta script je server-er disk usage check kore, 80%-er beshi hole shabdhan dey; ba ekta script je purono log file khuje ber kore, nirdishto shomoy-er cheye purono hole muche fele — ei rokom kaj DevOps-e roj lage, ar bash script diye automatic kora jay.

## Chapter 14: cron diye script automatic chalano

### Mone ache Linux boi theke cron?

Amra Linux boi-e cron shikhechilam — jeta diye script ke nirdishto shomoye automatic chalano jay. Ekhon amra dekhbo, ei chapter-er script gulo-r shathe cron kibhabe jog kora hoy.

cron-e script jog kora

```
crontab -e
```

Ei command-e ekta file khulbe, jekhane niyom likhte hobe.

### Ekta shohoj example

0 2 * * * /home/user/disk_check.sh

Ei line-ta bole — "protidin rat 2 tay, disk_check.sh script-ta chalao".

### Prottek ghonta-e chalano

0 * * * * /home/user/check_servers.sh

Ei line-ta bole "protighonta-r 0 minute-e (mane protighonta shuru hole) script-ta chalao".

### Script-ta thik path diye deya

cron-e script-er path-ta full likha uchit (/home/user/script.sh), shudhu ./script.sh na, karon cron kokhono kokhono thik jayga theke script khuje na o pete pare.

### Log rakha — cron-er output kothay jay dekha

Cron-e script chalale, output shadharonoto kono screen-e dekhaya na (karon keu terminal khule boshe nai). Tai script-er bhitore output-ke ekta log file-e pathano bhalo (mone ache Chapter 9 theke >>?):

0 2 * * * /home/user/disk_check.sh >> /home/user/disk_check.log 2>&1

### Ekta puro flow — script + cron ekshathe

Dhoro tumi Chapter 13-er "Example 1" script-ta niye, cron-e boshale, protighonta cholbe, ar log file-e result likhbe. Ei rokom ekta setup real production server-e khub common.

### Ei chapter e mone rakhar kotha

crontab -e diye cron-e script jog kora hoy. Script-er full path likha uchit. Output-ke log file-e >> diye pathano bhalo, jate pore dekha jay ki hoyeche.

### Interview e ki jigges kore

"Bash script-ke automatic, nirdishto shomoye kibhabe chalabe?" Uttor: cron babohar kore. crontab -e diye ekta niyom likha hoy, jate bola thake kobe (minute, ghonta, din) script-ta cholbe, ar script-er full path deya hoy. Output-ke shadharonoto ekta log file-e redirect kora hoy, jate pore dekha jay ki hoyeche.

## Chapter 15: Shomossa hole ki korba

### Common shomossa ar shomadhan

"Permission denied" — chmod +x script.sh diye script-ke chalanor onumoti dao.

"command not found" — command-er naam thik lekha hoyeche kina check koro, tao thakle software ta install ache kina dekho.

`"[: unexpected operator"` — if [ ] bracket-er bhitore space nai kina check koro, jemon [$x -gt 5] bhul, [ $x -gt 5 ] thik.

"unbound variable" ba khali mul — variable-ta thik shet kora hoyeche kina check koro, hoyto typo hoyeche.

### Script debug kora — ekta khub kajer trick

Script-ta run korar shomoy, protita line ki cholche dekhte:

bash -x myscript.sh

Ei -x flag diye, script-ta run howar shomoy, protita line-ta ki hocche, seta dekhabe. Eta khub kajer jokhon bujhte parcho na kothay bhul hocche.

### Script-er bhitore o debug mode on kora jay

```
#!/bin/bash
set -x
```

Ei set -x line-ta script-er upore likhle, shei point-er por theke shob line-er detail dekhabe.

### Shabdhane test kora

Boro script lekhar age, choto choto ongsho alada kore test koro. Ekta boro script-e ekshathe shob likhe test korle, bhul khuje ber kora kothin.

### Ei chapter e mone rakhar kotha

"Permission denied" hole chmod +x koro. Bracket-er bhitore space na thakle error hoy. bash -x script.sh diye protita line dekhe debug kora jay. Boro script-ke chhoto chhoto ongsho-e test kore, dhire dhire banano bhalo.

### Interview e ki jigges kore

"Ekta bash script-e error hole kibhabe debug korba?" Uttor: bash -x script.sh babohar kore, jeta protita line ki hocche seta dekhay, ei diye bujha jay thik kothay shomossa hocche. Chhoto ongsho-e bhag kore test korao bhalo ekta upay.

## Chapter 16: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Ekta script banabo, jeta server-er health check korbe (CPU, Disk), log-e rakhbe, ar cron diye automatic chalabo.

### Step 1 — Script likho

```
nano server_check.sh
```

Bhitore likho:

```
#!/bin/bash
```

```
log_file="/home/$USER/server_check.log"
timestamp=$(date '+%Y-%m-%d %H:%M:%S')
```

```
disk_usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
```

```
echo "[$timestamp] Disk usage: $disk_usage%" >> "$log_file"
```

```
if [ $disk_usage -gt 80 ]; then
echo "[$timestamp] SHABDHAN: Disk $disk_usage% bhore geche" >> "$log_file"
fi
```

```
servers=("web-01" "web-02")
```

```
for server in "${servers[@]}"; do
ping -c 1 "$server" > /dev/null 2>&1
if [ $? -eq 0 ]; then
echo "[$timestamp] $server: Online" >> "$log_file"
else
echo "[$timestamp] $server: Offline" >> "$log_file"
fi
done
```

```
echo "[$timestamp] Check shesh hoyeche" >> "$log_file"
```

### Step 2 — Onumoti dao

```
chmod +x server_check.sh
```

### Step 3 — Chalie test koro

```
./server_check.sh
cat /home/$USER/server_check.log
```

### Step 4 — cron-e jog koro

```
crontab -e
```

Ei line jog koro:

0 * * * * /home/username/server_check.sh

(username-er jaygay nijer actual username dio)

Step 5 — Ekta ghonta opekkha koro (ba test korte, choto shomoy-e set koro), tarpor check koro

```
cat /home/$USER/server_check.log
```

### Ki dekhba

Log file-e protighonta-r disk usage ar server status likha thakbe, timestamp shoho. Eta i ekta real DevOps engineer-er banano choto, kintu kajer script.

### Ei project ke resume e kibhabe dekhabe

"Wrote a Bash monitoring script that checks disk usage and server connectivity, logs results with timestamps, and runs automatically every hour via cron." — erokom ekta line, GitHub-e script-er link shoho — eta interview-e

onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta health-check script banao, jeta disk ar server status check kore, log-e rakhe, ar cron diye automatic cholte thake. Ei ekta project-e shob important dhorona ekshathe practice hobe.

## Chapter 17: Interview er proshno

### Shobcheye common proshno gulo

"Bash Script ki?" — Ekta file jekhane Linux command gulo order onujayi likha thake, jeta chalale automatic execute hoy.

"Variable kibhabe banabe?" — naam="mul" likhle, space chara. Babohar korte $naam.

`"if-else kibhabe likhbe?"` — if [ shorto ]; then ... else ... fi format-e, bracket-er bhitore space rekhe.

`"for loop ar while loop-er pethok ki?"` — for loop nirdishto talika/range-er jonno, while loop shorto shotti thaka porjonto cholar jonno.

"Exit code ki?" — 0 mane shofol, onno shongkha mane bhul. $? diye age r command-er exit code dekha jay.

`"Script-ke automatic kibhabe chalabe?"` — cron babohar kore, crontab -e diye niyom likhe.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "cron babohar kori, jate script-ta protidin, manush ke mone na rekhe, nijei chole" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — variable, if-else, loop, function, exit code, cron. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Bash Scripting-er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Variable banate ar babohar korte paro. If-else diye shiddhanto nite paro. Loop diye barbar kaj korte paro. Function diye kaj-ke gucchano rakhte paro. File-e likhte-porte paro. Argument ar exit code bujho. cron diye script automatic chalate paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, ar Bash Scripting — shob jano. Bash script tomar CI/CD pipeline-e (mone ache run: kore command chalano?), Docker-er bhitore, ar cron-e — shob jaygay kaje lagbe. Porer step Terraform — jeta diye AWS resource "code" diye likhe banano jay.

### Shobcheye boro kotha

Chapter 16-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
