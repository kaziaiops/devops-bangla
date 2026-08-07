# Python for DevOps

*একদম শূন্য থেকে DevOps Automation পর্যন্ত — সহজ বাংলা ভাষায় একটি Self-Study গাইড*

> **নোট:** এই বইয়ের সোর্স PDF-এ কিছু কোড-কমেন্ট/আউটপুট লাইনে বাংলা টেক্সট এমন একটা ফন্টে বসানো হয়েছিল যাতে বাংলা glyph নেই — ফলে সেই অংশটুকু মূল PDF-এই খালি বক্স হয়ে দেখা যায় এবং কোনোভাবেই (এমনকি চোখে দেখেও) উদ্ধার করা যায়নি। এরকম হাতে গোনা কয়েকটা জায়গায় প্রসঙ্গ অনুযায়ী সবচেয়ে সম্ভাব্য টেক্সট বসানো হয়েছে; বাকি পুরো বই মূল PDF দেখে হুবহু লেখা।

**যাদের জন্য এই বই:** Networking ও Linux/Git জানা মানুষ, যারা DevOps role-এ যেতে চায় এবং Python একদম নতুন করে শিখতে চায় — শুধু DevOps-এর জন্য যতটুকু লাগে।

## এই বইটা কীভাবে পড়বে

এই বইটা তোমার জন্য লেখা হয়েছে ধরে নিয়ে যে তুমি Python-এ একদম নতুন — কোনোদিন কোড লেখোনি। কিন্তু তুমি Networking, Linux, আর Git-এর basic জানো। তাই এই বইতে কম্পিউটার সায়েন্সের ভারী থিওরি নেই — শুধু DevOps কাজে যা লাগে, ঠিক ততটুকু।

বইটা দুই ভাগে ভাগ করা হয়েছে। প্রথম ভাগে (অধ্যায় ১-৮) Python-এর যে অংশগুলো DevOps script লেখার জন্য অবশ্যই লাগবে, সেগুলো শেখানো হয়েছে — variable, loop, function, file handling ইত্যাদি। দ্বিতীয় ভাগে (অধ্যায় ৯-১৭) তুমি সরাসরি DevOps-এর আসল কাজে Python ব্যবহার করা শিখবে — Docker, CI/CD, AWS, Monitoring, Database, Security।

প্রতিটা অধ্যায়ে তিনটা জিনিস থাকবে: (১) সহজ ভাষায় ব্যাখ্যা, (২) ছোট একটা code example, আর (৩) একটা practice task যেটা তুমি নিজে করে দেখবে। শুধু পড়ে গেলে হবে না — practice task গুলো নিজে টাইপ করে রান করাটাই সবচেয়ে জরুরি কাজ।

প্রতিটা code example তোমার নিজের কম্পিউটারে (অথবা অনলাইনে replit.com / Google Colab-এ) টাইপ করে রান করে দেখবে। শুধু চোখ দিয়ে পড়লে Python শেখা যায় না, হাত দিয়ে লিখলেই শেখা যায়।

## অধ্যায় ১: Python কী এবং কেন DevOps-এ লাগে

*Introduction to Python for DevOps*

### Python জিনিসটা আসলে কী?

Python হলো একটা programming language — মানে কম্পিউটারকে নির্দেশ (instruction) দেওয়ার একটা ভাষা। তুমি যেমন মানুষকে বাংলায় বলো 'এই কাজটা করো', কম্পিউটারকে ঠিক তেমনি Python ভাষায় বলতে হয় 'এই কাজটা করো'। পার্থক্য হলো, কম্পিউটার শুধু নির্দিষ্ট নিয়মে লেখা কথাই বোঝে।

Python-কে বলা হয় সবচেয়ে সহজ programming language গুলোর একটা, কারণ এটা প্রায় ইংরেজি বাক্যের মতোই দেখতে। যেমন: if internet_is_down: send_alert() — মানে 'যদি ইন্টারনেট বন্ধ থাকে, তাহলে সতর্কবার্তা পাঠাও'। এটা পড়েই বোঝা যায় কী হচ্ছে।

> **💡 মনে রাখা**
> Python অনেক বড় একটা ভাষা, এতে হাজারটা জিনিস শেখা যায়। কিন্তু DevOps-এর জন্য মাত্র ১৫-২০ শতাংশ জিনিস জানলেই যথেষ্ট। এই বইতে শুধু সেই দরকারি অংশটুকুই থাকবে।

### Python কীভাবে ইনস্টল করবে

Windows/Linux/Mac — সব জায়গাতেই python.org থেকে Python ডাউনলোড করে ইনস্টল করা যায়। তুমি যেহেতু Linux জানো, টার্মিনালে এই কমান্ড দিয়ে চেক করতে পারো Python আছে কিনা:

```
python3 --version
# আউটপুট: Python 3.12.0
```

যদি ইনস্টল করা না থাকে, তাহলে Linux-এ এভাবে ইনস্টল করবে:

```
sudo apt update
sudo apt install python3 python3-pip -y
```

### প্রথম Python প্রোগ্রাম

সব প্রোগ্রামিং শেখা শুরু হয় 'Hello World' প্রিন্ট করে দিয়ে। একটা ফাইল বানাও নাম দিয়ে hello.py, ভিতরে লেখো:

```
print("Hello DevOps World")
```

এখন টার্মিনালে গিয়ে রান করো:

```
python3 hello.py
# আউটপুট: Hello DevOps World
```

print() হলো Python-এর একটা built-in নির্দেশ, যেটা বলে 'এই লেখাটা স্ক্রিনে দেখাও'। এটাই তুমি সবচেয়ে বেশি ব্যবহার করবে — script কী করছে সেটা দেখার জন্য।

> **📝 অনুশীলনী (Practice Task)**
> ১) তোমার কম্পিউটারে Python ইনস্টল আছে কিনা চেক করো (`python3 --version`)।
> ২) একটা hello.py ফাইল বানাও।
> ৩) সেই ফাইলে print() দিয়ে তোমার নাম এবং 'আমি DevOps শিখছি' — এই দুইটা আলাদা লাইনে প্রিন্ট করো।
> ৪) রান করে দেখো আউটপুট ঠিক আসছে কিনা।

## অধ্যায় ২: Variable এবং Data Type

*Variables and Data Types*

### Variable কী?

Variable হলো একটা বাক্স, যার ভিতরে তুমি একটা মান (value) রাখতে পারো, আর পরে সেই বাক্সের নাম ধরে সেই মান ব্যবহার করতে পারো। ধরো তুমি server-এর নাম রাখলে একটা variable-এ, পরে বারবার সেই নামটা না লিখে শুধু variable-এর নাম লিখলেই হবে।

```
server_name = "web-server-01"
print(server_name)
# আউটপুট: web-server-01
```

এখানে server_name হলো variable-এর নাম, আর "web-server-01" হলো তার মান। = চিহ্নটা মানে 'এই মানটা এই variable-এ রাখো', এটা গণিতের সমান-সমান না।

### Data Type — মান কয় রকমের হয়

Python-এ মান বিভিন্ন 'ধরনের' হতে পারে। DevOps script-এ মূলত এই কয়টা ধরনই বারবার লাগবে:

- String (str) — লেখা/টেক্সট, quote চিহ্নের ভিতরে থাকে। যেমন: "web-server-01"
- Integer (int) — পূর্ণ সংখ্যা। যেমন: cpu_count = 4
- Float (float) — দশমিক সংখ্যা। যেমন: cpu_usage = 72.5
- Boolean (bool) — True বা False, মানে হ্যাঁ অথবা না। যেমন: is_server_up = True
- List — একগুচ্ছ মান একসাথে। যেমন: servers = ["web-01", "web-02", "db-01"]
- Dictionary (dict) — key আর value জোড়ায় জোড়ায় রাখা তথ্য। যেমন: server = {"name": "web-01", "status": "running"}

```
server_name = "web-server-01"   # string
cpu_count = 4                   # integer
cpu_usage = 72.5                # float
is_running = True               # boolean
servers = ["web-01", "web-02"]  # list

print(server_name)
print(cpu_usage)
print(servers)
```

### List — কেন এটা এত গুরুত্বপূর্ণ

DevOps-এ প্রায় সবসময় একটা না একটা জিনিস নিয়ে কাজ করতে হয় — যেমন ১০টা সার্ভারের লিস্ট, ৫টা ফাইলের লিস্ট। এই জন্য List সবচেয়ে বেশি ব্যবহার হওয়া data type গুলোর একটা।

```
servers = ["web-01", "web-02", "db-01"]

print(servers[0])          # প্রথম আইটেম -> web-01
print(servers[1])          # দ্বিতীয় আইটেম -> web-02
print(len(servers))        # মোট কয়টা আইটেম -> 3

servers.append("cache-01") # নতুন একটা সার্ভার যোগ
print(servers)
```

খেয়াল করো, Python-এ গণনা শুরু হয় ০ থেকে। তাই servers[0] মানে লিস্টের প্রথম জিনিস।

### Dictionary — বাস্তব ডেটা রাখার সেরা উপায়

একটা সার্ভারের অনেক তথ্য একসাথে রাখতে চাইলে Dictionary ব্যবহার হয় — যেমন নাম, IP, স্ট্যাটাস।

```
server = {
    "name": "web-01",
    "ip": "192.168.1.10",
    "status": "running"
}

print(server["name"])    # web-01
print(server["status"])  # running
```

> **📝 অনুশীলনী (Practice Task)**
> ১) তিনটা variable বানাও — server_name (string), cpu_usage (float), is_online (boolean)।
> ২) একটা list বানাও যেখানে ৪টা কাল্পনিক সার্ভারের নাম থাকবে।
> ৩) সেই list থেকে ২য় সার্ভারের নাম print করো।
> ৪) একটা dictionary বানাও যেখানে name, ip, status — এই তিনটা key থাকবে একটা সার্ভারের তথ্য দিয়ে। status print করো।

## অধ্যায় ৩: Condition (if-else) দিয়ে সিদ্ধান্ত নেওয়া

*Conditional Logic*

### if-else মানে কী?

বাস্তব জীবনে আমরা প্রতিনিয়ত শর্ত অনুযায়ী সিদ্ধান্ত নিই — 'যদি বৃষ্টি হয়, ছাতা নেব, না হলে নেব না'। Python-এ এটাই হলো if-else। DevOps script-এ এটা সবচেয়ে বেশি লাগে — যেমন 'যদি CPU usage ৮০%-এর বেশি হয়, তাহলে alert পাঠাও'।

```
cpu_usage = 85

if cpu_usage > 80:
    print("Warning: CPU usage বেশি!")
else:
    print("সব ঠিক আছে")
```

খেয়াল করো — if এর পরের লাইনে ৪টা স্পেস (indentation) দিয়ে লেখা হয়েছে। Python-এ এই স্পেসিং বাধ্যতামূলক, এটা দিয়েই বোঝা যায় কোন লাইনগুলো if-এর ভিতরে।

### তুলনা করার চিহ্নগুলো (Comparison Operators)

- == সমান কিনা (দুইটা চিহ্ন, একটা না)
- != সমান না কিনা
- > বড় কিনা
- < ছোট কিনা
- >= বড় অথবা সমান
- <= ছোট অথবা সমান

### elif — একাধিক শর্ত চেক করা

অনেক সময় একের বেশি শর্ত চেক করতে হয়। তখন elif (else if-এর সংক্ষিপ্ত রূপ) ব্যবহার হয়।

```
disk_usage = 92

if disk_usage >= 90:
    print("CRITICAL: ডিস্ক প্রায় ভরে গেছে!")
elif disk_usage >= 70:
    print("Warning: ডিস্ক অনেকটা ভরে গেছে")
else:
    print("ডিস্ক ঠিক আছে")
```

এই কোড উপর থেকে নিচে চেক করে। প্রথমে disk_usage >= 90 চেক হয়, যদি সত্যি না হয় তাহলে elif-এ যায়, সেটাও সত্যি না হলে else-এ চলে যায়।

### and, or — একসাথে একাধিক শর্ত

```
cpu_usage = 85
ram_usage = 90

if cpu_usage > 80 and ram_usage > 80:
    print("সার্ভার overload হওয়ার সম্ভাবনা!")

is_weekend = True
is_holiday = False
if is_weekend or is_holiday:
    print("আজ deployment করা যাবে না")
```

- and মানে দুইটা শর্তই সত্যি হতে হবে
- or মানে যেকোনো একটা শর্ত সত্যি হলেই হবে

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা variable বানাও ram_usage = 78।
> ২) if-elif-else দিয়ে চেক করো: ৯০-এর বেশি হলে 'Critical', ৭০-৯০ হলে 'Warning', তার কম হলে 'Normal' — প্রিন্ট করো।
> ৩) দুইটা variable বানাও — is_server_running আর is_backup_done (True/False)। and দিয়ে চেক করো দুইটাই True কিনা, তাহলে 'সব ঠিক আছে, deploy করা যাবে' লেখো।

## অধ্যায় ৪: Loop দিয়ে বারবার কাজ করা

*Loops (for and while)*

### Loop কেন লাগে?

ধরো তোমার কাছে ১০০টা সার্ভারের একটা লিস্ট আছে, আর প্রতিটার status চেক করতে হবে। প্রতিটার জন্য আলাদা করে কোড লেখা অবাস্তব। এখানেই loop কাজে লাগে — একই কাজ বারবার, প্রতিটা আইটেমের জন্য automatic ভাবে করে দেয়।

### for loop — লিস্টের প্রতিটা আইটেম নিয়ে কাজ করা

```
servers = ["web-01", "web-02", "db-01", "cache-01"]

for server in servers:
    print("সার্ভার চেক করছি:", server)

# আউটপুট:
# সার্ভার চেক করছি: web-01
# সার্ভার চেক করছি: web-02
# সার্ভার চেক করছি: db-01
# সার্ভার চেক করছি: cache-01
```

এখানে for server in servers মানে হলো — servers লিস্টের প্রতিটা আইটেম একবার করে নিয়ে, সেটাকে server নাম দিয়ে, নিচের কোড চালাও। লিস্টে যতগুলো আইটেম আছে, ততবার এই লুপ চলবে।

### for loop + if — একসাথে ব্যবহার

বাস্তব DevOps script-এ প্রায় সবসময় loop আর condition একসাথে ব্যবহার হয়।

```
servers_status = {
    "web-01": "running",
    "web-02": "stopped",
    "db-01": "running"
}

for server, status in servers_status.items():
    if status == "stopped":
        print(server, "বন্ধ আছে! আবার চালাও")
    else:
        print(server, "ঠিকমতো চলছে")
```

### range() — নির্দিষ্ট সংখ্যকবার কাজ করা

অনেক সময় লিস্ট ছাড়াই শুধু কতবার কাজ করতে হবে সেটা বলে দিলেই হয়। এর জন্য range() ব্যবহার হয়।

```
for i in range(5):
    print("রাউন্ড নাম্বার:", i)

# 0, 1, 2, 3, 4 — মোট ৫ বার প্রিন্ট হবে
```

### while loop — শর্ত সত্যি থাকা পর্যন্ত চালানো

while loop চলতেই থাকে যতক্ষণ না শর্তটা False হয়ে যায়। এটা লাগে যখন তুমি জানো না কতবার লুপ চালাতে হবে, কিন্তু জানো কখন থামতে হবে — যেমন 'যতক্ষণ না সার্ভার আবার চালু হয়'।

```
attempts = 0

while attempts < 3:
    print("সার্ভারে কানেক্ট করার চেষ্টা করছি:", attempts + 1)
    attempts = attempts + 1

print("চেষ্টা শেষ")
```

> **💡 মনে রাখা**
> while loop লেখার সময় সাবধান থাকতে হবে যেন ভিতরের কোনো একটা variable আপডেট হয় (এখানে attempts), না হলে loop কখনো থামবে না — একে বলে infinite loop, যেটা DevOps script-এ একটা সাধারণ ভুল।

### break এবং continue

```
servers = ["web-01", "web-02", "db-01"]

for server in servers:
    if server == "db-01":
        print("db-01 পাওয়া গেছে, খোঁজা বন্ধ করছি")
        break
    print("চেক করছি:", server)
```

- break — লুপ পুরোপুরি বন্ধ করে দেয়
- continue — এই একটা ধাপ বাদ দিয়ে পরের ধাপে চলে যায়

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা list বানাও ৫টা server নাম দিয়ে, for loop দিয়ে প্রতিটা প্রিন্ট করো 'চেক করা হচ্ছে: <নাম>' এই ফরম্যাটে।
> ২) একটা dictionary বানাও ৩টা সার্ভার আর তাদের cpu_usage (সংখ্যা) দিয়ে। for loop দিয়ে প্রতিটা চেক করো — ৮০-এর বেশি হলে 'High usage' প্রিন্ট করো।
> ৩) range(10) দিয়ে একটা loop বানাও যেটা শুধু জোড় সংখ্যা (even number) গুলো প্রিন্ট করবে (হিন্ট: if i % 2 == 0)।

## অধ্যায় ৫: Function দিয়ে কোড গুছিয়ে রাখা

*Functions*

### Function কী এবং কেন লাগে?

Function হলো একগুচ্ছ কোডকে একটা নাম দিয়ে বান্ডিল করে রাখা, যাতে বারবার লেখার বদলে শুধু নাম ধরে ডাকলেই কাজটা হয়ে যায়। ধরো, তোমার একটা কাজ আছে 'সার্ভার স্ট্যাটাস চেক করা' — এটা তুমি ১০ জায়গায় করবে। প্রতিবার একই কোড না লিখে, একবার function বানিয়ে বারবার ব্যবহার করবে।

### Function বানানো এবং ব্যবহার

```
def check_server(name):
    print("সার্ভার চেক করছি:", name)

check_server("web-01")
check_server("db-01")
```

def দিয়ে function শুরু হয়, তারপর function-এর নাম (check_server), তারপর bracket-এর ভিতরে parameter (name) — যেটা function-কে বাইরের থেকে দেওয়া তথ্য। function বানানোর পর check_server("web-01") লিখে সেটা ডাকা (call) হয়েছে।

### return — function থেকে ফলাফল ফেরত পাঠানো

অনেক সময় function শুধু কিছু print করবে না, একটা ফলাফল হিসাব করে সেটা ফেরত দেবে, যাতে সেটা পরে ব্যবহার করা যায়।

```
def is_disk_full(usage_percent):
    if usage_percent >= 90:
        return True
    else:
        return False

result = is_disk_full(95)
print(result)          # True

if is_disk_full(95):
    print("ডিস্ক প্রায় ভরে গেছে, ব্যবস্থা নাও!")
```

### একাধিক parameter এবং default value

```
def send_alert(server_name, severity="warning"):
    print(f"[{severity.upper()}] {server_name} সমস্যা হয়েছে!")

send_alert("web-01")                  # severity default হিসেবে "warning" নেবে
send_alert("db-01", "critical")       # severity দেওয়া "critical"
```

> **💡 মনে রাখা**
> f"..." এই ফরম্যাটকে বলে f-string। এর ভিতরে {variable_name} লিখলে সেই variable-এর মান বসে যায়। DevOps script-এ log message আর alert লেখার জন্য এটা খুবই বেশি ব্যবহার হয়।

### বাস্তব উদাহরণ — DevOps-এর মতো function

```
def check_cpu(usage):
    if usage > 80:
        return "Critical"
    elif usage > 60:
        return "Warning"
    else:
        return "Normal"

servers = {"web-01": 45, "web-02": 88, "db-01": 65}

for server, usage in servers.items():
    status = check_cpu(usage)
    print(server, "->", status)
```

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা function বানাও নাম greet_server(name), যেটা প্রিন্ট করবে 'Hello থেকে <name>'!
> ২) একটা function বানাও is_high_ram(usage) যেটা return করবে True যদি usage 75-এর বেশি হয়, না হলে False।
> ৩) একটা function বানাও get_status(cpu) যেটা 'High', 'Medium', 'Low' return করবে (থ্রেশহোল্ড তুমি ঠিক করো)। এটাকে একটা for loop-এর ভিতর থেকে ৩টা ভিন্ন মান দিয়ে কল করো।

## অধ্যায় ৬: File Handling — ফাইল পড়া ও লেখা

*Reading and Writing Files*

### কেন এটা গুরুত্বপূর্ণ?

DevOps-এর কাজের বড় একটা অংশ হলো log file পড়া, config file লেখা, রিপোর্ট সেভ করা। Python দিয়ে ফাইল পড়া-লেখা খুবই সহজ, আর এটা প্রায় প্রতিটা automation script-এ লাগে।

### ফাইলে লেখা (Write)

```
with open("report.txt", "w") as f:
    f.write("Server check সম্পন্ন হয়েছে\n")
    f.write("web-01: OK\n")
    f.write("web-02: FAILED\n")
```

with open(...) as f: — এইভাবে ফাইল খোলা সবচেয়ে নিরাপদ পদ্ধতি, কারণ কাজ শেষ হলে Python automatic ফাইলটা বন্ধ করে দেয় (ভুলে বন্ধ করতে ভুলে যাওয়ার ঝামেলা নেই)। "w" মানে write mode — নতুন করে লেখা শুরু (আগের কনটেন্ট মুছে যাবে)।

### ফাইলে যোগ করা (Append)

যদি আগের কনটেন্ট না মুছে শেষে নতুন লাইন যোগ করতে চাও (যেমন log file-এ), তাহলে "a" (append) mode ব্যবহার করবে।

```
with open("log.txt", "a") as f:
    f.write("নতুন এন্ট্রি যোগ করা হলো\n")
```

### ফাইল পড়া (Read)

```
with open("report.txt", "r") as f:
    content = f.read()
    print(content)
```

লাইন ধরে ধরে পড়তে চাইলে (log file analyze করার জন্য এটাই বেশি লাগে):

```
with open("log.txt", "r") as f:
    for line in f:
        print("লাইন পড়লাম:", line.strip())
```

> **💡 মনে রাখো**
> line.strip() ব্যবহার করা হয় প্রতিটা লাইনের শেষে থাকা অদরকারি নতুন-লাইন চিহ্ন (\n) সরিয়ে ফেলার জন্য। এটা প্রায় সবসময় করা উচিত যখন file থেকে লাইন পড়া হয়।

### বাস্তব উদাহরণ — Log file-এ error খোঁজা

```
error_count = 0

with open("log.txt", "r") as f:
    for line in f:
        if "ERROR" in line:
            print("এরর পাওয়া গেছে লাইনে:", line.strip())
            error_count = error_count + 1

print("মোট error পাওয়া গেছে:", error_count)
```

এই ধরনের ছোট script দিয়ে বড় বড় log file থেকে সমস্যা খুঁজে বের করা যায় সেকেন্ডের মধ্যে — যা হাতে করলে ঘণ্টার পর ঘণ্টা লাগতো।

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা servers.txt ফাইল বানাও যেখানে ৫টা সার্ভারের নাম, প্রতিটা আলাদা লাইনে লেখো (write mode দিয়ে)।
> ২) সেই ফাইলটি read mode দিয়ে খুলে for loop দিয়ে প্রতিটা লাইন print করো।
> ৩) একটা log.txt ফাইলে ৫টা লাইন লেখো, যার মধ্যে ২টা লাইনে "ERROR" শব্দটা থাকবে। তারপর একটা script লেখো যেটা শুধু ERROR থাকা লাইনগুলো খুঁজে বের করে দেখাবে।

## অধ্যায় ৭: Module এবং Package — অন্যের কোড ব্যবহার করা

*Modules and Packages*

### Module কী?

Module হলো Python কোডের একটা ফাইল, যেখানে আগে থেকে অনেক দরকারি function লেখা আছে। তোমাকে সেই function গুলো নিজে লিখতে হয় না, শুধু import করে ব্যবহার করলেই হয়। Python-এর সাথে অনেক module built-in আসে, আবার অনেক module আলাদা করে install করতে হয়।

### os module — অপারেটিং সিস্টেমের সাথে কাজ করা

```
import os

print(os.getcwd())              # বর্তমান ফোল্ডারের ঠিকানা দেখায়
print(os.listdir("."))          # এই ফোল্ডারের ভিতরের সব ফাইল/ফোল্ডার দেখায়

if os.path.exists("log.txt"):
    print("log.txt ফাইলটা আছে")
else:
    print("log.txt ফাইলটা নেই")
```

### subprocess module — Linux/Terminal কমান্ড চালানো

তুমি যেহেতু Linux জানো, এই module টা তোমার কাছে খুব গুরুত্বপূর্ণ হবে। এটা দিয়ে Python script থেকেই সরাসরি terminal-এর কমান্ড চালানো যায় — যেমন df -h দিয়ে disk space চেক করা।

```
import subprocess

result = subprocess.run(["df", "-h"], capture_output=True, text=True)
print(result.stdout)
```

এটাই আসলে DevOps automation-এর মূল ভিত্তি — Python দিয়ে system-এর যেকোনো কমান্ড চালিয়ে তার ফলাফল প্রসেস করা।

### datetime module — সময় নিয়ে কাজ করা

Log আর report-এ সবসময় timestamp (তারিখ-সময়) লাগে।

```
from datetime import datetime

now = datetime.now()
print("বর্তমান সময়:", now)
print(now.strftime("%Y-%m-%d %H:%M:%S"))
```

### নিজের বানানো module ব্যবহার করা

তুমি নিজেও একটা .py ফাইলে কিছু function লিখে, সেটাকে অন্য ফাইল থেকে import করতে পারো। ধরো utils.py নামে একটা ফাইল আছে:

```
# utils.py ফাইলে:
def check_status(usage):
    if usage > 80:
        return "High"
    return "Normal"
```

এখন অন্য একটা ফাইল main.py থেকে এটা import করে ব্যবহার করা যাবে:

```
# main.py ফাইলে:
from utils import check_status

print(check_status(90))    # High
```

### pip দিয়ে বাইরের package install করা

অনেক শক্তিশালী module Python-এর সাথে আসে না, আলাদা করে install করতে হয়। এই বইয়ের পরের অধ্যায়গুলোতে আমরা যেসব library (যেমন docker, boto3, psutil) ব্যবহার করব, সেগুলো এভাবে install করতে হবে:

```
pip install docker
pip install boto3
pip install psutil
```

> **📝 অনুশীলনী (Practice Task)**
> ১) os module import করে তোমার বর্তমান ফোল্ডারের সব ফাইলের নাম list করে print করো।
> ২) subprocess module ব্যবহার করে ls -l (অথবা Windows হলে dir) কমান্ড চালাও এবং ফলাফল print করো।
> ৩) একটা utils.py ফাইল বানাও যেখানে একটা function থাকবে get_greeting(name) যেটা 'হ্যালো <name>!' return করবে। এটাকে আরেকটা ফাইল থেকে import করে ব্যবহার করো।

## অধ্যায় ৮: Error Handling ও Virtual Environment

*Error Handling and Virtual Environments*

### Error/Exception কী?

যখন কোনো কোড চালানোর সময় কিছু ভুল হয় — যেমন যে ফাইল খোলার চেষ্টা করছে সেটা নেই, বা নেটওয়ার্ক সংযোগ ব্যর্থ হলো — তখন Python একটা 'Error' (একে বলে Exception) দেখায় এবং script বন্ধ হয়ে যায়। DevOps script-এ এটা মারাত্মক সমস্যা — কারণ যদি ১০০টা সার্ভার চেক করার মাঝে ১টাতে সমস্যা হয় আর script বন্ধ হয়ে যায়, তাহলে বাকি ৯৯টা চেক করা হবে না।

### try-except দিয়ে Error সামলানো

```
try:
    with open("missing_file.txt", "r") as f:
        content = f.read()
except FileNotFoundError:
    print("ফাইলটা খুঁজে পাওয়া যায়নি, কিন্তু script বন্ধ হয়নি")

print("প্রোগ্রাম চলতেই থাকবে")
```

try ব্লকের ভিতরে ঝুঁকিপূর্ণ কোড রাখা হয় (যেটাতে সমস্যা হতে পারে)। যদি সমস্যা হয়, তাহলে except ব্লকের কোড চলে, script বন্ধ হয় না।

### বাস্তব DevOps উদাহরণ

```
servers = ["web-01", "web-02", "unknown-server"]

for server in servers:
    try:
        # ধরো এখানে একটা function সার্ভারে connect করার চেষ্টা করে
        if server == "unknown-server":
            raise ConnectionError("সার্ভার খুঁজে পাওয়া যায়নি")
        print(server, "-> কানেক্ট সফল")
    except ConnectionError as e:
        print(server, "-> সমস্যা হয়েছে:", e)

print("সব সার্ভার চেক করা শেষ")
```

লক্ষ্য করো — unknown-server-এ সমস্যা হলেও বাকি সার্ভারগুলোর চেক থামেনি, আর শেষ লাইনটাও চলেছে। এটাই try-except-এর আসল শক্তি।

### finally — সবসময় চলবে এমন কোড

```
try:
    print("সংযোগ স্থাপন করার চেষ্টা করছি")
    raise TimeoutError("সময় শেষ")
except TimeoutError as e:
    print("সমস্যা হয়েছে:", e)
finally:
    print("সংযোগ বন্ধ করা হলো (সবসময় চলবে)")
```

### Virtual Environment কী এবং কেন লাগবে?

তুমি যখন pip install docker করবে, সেই library তোমার পুরো কম্পিউটারে install হয়ে যায়। কিন্তু ধরো তোমার একটা প্রজেক্টে docker library-র পুরোনো ভার্সন লাগে, আরেকটা প্রজেক্টে নতুন ভার্সন লাগে — তখন সমস্যা হবে। Virtual Environment হলো প্রতিটা প্রজেক্টের জন্য আলাদা, বিচ্ছিন্ন একটা 'বাক্স' যেখানে শুধু সেই প্রজেক্টের জন্য দরকারি library গুলো থাকবে।

```
# ভার্চুয়াল এনভায়রনমেন্ট তৈরি করা:
python3 -m venv myenv

# চালু (activate) করা - Linux/Mac
source myenv/bin/activate

# চালু করা - Windows
myenv\Scripts\activate

# এখন এই এনভায়রনমেন্টের ভিতরে যা install করবে তা শুধু এখানেই থাকবে
pip install docker

# বন্ধ করা
deactivate
```

> **💡 মনে রাখো**
> প্রতিটা DevOps প্রজেক্ট শুরু করার আগে virtual environment বানানো একটা ভালো অভ্যাস। এটা প্রফেশনাল কাজের একটা standard practice — পরের অধ্যায়গুলোতে যখন আমরা docker, boto3-এর মতো library ব্যবহার করব, virtual environment-এর ভিতরে install করাই ভালো।

### requirements.txt — কোন library গুলো লাগবে তার তালিকা

একটা প্রজেক্টে কোন কোন library লাগে সেটা লিখে রাখা হয় requirements.txt ফাইলে, যাতে অন্য কেউ (বা তুমি নিজেই পরে অন্য কম্পিউটারে) এক কমান্ডে সব install করতে পারে।

```
# requirements.txt ফাইলের কনটেন্ট:
docker==7.1.0
boto3==1.34.0
psutil==5.9.8
```

```
# একবারে সব ইনস্টল:
pip install -r requirements.txt
```

> **📝 অনুশীলনী (Practice Task)**
> ১) try-except দিয়ে এমন একটা কোড লেখো যেটা ১০ কে ০ দিয়ে ভাগ করার চেষ্টা করবে (ZeroDivisionError হবে), আর except দিয়ে সেটা ধরে একটা বার্তা print করো।
> ২) তোমার কম্পিউটারে একটা virtual environment বানাও, activate করো, তার ভিতরে requests নামের একটা library install করো (pip install requests), তারপর deactivate করো।
> ৩) একটা list of servers নাও যেখানে একটা ভুল নাম আছে, for loop আর try-except দিয়ে এমন লেখো যাতে একটায় সমস্যা হলেও বাকিগুলো চেক হতে থাকে।

## অধ্যায় ৯: Python দিয়ে Docker নিয়ন্ত্রণ করা

*Python + Docker Automation*

এখান থেকে বইয়ের দ্বিতীয় ভাগ শুরু — এখন আমরা সরাসরি DevOps-এর আসল কাজে Python ব্যবহার করা শিখব। প্রথমে Docker দিয়ে শুরু করছি, কারণ এটা প্রায় প্রতিটা আধুনিক DevOps পাইপলাইনের একটা মূল অংশ।

### Docker-এর সংক্ষিপ্ত রিভিউ

Docker হলো একটা সিস্টেম যা দিয়ে একটা অ্যাপ্লিকেশনকে তার সব dependency-সহ একটা 'বাক্সে' (Container) ভরে রাখা যায়, যাতে সেটা যেকোনো কম্পিউটারে একইভাবে চলে। Image হলো সেই বাক্সের 'নকশা/টেমপ্লেট', আর Container হলো সেই নকশা থেকে বানানো একটা চালু জিনিস (running instance)।

### docker Python library install করা

```
pip install docker
```

এই library দিয়ে Python script থেকে সরাসরি Docker-কে নিয়ন্ত্রণ করা যায় — যেমন তুমি টার্মিনালে docker কমান্ড লেখো, ঠিক সেই একই কাজ Python কোড দিয়ে করা যায়।

### Docker-এর সাথে সংযোগ স্থাপন

```
import docker

client = docker.from_env()
print("Docker-এর সাথে সংযোগ সফল")
```

docker.from_env() মানে হলো — তোমার কম্পিউটারে যে Docker চলছে, তার সাথে সংযোগ করো। এই client ভ্যারিয়েবলটা দিয়ে এখন থেকে সব Docker কাজ করা হবে।

### সব Container-এর লিস্ট দেখা

```
import docker

client = docker.from_env()
containers = client.containers.list()

for container in containers:
    print(container.name, "-", container.status)
```

> **💡 মনে রাখো**
> client.containers.list() শুধু চালু (running) container দেখায়। সব container (বন্ধ থাকা গুলোসহ) দেখতে চাইলে লেখো client.containers.list(all=True)।

### নতুন Container চালানো

```
import docker

client = docker.from_env()

container = client.containers.run(
    "nginx",
    name="my-web-server",
    ports={"80/tcp": 8080},
    detach=True
)

print("Container চালু হয়েছে:", container.name)
```

- "nginx" — কোন image থেকে container বানানো হবে
- ports — কম্পিউটারের কোন port থেকে container-এর কোন port-এ সংযোগ যাবে
- detach=True — মানে container ব্যাকগ্রাউন্ডে চলবে, script আটকে থাকবে না

### Container বন্ধ ও মুছে ফেলা

```
import docker

client = docker.from_env()
container = client.containers.get("my-web-server")

container.stop()
print("Container বন্ধ হয়েছে")

container.remove()
print("Container মুছে ফেলা হয়েছে")
```

### Dockerfile থেকে নিজের Image বানানো

Dockerfile হলো একটা টেক্সট ফাইল যেখানে ধাপে ধাপে লেখা থাকে কীভাবে একটা image বানাতে হবে। একটা ছোট উদাহরণ:

```
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

এখন Python script দিয়েই এই Dockerfile থেকে image build করা যায়:

```
import docker

client = docker.from_env()
image, logs = client.images.build(path=".", tag="my-app:latest")
print("Image তৈরি হয়েছে:", image.tags)
```

### বাস্তব উদাহরণ — সব Container-এর স্বাস্থ্য চেক করা

```
import docker

client = docker.from_env()
containers = client.containers.list(all=True)

for container in containers:
    if container.status != "running":
        print("সমস্যা:", container.name, "চালু নেই! স্ট্যাটাস:", container.status)
    else:
        print(container.name, "ঠিকমতো চলছে")
```

এই ধরনের script cron job হিসেবে প্রতি কয়েক মিনিটে চালানো যায়, যাতে কোনো container হঠাৎ বন্ধ হয়ে গেলে সাথে সাথে জানা যায়।

> **📝 অনুশীলনী (Practice Task)**
> ১) docker library install করো এবং client = docker.from_env() দিয়ে সংযোগ পরীক্ষা করো।
> ২) সব container-এর (running + stopped) নাম আর status একটা for loop দিয়ে print করো।
> ৩) একটা function লেখো check_containers() যেটা সব container চেক করবে, যেগুলো running না সেগুলোর নাম একটা list-এ জমা করে return করবে।

## অধ্যায় ১০: Python দিয়ে CI/CD Automation

*Python + CI/CD (Jenkins, GitHub Actions, GitLab CI)*

### CI/CD-এ Python-এর ভূমিকা কী?

CI/CD টুল (Jenkins, GitHub Actions, GitLab CI) নিজেরাই পুরো পাইপলাইন চালায়, কিন্তু পাইপলাইনের ভিতরে যে আসল কাজগুলো হয় — টেস্ট চালানো, বিল্ড করা, ডিপ্লয় করা, ফলাফল যাচাই করা — সেগুলো প্রায়ই Python script দিয়ে লেখা হয়। মনে রাখো, Jenkins/GitHub Actions হলো 'পরিচালক' (orchestrator), আর Python script হলো 'কর্মী' (worker) যে আসল কাজটা করে।

### একটা সাধারণ Build/Test Script

ধরো তোমার একটা প্রজেক্টের কোড ঠিকমতো লেখা হয়েছে কিনা তা চেক করতে হবে ডিপ্লয় করার আগে।

```
import subprocess
import sys

def run_tests():
    result = subprocess.run(["pytest", "tests/"], capture_output=True, text=True)
    print(result.stdout)
    if result.returncode != 0:
        print("টেস্ট ব্যর্থ হয়েছে, ডিপ্লয় বাতিল!")
        sys.exit(1)  # নন-জিরো এক্সিট কোড মানে ব্যর্থ, এটাই CI/CD সিস্টেমকে বলবে কাজ ফেল
    else:
        print("সব টেস্ট পাশ করেছে")

run_tests()
```

> **💡 মনে রাখো**
> sys.exit(1) খুব গুরুত্বপূর্ণ — CI/CD টুল (Jenkins, GitHub Actions) বোঝে script সফল হয়েছে নাকি ব্যর্থ, শুধু এই exit code দেখে। ০ মানে সফল, ০ ছাড়া অন্য কিছু মানে ব্যর্থ।

### GitHub Actions-এ Python script ব্যবহার

GitHub Actions-এর workflow ফাইল (YAML) থেকে খুব সহজেই একটা Python script চালানো যায়। এটা একটা .github/workflows/ci.yml ফাইলের ছোট উদাহরণ:

```
name: CI Pipeline

on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run my script
        run: python deploy_check.py
```

এখানে দেখা যাচ্ছে, GitHub Actions শুধু environment তৈরি করে দেয় (Python ইনস্টল করা, dependency install করা), আসল যাচাই-বাছাইয়ের কাজ deploy_check.py Python script-ই করেছে।

### Jenkins Pipeline থেকে Python Script কল করা

Jenkins-এর Jenkinsfile-এও একইভাবে Python script কল করা যায়:

```
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                sh 'python3 run_tests.py'
            }
        }
        stage('Deploy') {
            steps {
                sh 'python3 deploy.py'
            }
        }
    }
}
```

### বাস্তব উদাহরণ — Deployment-এর আগে Health Check

ধরো ডিপ্লয় করার আগে চেক করতে হবে যে সব দরকারি environment variable ঠিকমতো সেট করা আছে কিনা।

```
import os
import sys

def check_environment():
    required_vars = ["API_KEY", "DATABASE_URL", "ENV"]
    missing = []

    for var in required_vars:
        if os.environ.get(var) is None:
            missing.append(var)

    if missing:
        print("এই environment variable গুলো সেট করা নেই:", missing)
        sys.exit(1)
    else:
        print("সব environment variable ঠিক আছে, ডিপ্লয়মেন্ট চালানো যাবে")

check_environment()
```

os.environ.get() দিয়ে environment variable-এর মান পড়া হয়। CI/CD পাইপলাইনে এই ধরনের 'pre-deployment check' script খুবই সাধারণ একটা ব্যাপার — ভুল কনফিগারেশন নিয়ে deploy হয়ে যাওয়া ঠেকায়।

### Deployment স্ক্রিপ্টের একটা সহজ কাঠামো

```
import subprocess

def deploy():
    print("ধাপ ১: কোড pull করা হচ্ছে")
    subprocess.run(["git", "pull"])

    print("ধাপ ২: dependency install করা হচ্ছে")
    subprocess.run(["pip", "install", "-r", "requirements.txt"])

    print("ধাপ ৩: অ্যাপ্লিকেশন restart করা হচ্ছে")
    subprocess.run(["systemctl", "restart", "myapp"])

    print("ডিপ্লয়মেন্ট সম্পন্ন হয়েছে")

deploy()
```

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা check_environment() function লেখো যেটা চেক করবে "MY_APP_ENV" নামের একটা environment variable সেট করা আছে কিনা (হিন্ট: os.environ.get)।
> ২) একটা function লেখো যেটা subprocess দিয়ে echo "Deploying..." কমান্ড চালাবে এবং ফলাফল print করবে।
> ৩) একটা deploy() function বানাও যেটা ৩টা ধাপ print করবে ('Building', 'Testing', 'Deploying') এবং কোনো একটা ধাপে যদি একটা flag False থাকে (যেমন tests_passed = False) তাহলে deploy ধাপে না গিয়ে 'Deployment বাতিল' print করবে।

## অধ্যায় ১১: Python দিয়ে Cloud Automation (AWS, Azure, GCP)

*Python + Cloud Platforms*

### Cloud automation কেন Python দিয়ে করা হয়?

AWS, Azure, Google Cloud — সব cloud platform-এই ওয়েবসাইট (Console) থেকে ম্যানুয়ালি সার্ভার/স্টোরেজ বানানো যায়। কিন্তু বাস্তব প্রফেশনাল কাজে এটা script দিয়ে করা হয়, কারণ তাহলে একই কাজ বারবার, নির্ভুলভাবে, এবং স্বয়ংক্রিয়ভাবে করা যায় — যেমন প্রতিদিন রাতে ৫টা নতুন সার্ভার বানানো আর সকালে বন্ধ করে দেওয়া (খরচ বাঁচানোর জন্য)।

এই অধ্যায়ে আমরা মূলত AWS নিয়ে বিস্তারিত শিখব (কারণ এটাই সবচেয়ে বেশি ব্যবহৃত), আর Azure/GCP-এর ধারণাটা সংক্ষেপে দেখব — কারণ তিনটার কাজের ধরন প্রায় একই রকম।

### AWS + boto3 — সেটআপ

```
pip install boto3
```

boto3 ব্যবহার করার আগে তোমার AWS credential (access key, secret key) সেট করা লাগবে। সবচেয়ে সহজ উপায় হলো AWS CLI দিয়ে একবার কনফিগার করে রাখা:

```
aws configure
# চাইবে AWS Access Key ID এবং Secret Access Key ইত্যাদি দিতে
```

### EC2 — সার্ভার instance-এর তালিকা দেখা

```
import boto3

ec2 = boto3.client("ec2", region_name="ap-southeast-1")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print("Instance ID:", instance["InstanceId"])
        print("স্ট্যাটাস:", instance["State"]["Name"])
```

boto3.client("ec2", ...) দিয়ে EC2 সার্ভিসের সাথে সংযোগ তৈরি হয়। describe_instances() সব চলমান/বন্ধ সার্ভার-এর তথ্য নিয়ে আসে।

### EC2 Instance চালু ও বন্ধ করা

```
import boto3

ec2 = boto3.client("ec2", region_name="ap-southeast-1")

# সার্ভার বন্ধ করা (রাতে অপ্রয়োজনীয় সার্ভার, খরচ বাঁচাতে)
ec2.stop_instances(InstanceIds=["i-0123456789abcdef0"])
print("Instance বন্ধ করার অনুরোধ পাঠানো হয়েছে")

# সার্ভার আবার চালু করা
ec2.start_instances(InstanceIds=["i-0123456789abcdef0"])
print("Instance চালু করার অনুরোধ পাঠানো হয়েছে")
```

> **💡 মনে রাখো**
> বাস্তব কাজে এভাবে instance ID সরাসরি কোডে না লিখে, একটা tag (যেমন Environment=dev) দিয়ে instance খুঁজে বের করাই ভালো অভ্যাস — যাতে script যেকোনো প্রজেক্টে পুনরায় ব্যবহার করা যায়।

### S3 — ফাইল স্টোরেজ নিয়ন্ত্রণ

S3 হলো AWS-এর ফাইল স্টোরেজ সার্ভিস। এখানে backup ফাইল, log, static file রাখা হয়।

```
import boto3

s3 = boto3.client("s3")

# একটা ফাইল আপলোড করা
s3.upload_file("backup.zip", "my-backup-bucket", "backups/backup.zip")
print("ফাইল সফলভাবে আপলোড হয়েছে")

# bucket-এর সব ফাইলের তালিকা দেখা
response = s3.list_objects_v2(Bucket="my-backup-bucket")
for obj in response.get("Contents", []):
    print(obj["Key"], "-", obj["Size"], "bytes")
```

### IAM — ইউজার ও পারমিশন দেখা

```
import boto3

iam = boto3.client("iam")

response = iam.list_users()
for user in response["Users"]:
    print("User:", user["UserName"])
```

IAM automation দিয়ে অনেক সময় security audit করা হয় — যেমন কোন ইউজারের কী পারমিশন আছে তা চেক করে একটা রিপোর্ট বানানো।

### Azure এবং Google Cloud — সংক্ষিপ্ত ধারণা

Azure এবং GCP-এর জন্যও নিজস্ব Python SDK আছে, আর কাজের ধরন প্রায় boto3-এর মতোই — শুধু নাম আলাদা।

```
# Azure SDK
pip install azure-mgmt-compute

# Google Cloud SDK
pip install google-cloud-storage
```

```
# Azure উদাহরণ — Virtual Machine-এর তালিকা আনা (কনসেপ্ট)
from azure.mgmt.compute import ComputeManagementClient

# GCP উদাহরণ — Storage bucket-এর তালিকা (কনসেপ্ট)
from google.cloud import storage
client = storage.Client()
for bucket in client.list_buckets():
    print(bucket.name)
```

তোমার কোম্পানি যে cloud platform ব্যবহার করে, সেটার SDK শেখাই যথেষ্ট — সবগুলো শেখার দরকার নেই। মূল ধারণা (client বানানো, resource-এর তালিকা আনা, action নেওয়া) সব platform-এই একই রকম।

### বাস্তব উদাহরণ — খরচ বাঁচাতে রাতে সব dev সার্ভার বন্ধ করা

```
import boto3

ec2 = boto3.client("ec2", region_name="ap-southeast-1")

response = ec2.describe_instances(
    Filters=[{"Name": "tag:Environment", "Values": ["dev"]}]
)

instance_ids = []
for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        instance_ids.append(instance["InstanceId"])

if instance_ids:
    ec2.stop_instances(InstanceIds=instance_ids)
    print(len(instance_ids), "টা dev instance বন্ধ করার অনুরোধ পাঠানো হয়েছে")
else:
    print("কোনো dev instance পাওয়া যায়নি")
```

> **📝 অনুশীলনী (Practice Task)**
> ১) boto3 install করো এবং aws configure দিয়ে (অথবা ফ্রি AWS account বানিয়ে) credential সেট করো।
> ২) ec2.describe_instances() দিয়ে তোমার account-এর (থাকলে) সব instance-এর ID আর status print করো।
> ৩) একটা function লেখো list_s3_buckets() যেটা s3.list_buckets() ব্যবহার করে সব bucket-এর নাম print করবে (হিন্ট: response["Buckets"])।

## অধ্যায় ১২: Python দিয়ে Infrastructure Automation

*Python + Terraform & Ansible*

### Terraform আর Ansible-এ Python-এর ভূমিকা

Terraform আর Ansible নিজেরাই infrastructure বানানোর/ম্যানেজ করার টুল — এদের নিজস্ব ভাষা আছে (Terraform-এর HCL, Ansible-এর YAML)। তাহলে Python কোথায় লাগে? Python লাগে এই টুলগুলোর 'চারপাশে' — যেমন এদের জন্য config file স্বয়ংক্রিয়ভাবে তৈরি করা, এদের চালানো, আর ফলাফল যাচাই করা।

### Python দিয়ে Terraform চালানো

Terraform-এর কমান্ডটা (terraform plan, terraform apply) Python-এর subprocess দিয়ে চালানো যায়, যাতে পুরো প্রক্রিয়াটা একটা বড় automation pipeline-এর অংশ হতে পারে।

```
import subprocess

def run_terraform():
    print("Terraform init চলছে...")
    subprocess.run(["terraform", "init"], check=True)

    print("Terraform plan তৈরি হচ্ছে...")
    subprocess.run(["terraform", "plan"], check=True)

    print("Terraform apply হচ্ছে...")
    subprocess.run(["terraform", "apply", "-auto-approve"], check=True)

    print("Infrastructure তৈরি সম্পন্ন")

run_terraform()
```

> **💡 মনে রাখো**
> check=True দিলে, যদি কমান্ডটা ব্যর্থ হয় (নন-জিরো exit code), Python নিজে থেকেই একটা Error তুলবে এবং script থেমে যাবে — এটা ভুল infrastructure বানিয়ে ফেলা থেকে রক্ষা করে।

### Python দিয়ে Terraform config (.tf) ফাইল তৈরি করা

অনেক সময় একই ধরনের সার্ভার বারবার বানাতে হয়, শুধু নাম-সংখ্যা আলাদা। তখন Python দিয়ে .tf ফাইল স্বয়ংক্রিয়ভাবে generate করা হয়।

```
servers = ["web-01", "web-02", "web-03"]

with open("main.tf", "w") as f:
    for server in servers:
        f.write(f'resource "aws_instance" "{server}" {{\n')
        f.write(f'  ami           = "ami-12345"\n')
        f.write(f'  instance_type = "t2.micro"\n')
        f.write(f'  tags = {{ Name = "{server}" }}\n')
        f.write(f'}}\n')

print("main.tf ফাইল সফলভাবে তৈরি হয়েছে")
```

### Python দিয়ে Ansible চালানো

Ansible playbook (YAML ফাইল) সাধারণত ansible-playbook কমান্ড দিয়ে চালানো হয়। Python থেকে এটাও subprocess দিয়ে চালানো যায়:

```
import subprocess

def run_ansible_playbook(playbook_file):
    result = subprocess.run(
        ["ansible-playbook", playbook_file],
        capture_output=True, text=True
    )
    print(result.stdout)
    if result.returncode != 0:
        print("Playbook চালাতে সমস্যা হয়েছে!")
    else:
        print("Playbook সফলভাবে সম্পন্ন হয়েছে")

run_ansible_playbook("setup_server.yml")
```

### Python দিয়ে Ansible inventory ফাইল তৈরি করা

Ansible-কে বলতে হয় কোন কোন সার্ভারে কাজ করতে হবে — এটা লেখা থাকে inventory ফাইলে। এই ফাইলও Python দিয়ে dynamic ভাবে বানানো যায় (যেমন AWS থেকে সার্ভারের লিস্ট এনে):

```
servers = {
    "web": ["192.168.1.10", "192.168.1.11"],
    "db": ["192.168.1.20"]
}

with open("inventory.ini", "w") as f:
    for group, ips in servers.items():
        f.write(f"[{group}]\n")
        for ip in ips:
            f.write(ip + "\n")
        f.write("\n")

print("inventory.ini ফাইল তৈরি হয়েছে")
```

### বাস্তব উদাহরণ — নতুন সার্ভারের যোগ হলে config আপডেট করা

ধরো cloud থেকে নতুন সার্ভারের তালিকা এলো, আর প্রতিবার এই তালিকা অনুযায়ী Ansible inventory ফাইল নতুন করে বানাতে হবে — এই পুরো কাজটা একটা function দিয়ে automate করা যায়।

```
def generate_inventory(server_list, output_file="inventory.ini"):
    with open(output_file, "w") as f:
        f.write("[all_servers]\n")
        for server in server_list:
            f.write(server + "\n")
    print(len(server_list), "টা সার্ভার দিয়ে inventory ফাইল তৈরি হয়েছে")

generate_inventory(["10.0.0.1", "10.0.0.2", "10.0.0.3"])
```

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা list বানাও ৩টা কাল্পনিক সার্ভারের নামে, আর Python দিয়ে একটা simple .tf-এর মতো টেক্সট ফাইল তৈরি করো (উপরের উদাহরণের মতো, exact syntax গুরুত্বপূর্ণ না, ধারণাটা practice করাই মূল লক্ষ্য)।
> ২) একটা dictionary বানাও যেখানে group নাম (key) আর IP-এর list (value) থাকবে, তা দিয়ে একটা inventory.ini ফাইল বানাও।
> ৩) subprocess দিয়ে echo "Running playbook..." কমান্ড চালিয়ে result.returncode চেক করো এবং সফল/ব্যর্থ বার্তা print করো।

## অধ্যায় ১৩: Python দিয়ে Monitoring ও Logging

*Monitoring & Logging with psutil and logging*

### Monitoring কেন Python দিয়ে করা হয়?

অনেক বড় Monitoring টুল আছে (Prometheus, Grafana, Datadog), কিন্তু ছোট-খাটো, নিজের মতো করে বানানো monitoring script — যেমন 'CPU/RAM/Disk কতটুকু ব্যবহার হচ্ছে সেট চেক করে Email পাঠানো' — এগুলো Python দিয়ে খুব সহজে বানানো যায়, আর DevOps ইন্টারভিউতে এটা খুবই সাধারণ একটা প্রশ্ন/টাস্ক।

### psutil install ও ব্যবহার

```
pip install psutil
```

```
import psutil

cpu = psutil.cpu_percent(interval=1)
ram = psutil.virtual_memory().percent
disk = psutil.disk_usage("/").percent

print("CPU ব্যবহার:", cpu, "%")
print("RAM ব্যবহার:", ram, "%")
print("Disk ব্যবহার:", disk, "%")
```

psutil.cpu_percent(interval=1) মানে ১ সেকেন্ড ধরে CPU-এর ব্যবহার মেপে শতাংশ হিসেবে জানাবে। virtual_memory().percent RAM-এর শতাংশ ব্যবহার দেখায়, disk_usage("/").percent দেখায় root ফোল্ডারের ডিস্ক কতটুকু ভরেছে।

### সীমা (Threshold) পার হলে সতর্কতা

```
import psutil

def check_system():
    cpu = psutil.cpu_percent(interval=1)
    ram = psutil.virtual_memory().percent
    disk = psutil.disk_usage("/").percent

    if cpu > 80:
        print("সতর্কতা: CPU usage বেশি -", cpu, "%")
    if ram > 80:
        print("সতর্কতা: RAM usage বেশি -", ram, "%")
    if disk > 90:
        print("সতর্কতা: Disk usage বেশি ব্যবহার -", disk, "%")

    if cpu <= 80 and ram <= 80 and disk <= 90:
        print("সব ঠিক আছে")

check_system()
```

### logging module — শুধু print()-এর চেয়ে ভালো পদ্ধতি

print() দিয়ে তথ্য দেখানো যায়, কিন্তু সেটা কোথাও সেভ থাকে না, আর সেভারিটি (info/warning/error) আলাদা করা যায় না। DevOps script-এ, বিশেষত যেগুলো cron job হিসেবে চলে, logging module ব্যবহার করাই standard practice — কারণ এটা automatic ভাবে সময়সহ ফাইলে সেভ করে রাখে।

```
import logging

logging.basicConfig(
    filename="monitor.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Monitoring script শুরু হলো")
logging.warning("CPU usage বেশি: 85%")
logging.error("সার্ভারের সাথে সংযোগ করা যায়নি")
```

এই কোড চালালে monitor.log ফাইলে সময়সহ প্রতিটা লাইন সেভ হবে, যেমন:

```
2026-07-15 10:30:12,001 - INFO - Monitoring script শুরু হলো
2026-07-15 10:30:12,002 - WARNING - CPU usage বেশি: 85%
2026-07-15 10:30:12,003 - ERROR - সার্ভারের সাথে সংযোগ করা যায়নি
```

- logging.info() — সাধারণ তথ্য
- logging.warning() — সতর্কতা, কিন্তু জরুরি না
- logging.error() — সমস্যা হয়েছে
- logging.critical() — খুবই জরুরি সমস্যা

### প্রজেক্ট: CPU/RAM/Disk Monitoring + Log Script

এখন psutil আর logging একসাথে ব্যবহার করে একটা সম্পূর্ণ monitoring script বানানো যাক:

```
import psutil
import logging

logging.basicConfig(
    filename="system_monitor.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def monitor_system():
    cpu = psutil.cpu_percent(interval=1)
    ram = psutil.virtual_memory().percent
    disk = psutil.disk_usage("/").percent

    logging.info(f"CPU: {cpu}%, RAM: {ram}%, Disk: {disk}%")

    if cpu > 80:
        logging.warning(f"CPU usage বেশি: {cpu}%")
    if ram > 80:
        logging.warning(f"RAM usage বেশি: {ram}%")
    if disk > 90:
        logging.critical(f"Disk প্রায় ভরে গেছে: {disk}%")

monitor_system()
print("Monitoring সম্পন্ন, ফলাফল system_monitor.log ফাইলে সেভ হয়েছে")
```

> **💡 মনে রাখো**
> এই script-টা cron job (Linux) হিসেবে প্রতি ৫ মিনিটে চালানো যায়, যাতে সারাদিনের একটা history তৈরি হয়। crontab -e দিয়ে cron job সেট করা যায়, যা তুমি Linux-এর জ্ঞান দিয়ে আগে থেকেই পারো।

> **📝 অনুশীলনী (Practice Task)**
> ১) psutil দিয়ে CPU, RAM, Disk-এর ব্যবহার print করো তোমার নিজের কম্পিউটারে।
> ২) logging module দিয়ে একটা log ফাইল বানাও, তাতে ৩টা ভিন্ন লেভেলের (info, warning, error) মেসেজ লেখো।
> ৩) উপরের monitor_system() function-টা নিজে টাইপ করে রান করো, এবং তৈরি হওয়া .log ফাইলটা খুলে দেখো।

## অধ্যায় ১৪: Python দিয়ে Database Automation

*Database Automation (SQLite, MySQL, PostgreSQL)*

### DevOps-এ Database automation কেন লাগে?

DevOps ইঞ্জিনিয়ারকে প্রায়ই database backup automate করা, database-এর health চেক করা, বা কোনো script থেকে সরাসরি ডেটা query করার কাজ করতে হয়। পুরো SQL expert হওয়া লাগে না — শুধু basic connection আর query চালানো জানলেই যথেষ্ট।

### SQL-এর একদম বেসিক ধারণা

SQL হলো ডেটাবেজের সাথে কথা বলার ভাষা। কয়েকটা সবচেয়ে জরুরি কমান্ড:

- SELECT * FROM servers; — সব ডেটা দেখাও
- INSERT INTO servers VALUES (...); — নতুন ডেটা যোগ করো
- UPDATE servers SET status='down' WHERE name='web-01'; — ডেটা আপডেট করো
- DELETE FROM servers WHERE name='web-01'; — ডেটা মুছে ফেলো

### sqlite3 — সবচেয়ে সহজ শুরু (built-in, কিছু install লাগে না)

```
import sqlite3

conn = sqlite3.connect("devops.db")
cursor = conn.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS servers (
        id INTEGER PRIMARY KEY,
        name TEXT,
        status TEXT
    )
""")

conn.commit()
print("টেবিল সফলভাবে তৈরি হয়েছে")
```

sqlite3 হলো একটা হালকা database যা কোনো আলাদা সার্ভার ছাড়াই একটা ফাইলে সব ডেটা রাখে। Python-এর সাথেই বিল্ট-ইন থাকে, তাই আলাদা install করা লাগে না — শেখার জন্য এটাই সবচেয়ে সহজ।

### ডেটা যোগ করা ও পড়া

```
import sqlite3

conn = sqlite3.connect("devops.db")
cursor = conn.cursor()

# নতুন সার্ভার যোগ করা
cursor.execute("INSERT INTO servers (name, status) VALUES (?, ?)", ("web-01", "running"))
conn.commit()

# সব সার্ভার দেখা
cursor.execute("SELECT * FROM servers")
rows = cursor.fetchall()
for row in rows:
    print(row)

conn.close()
```

> **💡 মনে রাখো**
> ? চিহ্ন দিয়ে মান বসানোকে বলে parameterized query — এটা সরাসরি f-string দিয়ে মান বসানোর চেয়ে অনেক বেশি নিরাপদ, কারণ এতে SQL Injection নামের একটা নিরাপত্তা সমস্যা এড়ানো যায়। সবসময় ? পদ্ধতি ব্যবহার করবে, সরাসরি টেক্সট জোড়া লাগিয়ে query বানাবে না।

### MySQL-এর সাথে সংযোগ (pymysql)

```
pip install pymysql
```

```
import pymysql

conn = pymysql.connect(
    host="localhost",
    user="root",
    password="yourpassword",
    database="devops_db"
)
cursor = conn.cursor()

cursor.execute("SELECT * FROM servers")
rows = cursor.fetchall()
for row in rows:
    print(row)

conn.close()
```

### PostgreSQL-এর সাথে সংযোগ (psycopg2)

```
pip install psycopg2-binary
```

```
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    user="postgres",
    password="yourpassword",
    dbname="devops_db"
)
cursor = conn.cursor()

cursor.execute("SELECT * FROM servers")
rows = cursor.fetchall()
for row in rows:
    print(row)

conn.close()
```

লক্ষ্য করো — MySQL আর PostgreSQL-এর কোড প্রায় একই রকম, শুধু library আর সামান্য কিছু নাম আলাদা। একটা শিখলে বাকিগুলো বুঝতে সমস্যা হবে না।

### বাস্তব উদাহরণ — Database Backup Script

```
import subprocess
import logging
from datetime import datetime

logging.basicConfig(filename="backup.log", level=logging.INFO,
                     format="%(asctime)s - %(message)s")

def backup_mysql_database():
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_file = f"backup_{timestamp}.sql"

    result = subprocess.run(
        ["mysqldump", "-u", "root", "-pYourPassword", "devops_db"],
        stdout=open(backup_file, "w")
    )

    if result.returncode == 0:
        logging.info(f"Backup সফল: {backup_file}")
        print("Backup সফলভাবে সম্পন্ন হয়েছে:", backup_file)
    else:
        logging.error("Backup ব্যর্থ হয়েছে")
        print("Backup ব্যর্থ হয়েছে")

backup_mysql_database()
```

> **📝 অনুশীলনী (Practice Task)**
> ১) sqlite3 দিয়ে একটা devops.db বানাও, তাতে একটা servers টেবিল বানাও (id, name, status)।
> ২) সেই টেবিলে ৩টা সার্ভারের তথ্য insert করো, তারপর SELECT দিয়ে সব ডেটা print করো।
> ৩) একটা function লেখো get_stopped_servers() যেটা status='stopped' এমন সার্ভারগুলো খুঁজে বের করবে (হিন্ট: SELECT * FROM servers WHERE status = ?)।

## অধ্যায় ১৫: Python দিয়ে Security Automation

*Security Automation — Hashing, Encryption, Scanning*

### DevOps-এ Security automation কেন লাগে?

DevOps ইঞ্জিনিয়ারকে প্রায়ই password নিরাপদভাবে সংরক্ষণ করা, দরকারি তথ্য encrypt করা, বা সার্ভারের দুর্বল নিরাপত্তা সেটিংস আছে কিনা তা স্ক্যান করার কাজ করতে হয়। এখানেও পুরো Security Expert হওয়া লাগে না, শুধু কয়েকটা গুরুত্বপূর্ণ টুল ব্যবহার জানলেই চলবে।

### hashlib — Password Hashing

Password কখনো plain text (সরাসরি লেখা অবস্থায়) সংরক্ষণ করা উচিত না। এর বদলে 'hash' করে রাখা হয় — hash হলো একটা মানকে একমুখী (one-way) ভাবে অন্য একটা অক্ষরগুচ্ছে রূপান্তর করা, যেটা থেকে আসল password ফিরিয়ে আনা যায় না।

```
import hashlib

password = "mySecretPass123"

hashed = hashlib.sha256(password.encode()).hexdigest()
print("Hash:", hashed)
```

.encode() দিয়ে টেক্সটকে বাইট আকারে রূপান্তর করা হয় (hashlib এভাবেই কাজ করে), আর sha256 হলো একটা জনপ্রিয় hashing পদ্ধতি। এই hash-টা সবসময় একই input-এর জন্য একই output দেবে, কিন্তু output দেখে input অনুমান করা প্রায় অসম্ভব।

### File Integrity Check — ফাইল বদলেছে কিনা যাচাই

hash-এর আরেকটা বড় ব্যবহার হলো — কোনো ফাইল কেউ পরিবর্তন করেছে কিনা তা যাচাই করা। যদি ফাইলের hash আগে আর পরে একই থাকে, তাহলে ফাইল অপরিবর্তিত।

```
import hashlib

def get_file_hash(filename):
    with open(filename, "rb") as f:
        content = f.read()
        return hashlib.sha256(content).hexdigest()

hash1 = get_file_hash("config.yml")
print("Config ফাইলের hash:", hash1)

# যদি ফাইলে কেউ কিছু পরিবর্তন করে, hash-টা সম্পূর্ণ আলাদা হয়ে যাবে, যা দিয়ে
# পরিবর্তন ধরা যায়
```

### cryptography library — Encryption (যা ফিরিয়ে আনা যায়)

Hash একমুখী — কিন্তু কখনো কখনো তথ্য encrypt করে রাখা লাগে যা পরে আবার decrypt করে ফেরত পাওয়া দরকার হয় (যেমন API key সংরক্ষণ)। এর জন্য cryptography library ব্যবহার হয়।

```
pip install cryptography
```

```
from cryptography.fernet import Fernet

# একটা secret key তৈরি করা (প্রথমবার জেনারেট করে নিরাপদে সংরক্ষণ করে রাখতে হবে)
key = Fernet.generate_key()
cipher = Fernet(key)

# তথ্য encrypt করা
message = b"my-secret-api-key-12345"
encrypted = cipher.encrypt(message)
print("Encrypted:", encrypted)

# তথ্য decrypt করা (ফিরিয়ে আনা)
decrypted = cipher.decrypt(encrypted)
print("Decrypted:", decrypted.decode())
```

> **💡 মনে রাখো**
> b"..." লেখার মানে হলো এটা bytes টাইপ ডেটা — encryption library সাধারণত bytes নিয়ে কাজ করে, সাধারণ string নিয়ে না। key-টা যদি হারিয়ে যায়, তাহলে encrypt করা ডেটা আর কখনো ফেরত পাওয়া যাবে না — তাই key নিরাপদে রাখা অত্যন্ত জরুরি।

### বাস্তব উদাহরণ — Config ফাইলের Secret Encrypt করে রাখা

```
from cryptography.fernet import Fernet

def save_encrypted_secret(secret_text, key_file="secret.key", data_file="secret.enc"):
    key = Fernet.generate_key()
    cipher = Fernet(key)

    encrypted = cipher.encrypt(secret_text.encode())

    with open(key_file, "wb") as f:
        f.write(key)
    with open(data_file, "wb") as f:
        f.write(encrypted)

    print("Secret সফলভাবে encrypt করে সংরক্ষণ করা হয়েছে")

save_encrypted_secret("my-database-password-123")
```

### সহজ Security Scan — দুর্বল সেটিংস খুঁজে বের করা

Security scanning-এর একটা সহজ উদাহরণ হলো, একটা config ফাইল পড়ে দেখা তাতে কোনো দুর্বল/অনিরাপদ সেটিংস আছে কিনা।

```
def scan_config_for_weak_settings(filename):
    warnings = []

    with open(filename, "r") as f:
        content = f.read()

    if "password=123456" in content.lower():
        warnings.append("দুর্বল password ব্যবহার করা হয়েছে")
    if "debug=true" in content.lower():
        warnings.append("Production-এ debug mode চালু আছে, এটা নিরাপদ না")

    if warnings:
        for w in warnings:
            print("সতর্কতা:", w)
    else:
        print("কোনো নিরাপত্তা সমস্যা পাওয়া যায়নি")

scan_config_for_weak_settings("app_config.txt")
```

> **📝 অনুশীলনী (Practice Task)**
> ১) hashlib দিয়ে তোমার নিজের নামের sha256 hash বের করে print করো।
> ২) cryptography library install করো, একটা key বানাও, একটা বার্তা encrypt করে তারপর decrypt করে দেখাও যে আসল বার্তাটাই ফেরত এসেছে।
> ৩) একটা ফাইল বানাও কিছু টেক্সট দিয়ে, get_file_hash() function বানাও তার hash বের করার জন্য। ফাইলের ভেতরে একটা অক্ষর বদলে আবার hash বের করো — দেখো hash সম্পূর্ণ বদলে যায় কিনা।

## অধ্যায় ১৬: Advanced Python — OOP, Decorator, Generator

*Advanced Python for Real-World Scripts*

এই পর্যন্ত আমরা যা শিখেছি তা দিয়েই বেশিরভাগ DevOps script লেখা যায়। কিন্তু বড়, গুছানো, পুনরায়-ব্যবহারযোগ্য (reusable) script লেখার জন্য কয়েকটা advanced ধারণা জানা দরকার — এই অধ্যায়ে সেগুলো শিখব, যা পরের অধ্যায়গুলোতে বড় প্রজেক্টগুলোতে কাজে লাগবে।

### OOP (Object-Oriented Programming) — Class ও Object

এখন পর্যন্ত আমরা variable আর function আলাদা আলাদা ব্যবহার করেছি। কিন্তু ধরো তোমার একটা 'Server' ধারণা আছে, যার নাম আছে, status আছে, আর কিছু কাজ (check করা, restart করা) আছে — এই সবকিছু একসাথে গুছিয়ে রাখতে Class ব্যবহার হয়।

```
class Server:
    def __init__(self, name, ip):
        self.name = name
        self.ip = ip
        self.status = "unknown"

    def check_status(self):
        self.status = "running"
        print(self.name, "এর স্ট্যাটাস, status:", self.status)

    def restart(self):
        print(self.name, "restart করা হচ্ছে...")
        self.status = "running"

# Class থেকে object তৈরি করা
web1 = Server("web-01", "192.168.1.10")
web1.check_status()
web1.restart()
```

class Server: দিয়ে একটা নতুন ধরনের 'জিনিস'-এর নকশা বানানো হলো। __init__ হলো একটা বিশেষ function যা object বানানোর সময় প্রথমে চলে, আর self মানে হলো 'এই নির্দিষ্ট object নিজে'। web1 = Server(...) দিয়ে সেই নকশা থেকে একটা আসল object তৈরি হলো।

### কেন DevOps script-এ Class লাগে?

যখন তোমাকে একাধিক সার্ভার নিয়ে কাজ করতে হয়, প্রতিটাকে একটা Server object বানিয়ে নিলে কোড অনেক পরিষ্কার হয়:

```
servers = [
    Server("web-01", "192.168.1.10"),
    Server("web-02", "192.168.1.11"),
    Server("db-01", "192.168.1.20")
]

for server in servers:
    server.check_status()
```

### Inheritance — এক Class থেকে আরেকটা বানানো

ধরো তোমার একটা DatabaseServer আছে, যেটা সাধারণ Server-এর মতোই, কিন্তু তার একটা backup() নামের অতিরিক্ত কাজ আছে। পুরো নতুন করে না লিখে, Server থেকে 'উত্তরাধিকার' (inherit) নিয়ে নতুন class বানানো যায়।

```
class DatabaseServer(Server):
    def backup(self):
        print(self.name, "-এর ব্যাকআপ প্রক্রিয়া শুরু হচ্ছে...")

db1 = DatabaseServer("db-01", "192.168.1.20")
db1.check_status()   # Server class থেকে পাওয়া function
db1.backup()          # DatabaseServer-এর নিজস্ব function
```

### Decorator — function-এর আচরণ বাড়ানো

Decorator একটা function-কে 'র‍্যাপ' করে তার আগে বা পরে অতিরিক্ত কাজ যোগ করে দেয়, মূল function-এর কোড না বদলিয়েই। DevOps script-এ এটা প্রায়ই ব্যবহার হয় সময় মাপার জন্য বা error হ্যান্ডেল করার জন্য।

```
import time

def measure_time(func):
    def wrapper():
        start = time.time()
        func()
        end = time.time()
        print("সময় লেগেছে:", round(end - start, 2), "সেকেন্ড")
    return wrapper

@measure_time
def check_all_servers():
    print("সব সার্ভার চেক করা হচ্ছে...")
    time.sleep(2)

check_all_servers()
```

> **💡 মনে রাখো**
> @measure_time লেখাটা হলো decorator ব্যবহার করার পদ্ধতি — এটা বলে দেয় check_all_servers() চলার সময় measure_time-এর ভিতরের অতিরিক্ত কোডও চলবে। শুরুতে decorator ধারণাটা একটু জটিল লাগতে পারে, তবে বারবার দেখলে সহজ হয়ে যাবে।

### Generator — বড় ডেটা মেমরি বাঁচিয়ে প্রসেস করা

যখন খুব বড় একটা log file (লক্ষ লক্ষ লাইন) পড়তে হয়, পুরোটা একসাথে মেমরিতে লোড করা বিপজ্জনক। Generator দিয়ে একবারে একটা লাইন করে প্রসেস করা যায়, পুরোটা মেমরিতে না রেখেই।

```
def read_large_log(filename):
    with open(filename, "r") as f:
        for line in f:
            yield line.strip()

for line in read_large_log("huge_log.txt"):
    if "ERROR" in line:
        print("সমস্যাযুক্ত লাইন পাওয়া গেছে:", line)
```

yield এখানে return-এর মতোই কাজ করে, কিন্তু একটা একটা করে ফলাফল দেয়, পুরোটা একসাথে মেমরিতে না রেখে। এটা বড় log file নিয়ে কাজ করার সময় মেমরি বাঁচায়।

### সংক্ষেপে — কোনটা কখন ব্যবহার করবে

- Class/OOP — যখন একাধিক 'জিনিস' (সার্ভার, কন্টেইনার) নিয়ে কাজ করছ যাদের নিজস্ব ডেটা আর কাজ আছে
- Decorator — যখন একই ধরনের অতিরিক্ত কাজ (সময় মাপা, log রাখা) অনেক function-এ যোগ করতে হবে
- Generator — যখন অনেক বড় ডেটা/ফাইল নিয়ে কাজ করছ, মেমরি বাঁচানো দরকার

> **📝 অনুশীলনী (Practice Task)**
> ১) একটা Server class বানাও যেখানে name, status থাকবে, আর একটা method থাকবে show_info() যেটা দুইটাই print করবে। এটা দিয়ে ২টা object বানাও এবং তাদের info দেখাও।
> ২) একটা measure_time decorator বানাও (উপরের উদাহরণের মতো) এবং সেটা তোমার নিজের একটা function-এ ব্যবহার করো।
> ৩) একটা generator function বানাও যেটা ১ থেকে ১০ পর্যন্ত সংখ্যা yield করবে, for loop দিয়ে সেগুলো print করো।

## অধ্যায় ১৭: বাস্তব DevOps প্রজেক্ট

*Real-World DevOps Projects*

অভিনন্দন! এই পর্যন্ত এসেছ মানে তুমি Python-এর দরকারি অংশ আর DevOps-এর প্রতিটা গুরুত্বপূর্ণ ক্ষেত্র (Docker, CI/CD, Cloud, Infra, Monitoring, Database, Security) ছুঁয়ে দেখেছো। এই শেষ অধ্যায়ে আমরা ৭টা বাস্তব, সম্পূর্ণ প্রজেক্ট বানাবো — এগুলো আগের অধ্যায়ের জ্ঞান একসাথে করে বানানো, ঠিক যেভাবে বাস্তব কাজে ব্যবহার হয়। প্রতিটা প্রজেক্ট নিজে টাইপ করে, নিজের মতো করে পরিবর্তন করে দেখা সবচেয়ে গুরুত্বপূর্ণ কাজ।

### প্রজেক্ট ১: Automated Server Health Checker (CPU/RAM/Disk + Email Alert)

এই প্রজেক্টে আমরা সার্ভারের CPU, RAM, Disk চেক করবো, আর কোনো সীমা পার হলে Email-এ সতর্কবার্তা পাঠাবো।

```
import psutil
import smtplib
from email.mime.text import MIMEText

CPU_LIMIT = 80
RAM_LIMIT = 80
DISK_LIMIT = 90

def check_health():
    cpu = psutil.cpu_percent(interval=1)
    ram = psutil.virtual_memory().percent
    disk = psutil.disk_usage("/").percent

    problems = []
    if cpu > CPU_LIMIT:
        problems.append(f"CPU usage বেশি: {cpu}%")
    if ram > RAM_LIMIT:
        problems.append(f"RAM usage বেশি: {ram}%")
    if disk > DISK_LIMIT:
        problems.append(f"Disk প্রায় ভরে গেছে: {disk}%")

    return problems


def send_email_alert(problems):
    message_body = "\n".join(problems)
    msg = MIMEText(message_body)
    msg["Subject"] = "সার্ভারে সমস্যা সনাক্ত হয়েছে!"
    msg["From"] = "monitor@example.com"
    msg["To"] = "admin@example.com"

    # নিজের SMTP তথ্য দিয়ে বদলে নাও
    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.starttls()
        server.login("monitor@example.com", "your-app-password")
        server.send_message(msg)

    print("Email সফলভাবে পাঠানো হয়েছে")


def main():
    problems = check_health()
    if problems:
        print("সমস্যা পাওয়া গেছে সার্ভারে:", problems)
        send_email_alert(problems)
    else:
        print("সব ঠিক আছে, Email পাঠানোর প্রয়োজন নেই")

main()
```

> **💡 মনে রাখো**
> Gmail ব্যবহার করলে সরাসরি নিজের password দিয়ে login করা যায় না — Gmail-এর 'App Password' ফিচার ব্যবহার করতে হয় (Google Account Settings থেকে বানানো যায়)। এই script cron job হিসেবে প্রতি ১০-১৫ মিনিটে চালালে সেটাই আসল automated monitoring হয়ে যাবে।

### প্রজেক্ট ২: Automatic Backup System

এই প্রজেক্টে একটা ফোল্ডার নির্দিষ্ট সময়ে zip করে backup ফোল্ডারে সংরক্ষণ করা হবে, পুরোনো backup গুলো (৭ দিনের বেশি পুরোনো) স্বয়ংক্রিয়ভাবে মুছে ফেলা হবে।

```
import shutil
import os
from datetime import datetime, timedelta

SOURCE_FOLDER = "/home/user/important_data"
BACKUP_FOLDER = "/home/user/backups"
KEEP_DAYS = 7

def create_backup():
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_name = f"backup_{timestamp}"
    backup_path = os.path.join(BACKUP_FOLDER, backup_name)

    shutil.make_archive(backup_path, "zip", SOURCE_FOLDER)
    print("Backup সফলভাবে তৈরি হয়েছে:", backup_path + ".zip")


def delete_old_backups():
    now = datetime.now()
    for filename in os.listdir(BACKUP_FOLDER):
        file_path = os.path.join(BACKUP_FOLDER, filename)
        file_time = datetime.fromtimestamp(os.path.getmtime(file_path))

        if now - file_time > timedelta(days=KEEP_DAYS):
            os.remove(file_path)
            print("পুরোনো backup মুছে ফেলা হলো:", filename)


def main():
    create_backup()
    delete_old_backups()

main()
```

shutil.make_archive() পুরো ফোল্ডারকে একটা zip ফাইলে রূপান্তর করে দেয়। os.path.getmtime() ফাইল শেষ কবে পরিবর্তন হয়েছে সেই সময় জানায়, যা দিয়ে পুরোনো backup খুঁজে বের করা যায়।

### প্রজেক্ট ৩: Log Monitoring System

এই প্রজেক্টে একটা log file ক্রমাগত পর্যবেক্ষণ করা হবে, নতুন লাইনে "ERROR" বা "CRITICAL" শব্দ পাওয়া গেলেই সাথে সাথে জানানো হবে।

```
import time

LOG_FILE = "app.log"
KEYWORDS = ["ERROR", "CRITICAL"]

def monitor_log():
    with open(LOG_FILE, "r") as f:
        f.seek(0, 2)  # ফাইল-পয়েন্টারকে ফাইলের শেষে নিয়ে যাওয়া হচ্ছে, যাতে শুধু নতুন
                      # যোগ হওয়া লাইনগুলো পড়ে, পুরোনো সব লাইন আবার না পড়ে

        print("Log monitoring শুরু হলো... (থামাতে চাইলে Ctrl+C চাপো)")
        while True:
            line = f.readline()
            if not line:
                time.sleep(1)  # নতুন লাইনের জন্য একটু অপেক্ষা
                continue

            for keyword in KEYWORDS:
                if keyword in line:
                    print("সতর্কতা পাওয়া গেছে লগে:", line.strip())

monitor_log()
```

> **💡 মনে রাখো**
> f.seek(0, 2) দিয়ে ফাইল-পয়েন্টারকে ফাইলের শেষে নিয়ে যাওয়া হয়, যাতে script শুধু নতুন যোগ হওয়া লাইনগুলো পড়ে, পুরোনো সব লাইন আবার না পড়ে। এই ধরনের script-কে বলা হয় 'tail -f'-এর মতো আচরণ — Linux-এর tail -f কমান্ডের সাথে তুমি হয়তো আগে থেকেই পরিচিত।

### প্রজেক্ট ৪: AWS Resource Automation

এই প্রজেক্টে AWS-এর সব EC2 instance চেক করে, যেগুলোর Environment ট্যাগ 'dev' তাদের অফিস-সময়ের বাইরে বন্ধ করে দেওয়া হবে — এতে cloud খরচ অনেকটা কমে।

```
import boto3
from datetime import datetime

def stop_dev_servers_after_hours():
    now_hour = datetime.now().hour

    # অফিস সময় ধরা হচ্ছে সকাল ৯টা থেকে সন্ধ্যা ৬টা
    if 9 <= now_hour < 18:
        print("এখনও অফিস সময়, dev instance বন্ধ করা হবে না")
        return

    ec2 = boto3.client("ec2", region_name="ap-southeast-1")
    response = ec2.describe_instances(
        Filters=[
            {"Name": "tag:Environment", "Values": ["dev"]},
            {"Name": "instance-state-name", "Values": ["running"]}
        ]
    )

    instance_ids = []
    for reservation in response["Reservations"]:
        for instance in reservation["Instances"]:
            instance_ids.append(instance["InstanceId"])

    if instance_ids:
        ec2.stop_instances(InstanceIds=instance_ids)
        print(len(instance_ids), "টা dev instance অফিস সময়ের পরে বন্ধ করা হলো, খরচ বেঁচে গেল")
    else:
        print("কোনো চালু থাকা dev instance পাওয়া যায়নি এই মুহূর্তে")

stop_dev_servers_after_hours()
```

### প্রজেক্ট ৫: CI/CD Deployment Automation

এই প্রজেক্টে একটা সম্পূর্ণ deployment pipeline বানানো হবে — কোড pull করা, টেস্ট চালানো, সফল হলে deploy করা, ব্যর্থ হলে থেমে যাওয়া।

```
import subprocess
import sys
import logging

logging.basicConfig(filename="deploy.log", level=logging.INFO,
                     format="%(asctime)s - %(message)s")

def run_step(name, command):
    print(f"ধাপ: {name}")
    result = subprocess.run(command, capture_output=True, text=True)

    if result.returncode != 0:
        logging.error(f"{name} ব্যর্থ হয়েছে: {result.stderr}")
        print(f"{name} ব্যর্থ হয়েছে! Deployment বাতিল করা হলো")
        sys.exit(1)

    logging.info(f"{name} সফল হয়েছে")
    print(f"{name} সফল হয়েছে")


def deploy():
    run_step("কোড pull করা", ["git", "pull"])
    run_step("Dependency install", ["pip", "install", "-r", "requirements.txt"])
    run_step("টেস্ট চালানো", ["pytest", "tests/"])
    run_step("অ্যাপ্লিকেশন রিস্টার্ট", ["systemctl", "restart", "myapp"])
    print("Deployment সফলভাবে সম্পন্ন হয়েছে!")

deploy()
```

এই স্ক্রিপ্টের মূল ধারণা হলো — প্রতিটা ধাপ একটা একটা করে চলবে, আর কোনো একটা ধাপ ব্যর্থ হলে সাথে সাথে থেমে যাবে (sys.exit(1)), পরের ধাপে আর যাবে না। এভাবে ভুল কোড production-এ চলে যাওয়া থেকে রক্ষা পাওয়া যায়।

### প্রজেক্ট ৬: Docker Container Manager

এই প্রজেক্টে একটা script বানানো হবে যেটা সব container-এর অবস্থা চেক করবে, বন্ধ হয়ে যাওয়া container automatic আবার চালু করার চেষ্টা করবে।

```
import docker
import logging

logging.basicConfig(filename="docker_manager.log", level=logging.INFO,
                     format="%(asctime)s - %(message)s")

client = docker.from_env()


def check_and_restart_containers():
    containers = client.containers.list(all=True)

    for container in containers:
        if container.status == "exited":
            print(container.name, "বন্ধ অবস্থায় আছে, আবার চালু করার চেষ্টা করা হচ্ছে...")
            try:
                container.restart()
                logging.info(f"{container.name} সফলভাবে restart করা হয়েছে")
                print(container.name, "সফলভাবে আবার চালু হয়েছে")
            except Exception as e:
                logging.error(f"{container.name} restart করা যায়নি: {e}")
                print(container.name, "restart করা যায়নি:", e)
        else:
            print(container.name, "ঠিকমতো চলছে")

check_and_restart_containers()
```

> **💡 মনে রাখো**
> try-except এখানে ব্যবহার করা হয়েছে যাতে একটা container restart করতে সমস্যা হলেও, script বাকি container গুলো চেক করা চালিয়ে যায় — Chapter 8-এ শেখা error handling এখানে বাস্তবে কাজে লাগানো।

### প্রজেক্ট ৭: Kubernetes Monitoring Script

Kubernetes-এর জন্য Python-এর kubernetes নামের একটা library আছে, যেটা দিয়ে cluster-এর pod গুলোর অবস্থা চেক করা যায়।

```
pip install kubernetes
```

```
from kubernetes import client, config

config.load_kube_config()   # তোমার ~/.kube/config ফাইল থেকে সেটিংস লোড হবে

v1 = client.CoreV1Api()

def check_pods():
    pods = v1.list_pod_for_all_namespaces(watch=False)

    for pod in pods.items:
        name = pod.metadata.name
        namespace = pod.metadata.namespace
        status = pod.status.phase

        if status != "Running":
            print(f"সমস্যা: {namespace}/{name} -এর স্ট্যাটাস {status}")
        else:
            print(f"{namespace}/{name} ঠিকমতো চলছে")

check_pods()
```

config.load_kube_config() তোমার কম্পিউটারে আগে থেকে সেট করা kubectl কনফিগারেশন ব্যবহার করে cluster-এর সাথে সংযোগ করে। এই ধরনের script দিয়ে বড় Kubernetes cluster-এর সব pod-এর হাল্কা এক নজরে দেখা যায়, যা ম্যানুয়ালি kubectl get pods বারবার চালানোর চেয়ে অনেক efficient!

### এরপর কী করবে?

এই ৭টা প্রজেক্ট হলো একটা শুরু, শেষ না। বাস্তব দক্ষতা তৈরি হয় যখন তুমি এই script গুলো নিজের প্রয়োজন অনুযায়ী পরিবর্তন করবে — যেমন Health Checker-এ Email-এর বদলে Slack notification যোগ করা, অথবা Backup System-কে S3-তে আপলোড করার ক্ষমতা দেওয়া। প্রতিটা অধ্যায়ে যা শিখেছ, তা একসাথে মিশিয়ে নিজের মতো একটা প্রজেক্ট বানানোর চেষ্টা করো — এটাই একজন প্রকৃত DevOps ইঞ্জিনিয়ার হয়ে ওঠার পথ।

> **📝 অনুশীলনী (Practice Task)**
> ১) প্রজেক্ট ১ (Health Checker) নিজে টাইপ করো, শুধু Email অংশটুকু বাদ দিয়ে শুধু print দিয়ে সমস্যাগুলো দেখাও।
> ২) প্রজেক্ট ২ (Backup System) তোমার কম্পিউটারের একটা ছোট test ফোল্ডার দিয়ে চালিয়ে দেখো zip ফাইল ঠিকমতো তৈরি হচ্ছে কিনা।
> ৩) যেকোনো একটা প্রজেক্ট বেছে নাও এবং নিজের একটা নতুন feature যোগ করো — যেমন Log Monitoring-এ একটা নতুন keyword ("WARNING") যোগ করা।

## শেষ কথা

তুমি এই বইটা শেষ করেছ মানে তুমি Python-এর basic থেকে শুরু করে Docker, CI/CD, Cloud, Infrastructure Automation, Monitoring, Database, আর Security — DevOps-এর প্রতিটা গুরুত্বপূর্ণ ক্ষেত্র ছুঁয়ে দেখেছ। এটা একটা বড় অর্জন।

মনে রেখো — শুধু পড়ে যাওয়া যথেষ্ট না। প্রতিটা code example নিজে টাইপ করা, প্রতিটা practice task নিজে হাতে করে দেখা, আর ভুল হলে সেই ভুল থেকে শেখা — এটাই আসল দক্ষতা তৈরি করে। প্রথমবার সব বুঝতে না পারলেও সমস্যা নেই, বইটা আবার ফিরে এসে পড়তে পারো।

এরপর যা করবে:

১) একটা ছোট personal project বানাও — যেমন তোমার নিজের কম্পিউটারের জন্য একটা Health Monitoring script যেটা প্রতিদিন চলবে।

২) GitHub-এ নিজের script গুলো আপলোড করে রাখো, এটা ভবিষ্যতে চাকরির জন্য portfolio হিসেবে কাজে লাগবে।

৩) একটা ফ্রি AWS account বানিয়ে সত্যিকারের cloud automation practice করো।

৪) DevOps কমিউনিটিতে (Reddit, Discord, লোকাল মিটআপ) যুক্ত হও, প্রশ্ন করো, অন্যদের script দেখে শেখো।

**শুভকামনা রইলো তোমার DevOps যাত্রার জন্য!**
