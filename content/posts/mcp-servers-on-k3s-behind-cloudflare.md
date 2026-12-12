---
title: "Running my MCP servers for Claude on a k3s homelab"
date: 2026-12-11
stack: [k3s, ArgoCD, MCP, Contabo]
cost: "€9.10 / month"
pitch: "Always on MCP servers for Claude, on one small VPS. k3s, ArgoCD, everything in git."
diagram: "img/mcp-homelab/argocd-garmin-mcp.png"
draft: false
author: Ivan Gjakovikj
description: "Two dead laptop drives later, my homelab moved to a €9 VPS running k3s and ArgoCD. It runs my MCP servers for Claude, budgeting apps and scraping automation, all from git. Plus why I didn't just use Cloudflare Containers."
tags: [kubernetes, k3s, argocd, gitops, homelab, mcp, cloudflare, claude]
---

# Running my MCP servers for Claude on a k3s homelab

**TL;DR**

- My homelab used to be k3s on repurposed laptops. Two dead drives later, it's k3s on a €9.10 a month Contabo VPS, managed entirely from git with ArgoCD.
- The platform layer gives every app DNS, TLS and encrypted secrets for free. Adding something new is a folder and a push.
- It runs my MCP servers for Claude, budgeting apps and scraping automation. The MCP servers sit behind a Cloudflare MCP Server Portal. Cloudflare Containers could run one of them with less work. It can't be my homelab.

I started my homelab in November 2025 on a couple of old laptops. It's where my Kubernetes obsession really started.

Then an SSD died and took the whole cluster with it. I rebuilt it. Then another laptop drive died. By November 2026 I didn't have a homelab at all.

So I stopped trying to keep old hardware alive and rented some.

## The box

Contabo Cloud VPS 6. 6 vCPU, 12 GB RAM, 100 GB NVMe, Ubuntu 24.04, about €9.10 a month.

- **No hardware to babysit.** If a disk dies, that's Contabo's problem.
- **Always on.** Up when I'm at the gym, on a trip, or asleep.
- **A public IP.** No port forwarding on my home router, no dynamic DNS hacks.

Hetzner's shared plans showed as unavailable when I looked, and Contabo wins on specs per euro anyway. The tradeoff is slower shared disk and CPU. For a homelab that's fine.

## The platform layer

This is the part that makes it a lab and not just a server. I install the boring stuff once, and every app I add later gets it for free.

k3s first. Then ArgoCD with an app of apps pointing at a private repo. After that, nothing gets installed by hand. Everything goes in through git.

- **cert-manager** issues Let's Encrypt certificates with DNS01 against Cloudflare. Port 80 never has to open.
- **ExternalDNS** writes records into Cloudflare in upsert only mode, so it can't touch records it didn't create. My blog lives on the same zone, so this one mattered.
- **Sealed Secrets** lets encrypted secrets live in the repo.
- **Traefik** ships with k3s and handles ingress.

```text
vps-gitops/
├── argocd/
│   ├── platform/     # Applications for cert-manager, external-dns, sealed-secrets
│   └── workloads/    # one Application per workload
├── platform/         # values for the platform charts
└── apps/             # one folder per workload, mostly Helm charts
```

The contract for a new workload is short. A chart in `apps/`, an ArgoCD Application in `argocd/workloads/`, an Ingress with a hostname, and a SealedSecret if it needs one. Push, and ArgoCD deploys it, ExternalDNS creates the record, cert-manager issues the certificate.

The firewall is just as boring. The Contabo firewall drops everything by default. Port 443 is open only to Cloudflare's published IPv4 ranges. SSH is open only from my ISP's range. 80 and 6443 are closed. Nothing on the internet talks to the cluster directly. It has to come through Cloudflare's proxy.

## What runs on it

Mostly MCP servers, so Claude can do things for me instead of just talking about them. A Kubernetes MCP, a Garmin MCP, and a handful of others for everyday tasks. Next to them, my budgeting applications and some scraping automation.

All of it follows the same contract. I'll use the Garmin one as the example, because it has the most moving parts.

## Example: the Garmin MCP server

I used a community MCP, [Taxuspt/garmin_mcp](https://github.com/Taxuspt/garmin_mcp). MIT licensed, Python, a huge tool list, and it looked safe when I went through it. It already speaks streamable HTTP with a bearer token check built in.

There's no Helm chart upstream, just a Dockerfile and a compose file. I don't trust prebuilt images I didn't build, so I wrote my own chart and the pod installs one pinned commit directly at startup.

```yaml
command:
  - sh
  - -c
  - >-
    pip install --no-cache-dir --target /deps
    https://github.com/Taxuspt/garmin_mcp/archive/{{ .Values.commit }}.tar.gz
    && PYTHONPATH=/deps exec python -m garmin_mcp
```

That costs about 20 seconds on every start. An image built in CI is the proper version. For one pod, I'll take the 20 seconds.

The whole chart is driven by a small `values.yaml`.

```yaml
image: python:3.12-slim
commit: 8358db9d56a519317652468096f88cf0877d0988   # pinned and reviewed

host: garmin-mcp.example.com
clusterIssuer: letsencrypt-prod

toolProfile: all           # narrower option: workouts,minimal,training
timezone: Europe/Skopje

tokenSecretName: garmin-mcp-token
storage: 1Gi
```

And these are the env vars that matter.

```yaml
- name: GARMIN_MCP_TRANSPORT
  value: streamable-http
- name: GARMIN_MCP_HOST
  value: 0.0.0.0              # non loopback, so the bearer token is required
- name: GARMIN_MCP_STATELESS_HTTP
  value: "true"
- name: GARMINTOKENS
  value: /data/tokens         # on a PVC, survives restarts
- name: GARMIN_MCP_HTTP_TOKEN
  valueFrom:
    secretKeyRef:
      name: garmin-mcp-token  # from a SealedSecret in the chart
      key: token
```

The two probes do real work here. `/healthz` says the process is alive. `/readyz` returns 503 until the Garmin login succeeds. So "Running but not Ready" means exactly one thing. Go log in.

Once it's pushed, this is everything ArgoCD creates for it. The deployment, the service, the PVC for tokens, the SealedSecret that unseals into the bearer token, and the ingress with its certificate.

![The garmin-mcp application in ArgoCD, synced and healthy, with its PVC, service, deployment, SealedSecret and ingress with a TLS certificate](/img/mcp-homelab/argocd-garmin-mcp.png)

The login is interactive. Email, password, MFA code. So it runs in my own terminal, inside the pod.

```bash
kubectl exec -it -n garmin-mcp deploy/garmin-mcp -- \
  env PYTHONPATH=/deps python -m garmin_mcp.auth_cli

kubectl -n garmin-mcp rollout restart deploy/garmin-mcp
```

The first two login methods came back with a 429. Garmin rate limits datacenter IPs. A fallback method went through, the tokens landed on the PVC, and they're good for about six months. When they refresh, the refresh comes from the VPS IP too, so if that ever gets a 429 I log in again. Don't retry a failed login in a loop. It just makes the block last longer.

With every profile on, the server exposes 159 tools, including `delete_activity`, weigh ins and gear changes. Every tool description lands in Claude's context, so if it starts picking the wrong tool, narrow the profile. If you go with `all` like I did, set the write and delete tools to ask before running in Claude's connector permissions.

## The front door

Every MCP server on the box goes through one door. A Cloudflare MCP Server Portal.

Claude's custom connectors are built around OAuth. My servers check a static bearer token. The portal sits in between and speaks both.

1. Claude connects to the portal URL and gets an OAuth challenge.
2. I log in through Cloudflare Access with a one time PIN to my email.
3. The portal forwards tool calls to the right server with its bearer token as a custom header.

Claude never sees the bearer. The bearer only exists in the cluster and in Cloudflare. And the cluster only accepts 443 from Cloudflare anyway.

The nice part for a homelab is that it's one connector in Claude no matter how many servers sit behind it. A new MCP server is a new entry in the portal, and its tools show up in the same connector, on the web and in the phone app.

Setup is all dashboard clicks. Add the server with its full URL and **Custom headers** auth (`Authorization: Bearer <token>`). Attach an Access policy to it. Add it to the portal. Access policies are default deny, so the server needs its own Allow policy, not just the portal.

![The Cloudflare MCP Servers page showing garmin-mcp as Ready with 159 tools](/img/mcp-homelab/cloudflare-mcp-servers.png)

On the Claude side it's a single custom connector pointing at the portal. The Garmin tools show up prefixed with the server ID, next to the portal's own tools for switching servers on and off.

![The Claude custom connector for the portal, connected, with read-only, write/delete and portal tools listed](/img/mcp-homelab/claude-connector.png)

## Why not Cloudflare Containers?

Someone asked this the day I posted about the setup, and it's a fair question.

Cloudflare Containers went GA in April 2026. They run any Docker image, Docker Hub included, sit behind a Worker and scale to zero. Billing is per 10 ms of active runtime on top of the $5 a month Workers Paid plan, which includes 25 GiB hours of memory and 375 vCPU minutes a month. The smallest instance is 1/16 vCPU with 256 MiB. It also fits the portal nicely, since Cloudflare's Managed OAuth for portal servers works with a `workers.dev` subdomain.

If all I wanted was one MCP server, that's probably the better call. No VPS, no firewall, no cert-manager.

But I didn't want one MCP server. I wanted my homelab back.

- **It's a lab.** I want to run anything. MCP servers, but also databases, dashboards, cron jobs, operators I'm testing, things I'll delete next week. Containers is built for request driven workloads behind a Worker. A homelab is a place to try whatever I'm curious about.
- **It's Kubernetes.** I do this for a living. Every hour on this cluster is practice for work. ArgoCD, Helm, sealed secrets, ingress, storage. None of that gets exercised on Containers.
- **State is free.** Garmin needs its tokens to survive restarts. On k3s that's a PVC. On a container that scales to zero, it's glue code.
- **Interactive stuff just works.** Garmin's login needs MFA. On k3s I `kubectl exec` in and type. Anything else that needs a shell, same story.
- **The cost is flat.** €9.10 a month whether I run one workload or fifteen. The next thing I add costs nothing extra.

So my rule is simple. A single stateless service I just want to exist somewhere can go on Cloudflare Containers. Everything else goes in the lab.

## Where it landed

I'm at the gym between sets, and I ask Claude on my phone if I should add weight on the next set. It pulls my last few strength sessions from Garmin, looks at the sets and weights, and tells me whether it's time for progressive overload or another week at the same load. No desktop involved, no laptop drive to die.

Or I just ask how my last run went.

![Claude answering "How was my last run?" using the Garmin MCP through the portal, with distance, pace, heart rate and zone breakdown](/img/mcp-homelab/claude-last-run.png)

The VPS has 12 GB of RAM and everything on it so far uses a fraction of that. Homelab v3 has plenty of room.

*Building your own homelab, or stuck on the portal setup? Find me on LinkedIn or GitHub.*

Related: [Three ways to deploy Helm charts on Kubernetes, and when each one breaks](https://www.balkandevops.com/posts/helm-deployment-patterns/)
