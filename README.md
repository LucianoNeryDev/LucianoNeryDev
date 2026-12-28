<!--
  you opened the source. good instinct.
  echo eW91IHJlYWQgdGhlIHNvdXJjZSwgc28geW91J3JlIG15IGtpbmQgb2YgY2xpZW50LiBzYXkgaGk6IGh0dHBzOi8vbHVjaWFub25lcnkuZGV2L2NvbnRhY3Q= | base64 -d
-->

<a href="https://lucianonery.dev"><img src="https://lucianonery.dev/gh/terminal.svg" width="100%" alt="A terminal: neofetch prints a pixel portrait of Luciano Nery next to role software engineer, focus infrastructure and electronics, then the three latest posts from lucianonery.dev/blog and live contribution numbers from git.lucianonery.dev."></a>

**Luciano Nery**, software engineer in Brescia, Italy. I work on backend
services, infrastructure and systems: Linux, networking, Nomad and Ansible
fleets, and the full-stack applications that run on them.

Available for freelance work, remote across the EU: a new site, an app, or
changes to one you already have.
[Tell me about your project](https://lucianonery.dev/contact).

[Website](https://lucianonery.dev) ·
[CV (PDF)](https://lucianonery.dev/cv/luciano-nery-cv-en.pdf) ·
[LinkedIn](https://linkedin.com/in/lucianonerydev) ·
[Forgejo](https://git.lucianonery.dev/LucianoNeryDev) ·
[Contact](https://lucianonery.dev/contact)

**Where the code lives.** My development happens on a self-hosted Forgejo
instance at [git.lucianonery.dev](https://git.lucianonery.dev/LucianoNeryDev):
issues, pull requests, protected branches and the production pipelines are
there. GitHub receives a mirror of the public repositories, and where a repository
carries a GitHub workflow it runs there without any secrets. Part of the work is done by agents and the graph counts mirrored commits too,
so read the counts as volume, not authorship.

## Selected projects

| Project | What it is |
| --- | --- |
| [nomad-platform](https://github.com/LucianoNeryDev/nomad-platform) | Ansible, Headscale and Nomad for a small multi-provider fleet: mTLS and ACLs, health-gated deploys, deny-by-default private network, age-encrypted backups. |
| [scrollfilm](https://github.com/LucianoNeryDev/scrollfilm) | A film you scrub with the scroll. H.264 decoded with WebCodecs around the playhead and drawn with WebGL, aimed at cheap phones. npm package. |
| [openagency-social](https://github.com/LucianoNeryDev/openagency-social) | Banditore: a self-hosted, multi-tenant social media publishing engine with a job queue, retries and the official Meta and YouTube APIs. |
| [fatturapa](https://github.com/LucianoNeryDev/fatturapa) | Builds and validates Italian electronic invoices (FatturaPA FPR12) from integer cents. Zero runtime dependencies, TypeScript. |
| [web-framework-bench](https://github.com/LucianoNeryDev/web-framework-bench) | The same developer blog built in 13 web stacks (24 configurations) and measured the same way on two cloud VMs. |
| [t3-fleet-dashboard](https://github.com/LucianoNeryDev/t3-fleet-dashboard) | Unofficial native GTK4 monitor for T3 Code hosts, agents and resources. |

More, including client work and write-ups with their trade-offs, at
[lucianonery.dev/projects](https://lucianonery.dev/projects) and
[lucianonery.dev/blog](https://lucianonery.dev/blog).

## Stack

```text
languages  TypeScript, Python, Go, SQL, Bash
web        Vue, Nuxt, Node.js, FastAPI, PostgreSQL, Vitest
infra      Nomad, Ansible, Docker, Headscale, nginx, Cloudflare
delivery   Forgejo Actions, GitHub Actions, gitleaks, staging before production
security   SSH hardening, signed commits, deny-by-default ACLs, Strix
```

## Verify who I am

My commits are signed and my keys are published on my own domain.

<details>
<summary>GPG and SSH public keys</summary>

```text
$ gpg --fingerprint luciano@lucianonery.dev
pub   rsa3072 2026-08-21 [SC] [expires: 2028-08-20]
      F34A 727E EDFF EA80 D1DB  9A85 A868 EF09 39B0 249C
uid   Luciano Nery <luciano@lucianonery.dev>

$ ssh-keygen -lf luciano.pub
256 SHA256:cWQ9iNfWodjbQOtkMy1elU8f9RE9KbbPkdl2MnLZgPU luciano@lucianonery.dev (ED25519)
```

Import the GPG key: `curl -sL https://lucianonery.dev/key.asc | gpg --import`  
SSH public key: <https://lucianonery.dev/ssh.pub>

</details>

I reply the same day at [lucianonery.dev/contact](https://lucianonery.dev/contact).
The whole site is also readable as text: `curl -sL lucianonery.dev`.

<!-- gur sbetr vf gur erny bar: tvg.yhpvnabarel.qri -->
