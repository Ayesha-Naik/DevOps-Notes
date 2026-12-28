# DevOps aur Docker — Notes

## Docker Fundamentals | Class 1

---

# 1. DevOps Roadmap

Sir ne whiteboard par DevOps seekhne ka order likha:

| # | Tool | Kaam (ek line) |
|---|---|---|
| 1 | **Docker** | App ko container mein pack karke chalana |
| 2 | **Git** | Code ka version control (local) |
| 3 | **GitHub** | Code ko online rakhna aur share karna |
| 4 | **GitHub Actions** | Automation (code push par test/build khud chale) |
| 5 | **Terraform** | Infrastructure ko code se banana (IaC) |
| 6 | **Kubernetes** | Bohot saare containers ko manage karna |

> Is class ka topic: **#1 Docker**. Baaqi tools baad mein ek ek karke aayenge.

---

# 2. Container vs Virtual Machine (VM)

| | **Virtual Machine (VM)** | **Docker Container** |
|---|---|---|
| Resources | Apni **fixed RAM, disk, GPU** (example: 4GB RAM, 20GB disk, 1GB graphics) | Fixed hissa reserve nahi hota, host se zaroorat ke mutabiq leta hai |
| Operating System | Poora **apna OS aur Kernel** | Apna alag kernel nahi, **host ka kernel share** karta hai |
| Weight | Bhaari | Halka |
| Start hone mein | Minutes | Seconds |
| Mein kya hota hai | Guest OS + kernel + apps | Sirf app aur uski dependencies |

**Analogy:**
- **VM** = alag poora ghar (apni deewarein, apni bijli, apna pani).
- **Container** = ek bari building ka alag flat (building ka dhancha aur bijli ka connection sab share karte hain, andar ka saaman apna).

> **Yaad rakho:** VM **hardware ko virtualize** karta hai. Container **OS ko virtualize** karta hai (kernel share).

---

# 3. Image aur Container

| | **Image** | **Container** |
|---|---|---|
| Kya hai | **Template** (blueprint) | Us template se bana **chalne wala instance** |
| Analogy | Recipe | Recipe se bana khana |
| Example | `nginx` image | `docker run nginx` se bana container |

> **Container** = image ka **runnable instance**. Har container ka apna process environment, filesystem view, network configuration aur isolation settings hoti hain.

## Container ke important facts

- Container **running, stopped, paused ya removed** ho sakta hai.
- Container **stop** karne se delete nahi hota, dobara **start** kar sakte ho.
- Container **remove** karne se uski **writable layer delete** ho jati hai. Jo data sirf wahan tha wo **chala jata hai**.
- Containers **replaceable** hone ke liye bane hain. Zaroori data **volumes ya external storage** mein rakho.
- Ek container mein kai processes chal sakte hain, lekin aam tareeqa hai: **ek container = ek main service**.

---

# 4. Pehla Container chalana

    # Nginx ko foreground mein chalao
    docker run nginx

    # Background (detached) mein chalao, naam ke saath
    docker run -d --name my-web nginx

    # Chalte hue containers dikhao
    docker ps

    # Saare containers dikhao (stopped bhi)
    docker ps -a

| Flag / Command | Matlab |
|---|---|
| `docker run nginx` | Container foreground mein chalta hai, **terminal block** ho jata hai (logs dikhte rehte hain) |
| `-d` | **Detached mode**: container background mein chalta hai, terminal wapas mil jata hai |
| `--name my-web` | Container ko **parhne layak naam** deta hai |
| `docker ps` | Sirf **running** containers |
| `docker ps -a` | **Sab** containers, stopped bhi |

> Agar `--name` na do to Docker khud random naam rakhta hai (jaise `nervous_rubin`, `cool_solomon`).

## Class mein jo output dikha (nginx foreground)

`docker run nginx` par logs aaye:
- Entrypoint scripts chali (configuration).
- Aakhir mein **"Configuration complete; ready for start up"**.
- Phir nginx ke **worker processes start** huay.

Matlab nginx tayyar tha aur terminal us ke logs mein phans gaya. Doosre terminal mein `docker ps` se dekha ja sakta hai.

---

# 5. Container Lifecycle

**Image → Create → Running → Stopped → Removed**

| Command | Kya karta hai |
|---|---|
| `docker run` | **Naya** container banata hai **aur start** bhi karta hai |
| `docker create` | Container **banata hai lekin start nahi** karta |
| `docker start` | **Pehle se bane, stopped** container ko start karta hai |
| `docker stop` | Main process ko **narmi se (gracefully)** band hone ko kehta hai, timeout ke baad **zabardasti** rok deta hai |
| `docker restart` | Maujooda container ko dobara chalata hai |
| `docker pause` / `unpause` | Container ke processes ko **freeze / dobara chalu** karta hai |
| `docker rm` | **Stopped** container ko **remove** karta hai |
| `docker kill` | **Kill signal** bhejta hai, container **foran** ruk jata hai |

## Example

    # Naam ke saath container banao aur chalao
    docker run -d --name site nginx

    # Roko
    docker stop site

## run vs start (sab se zaroori farq)

| | `docker run` | `docker start` |
|---|---|---|
| Container | **Naya** banta hai | **Purana** (pehle se bana) chalta hai |
| Image chahiye | Haan | Nahi |
| Har baar | Naya container | Wahi container, data bhi wahi |

## stop vs kill

| | `docker stop` | `docker kill` |
|---|---|---|
| Tareeqa | Pehle narmi se, phir zabardasti | Seedha foran |
| Kab | Normal band karna | Container atak gaya ho |

---

# 6. Terminal demo: `docker ps` aur `docker ps -a`

Sir ne ye sequence chalayi:

    docker ps                   # kuch nahi dikha (koi container chal nahi raha)
    docker ps -a                # saare containers (stopped bhi)
    docker stop <container-id>  # container roka
    docker start <container-id> # dobara chalaya

## `docker ps -a` ke columns

| Column | Matlab |
|---|---|
| **CONTAINER ID** | Container ki unique ID (chhota form) |
| **IMAGE** | Kis image se bana (jaise `nginx`) |
| **COMMAND** | Container start hote hi kaunsa command chala |
| **CREATED** | Kab bana |
| **STATUS** | Abhi ki halat (Up / Exited) |
| **PORTS** | Kaunsa port map hua |
| **NAMES** | Container ka naam |

## STATUS parhna

| Status | Matlab |
|---|---|
| `Up ...` | Chal raha hai |
| `Exited (0)` | **Theek tarah** band hua (koi error nahi) |
| `Exited (130)` | **Ctrl+C se interrupt** ho kar band hua |

> **Dhyan:** `docker ps` mein sirf **running** dikhte hain. Container band ho jaye to wo gayab nahi hota, `docker ps -a` mein dikhta hai.
> Container ko `stop` / `start` kar sakte ho **ID** se ya **naam** se.

---

# 7. Security aur Safai

> **Security angle:** Container ke andar chalne wali app host se **isolated** hoti hai, lekin kernel **share** hota hai. Isi liye container ko VM jitna strongly isolated nahi mana jata. Sirf trusted images chalao.

- Bahut saare band containers (`Exited`) system mein jamaa hote rehte hain. Kaam khatam hone par `docker rm` se saaf karo.
- Container ke andar rakha data remove hone par chala jata hai, isliye important data **volumes** mein rakho.

---

# Quick Revision

| Topic | One line |
|---|---|
| DevOps order | Docker → Git → GitHub → GitHub Actions → Terraform → Kubernetes |
| VM | Apna poora OS aur kernel, fixed RAM/disk, bhaari |
| Container | Host ka kernel share, halka, seconds mein start |
| Image | Template (recipe) |
| Container | Image ka chalne wala instance |
| `docker run` | Naya container banao + start |
| `docker create` | Sirf banao, start nahi |
| `docker start` | Purana stopped container chalao |
| `docker stop` | Narmi se roko |
| `docker kill` | Foran roko |
| `docker rm` | Stopped container hatao |
| `docker ps` | Sirf running dikhata hai |
| `docker ps -a` | Saare containers (stopped bhi) |
| `-d` | Background mein chalao |
| `--name` | Container ko naam do |
| Lifecycle | Image → Create → Running → Stopped → Removed |
| Container hatane par | Writable layer ka data gaya, volumes use karo |
