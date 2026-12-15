# Assistant ALPHAIOS

Agent Mistral (Agents SDK) : assistant opérationnel, commercial et éditorial du cabinet
ALPHAIOS (Cybersécurité & OSINT, Sochaux) pour Claude Vincent.

## Fonctions

1. **Prospection & relation client B2B** : e-mails de premier contact, relances courtes, scripts d'appel.
2. **Vulgarisation & rapports d'audit** : constats techniques traduits pour un dirigeant non-technicien.
3. **Communication & contenu** : publications Google Business Profile, LinkedIn, forum DarkFiber.

Modèle : `mistral-medium-latest` · Connecteur : recherche web (`WebSearch`).

## Usage

```bash
# Localement
uv run agents chat assistant-alphaios

# Déployé
mistral agents chat assistant-alphaios
```

## Déploiement

```bash
git push
mistral agents deploy
```
