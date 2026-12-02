# 🎯 DigitalOcean App Platform — Deploy Apps Easily from GitHub

**DigitalOcean App Platform** is a Platform-as-a-Service (PaaS): you give it a Git repo or a container image, and it builds,
deploys, runs and scales the app. HTTPS, zero-downtime deploys and logs come built in.

*Updated December 2026 (current control panel labels, pricing, app spec, `doctl`).*

---

## ✅ Features

* Deploy from **GitHub, GitLab, Bitbucket** or a container image (**DOCR, Docker Hub, GitHub Container Registry**)
* Static sites, Dockerfiles and buildpacks: Node.js, Python, PHP, Go, Ruby, Hugo, Jekyll, Gatsby, plain HTML…
* Component types: **web service**, **static site**, **worker**, **job**
* Automatic HTTPS for the default URL and custom domains (wildcards too)
* Autodeploy on `git push`, zero-downtime deploys
* Scaling: more containers / bigger instances (autoscaling on dedicated instances)
* Built-in logs, insights and alerts
* **Free tier: 3 static sites**

---

## 💰 Pricing (December 2026)

| What | Price | Includes |
| --- | --- | --- |
| Static-only app, first **3** apps | **$0** | 1 GiB outbound per app |
| Each extra static-only app | $3 / month | |
| Smallest container `apps-s-1vcpu-0.5gb` | **$5 / month** | 1 shared vCPU, 512 MiB RAM, 50 GiB outbound, no scaling |
| `apps-s-1vcpu-1gb` | $12 / month | 1 shared vCPU, 1 GiB, 150 GiB outbound |
| Smallest dedicated `apps-d-1vcpu-0.5gb` | $29 / month | 1 dedicated vCPU, 512 MiB, 100 GiB, manual + autoscaling |
| Dev database (PostgreSQL) | $7 / month | 512 MB |
| Outbound overage | $0.02 / GiB | inbound is free |

* Billed **per second** (1-minute minimum).
* An app with any service, worker or job is a **paid** app.
* Transfer allowances of all containers are pooled across the team; they don't roll over.
* The old **Basic / Professional** tiers are gone: you now pick a size per container.

Current prices: [digitalocean.com/pricing/app-platform](https://www.digitalocean.com/pricing/app-platform)

---

## 📦 Before you start

* Your code is pushed to **GitHub / GitLab / Bitbucket** (or an image is in a registry).
* A web service must listen on **`0.0.0.0`** and the port from `$PORT` / **8080** (the default *Public HTTP port*).
* No secrets in the repo — put them into environment variables (see below).

---

## 🚀 Deploy from the control panel

### 1️⃣ Create the app

1. Sign in at [cloud.digitalocean.com](https://cloud.digitalocean.com).
2. Click **Create** (top right) → **App Platform**.

### 2️⃣ Choose the source

* On **Create an app** pick **Git repository** (GitHub / GitLab / Bitbucket) or a **container image**.
* The first time, authorize DigitalOcean to read your repos.
* Choose the **repository** and **branch**.
* **Autodeploy** is on by default: every push to that branch redeploys. Uncheck it if you want manual deploys.
* For a monorepo, set the **Source directory**.
* Click **Next**.

### 3️⃣ Resource settings

App Platform detects the stack and fills in a table. Check / edit:

| Field | Example |
| --- | --- |
| **Resource type** | Web service / Static site / Worker / Job |
| **Instance size** | `apps-s-1vcpu-0.5gb` ($5) |
| **Containers** | 1 |
| **Build command** | `npm ci && npm run build` |
| **Run command** | `npm start` |
| **Output Directory** (static) | `dist` or `build` (empty = auto: `_static`, `dist`, `public`, `build`) |
| **Public HTTP port** | `8080` |
| **HTTP request routes** | `/` |

Need a database? In **Add a Database** choose **Create dev database** or **Attach DigitalOcean database**.

### 4️⃣ Environment variables

* Per component: in the resource table → **Environment variables**.
* For the whole app: **App-level environment variables** → **Edit** → **Add environment variable**.
* Tick **Encrypt** for tokens and passwords — the value is hidden afterwards.

### 5️⃣ Region and name

* **Choose a datacenter region** (not needed for static sites).
* **Choose a unique app name**, **Select a project**.
* Review the **Summary** → **Create App**.

✅ DigitalOcean clones the repo, builds, deploys and gives you a URL like:

```
https://your-app-xxxxx.ondigitalocean.app
```

HTTPS is already on.

---

## 🧾 Deploy as code: app spec + `doctl`

Everything from the panel can be described in a YAML **app spec** and kept in the repo
(any path — e.g. `.do/app.yaml`, you pass it to `doctl`). Examples are in [`examples/`](examples/).

**Static site** — [`examples/static-site.yaml`](examples/static-site.yaml):

```yaml
name: my-static-site
static_sites:
  - name: website
    github:
      repo: your-github-user/your-repo
      branch: main
      deploy_on_push: true
    environment_slug: html
    build_command: npm ci && npm run build
    output_dir: dist
```

**Node.js web service** — [`examples/node-service.yaml`](examples/node-service.yaml):

```yaml
name: my-node-api
region: fra
services:
  - name: api
    github:
      repo: your-github-user/your-repo
      branch: main
      deploy_on_push: true
    environment_slug: node-js
    build_command: npm ci
    run_command: npm start
    http_port: 8080
    instance_count: 1
    instance_size_slug: apps-s-1vcpu-0.5gb
    envs:
      - key: NODE_ENV
        value: production
        scope: RUN_TIME
      - key: API_TOKEN
        scope: RUN_TIME
        type: SECRET   # set the value in the panel, never commit it
```

`name`: 2–32 chars, lowercase letters, digits and `-`. `environment_slug`: `node-js`, `php`, `python`, `go`, `ruby`,
`ruby-on-rails`, `hugo`, `jekyll`, `gatsby`, `hexo`, `html`.

### `doctl` — the DigitalOcean CLI

```bash
# install: https://docs.digitalocean.com/reference/doctl/how-to/install/
doctl auth init                                   # paste a personal access token (API → Tokens)

doctl apps spec validate .do/app.yaml             # check the spec
doctl apps create --spec .do/app.yaml --wait      # create the app
doctl apps list                                   # app IDs and URLs
doctl apps update <app-id> --spec .do/app.yaml    # apply spec changes
doctl apps create-deployment <app-id>             # redeploy now
doctl apps create-deployment <app-id> --force-rebuild

doctl apps logs <app-id> api --type build         # build log of component "api"
doctl apps logs <app-id> api --type run --follow  # live runtime log
doctl apps spec get <app-id> > .do/app.yaml       # export the current spec from an app made in the panel
```

`--type`: `build`, `deploy`, `run`, `run_restarted`, `autoscale_event`.

---

## 🔄 Auto deploy on `git push`

With **Autodeploy** (`deploy_on_push: true`) every push to the branch rebuilds and redeploys the app.
The old version keeps serving until the new one is healthy. A failed build never replaces a working deploy.

---

## 🌍 Custom domain

### 📝 Add the domain

1. **Apps** → your app → **Networking** tab.
2. In **Domains** click **Add domain**.
3. Enter the domain (`mywebsite.com`, `app.mywebsite.com` or `*.mywebsite.com`).
4. Under **Management options** choose:
   * **We manage your domain** — DNS moves to DigitalOcean;
   * **You manage your domain** — DNS stays at your provider (Cloudflare, Namecheap, GoDaddy…).
5. Click **Add domain**.

### ⚙️ DNS records

**We manage your domain** — at the registrar set the nameservers:

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

**You manage your domain** — create the records shown in the panel:

| Domain | Type | Value |
| --- | --- | --- |
| `app.mywebsite.com`, `www` | CNAME | `your-app-xxxxx.ondigitalocean.app` (the alias from the panel) |
| `mywebsite.com` (root) | CNAME (with CNAME flattening, e.g. Cloudflare) | the same alias |
| `mywebsite.com` (root), provider without flattening | A | the IPs App Platform shows for the domain |
| `*.mywebsite.com` | CNAME `*` | the alias + TXT records from **Use TXT records to verify** |

⚠️ Notes:

* **Cloudflare:** add the record as **DNS only** (grey cloud) until the domain is *Active*, otherwise
  the certificate can't be issued.
* **CAA** records? Allow both `letsencrypt.org` and `pki.goog`.
* Domains with **DNSSEC** are not supported.
* DNS can take up to 72 h to propagate (usually minutes).

### 🔒 HTTPS

When DNS resolves, App Platform issues the certificate itself. In **Networking → Domains** the domain becomes **Active**.

To remove a domain: **Networking → Domains → … → Remove domain**. Remove all custom domains before deleting the app.

---

## ✅ Verify

```bash
curl -I https://mywebsite.com
curl -I https://www.mywebsite.com
```

Expect `HTTP/2 200` (or a redirect you configured) and a valid certificate.

---

## 🧩 Tips

* **Build fails?** `doctl apps logs <app-id> <component> --type build` or the **Activity** tab in the panel.
* **App starts but 502/timeout?** It probably listens on `localhost` or a different port — use `0.0.0.0:$PORT`.
* **Root ↔ www redirect:** add both domains and redirect in the app, or with a rule at your DNS provider (e.g. Cloudflare).
* **Free static sites** have only 1 GiB outbound — put Cloudflare in front of busy sites.
* Scale anytime in the resource settings: bigger **Instance size** or more **Containers**.
* Keep the spec in the repo and review changes like code; `doctl apps spec get` exports what you clicked together.

---

## 📚 More info

* App Platform docs: [docs.digitalocean.com/products/app-platform](https://docs.digitalocean.com/products/app-platform/)
* Create apps: [how-to/create-apps](https://docs.digitalocean.com/products/app-platform/how-to/create-apps/)
* App spec reference: [reference/app-spec](https://docs.digitalocean.com/products/app-platform/reference/app-spec/)
* Custom domains: [how-to/manage-domains](https://docs.digitalocean.com/products/app-platform/how-to/manage-domains/)
* `doctl apps`: [reference/doctl/reference/apps](https://docs.digitalocean.com/reference/doctl/reference/apps/)
* Pricing: [digitalocean.com/pricing/app-platform](https://www.digitalocean.com/pricing/app-platform)
