# DevOps aur Docker — Notes

## Class 2 | Images, Registry aur Container Commands

---

# 1. Teen lafz jo yaad rakhne hain

| Lafz | Matlab | Analogy |
|---|---|---|
| **Image** | Container banane ka template | **Recipe** |
| **Container** | Image se bana chalne wala instance | Recipe se bana **khana** |
| **Registry** | Jahan images store hoti hain (example: **Docker Hub**) | **Dukaan** jahan recipes milti hain |

## Image ka safar (3 steps)

**Registry → Image (apne PC par) → Running container**

| Step | Kaam |
|---|---|
| 1. **Pull** | Registry se image **download** karo |
| 2. **Keep** | Image tumhare PC par **save** rehti hai |
| 3. **Run** | Docker us image se **container start** karta hai |

> Ek image se **kai containers** bana sakte ho. Image ek hi rehti hai, har `docker run` naya container deta hai.

---

# 2. Docker Hub (Registry)

> **Docker Hub** = Docker ki public registry. Yahan se `docker pull` karte hain.

Search karne par (example: "Python") alag alag tarah ki images milti hain. Un par **badges** hote hain:

| Badge | Matlab |
|---|---|
| **Docker Official Image** | Docker ki tasdeeq shuda, curated image |
| **Verified Publisher** | Tasdeeq shuda company ki image |
| **Docker Hardened Image** | Security ke liye mazboot ki gayi image |
| **Sponsored OSS** | Docker ki sponsorship wale open-source projects |

## Image ke page par kya milta hai

- **Image ka naam** (jaise `python`, `circleci/python`) aur kaun publish karta hai.
- **Pulls ki tadad** (jaise 100M+, 1B+) aur **kab update hui**.
- **Tags** (versions) ki list.
- Seedha **`docker pull ...`** ka command.
- Image ka **size**.

> **Security angle:** Image chunne se pehle **publisher** aur **kab update hui** zaroor dekho. Official ya verified image rakho. Bohot purani image (saalon se update na hui) mein **purani vulnerabilities** ho sakti hain.

---

# 3. Image Commands

> Image ke naam ke baad `:` ke bad wala hissa **version** hota hai, ise **tag** kehte hain.

    docker pull nginx:alpine            # image download karo (tag: alpine)
    docker images                       # saari images ki list
    docker image ls                     # wahi list (naya tareeqa)
    docker history nginx:alpine         # image ki layers dikhao
    docker image inspect nginx:alpine   # image ki poori detail (JSON)
    docker rmi nginx:alpine             # image delete karo

| Command | Kya karta hai |
|---|---|
| `docker pull image:tag` | Registry se image download karta hai |
| `docker images` / `docker image ls` | Local images ki list |
| `docker history image:tag` | Image ki **layers** dikhata hai |
| `docker image inspect image:tag` | Image ki tafseeli maloomat |
| `docker rmi image:tag` | Local image **delete** karta hai |

## Pull karte waqt kya hota hai

    docker pull circleci/python:3.9-buster-node-browsers-legacy

- Image **kai layers** se bani hoti hai. Har layer ki apni ID hoti hai.
- Pull mein kuch layers **Downloading** hoti hain (progress bar ke saath), baaqi **Waiting** mein hoti hain. Wo apni baari ka intezar karti hain.
- Jab sab layers aa jayein to image tayyar hai.

> Tag na do to Docker khud **`latest`** tag leta hai.

---

# 4. `docker image ls` parhna

| Column | Matlab |
|---|---|
| **REPOSITORY** | Image ka naam (jaise `nginx`, `mongo`) |
| **TAG** | Version (jaise `latest`, `alpine`, `7`) |
| **IMAGE ID** | Image ki unique ID |
| **CREATED** | Image kab bani |
| **SIZE** | Image ka size |

- Ek hi naam ki kai images ho sakti hain, alag **tags** ke saath (jaise `nginx:latest` aur `nginx:alpine`).
- **`<none>`** wali images **untagged (dangling)** hoti hain: naya build aane par purani image ka naam/tag chala jata hai, image rah jati hai.

## Image ka size

| Image | Size |
|---|---|
| `busybox` | ~4.5 MB |
| `alpine` | ~8.4 MB |
| `nginx:alpine` | ~69 MB |
| `nginx:latest` | ~163 MB |
| `mongo:7` | ~874 MB |
| Python (CircleCI) image | ~1.1 GB |

**Muqabla:** poore Linux OS ka installer image (ISO) **GBs** mein hota hai (jaise Ubuntu Desktop ~5.9 GB, Kali Installer ~4.5 GB). Docker image **MBs** mein, kyunke usme sirf zaroori cheezein hoti hain aur kernel host ka istemal hota hai.

> **Yaad rakho:** `alpine` aur `busybox` bohot chhoti images hain. Chhoti image = tez download, kam storage, kam attack surface.

---

# 5. Layers aur Writable Layer

- Image **read-only layers** ka stack hoti hai (neeche se upar).
- Container chalne par un layers ke **upar ek writable (likhne wali) layer** judti hai.
- Container jo kuch likhta hai wo isi **writable layer** mein jata hai.
- **Container remove** karne par ye writable layer **delete** ho jati hai, is liye data chala jata hai. Image ki neeche wali layers wese hi rehti hain.

| Hissa | Haal |
|---|---|
| Image layers | **Read-only**, saare containers share karte hain |
| Writable layer | Har container ki **apni**, remove par delete |

> Data bachana ho to **volumes** use karo (Docker ke aage ke topics mein).

---

# 6. Container Commands

> Container ka safar: **create → run → stop → remove**

    docker run -d --name web nginx   # background mein, naam "web"
    docker ps                        # sirf running
    docker ps -a                     # sab (stopped bhi)
    docker stop web                  # roko
    docker start web                 # dobara chalao
    docker restart web               # restart
    docker rm -f web                 # remove (force)

| Command | Kya karta hai |
|---|---|
| `docker run -d --name web nginx` | `nginx` image se `web` naam ka container background mein chalata hai |
| `docker ps` | Chalte hue containers |
| `docker ps -a` | Saare containers |
| `docker stop web` | Container roko |
| `docker start web` | Roke hue container ko dobara chalao |
| `docker restart web` | Stop + start |
| `docker rm -f web` | Container **zabardasti** hata do (`-f` = force, chalta ho tab bhi) |

> `docker rm` (bina `-f`) sirf **stopped** container hatata hai. `-f` laga kar **running** container bhi hat jata hai.

## Container ko ID se start karna

    docker ps -a                     # container ID dekho
    docker start <container-id>      # us ID se start karo

Example: `busybox` ka container (command `sh`) `Exited (0)` tha. `docker start <id>` se dobara start kiya, aur ID wapas print hui.

## Exit codes (STATUS mein)

| Status | Matlab |
|---|---|
| `Exited (0)` | Theek tarah khatam hua |
| `Exited (130)` | Ctrl+C se interrupt hua |
| `Exited (255)` | Error ya unexpected tareeqe se band hua |

> `busybox` ka `sh` container foran `Exited (0)` ho jata hai, kyunke usme koi interactive terminal juda nahi hota aur shell ke paas karne ko kaam nahi hota.

---

# 7. Docker commands ka summary (Images vs Containers)

| Kaam | Image | Container |
|---|---|---|
| List | `docker images` | `docker ps` / `docker ps -a` |
| Download / Banana | `docker pull` | `docker run` |
| Roko / Chalao | — | `docker stop` / `docker start` |
| Detail | `docker image inspect` | `docker inspect` |
| Hatana | `docker rmi` | `docker rm` |

> `docker inspect <naam>` container, network (jaise `bridge`) wagera ki poori JSON detail dikhata hai. `bridge` Docker ka default network hai.

---

# 8. Security aur Safai

> **Security angle:**
> - `docker` group ke users ko **root jitni power** milti hai, is liye isme sirf **trusted users** daalo.
> - Sirf **trusted aur updated** images pull karo (official / verified publisher).
> - Purani images mein known vulnerabilities ho sakti hain, jab tak zaroorat na ho unhein mat rakho.

**Safai ke liye:**
- Kaam ke baad `docker rm` se band containers hatao.
- Bari ya faltu images `docker rmi` se delete karo, disk bachti hai.
- `<none>` wali purani images bhi saaf karo.

---

# Quick Revision

| Topic | One line |
|---|---|
| Image | Recipe / template |
| Container | Recipe se bana khana (chalta instance) |
| Registry | Images ki dukaan (Docker Hub) |
| Safar | Pull → Keep → Run |
| Tag | Image ka version (`nginx:alpine`) |
| Tag na do | `latest` mil jata hai |
| `docker pull` | Image download |
| `docker images` | Local images ki list |
| `docker history` | Image ki layers |
| `docker image inspect` | Image ki detail |
| `docker rmi` | Image delete |
| `<none>` image | Untagged / dangling image |
| Image layers | Read-only |
| Writable layer | Container ki apni, remove par delete |
| `docker run -d --name web nginx` | Background mein naam ke saath chalao |
| `docker rm -f` | Running container bhi hatao |
| `Exited (0)` / `(130)` / `(255)` | Theek / Ctrl+C / error |
| Image size | OS ISO = GBs, Docker image = MBs |
