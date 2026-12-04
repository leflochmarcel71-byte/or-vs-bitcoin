# Or vs Bitcoin : le Bitcoin est-il vraiment de « l'or numérique » ?

Ses défenseurs présentent souvent le Bitcoin comme de « l'or numérique » : une réserve de valeur rare, hors du système financier, censée protéger quand les marchés chutent. Ce projet teste cette idée avec 5 ans de données (fin 2021 → fin 2026) en comparant le Bitcoin à l'or, avec le S&P 500 en référence.

![Graphique](chart.png)

## Univers comparé

| Ticker | Quoi |
|---|---|
| GLD | SPDR Gold Shares : l'or physique |
| BTCC.U | Purpose Bitcoin ETF (coté à Toronto, en dollars), qui détient de vrais bitcoins |
| SPY | S&P 500, la référence |

## Résultats (déc. 2021 → déc. 2026, clôtures mensuelles)

| Ticker | Groupe | Perf. totale | Perf. annualisée | Volatilité ann. | Rendement/risque | Pire baisse |
|:--|:--|:--|:--|:--|--:|:--|
| GLD | Or | +100.5% | +14.9% | 17.9% | 0.83 | -31.3% |
| SPY | Marché | +55.6% | +9.2% | 15.6% | 0.59 | -24.8% |
| BTCC.U | Bitcoin | +4.8% | +0.9% | 56.9% | 0.02 | -64.8% |

| Corrélation mensuelle | Or | Actions |
|---|--:|--:|
| **Bitcoin** | 0,21 | **0,53** |

## Le test : le Bitcoin se comporte-t-il comme l'or ?

**1. Quand la bourse chute, non.** Sur les 11 mois où le S&P 500 a perdu plus de 3 %, l'or a reculé en moyenne de 1,7 %, et le Bitcoin de **12,1 %**, soit deux fois plus que les actions elles-mêmes (−6 %).

**2. Pendant la crise de 2022, non plus.** L'or finit l'année quasi stable (−1 %), les actions perdent 19 % et le Bitcoin **65 %**. Le refuge a été l'or.

**3. Il suit les actions, pas l'or.** Le Bitcoin est bien plus corrélé au S&P 500 (0,53) qu'à l'or (0,21). Dans les faits, il se comporte comme un actif tech à fort effet de levier, pas comme une valeur refuge.

**4. Sa volatilité est d'une autre catégorie** : 57 % par an, plus de trois fois celle de l'or. Il a perdu 40 % en un seul mois (juin 2022), et il est aujourd'hui à −57 % de son sommet de juillet 2025.

**5. Sur 5 ans, l'or a doublé et le Bitcoin a fait du surplace** (+5 %), malgré des phases spectaculaires : près de ×7 entre fin 2022 et mi-2025.

**Conclusion :** sur cette période, « l'or numérique » n'a joué aucun des rôles de l'or. Le Bitcoin peut rapporter énormément, mais comme un actif risqué, pas comme une protection.

## Lancer l'analyse

```bash
pip install -r requirements.txt
python benchmark.py        # tableau, corrélations, régénère chart.png
python benchmark.py --md   # tableau au format Markdown
```

## Méthode et limites

- Données : clôtures mensuelles Interactive Brokers (`data/prices_monthly.csv`). Le cours du Bitcoin vient d'un ETF qui détient des bitcoins physiques : il suit le prix, moins ses frais annuels.
- **Le point de départ est défavorable au Bitcoin** : décembre 2021, c'était juste après son record de novembre 2021. Partir d'une autre date (par exemple fin 2022) donnerait un résultat très différent. C'est la principale limite de ce projet.
- Une seule période de 5 ans, et un seul ETF Bitcoin. **Ce n'est pas un conseil d'investissement.**

## Pistes d'amélioration

- Refaire l'analyse avec plusieurs dates de départ (fenêtres glissantes) pour neutraliser l'effet du point d'entrée
- Ajouter l'or et le Bitcoin en euros, pour un investisseur européen
