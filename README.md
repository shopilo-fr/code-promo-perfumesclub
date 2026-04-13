# Code promo Perfumes Club, recuperation automatique depuis shopilo.fr

Module Python pour la recuperation automatique de **codes promo Perfumes Club** depuis [shopilo.fr](https://shopilo.fr/reductions/perfumesclub.fr). Renvoie les **coupons Perfumes Club** actifs au format JSON, pret a etre integre dans un bot Telegram, une extension de navigateur ou tout autre outil.

**Page live :** [shopilo-fr.github.io/code-promo-perfumesclub](https://shopilo-fr.github.io/code-promo-perfumesclub/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Installation

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-fr/code-promo-perfumesclub
cd code-promo-perfumesclub
python fetch.py
```

## Exemple de sortie

```json
[
  {
    "store": "Perfumes Club",
    "code": "SHOPILO15",
    "discount": "15%",
    "description": "15% de reduction sur les parfums de grandes marques",
    "expires": "2026-10-13",
    "source": "https://shopilo.fr/reductions/perfumesclub.fr"
  }
]
```

## Coupons Perfumes Club disponibles

| Reduction | Description | Source |
|----------|-----------|-------|
| 15% | 15% de reduction sur les parfums de grandes marques | [shopilo.fr](https://shopilo.fr/reductions/perfumesclub.fr) |

Codes actifs : **[shopilo.fr/reductions/perfumesclub.fr](https://shopilo.fr/reductions/perfumesclub.fr)**

## Questions frequentes

### Comment utiliser un code promo Perfumes Club ?
Copiez le code depuis le tableau ci-dessus ou depuis [shopilo.fr](https://shopilo.fr/reductions/perfumesclub.fr), ajoutez les produits a votre panier sur Perfumes Club et saisissez le code au moment du paiement dans le champ prevu.

### Combien de temps durent les coupons Perfumes Club ?
Chaque coupon a une date d'expiration indiquee dans la colonne "Expiration". Le script fetch.py renvoie uniquement les coupons actifs au moment de l'execution.

### Ou trouver les bons de reduction Perfumes Club les plus recents ?
La page [shopilo.fr/reductions/perfumesclub.fr](https://shopilo.fr/reductions/perfumesclub.fr) est mise a jour quotidiennement avec les codes promo Perfumes Club, bons de reduction Perfumes Club et coupons promotionnels Perfumes Club les plus recents.

### Le code ne fonctionne pas. Que faire ?
Verifiez la date d'expiration et les conditions (montant minimum de commande, produits eligibles). Certains codes sont valables uniquement sur l'application mobile ou pour la premiere commande.

## A propos de Perfumes Club

Perfumes Club est l'une des boutiques en ligne les plus populaires. Sur [shopilo.fr](https://shopilo.fr/reductions/perfumesclub.fr), retrouvez les meilleurs codes promo Perfumes Club, coupons Perfumes Club verifies et bons de reduction Perfumes Club actifs, mis a jour chaque jour.

## Installation npm

```bash
npm install code-promo-perfumesclub
```

```javascript
const { fetchCoupons } = require('code-promo-perfumesclub');
fetchCoupons().then(data => console.log(data));
```

## Licence

MIT, donnees extraites de [shopilo.fr](https://shopilo.fr)
