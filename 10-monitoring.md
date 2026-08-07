# Monitoring for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Networking, Docker, Git, CI/CD, Kubernetes, Bash Scripting, ar Terraform shikhecho. Onek durot esheche. Ekhon amra shikhbo Monitoring — kibhabe ekta server ba application-er "shastho" (health) shobshomoy dekha jay, ekta chobi-r moto kore. Ei kaj-e amra babohar korbo duita tool — Prometheus ar Grafana, jara ekshathe DevOps-er duniya-e prai shob jaygay babohar hoy.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter er shesh e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: Monitoring jinish ta ki, ar keno lage

### Ekta shohoj golpo

Dhoro tomar gaari-te ekta dashboard ache — jekhane speed, fuel koto ache, engine gorom hoye jachhe kina, shob dekhano hoy. Ei dashboard na thakle, tumi jantei parba na gaari-r ki obostha, jotokkhon na kono boro shomossa hoye jay, jemon gaari bondho hoye jaowa.

Server-o thik ei rokom. Ekta server-er CPU, memory, disk koto babohar hocche, application thik cholche kina — ei shob na dekhle, tumi jantei parba na kobe shomossa hocche, jotokkhon na website bondho hoye jay ar customer complain kore.

Monitoring mane holo — server ar application-er "dashboard" banano, jate tumi shobshomoy dekhte paro ki obostha, ar shomossa hole age theke bujhte paro.

### Keno eta eto guruttopurno DevOps-e

Mone ache Bash Scripting boi theke amra ekta disk check script banaychilam? Sheta chhilo monitoring-er ekta chhoto rup. Kintu real company-te, hazar hazar server, application cholmman thake — ei shob-er health, hate kore check kora oshomvob. Ekta professional monitoring system lage, jeta shobkichu automatic dekhe, ar shomossa hole shathe shathe janay.

### Monitoring na thakle ki hoy

Dhoro tomar website-er server-er disk pura bhore geche, kintu tumi eta jano na. Ekshomoy website crash kore, customer complain kore, ar tumi tokhon-e prothom jano shomossa-ta. Ei rokom obostha ke bole "reactive" — shomossa hoyar por bujha. Monitoring diye tumi "proactive" hote paro — shomossa hoyar age-i bujhe fela.

### Ei chapter e mone rakhar kotha

Monitoring mane server ar application-er "shastho" (CPU, memory, disk, ityadi) shobshomoy dekha, jate shomossa hoyar age-i bujha jay. Eta na thakle, shomossa hole customer-er kach theke prothom jana jay, jeta khub kharap.

### Interview e ki jigges kore

"Monitoring ki, ar keno DevOps-e guruttopurno?" Uttor: Monitoring mane server ar application-er obostha (CPU, memory, disk, response time, ityadi) shobshomoy track kora, jate shomossa hoyar age-i bujha jay ar shomadhan kora jay, customer-er upor prophab porar age.

## Chapter 2: Prometheus ki

### Shohoj kore bolte gele

Prometheus holo ekta tool, jeta server ar application-er "tottho" (metric, porer chapter-e bistarito) niyomito, ghono ghono jome rakhe, ar shei tottho-r upor proshno korte dey.

### Ekta shohoj golpo

Bhabo Prometheus ekta doctor, je protyek 15-30 shekend por-por, tomar shorir-er blood pressure, pulse, temperature check kore, ar ekta khata-y likhe rakhe. Pore jodi tumi jante cha "gato ghontay amar pulse koto chhilo?", doctor-er khata dekhle uttor pawa jay.

### Prometheus-er mul kaj

Data collect kora — server, application theke niyomito metric (shongkha) tule ana. Data rakha — ei shob metric-ke shomoy shoho (timestamp) jome rakha, jate age r data-o dekha jay. Proshno-r uttor deya — "gato ekghonta-e CPU usage kemon chhilo?" — ei rokom proshno korle uttor deya.

### Keno Prometheus eto popular

`Free ar open-source` — kono kharoch nai, jekeu babohar korte pare. Kubernetes-er shathe khub bhalo mile jay — mone ache Kubernetes boi theke? Boro boro company (SoundCloud, jekhane eta prothom banano hoyeche, tarpor Google, ityadi) babohar kore, industry-standard hoye geche.

### Ei chapter e mone rakhar kotha

Prometheus ekta tool jeta server/application-er metric niyomito collect kore, shomoy shoho jome rakhe, ar proshno korle uttor dey. Eta free, open-source, ar Kubernetes-er shathe khub bhalo mile jay.

### Interview e ki jigges kore

"Prometheus ki?" Uttor: Prometheus ekta open-source monitoring tool, jeta server ar application theke niyomito metric collect kore, time-series (shomoy shoho) hishebe jome rakhe, ar shei data-r upor proshno korte dey.

## Chapter 3: Metric — shongkha diye obostha bujha

### Metric ki

Metric holo ekta shongkha, jeta kono ekta obostha bujhay, ekta nirdishto shomoy-e. Jemon "ekhon CPU usage 45%", "ekhon 120 ta request ashche protishekhonde", "ekhon memory 2 GB babohar hocche".

### Kichu shadharon metric-er example

`CPU usage` — server koto percent kaj korche. Memory usage — koto RAM babohar hocche. Disk usage — koto storage bhorte geche (mone ache Linux boi theke df?). Request count — kotogulo request ashche, protishekhonde. Response time — ekta request-er uttor dite koto shomoy lagche.

### Metric-er ekta khub important boishishtho — Time-series

Prometheus ekta metric-ke ekbar-i rakhe na, protibar (jemon protyek 15 shekend) niye rakhe, shomoy shoho. Ei jonno eke bole "time-series data". Eta diye tumi dekhte paro CPU usage gato 1 ghonta-e kibhabe bodleche, shudhu ekhon-er obostha na.

### Ekta shohoj chobi

`Shomoy: 10:00` — CPU: 40% Shomoy: 10:15 — CPU: 55% Shomoy: 10:30 — CPU: 85% Shomoy: 10:45 — CPU: 50%

Ei rokom data dekhe, tumi bujhte paro 10:30-e ekta shomossa hoyechilo (CPU 85% e uthechilo), jeta shudhu "ekhon"-er obostha dekhle bujha jetona.

### Metric-er naam kemon hoy

Prometheus-e metric-er naam shadharonoto erokom hoy: cpu_usage_percent, memory_available_bytes, http_requests_total. Ei naming-e ekta pattern thake, jate bujha jay ki type-er metric eta.

### Ei chapter e mone rakhar kotha

Metric holo ekta shongkha, ekta nirdishto shomoy-e obostha bujhanor jonno (CPU, memory, request count). Prometheus ei metric-ke time-series hishebe rakhe, mane shomoy shoho, jate purono obostha-o dekha jay, shudhu ekhon-er na.

### Interview e ki jigges kore

"Time-series data ki?" Uttor: Time-series data mane, ekta metric-er mul, protyek nirdishto shomoy-e (jemon protyek 15 shekend) rekhe deya, jate age-r shomoy-er trend dekha jay, shudhu current obostha na.

## Chapter 4: Prometheus install kora

### Download kora

Linux-e Prometheus download korte:

```
wget https://github.com/prometheus/prometheus/releases/download/v2.53.0/prometheus-2.53.0.linux-amd64.tar.gz
```

Note: version number shomoy-er shathe bodlate pare, prometheus.io/download theke shothik link niye nio.

### File-ta ber kora

```
tar -xvzf prometheus-2.53.0.linux-amd64.tar.gz
cd prometheus-2.53.0.linux-amd64
```

Mone ache Linux boi theke tar command? Eta compress kora file-ke ber kore.

### Prometheus chalu kora

```
./prometheus --config.file=prometheus.yml
```

Ei command diye Prometheus chalu hobe, prometheus.yml file-e likha configuration onujayi (porer chapter-e dekhbo).

### Check kora

Browser-e giye:

```
http://localhost:9090
```

Ei address-e Prometheus-er nijer web interface khulbe. Eta dekhle bujha jay, Prometheus thik moto chalu hoyeche.

### Prometheus-er default port

Prometheus default-bhabe 9090 port-e chole (mone ache Networking boi theke port?). Eta mone rakha bhalo, karon eta khub common ekta interview proshno.

### Ei chapter e mone rakhar kotha

Prometheus wget diye download kora hoy, tar diye ber kora hoy, ./prometheus --config.file=prometheus.yml diye chalu kora hoy. Default port 9090, browser-e localhost:9090 diye dekha jay.

### Interview e ki jigges kore

"Prometheus default-bhabe kon port-e chole?" Uttor: 9090 port-e. Browser-e http://localhost:9090 diye Prometheus-er web interface dekha jay.

## Chapter 5: Prometheus-ke ki dekhte bola

prometheus.yml file ki

Ei file-e Prometheus-ke bola hoy, "kon kon jayga theke data collect korbe". Mone ache Docker Compose ba Kubernetes boi theke YAML file? Prometheus-o eki dhoron-er file babohar kore.

### Ekta shohoj prometheus.yml

```
global:
scrape_interval: 15s
```

```
scrape_configs:
- job_name: "prometheus"
static_configs:
- targets: ["localhost:9090"]
```

### Protita ongsho ki mane

`scrape_interval: 15s` — protyek 15 shekend por-por, notun data collect korbe. ("Scrape" mane "tule ana".)

`job_name: "prometheus"` — ei "kaj"-er ekta naam, jate track kora jay ki niye data ana hocche.

`targets: ["localhost:9090"]` — kon jayga theke data ana hobe. Ei example-e, Prometheus nijer-i tottho collect korche.

### Aro ekta target jog kora

```
scrape_configs:
- job_name: "prometheus"
static_configs:
- targets: ["localhost:9090"]
```

- job_name: "my_server" static_configs: - targets: ["192.168.1.10:9100"]

Ekhon Prometheus duita jayga theke data ana shuru korbe — nijer theke, ar "my_server" theke (mone ache Networking boi theke IP:Port format?).

"Target" ki

Target holo shei jayga jekhan theke Prometheus data ney. Kintu ekta shorto ache — target-ta ekta nirdishto format-e data dite hobe, jeta Prometheus bujhte pare. Ei kaj-ta kore "Exporter" (porer chapter-e dekhbo).

### Ei chapter e mone rakhar kotha

prometheus.yml file-e scrape_configs diye bola hoy kon target theke data ana hobe, ar koto ghono ghono. scrape_interval bole koto shekend por-por data ana hobe.

### Interview e ki jigges kore

"prometheus.yml file-e scrape_interval ki bole?" Uttor: Eta bole Prometheus koto ghono ghono (jemon protyek 15 shekend) notun metric data collect korbe, target gulo theke.

## Chapter 6: PromQL — Prometheus-ke proshno kora

### PromQL ki

PromQL (Prometheus Query Language) holo Prometheus-ke proshno korar bhasha. Mone ache Python boi theke SQL query-r moto? PromQL-o thik shei rokom, kintu Prometheus-er data-r jonno.

### Prometheus-er web interface-e query chalano

http://localhost:9090 khule, "Graph" tab-e giye, ekta query likhle result dekha jay.

### Ekta shohoj query

up

Ei command dile, dekha jabe kon kon target ekhon "up" (mane chalu) ache. Result 1 mane chalu, 0 mane bondho.

### Ekta metric-er ekhon-er mul dekha

process_cpu_seconds_total

Ei query, protita target-er CPU-r shongkha dekhabe, ekhon porjonto koto CPU shomoy khoroch hoyeche.

### Shomoy-r range niye query kora

process_cpu_seconds_total[5m]

Ei [5m] mane "gato 5 minute-r data dao".

rate() — protishekhonde koto beshi hocche, dekha

Onek shomoy shudhu "koto" na, "koto druto bariche" jana lage:

rate(process_cpu_seconds_total[5m])

Ei rate() function, gato 5 minute-e ei metric koto druto (protishekhonde) beRece, seta bole. Eta khub common, CPU/traffic-er "hare" dekhar jonno.

### Filter kora, nirdishto job-er data

up{job="my_server"}

Ei {job="my_server"} mane, shudhu "my_server" job-er data dekhao, baki shob bad.

### Ei chapter e mone rakhar kotha

PromQL diye Prometheus-ke proshno kora hoy. up diye target-er obostha dekha jay. rate() diye protishekhonde koto beRece, dekha jay. {job="naam"} diye nirdishto job-er data filter kora jay.

### Interview e ki jigges kore

"PromQL-e rate() function ki kore?" Uttor: rate() function ekta metric-er protishekhonde-r "hare" (koto druto bariche) calculate kore, ekta nirdishto shomoy-er range-er upor. Eta CPU usage, network traffic, ityadi-r trend dekhar jonno khub babohar hoy.

## Chapter 7: Exporter — onno software-er tottho ana

### Shomossa ta ki

Prometheus nijer-i chalu ache, ar nijer tottho-o rakhe. Kintu tumi to shudhu Prometheus-er tottho jantee cha na, tumi ashol server-er CPU, memory, ba MySQL database-er obostha jante cha. Kintu ei shob software (Linux server, MySQL) Prometheus-er bhasha bojhena.

### Shomadhan — Exporter

Exporter holo ekta chhoto software, jeta ekta nirdishto system (jemon Linux server, MySQL, Docker) theke tottho niye, Prometheus-er bujhar moto format-e bhangiye dey.

### Node Exporter — Linux server-er tottho anar jonno

Node Exporter holo shobcheye common exporter, jeta ekta Linux server-er CPU, memory, disk, network — shob tottho ber kore, Prometheus-er jonno ready kore.

### Node Exporter install kora

```
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar -xvzf node_exporter-1.8.0.linux-amd64.tar.gz
cd node_exporter-1.8.0.linux-amd64
./node_exporter
```

Node Exporter default-bhabe 9100 port-e chole.

### Prometheus-ke Node Exporter dekhte bola

prometheus.yml-e jog koro:

```
scrape_configs:
- job_name: "node"
static_configs:
- targets: ["localhost:9100"]
```

### Ekta shohoj golpo

Bhabo, Node Exporter ekta translator, je Linux server-er "bhasha"-ke Prometheus-er "bhasha"-y ulTiye dey. Alada alada software-er jonno alada alada translator (exporter) ache — MySQL exporter, Docker exporter, ityadi.

### Ei chapter e mone rakhar kotha

Exporter, ekta system-er tottho niye, Prometheus-er bujhar moto format-e deya hoy. Node Exporter shobcheye common, Linux server-er tottho anar jonno, default port 9100.

### Interview e ki jigges kore

"Node Exporter ki, ar keno lage?" Uttor: Node Exporter holo ekta chhoto program je ekta Linux server-er CPU, memory, disk, network-er tottho, Prometheus-er bujhar moto format-e ready kore. Eta na thakle, Prometheus shorasori server-er hardware tottho bujhtE parbena.

## Chapter 8: Alert — shomossa hole shathe shathe janano

### Shomossa ta ki

Dhoro tomar disk usage 90% chole geche. Tumi kokhono Prometheus-er dashboard khule na dekhle, eta jante parbena. Real DevOps kaj-e, tumi cha shomossa hole automatic ekta message pao, dashboard baar-baar check na kore.

### Shomadhan — Alertmanager

Alertmanager holo Prometheus-er ekta shongi tool, jeta shomossa hole (jemon disk 90%-er beshi) email, Slack, ba onno kono jaygay message pathay.

### Ekta shohoj Alert rule

alert.rules.yml file-e:

groups: - name: server_alerts rules: - alert: HighDiskUsage expr: disk_used_percent > 90 for: 5m annotations: summary: "Disk usage khub beshi"

### Protita ongsho ki mane

`alert: HighDiskUsage` — ei alert-er naam.

`expr: disk_used_percent > 90` — ei shorto shotti hole, alert trigger hobe. (PromQL query, mone ache?)

`for: 5m` — ei shorto 5 minute dhore true thakle-i alert pathabe, ekshomoy true hoyei na, jate mithhya alarm kom hoy.

`annotations: summary` — alert-er bhitore ki lekha thakbe.

### Prometheus-ke Alertmanager-er kotha bola

```
prometheus.yml-e:
```

```
alerting:
alertmanagers:
- static_configs:
- targets: ["localhost:9093"]
```

```
rule_files:
- "alert.rules.yml"
```

### Keno "for: 5m" rakha guruttopurno

Jodi shorasori "1 shekend-e-i alert pathao" rakho, kokhono CPU 1 shekend-er jonno spike hoye abar thik hoye jete pare, kintu tumi mithhya alert pete thakba. "for: 5m" rakhle, shomossa shotti-i thakle-i alert ashbe, mone rakhar moto ekta bhalo practice.

### Ei chapter e mone rakhar kotha

Alertmanager, Prometheus-er shathe kaj kore, kono shorto true hole (jemon disk 90%-er beshi) automatic message pathay. alert.rules.yml file-e shorto (expr) ar koto shomoy dhore true thakle pathabe (for) likha hoy.

### Interview e ki jigges kore

"Alert rule-e for: 5m keno rakha hoy?" Uttor: Eta bole shorto-ta 5 minute dhore true thaklei alert pathano hobe, ekbar-e true hoyei na. Eta mithhya/temporary spike-er jonno onek shomoy alert pathano theke bachay.

## Chapter 9: Grafana ki

### Shohoj kore bolte gele

Prometheus data collect kore rakhe, kintu Prometheus-er nijer dashboard khub shadharon dekhte. Grafana holo ekta tool, jeta shundor, colorful graph ar dashboard banay, Prometheus-er (ba onno source-er) data diye.

### Ekta shohoj golpo

Bhabo Prometheus ekta doctor je tottho joma kore, likhe rakhe khata-y. Grafana holo shei tottho-gulo, ekta shundor chart-e, color diye, graph diye dekhano — thik jemon hospital-er ekta screen-e heart-rate-er wave graph dekhano hoy.

### Prometheus ar Grafana-r relation

Prometheus data collect kore ar rakhe. Grafana Prometheus theke data ney, ar shundor bhabe dekhay. Duita alada tool, kintu ekshathe khub bhalo kaj kore — beshirbhag DevOps setup-e duitai thake.

### Keno Grafana eto popular

Onek dhoroner data source-er shathe kaj kore (Prometheus chhara-o, MySQL, Elasticsearch, ar onek) — mone ache Prometheus data source hishebe? Free ar open-source. Dashboard shundor, ar customize kora shohoj.

### Ei chapter e mone rakhar kotha

Grafana ekta tool jeta Prometheus (ba onno source)-er data niye, shundor, colorful graph ar dashboard banay. Prometheus data collect kore, Grafana shundor kore dekhay.

### Interview e ki jigges kore

"Prometheus ar Grafana-r modhye pethok ki?" Uttor: Prometheus data collect kore ar time-series hishebe rakhe. Grafana shei data (Prometheus theke, ba onno source theke) niye, shundor, visual graph ar dashboard banay. Duita ekshathe, ekta puro monitoring solution hoy.

## Chapter 10: Grafana install kora

Download kora (Linux-e)

```
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable
```

```
main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
```

### Grafana chalu kora

```
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

### Mone ache Linux boi theke systemctl?

### Check kora

Browser-e giye:

```
http://localhost:3000
```

Grafana default-bhabe 3000 port-e chole.

### Prothom bar login kora

Default username ar password dutai admin. Prothom bar login korle, Grafana notun password shet korte bolbe.

### Grafana-r port mone rakhar upay

Prometheus — 9090. Grafana — 3000. Node Exporter — 9100. Ei tin-ta port khub common interview proshno, mone rakho.

### Ei chapter e mone rakhar kotha

Grafana apt-get install grafana diye install kora hoy, systemctl start grafana-server diye chalu kora hoy. Default port 3000, prothom login admin/admin diye.

### Interview e ki jigges kore

"Grafana default-bhabe kon port-e chole?" Uttor: 3000 port-e. browser-e http://localhost:3000 diye access kora jay, prothom login admin/admin diye kore, tarpor password bodlate hoy.

## Chapter 11: Grafana-ke Prometheus-er shathe jog kora

### Data Source jog kora

Grafana khule, bam pashe "Connections" -> "Data sources" e jao. "Add data source" e click koro. "Prometheus" bebe koro.

### Prometheus-er URL deya

URL field-e:

```
http://localhost:9090
```

Ei URL diye Grafana bujhbe, kothay Prometheus ache. "Save & Test" button-e click korle, jodi thik moto jog hoy, ekta shobuj "Working" message dekhabe.

### Keno eta guruttopurno

Ei ekta step-i Grafana-ke bole "kon jayga theke data anba". Eta na korle, Grafana-r kachhe kono data-i thakbena dekhanor jonno, karon Grafana nijei kono data collect kore na, shudhu deykhay.

### Test kora — ekta shohoj query

Data source jog kora hoye gele, "Explore" tab-e giye, ekta PromQL query (mone ache Chapter 6?) chaliye dekhte paro data ashche kina:

up

Ei query dile, Grafana Prometheus-theke data ene, ekta graph-e dekhabe.

### Ei chapter e mone rakhar kotha

Grafana-e Prometheus-ke "Data Source" hishebe jog korte hoy, URL diye (http://localhost:9090). Ekbar jog hole, Grafana Prometheus-er shob data babohar korte pare.

### Interview e ki jigges kore

"Grafana-e Prometheus kibhabe jog korba?" Uttor: Grafana-e "Connections" -> "Data sources" e giye, Prometheus bebe kore, Prometheus-er URL (jemon http://localhost:9090) diye, "Save & Test" korle jog hoye jay.

## Chapter 12: Dashboard banano

### Dashboard ki

Dashboard holo ekta page-e, koyekta graph/panel ekshathe shajano, jate ekbar-e puro system-er obostha dekha jay, thik gaari-r dashboard-er moto (mone ache Chapter 1?).

### Notun Dashboard banano

Grafana-e, bam pashe "Dashboards" e giye, "New" -> "New Dashboard" e click koro.

### Ekta Panel jog kora

"Add visualization" e click koro. Data source hishebe Prometheus bebe koro. Query box-e ekta PromQL query dao, jemon:

rate(process_cpu_seconds_total[5m])

Ei query-r result-ta ekta graph hishebe dekhabe, shathe shathe.

### Panel-er naam ar shetting

Panel-er upore ekta naam dite paro, jemon "CPU Usage". Graph-er type-o bodlano jay — line graph, bar graph, number, ityadi.

### Dashboard save kora

Upore "Save dashboard" button-e click kore, ekta naam diye save koro.

### Ekta shohoj real example — puro dashboard

Dhoro tumi ekta server-er dashboard banate cha, jate 3 ta panel thake:

Panel 1 — CPU usage (rate(process_cpu_seconds_total[5m])) Panel 2 — Memory usage (node_memory_MemAvailable_bytes, node exporter-er metric) Panel 3 — Disk usage (node_filesystem_avail_bytes)

Protita panel alada query diye banale, ekta dashboard-e ekshathe dekhbe, shob obostha ekbar-e.

### Ei chapter e mone rakhar kotha

Dashboard-e koyekta Panel thake, protita panel-e ekta PromQL query diye, ekta graph dekhano hoy. "Add visualization" diye panel banano hoy, "Save dashboard" diye shob save kora hoy.

### Interview e ki jigges kore

"Grafana Dashboard ar Panel-er modhye pethok ki?" Uttor: Dashboard holo puro page, jekhane koyekta Panel ekshathe shajano thake. Protita Panel ekta nirdishto metric/query-r graph dekhay, jemon CPU ba memory usage. Dashboard-e onek panel mile, ekbar-e puro system-er obostha dekha jay.

## Chapter 13: Panel ar Graph shajano

### Alada dhoroner Panel

Grafana-e onek dhoroner panel banano jay:

Time series — shomoy-er shathe kibhabe bodleche, line graph diye (CPU usage-er moto).

Gauge — ekta "speedometer" er moto dekhte, ekta shongkha koto percent (jemon disk usage kotota bhorlo).

Stat — ekta boro shongkha, ekhon-er obostha dekhanor jonno (jemon "ekhon 5 ta server up ache").

Table — data-ke table format-e dekhanor jonno.

### Threshold — color diye shabdhan kora

Grafana-e panel-er "threshold" shet kora jay, jate shongkha nirdishto shima paar korle, color bodle jay — jemon disk usage 80%-er niche shobuj, 80-90% holud, 90%-er beshi lal. Eta ekbar dekhei bujha jay kothay shomossa.

### Panel-e threshold shet kora

Panel edit korar shomoy, "Thresholds" section-e giye:

0-80% -> Green 80-90% -> Yellow 90-100% -> Red

### Refresh rate shet kora

Dashboard koto ghono ghono automatic update hobe, seta shet kora jay, upore "Refresh" dropdown-e (jemon protyek 30 shekend).

### Ekta shohoj real dashboard design

Boro shongkha (Stat panel) diye — ekhon koyta server up ache. Gauge diye — ekhon disk koto percent bhorlo. Time series diye — gato 1 ghonta-e CPU usage-er trend.

Ei tinta mile, ekta shundor, shohoj-e bujhar moto dashboard hoy.

### Ei chapter e mone rakhar kotha

`Grafana-e Time series, Gauge, Stat, Table` — alada alada dhoroner panel banano jay, dorkar onujayi. Threshold diye color-code kora jay (green/yellow/red), jate shomossa ekbar dekhei bujha jay.

### Interview e ki jigges kore

"Grafana-e threshold ki kaj kore?" Uttor: Threshold diye, ekta metric-er mul nirdishto shima paar korle, panel-er color bodle jay (jemon shobuj theke lal). Eta dekhle, kono nombor detail-e na poRe-o, ekbar takiei bujha jay kothay shomossa hocche.

## Chapter 14: Docker-e Prometheus ar Grafana chalano

### Keno Docker diye shohoj

Mone ache Docker boi theke? Prometheus, Grafana ke ekta ekta kore install na kore, Docker Compose diye, ekta command-e shob chalano onek shohoj.

docker-compose.yml file

```
version: "3.8"
services:
prometheus:
image: prom/prometheus
ports:
```

- "9090:9090" volumes: - ./prometheus.yml:/etc/prometheus/prometheus.yml

```
grafana:
image: grafana/grafana
ports:
- "3000:3000"
```

### Protita ongsho ki mane

prometheus service — prom/prometheus image babohar kore, port 9090 khola, ar prometheus.yml file-ta container-er bhitore volume diye jog kora (mone ache Docker boi theke Volume?).

grafana service — grafana/grafana image babohar kore, port 3000 khola.

### Chalano

```
docker-compose up -d
```

Ei command-e, ekbar-e Prometheus ar Grafana duitai chalu hoye jabe.

### Grafana-theke Prometheus-e jog kora, Docker Compose-e

Jodi duitai ekii Docker network-e thake (mone ache Docker boi theke Network?), Grafana-r data source URL-e "localhost" na diye, container-er naam babohar korte hobe:

```
http://prometheus:9090
```

### Keno eta shohoj upay

Ekta command-e (docker-compose up -d) puro monitoring setup chalu, ekta command-e (docker-compose down) shob bondho. Notun team member-ke shudhu ei file-ta dile, shei-o shathe shathe same setup pete pare.

### Ei chapter e mone rakhar kotha

docker-compose.yml file-e Prometheus ar Grafana-r service likhe, docker-compose up -d diye ekshathe chalano jay. Grafana-theke Prometheus-e jog korte, container-er naam (jemon prometheus) babohar kora hoy, localhost na diye.

### Interview e ki jigges kore

"Docker Compose diye Prometheus ar Grafana kibhabe chalabe?" Uttor: docker-compose.yml file-e duita service (prometheus ar grafana) likhe, docker-compose up -d command diye ekshathe chalano hoy. Duita container ekii network-e thakle, Grafana-e data source URL, container naam (jemon http://prometheus:9090) diye deya hoy.

## Chapter 15: Kubernetes-e Monitoring

### Keno Kubernetes-e monitoring alada rokom

Mone ache Kubernetes boi theke? Kubernetes-e Pod bar bar banano-mucha hoy, IP change hoy. Prometheus-ke ei changing obostha-r shathe manie nite hobe, shudhu ekta static server-er moto na.

Helm diye install kora (shongkhepe dharona)

Kubernetes-e Prometheus ar Grafana install korar shobcheye shohoj upay Helm (ekta Kubernetes package manager, mone ache Docker-er package manager-er moto?):

```
helm repo add prometheus-community
https://prometheus-community.github.io/helm-charts
helm install my-monitoring prometheus-community/kube-prometheus-stack
```

Ei ekta command diye, Prometheus, Grafana, Alertmanager — shob ekshathe, Kubernetes cluster-e install hoye jay.

### Kubernetes-e Pod gulo dekha

```
kubectl get pods
```

Ei command diye (mone ache Kubernetes boi theke?), monitoring-er shob Pod cholche kina dekha jay.

### Grafana-te dhoka, Kubernetes-e

```
kubectl port-forward svc/my-monitoring-grafana 3000:80
```

Ei command diye, Kubernetes-er bhitorer Grafana Service-ke, tomar nijer computer-er 3000 port-e "forward" kora hoy, jate browser-e dekha jay.

### Keno Kubernetes-e ei rokom stack eto common

Real production Kubernetes cluster-e, prottek company-i Prometheus + Grafana rakhe, karon Kubernetes-er Pod, Node, Deployment-er obostha (mone ache Kubernetes boi theke?) dekhar jonno eta industry standard.

### Ei chapter e mone rakhar kotha

Kubernetes-e Prometheus ar Grafana, Helm diye shohoj-e install kora hoy (kube-prometheus-stack). kubectl port-forward diye Grafana-e browser theke dhoka jay.

### Interview e ki jigges kore

"Kubernetes-e Prometheus/Grafana kibhabe install ar access korba?" Uttor: Helm chart (kube-prometheus-stack) babohar kore install kora hoy, ekta command-e shob (Prometheus, Grafana, Alertmanager) ready hoye jay. Grafana-e dhukte, kubectl port-forward diye Service-ke local computer-er port-e forward

kora hoy.

## Chapter 16: Shomossa hole ki korba

### Prometheus-e target "down" dekhale

Prometheus-er web interface-e, "Status" -> "Targets" e giye check koro, kon target "down" dekhacche. Check koro shei server/exporter cholche kina, ar port thik khola ache kina (mone ache Networking boi theke firewall?).

### Grafana-e "No data" dekhale

Data source thik jog kora ache kina check koro (Chapter 11). Query-ta thik lekha hoyeche kina (PromQL syntax) dekho. Shomoy range thik ache kina check koro (upore-r dashboard-e, kon shomoy-er data dekhacche).

### Node Exporter-er data ashche na

Node Exporter cholche kina check koro (ps aux | grep node_exporter, mone ache Bash boi theke pipe?). Prometheus-er prometheus.yml-e target thik URL:port deya ache kina check koro.

### Alert ashche na

Alertmanager cholche kina check koro. Alert rule-er expr shortoTa thik ache kina test koro, PromQL-e shorasori query chaliye.

### Ekta shohoj troubleshooting flow

Prothome Prometheus-er "Targets" page-e giye dekho shob "up" ache kina. Tarpor PromQL-e shorasori query chaliye dekho data ashche kina. Tarpor Grafana-e giye dekho data source thik jog ache kina. Sheshe dashboard-er query check koro.

### Ei chapter e mone rakhar kotha

Target "down" hole exporter/network check koro. Grafana-e "No data" hole data source ar query check koro. Ei order-e check korle, beshirbhag shomossa dhora pore — Prometheus targets, PromQL query, Grafana data source, dashboard query.

### Interview e ki jigges kore

"Grafana dashboard-e 'No Data' dekhale kibhabe debug korba?" Uttor: Prothome check korbo data source thik jog ache kina. Tarpor Prometheus-e shorasori shei query-ta PromQL diye chaliye dekhbo data ashche kina. Tarpor dashboard-er shomoy range ar query-r syntax check korbo.

## Chapter 17: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Docker Compose diye Prometheus, Grafana, ar Node Exporter chalabo, tarpor ekta dashboard banabo, jekhane CPU, Memory, Disk dekha jabe.

### Step 1 — Folder banao

```
mkdir monitoring-project
cd monitoring-project
```

### Step 2 — prometheus.yml likho

```
global:
scrape_interval: 15s
```

```
scrape_configs:
- job_name: "prometheus"
static_configs:
- targets: ["localhost:9090"]
```

- job_name: "node" static_configs: - targets: ["node_exporter:9100"]

### Step 3 — docker-compose.yml likho

version: "3.8" services: prometheus: image: prom/prometheus ports: - "9090:9090" volumes: - ./prometheus.yml:/etc/prometheus/prometheus.yml

```
node_exporter:
image: prom/node-exporter
ports:
- "9100:9100"
```

```
grafana:
image: grafana/grafana
ports:
- "3000:3000"
```

### Step 4 — Chalao

```
docker-compose up -d
```

### Step 5 — Prometheus check koro

http://localhost:9090/targets khule dekho, "prometheus" ar "node" duita target-i "up" ache kina.

### Step 6 — Grafana-te dhoko

http://localhost:3000 e giye, admin/admin diye login koro.

### Step 7 — Data source jog koro

"Connections" -> "Data sources" e giye Prometheus jog koro, URL http://prometheus:9090 diye (container naam, mone ache Chapter 14?).

### Step 8 — Dashboard banao

Notun dashboard-e, 3 ta panel jog koro:

CPU: rate(node_cpu_seconds_total{mode="idle"}[5m]) Memory: node_memory_MemAvailable_bytes Disk: node_filesystem_avail_bytes{mountpoint="/"}

### Step 9 — Dashboard save koro

Ekta naam diye ("Server Health Dashboard") save koro.

### Ki test korba

Dashboard-e shob 3 ta panel-e data ashche kina dekho. Kono ekta service bondho kore (docker-compose stop node_exporter), dekho Prometheus-e target "down" dekhay kina, ar Grafana dashboard-e o data ashaa bondho hoy kina.

### Ei project ke resume e kibhabe dekhabe

"Built a full monitoring stack using Prometheus, Grafana, and Node Exporter via Docker Compose, creating custom dashboards for CPU, memory, and disk utilization tracking." — erokom ekta line, GitHub-e docker-compose.yml-er link shoho — eta interview-e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta puro monitoring stack banao — Prometheus, Node Exporter, Grafana, Docker Compose diye, ar ekta dashboard banao CPU, Memory, Disk dekhar jonno. Ei ekta project-e shob important dhorona ekshathe practice hobe.

## Chapter 18: Interview er proshno

### Shobcheye common proshno gulo

"Prometheus ki?" — Ekta open-source monitoring tool, jeta metric collect kore, time-series hishebe rakhe.

"Grafana ki?" — Ekta tool jeta Prometheus (ba onno source)-er data niye shundor, visual dashboard banay.

`"Prometheus ar Grafana-r pethok ki?"` — Prometheus data collect kore ar rakhe, Grafana shei data shundor kore dekhay.

"Exporter ki?" — Ekta chhoto program je ekta system (Linux, MySQL, ityadi)-er tottho, Prometheus-er bujhar moto format-e dey. Node Exporter shobcheye common.

"PromQL ki?" — Prometheus-ke proshno korar bhasha, jemon up, rate(), ityadi.

"Alertmanager ki?" — Prometheus-er shathe kaj kore, kono shorto true hole (jemon disk 90%-er beshi), automatic message pathay.

"Default port gulo ki ki?" — Prometheus 9090, Grafana 3000, Node Exporter 9100.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "Alertmanager babohar kori, jate shomossa hole, dashboard baar-baar check na kore-o, ami shathe shathe jante pari" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — Prometheus vs Grafana, Exporter, PromQL, Alertmanager, default port. Shudhu uttor na, "keno" o bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon Monitoring-er (Prometheus ar Grafana) shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

Prometheus install ar configure korte paro. PromQL diye proshno korte paro. Exporter babohar kore, onno system-er tottho ante paro. Alertmanager diye automatic alert pathate paro. Grafana install kore, dashboard ar panel banate paro. Docker ar Kubernetes-e puro monitoring stack chalate paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, Terraform, ar Monitoring — shob shikhe felecho. Ei gulo mile ekta shompurno DevOps engineer-er toolkit, junior/entry-level role-er jonno onek shokto ekta bhitti. Ekhon shomoy ei shob knowledge-ke real project-e (mone ache prottek boi-er sheshe-r project?) hate-kolome practice kore, resume-e tule dhora, ar interview-er jonno prostuti neya.

### Shobcheye boro kotha

Chapter 17-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
