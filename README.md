# 🏴 Pwneglyph — Writeups

Writeups publics de la team **Pwneglyph** sur les CTF qu'on joue (CTFtime, HTB, THM, et autres).
On partage notre démarche, pas juste le flag : l'idée c'est de comprendre et de transmettre.

🔗 Team : [pwneglyph.fr](https://pwneglyph.fr) · Plateforme : [pwne.fr](https://pwne.fr)

---

## 📜 Règles de publication

**Rien n'entre dans ce repo tant que ce n'est pas validé pour publication.** Avant de push un writeup, on vérifie les 3 points :

1. **CTF terminé.** On ne publie jamais le writeup d'un challenge pendant que l'event tourne encore (= triche, risque de disqualification). Pendant un CTF actif, les notes restent dans le repo privé / gist secret.
2. **Box HTB/THM.** On ne publie que les machines **retired**. Un writeup de box **active** est interdit par les règles de la plateforme — on attend qu'elle soit retirée.
3. **Scrub avant push.** Aucun secret, token, credential, ni infra de nos propres projets (plateforme, VPS) ne doit traîner dans un writeup.

---

## ✍️ Format d'un writeup

On garde le format simple de la team :

```
# [Nom du CTF] — [Nom du chall] · [Catégorie]

**Le but :** ce qu'il fallait faire

**La faille / l'astuce :** le déclic qui débloque

**Les étapes :** comment on y est arrivé (commandes, payloads)

**Le flag :** (optionnel)
```

Pas de pavé inutile : clair, direct, reproductible. Si quelqu'un lit ton writeup, il doit pouvoir refaire le challenge.

---

## 📁 Arborescence

Un dossier par CTF, et dedans un sous-dossier par challenge (le writeup + ses pièces jointes ensemble) :

```
writeups/
├── NomDuCTF-2026/
│   ├── web-nom-du-chall/
│   │   ├── README.md        # le writeup
│   │   └── assets/          # captures, scripts, fichiers
│   └── pwn-autre-chall/
│       └── README.md
└── AutreCTF-2026/
    └── ...
```

Nouveau CTF = nouveau dossier.

---

## 🤝 Workflow

1. Pendant l'event → notes brutes + repo privé / gist secret
2. CTF clos → on met au propre au format ci-dessus
3. Scrub + check des 3 règles
4. Push dans le bon dossier
5. (Optionnel) version courte à coller sur le Discord de la team

---

*On est là pour apprendre et kiffer. Un writeup honnête vaut mieux qu'un writeup qui fait semblant.* 🔥