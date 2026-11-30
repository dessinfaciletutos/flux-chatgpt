# Flux produits ChatGPT — Dessin Facile Tutos

Copie automatique, chaque nuit, des flux produits des 10 sites Dessin Facile Tutos
(une langue par site), pour les fiches ChatGPT Business.

- Sources : `sources.txt` (une ligne par langue : code + adresse du flux sur le site).
- Robot : `.github/workflows/copie-flux.yml` (tous les jours vers 20 h 45, heure de Paris, avant l'import ChatGPT de 1 h).
- Fichiers servis : `https://dessinfaciletutos.github.io/flux-chatgpt/flux/feed-<langue>.csv`
  (fr, en, es, de, it, pt, nl, sv, pl, ja).
- Dernière copie : `flux/derniere-copie.txt` (date + nombre de lignes par langue).

Si un site ne répond pas, l'ancien fichier de cette langue est gardé tel quel.
