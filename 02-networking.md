# Networking for DevOps

## Shurur Kotha — ei boi keno, ar kibhabe porba

Ami 10+ bochor dhore US e DevOps ar cloud architect hishebe kaj korchi. Ei shomoye ekta jinis ami barbar dekhechi: onek engineer Docker pare, Kubernetes pare, Terraform pare — kintu jokhon production e kichu bhenge jay, tara atke jay. Karon? Networking bojhe na.

Networking holo shei bhitti jar upor puro internet, puro cloud, puro DevOps darano. Ei jinis ta na bujhle tumi shudhu tutorial follow korte parba, kintu nijer matha diye problem solve korte parba na. Ar interview te? Networking er proshno na parle senior role kokhono pabe na.

Bhalo khobor holo — networking kothin na, jodi thik bhabe shekhano hoy. Ei boi te ami ekdom zero theke shuru korbo, jeno tumi networking er “N” o na jano tao bujhte paro. Protita jinis shohoj example diye bujhabo — chithi pathanor moto, barir thikanar moto, daakghor er moto.

### Ei boi kader jonno

Tumi jodi Linux ektu paro, ar DevOps e dhukte chao — ei boi tomar jonno. Networking er kono ageer gyan lage na. Amra ekdom niche theke uthbo.

### Kibhabe porba

Protita chapter e tinta jinis thakbe: shohoj byakhya (example shoho), ashol kaje kibhabe lage, ar ekta hate-kolome kaj ba project. Shudhu pore geole hobe na — je command ba setup dewa ache, seta nije kore dekhbe. Networking hate na chalale mathay dhuke na.

Ar protita chapter er sheshe ekta bishesh ongsho ache — “Interview e ki jigges kore”. Karon tomar lokkho to shudhu shekha na, ekta bhalo job paowa. Ami tomake sheivabe toiri korbo.

Cholo shuru kori.

## Chapter 1: Network ashole ki

### Shohoj kothay

Dhoro tomar kache duita computer ache. Ekta te ekta chobi ache, tumi chao seta arek computer e pathate. Kibhabe pathabe? Duita computer ke jodi ekta tar (cable) diye jog kore dao, tahole ek computer theke arek computer e data pathano jabe. Byas, ei je duita computer jog holo — eta i holo ekta network.

Network mane holo — duita ba tar beshi computer (ba device) jog kore data adan-prodan kora. Eta tar diye hote pare, ba wifi diye (tar chara).

Ekta bari te jemon shob room ekta dorja-corridor diye jukto, temni network e shob computer ekta system diye jukto, jate tara ekjon arekjoner shathe kotha bolte pare.

### Internet ashole ki

Ekhon dhoro shudhu duita na, prithibir kotikoti computer eke opore r shathe jog kora. Ei bishal network-er network ke bole Internet. Mane internet holo prithibir shob choto choto network jog kore banano ekta bishal network.

Jokhon tumi YouTube kholo, tomar phone ekta message pathay YouTube er server e (dur desher ekta computer), server tomake video pathiye dey — ei puro adan-prodan ta network er upor diye hoy.

### DevOps e networking keno eto important

Chinta koro, tomar company r ekta website ache. Seta chole ekta server e (cloud e ekta computer). Manush jokhon website khole, tader phone theke request ashe server e, server response pathay. Ei majhe koto kichu ache — firewall, load balancer, DNS, router. Ei protita jinis networking.

Jokhon website slow hoy, ba “connection refused” error ashe, ba users connect korte pare na — tomake, DevOps engineer hishebe, ei networking er problem khuje ber korte hobe. Tai networking na bujhle tumi ei kaj korte parba na.

### Ei chapter e mone rakhar kotha

Network holo duita ba tar beshi device jog kore data adan-prodan kora. Internet holo prithibir shob network jog kore banano bishal network. DevOps e networking na bujhle production er problem solve kora jay na.

## Chapter 2: IP Address — protita device er thikana

### Shohoj kothay

Dhoro tumi ekta chithi pathate chao. Chithi te ki likhte hoy? Prapoker thikana. Thikana na thakle daakghor janbe kibhabe chithi kothay pathabe?

Network e o thik temni. Protita computer, phone, server — protita device er ekta thikana lage, jate data thik jaygay pouchay. Ei thikana ke bole IP address (Internet Protocol address).

Ekta IP address dekhte erokom:

```
192.168.1.10
```

Char ta number, majhe dot (.) diye alada. Protita number 0 theke 255 porjonto hote pare. Ei number gulo diye protita device ke alada kore chena jay.

### Keno IP address lage

Jokhon tomar phone YouTube er server e request pathay, seta pathay YouTube er IP address e. Ar server jokhon tomake video pathay, seta pathay tomar phone er IP address e. Thikana na thakle data kothay jabe keu janto na.

Mane, network e kotha bolte hole protita device er ekta IP address thaktei hobe. Eta chara kono adan-prodan hoy na.

### Duita dhoroner IP: Private ar Public

Ei jinis ta khub important, mon diye poro.

Dhoro ekta boro office building. Building er ekta main thikana ache jeta baire theke shobai jane — eta holo Public IP. Kintu building er bhitore protita room er ekta number ache (room 101, room 102), jeta shudhu building er bhitore kaje lage — eta holo Private IP.

Private IP — eta shudhu tomar nijer network er bhitore kaje lage. Tomar barir wifi te jukto shob device (phone, laptop, TV) er ekta kore private IP ache, jemon 192.168.1.5, 192.168.1.6. Ei IP baire internet e kaje lage na, shudhu barir bhitore.

Public IP — eta puro internet e tomar network ke chenay. Tomar barir wifi router er ekta public IP ache, jeta diye baire theke tomar network ke chena jay.

Kichu IP range shudhu private er jonno rakha ache, jemon: 192.168.x.x, 10.x.x.x, 172.16.x.x theke 172.31.x.x. Egulo dekhle bujhbe eta private IP.

### AWS e keno eta important

AWS e jokhon tumi server (EC2) banabe, protita server er ekta private IP thake (AWS network er bhitore kotha bolar jonno) ar ekta public IP thakte pare (internet theke connect korar jonno). Database server ke shudhu private IP dewa hoy — jate baire theke keu connect korte na pare, shudhu bhitorer server gulo connect korte pare. Eta ekta boro security practice, ar interview e ashe.

### IPv4 ar IPv6 — ekta choto kotha

Etokkhon je IP dekhlam (192.168.1.10), eta ke bole IPv4. Kintu prithibi te eto device beshi hoye geche je IPv4 er number shesh hoye ashche. Tai ekta notun system esheche jar naam IPv6, jate onek beshi thikana ache. IPv6 dekhte lomba, erokom: 2001:0db8:85a3::8a2e:0370:7334. Ekhon shudhu ei tuku jene rakho je IPv6 ache ar seta beshi thikana dey. Beshirbhag kaj tumi IPv4 diyei korba.

### Ei chapter e mone rakhar kotha

IP address holo protita device er thikana, jate data thik jaygay pouchay. Private IP shudhu nijer network er bhitore kaje lage (192.168.x.x, 10.x.x.x), Public IP puro internet e chenay. AWS e database ke shudhu private IP dewa hoy security r jonno. IPv4 common, IPv6 notun ar beshi thikana dey.

## Chapter 3: Port — ekta computer er onek dorja

### Shohoj kothay

Dhoro ekta boro building. Building er ekta thikana ache (IP address er moto). Kintu building er bhitore onek gulo alada office ache — ekta office bank, arekta office restaurant, arekta office doctor. Baire theke kew ashle building er thikana diye building khuje, kintu tarpor kon office e jabe seta bolar jonno ekta office number lage.

Computer e o thik temni. Ekta computer er ekta IP address ache (building er thikana). Kintu shei computer e onek software chalte pare ekshathe — web server, database, email server. Kon software er kache data jabe, seta bolar jonno lage Port number.

Mane: IP address diye computer khuje pawa jay, ar Port diye shei computer er bhitore kon software er kache jabe seta thik hoy.

### Port dekhte kemon

Port ekta number, 0 theke 65535 porjonto. Kichu port fixed, mane duniyar shobai jane oi port e ki chole:

Port 80 — HTTP (shadharon website) Port 443 — HTTPS (nirapod website, lock chinho wala) Port 22 — SSH (dur server e dhukar jonno, mone ache Linux boi te?) Port 3306 — MySQL database Port 5432 — PostgreSQL database Port 6379 — Redis

Egulo ke bole “well-known ports”. Ei kichu number mone rakhle onek shubidha hobe, karon egulo barbar lage.

### IP ar Port ekshathe

Jokhon duita ke ekshathe likha hoy, dekhte erokom:

```
192.168.1.10:80
```

Ekhane `192.168.1.10` holo computer er thikana (IP), ar `:80` holo port. Puro jinis tar mane — “oi computer er 80 number port e (mane web server e) jao”.

### DevOps e keno eto lage

Dhoro tumi ekta server e website deploy korle, kintu browser e kholte gele error ashche. Prothome ja check korba — website ta thik port e chalche kina, ar oi port khola ache kina (firewall block korche kina). Onek shomoy problem ta simple — port khola nai. Tai port bojha DevOps er rojkar kaj.

Docker e jokhon container chalao, tokhon o port map korte hoy — “computer er 8080 port ke container er 80 port e jog koro”. Mone ache Linux/Python boi te ei port mapping dekhe chile? Ekhon bujhbe seta keno.

### Ei chapter e mone rakhar kotha

Port holo ekta computer er bhitore kon software er kache data jabe seta thik korar number. IP diye computer khuje, Port diye software khuje. Common port mone rakho: 80 (HTTP), 443 (HTTPS), 22 (SSH), 3306 (MySQL). Likha hoy IP:Port, jemon 192.168.1.10:80.

## Chapter 4: DNS — namer daakghor

### Shohoj kothay

Tumi ki YouTube kholar jonno kono IP address type koro? Na. Tumi shudhu “youtube.com” likho. Kintu computer to shudhu IP address bojhe, naam bojhe

na. Tahole “youtube.com” theke YouTube er server er IP address ta ke ber kore dey?

Ei kaj ta kore DNS (Domain Name System). DNS holo internet er ekta bishal phonebook. Tumi ekta naam dao (youtube.com), DNS tomake tar IP address diye dey (jemon 142.250.190.46). Tarpor tomar computer oi IP te connect kore.

Bhabo, tomar phone er contact list er moto. Tumi “Ma” ke call koro, phone number mone rakhte hoy na. Phone nijei “Ma” naam theke number ber kore call kore. DNS thik ei kaj kore — naam theke IP ber kore.

### DNS kibhabe kaj kore (step by step)

Jokhon tumi browser e “google.com” likho:

Prothome tomar computer DNS ke jigges kore — “google.com er IP ki?”. DNS khuje ber kore uttor dey — “142.250.x.x”. Tarpor tomar computer oi IP te connect kore website kholе. Ei puro kaj ta hoy ek second er o kom shomoy e, tumi bujhteo paro na.

### Kichu DNS shobdo je jana dorkar

Domain name — jemon google.com, mane website er naam.

A record — ekta naam ke ekta IPv4 address er shathe jog kore. jemon “google.com -> 142.250.190.46”. Eta DNS er shobcheye common jinis.

CNAME — ekta naam ke arekta naam er shathe jog kore. jemon “www.google.com -> google.com”. Mane ekta naam er alias ba dakonam.

TTL (Time To Live) — DNS er uttor koto khon mone rakha hobe, seconds e. Jemon TTL 300 mane 5 minute mone rakhbe, tarpor abar jigges korbe. Eta important karon DNS change korle purano uttor koto khon thakbe seta ei TTL thik kore.

Nameserver — jei server gulo DNS er uttor dey.

### AWS Route 53 — AWS er DNS

AWS er nijer ekta DNS service ache jar naam Route 53 (53 karon DNS port 53 e chole). Ei diye tumi tomar domain manage koro — kon naam kon server e jabe seta thik koro. DevOps kaje tumi prayoi Route 53 e A record ba CNAME add korba, jate tomar website thik server e point kore. Interview e Route 53 er naam ashbei.

### Ekta practical jinis — nslookup ar dig

Tumi nije DNS check korte paro. Terminal e likho:

```
nslookup google.com
```

Eta tomake google.com er IP address dekhabe. Arekta valo tool:

```
dig google.com
```

Eta aro bistarito DNS tottho dekhay. Ei command gulo DevOps kaje barbar lage jokhon DNS thik moto kaj korche kina check korte hoy.

### Ei chapter e mone rakhar kotha

DNS holo internet er phonebook — naam theke IP address ber kore dey. A record naam ke IP te jog kore, CNAME naam ke arek naam e jog kore, TTL bole uttor koto khon mone thakbe. AWS er DNS service holo Route 53. `nslookup` ar `dig` diye DNS check kora jay.

## Chapter 5: Protocol — kotha bolar niyom

### Shohoj kothay

Dhoro duijon manush kotha bolche. Kintu tara jodi alada bhasha bole, ekjon Bangla arekjon Chinese, tahole kichu bojha jabe na. Kotha bolte hole duijoner ekta common niyom lage — ki bhashay bolbe, kibhabe bolbe.

Computer der modhye o thik temni. Duita computer jokhon data adan-prodan kore, tader ekta common niyom lage — kibhabe data pathabe, kibhabe bujhbe. Ei niyom ke bole Protocol.

Protocol mane holo — data adan-prodan er niyom, ja duita computer i mane jate tara eke opore ke bujhte pare.

### TCP ar UDP — duita main protocol

Ei duita jana khub dorkar, interview e ashe.

TCP (Transmission Control Protocol) — eta holo bishoshto (reliable) protocol. Eta nishchit kore je data thik moto, puro, ar thik order e pouchay. Jodi kono data harie jay, TCP abar pathay.

Bhabo tumi ekta darkari chithi registry kore pathacho — daak biobag confirm kore je chithi pouchhеche. Kono ongsho harale abar pathay. TCP erokom. Website, email, file download — egulo TCP diye hoy, karon ekhane protita

data thik moto pouchano dorkar.

UDP (User Datagram Protocol) — eta druto kintu kom bishoshto. Eta data pathiye dey, kintu pouchhlo kina confirm kore na. Kono data harale, harak, abar pathay na.

Bhabo tumi live TV dekhcho ba online game khelcho. Ekhane speed beshi dorkar, ekta-duita frame harale o chole. UDP erokom — video streaming, online gaming, voice call — egulo UDP diye hoy, karon speed beshi dorkar, ektu data harale shomossa nai.

### Shohoj tulona

TCP: dhire kintu nirbhoyoggo, kono data haray na. (website, download, email) UDP: druto kintu kono garanti nai. (video, game, voice call)

### HTTP ar HTTPS

HTTP — website dekhar protocol. Tomar browser HTTP diye server er kach theke web page ane.

HTTPS — HTTP er nirapod version. Ekhane “S” mane Secure. Data encrypt kora thake, mane keu majhe theke churi korleo bujhte parbe na. Ei jonno browser e lock chinho dekha jay. Ajkalkar shob website HTTPS use kore.

DevOps e tomake prayoi HTTPS setup korte hobe — certificate boshano, secure connection thik kora. Eta ekta boro kaj.

### Ei chapter e mone rakhar kotha

Protocol holo data adan-prodan er niyom. TCP nirbhoyoggo kintu dhire (website, download, email), UDP druto kintu garanti nai (video, game, voice). HTTP diye website dekha hoy, HTTPS holo tar nirapod (encrypted) version.

## Chapter 6: OSI Model — network er 7 tola

### Shohoj kothay

Dhoro tumi ekta chithi pathacho bidesh e. Ei kaj ta koyekta dhap e hoy: tumi chithi likhle, khame bhorle, thikana likhle, daakghor e dile, plane e uthlo, arek deshe polo, oi desher daakghor peye prapok er kache pouchhalo. Protita dhap er ekta alada kaj.

Network e data pathanor kaj ta o thik erokom onek dhap e hoy. Ei dhap gulo ke bujhar jonno ekta model banano hoyeche jar naam OSI Model. Ete 7 ta layer (tola) ache, protita layer er ekta alada kaj.

Ekhon chinta koro na, 7 ta mukhosto korte hobe na. Ami shudhu bujhabo keno eta lage ar kon gulo important.

### 7 ta layer (opor theke niche)

Layer 7 — Application — je software tumi use koro (browser, email app). Tumi ekhane kaj koro.

Layer 6 — Presentation — data ke format kora, encrypt kora (jemon HTTPS er encryption).

Layer 5 — Session — duita computer er modhye connection chalu rakha.

Layer 4 — Transport — TCP/UDP ekhane kaj kore, data thik moto pathanor kaj.

Layer 3 — Network — IP address ekhane kaj kore, kon pothe data jabe (routing).

Layer 2 — Data Link — pasher device er shathe direct jog (MAC address).

Layer 1 — Physical — ashol tar, cable, wifi signal — jekhan diye data joy.

### Keno eta jana dorkar

Tumi bhabcho, “eto layer diye amar ki?”. Ashol kotha holo — jokhon network e problem hoy, engineer ra ei layer diye kotha bole. Keu bolbe “eta ekta Layer 4 problem” ba “Layer 7 e issue”. Ei bhasha ta na bujhle tumi tader shathe kotha bolte parba na.

Aro ekta boro jinis — je gulo tumi rojkar kaje beshi use korba, egulo Layer 3, 4, ar 7:

Layer 3 (Network) — IP address, routing. AWS VPC ei layer e. Layer 4 (Transport) — TCP/UDP, port. Load balancer prayoi ekhane kaj kore (NLB). Layer 7 (Application) — HTTP. Application load balancer (ALB) ekhane kaj kore.

Ei “Layer 4 vs Layer 7 load balancer” jinis ta AWS interview e khub kore ashe. Tai ei tuku mone rakho.

### Ei chapter e mone rakhar kotha

OSI Model network er kaj ke 7 ta layer e bhag kore. Shob mukhosto lage na, kintu Layer 3 (IP, routing), Layer 4 (TCP/UDP, port), ar Layer 7 (HTTP) important. Engineer ra problem borte ei layer diye kotha bole. Layer 4 vs Layer 7 load balancer AWS interview e ashe.

## Chapter 7: Subnet ar CIDR — network ke bhag kora

### Shohoj kothay

Dhoro ekta boro office building. Puro building ke jodi ekta boro khali jayga rakho, tahole shob elomelo hoye jabe — bank er lok, restaurant er lok, doctor er lok shob ek shathe. Tar bodole, building ke tumi floor e bhag koro — 1st floor bank, 2nd floor restaurant, 3rd floor doctor. Ekhon shob gochano, ar protita floor ke alada control kora jay.

Network e o thik temni. Ekta boro network ke choto choto tukro te bhag kora hoy, jate gochano thake ar niyontron kora jay. Ei choto tukro gulo ke bole Subnet (sub-network, mane network er ekta ongsho).

### CIDR notation — subnet er hisham

Ei jinis ta ektu maths er moto, kintu ami shohoj kore bujhachhi.

Ekta subnet likha hoy erokom:

```
192.168.1.0/24
```

Ekhane `192.168.1.0` holo network er shuru, ar `/24` ekta bishesh number ja bole ei network e koto gulo IP address ache.

Ei `/24` ke bole CIDR notation. Number ta jodi boro hoy (jemon /24), network choto (kom IP). Number choto hole (jemon /16), network boro (beshi IP).

Shohoj hisham: `/24` mane 256 ta IP address (choto network) `/16` mane 65,536 ta IP address (boro network) `/8` mane koti koti IP (khub boro network)

Ekhon ei number gulo mukhosto lage na. Shudhu ei tuku mone rakho: CIDR er number joto boro, network toto choto. `/24` beshi common, choto net- work er jonno.

### AWS e keno eta lage

Ei jinis ta AWS er jonno khubi important, karon AWS e jokhon tumi VPC (nijer network) banabe, tokhon CIDR diye bolte hobe koto boro network chao.

Jemon tumi VPC banale `10.0.0.0/16` (boro network, onek IP), tarpor tar bhitore choto choto subnet banale `10.0.1.0/24`, `10.0.2.0/24` (protita choto). Ei choto subnet gulo ke public ba private banano jay.

Ei je next chapter e VPC dekhbe, sekhane ei CIDR ar subnet er kaj bujhbe. Ekhon shudhu dharona ta thak.

### Ei chapter e mone rakhar kotha

Subnet holo ekta boro network ke choto tukro te bhag kora, jate gochano thake ar niyontron kora jay. CIDR notation (jemon /24) bole network koto boro — number joto boro, network toto choto. /24 mane 256 IP. AWS VPC banate ei CIDR ar subnet lage.

## Chapter 8: Router, Switch, Gateway — traffic er polic

### Shohoj kothay

Ekhon amra kichu jontro (device) niye jani, je gulo network e data ke thik jaygay pathay. Egulo baccha der moto kore bujhi.

Switch — dhoro ekta office er ekta floor e onek computer. Egulo ke ekshathe jog kore je jontro, jate tara nijeder modhye kotha bolte pare — seta holo switch. Switch ekta floor er (ekta network er) bhitore data pathay. Bhabo ekta office er intercom system — ek room theke arek room e kotha bolar jonno.

Router — ekhon jodi ek floor er lok arek floor e ba baire kotha bolte chay? Tokhon lage router. Router alada network er modhye data pathay. Bhabo ekta building er main gate er guard, je thik kore kon chithi bhitore jabe, kon ta baire jabe, kon dike jabe. Tomar barir wifi router thik ei kaj kore — barir device gulo ke internet er shathe jog kore.

Gateway — eta holo ekta network theke arek network e jaowar dorja. Router prayoi gateway er kaj kore. Bhabo building er main gate — bhitor theke baire jete hole ei gate diye jete hoy.

### Ekshathe kibhabe kaj kore

Dhoro tumi barite boshe google.com khulle:

Tomar phone data pathay wifi router e (switch er kaj kore barir device jog kore, router er kaj kore baire pathay). Router seta pathay tomar internet company te. Ora nana router er madhyome data ke google er server porjonto pouchhay. Uttor abar ulta pothe fire ashe. Ei protita step e router data ke thik dike pathacche.

### AWS e egulo r ki

AWS e ei dharona gulo alada naam e ache:

Internet Gateway (IGW) — tomar AWS network (VPC) ke internet er shathe jog kore. Eta na thakle tomar server internet e jete parbe na. Public subnet er server ra IGW diye internet e jay.

NAT Gateway — eta ekta bishesh jinis. Private subnet er server ra (jader public IP nai) jokhon internet e kichu download korte chay (jemon software update), tara NAT Gateway diye jay. Kintu majar bepar — NAT diye tara baire jete pare, kintu baire theke keu tader kache dhukte pare na. Eta ekta boro security feature.

Route Table — kon traffic kon dike jabe tar niyom er talika. Bhabo ekta signboard — “internet er jonno ei dike jao, bhitorer network er jonno oi dike jao”. AWS e route table diye thik kora hoy kon subnet er traffic kothay jabe.

Ei jinis gulo next chapter (VPC) e ekshathe dekhbe, tokhon puro chobi ta clear hobe.

### Ei chapter e mone rakhar kotha

Switch ekta network er bhitore device jog kore. Router alada network er modhye data pathay (barir wifi router). Gateway holo ek network theke arek e jaowar dorja. AWS e: Internet Gateway (IGW) VPC ke internet e jog kore, NAT Gateway private server der baire jete dey kintu bhitore dhukte dey na, Route Table thik kore kon traffic kon dike jabe.

## Chapter 9: Firewall ar Security — ke dhukbe, ke dhukbe na

### Shohoj kothay

Dhoro tomar barir samne ekjon guard ache. Shobai ke dhukte dey na — ekta list ache kake dhukte dewa jabe, kake na. Ei guard i holo Firewall.

Firewall holo ekta security system ja thik kore kon traffic (data) network e dhukbe ar kon ta ber hobe. Kharap ba onadhikar traffic ke atkay, bhalo traffic ke dhukte dey.

Bhabo ekta rule: “shudhu port 80 ar 443 e traffic dhukte dao (website), baki shob atkao”. Firewall ei rule follow kore — website er traffic dhukbe, kintu keu jodi onno kono port e dhukte chay, atkano hobe.

### Keno eto important

Internet e onek kharap lok ache jara tomar server e dhuke data churi korte chay ba nosto korte chay. Firewall na thakle tomar server unprotected, jekeu dhukte pare. Tai protita production server er firewall thake, ja thik kore ke ki korte parbe.

### AWS e firewall: Security Group ar NACL

Ei duita AWS interview er ekdom favorite proshno. Mon diye poro.

Security Group — eta holo ekta server (EC2) er nijer firewall. Eta thik kore oi ekta server e ke dhukte parbe, ke ber hote parbe. Jemon tumi rule dile “shudhu port 22 (SSH) e amar office er IP theke dhukte dao” — tahole shudhu

tumi SSH korte parba, r keu na.

Ekta boro bepar: Security Group holo stateful. Mane, tumi jodi baire jaowar onumoti dao, tar uttor apna theke bhitore ashte parbe, alada rule lage na. (Bhabo — tumi guard ke bolle “ami baire jachhi”, fir e ashle guard chine dhukte dey, notun kore permission lage na.)

NACL (Network ACL) — eta holo puro subnet er firewall (ekta server na, purota network er). Eta ekta baroloyer protection.

Ekta boro bepar: NACL holo stateless. Mane, tumi bhitore dhukar rule dile alada kore baire jaowar rule o dite hobe. Uttor apna theke jay na. (Bhabo — ei guard er kono smrti nai, protibar notun kore permission lage.)

### Shohoj tulona (interview er jonno)

Security Group: ekta server er firewall, stateful (uttor apna theke jay), instance level. NACL: purota subnet er firewall, stateless (protita direction alada rule), subnet level.

Ei pethok ta (“Security Group vs NACL”) AWS interview e prai guaranteed. Bhalo kore mone rakho.

### Ei chapter e mone rakhar kotha

Firewall thik kore kon traffic dhukbe ar ber hobe, kharap traffic atkay. AWS e Security Group holo ekta server er firewall (stateful, uttor apna theke jay), NACL holo purota subnet er firewall (stateless, protita direction alada rule). Ei pethok interview e ashe.

## Chapter 10: Load Balancer — bhir samlanor jontro

### Shohoj kothay

Dhoro ekta jonopriyo restaurant e ekjon i cashier. Bhir hole lomba line pore jabe, keu keu berie chole jabe. Ekhon jodi 5 jon cashier thake, ar ekjon lok darie thake je notun customer ke faka cashier er kache pathay — tahole line kom hobe, shobai druto service pabe. Ei je customer ke bhag kore dey — se holo Load Balancer.

Load Balancer holo ekta jontro ja ashа traffic ke onek server er modhye bhag kore dey, jate kono ekta server e beshi chap na pore.

Bhabo tomar website e ek shathe 10,000 manush dhukche. Ekta server eto chap nite parbe na, crash korbe. Tar bodole 5 ta server rakho, ar samne ekta load balancer boshiye dao — se 10,000 manush ke 5 server er modhye bhag kore dey (protita 2000). Ekhon kono server crash korbe na.

### Keno eto important

Boro website (Facebook, Amazon) er kotikoti user. Ekta server diye eta chalano oshomvob. Tai onek server, ar samne load balancer. Eta chara boro scale e kaj kora jay na. Ar jodi ekta server bhenge jay, load balancer bujhe felе baki server e traffic pathay — website bondho hoy na. Eta ke bole high availability.

### AWS e Load Balancer: ALB ar NLB

AWS e duidhoroner load balancer beshi lage (mone ache OSI model er Layer 4 ar Layer 7?):

ALB (Application Load Balancer) — eta Layer 7 e kaj kore (Application/HTTP layer). Eta HTTP traffic bujhe, tai smart decision nite pare. Jemon “/images er request ei server e pathao, /video er request oi server e pathao”.

Website er jonno ALB best. Beshirbhag DevOps kaje tumi ALB use korba.

NLB (Network Load Balancer) — eta Layer 4 e kaj kore (Transport/TCP layer). Eta khub druto ar onek beshi traffic samlate pare, kintu HTTP er bhitor bujhe na, shudhu TCP/port dekhe pathay. Jokhon khub high performance lage, tokhon NLB.

Shohoj kore: ALB smart kintu shudhu web traffic er jonno. NLB kom smart kintu khub druto ar shob dhoroner traffic er jonno. Ei “ALB vs NLB” interview e ashe.

### Ei chapter e mone rakhar kotha

Load Balancer asha traffic ke onek server e bhag kore dey, jate kono ekta server e beshi chap na pore ar website bondho na hoy (high availability). AWS e ALB (Layer 7, HTTP, smart, website er jonno) ar NLB (Layer 4, TCP, druto, high performance). ALB vs NLB interview e ashe.

## Chapter 11: VPC — AWS e nijer network banano

Ei chapter ta shobcheye important. Etokkhon ja ja shikhle — IP, subnet, CIDR, router, gateway, firewall — shob ekhane ekshathe kaje lagbe. Mon diye poro, karon eta AWS DevOps er hridoy.

### Shohoj kothay

Dhoro tumi AWS er ekta bishal building bhara nile. Ei building er bhitore tumi nijer moto kore ekta private office banate parba — nijer room, nijer niyom, nijer security. Baire theke keu tomar onumoti chara dhukte parbe na. Ei nijer private office ta holo VPC (Virtual Private Cloud).

VPC holo AWS er bhitore tomar nijer alada, private network. Ekhane tomar shob server, database thakbe, tomar niyontron e.

### VPC er bhitore ki ki thake

Ekhon etokkhon er shob jinis ekshathe jorai:

CIDR block — VPC banate prothome bolte hobe koto boro network chao. Je- mon `10.0.0.0/16` (boro, onek IP). Mone ache CIDR? Ekhane kaje laglo.

Subnet — VPC ke choto tukro te bhag koro. Duidhoroner: - Public subnet — jekhane server ra internet e jete pare (jemon web server) - Private subnet — jekhane server ra internet e jete pare na, lukano thake (jemon database)

Internet Gateway (IGW) — VPC ke internet e jog kore. Public subnet er server ra ei diye internet e jay.

NAT Gateway — private subnet er server ra ei diye baire jete pare (update download korte), kintu baire theke keu tader kache dhukte pare na.

Route Table — kon subnet er traffic kothay jabe tar niyom. Public subnet er route table IGW er dike point kore (internet), private subnet er route table NAT er dike.

Security Group ar NACL — firewall, kon traffic dhukbe thik kore.

### Ekta shohoj chobi — typical setup

Bhabo ekta website er jonno standard AWS setup:

Ekta VPC banale (`10.0.0.0/16`). Tar bhitore duita subnet: - Public subnet (`10.0.1.0/24`) — ekhane web server, jeta manush kholbe - Private subnet (`10.0.2.0/24`) — ekhane database, lukano, shudhu web server connect korte pare

Public subnet er web server internet e jay IGW diye. Manush website kholе web server e (public). Web server dorkar hole database er shathe kotha bole (private). Database sorasori internet e nai, tai nirapod — keu baire theke database e dhukte pare na.

Ei setup ta DevOps er ekdom classic pattern. Ei ekta chobi bujhle tumi 80% AWS networking bujhe gele.

### Keno database private subnet e

Ei proshno interview e guaranteed ashe. Uttor: database e important data thake (user info, password). Jodi database internet e khola thake, hackers dhukte parbe. Tai database ke private subnet e rakha hoy — shudhu bhitorer web server connect korte pare, baire theke keu na. Eta ekta boro security

best practice.

### Ei chapter e mone rakhar kotha

VPC holo AWS er bhitore tomar nijer private network. Ete CIDR (network er shize), public subnet (internet e jete pare), private subnet (lukano), IGW (internet e jog), NAT (private server baire jete pare kintu bhitore keu dhuke na), Route Table (traffic er dik). Standard pattern: web server public subnet e, database private subnet e — security r jonno.

## Chapter 12: Network Troubleshooting — problem khuje bar kora

### Shohoj kothay

Etokkhon tumi shikhle network kibhabe kaj kore. Kintu ashol DevOps kaj holo — jokhon kichu bhenge jay, problem khuje ber kora. Ei chapter e ami tomake

shei tool gulo dibo ja diye network problem khuje ber kora jay.

Ei tool gulo (mone ache Linux boi te kichu dekhechile?) rojkar kaje barbar lage.

### ping — device ta ki jibito

`ping` holo shobcheye shohoj tool. Eta ekta device e ekta choto message pathay ar dekhe uttor ashe kina. Uttor ashle bujhbe device ta chalu ar connect ache.

```
ping google.com
```

Eta google er server e barbar message pathabe ar dekhabe koto shomoy e uttor ashche (milliseconds e). Uttor ashle connection thik. Uttor na ashle kothao problem — device down, ba network e somossa.

### traceroute — data kon pothe jachhe

`traceroute` dekhay tomar data google porjonto jete kon kon router er madhy- ome jachhe. Bhabo ekta map — tumi kothay theke shuru korle, kon kon shohor ghure gontobbe pouchhale.

```
traceroute google.com
```

Eta prottek dhap dekhabe. Jodi kothao data atke jay, traceroute dekhiye debe thik kon jaygay atke geche. Problem er jayga khuje ber korte darun.

### curl — website theke uttor ana

`curl` diye tumi command line theke ekta website e request pathiye uttor dekhte paro (browser chara).

```
curl https://google.com
```

Eta website er kachhe request pathay ar ja fire ashe dekhay. DevOps kaje eta khub lage — server thik uttor dichhe kina, API kaj korche kina, shob curl diye check kora jay. Aro bistarito dekhte:

```
curl -v https://google.com
```

Ei `-v` (verbose) puro connection er detail dekhay — kon port, kon response code, shob.

### netstat / ss — kon port e ki chalche

Tomar nijer server e kon kon port khola ache ar ki chalche seta dekhte:

```
ss -tuln
```

Eta dekhabe kon kon port e software listen korche. Jodi tomar website chalar kotha kintu chalche na, ei diye check korte parba oi port e kichu chalche kina.

### dig / nslookup — DNS check

Mone ache DNS chapter e dekhechile?

```
dig google.com
nslookup google.com
```

Egulo diye DNS thik kaj korche kina check koro — naam theke thik IP ashche kina.

### Ekta typical troubleshooting flow

Dhoro tomar website kholche na. Tumi ki koraba? Ei order e check koro:

Prothome `ping` diye dekho server jibito kina. Tarpor `dig` diye dekho DNS thik IP dichhe kina. Tarpor `curl` diye dekho server uttor dichhe kina. Tarpor `ss` diye dekho thik port e software chalche kina. Tarpor Security Group check koro port khola kina. Ei step by step chinta korata i ekjon bhalo DevOps engineer er nishani — random guess kora na, systematically khoja.

### Ei chapter e mone rakhar kotha

Network problem khujte: `ping` (device jibito kina), `traceroute` (data kon pothe atke), `curl` (website uttor dichhe kina), `ss` (kon port e ki chalche), `dig`/`nslookup` (DNS thik kina). Problem hole random guess na kore step by step check koro — ei systematic chinta i bhalo engineer er nishani.

## Chapter 13: Advanced Topics — VPN, Peering, ar aro

### Shohoj kothay

Ekhon tumi network er basic shob bujho. Ei chapter e kichu advanced jinis dibo ja senior level e lage ar interview e bonus point dey. Egulo ekhon gobhire jana lage na, shudhu dharona thakle bhalo.

### VPN — nirapod tunnel

VPN (Virtual Private Network) holo ekta nirapod, gopon tunnel duita network er modhye, internet er upor diye. Bhabo — public rasta diye jachcho, kintu ekta gopon surong er bhitor diye, keu dekhte pay na tumi ki niye jachcho.

Company ra VPN use kore jate kormira barite boshe office er private network e nirapode dhukte pare. AWS e o VPN diye tomar office ke AWS VPC er shathe nirapode jog kora jay.

### VPC Peering — duita VPC jog kora

Dhoro tomar duita alada VPC ache (duita alada office). Tumi chao tara eke opore r shathe kotha boluk, kintu internet er upor diye na, private thakuk. Tokhon VPC Peering diye duita ke jog kora hoy — tara nijeder modhye private thikana diye kotha bolte pare.

### CDN — kachhe theke data dewa

CDN (Content Delivery Network) holo prithibir nana jaygay rakha server, jate user er kachher server theke data ashe, druto hoy. Bhabo — ekta website er server America te. Bangladesh er user er jonno dhire hobe. Kintu jodi Bangladesh eo ekta copy rakha thake (CDN), tahole Bangladesh er user er kachher server theke druto ashbe. AWS er CDN er naam CloudFront.

### Proxy ar Reverse Proxy

Proxy — tomar hoye je baire request pathay. Bhabo ekta assistant je tomar hoye bajar kore ashe.

Reverse Proxy — server er samne boshe je bahirer request gulo grohon kore, tarpor thik server e pathay. Nginx prayoi reverse proxy hishebe kaj kore. Load balancer o ekdhoroner reverse proxy.

### Ei chapter e mone rakhar kotha

VPN holo nirapod gopon tunnel duita network er modhye. VPC Peering duita VPC ke private jog kore. CDN (AWS e CloudFront) prithibir nana jaygay data er copy rakhe jate user er kachhe theke druto ashe. Reverse proxy (jemon Nginx) server er samne boshe request grohon kore. Egulo advanced, dharona thakle interview e bonus.

## Chapter 14: Hate-kolome Project — nijer VPC banao

Ei porjonto ja shikhle, ekhon shob ekshathe kaje lagabe. Ei project ta korle tomar networking gyan ashol kaje pakapokto hobe. Ei ekta project interview e dekhale tumi alada hoye jabe.

### Project er lokkho

Tumi AWS e nijer hate ekta complete VPC setup banabe — public subnet, private subnet, ekta web server (jeta internet theke khola jay), ar ekta private server (jeta shudhu bhitor theke connect kora jay). Eta ekdom real-world DevOps setup.

### Ki ki banabe (step by step)

Ei step gulo AWS Console e (ba parle Terraform e) koro:

Step 1 — VPC banao. CIDR dao `10.0.0.0/16`. Eta tomar boro network.

Step 2 — duita subnet banao. Public subnet: `10.0.1.0/24` Private subnet: `10.0.2.0/24`

Step 3 — Internet Gateway banao ar VPC te jog koro. Eta tomar VPC ke internet e jog korbe.

Step 4 — NAT Gateway banao public subnet e. Eta private server ke baire jete debe (kintu bhitore keu dhukbe na).

Step 5 — Route Table thik koro. Public subnet er route table — internet er (`0.0.0.0/0`) traffic IGW er dike pathao. Private subnet er route table — internet er traffic NAT er dike pathao.

Step 6 — EC2 server banao. Ekta public subnet e (web server) — public IP shoho. Ekta private subnet e (app/db server) — public IP chara.

Step 7 — Security Group thik koro. Web server: port 22 (SSH) shudhu tomar IP theke, port 80/443 shobar jonno. Private server: shudhu web server theke connection nite dao.

### Ki test korba

Setup shesh hole ei gulo check koro:

Public web server e SSH kore dhukte parcho kina (tomar IP theke). Public web server theke private server e connect korte parcho kina (bhitor theke). Private server sorasori internet theke dhukte para jachhe na (eta thik — private thakar

kotha). Private server nije internet e jete parche kina NAT diye (jemon `curl` `google.com` kaj kore kina).

Ei chchoy ta jinis kaj korle bujhbe tumi ekta production-grade network banate parcho.

### Bonus — Terraform diye koro

Prothome Console e manually koro, jate protita jinis bujho. Tarpor challenge nao — ei puro setup ta Terraform code diye banao. Tokhon tumi `terraform` `apply` diye ek command e puro network banate parba, ar `terraform destroy` diye muche felte parba. Eta i asol DevOps — infrastructure as code. (Terraform er boi porey pele ei practice ta kaje lagbe.)

### Ei project ke resume e kibhabe dekhabe

“Designed and deployed a production-style AWS VPC with public/private sub-

net architecture, implementing NAT Gateway for secure outbound access, and Security Groups following least-privilege principles.” — erokom ekta line, ar GitHub e Terraform code er link — ei ekta jinis onek interview er dorja khule debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta VPC banao: CIDR, public+private subnet, IGW, NAT, Route Table, EC2 server, Security Group — shob ekshathe. Prothome Console e manually, tarpor Terraform e. Ei ekta project e etokkhon er shob shekha jinis ekshathe kaje lagbe, ar resume te dekhale tumi alada hobe.

## Chapter 15: Interview er jonno prostuti

Etokkhon je shob shikhle, ekhon dekhi interview e ei gulo kibhabe ashe. Ami 10+ bochor e onek interview niyechi, tai bolte pari kon proshno gulo barbar ashe. Ei gulo prostut korle tumi confident thakba.

### Shobcheye common proshno gulo

“Private ar public subnet er pethok ki?” Uttor: Public subnet er route table Internet Gateway er dike point kore, tai er server ra internet e jete pare. Private subnet er route table IGW er dike point kore na (NAT er dike), tai er server ra sorasori internet e nai — lukano thake. Database erokom private subnet e rakha hoy security r jonno.

“Security Group ar NACL er pethok ki?” Uttor: Security Group ekta instance (server) level firewall, ar stateful (uttor apna theke fire jay). NACL subnet level firewall, ar stateless (protita direction alada rule lage). Security Group beshi use hoy, NACL ekta extra layer.

“TCP ar UDP er pethok?” Uttor: TCP nirbhoyoggo, data thik moto ar order e pouchay, harale abar pathay — website/download er jonno. UDP druto kintu garanti nai — video/game/voice er jonno.

“ALB ar NLB er pethok?” Uttor: ALB Layer 7 e kaj kore, HTTP bujhe, path onujayi route korte pare (smart), website er jonno. NLB Layer 4 e kaj kore, khub druto, high performance, kintu HTTP er bhitor bujhe na.

“NAT Gateway keno lage?” Uttor: Private subnet er server der public IP nai, tai tara sorasori internet e jete pare na. Kintu tader software update dorkar hote pare. NAT Gateway tader baire jete dey (outbound), kintu baire theke keu tader kache dhukte pare na (no inbound) — tai nirapod thake.

“DNS kibhabe kaj kore?” Uttor: DNS naam (jemon google.com) theke IP address ber kore dey, jate computer connect korte pare. Internet er phonebook er moto.

### Ekta boro tips

Interview e shudhu definition mukhosto bolle hobe na. Tara dekhte chay tumi bujhe bolcho kina. Tai protita uttor er shathe ekta example ba “keno” jog koro. Jemon shudhu “NACL stateless” na bole, “NACL stateless, mane bhitore dhukar rule dile alada kore baire jaowar rule o dite hoy” — ei rokom bujhe bolle tumi alada hobe.

Ar jodi kono proshno na paro, “jani na” bola bhalo, kintu tarpor “tobe ami erokom bhabchi…” bole tomar chinta dekhao. Interviewer ra dekhte chay tumi kibhabe chinta koro, shudhu mukhosto na.

### Ei chapter e mone rakhar kotha

Common interview proshno: public vs private subnet, Security Group vs NACL, TCP vs UDP, ALB vs NLB, NAT Gateway keno lage, DNS kibhabe kaj kore. Shudhu definition na, protita r shathe “keno” ar example jog koro. Na parle bujhe chinta dekhao, shudhu mukhosto na.

## Shesh Kotha — ekhon tumi kothay

Obhinondon. Tumi ekhon networking er ekdom zero theke ekta shokto bhitti banie fellе. Ekbar bhabo — shurute “network ki” o janle na, ekhon tumi VPC design korte paro, firewall bujho, load balancer bujho, ar network problem step by step khuje ber korte paro.

### Tumi ekhon ki ki bujho

Network ar internet er dharona, IP address (public/private), port, DNS, protocol (TCP/UDP, HTTP/HTTPS), OSI model er important layer gulo, subnet ar CIDR, router/switch/gateway, firewall (Security Group/NACL), load balancer (ALB/NLB), ar shobcheye boro — AWS VPC kibhabe puro ekshathe kaj kore. Ar network problem troubleshoot korar tool o pero (ping, curl, dig, traceroute).

Egulo ekjon DevOps engineer er ashol bhitti. Onek engineer tool pare kintu ei bhitti bojhe na — tumi ekhon tader theke egiye.

### Erpor ki

Ei networking er gyan ekhon shob jaygay kaje lagbe:

Jokhon Docker chalabe, port mapping bujhbe. Jokhon Kubernetes shikhbe, Service ar Ingress (network er jinis) shohoj lagbe. Jokhon Terraform e VPC banabe, ei chapter er shob jinis code e likhbe. Jokhon production e kichu bhenge jabe, ei troubleshooting skill diye thik korba.

### Shobcheye boro upodesh

Chapter 14 er project ta nishchoi koro — nijer hate ekta VPC banao. Pore geole networking mone thake na, hate korle mone thake. Ei ekta project tomake networking e confident kore debe, ar interview e dekhale tumi alada hobe.

Networking ekta shokti — beshirbhag engineer eta abohela kore, tai je bujhe se egiye jay. Tumi ekhon egiye. Lege thako, project koro, ar egiye jao.

Tomar DevOps journey er jonno shubhokamona. Tumi parba.
