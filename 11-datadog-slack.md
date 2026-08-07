# DataDog & Slack for DevOps

## Shurur Kotha

Ami 10+ bochor US e DevOps kaj korchi. Ei boi o ami lekhchi ekdom shohoj bhashay, jeno ekbar porlei bujhte paro.

Tumi age Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, Terraform, Monitoring, ar AWS shikhecho. Ekhon amra shikhbo duita chhoto kintu real kaj-e khub-i common jinish — DataDog (ekta commercial monitoring tool, mone ache Monitoring boi theke Prometheus/Grafana?) ar Slack (team-er kotha bolar tool, jeta diye alert pathano hoy).

### Keno ei duita ekshathe

Real DevOps kaj-e, ei duita ekshathe khub babohar hoy — DataDog server/application-er shomossa dhore, ar Slack-e shathe shathe message pathiye, team-ke jananoy. Ei jonno ei chhoto boi-tay duita-i ekshathe rakha hoyeche.

### Ei boi kibhabe pora uchit

Protita chapter choto. Ekta jinish e kaj kore, tarpor porerta te jai. Prottek chapter-er shesh-e ekta choto summary thakbe, ar ekta interview proshno thakbe.

Onurodh — protita command nijer computer-e nijer hate type koro. Shudhu pore gele mathay thakbe na.

Cholo shuru kori.

## Chapter 1: DataDog jinish ta ki

### Mone ache Monitoring boi theke Prometheus/Grafana?

Amra shikhechilam, Prometheus data collect kore, Grafana shundor kore dekhay. DataDog holo ekta commercial (taka diye kena) tool, jeta Prometheus + Grafana-r kaj-ta, ar aro onek beshi jinish, ekshathe, ekta package-e dey.

### Ekta shohoj golpo

Bhabo, Prometheus + Grafana banano-r moto holo, tumi nijer gaari-r part kine, nijei jure ekta dashboard banale — kaj hoy, kintu nijei banate hoy, nijei rokhonabekkhon korte hoy. DataDog holo — showroom theke, ekdom ready dashboard-shoho gaari kena — beshi taka, kintu shob-i ready, kono jhamela nai.

### DataDog ki ki dey

Metric — mone ache Monitoring boi theke? CPU, memory, ityadi track kore. Log — mone ache Bash boi theke log file? Application-er log ekta jaygay joma kore. APM (Application Performance Monitoring) — application-er bhitore, kon function koto shomoy nichhe, seta bistarito dekhay. Alert — shomossa hole automatic message pathay.

Keno company-ra DataDog-er jonno taka dey, Prometheus+Grafana free thakteo

Shetup shohoj — Prometheus+Grafana nijeke shetup-manage korte hoy, DataDog-e ekta "Agent" install korlei shuru hoye jay. Shob ekshathe — Metric, Log, APM — alada alada tool na, ekta jaygay-i shob. Support — DataDog company-r nijer team ache, shomossa hole shahajjo kore, open-source tool-e eta nai.

### Kokhon DataDog, kokhon Prometheus/Grafana

Choto team, kharoch kom rakhte cha, ba nijer control-e rakhte cha — Prometheus/Grafana. Boro company, taka ache, druto shetup cha, shob ekshathe cha — DataDog.

### Ei chapter e mone rakhar kotha

DataDog ekta commercial monitoring tool, jeta Metric, Log, APM, Alert — shob ekshathe dey, ekta shohoj shetup-e. Prometheus/Grafana free kintu nijeke shetup-manage korte hoy, DataDog taka lage kintu shetup shohoj ar shob ekshathe.

### Interview e ki jigges kore

"DataDog ar Prometheus/Grafana-r modhye pethok ki?" Uttor: Prometheus/Grafana open-source, free, kintu nijeke install-configure-manage korte hoy. DataDog ekta commercial (paid) SaaS tool, jekhane Metric, Log, APM shob ekshathe, ekta shohoj Agent install-e shuru hoye jay, ar company-r nijer support team-o thake.

## Chapter 2: DataDog account ar Agent shetup kora

### DataDog account banano

app.datadoghq.com e giye, "Sign Up" e click koro. DataDog-o ekta free trial dey, notun shikhoker jonno bhalo.

### DataDog Agent ki

Agent holo ekta chhoto software, jeta tomar server-e install thake, ar server-er tottho (CPU, memory, ityadi) DataDog-e pathay. Mone ache Monitoring boi theke Node Exporter? Agent-o ekta similar kaj kore.

Agent install kora (Linux-e)

DataDog-e login kore, "Integrations" -> "Agent" e giye, tomar OS bebe koro. DataDog nijei ekta command dibe, jemon:

```
DD_API_KEY=<tomar-api-key> DD_SITE="datadoghq.com" bash -c "$(curl -Lhttps://install.datadoghq.com/scripts/install_script_agent7.sh)"
```

Ei command chalale, Agent automatic install hoye jabe, tomar API Key-r shathe jog kore.

### API Key ki

API Key holo ekta unique code, jeta DataDog-ke bole, ei data ta kar account-e jabe. Eta password-er moto shabdhane rakha uchit (mone ache CI/CD boi theke Secrets?).

### Agent chalu ache kina check kora

```
sudo datadog-agent status
```

Ei command diye, Agent thik moto data pathacche kina check kora jay.

### DataDog dashboard-e prothom check

app.datadoghq.com-e login kore, "Infrastructure" e giye, tomar server-ta dekha jachche kina check koro.

### Ei chapter e mone rakhar kotha

DataDog-e account banie, "Agent" install korte hoy server-e, ekta API Key diye. datadog-agent status diye Agent thik cholche kina check kora jay. Agent install howar por, DataDog-er "Infrastructure" page-e server dekha jay.

### Interview e ki jigges kore

"DataDog Agent ki, ar keno lage?" Uttor: DataDog Agent holo ekta chhoto software, jeta server-e install kore, server/application-er metric, log, ityadi tottho collect kore DataDog-e pathay. Eta chara, DataDog kono data-i pete parbena tomar server theke.

## Chapter 3: DataDog-e Metric dekha

### Mone ache Monitoring boi theke Metric?

Metric holo ekta shongkha, ekta obostha bujhanor jonno (CPU usage, memory, ityadi). DataDog-e Agent install hole, ei metric gulo automatic ashte shuru kore.

### DataDog-e Metric dekha

"Metrics" -> "Explorer" e giye, ekta metric bebe koro, jemon system.cpu.user. Eta graph hishebe dekhabe, gato koyek ghonta-r trend shoho.

### Ekta shohoj query — DataDog-er nijer query language

avg:system.cpu.user{*}

Ei query bole, "shob (*) server-er, average CPU usage dekhao".

### Filter kora, nirdishto server-er data

avg:system.cpu.user{host:my-server-01}

Ei {host:my-server-01} mane, shudhu "my-server-01" naam-er server-er data dekhao.

Tag — DataDog-e o data gochano rakha (mone ache Terraform boi theke tags?)

DataDog-e, protita server/metric-ke "tag" deya jay, jemon env:production ba team:backend. Ei tag diye, filter kora khub shohoj hoy:

avg:system.cpu.user{env:production}

### Time range bodlano

Dashboard-er upor-dan-pashe, time range bebe kora jay (jemon "gato 1 ghonta", "gato 1 din"), jate purono trend dekha jay.

### Ei chapter e mone rakhar kotha

DataDog-e "Metrics Explorer" e giye, ekta metric (jemon system.cpu.user) dekha jay, graph hishebe. Query-te {host:naam} ba {env:production} diye filter kora jay. Tag diye data gochano rakha hoy.

### Interview e ki jigges kore

"DataDog-e tag keno babohar kora hoy?" Uttor: Tag (jemon env:production, team:backend) diye, metric ba server-ke gochano rakha hoy, jate query korar shomoy shohoj-e filter kora jay — jemon shudhu production server-er data dekhte cha, staging-er na.

## Chapter 4: DataDog Dashboard banano

### Mone ache Monitoring boi theke Grafana Dashboard?

DataDog-e-o Dashboard, thik Grafana-r moto kaj kore — koyekta graph/widget ekshathe, ekta page-e.

### Notun Dashboard banano

"Dashboards" e giye, "New Dashboard" e click koro.

### Widget jog kora

"Add Widget" e click koro. Widget-er dhoron bebe koro (Timeseries, Query Value, Top List, ityadi). Metric query dao, jemon avg:system.cpu.user{*}.

### Ekta shohoj real example — server health dashboard

Widget 1 — CPU usage (avg:system.cpu.user{*}) Widget 2 — Memory usage (avg:system.mem.used{*}) Widget 3 — Disk usage (avg:system.disk.in_use{*})

### Dashboard save kora

Upore "Save" button-e click koro, ekta naam diye.

### Ekta guruttopurno feature — Dashboard Template Variable

Dhoro tomar 10 ta server ache, ar tumi cha ekta i dashboard, kintu dropdown diye server bodlano jak. "Template Variables" babohar kore, dashboard-e ekta dropdown jog kora jay, jate ekii dashboard, notun kore na banie, protita server-er jonno babohar kora jay.

### Ei chapter e mone rakhar kotha

DataDog Dashboard-e, koyekta Widget ekshathe shajano thake, protita widget-e ekta metric query diye graph dekhano hoy. Template Variable diye, ekta dashboard-i, dropdown diye onek server-er jonno babohar kora jay.

### Interview e ki jigges kore

"DataDog-e Template Variable ki, ar keno kajer?" Uttor: Template Variable diye, ekta dashboard-e ekta dropdown jog kora hoy (jemon server-er naam bebe korar jonno), jate ekta-i dashboard, notun kore na banie, onek server/environment-er jonno reuse kora jay.

## Chapter 5: DataDog-e Log dekha

### Mone ache Bash boi theke Log file?

Amra shikhechilam, application-er log file-e (jemon app.log) important tottho likha thake — error, warning, ityadi. DataDog-e, ei log file-gulo, ekta central jaygay pathano jay, ar shohoj-e khoja jay.

### Log-ke DataDog-e pathano

Agent-er configuration file-e (shadharonoto /etc/datadog-agent/datadog.yaml), logs_enabled: true likhte hoy, ar kon log file dekhte hobe, seta bole dite hoy.

### Ekta shohoj log configuration

/etc/datadog-agent/conf.d/myapp.d/conf.yaml file-e:

```
logs:
- type: file
path: /var/log/myapp/app.log
service: myapp
source: python
```

### Log dekha, DataDog-e

"Logs" -> "Explorer" e giye, shob log ekshathe, shomoy onujayi shajano dekha jay, mone ache Linux boi theke tail -f?

Log-e khoja (Search)

service:myapp status:error

Ei query bole, "myapp" service-r, "error" status-er log gulo dekhao.

Keno DataDog-e log dekha, shudhu server-e giye cat/grep korar (mone ache?) cheye bhalo

Onek server-er log, ekta jaygay-i dekha jay, alada alada server-e SSH kore dekhte hoyna. Search khub druto, ar shundor kore filter kora jay. Log-ke Metric-er shathe milie (correlate) dekha jay — jemon CPU beshi thakar shomoy, ki error ashchilo.

### Ei chapter e mone rakhar kotha

DataDog Agent-ke bole dite hoy kon log file dekhte hobe, tarpor "Logs Explorer"-e, shob server-er log ekshathe, filter kore dekha jay. service:naam status:error-er moto query diye khoja shohoj hoy.

### Interview e ki jigges kore

"DataDog-e centralized logging-er shubidha ki?" Uttor: Onek server-er log, ekta jaygay-i, search-jogyo bhabe dekha jay, alada alada server-e SSH kore log dekhar dorkar hoyna. Eta troubleshooting druto kore, ar log-ke metric-er shathe milie dekha jay, ki obostha-y ki error hocchilo.

## Chapter 6: DataDog Monitor — automatic shabdhan kora

Mone ache Monitoring boi theke CloudWatch Alarm/Alertmanager?

Monitor holo DataDog-er version-i, jeta kono shorto true hole, automatic message pathay.

### Notun Monitor banano

"Monitors" -> "New Monitor" e giye, "Metric" bebe koro.

### Ekta shohoj Monitor example

Metric bebe koro: avg:system.disk.in_use{*} Shorto: is above 90 for 5 minutes Notification: pathabe email ba porer chapter-e dekhbo, Slack-e

### Ekta bhalo practice — "for X minutes"

Mone ache Monitoring boi theke Alertmanager-e for: 5m? DataDog-eo, ekbar-e alert na pathiye, "5 minute dhore" true thakle-i alert pathanor shorto rakha bhalo, jate mithhya alarm kom hoy.

### Alert message-e detail deya

Monitor-er "Message" section-e, likha jay, ki hocche, keno guruttopurno, ke ke dekhbe (mention deya):

Disk usage {{value}}% e pouchheche, dekho please. @slack-devops-alerts

Ei @slack-devops-alerts ki mane — porer chapter-e dekhbo, kibhabe DataDog-theke shorasori Slack channel-e message pathano jay.

### Monitor-er obostha

Monitor gulo "OK" (shob thik), "Alert" (shomossa), ba "No Data" (data ashchhena) obosthay thakte pare.

### Ei chapter e mone rakhar kotha

Monitor DataDog-e, kono shorto (jemon disk 90%-er beshi) true hole, automatic alert pathay. "for X minutes" rakha bhalo, mithhya alarm bachate. Message-e @mention diye, Slack-e-o pathano jay.

### Interview e ki jigges kore

"DataDog Monitor ki, ar kibhabe kaj kore?" Uttor: Monitor ekta shorto (jemon CPU/disk usage nirdishto shima paar korle) define kore, ar shei shorto true hole automatic notification (email, Slack) pathay. Eta proactive-bhabe shomossa dhorte shahajjo kore, dashboard baar-baar check na kore-o.

## Chapter 7: DataDog APM — application-er bhitorer detail dekha

### APM ki

APM (Application Performance Monitoring) diye, tumi dekhte paro tomar application-er bhitore, kon function/API call koto shomoy nichhe. Mone ache CI/CD boi theke pipeline-er dhap?

### Ekta shohoj golpo

Bhabo tomar website slow cholche. CPU/memory to normal dekhachche (mone ache Chapter 3?). Kintu ashol shomossa hoyto database query-te, jeta 5 shekend nicche. APM na thakle, eta khuje ber kora onek kothin, karon shudhu "slow" bola jachche, keno seta jana jachchena.

APM install kora (Python-e, mone ache Python boi theke?)

```
pip install ddtrace
```

ddtrace-run python app.py

Ei ddtrace-run, tomar Python application-ke chalanor shomoy, automatic-i track kore, kon function koto shomoy nichhe.

### APM-e Trace dekha

"APM" -> "Traces" e giye, ekta request-er puro "jarnee" dekha jay — kon function, kon database call, koto shomoy nilo, ekta ekta kore.

### Ekta shohoj example

Ekta website request ashlo -> API function chalu holo (10ms) -> Database query cholo (2000ms) -> Response gelo (5ms)

Ei rokom breakdown dekhe, tumi shathe shathe bujhbe, database query-i shomossa, oi jaygay optimize korte hobe.

### Ei chapter e mone rakhar kotha

APM diye, application-er bhitore, kon part koto shomoy nichhe, seta bistarito dekha jay. ddtrace-run diye, Python application-e APM install kora jay. "Traces" e giye, ekta request-er puro breakdown dekha jay.

### Interview e ki jigges kore

"APM ki, ar keno guruttopurno?" Uttor: APM (Application Performance Monitoring) diye, ekta application-er bhitore, kon function/database call koto shomoy nichhe, seta bistarito dekha jay. Eta application slow howar ashol karon (jemon database query, na code logic) khuje ber korte shahajjo kore, shudhu "slow" bola-r cheye onek detailed.

## Chapter 8: Slack jinish ta ki, DevOps-er jonno

### Slack ki

Slack holo ekta team communication tool, thik WhatsApp/Messenger-er moto, kintu kaj-er jonno banano. Team-e alada "channel" thake (jemon #devops-alerts, #general), jekhane message pathano jay.

### DevOps-e Slack keno lage

DevOps-e, Slack shudhu manush-manush kotha bolar jonno na, "bot"/automation-o Slack-e message pathay. Jemon CI/CD pipeline fail hole, ekta message ashe #devops-alerts-e. Mone ache Chapter 6-e DataDog Monitor? Sheta-o Slack-e message pathabe.

### Ekta shohoj golpo

Bhabo, tomar prottek automation tool (DataDog, CI/CD, Bash script) ke, ekta "employee"-r moto bhabo, jara shomossa hole, shathe shathe #devops-alerts channel-e giye bole "shabdhan!".

### Channel banano

Slack app-e, "+" -> "Create channel" e giye, naam dao, jemon devops-alerts.

### Keno ekta alada channel

Shob alert, general channel-e ashle, important normal kotha-r modhye hariye jete pare. Alada channel-e alert rakhle, team-er ke shudhu alert dekhte cha, shei channel-i dekhbe.

### Ei chapter e mone rakhar kotha

Slack team communication-er tool, DevOps-e eta automation tool (DataDog, CI/CD)-er alert pathanor jonno-o babohar hoy. Alada channel (jemon #devops-alerts) banano bhalo, jate alert-er kotha alada thake.

### Interview e ki jigges kore

"DevOps-e Slack-er ki bhumika?" Uttor: Slack team communication-er jonno babohar hoy, kintu DevOps-e eta khub important automation-er alert channel hishebe-o — CI/CD pipeline fail, monitoring alert (DataDog/CloudWatch) — shob automatic Slack-e message akare ashe, jate team shathe shathe jante pare, email check na kore-o.

## Chapter 9: Slack Webhook — automatic message pathano

### Webhook ki

Webhook holo ekta URL, jekhane message pathale, seta shorasori ekta Slack channel-e chole jay. Mone ache Networking boi theke URL? Webhook eki rokom, kintu ekta specific kaj-er jonno — message pathanor jonno.

### Slack Webhook banano

Slack app-e (api.slack.com/apps), "Create New App" e click koro. "Incoming Webhooks" feature-ta "on" koro. Channel bebe koro, jekhane message jabe (jemon devops-alerts). Slack ekta URL debe, jemon:

```
https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN
```

Ei URL-ta khub shabdhane rakhba, keu peye gele, tomar channel-e jekono message pathate parbe.

curl diye message pathano (mone ache Networking boi theke curl?)

```
curl -X POST -H 'Content-type: application/json' --data '{"text":"Hello from
DevOps automation!"}'
https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN
```

Ei command chalale, Slack-er devops-alerts channel-e "Hello from DevOps automation!" message ashbe.

Python diye message pathano (mone ache Python boi theke requests?)

import requests

```
webhook_url = "https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN"
message = {"text": "Server disk usage 90% e pouchheche!"}
```

requests.post(webhook_url, json=message)

Bash diye message pathano (mone ache Bash boi theke?)

```
#!/bin/bash
```

```
webhook_url="https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN"
```

```
curl -X POST -H 'Content-type: application/json' --data '{"text":"Disk usagekhub beshi!"}' "$webhook_url"
```

Webhook URL-ke code-e shorasori na likhe (mone ache CI/CD boi theke Secrets?)

Webhook URL-ta ekta secret, tai code-e shorasori na likhe, Environment Variable ba GitHub Secrets-e rakha uchit.

### Ei chapter e mone rakhar kotha

Slack Webhook ekta URL, jekhane message (JSON format-e, {"text": "..."}) POST korle, Slack channel-e message chole jay. curl, Python, ba Bash — jekono jayga theke webhook babohar kora jay. Webhook URL-ke secret hishebe rakha uchit, code-e shorasori na likhe.

### Interview e ki jigges kore

"Slack Webhook ki, ar kibhabe babohar kora hoy?" Uttor: Webhook ekta unique URL, jekhane JSON format-e ({"text": "message"}) data POST korle, shei message shorasori ekta Slack channel-e chole jay. Eta script, CI/CD pipeline,

ba monitoring tool theke automatic notification pathanor shobcheye shohoj upay.

## Chapter 10: DataDog-ke Slack-er shathe jog kora

### Console diye — DataDog-e Slack Integration on kora

DataDog-e, "Integrations" e giye, "Slack" khuje, "Install" e click koro. Slack workspace-er shathe connect korte bola hobe, "Allow" koro.

### Monitor-e Slack channel jog kora

Mone ache Chapter 6 theke Monitor? Monitor banar shomoy, "Notify" section-e, likho:

@slack-devops-alerts

Ei @slack-devops-alerts, DataDog-ke bole, alert hole, oi Slack channel-e message pathao.

### Ekta shohoj real example

Monitor: Disk usage > 90% for 5 minutes Message: "Shabdhan! {{host.name}} server-er disk {{value}}% bhore geche. @slack-devops-alerts"

`Ei {{host.name}} ar {{value}}` — DataDog-er nijer template variable, jeta automatic thik server-er naam ar mul boshie dey.

Keno DataDog-Slack Integration, shorasori Webhook-er cheye shohoj

DataDog-e, Slack Integration-ta already "built-in", tai alada kore Webhook URL manage korte hoyna, DataDog-i shob shamlay. Kintu bhitor-e, DataDog-o ashole Slack-er API/webhook babohar kore-i eta kore, just tomar jonno shohoj kore diyeche.

### Ei chapter e mone rakhar kotha

DataDog-e "Slack Integration" on kore, Slack workspace-r shathe connect kora hoy. Monitor-er "Notify" section-e @channel-naam likhle, automatic shei channel-e alert jay. Eta shorasori Webhook manage korar cheye shohoj.

### Interview e ki jigges kore

"DataDog Monitor-theke Slack-e kibhabe alert pathabe?" Uttor: DataDog-e Slack Integration install-connect kore, Monitor banar shomoy "Notify" message-e @slack-channel-naam likhe deya hoy, jate shei Monitor trigger hole, automatic shei Slack channel-e message chole jay.

## Chapter 11: CI/CD-theke Slack-e message pathano

### Mone ache CI/CD boi theke GitHub Actions?

Amra shikhechilam, GitHub Actions-e workflow banano jay, jeta test-build-deploy kore. Ekhon dekhbo, ei workflow-r result (pass/fail), Slack-e kibhabe pathano jay.

### Ekta shohoj workflow example

.github/workflows/notify.yml:

name: Test and Notify on: [push] jobs: test: runs-on: ubuntu-latest steps: - uses: actions/checkout@v4 - name: Run tests run: pytest - name: Notify Slack on failure if: failure() run: | curl -X POST -H 'Content-type: application/json' --data '{"text":"CI/CD Pipeline fail hoyeche! Repository: ${{ github.repository }}"}' ${{ secrets.SLACK_WEBHOOK_URL }}

### Protita ongsho ki mane

`if: failure()` — mone ache CI/CD boi theke needs:? Ei condition bole, "shudhu jodi ager step fail kore, tahole ei step chalao".

`${{ secrets.SLACK_WEBHOOK_URL }}` — mone ache CI/CD boi theke GitHub Secrets? Webhook URL-ta secret hishebe rakha ache, code-e shorasori likha nai.

### Shofol hole-o message pathano

- name: Notify Slack on success if: success() run: | curl -X POST -H 'Content-type: application/json' --data '{"text":"Deployment shofol hoyeche!"}' ${{ secrets.SLACK_WEBHOOK_URL }}

### Keno eta khub kajer

Team-ke ar CI/CD dashboard baar-baar check korte hoyna, Slack-e-i pass/fail obostha dekhe felte pare. Deployment shofol/bifol hole shathe shathe jana jay, shob-i automatic.

### Ei chapter e mone rakhar kotha

GitHub Actions workflow-e, if: failure() ba if: success() diye, condition onujayi Slack-e message pathano jay, curl diye webhook URL-e. Webhook URL, GitHub Secrets-e rakha hoy, shorasori code-e na likhe.

### Interview e ki jigges kore

"CI/CD pipeline fail korle, team-ke kibhabe automatically notify korba?" Uttor: Workflow-e ekta step jog kore, if: failure() condition diye, jeta curl command diye Slack Webhook URL-e POST kore, ekta message pathay. Webhook URL GitHub Secrets-e rakha hoy, security-r jonno.

## Chapter 12: Bash script-theke Slack-e message pathano

### Mone ache Bash boi theke script?

Amra shikhechilam, Bash script diye server check kora jay (disk, CPU, ityadi). Ekhon dekhbo, shei script-theke shorasori Slack-e message pathano.

### Ekta function banano, Slack-e message pathanor jonno

```
#!/bin/bash
```

```
webhook_url="https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN"
```

```
send_slack_message() {
local message="$1"
curl -X POST -H 'Content-type: application/json' --data
"{\"text\":\"$message\"}" "$webhook_url"
}
```

send_slack_message "Test message from Bash script"

Mone ache Bash boi theke function ar $1? Ei script-e, send_slack_message ekta function, jeta $1 (prothom argument) niye, Slack-e message pathay.

Ekta real DevOps example — disk check kore, beshi hole Slack-e janano

```
#!/bin/bash
```

```
webhook_url="https://hooks.slack.com/services/YOUR_WORKSPACE_ID/YOUR_BOT_ID/YOUR_WEBHOOK_TOKEN"
```

```
send_slack_message() {
local message="$1"
curl -X POST -H 'Content-type: application/json' --data
"{\"text\":\"$message\"}" "$webhook_url"
}
```

```
usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
```

```
if [ $usage -gt 80 ]; then
send_slack_message "Shabdhan! Server $(hostname)-er disk $usage% bhore geche"
fi
```

Mone ache Bash boi theke $(hostname)? Eta server-er naam ber kore ane.

cron-er shathe jog kora (mone ache Bash boi theke cron?)

```
crontab -e-e likho:
```

0 * * * * /home/user/disk_check_slack.sh

Ei rokom setup korle, protighonta, disk check hobe, ar shomossa hole automatic Slack-e message ashbe, kono manush er kaj chara.

### Ei chapter e mone rakhar kotha

Bash script-e, curl diye, Slack Webhook URL-e message POST kora jay. Ekta function banie (send_slack_message), script-er jekono jaygay theke message pathano shohoj hoy. cron-er shathe jog kore, ei check ta automatic, niyomito cholte thake.

### Interview e ki jigges kore

"Bash script-theke Slack-e message kibhabe pathabe?" Uttor: curl -X POST diye, Slack Webhook URL-e, JSON format-e ({"text": "message"}) data pathano hoy. Eta ekta function-e rekhe (jemon send_slack_message), script-er jekono jaygay theke shohoj-e call kora jay, ar cron-er shathe jog kore automatic-o kora jay.

## Chapter 13: Ekta full alert flow — shob mile

### Ekta real-world scenario bujhi

Dhoro tomar company-r ekta production server ache. Amra ekhon dekhbo, kibhabe ei boi-er shob jinish, ekta puro flow-e mile kaj kore.

### Step-by-step, ki ghote

DataDog Agent server-e install kora ache (mone ache Chapter 2?), jeta continuously CPU, memory, disk-er metric pathacche. DataDog-e ekta Monitor banano ache (mone ache Chapter 6?), jeta bole "disk 90%-er beshi hole, alert koro". DataDog-Slack Integration already on kora ache (mone ache Chapter 10?). Server-er disk hotath 92%-e chole jay. DataDog-r Monitor eta dhore fele, "Alert" obosthay chole jay. DataDog automatic, "@slack-devops-alerts"-e message pathay. Team-er engineer, Slack-e message dekhe, shathe shathe server-e SSH kore, DataDog-r Logs Explorer-e giye (mone ache Chapter 5?) dekhe, ki karone disk bhorlo (hoyto boro log file jome geche). Engineer, purono log muche, disk khali kore, obostha thik kore. DataDog Monitor, ekhon dekhe disk-er obostha thik, ar automatic "OK" obosthay fire ashe.

### Ekta arek dhoron-er flow — CI/CD-theke Slack

Developer code push kore GitHub-e (mone ache Git boi theke?). GitHub Actions workflow shuru hoy, test chalay (mone ache CI/CD boi theke?). Test fail hole, if: failure() condition (mone ache Chapter 11?), Slack-e message pathay. Developer, Slack-e dekhe test fail hoyeche, code-e giye bug thik kore, abar push kore. Ei bar test pass kore, "Deployment shofol" message ashe Slack-e.

### Keno ei puro flow-ta bujha guruttopurno

Real DevOps job-e, tumi ei duita flow-i protidin dekhba. Interview-e, jodi tumi shudhu "DataDog Monitor ki" na bole, puro ei flow-ta bujhe bolte paro, eta tomake alada kore dekhabe.

### Ei chapter e mone rakhar kotha

`DataDog-Slack flow` — Agent metric pathay, Monitor shorto check kore, Slack-e alert pathay, engineer dekhe-thik kore. CI/CD-Slack flow — pipeline fail/pass hole, workflow-theke shorasori Slack-e message pathano hoy. Ei duita flow, real production kaj-er ekdom day-to-day chitro.

### Interview e ki jigges kore

"Ekta production server-e disk usage beshi hole, tomar company-te ki ghote, shuru theke shesh porjonto bolo." Uttor: DataDog Agent (ba CloudWatch/Prometheus) niyomito metric pathay. Ekta Monitor/Alarm, threshold (jemon 90%) paar hole trigger hoy. Alert Slack-er ekta channel-e chole jay, @mention shoho. On-call engineer, Slack-e dekhe, server-e giye, log/metric dekhe root cause khoje ber kore, thik kore. Obostha thik hole, Monitor nijei "OK"-te fire ashe.

## Chapter 14: Shomossa hole ki korba

### DataDog Agent data pathacche na

sudo datadog-agent status diye check koro, Agent chalu ache kina. API Key thik lekha hoyeche kina check koro. Firewall/Security Group-e (mone ache Networking/AWS boi theke?), DataDog-e data jete deoya hocche kina check koro.

### DataDog-e "No Data" dekhale

Metric-er naam thik lekha hoyeche kina check koro. Time range thik ache kina check koro (mone ache Chapter 3?).

### Slack-e message ashchhena

Webhook URL thik ache kina check koro, copy-paste korar shomoy bhul hoyeche kina. curl command-e syntax error ache kina check koro (JSON format thik ache kina). Slack App-er "Incoming Webhooks" feature on ache kina check koro.

### Monitor bar bar mithhya alert dicche

Threshold (jemon 80% ba 90%) thik shet kora ache kina dekho. "for X minutes" (mone ache Chapter 6?) rakha ache kina check koro, jate shudhu ekbar spike hoyei alert na jay.

### Ei chapter e mone rakhar kotha

Agent-er shomossa hole datadog-agent status ar API Key check koro. Slack-e message na ashle, Webhook URL ar curl syntax check koro. Bar bar mithhya alert

hole, threshold ar "for X minutes" shetting dekho.

### Interview e ki jigges kore

"DataDog Monitor bar bar mithhya (false) alert dicche, ki korba?" Uttor: Prothome threshold thik shet kora ache kina check korbo — hoyto shima onek nichu shet kora. Tarpor "for X minutes" (evaluation window) shet kora ache kina dekhbo, jate ekbar-matro spike-e alert na jay, kichukhon dhore true thakle-i jay.

## Chapter 15: Ekta project — shob mile

Ei project ta korle, tumi ei boi-er shob shekha jinish ekshathe practice korba.

### Project er lokkho

Ekta Bash script banabo, jeta server-er disk usage check kore, ar 80%-er beshi hole, Slack-e alert pathay. Tarpor DataDog-eo similar Monitor banabo, comparison-er jonno.

### Step 1 — Slack Webhook banao

api.slack.com/apps e giye, notun app banao, "Incoming Webhooks" on koro, ekta channel bebe koro (jemon test-alerts), URL copy koro.

### Step 2 — Bash script likho

```
nano disk_alert.sh
```

```
#!/bin/bash
```

```
webhook_url="TOMAR-WEBHOOK-URL-EKHANE"
```

```
send_slack_message() {
local message="$1"
curl -X POST -H 'Content-type: application/json' --data
"{\"text\":\"$message\"}" "$webhook_url"
}
```

```
usage=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
```

```
if [ $usage -gt 80 ]; then
send_slack_message "Shabdhan! Server $(hostname)-er disk usage $usage%!"
else
echo "Disk usage $usage%, thik ache"
fi
```

### Step 3 — Onumoti dao ar test koro

```
chmod +x disk_alert.sh
./disk_alert.sh
```

### Step 4 — Slack channel check koro

Jodi tomar disk usage 80%-er beshi thake, Slack-e message ashbe. Na thakle, test korte, script-e temporarily -gt 80-ke -gt 1 kore niye, test kore abar thik kore dio.

Step 5 — cron-e jog koro (mone ache Bash boi theke?)

```
crontab -e
```

0 * * * * /home/username/disk_alert.sh

Step 6 (Optional, jodi DataDog account thake) — DataDog-e-o Monitor banao

DataDog-e Agent install koro (mone ache Chapter 2?), tarpor "New Monitor" e giye, disk usage-er upor, 80%-er beshi hole, Slack-e alert pathanor Monitor banao (mone ache Chapter 6, 10?).

### Ki shikhle ei project theke

Bash script-theke, shorasori Slack-e message pathano kibhabe hoy. cron diye, eta automatic, niyomito chalano kibhabe hoy. Jodi DataDog-o kore thako, dekhba DataDog-e eki kaj, GUI diye, aro shohoj-e hoy — kintu bhitorer dhorona (Metric check kora, threshold, alert pathano) eki.

### Ei project ke resume e kibhabe dekhabe

"Built an automated disk monitoring script using Bash and cron, integrated with Slack via webhooks for real-time alerting on threshold breaches." — erokom ekta line, GitHub-e script-er link shoho — eta interview-e onek bhalo impression debe.

### Ei chapter e mone rakhar kotha

Nijer hate ekta Bash script banao, jeta disk check kore, Slack-e alert pathay, cron diye automatic chalano. Ei ekta project-e shob important dhorona ekshathe practice hobe.

## Chapter 16: Interview er proshno

### Shobcheye common proshno gulo

"DataDog ki?" — Ekta commercial monitoring tool, Metric, Log, APM, Alert shob ekshathe dey.

"DataDog Agent ki?" — Server-e install kora chhoto software, jeta tottho DataDog-e pathay.

`"DataDog-e Monitor ki?"` — Ekta shorto (jemon disk 90%-er beshi) true hole, automatic alert pathay.

"APM ki?" — Application-er bhitore, kon function koto shomoy nichhe, seta bistarito dekhay.

"Slack Webhook ki?" — Ekta URL, jekhane message pathale, seta Slack channel-e chole jay.

`"CI/CD-theke Slack-e alert kibhabe pathabe?"` — Workflow-e if: failure()/if: success() diye, curl diye Webhook URL-e message pathano hoy.

### Ekta shohoj tips

Shudhu chhoto uttor na diye, ekta "keno" jog koro. Jemon "Alert-e Slack babohar kori, jate team member-ra email check na kore-o, real-time-e shomossa jante pare, ar shathe shathe react korte pare" — ei rokom bolle bujha jabe tumi ashole bujhecho.

### Ekta boro tips — full flow bolo

Mone ache Chapter 13-r full flow? Interview-e, jodi shudhu "Monitor ki" na bole, puro flow-ta (Agent -> Monitor -> Slack -> Engineer -> Fix) bolte paro, eta tomake alada kore dekhabe.

### Ei chapter e mone rakhar kotha

Interview-e proshno gulo shohoj — DataDog vs Prometheus/Grafana, Agent, Monitor, APM, Slack Webhook. Shudhu uttor na, "keno" o bolo, ar full alert flow bujhe bolo.

## Shesh Kotha

Obhinondon. Tumi ekhon DataDog ar Slack-er shob shohoj kotha shikhe felecho.

### Tumi ekhon ki ki paro

DataDog Agent install ar configure korte paro. DataDog-e Metric, Log, Dashboard dekhte paro. DataDog Monitor diye automatic alert banate paro. APM diye application-er bhitorer detail dekhte paro. Slack Webhook diye, jekono jayga (Bash, CI/CD, DataDog) theke, automatic message pathate paro.

### Erpor ki

Ekhon tumi Linux, Networking, Python, Docker, Git, CI/CD, Kubernetes, Bash Scripting, Terraform, Monitoring, AWS, DataDog, ar Slack — ei shob mile ekta shompurno, shokto DevOps engineer-er toolkit. Ekhon shomoy — ei shob knowledge-ke, real project-e (prottek boi-er sheshe-r project-gulo) hate-kolome ekshathe joRa lagie, ekta boro portfolio project banano, GitHub-e rakha, resume-e tule dhora, ar interview-er jonno prostuti neya.

### Shobcheye boro kotha

Chapter 15-er project ta koro. Hate kore korle mathay thakbe, shudhu pore gele thakbe na.

Tumi parba. Lege thako.
