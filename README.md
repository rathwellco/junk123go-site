# junk123go-site

Site web pour **Junk123Go** — service de débarras (junk removal) Ottawa-Gatineau.
Domaine : [junk123go.com](https://junk123go.com)

---

## Status

**Phase 0 — page temporaire brandée** (one-pager pré-lancement)

La page actuelle (`index.html`) est un mini-site fonctionnel qui présente la brand, les services, les piliers et capte les leads par téléphone et courriel.

---

## Stack actuelle

- **Single-file HTML** — aucun build, aucune dépendance backend
- **Google Fonts** : Bebas Neue + Montserrat (chargés via CDN)
- **Hébergement** : Cloudflare Pages (à connecter)
- **Domaine** : junk123go.com

À terme, ce repo deviendra le site complet (probablement **Astro + Tailwind** basé sur [starter-service-site](https://github.com/rathwellco/starter-service-site)).

---

## Brand (résumé)

| Élément | Valeur |
|---------|--------|
| Couleurs | `#8CC63F` vert · `#111111` noir · `#333333` · `#D9D9D9` · `#FF6A00` |
| Typo | Bebas Neue (titres) + Montserrat (body) |
| Tagline | "Fast. Clean. Reliable. / Rapide. Propre. Fiable." |
| Langues | FR + EN systématique |

Détails complets : `clients/junk123go/02_brand/brand-identity.md` dans le repo `clients/`.

---

## Déploiement Cloudflare Pages

1. Aller sur Cloudflare Pages → **Create a project** → **Connect to Git**
2. Sélectionner `rathwellco/junk123go-site`
3. Build settings :
   - Framework preset : **None**
   - Build command : *(laisser vide)*
   - Build output directory : `/` (ou `./`)
4. Deploy
5. Custom domain : ajouter `junk123go.com` + `www.junk123go.com` (DNS à pointer vers Cloudflare)

Chaque push sur `main` redéploie automatiquement.

---

## Contacts brand

- **Owner** : Stéphane Tully
- **Phone** : 819-743-6427
- **Email** : info@junk123go.com

---

## Édition rapide

Pour modifier la page :
1. Cloner ce repo ou éditer directement via GitHub web
2. Modifier `index.html`
3. Commit + push → auto-deploy via Cloudflare Pages

---

© Junk123Go — Groupe Rathwell Inc.
