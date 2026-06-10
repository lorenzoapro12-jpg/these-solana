# Module M07 — Modèle de Valorisation : Projections Solana 2028–2030

> **Thèse Solana Long Terme 2030+** — Analyse de valorisation multi-modèle
> Date : 6 Juin 2026
> Sources : DeFiLlama, CoinGecko, Token Terminal (estimé), Artemis, Glassnode, rapports VanEck, données on-chain Solana

---

## Table des Matières

1. [Synthèse des Métriques Actuelles](#1-synthese-des-metriques-actuelles)
2. [Valorisation Relative : SOL vs ETH vs Marché L1](#2-valorisation-relative)
3. [Loi de Metcalfe Appliquée à Solana](#3-loi-de-metcalfe-appliquee)
4. [Analyse des Revenus du Réseau](#4-analyse-des-revenus)
5. [Tokenomics SOL et Supply à 2030](#5-tokenomics)
6. [Scénarios de Valorisation 2028–2030](#6-scenarios)
7. [Valorisation Relative par Capture de Marché](#7-valorisation-relative-marche)
8. [Analyse de Cycle : Où est SOL en 2026 ?](#8-analyse-cycle)
9. [Modèle DCF Adapté aux Revenus du Réseau](#9-modele-dcf)
10. [Catalyseurs de Revalorisation](#10-catalyseurs)
11. [Synthèse et Matrice Valorisation](#11-synthese)

---

## 1. Synthèse des Métriques Actuelles {#1-synthese-des-metriques-actuelles}

### 1.1 Métriques de Marché (CoinGecko, 6 Juin 2026)

| Métrique | Valeur | Source |
|---|---|---|
| **Prix SOL** | **62,32 $** | CoinGecko |
| **Market Cap** | **36,05 G$** | CoinGecko |
| **Circulating Supply** | ~578 M SOL | Calcul (MC ÷ price) |
| **Total Supply (est.)** | ~595 M SOL | Solana Compass |
| **Fully Diluted Value (FDV)** | ~37,1 G$ | Estimé (595 M × 62,32) |
| **Classement MC** | #7 crypto #2 L1 (hors stablecoins) | CoinMarketCap |
| **Ratio MC / BTC** | ~2,8 % | (36,05 / 1 300 G$) |
| **Ratio MC / ETH** | ~19,1 % | (36,05 / 188,62) |

### 1.2 Métriques On-chain (DeFiLlama, Juin 2026)

| Métrique | Valeur (24h) | Valeur (30d) | Annualisé |
|---|---|---|---|
| **Total Fees réseau** | 6,36 M$ | 215 M$ | **2,58 G$** |
| **Protocol Revenue (brûlé)** | ~0,38 M$ | ~11 M$ | **~40 M$** |
| **Volume DEX** | 3,43 G$ | 49,2 G$ | **~1 250 G$** |
| **TVL (total chaîne)** | ~6,9 G$ | — | — |
| **Stablecoins Supply** | ~15,9 G$ | — | — |

### 1.3 Ratios de Valorisation Clés

| Ratio | Solana | Ethereum | Écart | Interprétation |
|---|---|---|---|---|
| **MC / TVL** | 5,2× | 2,4× | +117 % | SOL paie une prime vs ETH sur le TVL |
| **MC / Fees (P/S)** | 15,5× | 24,4× | –36 % | SOL sous-évalué vs ETH sur revenus |
| **Fees / TVL** | 33,7 % | 9,9 % | ×3,4 | SOL génère plus de frais par $ de TVL |
| **Volume DEX / TVL** | 49,8 % | 3,4 % | ×14,5 | Liquidité beaucoup plus active sur SOL |
| **MC / Stablecoins** | 2,3× | 1,2× | +92 % | Base monétaire ETH plus large |
| **Prix / Adresse active** | 22,0 $ | 638 $ | ×0,03 | Chaque adresse SOL vaut moins (plus d'utilisateurs) |

**Lecture :** Solana affiche un profil de valorisation atypique — prime sur le TVL (car TVL encore modeste), **décote marquée sur les revenus** (P/S 15,5× vs 24,4× pour ETH). Le ratio Fees/TVL (33,7 %) montre une **efficacité de monétisation de la liquidité** 3,4× supérieure à Ethereum. Le volume DEX généré par dollar de TVL est ×14,5 celui d'Ethereum, indiquant que la liquidité sur Solana **travaille beaucoup plus**.

```
Ratios de Valorisation : SOL vs ETH (2026)

MC/TVL    ██████████████░░░░░░ 5,2×  (SOL)
          ██████░░░░░░░░░░░░░░ 2,4×  (ETH)

MC/Fees   ████████████████░░░░ 15,5× (SOL)  ← DÉCOTE
          ████████████████████ 24,4× (ETH)

Fees/TVL  ████████████████████ 33,7% (SOL)
          ██████░░░░░░░░░░░░░░  9,9% (ETH)

Vol/TVL   ████████████████████ 49,8% (SOL)
          ░░░░░░░░░░░░░░░░░░░░  3,4% (ETH)
```

---

## 2. Valorisation Relative : SOL vs ETH vs Marché L1 {#2-valorisation-relative}

### 2.1 Comparaison Transversale des L1

| Chaîne | MC (G$) | TVL (G$) | Fees/jour (M$) | MC/TVL | MC/Fees (×) | Fees/TVL |
|---|---|---|---|---|---|---|
| **Ethereum** | 188,6 | 78,3 | 21,15 | 2,4× | 24,4× | 9,9 % |
| **Solana** | 36,05 | 6,9 | 6,36 | 5,2× | 15,5× | 33,7 % |
| **BSC** | ~42 | 6,9 | ~1,5 | 6,1× | ~77× | ~8 % |
| **Tron** | ~18 | 4,3 | ~3,5 | 4,2× | ~14× | ~30 % |
| **Hyperliquid** | ~8,5 | 3,1 | ~2,0 | 2,7× | ~12× | ~24 % |
| **Avalanche** | ~6,5 | 1,08 | 0,47 | 6,0× | ~38× | ~16 % |
| **Sui** | ~3,5 | 0,64 | 0,23 | 5,5× | ~42× | ~13 % |
| **Near** | ~3,0 | 0,27 | ~0,10 | 11,1× | ~82× | ~14 % |
| **Aptos** | ~2,5 | 0,21 | ~0,05 | 11,9× | ~137× | ~9 % |
| **BNB Chain** | ~42 | 5,1 | ~1,2 | 8,2× | ~96× | ~9 % |
| **Base (L2)** | — | 5,98 | 4,61 | — | — | ~28 % |

*Sources : DeFiLlama (juin 2026), CoinGecko, calculs personnels. MC/Fees basé sur fees total annualisées × ratio (P/S proxy).*
*Note : TVL diffère entre /chains et l'overview — nous utilisons la valeur la plus récente disponible pour chaque chaîne depuis l'API principale.*

### 2.2 Analyse des Multiples

**Le multiple MC/Fees (P/S proxy)** est le ratio le plus pertinent pour valoriser une blockchain L1, car il capture la capacité du réseau à monétiser son activité :

- **Ethereum : 24,4×** — Prime de leader historique, confiance institutionnelle (ETF), récit "couche de règlement"
- **Solana : 15,5×** — Décote de ~36 % vs Ethereum, malgré une croissance des fees plus rapide
- **Tron : ~14×** — Comparable à Solana, mais sans perspective de croissance
- **Hyperliquid : ~12×** — Niche trading, écosystème limité

**Le multiple MC/TVL** indique la prime que le marché accorde à la couche de base par rapport aux actifs qu'elle héberge :

- **Ethereum : 2,4×** — TVL massive, marché mature, le TVL est "liquide" et bien diversifié
- **Solana : 5,2×** — Prime car le marché anticipe une **croissance future du TVL** (multiples à gagner)
- **BSC/Avalanche : 6,0–8,2×** — TVL stagnant, donc prime = signe de décote par rapport au potentiel passé

**Comparaison inter-temporelle :** Le ratio MC/TVL de Solana a fluctué énormément — de >100× fin 2022 (TVL quasi nul post-FTX) à ~1× en janvier 2025 (pic spéculatif TVL à 30,8 G$ vs MC à ~30 G$), avant de remonter à 5,2× aujourd'hui. Cette volatilité est typique d'un actif en phase de croissance rapide avec un TVL encore volatil.

### 2.3 Positionnement dans le Marché L1 Global

```
Marché L1 (Juin 2026) — Parts par Market Cap
┌──────────────────────────────────────────┐
│  Ethereum 188,6 G$ ████████████████████  │ 58,6 %
│  Solana    36,1 G$ ████░░░░░░░░░░░░░░░░  │ 11,2 %
│  BNB       42,0 G$ █████░░░░░░░░░░░░░░░  │ 13,0 %
│  Others    55,3 G$ ██████░░░░░░░░░░░░░░  │ 17,2 %
└──────────────────────────────────────────┘
Total L1 Market Cap (hors BTC) : ~322 G$

Marché L1 (Juin 2026) — Parts par TVL
┌────────────────────────────────────────────┐
│  Ethereum 78,3 G$ ███████████████████████  │ 73,6 %
│  Solana    6,9 G$ ██░░░░░░░░░░░░░░░░░░░░  │  6,5 %
│  BSC       5,1 G$ █░░░░░░░░░░░░░░░░░░░░░  │  4,8 %
│  Base      5,9 G$ █░░░░░░░░░░░░░░░░░░░░░  │  5,5 %
│  Tron      4,3 G$ █░░░░░░░░░░░░░░░░░░░░░  │  4,0 %
│  Others    5,8 G$ █░░░░░░░░░░░░░░░░░░░░░  │  5,5 %
└────────────────────────────────────────────┘
Total TVL L1 estimé : ~106 G$

Marché L1 (Juin 2026) — Parts par Fees Générées
┌─────────────────────────────────────────────┐
│  Ethereum 21,15 M$/j █████████████████████  │ 46,7 %
│  Solana    6,36 M$/j ██████░░░░░░░░░░░░░░  │ 14,0 %
│  Tron      3,5  M$/j ████░░░░░░░░░░░░░░░░  │  7,7 %
│  Base      4,61 M$/j █████░░░░░░░░░░░░░░░  │ 10,2 %
│  Hyperliq. 2,0  M$/j ██░░░░░░░░░░░░░░░░░░  │  4,4 %
│  BSC       1,5  M$/j █░░░░░░░░░░░░░░░░░░░  │  3,3 %
│  Others    6,3  M$/j ██████░░░░░░░░░░░░░░  │ 13,7 %
└─────────────────────────────────────────────┘
Total fees/jour L1 estimé : ~45,4 M$ 
```

**Verdict :** Solana capte **11,2 % du MC L1**, **6,5 % du TVL L1**, mais **14,0 % des fees L1**. L'écart entre sa part de fees (14 %) et sa part de MC (11,2 %) suggère une **sous-valorisation relative** : si SOL était valorisé au même multiple MC/fees qu'Ethereum (24,4×), son MC serait de ~56,6 G$ (prix ~98 $), soit +57 % par rapport au cours actuel.

---

## 3. Loi de Metcalfe Appliquée à Solana {#3-loi-de-metcalfe-appliquee}

### 3.1 Principe

La Loi de Metcalfe postule que la **valeur d'un réseau** est proportionnelle au **carré du nombre d'utilisateurs** (V = k × n²). Appliquée aux blockchains, elle est utilisée par VanEck, CoinMetrics et d'autres analystes pour estimer la valeur fondamentale des réseaux.

Pour Solana, nous utilisons les **adresses actives quotidiennes** comme proxy du nombre d'utilisateurs.

### 3.2 Corrélation Historique

| Période | Daily Active Addresses (M) | Market Cap SOL (G$) | Metcalfe Vₙ = k·n² (k ≈ 15) |
|---|---|---|---|
| Jan 2024 | 1,2 | ~25 | n² = 1,44 → V = 21,6 G$ (proche) |
| Oct 2024 | 9,1 | ~70 | n² = 82,8 → V = 1 242 G$ (déconnecté — pic spéculatif) |
| Déc 2024 | 6,5 | ~90 | n² = 42,3 → V = 634 G$ (très surévalué par Metcalfe) |
| Mar 2025 | 2,2 | ~130 | n² = 4,8 → V = 72 G$ (MC réel très supérieur) |
| Nov 2025 | 3,3 | ~45 | n² = 10,9 → V = 163 G$ (MC réel inférieur) |
| Juin 2026 | **1,64** | **36,1** | n² = 2,7 → **V = 40,4 G$** (quasi-aligné) |

**Observation :** Le modèle de Metcalfe simple (V = k × n²) est actuellement **aligné** avec le MC de Solana : n² × 15 = 2,69 × 15 = 40,4 G$, proche des 36,1 G$ actuels. Cela suggère que le prix actuel reflète correctement la **valeur réseau fondamentale**, sans prime spéculative significative.

### 3.3 Modèle Projectif

En projetant la croissance des adresses actives quotidiennes selon différentes trajectoires, nous obtenons :

```ascii
Trajectoires Metcalfe SOL 2026-2030

Daily Active Addresses (M) → MC projeté à k=15
═══════════════════════════════════════════

2026 (actuel) : 1,64M AD → MC = 40,4 G$ (prix ~70 $)
    ██░░░░░░░

2028 Bear : 3,0M AD → MC = 135 G$ (prix ~217 $)
    █████░░░░░

2028 Base : 5,0M AD → MC = 375 G$ (prix ~602 $)
    ████████░░

2028 Bull : 10,0M AD → MC = 1 500 G$ (prix ~2 406 $)
    ██████████

2030 Bear : 5,0M AD → MC = 375 G$ (prix ~589 $)
    ████████░░

2030 Base : 10,0M AD → MC = 1 500 G$ (prix ~2 359 $)
    ██████████

2030 Bull : 20,0M AD → MC = 6 000 G$ (prix ~9 434 $)
    ████████████████████
```

### 3.4 Ajustements et Limitations

1. **Qualité des adresses** : Toutes les adresses ne sont pas égales — les bots, les adresses dormantes, et les utilisateurs passifs faussent le comptage. En période de pic memecoin, les "nouvelles adresses" représentaient 36 % des flux.

2. **Constante k variable** : k évolue avec la monétisation du réseau — à activité égale, plus le réseau capture de valeur, plus k est élevé. Si SIMD-547 est adopté (burn augmenté), k pourrait doubler ou tripler.

3. **Metcalfe au carré vs loi puissance** : Certains modèles (Odlyzko) suggèrent V = n × log(n) plutôt que n², ce qui donnerait des valorisations plus conservatrices.

4. **Limite structurelle** : Les adresses actives sur Solana sont limitées par la capacité du réseau et le taux de création de nouveaux wallets. Avec Firedancer, ces limites reculent.

### 3.5 Metcalfe Ajusté : Modèle à Deux Facteurs

Nous proposons un modèle ajusté intégrant la **qualité de l'activité** (volume DEX par adresse active) :

```
V_metcalfe_ajusté = k × n² × q

Où :
- n = daily active addresses (en M)
- q = quality factor = (volume DEX quotidien / n) / (moyenne historique)
- k = 15 (constante de base)
```

Actuellement : q = ($3,43 Md / 1,64 M) / ($1 000) = 2 091 / 1 000 = **2,09**
V_ajusté = 15 × (1,64)² × 2,09 = 15 × 2,69 × 2,09 = **84,3 G$** (prix ~146 $)

Ce modèle suggère que **chaque adresse Solana génère 2× plus d'activité économique que la moyenne historique**, ce qui justifierait une valorisation plus élevée. Le MC actuel de 36 G$ représenterait une **décote de 57 %** vs cette valorisation ajustée.

---

## 4. Analyse des Revenus du Réseau {#4-analyse-des-revenus}

### 4.1 Structure des Revenus (Rappel M02)

| Composante | % des Fees Totaux | Description |
|---|---|---|
| Base fees | ~5 % | 0,000005 SOL/tx, 50 % brûlé (protocol revenue) |
| Priority fees | ~30-35 % | 100 % aux validateurs depuis SIMD-0096 (fév. 2025) |
| MEV tips (Jito) | ~55-65 % | 100 % aux validateurs |
| Block rewards (inflation) | — | Récompenses de staking, pas un "revenu" du protocole |

### 4.2 Croissance Historique des Revenus

| Année | Total Fees (G$) | Protocol Revenue (M$) | Croissance Fees YoY |
|---|---|---|---|
| 2021 | ~0,05 | ~2,5 | — |
| 2022 | ~0,08 | ~4,0 | +60 % |
| 2023 | ~0,12 | ~6,0 | +50 % |
| 2024 | **1,02** | ~22 | **+750 %** |
| 2025 | **1,62** | ~78 | +59 % |
| 2026 (run-rate H1) | **~2,58** | ~40 | +59 % (vs 2025 total) |

*Sources : DeFiLlama, 21Shares, Messari, The Block.*

**Analyse de la croissance 2024–2025 :**
- L'explosion des fees en 2024 (+750 %) est portée par la vague memecoin et l'augmentation massive du nombre d'utilisateurs
- La croissance 2025 (+59 %) reflète une normalisation, mais sur une base 8,5× plus élevée qu'en 2023
- Le run-rate 2026 (~2,58 G$) suggère une **croissance annualisée de ~60 % vs 2025**, malgré un marché baissier — signe d'une adoption réelle qui compense le déclin spéculatif

### 4.3 Projection des Revenus avec Firedancer

Firedancer (client validateur en C de Jump Crypto) est le catalyseur technique majeur pour les revenus :

| Étape | Effet sur TPS | Effet sur Activity | Effet sur Fees |
|---|---|---|---|
| Phase 1 (2025) | ×2 (6 000 TPS max) | +50 % txs non-vote | +30 % fees base |
| Phase 2 (2026–2027) | ×5 (15 000+ TPS max) | ×3 capacité | +200 % activité totale |
| Phase 3 (2028+) | ×10+ (30 000-100 000 TPS) | ×10 capacité adresses | ×5–8 volume fees |

**Modèle de projection des fees totaux :**

| Scénario | 2026 | 2027 | 2028 | 2029 | 2030 |
|---|---|---|---|---|---|
| **Bear** : Adoption lente, pas de Firedancer majeur, récession | 1,9 G$ | 2,3 G$ | 2,8 G$ | 3,2 G$ | 3,5 G$ |
| **Base** : Firedancer Phase 2 + ETF + croissance tendancielle | 2,6 G$ | 4,5 G$ | 6,5 G$ | 8,5 G$ | 10,0 G$ |
| **Bull** : Firedancer Phase 3 + ETF massifs + dominance L1 croissante | 2,6 G$ | 5,5 G$ | 10,0 G$ | 15,0 G$ | 20,0 G$ |

*Hypothèses Bear : CAGR 13 % fees (vs ~20 % run-rate actuel), activité principalement existante*
*Hypothèses Base : CAGR 31 % fees, Firedancer ×3 capacité, ETF apporte +20 % activité*
*Hypothèses Bull : CAGR 41 % fees, Firedancer ×10 capacité, ETF massifs, +100 % adresses/an*

### 4.4 Protocol Revenue et SIMD-547

Le **protocol revenue** (ce qui est brûlé et profite aux holders SOL) est actuellement très faible (~40 M$/an, soit ~1,5 % des fees totaux). C'est le "value capture problem" de Solana.

**Proposition SIMD-547 (Juin 2026) :**
- Remplacer le mécanisme de burn actuel (50 % base fee) par un burn basé sur les "cost units" de chaque transaction
- Potentiel de brûler **1 500 – 10 800 SOL/jour** (vs ~648 actuellement)
- Au prix actuel : 648 × 365 × 62$ = ~14,7 M$/an brûlés actuellement
- Avec SIMD-547 : 1 500–10 800 × 365 × 62$ = **34–244 M$/an** brûlés

**Impact sur la valorisation :**
- Un taux de burn plus élevé réduit l'inflation nette (inflation protocolaire — burn)
- En période de forte activité, SOL pourrait devenir **déflationnaire net** (burn > émissions)
- Cela améliorerait le "yield implicite" du holder, justifiant un multiple plus élevé

---

## 5. Tokenomics SOL et Supply à 2030 {#5-tokenomics}

### 5.1 Inflation Schedule

| Date | Inflation annuelle | Émissions annuelles (SOL) | Circulating (fin période) |
|---|---|---|---|
| 2024 | 4,91 % | ~26 M | ~560 M |
| 2025 | 4,18 % | ~24 M | ~580 M |
| **Juin 2026** | **~3,81 %** | **~22 M** | **~595 M** |
| 2027 (actuel) | 3,24 % | ~20 M | ~615 M |
| 2027 (SIMD-0550) | ~2,67 % | ~16 M | ~611 M |
| 2028 (actuel) | 2,75 % | ~17 M | ~632 M |
| 2028 (SIMD-0550) | 1,88 % | ~11 M | ~622 M |
| 2029 (actuel) | 2,34 % | ~15 M | ~647 M |
| 2029 (SIMD-0550) | 1,50 % | ~9 M | ~631 M |
| 2030 (actuel) | 1,99 % | ~13 M | ~660 M |
| 2030 (SIMD-0550) | 1,50 % | ~9 M | ~640 M |
| 2031+ (terminal) | 1,50 % | ~9 M/an | ~670+ |

*Sources : Solana Compass, Solana Foundation Inflation Schedule, SIMD-0550 (proposition juin 2026).*

### 5.2 Impact du Staking

- **Staking rate actuel** : ~65-70 % du circulating
- **SOL en stake** : ~400 M sur ~595 M
- **Staking APY net** : ~6-7 % (inflation moins dilution des non-stakeurs)
- **Non-stakeurs subissent** : ~3,8 % de dilution annuelle (inflation totale)
- **Stakeurs :** La dilution est compensée par les récompenses de staking (inflation + tips MEV)

Si SIMD-0550 est adopté (double désinflation), le **supply total à 2030** serait de ~640 M SOL au lieu de ~660 M, soit **~20 M SOL de moins émis** (~1,2 G$ au prix actuel).

### 5.3 Supply Nette (Inflation - Burn)

| Année | Émissions (SOL) | Burn (SOL) | Supply nette | Inflation nette |
|---|---|---|---|---|
| 2025 | ~24 M | ~0,24 M | +23,8 M | ~4,1 % |
| 2026 | ~22 M | ~0,24 M | +21,8 M | ~3,7 % |
| 2027 | ~20 M | ~0,5 M | +19,5 M | ~3,2 % |
| 2028 (SIMD-0550+547) | ~11 M | ~5,5 M | +5,5 M | ~0,9 % |
| 2029 (SIMD-0550+547) | ~9 M | ~9 M | ~0 M | ~0 % |
| 2030 (SIMD-0550+547) | ~9 M | ~15 M | **–6 M** | **–0,9 %** |

*Avec SIMD-0550 (inflation accélérée) et SIMD-547 (burn augmenté), Solana pourrait devenir **déflationnaire net** dès 2029-2030.*

### 5.4 Supply à 2030 — Scénarios

| Scénario | Supply 2030 | Inflation 2030 | Burns cumulés | Supply nette 2030 |
|---|---|---|---|---|
| Statu quo | ~660 M | 1,99 % | Faible | ~660 M |
| SIMD-0550 seul | ~640 M | 1,50 % | Faible | ~640 M |
| SIMD-0550 + 547 (Base) | ~640 M | 1,50 % | Modéré (~5 M/an) | ~635 M |
| SIMD-0550 + 547 (Bull) | ~640 M | 1,50 % | Élevé (~15 M/an) | **~620 M** |
| Accéléré (burns > émissions) | ~640 M | 1,50 % | Très élevé | **<600 M** |

---

## 6. Scénarios de Valorisation 2028–2030 {#6-scenarios}

### 6.1 Méthodologie

Nous utilisons une **approche multi-modèle** pour chaque scénario :

1. **Modèle par les revenus (P/S)** : MC = fees annualisées × multiple P/S
2. **Modèle Metcalfe** : MC = k × n² × q (ajusté à la qualité)
3. **Modèle par capture de marché** : MC = % marché L1 × MC total L1 projeté
4. **Modèle DCF** : Valeur présente des revenus futurs actualisés

Les fourchettes de multiples P/S sont calibrées sur les comparables actuels :
- Multiple P/S minimum : 8× (marché baissier, décote extrême)
- Multiple P/S médian : 15-18× (niveau actuel de SOL)
- Multiple P/S premium : 20-25× (alignement sur ETH actuel)
- Multiple P/S speculatif : 30-40× (nouvel ATH, euphorie)

### 6.2 Scénario Bear (~15-20 % de probabilité)

**Hypothèses macro :**
- Récession globale 2027-2028 (baisse liquidité, risk-off)
- Pas d'ETF Solana ou adoption institutionnelle limitée
- Firedancer retardé ou n'atteint pas les promesses techniques
- Concurrence accrue (Monad, L2 Ethereum, Sui)
- SIMD-0550 et SIMD-547 rejetés ou retardés
- Stabilité des adresses actives (~3-5 M/jour en 2030)

**Projections :**

| Métrique | 2026 (base) | 2028 | 2030 |
|---|---|---|---|
| Daily Active Addresses | 1,64 M | 3,0 M | 5,0 M |
| Total Fees annualisés | 2,6 G$ | 2,8 G$ | 3,5 G$ |
| TVL | 6,9 G$ | 8-12 G$ | 12-18 G$ |
| Revenue (protocol) | 40 M$ | 60 M$ | 80 M$ |
| Multiple P/S | 15,5× | 12× | 8-10× |
| Supply SOL 2030 | ~595 M | ~630 M | ~660 M |
| **Prix SOL estimé** | **62 $** | **53-67 $** | **42-58 $** |
| **Market Cap** | **36 G$** | **33-42 G$** | **28-38 G$** |

**Raisonnement bear :** Dans un environnement récessif, les multiples se contractent (P/S 8-10×), la croissance des revenus ralentit à ~7-10 % CAGR. Le TVL croît modérément avec la DeFi existante mais sans nouvel afflux. Le prix SOL stagne ou baisse légèrement en termes nominaux sur 4 ans. En termes réels (inflation USD), c'est une perte.

### 6.3 Scénario Base (~45-50 % de probabilité)

**Hypothèses macro :**
- Cycle crypto normal : reprise 2027, ATH 2028-2029, consolidation 2030
- ETF Solana approuvé 2026-2027 avec flux progressifs (10-30 G$ cumulés)
- Firedancer Phase 2 live en 2027, Phase 3 partielle en 2029
- SIMD-0550 adopté, SIMD-547 adopté 2027
- Adresses actives : croissance tendancielle ~35 % CAGR (alignée sur 2023-2026)
- Solana garde ~10-15 % du marché L1
- ETH L2 fragmentation persistante

**Projections :**

| Métrique | 2026 (base) | 2028 | 2030 |
|---|---|---|---|
| Daily Active Addresses | 1,64 M | 5,0 M | 10,0 M |
| Total Fees annualisés | 2,6 G$ | 6,5 G$ | 10,0 G$ |
| TVL | 6,9 G$ | 25-40 G$ | 50-80 G$ |
| Revenue (protocol) | 40 M$ | 200 M$ | 500 M$ |
| Multiple P/S | 15,5× | 18× | 15× |
| Supply SOL 2030 | ~595 M | ~625 M | ~635 M |
| **Prix SOL estimé** | **62 $** | **187 $** | **236 $** |
| **Market Cap** | **36 G$** | **117 G$** | **150 G$** |

**Raisonnement base :** La croissance des revenus (~31 % CAGR) combinée à un multiple P/S stable (15-18×) porte SOL à 150 G$ de MC en 2030 — une multiplication par ~4,2 depuis 2026. L'ETF apporte une pression acheteuse structurelle. Firedancer démultiplie la capacité et donc les fees. Le SIMD-0550 réduit l'inflation nette à ~0 % en 2029-2030, ce qui signifie que la croissance du prix reflète intégralement la création de valeur réelle.

**Analyse :** Ce scénario donne un prix de **187 $ en 2028** et **236 $ en 2030**. C'est un rendement annualisé de ~31 % sur 4 ans, cohérent avec une thèse long terme sur un actif en phase de croissance.

### 6.4 Scénario Bull (~30-35 % de probabilité)

**Hypothèses macro :**
- Super-cycle crypto 2027-2029 (ETF massifs, réserve US Bitcoin + crypto, tokenisation RWA)
- ETF Solana : flux de 30-100 G$ cumulés (2-5 % du MC Bitcoin ETF)
- Firedancer Phase 3 : 100 000+ TPS en production, diversification des clients
- Solana devient la **couche d'exécution dominante** pour DeFi, DePIN, gaming, paiements
- SIMD-0550 + SIMD-547 adoptés, SOL déflationnaire net en 2029
- Ethereum ne résout pas la fragmentation L2, Monad/Sui ne dépassent pas le seuil critique
- Captation de 20-30 % du marché L1

**Projections :**

| Métrique | 2026 (base) | 2028 | 2030 |
|---|---|---|---|
| Daily Active Addresses | 1,64 M | 10,0 M | 20,0 M |
| Total Fees annualisés | 2,6 G$ | 10,0 G$ | 20,0 G$ |
| TVL | 6,9 G$ | 50-80 G$ | 120-200 G$ |
| Revenue (protocol) | 40 M$ | 500 M$ | 1,5 G$ |
| Multiple P/S | 15,5× | 25× | 20× |
| Supply SOL 2030 | ~595 M | ~620 M | ~620 M (déflationnaire) |
| **Prix SOL estimé** | **62 $** | **403 $** | **645 $** |
| **Market Cap** | **36 G$** | **250 G$** | **400 G$** |

**Raisonnement bull :** La croissance des fees (~41 % CAGR) et l'expansion du multiple P/S (25×, aligné sur ETH aujourd'hui) portent SOL à 400 G$ de MC. La supply déflationnaire nette amplifie l'effet. Le marché valorise Solana comme le **leader de l'exécution blockchain** avec une prime justifiée par la dominance sur le trading, les paiements, et le DePIN.

**Prix 2028 à 403 $ :** Atteignable si le bull run 2028-2029 est comparable à 2021 (ETH ×50 depuis le creux). Ici, SOL ×6,5 depuis 62 $ en 2026 — modéré en comparaison historique.

### 6.5 Tableau Synthétique des Scénarios

```ascii
SCÉNARIOS DE VALORISATION SOLANA 2028-2030
═══════════════════════════════════════════════════════════════
                    │     BEAR      │     BASE      │     BULL
────────────────────┼───────────────┼───────────────┼───────────────
Probabilité         │   15-20 %     │   45-50 %     │   30-35 %
────────────────────┼───────────────┼───────────────┼───────────────
Prix 2028          │   53-67 $     │   187 $       │   403 $
Prix 2030          │   42-58 $     │   236 $       │   645 $
────────────────────┼───────────────┼───────────────┼───────────────
MC 2028            │  33-42 G$     │  117 G$       │  250 G$
MC 2030            │  28-38 G$     │  150 G$       │  400 G$
────────────────────┼───────────────┼───────────────┼───────────────
CAGR (2026→2030)   │  -8 à -3 %    │  +31 %        │  +60 %
Rendement 2026→2030│  0,7× à 0,9×  │  3,8×         │  10,4×
────────────────────┼───────────────┼───────────────┼───────────────
Fees Totaux 2030   │   3,5 G$      │   10,0 G$     │   20,0 G$
Multiple P/S 2030  │   8-10×       │   15×         │   20×
Supply 2030        │   660 M       │   635 M       │   620 M
────────────────────┼───────────────┼───────────────┼───────────────
Daily Active Addr. │   5 M         │   10 M        │   20 M
TVL 2030           │   12-18 G$    │   50-80 G$    │   120-200 G$
────────────────────┴───────────────┴───────────────┴───────────────
```

### 6.6 Prix Pondéré (Espérance Mathématique)

En pondérant les scénarios par leur probabilité estimée :

```
Prix attendu 2028 = (0,175 × 60) + (0,475 × 187) + (0,35 × 403)
                   = 10,5 + 88,8 + 141,1
                   = ~240 $

Prix attendu 2030 = (0,175 × 50) + (0,475 × 236) + (0,35 × 645)
                  = 8,75 + 112,1 + 225,8
                  = ~347 $
```

**L'espérance mathématique suggère un prix SOL de ~240 $ en 2028 et ~347 $ en 2030**, soit un rendement annualisé de ~40 % sur 4 ans. Ce calcul est une moyenne probabiliste et ne constitue pas une prédiction — il représente le "pari équitable" implicite du marché si les probabilités sont correctes.

---

## 7. Valorisation Relative par Capture de Marché {#7-valorisation-relative-marche}

### 7.1 Marché Total L1 Projeté

Le marché des L1 smart contracts (hors Bitcoin) est estimé à ~322 G$ en juin 2026. La projection suit l'évolution historique :

| Année | MC Total L1 (G$) | Commentaire |
|---|---|---|
| 2021 (ATH) | ~1 200 | Pic bull run ETH à 4 800 $ |
| 2022 (creux) | ~200 | Post-FTX, bear market |
| 2024 | ~600 | Reprise partielle |
| 2026 | ~322 | Recul (crise 2026) |
| 2028 (Base) | ~800 | Cycle suivant, nouvel ATH |
| 2028 (Bull) | ~1 500 | Super-cycle, adoption institutionnelle |
| 2030 (Base) | ~1 200 | Maturité du marché |
| 2030 (Bull) | ~2 000 | Tokenisation RWA massive, paiements |

### 7.2 Part de Marché de Solana par Scénario

| Scénario | Part MC L1 2028 | Part MC L1 2030 | Implied MC SOL | Prix SOL |
|---|---|---|---|---|
| Bear | 8 % | 8 % | 64-96 G$ | 100-150 $ |
| Base | 15 % | 15 % | 120-180 G$ | 189-283 $ |
| Bull | 20 % | 22 % | 264-440 G$ | 426-710 $ |

### 7.3 Comparaison avec ETH Actuel pour Étalonnage

Si Solana capte les parts de marché projetées, on peut comparer avec la valorisation ETH actuelle :

```ascii
VALORISATION RELATIVE : Combien SOL "vaudrait" si...
═══════════════════════════════════════════════════════════

ETH aujourd'hui :      MC 188,6 G$   TVL 78,3 G$   Fees 7,7 G$/an

→ Si SOL a 15 % du MC L1 en 2028 (marché 800 G$) :
  MC SOL = 120 G$ (soit 64 % de l'ETH actuel)

→ Si SOL a 50 % des fees d'ETH aujourd'hui :
  SOL fees = 3,85 G$/an → 50 % ETH → au P/S 15× = MC 58 G$ (OK)

→ Si SOL a 100 % des fees d'ETH aujourd'hui :
  SOL fees = 7,7 G$/an → au P/S 15× = MC 116 G$ (proche 120 G$)

→ Si SOL a le même MC/TVL qu'ETH (2,4×) :
  Avec TVL 50 G$ → MC = 120 G$ ✓
  Avec TVL 25 G$ → MC = 60 G$ (sous-valorisé si MC > 60 G$)
```

**Observation :** Une part de marché L1 de 15 % implique une MC SOL de 120-180 G$ (prix 189-283 $). Ceci est cohérent avec notre scénario Base. La convergence des métriques suggère que **120-150 G$ de MC est une cible raisonnable pour 2028-2030 dans le scénario central**.

---

## 8. Analyse de Cycle : Où est SOL en 2026 ? {#8-analyse-cycle}

### 8.1 Contexte du Cycle Crypto 2026

Juin 2026 se situe dans une phase de **marché baissier prolongé** post-ATH de janvier 2025 (SOL à 295 $). La corrélation avec le cycle macro (taux d'intérêt élevés, liquidité restreinte) et avec BTC (en recul depuis son ATH de 2025) suggère que nous sommes dans la **phase "capitulation" ou "accumulation"** du cycle.

### 8.2 SOL dans les Cycles Précédents

| Cycle SOL | Creux | ATH suivant | Multiple creux→ATH | Durée creux→ATH |
|---|---|---|---|---|
| 2020-2021 | ~1,50 $ | 260 $ | **×173** | 18 mois |
| 2022-2025 | ~8 $ (FTX) | 295 $ (Jan 2025) | **×37** | 26 mois |
| 2026-? | 62 $ ? | ? | ? | ? |

Comparaison avec ETH dans ses cycles :

| Cycle ETH | Creux | ATH suivant | Multiple |
|---|---|---|---|
| 2018-2021 | 80 $ | 4 878 $ | **×61** |
| 2022-2024 | 880 $ | 4 077 $ | **×4,6** |
| 2026-? | ~1 560 $ ? | ? | ? |

### 8.3 Position Actuelle dans le Cycle

```ascii
CYCLE SOLANA 2022-2030 (Prix logarithmique)
═══════════════════════════════════════════════════════════════
  $500 │                                    ★ (ATH?)
       │                                     \   Phase 3 ?
  $200 │                                      \
       │          ★ 295 $ (Jan 2025)          \
  $100 │         /│\                           \
       │        / │ \   Phase 2                ★ 2030 ?
   $50 │───────/──│──\───────────────────────\───\──────
       │      /   │   \                      \    \
   $20 │  ★  /    │    \                      \    \
       │  8 $/    │     \                      \    \
   $10 │  FTX     │      \                      ★ 2030 ?
       │ creux    │      Phase 1              (Base)
    $5 │          │       (normalisation)
       │          │
       │  2022   2023   2024   2025   2026   2027   2028   2029   2030
       └───────────────────────────────────────────────────────
       Phase:  Capitulation → Reprise → Euphorie → Correction → Accumulation
```

**Analyse :**
- **Phase 1 (2023-2024)** : Reprise post-FTX, SOL passe de 8 $ à ~200 $, porté par la renaissance technique et memecoin
- **Phase 2 (fin 2024-début 2025)** : Euphorie memecoin, SOL atteint 295 $ (ATH)
- **Phase de correction (2025-2026)** : SOL corrige de 295 $ à 62 $ (–79 %), washout des positions spéculatives
- **Nous sommes ici :** Accumulation post-correction, SOL à 62 $ — ~79 % sous l'ATH, similaire au creux de 2022 (8 $ vs 260 $, –97 %) mais en valeur absolue plus élevée

**Indicateurs de cycle :**
- Le **ratio MVRV** (Market Cap / Réalisé Cap) de SOL est probablement < 1,5 (sous-valorisation historique)
- Le **Z-Score** de Metcalfe (prix vs valeur fondamentale) est proche de 0 — SOL n'est ni en bulle ni en capitulation extrême
- La **dominance BTC** est élevée (~60 %) typique des marchés baissiers
- Les **stablecoins** sur Solana restent à 15,9 G$ (proche de l'ATH), signe que la liquidité est présente mais pas encore deployée

### 8.4 Leçons des Cycles Précédents

1. **Plus les creux sont hauts, plus les ATH suivants sont hauts** : Le creux de 2022 (8 $) a produit un ATH à 295 $. Le creux actuel (~62 $) est 7,75× supérieur. Si le multiple est similaire (×37), le prochain ATH serait à ~2 300 $.

2. **Les multiples diminuent avec la maturité** : ×173 (2021) → ×37 (2025) → peut-être ×6-10 (2029-2030). C'est normal pour un actif qui mature.

3. **Le "bottom" est difficile à timer** : SOL a touché 8 $ en novembre 2022 (FTX) puis 10 $ en décembre 2022 et de nouveau 13 $ en septembre 2023. La phase d'accumulation a duré 12-18 mois.

### 8.5 Scénario de Cycle 2026-2030

| Phase | Période | Prix estimé | Événement |
|---|---|---|---|
| Accumulation | 2026 | 50-80 $ | Washout, capitulation, base building |
| Reprise | H1 2027 | 80-150 $ | ETF Solana, baisse des taux, reprise macro |
| Accélération | H2 2027-2028 | 150-300 $ | Firedancer Phase 2, TVL en croissance |
| Euphorie | 2028-2029 | 300-600 $+ | ATH, super-cycle, adoption massive |
| Correction | 2030 | Stabilisation | Maturité, consolidation, base cycle suivant |

*Ce schéma cyclique n'est pas une prédiction mais une projection basée sur les patterns historiques et les catalyseurs identifiés dans M06.*

---

## 9. Modèle DCF Adapté aux Revenus du Réseau {#9-modele-dcf}

### 9.1 Méthodologie

Le modèle DCF (Discounted Cash Flow) adapté aux blockchains utilise les **revenus du réseau** (fees totales) comme proxy des "cash flows", actualisés à un taux reflétant le risque de l'actif.

**Formule :**
```
Valeur intrinsèque = Σ (Fees_t / (1 + r)^t) + Valeur terminale / (1 + r)^n
Valeur terminale = Fees_n × (1 + g) / (r - g)
```

Où :
- Fees_t = total fees annualisés année t
- r = taux d'actualisation (15-25 % selon le risque)
- g = taux de croissance terminal (5-10 %)
- n = horizon de projection (4 ans : 2027-2030)

### 9.2 Scénario DCF — Base

**Hypothèses :**
- Fees 2026 : 2,6 G$ (base réelle)
- CAGR fees 2027-2030 : 31 % (scénario base)
- Taux d'actualisation : **18 %** (risque crypto élevé)
- Croissance terminale : **6 %** (maturité du marché)
- Horizon : 4 ans (2030)

```
Année    │ Fees (G$) │ Facteur act. (18%) │ VA (G$)
─────────┼───────────┼────────────────────┼─────────
2027     │   3,4     │   0,847            │   2,88
2028     │   4,5     │   0,718            │   3,23
2029     │   6,5     │   0,609            │   3,96
2030     │   10,0    │   0,516            │   5,16
─────────┼───────────┼────────────────────┼─────────
Σ VA     │           │                    │  15,23 G$
```

**Valeur terminale (2030+) :**
VT = 10,0 × (1 + 0,06) / (0,18 - 0,06) = 10,6 / 0,12 = **88,3 G$**

VA de VT = 88,3 × 0,516 = **45,6 G$**

**Valeur intrinsèque DCF = 15,23 + 45,6 = 60,8 G$**

**Prix intrinsèque (supply 2030 = 635 M) = 60,8 G$ / 635 M = ~96 $**

### 9.3 Scénario DCF — Bull

**Hypothèses :**
- CAGR fees 2027-2030 : 41 %
- Taux d'actualisation : 15 % (risque réduit par ETF et maturité)
- Croissance terminale : 8 %

```
Année    │ Fees (G$) │ Facteur act. (15%) │ VA (G$)
─────────┼───────────┼────────────────────┼─────────
2027     │   3,67    │   0,870            │   3,19
2028     │   5,17    │   0,756            │   3,91
2029     │   10,0    │   0,658            │   6,58
2030     │   20,0    │   0,572            │   11,44
─────────┼───────────┼────────────────────┼─────────
Σ VA     │           │                    │  25,12 G$
```

VT = 20,0 × (1,08) / (0,15 - 0,08) = 21,6 / 0,07 = **308,6 G$**

VA de VT = 308,6 × 0,572 = **176,5 G$**

**Valeur intrinsèque DCF = 25,12 + 176,5 = 201,6 G$**

**Prix intrinsèque (supply 2030 = 620 M) = 201,6 G$ / 620 M = ~325 $**

### 9.4 Scénario DCF — Bear

**Hypothèses :**
- CAGR fees 2027-2030 : 5 % (quasi-stagnation)
- Taux d'actualisation : 25 % (risque extrême)
- Croissance terminale : 3 %

```
Année    │ Fees (G$) │ Facteur act. (25%) │ VA (G$)
─────────┼───────────┼────────────────────┼─────────
2027     │   2,0     │   0,800            │   1,60
2028     │   2,1     │   0,640            │   1,34
2029     │   2,2     │   0,512            │   1,13
2030     │   3,5     │   0,410            │   1,44
─────────┼───────────┼────────────────────┼─────────
Σ VA     │           │                    │   5,51 G$
```

VT = 3,5 × (1,03) / (0,25 - 0,03) = 3,605 / 0,22 = **16,4 G$**

VA de VT = 16,4 × 0,410 = **6,72 G$**

**Valeur intrinsèque DCF = 5,51 + 6,72 = 12,2 G$**

**Prix intrinsèque (supply 2030 = 660 M) = 12,2 G$ / 660 M = ~18 $**

### 9.5 Synthèse DCF

| Scénario | Valeur intrinsèque | Prix intrinsèque | Prix marché (62 $) | Marge de sécurité |
|---|---|---|---|---|
| Bear | 12,2 G$ | 18 $ | 62 $ | –71 % (surévalué) |
| Base | 60,8 G$ | 96 $ | 62 $ | **+55 %** |
| Bull | 201,6 G$ | 325 $ | 62 $ | **+424 %** |

**Le DCF Base suggère que SOL est sous-évalué de ~55 % à 62 $** par rapport à sa valeur fondamentale estimée via les revenus du réseau. Avec une marge de sécurité de 55 %, le prix actuel offre un point d'entrée attractif dans le scénario central.

---

## 10. Catalyseurs de Revalorisation {#10-catalyseurs}

### 10.1 ETF Solana Spot

| Facteur | Estimation |
|---|---|
| Approbation probable | 2026-2027 |
| Flux cumulés estimés (année 1) | 5-15 G$ |
| Flux cumulés estimés (année 3) | 20-50 G$ |
| AUM total marché crypto ETF US | 150-200 G$ (2027 projeté) |
| Part de SOL | 5-10 % si proportionnel au MC |

**Impact :** Les ETF spot apportent une **pression acheteuse structurelle** (pas de vente pour payer frais de gestion comme les ETF futures roll). L'expérience Bitcoin ETF (2024) a montré un effet de **+50-80 % sur 12 mois** après approbation, avec des flux nets de 15-20 G$ la première année.

Si les ETF Solana attirent 10 G$ de flux nets en année 1, cela représente **~28 % du MC actuel de SOL**, un choc de demande significatif sur un actif avec ~65-70 % en staking (offre liquide réduite).

### 10.2 Firedancer

| Phase | Effet sur capacité | Effets estimés |
|---|---|---|
| Phase 2 (2027) | ×3-5 TPS (15 000-25 000) | +50 % adresses actives, +30 % fees |
| Phase 3 (2028-2029) | ×10-30 TPS (30 000-100 000) | ×3-5 activité totale, ×2-3 fees |

Firedancer n'augmente pas mécaniquement les fees (les frais sont bas) mais il permet **d'accueillir plus d'utilisateurs et plus d'applications** sans congestion. Plus d'activité = plus de fees totales, même à frais unitaires constants.

### 10.3 Adoption Institutionnelle

- **Solana Pay & Payments :** Visa (USDC settlement), Western Union, Shopify — des milliards de volume paiement
- **DePIN :** Helium, Hivemapper, Render, Nosana — premiers réseaux physiques décentralisés à atteindre l'échelle
- **Tokenisation RWA :** Galaxy Digital, tokenisation d'equity publique sur Solana
- **Gaming :** L'écosystème gaming Solana (Saga Phone, Play Solana) crée une base d'utilisateurs non-spéculatifs

Chacun de ces secteurs peut ajouter **0,5-2 G$ de fees annuels** à l'horizon 2030.

### 10.4 Convergence des Catalyseurs

```ascii
CALENDRIER ESTIMATIF DES CATALYSEURS
═══════════════════════════════════════════════════════════════
2026           2027           2028           2029           2030
│              │              │              │              │
├─ SIMD-0550 ──┤              │              │              │
├─ SIMD-547 ───┤              │              │              │
│              ├─ ETF SOL ────┤              │              │
│              ├─ Firedancer ─┤              │              │
│              │  Phase 2     ├─ Phase 3 ────┤              │
│              │              │              │              │
├─ Adoption ───┤  DePIN ──────┤  Massif ─────┤              │
│  Payments    │  Gaming      │  Paiements   │  Dominant    │
│              │              │              │              │
│              │              ├─ RWA ────────┤  Tokenisation│
│              │              │  Tokenisation│  Généralisée │
│              │              │              │              │
└──────────────┴──────────────┴──────────────┴──────────────┘
```

La **convergence** de ces catalyseurs (ETF + Firedancer + adoption verticale) entre 2027 et 2029 est le principal moteur du scénario Bull. Si 2 ou 3 de ces catalyseurs se matérialisent simultanément, la revalorisation peut être rapide et significative.

---

## 11. Synthèse et Matrice de Valorisation {#11-synthese}

### 11.1 Convergence des Modèles

| Modèle | Prix 2028 (Base) | Prix 2030 (Base) | Prix 2030 (Bull) |
|---|---|---|---|
| P/S Multiple (15-20×) | 178-282 $ | 236-315 $ | 484-645 $ |
| Metcalfe (k·n²·q) | n/a | 2 359 $ (brut) / 140-200 $ (ajusté) | 9 434 $ / 400-600 $ |
| Capture marché L1 | 189-283 $ | 189-283 $ | 426-710 $ |
| DCF | 96 $ | 96 $ | 325 $ |
| **Médiane** | **~187 $** | **~236 $** | **~500 $** |

Le modèle DCF est le plus conservateur car il actualise les flux futurs élevés à un taux d'actualisation important (18 %). Les modèles P/S et Metcalfe ajusté donnent des valorisations plus élevées car ils ne pénalisent pas le temps de la même façon.

### 11.2 Matrice Risque/Rendement

```ascii
MATRICE RISQUE / RENDEMENT SOL 2026 → 2030
═══════════════════════════════════════════════════════════════
                    │ Scénario Bear │ Scénario Base │ Scénario Bull
────────────────────┼───────────────┼───────────────┼───────────────
Probabilité         │    17,5 %     │    47,5 %     │    35,0 %
Prix 2030           │    ~50 $      │    ~236 $     │    ~645 $
Rendement vs 62 $   │    –19 %      │    +281 %     │    +940 %
Rendement annualisé │    –5 %       │    +31 %      │    +60 %
Rendement pondéré   │    –3 %       │    +133 %     │    +329 %
                    │               │               │
────── Résultat pondéré total ──────│  +459 % (sur 4 ans, CAGR ~40 %)
────────────────────────────────────┴─────────────────────────────
```

### 11.3 Conclusion : Que Vaut SOL en Juin 2026 ?

1. **À 62 $, SOL est sous-évalué selon les fondamentaux :**
   - DCF Base donne 96 $ (+55 %)
   - P/S au multiple ETH actuel donnerait ~98 $ (+58 %)
   - Metcalfe ajusté donne ~146 $ (+135 %)
   - La médiane des modèles suggère **90-150 $ de juste valeur**

2. **Le scénario central (probable à 47,5 %) projette 236 $ en 2030** : Un rendement annualisé de ~31 % sur 4 ans, porté par la croissance des revenus du réseau (×4) et la stabilisation des multiples.

3. **Le scénario haussier (35 % de probabilité) projette 645 $ en 2030** : Porté par la convergence des catalyseurs (ETF, Firedancer, adoption massive) et une supply déflationnaire.

4. **Le scénario baissier (17,5 %) projette ~50 $ en 2030** : Possible en cas de récession prolongée et d'échec des catalyseurs techniques.

5. **L'espérance mathématique pondérée donne ~347 $ en 2030**, soit un rendement annualisé de ~40 %. Ce chiffre n'est pas une prédiction mais l'espérance d'une distribution de probabilité.

### 11.4 Verdict

> **La valorisation fondamentale de Solana en juin 2026 présente un profil asymétrique favorable :** le downside est limité par un plancher de valorisation (~50 $ en bear) tandis que le upside est significatif (~236-645 $ en base/bull). Le prix actuel de 62 $ intègre une prime de risque élevée liée à la macroéconomie (taux, récession, incertitude régulatoire) qui ne reflète pas la dynamique sous-jacente des fondamentaux du réseau.
>
> Les modèles convergent vers une **juste valeur de 90-150 $** (médiane ~120 $), suggérant une sous-évaluation de ~50-100 % au prix actuel. Cette sous-évaluation s'explique par :
> 1. La **correction macro de 2025-2026** qui a impacté SOL plus que ses fondamentaux
> 2. La **décote sur le multiple P/S** (15,5× vs 24,4× pour ETH) non justifiée par la croissance relative
> 3. L'absence de **catalyseurs immédiats** (ETF pas encore approuvé, Firedancer en cours de déploiement)
>
> Si les catalyseurs M06 (ETF, Firedancer, SIMD-0550/547) se matérialisent comme prévu en 2027-2028, la revalorisation pourrait être rapide (×3-6 d'ici 2028-2030). L'asymétrie risque/rendement est favorable pour un investisseur long terme avec un horizon 2028-2030.

---

## Sources et Références

### Données on-chain et APIs
- **DeFiLlama** : TVL, fees, volumes DEX par chaîne — https://defillama.com/
- **CoinGecko API** : Prix SOL/ETH, market caps — https://www.coingecko.com/
- **Solana Compass** : Tokenomics, inflation, staking — https://solanacompass.com/
- **The Block** : Données on-chain Solana — https://www.theblock.co/

### Rapports d'analyse
- **VanEck** : Solana Valuation Report 2024 — Modèle Metcalfe appliqué à SOL
- **21Shares** : Solana Revenue Analysis 2025 — Protocol revenue vs total fees
- **Franklin Templeton** : Crypto Valuation Frameworks — Méthodologies DCF pour actifs numériques
- **Messari** : Solana Quarterly Reports Q4 2025, Q1 2026
- **Token Terminal** : Métriques financières normalisées (P/S, P/E proxies)

### Données internes (Modules précédents)
- **M02** : Fondamentaux On-chain de Solana (TVL, adresses, revenus, inflation)
- **M05** : Analyse Concurrentielle (parts de marché, comparatifs L1)
- **M06** : Catalyseurs & Risques (ETF, Firedancer, régulation)

---

*Document généré le 6 Juin 2026. Les valorisations sont des estimations prospectives basées sur des modèles et des hypothèses. Elles ne constituent pas des conseils en investissement. La performance passée ne préjuge pas des résultats futurs.*

*Modèles utilisés : Metcalfe (V = k·n²), Price/Sales (P/S proxy), DCF adapté, Capture de marché. Les fourchettes hautes correspondent à des hypothèses optimistes de croissance et de convergence des catalyseurs.*
