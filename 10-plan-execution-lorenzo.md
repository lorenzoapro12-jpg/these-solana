# Thèse Solana 2030+ — Plan d'Exécution Lorenzo

> **Document personnel** | 6 Juin 2026
> Basé sur la thèse Pro (08b) — adapté à la position réelle

---

## 1. Position Actuelle

| Composante | Valeur | Prix moyen estimé | Perte latente |
|---|---|---|---|
| SOL (spot + exposé via bNSOL) | 45,5% du patrimoine | ~$120-140 | −46 à −54% |
| BTC | 19,5% | ~$78-85K | −22 à −28% |
| PEA (ETF Monde) | 25% | — | — |
| CTO | 10% | — | — |

| Collatéral | Crédit USDC | LTV | Liquidation SOL |
|---|---|---|---|
| ~40-41 bNSOL (~$2 860) | $1 666 | 58% | ~$50-55 |
| 0.02 BTC (~$1 227) | $200 | 16% | — |
| **Total** | **$1 866** | **46% blended** | — |

Ordre ouvert : $70 USDC → SOL à $55.

---

## 2. Règles de Gestion — Adaptées au Profil

### Accumulation

| Règle | Détail |
|---|---|
| **Source du capital** | Uniquement collatéral bNSOL → USDC → SOL. Pas de nouveau fiat. |
| **LTV max absolue** | 50% blended. Actuellement 46% → pas de nouveau borrow. |
| **Seuil d'achat tactique** | SOL ≤ $55 (ordre déjà placé). Pas d'achat au-dessus avant que LTV redescente sous 45%. |
| **Si SOL < $50** | Emprunt additionnel max = 2 mois de salaire net. Uniquement si LTV projetée reste < 50%. |
| **Si score accumulation > 60** | Reprise DCA mensuel (fiat) : 50% BTC, 50% SOL, max 1 mois de salaire/mois. |

### Staking

| Actif | Action |
|---|---|
| bNSOL existant | Maintenir en collatéral. Le rendement (~6-7%) réduit le coût d'opportunité. |
| SOL additionnel acheté | Staker en bNSOL → augmente capacité d'emprunt sans augmenter la dette. Ne PAS re-borrow tant que LTV > 50%. |
| BTC | Pas de wrapping/collatéral additionnel. Les 0.02 BTC restent tels quels. |

### Sorties — Calibrées au Prix Moyen

Prix moyen SOL : ~$120-140. La thèse Pro cible $250-310 en 2030.

| Prix SOL | Action | % de la position SOL | Résultat vs prix moyen |
|---|---|---|---|
| **$120-140** | Vendre 0%. Attendre. | 0% | Break-even. |
| **$200** | Vendre 20%. | 20% | +43 à +67% |
| **$300** | Vendre 30%. | 50% vendu | +114 à +150% |
| **$450** | Vendre 20%. | 70% vendu | +221 à +275% |
| **$600+** | Vendre 20%. Solde 10% conservé. | 90% vendu | +329 à +400% |
| **$50 (stop)** | Liquidation partielle automatique. Réduire la dette USDC pour ramener LTV à 40%. | Selon besoin | −58 à −64% de perte sur la jambe bNSOL |

**Ne pas vendre entre $65 et $120.** La thèse dit que la valeur fondamentale est $85-150 (DCF + P/S). Vendre dans cette zone = réaliser une perte sur un actif sous-évalué.

### Rééquilibrage Global

Objectif à 4 ans (horizon 2030 de la thèse) :

| Actif | Actuel | Cible | Chemin |
|---|---|---|---|
| SOL | 45,5% | 20-25% | Réduction UNIQUEMENT aux paliers de prix ci-dessus |
| BTC | 19,5% | 25-30% | Nouveau capital fiat → BTC |
| PEA | 25% | 30-35% | Flux mensuel prioritaire |
| CTO | 10% | 10% | Stable |
| Cash | 0% | 5-10% | Constituer progressivement |

Aucune vente forcée de SOL à perte pour rééquilibrer. Le rééquilibrage se fait par le flux entrant et par les prises de bénéfices aux paliers.

---

## 3. Signaux Pipeline — Usage Spécifique

Ton pipeline n'est pas un outil d'entrée (tu es déjà en position). Il devient un outil de **confirmation de thèse** et de **gestion de risque**.

| Signal | Action |
|---|---|
| Score accumulation > 60 | Confirmation que le plancher se forme. Si LTV < 45%, envisager borrow modéré. |
| Score accumulation < 20 + CVD bearish > 100 signaux/j | Alerte : risque de liquidation approche. Préparer le remboursement partiel de la dette. |
| Fear & Greed > 25 | Le sentiment sort de la capitulation. Ne pas vendre — c'est le début du cycle haussier. |
| Fear & Greed > 75 | Zone de distribution. Avancer le palier de vente à $200 si pas encore atteint. |
| ETF flows BTC+ETH positifs 5j consécutifs | Retour du smart money. Confirmation haussière. |
| SOL CVD positif 5j consécutifs | La pression vendeuse s'épuise. Signal de retournement. |

---

## 4. Fenêtres Critiques — Juin 2026

| Date | Événement | Impact potentiel |
|---|---|---|
| **9 juin** | CPI US | Si > 4% → stagflation confirmée → risque $50-55 (exécution ordre $70, liquidation approche). Si < 3.5% → soulagement → SOL rebond possible. |
| **11 juin** | BCE | Si Lagarde signale pause → soulagement macro. Si hawkish → pression maintenue. |
| **24 juin** | Réévaluation (plan du 3 juin) | Point d'étape. Recalibrer LTV, ajuster les ordres. |

---

## 5. Matrice de Décision Rapide

| SOL à... | Action |
|---|---|
| **≤ $50** | Rembourser partiellement la dette USDC (ramener LTV à 40-45%). Pas de vente de SOL spot. |
| **$50 - 80** | Ne rien faire. Laisser l'ordre à $55 travailler. Laisser le staking tourner. |
| **$80 - 120** | Ne rien faire. Zone de transition. |
| **$120 - 140** | Première décision : réduire ou tenir ? Tenir à moins que LTV soit critique. |
| **$140 - 200** | Ne rien faire. La thèse dit que ça monte encore. |
| **$200** | Exécuter palier 1 : vendre 20% de la position SOL. |
| **$300** | Exécuter palier 2 : vendre 30%. |
| **$450+** | Exécuter paliers 3 et 4. |

---

## 6. Règle Cardinale

> **Ne jamais ajouter de fiat frais en SOL tant que le score d'accumulation est sous 60.**
>
> La seule source d'accumulation autorisée est le collatéral bNSOL existant, dans la limite d'une LTV 50% blended.
>
> Le capital neuf (salaire, épargne) va vers PEA et BTC — pas SOL — jusqu'à ce que la cible d'allocation soit atteinte.

---

*Ce document remplace la section « Recommandation d'Allocation » de la thèse Pro (08b) pour le profil Lorenzo. La thèse elle-même (analyse, valorisation, scénarios) reste inchangée. Seule la calibration d'exécution est personnalisée.*
