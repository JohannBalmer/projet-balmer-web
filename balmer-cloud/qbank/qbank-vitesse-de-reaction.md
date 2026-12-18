# Banque de questions — Chapitre 10
# Vitesse de réaction
# Slug : vitesse-de-reaction

_Projet-Balmer / Balmer-Cloud — Généré le 2026-11-08_
_Validée par LUM le 2026-11-08 après relecture de l'échantillon (17 questions) et relecture numérique indépendante._

---

<!-- LÉGENDE
Niveau R1 : macro = macroscopique | parti = particulaire | symbo = symbolique
Niveau    : sou = se souvenir | com = comprendre | app = appliquer | ana = analyser | eva = évaluer (Anderson & Krathwohl, 2001)
Statut    : validated | rejected | to_fix
Niveau    : OS (chapitre entier, voir toc.yaml)
-->

<!-- CONCEPT : vitesse-de-reaction — Vitesse de réaction -->
<!-- CONCEPT : vitesse-initiale — Vitesse initiale -->
<!-- CONCEPT : loi-de-vitesse — Loi de vitesse -->
<!-- CONCEPT : ordre-de-reaction — Ordre de réaction -->
<!-- CONCEPT : constante-de-vitesse — Constante de vitesse k -->
<!-- CONCEPT : temps-de-demi-reaction — Temps de demi-réaction -->
<!-- CONCEPT : energie-activation — Énergie d’activation -->
<!-- CONCEPT : loi-d-arrhenius — Loi d’Arrhenius -->
<!-- CONCEPT : catalyseur — Catalyseur -->
<!-- CONCEPT : etape-elementaire — Étape élémentaire -->
<!-- CONCEPT : etape-limitante — Étape limitante -->

---

---
id: q-vitesse-de-reaction-macro-com-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: com
misconception: vitesse-de-reaction--vitesse-egale-duree-ou-quantite
date_validation: 2026-11-08
statut: validated
---

**Question**
Quelle affirmation définit correctement la vitesse d'une réaction chimique ?

**Options**
- A. La variation de concentration d'un réactif ou d'un produit par unité de temps
- B. La durée totale nécessaire pour que la réaction se termine complètement, de l'état initial à l'état final complètement, de l'état initial à l'état final
- C. La quantité totale de produit formé lorsque la réaction est arrivée à son terme
- D. Le temps au bout duquel la moitié du réactif initial a été consommé par la réactione

**Réponse correcte** : A

**Feedback correct**
La vitesse est une variation de concentration **par unité de temps**, en mol·L⁻¹·s⁻¹ : une grandeur qui peut changer au cours de la réaction.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une durée ne dit rien de la vitesse en un instant donné, et la vitesse n'est pas une durée.
- Si C : Une quantité finale mesure un avancement, pas une vitesse : il manque la division par le temps.
- Si D : C'est le temps de demi-réaction, une durée caractéristique, pas la vitesse.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-sou-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
misconception: vitesse-de-reaction--vitesse-sans-coefficients
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour la réaction $a\,\ce{A} \rightarrow c\,\ce{C}$, quelle expression donne la vitesse de réaction $v$ ?

**Options**
- A. $v = -\dfrac{1}{a}\dfrac{\mathrm{d}[\ce{A}]}{\mathrm{d}t} = \dfrac{1}{c}\dfrac{\mathrm{d}[\ce{C}]}{\mathrm{d}t}$
- B. $v = -\dfrac{\mathrm{d}[\ce{A}]}{\mathrm{d}t} = \dfrac{\mathrm{d}[\ce{C}]}{\mathrm{d}t}$
- C. $v = -a\,\dfrac{\mathrm{d}[\ce{A}]}{\mathrm{d}t} = c\,\dfrac{\mathrm{d}[\ce{C}]}{\mathrm{d}t}$
- D. $v = \dfrac{[\ce{C}] - [\ce{A}]}{t}$

**Réponse correcte** : A

**Feedback correct**
On divise chaque variation par son coefficient stœchiométrique : ainsi $v$ est la même quelle que soit l'espèce suivie, et le signe moins rend $v$ positive pour un réactif.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Il manque la correction par les coefficients : les deux dérivées ne sont égales que si $a = c$.
- Si C : On multiplie au lieu de diviser : la vitesse serait différente selon l'espèce choisie.
- Si D : Ce n'est pas une vitesse : on mélange réactif et produit dans une même différence, sans dérivée.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-com-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: vitesse-de-reaction--vitesse-sans-coefficients
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi divise-t-on la variation de concentration d'une espèce par son coefficient stœchiométrique pour définir la vitesse de réaction ?

**Options**
- A. Pour que la vitesse de réaction soit la même quelle que soit l'espèce suivie
- B. Pour que la vitesse soit toujours positive, quelle que soit l'espèce que l'on suit pendant la réaction que l'on suit pendant la réaction
- C. Parce que le coefficient stœchiométrique donne directement l'ordre de la réaction par rapport à l'espèce
- D. Pour obtenir une vitesse exprimée en s⁻¹ plutôt qu'en mol·L⁻¹·s⁻¹, indépendante de la concentration plutôt qu'en mol·L⁻¹·s⁻¹, indépendante de la concentration

**Réponse correcte** : A

**Feedback correct**
Les espèces disparaissent ou apparaissent à des rythmes proportionnels à leurs coefficients. Diviser par le coefficient ramène tous ces rythmes à **une seule** vitesse de réaction.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La positivité vient du signe moins devant la dérivée d'un réactif, pas de la division.
- Si C : L'ordre ne se lit pas sur les coefficients : il se mesure.
- Si D : L'unité reste mol·L⁻¹·s⁻¹ : la division par un nombre sans unité ne change pas l'unité.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-app-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: vitesse-de-reaction--vitesse-sans-coefficients
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour $2\,\ce{N2O5} \rightarrow 4\,\ce{NO2} + \ce{O2}$, la concentration de $\ce{N2O5}$ diminue à la vitesse $-\dfrac{\mathrm{d}[\ce{N2O5}]}{\mathrm{d}t} = 2{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$. À quelle vitesse se forme $\ce{NO2}$ ?

**Options**
- A. $4{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $2{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $1{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $8{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$v = \dfrac{1}{2} \times 2{,}0 \times 10^{-3} = 1{,}0 \times 10^{-3}$, donc $\dfrac{\mathrm{d}[\ce{NO2}]}{\mathrm{d}t} = 4v = 4{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce serait vrai si les coefficients étaient égaux ; ici NO₂ se forme plus vite que N₂O₅ ne disparaît (4 contre 2).
- Si C : Vous avez divisé deux fois : la vitesse de réaction est $v = 1{,}0 \times 10^{-3}$, mais NO₂ se forme quatre fois plus vite que $v$.
- Si D : Vous avez multiplié par 4 sans diviser d'abord par 2 : la vitesse de réaction vaut déjà $v = 1{,}0 \times 10^{-3}$.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-app-002
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: vitesse-de-reaction--vitesse-sans-coefficients
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour $4\,\ce{NH3} + 5\,\ce{O2} \rightarrow 4\,\ce{NO} + 6\,\ce{H2O}$, $\ce{O2}$ disparaît à la vitesse $2{,}5 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$. À quelle vitesse se forme $\ce{H2O}$ ?

**Options**
- A. $3{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $2{,}5 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $2{,}1 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $1{,}5 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$v = \dfrac{1}{5} \times 2{,}5 \times 10^{-3} = 5{,}0 \times 10^{-4}$ ; $\dfrac{\mathrm{d}[\ce{H2O}]}{\mathrm{d}t} = 6v = 3{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cela suppose des coefficients égaux ; ici l'eau se forme avec le coefficient 6 contre 5 pour O₂.
- Si C : Le rapport est inversé : l'espèce au plus grand coefficient évolue le plus vite.
- Si D : Il faut d'abord diviser par 5 (coefficient de O₂), puis multiplier par 6 : pas de multiplication directe par 6.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-ana-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: vitesse-de-reaction--vitesse-constante-dans-le-temps
date_validation: 2026-11-08
statut: validated
---

**Question**
Sur la courbe $[\ce{X}](t)$ d'un réactif, la tangente a pour pente $-0{,}20\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$ à $t = 1$ min et $-0{,}05\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$ à $t = 5$ min. Que peut-on conclure ?

**Options**
- A. La vitesse diminue au cours du temps, parce que la concentration du réactif diminue
- B. La vitesse reste constante au cours du temps, puisque la réaction est la même du début à la fin
- C. La vitesse augmente au cours du temps, puisque la pente de la courbe devient moins négative
- D. La vitesse est déjà nulle à $t = 5$ min, puisque la pente de la courbe y est très petite

**Réponse correcte** : A

**Feedback correct**
La vitesse est la valeur absolue de la pente de la tangente : $0{,}20$ puis $0{,}05\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$. À mesure que le réactif est consommé, la vitesse baisse.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les deux pentes sont différentes : la vitesse n'est pas constante.
- Si C : La pente est moins négative, mais sa valeur absolue — la vitesse — est plus petite.
- Si D : $0{,}05$ n'est pas nul : la réaction continue, plus lentement.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-eva-001
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: vitesse-de-reaction--vitesse-constante-dans-le-temps
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève écrit : « La concentration du réactif décroît de façon exponentielle, mais la vitesse reste la même du début à la fin, car la réaction est toujours la même. » Comment juger cette phrase ?

**Options**
- A. Fausse : la vitesse est liée à la pente de la courbe, qui diminue quand la concentration baisse
- B. Correcte : la vitesse ne dépend que de la nature de la réaction, pas de l'avancement ni des concentrations, pas de l'avancement ni des concentrations
- C. Correcte : la vitesse ne change pas au cours de la réaction tant que la température reste constante
- D. Fausse : la vitesse augmente au contraire quand la concentration du réactif baisse, car il y a moins d'obstacles

**Réponse correcte** : A

**Feedback correct**
Sur une courbe exponentielle décroissante, la pente (donc la vitesse) est de plus en plus faible : la vitesse dépend de la concentration, et pas seulement de la réaction et de la température.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La nature de la réaction fixe $k$, mais $v = k\,[\ce{X}]^n$ dépend aussi de la concentration.
- Si C : À température constante, $k$ est fixe, mais la vitesse change avec la concentration.
- Si D : C'est l'inverse : la pente se réduit quand le réactif est consommé.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-macro-com-001
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: com
misconception: vitesse-initiale--vitesse-moyenne-confondue
date_validation: 2026-11-08
statut: validated
---

**Question**
Quelle grandeur correspond à la vitesse initiale d'une réaction ?

**Options**
- A. La vitesse instantanée à $t = 0$, donnée par la pente de la tangente à l'origine
- B. La vitesse moyenne calculée sur toute la durée de la réaction, du début jusqu'à la fin
- C. La vitesse instantanée mesurée au moment où le réactif est à demi consommé dans le mélange
- D. La vitesse moyenne entre le début et la fin de la réaction, divisée par deux pour tenir compte du départ pour tenir compte du départ

**Réponse correcte** : A

**Feedback correct**
La vitesse initiale est la vitesse instantanée à $t = 0$, quand les concentrations initiales sont connues avec précision : c'est la pente de la tangente à l'origine.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une moyenne sur toute la réaction mélange des vitesses très différentes, et ne correspond pas à un instant précis.
- Si C : C'est une vitesse instantanée, mais à un autre instant que $t = 0$.
- Si D : Diviser une moyenne par deux ne donne pas la pente à l'origine.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-app-001
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: vitesse-initiale--vitesse-moyenne-confondue
date_validation: 2026-11-08
statut: validated
---

**Question**
La tangente à la courbe $[\ce{X}](t)$ à l'origine passe par le point $(0\ ;\ 0{,}80\ \mathrm{mol/L})$ et coupe l'axe des temps en $t = 200$ s. Quelle est la vitesse initiale de disparition de $\ce{X}$ ?

**Options**
- A. $4{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $2{,}5 \times 10^{2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $0{,}80\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $-4{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$v_0 = \dfrac{0{,}80}{200} = 4{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$ : valeur absolue de la pente de la tangente.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Vous avez inversé le quotient (temps divisé par concentration) : l'unité obtenue serait des s·L·mol⁻¹.
- Si C : $0{,}80$ est la concentration initiale, pas une vitesse : il faut diviser par la durée.
- Si D : Une vitesse de réaction est positive : on prend la valeur absolue de la pente.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-eva-001
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: vitesse-initiale--vitesse-moyenne-confondue
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève mesure $[\ce{X}] = 0{,}80$ mol/L à $t = 0$ et $0{,}50$ mol/L à $t = 100$ s. Il calcule $\dfrac{0{,}80 - 0{,}50}{100}$ et affirme : « J'ai obtenu la vitesse initiale. » Comment juger cette affirmation ?

**Options**
- A. Inexacte : c'est une vitesse moyenne sur 100 s, inférieure à la vitesse initiale puisque la vitesse diminue
- B. Exacte : deux points de mesure suffisent pour obtenir la vitesse initiale de la réaction
- C. Exacte : la vitesse initiale est toujours égale à la vitesse moyenne sur les 100 premières secondes
- D. Inexacte : ce calcul donne en réalité la vitesse instantanée à $t = 100$ s, et non à l'instant initial

**Réponse correcte** : A

**Feedback correct**
La corde entre deux points donne une vitesse moyenne. Comme la courbe est convexe et décroissante, cette moyenne est plus faible que la pente de la tangente en $t = 0$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Deux points éloignés donnent une corde, pas une tangente : on obtient une moyenne.
- Si C : Il n'existe pas de durée fixe de 100 s : la vitesse initiale est une limite en $t = 0$.
- Si D : La corde couvre tout l'intervalle de 0 à 100 s : ce n'est pas la vitesse instantanée à 100 s.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-loi-de-vitesse-symbo-sou-001
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
misconception: loi-de-vitesse--loi-lue-sur-equation-bilan
date_validation: 2026-11-08
statut: validated
---

**Question**
Quelle est la forme générale de la loi de vitesse d'une réaction $\ce{X + Y -> produits}$ ?

**Options**
- A. $v = k\,[\ce{X}]^m\,[\ce{Y}]^n$, où $m$ et $n$ sont déterminés expérimentalement
- B. $v = k\,[\ce{X}]^a\,[\ce{Y}]^b$, où $a$ et $b$ sont les coefficients de l'équation bilan
- C. $v = k\,[\ce{X}]\,[\ce{Y}]$ pour toutes les réactions de ce type
- D. $v = k + [\ce{X}] + [\ce{Y}]$, où $k$ est la vitesse initiale

**Réponse correcte** : A

**Feedback correct**
La loi de vitesse est empirique : les exposants $m$ et $n$ sont des ordres partiels qu'on mesure, et la somme $m+n$ est l'ordre global.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les exposants ne sont pas lus sur les coefficients : ce serait vrai seulement pour une étape élémentaire.
- Si C : Ordre 1 pour chaque réactif est un cas particulier, pas une règle générale.
- Si D : La loi est un produit de puissances des concentrations, pas une somme.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-com-001
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: loi-de-vitesse--loi-lue-sur-equation-bilan
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi ne peut-on pas écrire la loi de vitesse d'une réaction globale directement d'après son équation bilan ?

**Options**
- A. Parce que la loi dépend du mécanisme réel et ne peut se déterminer que par l'expérience
- B. Parce que l'équation bilan contient toujours des coefficients entiers différents de 1, ce qui change les ordres
- C. Parce que la loi de vitesse ne dépend que de la température du milieu, et jamais des concentrations
- D. Parce que l'équation bilan n'est valable qu'à l'équilibre et ne décrit pas la réaction en cours

**Réponse correcte** : A

**Feedback correct**
L'équation bilan résume le résultat global ; la loi de vitesse reflète la façon dont la réaction se déroule, étape par étape. Elle se mesure.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Des coefficients égaux à 1 ne suffiraient pas non plus : la loi reste expérimentale.
- Si C : La loi de vitesse dépend bien des concentrations ; c'est $k$ qui dépend de la température.
- Si D : Le bilan décrit la transformation globale à tout instant, pas seulement à l'équilibre.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-app-001
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: loi-de-vitesse--exposants-sans-donnees
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour la réaction $\ce{A + B -> C}$, on mesure les vitesses initiales suivantes.

| Expérience | $[\ce{A}]_0$ (mol/L) | $[\ce{B}]_0$ (mol/L) | $v_0$ ($\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$) |
|---|---|---|---|
| 1 | $0{,}10$ | $0{,}10$ | $2{,}0 \times 10^{-3}$ |
| 2 | $0{,}20$ | $0{,}10$ | $8{,}0 \times 10^{-3}$ |
| 3 | $0{,}10$ | $0{,}30$ | $6{,}0 \times 10^{-3}$ |

Quelle loi de vitesse en résulte ?

**Options**
- A. $v = k\,[\ce{A}]^2\,[\ce{B}]$
- B. $v = k\,[\ce{A}]\,[\ce{B}]$ (lue sur l'équation bilan)
- C. $v = k\,[\ce{A}]^4\,[\ce{B}]$
- D. $v = k\,[\ce{A}]^2\,[\ce{B}]^3$

**Réponse correcte** : A

**Feedback correct**
Expériences 1 et 2 : $[\ce{A}]$ double et $v_0$ est multipliée par $4$, donc l'ordre en A est $2$. Expériences 1 et 3 : $[\ce{B}]$ triple et $v_0$ est multipliée par $3$, donc l'ordre en B est $1$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette loi serait lue sur l'équation bilan, mais les données donnent d'autres ordres.
- Si C : Le facteur 4 est celui de $v_0$, pas l'exposant : $2^m = 4$ donne $m = 2$.
- Si D : Le facteur 3 est celui de $v_0$ : comme $[\ce{B}]$ a aussi triplé, $3^n = 3$ donne $n = 1$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-app-002
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: loi-de-vitesse--loi-lue-sur-equation-bilan
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour la réaction $2\,\ce{X + Y -> Z}$, on mesure les vitesses initiales suivantes.

| Expérience | $[\ce{X}]_0$ (mol/L) | $[\ce{Y}]_0$ (mol/L) | $v_0$ ($\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$) |
|---|---|---|---|
| 1 | $0{,}20$ | $0{,}20$ | $1{,}5 \times 10^{-4}$ |
| 2 | $0{,}40$ | $0{,}20$ | $1{,}5 \times 10^{-4}$ |
| 3 | $0{,}20$ | $0{,}40$ | $6{,}0 \times 10^{-4}$ |

Quelle loi de vitesse en résulte ?

**Options**
- A. $v = k\,[\ce{Y}]^2$
- B. $v = k\,[\ce{X}]^2\,[\ce{Y}]$ (lue sur l'équation bilan)
- C. $v = k\,[\ce{X}]\,[\ce{Y}]^2$
- D. $v = k\,[\ce{X}]^2\,[\ce{Y}]^2$

**Réponse correcte** : A

**Feedback correct**
Expériences 1 et 2 : $[\ce{X}]$ double et $v_0$ ne change pas, donc l'ordre en X est $0$. Expériences 1 et 3 : $[\ce{Y}]$ double et $v_0$ est multipliée par $4$, donc l'ordre en Y est $2$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'équation bilan suggérerait cet ordre 2 en X, mais la vitesse ne change pas quand $[\ce{X}]$ double.
- Si C : Un ordre 1 en X est contredit par les expériences 1 et 2 : la vitesse reste constante.
- Si D : Le doublement de $[\ce{X}]$ n'a aucun effet sur $v_0$ : son ordre est 0, pas 2.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-ana-001
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: loi-de-vitesse--exposants-sans-donnees
date_validation: 2026-11-08
statut: validated
---

**Question**
On réalise quatre expériences avec les concentrations initiales suivantes en $\ce{A}$ et $\ce{B}$ (en mol/L) : exp. 1 $(0{,}1\ ;\ 0{,}1)$, exp. 2 $(0{,}2\ ;\ 0{,}1)$, exp. 3 $(0{,}2\ ;\ 0{,}2)$, exp. 4 $(0{,}1\ ;\ 0{,}2)$. Quelles paires d'expériences permettent de déterminer l'ordre par rapport à $\ce{A}$ ?

**Options**
- A. Les expériences 1 et 2 (seule $[\ce{A}]$ change)
- B. Les expériences 4 et 3 (seule $[\ce{A}]$ change)
- C. Les expériences 1 et 3 ($[\ce{A}]$ et $[\ce{B}]$ changent tous les deux)
- D. Les expériences 2 et 4 ($[\ce{A}]$ et $[\ce{B}]$ changent tous les deux)

**Réponse correcte** : A, B

**Feedback correct**
Pour isoler l'effet d'un seul réactif, on compare deux expériences où ce réactif seul varie et où les autres concentrations sont identiques.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Quand les deux concentrations changent, on ne sait pas à quel réactif attribuer l'effet sur $v_0$.
- Si D : Les concentrations des deux réactifs diffèrent : l'effet de A et celui de B sont mélangés.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-eva-001
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: loi-de-vitesse--loi-lue-sur-equation-bilan
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève écrit, pour $2\,\ce{NO} + \ce{O2} \rightarrow 2\,\ce{NO2}$ : « La loi de vitesse est $v = k\,[\ce{NO}]^2\,[\ce{O2}]$, je l'ai lue sur l'équation. » Comment juger sa démarche ?

**Options**
- A. Non justifiée : une loi de vitesse se détermine par l'expérience ou par le mécanisme, pas à partir du bilan
- B. Justifiée : les exposants de la loi de vitesse sont toujours égaux aux coefficients stœchiométriques
- C. Justifiée : les coefficients de l'équation bilan donnent directement les ordres pour toute réaction totale
- D. Non justifiée : l'ordre en NO est forcément 1 pour toute réaction globale, quel que soit le bilan

**Réponse correcte** : A

**Feedback correct**
La loi proposée peut se révéler exacte par hasard, mais le raisonnement est faux : seules des mesures (ou un mécanisme) permettent d'écrire la loi d'une réaction globale.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce n'est pas une règle générale : l'ordre et le coefficient sont deux grandeurs indépendantes.
- Si C : Qu'une réaction soit totale ne change rien : la loi reste expérimentale.
- Si D : Rien n'impose un ordre 1 : l'ordre est mesuré et peut valoir 0, 1, 2…

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-macro-com-001
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: com
misconception: ordre-de-reaction--ordre-egal-coefficient
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction est d'ordre $2$ par rapport à $\ce{A}$. On triple $[\ce{A}]$, les autres concentrations restant identiques. Par quel facteur la vitesse est-elle multipliée ?

**Options**
- A. 9
- B. 3
- C. 6
- D. 2

**Réponse correcte** : A

**Feedback correct**
Avec $v = k\,[\ce{A}]^2$, tripler $[\ce{A}]$ multiplie $v$ par $3^2$, soit $9$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce serait le cas pour un ordre 1.
- Si C : Ce serait $3 \times 2$ : on multiplie l'exposant au lieu de l'élever.
- Si D : Le facteur $2$ est l'ordre, pas l'effet d'un triplement.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-com-001
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: ordre-de-reaction--ordre-egal-coefficient
date_validation: 2026-11-08
statut: validated
---

**Question**
Comment l'ordre d'une réaction par rapport à un réactif est-il relié à son coefficient stœchiométrique ?

**Options**
- A. Ils sont indépendants : l'ordre se mesure, alors que le coefficient vient de l'équation bilan
- B. Ils sont toujours égaux pour les réactions totales, puisque la réaction consomme les réactifs jusqu'au bout, puisque la réaction consomme les réactifs jusqu'au bout
- C. L'ordre de la réaction est la somme des coefficients des réactifs de l'équation bilan
- D. Ils ne sont égaux qu'à haute température, quand toutes les collisions sont devenues efficaces, quand toutes les collisions sont devenues efficaces

**Réponse correcte** : A

**Feedback correct**
Le coefficient est un nombre de moles dans le bilan ; l'ordre est un exposant mesuré dans la loi de vitesse. Pour $2\,\ce{N2O5} \rightarrow 4\,\ce{NO2} + \ce{O2}$, l'ordre en $\ce{N2O5}$ est $1$ et non $2$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Il existe des réactions totales dont l'ordre diffère du coefficient (la décomposition de N₂O₅).
- Si C : L'ordre global est la somme des ordres partiels, pas des coefficients.
- Si D : La température ne relie pas ordre et coefficient : ils sont indépendants à toute température.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-app-001
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: ordre-de-reaction--ordre-egal-coefficient
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction suit la loi $v = k\,[\ce{A}]\,[\ce{B}]^2$. On double $[\ce{A}]$ et on triple $[\ce{B}]$. Par quel facteur la vitesse est-elle multipliée ?

**Options**
- A. 18
- B. 6
- C. 8
- D. 36

**Réponse correcte** : A

**Feedback correct**
$v$ est multipliée par $2^1 \times 3^2$, soit $2 \times 9 = 18$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est $2 \times 3$ : les exposants ne sont pas pris en compte.
- Si C : C'est $2^3$ : l'ordre global $3$ est utilisé comme exposant du seul doublement.
- Si D : Ce serait $(2 \times 3)^2$ : l'exposant 2 ne porte que sur $[\ce{B}]$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-ana-001
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: ordre-de-reaction--ordre-zero-depend-concentration
date_validation: 2026-11-08
statut: validated
---

**Question**
On suit $[\ce{A}]$ au cours du temps : on obtient une droite décroissante de pente $-0{,}020\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$ jusqu'à la consommation complète de $\ce{A}$. Quel ordre et quelle vitesse en déduit-on ?

**Options**
- A. Ordre $0$ : la vitesse est constante, égale à $0{,}020\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. Ordre $1$ : la pente de la courbe de $[\ce{A}]$ est proportionnelle à $[\ce{A}]$ à chaque instant
- C. Ordre $2$ : la droite obtenue montre que la vitesse double quand $[\ce{A}]$ double, comme attendu
- D. On ne peut rien conclure sans connaître la valeur de $k$ et celle de $[\ce{A}]_0$ pour cette expérience

**Réponse correcte** : A

**Feedback correct**
Une droite signifie une pente constante, donc une vitesse indépendante de la concentration : c'est l'ordre $0$ ($v = k$).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : À l'ordre 1, la pente diminuerait avec $[\ce{A}]$ : la courbe ne serait pas une droite.
- Si C : À l'ordre 2, la courbe s'aplatirait nettement plus vite : pas de droite non plus.
- Si D : La constance de la pente suffit : elle donne directement l'ordre 0 et $v = 0{,}020$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-eva-001
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: ordre-de-reaction--ordre-egal-coefficient
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour $2\,\ce{N2O5} \rightarrow 4\,\ce{NO2} + \ce{O2}$, un élève affirme : « L'ordre par rapport à $\ce{N2O5}$ est $2$, parce que son coefficient est $2$. » Comment juger cette phrase ?

**Options**
- A. Non justifiée : l'ordre est expérimental, et pour cette réaction il vaut $1$ ($v = k\,[\ce{N2O5}]$)
- B. Justifiée : l'ordre est toujours égal au coefficient stœchiométrique du réactif dans l'équation
- C. Fausse : l'ordre est $4$, car c'est le coefficient de $\ce{NO2}$ dans l'équation bilan écrite
- D. Fausse : l'ordre est $0$, puisque l'un des produits formés est un gaz qui quitte le milieu

**Réponse correcte** : A

**Feedback correct**
Les ordres et les coefficients n'ont pas de lien nécessaire : la décomposition de $\ce{N2O5}$ est d'ordre $1$ alors que son coefficient est $2$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce lien n'existe pas : c'est précisément ce que cette réaction illustre.
- Si C : Les coefficients des produits n'ont aucun lien avec les ordres de la loi de vitesse.
- Si D : L'état physique du produit ne détermine pas l'ordre.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-eva-002
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: ordre-de-reaction--ordre-zero-depend-concentration
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction est d'ordre $0$ par rapport à $\ce{A}$. Un élève dit : « Si je double $[\ce{A}]$, la vitesse double encore : plus de molécules, plus de chocs. » Comment juger cette phrase ?

**Options**
- A. Fausse : à l'ordre $0$, la vitesse ne dépend pas de $[\ce{A}]$ tant que $\ce{A}$ n'est pas épuisé
- B. Correcte : plus de molécules signifie toujours plus de chocs, donc une vitesse plus grande quel que soit l'ordre
- C. Fausse : la vitesse est divisée par deux quand on double la concentration, puisque les molécules se gênent
- D. Correcte, mais seulement pour la toute première seconde de la réaction, avant que $\ce{A}$ ne se consomme

**Réponse correcte** : A

**Feedback correct**
À l'ordre $0$, $v = k$ : la vitesse est indépendante de $[\ce{A}]$. Plus de molécules ne signifie pas plus de réactions par seconde quand une autre étape (surface saturée, étape préalable) limite le rythme.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Pour l'ordre 0, la vitesse reste constante quand la concentration change : l'argument des chocs ne suffit pas.
- Si C : Aucune loi de vitesse ne prévoit de ralentissement par encombrement ici : $v$ reste constante.
- Si D : La vitesse reste indépendante de $[\ce{A}]$ pendant toute la durée de la réaction.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-eva-003
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: ordre-de-reaction--ordre-zero-pas-de-reaction
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction est d'ordre $0$ par rapport à $\ce{A}$. Un élève en conclut : « Cela signifie que $\ce{A}$ ne participe pas à la réaction, puisque son exposant est nul. » Comment juger cette conclusion ?

**Options**
- A. Fausse : $\ce{A}$ est bien consommé ; l'ordre $0$ signifie seulement que la vitesse ne dépend pas de sa concentration
- B. Correcte : un exposant nul retire $\ce{A}$ de la réaction, qui ne le consomme donc pas du tout
- C. Correcte : un ordre nul signifie que la réaction n'a pas lieu, puisque rien ne dépend de $\ce{A}$
- D. Fausse : l'ordre $0$ signifie que la vitesse est nulle dès le départ, et que la réaction ne démarre pas

**Réponse correcte** : A

**Feedback correct**
L'ordre $0$ décrit la façon dont la vitesse dépend de $[\ce{A}]$ : elle n'en dépend pas. $\ce{A}$ est toujours un réactif consommé par la réaction.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un exposant nul retire $[\ce{A}]$ de la loi de vitesse, pas $\ce{A}$ de la transformation.
- Si C : Une réaction d'ordre 0 a bien lieu, à une vitesse constante égale à $k$.
- Si D : La vitesse vaut $k$, qui n'est pas nul : la réaction se déroule.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-sou-001
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
misconception: constante-de-vitesse--k-independante-de-la-temperature
date_validation: 2026-11-08
statut: validated
---

**Question**
De quoi la constante de vitesse $k$ d'une réaction donnée dépend-elle ?

**Options**
- A. De la température (et de la présence d'un catalyseur), mais pas des concentrations
- B. Des concentrations des réactifs à l'instant considéré, qui diminuent au cours de la réaction, qui diminuent au cours de la réaction
- C. De rien : c'est une constante universelle, identique pour toutes les réactions et à toute température
- D. De la quantité de produit déjà formé au moment où l'on mesure la vitesse de la réaction au moment où l'on mesure la vitesse de la réaction

**Réponse correcte** : A

**Feedback correct**
$k$ est propre à chaque réaction et ne change pas quand les concentrations évoluent ; en revanche elle varie avec la température et avec le catalyseur.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce sont les concentrations qui varient dans $v = k\,[\ce{A}]^m$ ; $k$ reste fixe à température donnée.
- Si C : Elle est propre à chaque réaction et dépend de $T$ : ce n'est pas une constante universelle.
- Si D : La quantité de produit formé n'intervient pas dans $k$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-com-001
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: constante-de-vitesse--k-independante-de-la-temperature
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi appelle-t-on $k$ une « constante » de vitesse ?

**Options**
- A. Parce qu'elle ne change pas quand les concentrations évoluent au cours de la réaction, à température donnée
- B. Parce qu'elle ne change jamais, même quand on modifie la température ou qu'on ajoute un catalyseur ou qu'on ajoute un catalyseur
- C. Parce qu'elle prend la même valeur pour toutes les réactions qui se déroulent à une température donnée
- D. Parce qu'elle vaut toujours $1$ lorsque toutes les concentrations des réactifs valent $1$ mol/L

**Réponse correcte** : A

**Feedback correct**
$k$ reste fixe tant que la température ne change pas : c'est ce qui permet de prédire la vitesse en fonction de la concentration seule.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Elle dépend de la température : elle est constante vis-à-vis de la concentration, pas vis-à-vis de $T$.
- Si C : Chaque réaction a son propre $k$.
- Si D : Une valeur de 1 pour des concentrations de 1 mol/L n'est vraie que pour un $k$ particulier, pas en général.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-app-001
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: constante-de-vitesse--unites-toujours-s-moins-1
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction a pour loi de vitesse $v = k\,[\ce{A}]\,[\ce{B}]$ (ordre global $2$). Quelle est l'unité de $k$ ?

**Options**
- A. $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$
- B. $\mathrm{s^{-1}}$
- C. $\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $\mathrm{L^2 \cdot mol^{-2} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$k = \dfrac{v}{[\ce{A}][\ce{B}]}$ s'exprime en $\dfrac{\mathrm{mol \cdot L^{-1} \cdot s^{-1}}}{\mathrm{mol^2 \cdot L^{-2}}} = \mathrm{L \cdot mol^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette unité vaut pour l'ordre global 1 seulement.
- Si C : C'est l'unité d'une vitesse, pas d'une constante de vitesse d'ordre 2.
- Si D : Cette unité correspond à l'ordre global 3.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-eva-001
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: constante-de-vitesse--k-independante-de-la-temperature
date_validation: 2026-11-08
statut: validated
---

**Question**
À $300$ K, $k = 2 \times 10^{-3}\ \mathrm{s^{-1}}$. Un élève dit : « $k$ est une constante, donc à $350$ K elle vaudra encore $2 \times 10^{-3}\ \mathrm{s^{-1}}$. » Comment juger cette phrase ?

**Options**
- A. Fausse : $k$ est constante par rapport aux concentrations, mais elle dépend de la température
- B. Correcte : une constante ne dépend d'aucune condition expérimentale, ni de la température ni du solvant, ni de la température ni du solvant
- C. Fausse : $k$ est constante par rapport aux concentrations, mais elle diminue quand la température augmente
- D. Correcte : seul un catalyseur peut modifier la valeur de $k$, la température n'a aucun effet sur elle

**Réponse correcte** : A

**Feedback correct**
Le mot « constante » signifie indépendante de la concentration. Un chauffage modifie $k$ (loi d'Arrhenius) et accélère donc la réaction.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Elle ne dépend pas des concentrations, mais elle dépend de la température.
- Si C : Elle augmente avec la température dans la loi d'Arrhenius, elle ne diminue pas.
- Si D : La température modifie aussi $k$ : un catalyseur n'est pas le seul facteur.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-temps-de-demi-reaction-symbo-sou-001
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
misconception: temps-de-demi-reaction--t-demi-depend-concentration-initiale
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour une réaction d'ordre $1$ de constante $k$, quelle est l'expression du temps de demi-réaction ?

**Options**
- A. $t_{1/2} = \dfrac{\ln 2}{k}$
- B. $t_{1/2} = \dfrac{1}{k}$
- C. $t_{1/2} = \dfrac{[\ce{A}]_0}{2k}$
- D. $t_{1/2} = \dfrac{2}{k}$

**Réponse correcte** : A

**Feedback correct**
$[\ce{A}] = [\ce{A}]_0\,e^{-kt}$ vaut $[\ce{A}]_0/2$ quand $kt = \ln 2$ : $t_{1/2} = \ln 2 / k$, indépendant de $[\ce{A}]_0$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $1/k$ est le temps caractéristique, qui correspond à une baisse de 63 %, pas de 50 %.
- Si C : Cette forme dépend de $[\ce{A}]_0$ : elle correspond à l'ordre 0.
- Si D : Le facteur 2 n'apparaît pas ainsi : on utilise $\ln 2$.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-com-001
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: temps-de-demi-reaction--t-demi-depend-concentration-initiale
date_validation: 2026-11-08
statut: validated
---

**Question**
Pour une réaction d'ordre $1$, le temps de demi-réaction est de $40$ s avec $[\ce{A}]_0 = 0{,}80$ mol/L. À la même température, quel est-il pour $[\ce{A}]_0 = 0{,}20$ mol/L ?

**Options**
- A. $40$ s
- B. $10$ s
- C. $160$ s
- D. $20$ s

**Réponse correcte** : A

**Feedback correct**
Pour l'ordre $1$, $t_{1/2} = \ln 2 / k$ ne dépend pas de la concentration initiale : il reste $40$ s.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce serait le cas si $t_{1/2}$ était proportionnel à $[\ce{A}]_0$, ce qui n'est pas vrai à l'ordre 1.
- Si C : Une concentration plus faible ne rallonge pas $t_{1/2}$ à l'ordre 1.
- Si D : Aucune proportionnalité avec la concentration initiale à l'ordre 1.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-app-001
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: temps-de-demi-reaction--deux-demi-vies-reaction-terminee
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction d'ordre $1$ a une constante $k = 1{,}5 \times 10^{-2}\ \mathrm{min^{-1}}$. Quelle fraction du réactif initial reste-t-il après $92{,}4$ min ?

**Options**
- A. $25\ \%$
- B. $50\ \%$
- C. $12{,}5\ \%$
- D. $0\ \%$

**Réponse correcte** : A

**Feedback correct**
$t_{1/2} = \ln 2 / k = 46{,}2$ min ; $92{,}4$ min correspondent à deux demi-réactions : il reste $(1/2)^2$, soit $25\ \%$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $50\ \%$ resterait après une seule demi-réaction ($46{,}2$ min).
- Si C : $12{,}5\ \%$ correspond à trois demi-réactions.
- Si D : Une exponentielle ne s'annule pas en un temps fini : il reste du réactif.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-app-002
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: temps-de-demi-reaction--deux-demi-vies-reaction-terminee
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction d'ordre $1$ a une constante $k = 6{,}0 \times 10^{-4}\ \mathrm{s^{-1}}$. Quelle fraction du réactif initial reste-t-il après $3\,465$ s ?

**Options**
- A. $12{,}5\ \%$
- B. $25\ \%$
- C. $37{,}5\ \%$
- D. $0\ \%$

**Réponse correcte** : A

**Feedback correct**
$t_{1/2} = \ln 2 / k = 1155$ s ; $3\,465$ s correspondent à trois demi-réactions : il reste $(1/2)^3$, soit $12{,}5\ \%$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $25\ \%$ correspond à deux demi-réactions, pas trois.
- Si C : $37{,}5\ \%$ serait $3 \times 12{,}5\ \%$ : on ne multiplie pas, on élève $1/2$ à la puissance 3.
- Si D : Il reste $12{,}5\ \%$ de réactif, pas zéro.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-ana-001
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: temps-de-demi-reaction--t-demi-depend-concentration-initiale
date_validation: 2026-11-08
statut: validated
---

**Question**
On mesure $[\ce{A}] = 0{,}80$ mol/L à $t = 0$, $0{,}40$ à $30$ s, $0{,}20$ à $60$ s et $0{,}10$ à $90$ s. Que peut-on conclure sur cette réaction ?

**Options**
- A. Le temps de demi-réaction vaut $30$ s à chaque fois : c'est cohérent avec un ordre $1$
- B. Le temps de demi-réaction vaut $90$ s, soit la durée totale de la mesure effectuée par l'élève
- C. La concentration diminue régulièrement au cours du temps : c'est cohérent avec un ordre $0$
- D. Le temps de demi-réaction augmente au fil des mesures : c'est cohérent avec un ordre $2$

**Réponse correcte** : A

**Feedback correct**
La concentration est divisée par $2$ toutes les $30$ s : $t_{1/2}$ est constant, ce qui caractérise l'ordre $1$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $90$ s est la durée de la mesure, pas le temps nécessaire pour diviser la concentration par deux.
- Si C : À l'ordre 0, $[\ce{A}]$ baisserait de la même quantité à chaque intervalle, pas de la même fraction.
- Si D : À l'ordre 2, $t_{1/2}$ doublerait à chaque demi-réaction, ce qui n'est pas observé.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-eva-001
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: temps-de-demi-reaction--deux-demi-vies-reaction-terminee
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève dit : « Pour une réaction d'ordre $1$, après deux temps de demi-réaction, tout le réactif est consommé. » Comment juger cette phrase ?

**Options**
- A. Fausse : il reste encore $25\ \%$ du réactif ; chaque demi-réaction divise la quantité restante par deux
- B. Correcte : deux demi-réactions successives font un tout, donc la réaction est alors terminée, sans réactif restant
- C. Fausse : il reste encore $50\ \%$ du réactif, puisque le temps de demi-réaction n'a été écoulé qu'une fois
- D. Fausse : il reste $12{,}5\ \%$ du réactif, car trois demi-réactions se sont écoulées depuis le début

**Réponse correcte** : A

**Feedback correct**
Après $t_{1/2}$ il reste $1/2$, après $2\,t_{1/2}$ il reste $1/4$, et ainsi de suite : la concentration n'atteint jamais strictement zéro.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Deux moitiés successives sont $1/2$ puis $1/4$ de la quantité initiale, pas $1/2 + 1/2$.
- Si C : Il reste $50\ \%$ après une seule demi-réaction.
- Si D : $12{,}5\ \%$ restent après trois demi-réactions.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-loi-d-arrhenius-symbo-sou-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-11-08
statut: validated
---

**Question**
Quelle est l'expression de la loi d'Arrhenius pour la constante de vitesse $k$ ?

**Options**
- A. $k = A\,e^{-E_a/(RT)}$
- B. $k = A\,e^{+E_a/(RT)}$
- C. $k = A\,E_a/(RT)$
- D. $k = A\,e^{-\Delta_rG^\circ/(RT)}$

**Réponse correcte** : A

**Feedback correct**
$k=A\,e^{-E_a/(RT)}$ : plus la barrière $E_a$ est haute (ou plus $T$ est basse), plus $k$ est petite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le signe de l'exposant est inversé : $k$ augmenterait avec $E_a$.
- Si C : Le facteur exponentiel est essentiel : $k$ varie très vite avec $T$ et $E_a$.
- Si D : C'est la forme de $K=e^{-\Delta_rG^\circ/(RT)}$, qui décrit l'équilibre, pas la vitesse.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-energie-activation-symbo-sou-002
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
misconception: energie-activation--energie-cinetique-moyenne
date_validation: 2026-11-08
statut: validated
---

**Question**
Que désigne l'énergie d'activation $E_a$ d'une réaction ?

**Options**
- A. L'énergie minimale à fournir aux réactifs pour atteindre le sommet de la barrière
- B. L'énergie cinétique moyenne des molécules de réactifs à la température de travail
- C. L'énergie libérée par la réaction sous forme de chaleur vers le milieu
- D. La différence d'énergie entre les produits et les réactifs de la réaction

**Réponse correcte** : A

**Feedback correct**
$E_a$ se mesure des réactifs au sommet de la barrière ; elle contrôle la vitesse. Elle ne dépend ni de l'énergie moyenne des molécules, ni de $\Delta_rH^\circ$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'énergie cinétique moyenne dépend de $T$ ; $E_a$ est une propriété de la réaction. Seules les molécules les plus énergétiques franchissent la barrière.
- Si C : L'énergie libérée est liée à $\Delta_rH^\circ$ (réactifs → produits), pas à la barrière.
- Si D : C'est $\Delta_rH^\circ$ : la barrière se mesure depuis les réactifs jusqu'au sommet.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-energie-activation-macro-com-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: com
misconception: energie-activation--favorable-egale-rapide
date_validation: 2026-11-08
statut: validated
---

**Question**
Un mélange de $\ce{H2}$ et de $\ce{O2}$ reste inerte à $25\,^\circ$C, alors que $\Delta_rG^\circ=-237$ kJ·mol⁻¹. Quelle explication est correcte ?

**Options**
- A. La réaction est favorable mais sa barrière est élevée : à $25\,^\circ$C presque aucune collision n'est assez énergétique
- B. La réaction est en réalité défavorable à $25\,^\circ$C, malgré la valeur de $\Delta_rG^\circ$ qui est indiquée dans l'énoncé
- C. $\Delta_rG^\circ$ ne s'applique qu'à haute température, donc il n'y a aucune réaction possible à $25\,^\circ$C
- D. Le mélange est déjà à l'équilibre à $25\,^\circ$C, donc plus aucune réaction n'est possible dans ce système

**Réponse correcte** : A

**Feedback correct**
Favorable ne veut pas dire rapide. Une étincelle ou un catalyseur de platine permettent de franchir la barrière : la réaction se déroule alors presque totalement.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Avec $\Delta_rG^\circ=-237$ kJ·mol⁻¹, la réaction est très favorable ($K\approx10^{41}$).
- Si C : $\Delta_rG^\circ$ est défini à $298$ K : il décrit bien la situation à $25\,^\circ$C.
- Si D : À l'équilibre il ne resterait pratiquement que de l'eau, pas un mélange $\ce{H2}$/$\ce{O2}$.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-energie-activation-parti-com-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: parti
type: com
date_validation: 2026-11-08
statut: validated
---

**Question**
Sur un profil énergétique, que représente le sommet de la barrière au niveau des particules ?

**Options**
- A. Un arrangement instable (complexe activé) : liaisons des réactifs en partie rompues, celles des produits en partie formées
- B. La molécule de produit la plus stable que l'on puisse isoler et conserver à la fin de la réaction
- C. Le moment où le système atteint l'équilibre chimique, les concentrations cessant alors d'évoluer
- D. La collision où les molécules sont les plus proches l'une de l'autre, quelle que soit leur énergie cinétique cinétique

**Réponse correcte** : A

**Feedback correct**
Le sommet correspond à l'état de transition (complexe activé), qui n'est pas isolable. Une collision n'est efficace que si les molécules apportent assez d'énergie pour l'atteindre et s'orientent correctement.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le produit stable est au creux de la courbe de droite, pas au sommet.
- Si C : L'équilibre est atteint sur une échelle de temps, ce n'est pas une position sur le profil.
- Si D : Toutes les collisions n'aboutissent pas : seules celles qui atteignent le sommet donnent une réaction.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-energie-activation-symbo-com-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: energie-activation--exothermique-egale-barriere-basse
date_validation: 2026-11-08
statut: validated
---

**Question**
Sur un profil énergétique d'une réaction exothermique, comment se lisent $E_a$ et $\Delta_rH^\circ$ ?

**Options**
- A. $E_a$ : des réactifs au sommet ; $\Delta_rH^\circ$ : des réactifs aux produits
- B. $E_a$ : des produits au sommet ; $\Delta_rH^\circ$ : des réactifs au sommet
- C. $E_a$ et $\Delta_rH^\circ$ sont la même hauteur : plus la réaction est exothermique, plus la barrière est basse
- D. $E_a$ : des réactifs aux produits ; $\Delta_rH^\circ$ : des réactifs au sommet

**Réponse correcte** : A

**Feedback correct**
Deux grandeurs distinctes : la barrière à franchir ($E_a$) et le bilan énergétique ($\Delta_rH^\circ$). Une réaction fortement exothermique peut avoir une barrière haute (combustions) ou basse (neutralisation).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La barrière se compte depuis les réactifs, pas depuis les produits.
- Si C : Il n'y a pas de lien général : $E_a$ et $\Delta_rH^\circ$ sont indépendants.
- Si D : Les deux lectures sont échangées : l'écart réactifs → produits est $\Delta_rH^\circ$.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-loi-d-arrhenius-symbo-app-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: loi-d-arrhenius--vitesse-double-tous-les-10-degres
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction a $E_a=50$ kJ·mol⁻¹. De quel facteur $k$ est-elle multipliée quand la température passe de $298$ K à $308$ K ?

**Options**
- A. Environ $1{,}9$
- B. Environ $1{,}03$ (rapport $308/298$)
- C. Exactement $2$ (règle des $10$ °C)
- D. Environ $0{,}5$

**Réponse correcte** : A

**Feedback correct**
$\ln\dfrac{k(308)}{k(298)} = \dfrac{50\,000}{8{,}314}\left(\dfrac{1}{298}-\dfrac{1}{308}\right)=0{,}655$, d'où un facteur $e^{0{,}655}\approx1{,}9$. La règle « ×2 tous les $10$ °C » n'est qu'une approximation valable pour $E_a\approx50$ kJ·mol⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $k$ n'est pas proportionnelle à $T$ : $T$ intervient dans un exposant.
- Si C : La valeur exacte dépend de $E_a$ ; pour $E_a=150$ kJ·mol⁻¹ le facteur serait environ $7$.
- Si D : $k$ augmente avec $T$ : le facteur est supérieur à $1$.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-energie-activation-symbo-app-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: energie-activation--exothermique-egale-barriere-basse
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction exothermique ($\Delta_rH^\circ=-40$ kJ·mol⁻¹) a $E_a=100$ kJ·mol⁻¹. Quelle est l'énergie d'activation de la réaction inverse ?

**Options**
- A. $140$ kJ·mol⁻¹
- B. $60$ kJ·mol⁻¹
- C. $40$ kJ·mol⁻¹
- D. $100$ kJ·mol⁻¹

**Réponse correcte** : A

**Feedback correct**
$E_{a,\text{inverse}} = E_a - \Delta_rH^\circ = 100-(-40)=140$ kJ·mol⁻¹ : pour revenir des produits, il faut gravir la barrière de plus bas.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : On a additionné $\Delta_rH^\circ$ avec son signe ($100+(-40)$) au lieu de le soustraire.
- Si C : $40$ kJ·mol⁻¹ est l'écart entre réactifs et produits, pas la hauteur de la barrière inverse.
- Si D : Les barrières directe et inverse ne sont égales que si $\Delta_rH^\circ=0$.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-catalyseur-symbo-app-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-08
statut: validated
---

**Question**
Un catalyseur abaisse $E_a$ de $100$ à $70$ kJ·mol⁻¹ (même facteur $A$, $298$ K). De quel facteur $k$ est-elle multipliée ?

**Options**
- A. Environ $2\times10^{5}$
- B. Environ $1{,}4$ (rapport $100/70$)
- C. Environ $1{,}0$ (calcul fait avec $E_a$ en kJ au lieu de J)
- D. Environ $5\times10^{-6}$

**Réponse correcte** : A

**Feedback correct**
$\dfrac{k'}{k}=e^{(100\,000-70\,000)/(8{,}314\times298)}=e^{12{,}1}\approx1{,}8\times10^{5}$ : un gain de $30$ kJ·mol⁻¹ sur la barrière accélère la réaction d'un facteur énorme, sans modifier $K$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le rapport des énergies n'est pas le bon calcul : $E_a$ est dans un exposant.
- Si C : Il faut exprimer $E_a$ en J·mol⁻¹ pour la combiner avec $R$ en J·mol⁻¹·K⁻¹.
- Si D : Le sens est inversé : abaisser la barrière augmente $k$.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-energie-activation-symbo-ana-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: energie-activation--favorable-egale-rapide
date_validation: 2026-11-08
statut: validated
---

**Question**
À $298$ K : réaction A, $\Delta_rG^\circ=-50$ kJ·mol⁻¹ et $E_a=30$ kJ·mol⁻¹ ; réaction B, $\Delta_rG^\circ=-200$ kJ·mol⁻¹ et $E_a=180$ kJ·mol⁻¹ (même facteur $A$). Quelles affirmations sont correctes ?

**Options**
- A. B est plus favorable thermodynamiquement que A ($K$ plus grande)
- B. A est plus rapide que B à $298$ K ; le facteur $e^{-E_a/(RT)}$ vaut environ $5{,}5\times10^{-6}$ pour A et $3\times10^{-32}$ pour B
- C. B est plus rapide que A, car son $\Delta_rG^\circ$ est plus négatif
- D. A est moins favorable que B, donc A ne se produit pas

**Réponse correcte** : A, B

**Feedback correct**
$K$ se lit sur $\Delta_rG^\circ$ ; la vitesse se lit sur $E_a$. A a $e^{-30\,000/(8{,}314\times298)}=e^{-12{,}1}\approx5{,}5\times10^{-6}$, B a $e^{-180\,000/(8{,}314\times298)}=e^{-72{,}7}\approx3\times10^{-32}$ : B est extrêmement lente à $298$ K malgré son $\Delta_rG^\circ$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : La vitesse n'est pas contrôlée par $\Delta_rG^\circ$ mais par la barrière.
- Si D : A est favorable ($\Delta_rG^\circ<0$) : « moins favorable » ne veut pas dire « défavorable », et sa barrière est basse.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-catalyseur-symbo-ana-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: catalyseur--catalyseur-augmente-rendement
date_validation: 2026-11-08
statut: validated
---

**Question**
On ajoute un catalyseur à une réaction réversible exothermique. Quelles affirmations sont correctes ?

**Options**
- A. $E_a$ diminue pour la réaction directe comme pour la réaction inverse
- B. $K$ et $\Delta_rG^\circ$ ne changent pas : l'équilibre est atteint plus vite, mais la composition finale est la même
- C. $K$ augmente : le catalyseur déplace l'équilibre vers les produits
- D. $\Delta_rG^\circ$ devient plus négatif, car la réaction est plus rapide

**Réponse correcte** : A, B

**Feedback correct**
Le catalyseur offre un chemin de plus basse barrière entre les mêmes réactifs et les mêmes produits : les niveaux de départ et d'arrivée, donc $\Delta_rG^\circ$ et $K$, ne changent pas. Il accélère aller et retour dans les mêmes proportions.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : $K$ est fixée par $\Delta_rG^\circ$ et $T$ seulement : un catalyseur ne modifie pas l'équilibre.
- Si D : $\Delta_rG^\circ$ ne dépend que des états initial et final, pas du chemin suivi.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-energie-activation-symbo-eva-001
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: energie-activation--exothermique-egale-barriere-basse
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève écrit : « Cette réaction est très exothermique ($\Delta_rH^\circ=-800$ kJ·mol⁻¹), donc son énergie d'activation est faible et elle sera rapide. » Comment juger cette phrase ?

**Options**
- A. Fausse : $E_a$ et $\Delta_rH^\circ$ sont indépendants ; une combustion très exothermique peut avoir une barrière élevée
- B. Correcte : plus une réaction libère d'énergie, plus sa barrière d'énergie d'activation est basse
- C. Correcte : l'énergie libérée est utilisée pour franchir la barrière, donc cette dernière ne peut pas être élevée
- D. Fausse : une réaction exothermique a toujours une énergie d'activation plus élevée qu'une endothermique

**Réponse correcte** : A

**Feedback correct**
La barrière est mesurée des réactifs au sommet ; l'exothermie compare réactifs et produits. Le méthane brûle avec $\Delta_rH^\circ=-891$ kJ·mol⁻¹, mais il ne s'enflamme pas seul : il faut une amorce.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Aucune loi générale ne relie les deux : ce sont deux lectures différentes du profil.
- Si C : L'énergie libérée à la fin du chemin ne réduit pas la hauteur de la barrière à gravir au début.
- Si D : Il n'existe pas non plus de lien inverse : les deux grandeurs sont indépendantes.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-energie-activation-symbo-eva-002
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: energie-activation--temperature-modifie-ea
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève affirme : « Quand on chauffe, l'énergie d'activation diminue : c'est pour cela que la réaction va plus vite. » Comment juger cette phrase ?

**Options**
- A. Fausse : $E_a$ ne change pas avec $T$ ; c'est la fraction des collisions assez énergétiques, $e^{-E_a/(RT)}$, qui augmente
- B. Correcte : chauffer abaisse la barrière d'énergie d'activation, exactement comme le fait un catalyseur
- C. Correcte : à haute température la barrière d'énergie d'activation disparaît complètement
- D. Fausse : chauffer augmente $E_a$, mais les collisions deviennent aussi beaucoup plus fréquentes

**Réponse correcte** : A

**Feedback correct**
Dans la loi d'Arrhenius, $E_a$ est un paramètre de la réaction. En chauffant, la barrière reste la même mais une plus grande proportion de collisions la franchit : $k$ augmente. Seul un catalyseur abaisse $E_a$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un catalyseur abaisse la barrière en changeant de chemin ; la température ne le fait pas.
- Si C : La barrière ne disparaît pas à haute température : elle est simplement franchie plus souvent.
- Si D : $E_a$ ne change pas du tout, ni vers le haut ni vers le bas.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-loi-d-arrhenius-parti-com-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: parti
type: com
misconception: energie-activation--temperature-modifie-ea
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi une élévation de température augmente-t-elle fortement la vitesse d'une réaction ?

**Options**
- A. La proportion de particules dont l'énergie dépasse le seuil $E_a$ augmente nettement
- B. L'énergie d'activation de la réaction diminue quand la température du milieu augmente, ce qui accélère tout
- C. L'énergie cinétique moyenne de toutes les particules devient égale à l'énergie d'activation de la réaction
- D. Le nombre de particules présentes dans le récipient augmente avec la température du milieu réactionnel

**Réponse correcte** : A

**Feedback correct**
À plus haute température, la distribution des énergies s'étale : une fraction bien plus grande de particules dépasse le seuil $E_a$. Le nombre de collisions croît peu ; c'est la fraction efficace qui explose.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $E_a$ est une propriété de la réaction : elle ne dépend pas de la température.
- Si C : À $300$ K, l'énergie cinétique moyenne est de l'ordre de quelques kJ/mol, très inférieure à $E_a$ : seules quelques particules dépassent le seuil.
- Si D : Le nombre de particules ne change pas en chauffant à volume constant.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-d-arrhenius-symbo-com-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: loi-d-arrhenius--k-proportionnel-a-temperature
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi la constante de vitesse $k$ n'est-elle pas proportionnelle à la température $T$ ?

**Options**
- A. Parce que $T$ intervient dans l'exposant de $k = A\,e^{-E_a/RT}$ : $k$ varie de façon exponentielle
- B. Parce que $k$ est en réalité proportionnelle à $T$ pour toute réaction courante, ce qui donne un effet fort, ce qui donne un effet fort
- C. Parce que le facteur $A$ diminue exactement comme $1/T$ quand la température augmente, d'où l'effet quand la température augmente, d'où l'effet
- D. Parce que $E_a$ augmente avec $T$ et que cette augmentation compense en partie la hausse de la température

**Réponse correcte** : A

**Feedback correct**
$T$ figure au dénominateur d'un exposant : une petite élévation de $T$ peut multiplier $k$ par un facteur important, bien au-delà d'une simple proportion.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La proportionnalité décrirait un doublement de $k$ à 600 K contre 300 K ; l'exponentielle donne un facteur incomparablement plus grand.
- Si C : Le facteur $A$ varie peu avec $T$ : ce n'est pas lui qui contrôle l'effet.
- Si D : $E_a$ ne dépend pas de $T$ pour une réaction donnée.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-d-arrhenius-symbo-app-002
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: loi-d-arrhenius--vitesse-double-tous-les-10-degres
date_validation: 2026-11-08
statut: validated
---

**Question**
Une réaction a $E_a = 75\ \mathrm{kJ \cdot mol^{-1}}$ et $R = 8{,}314\ \mathrm{J \cdot mol^{-1} \cdot K^{-1}}$. De quel facteur $k$ est-elle multipliée quand la température passe de $300$ K à $310$ K ?

**Options**
- A. Environ $2{,}6$
- B. Exactement $2{,}0$ (règle du doublement)
- C. Environ $1{,}03$ (rapport $310/300$)
- D. Environ $7{,}0$

**Réponse correcte** : A

**Feedback correct**
$\ln\dfrac{k_2}{k_1} = \dfrac{E_a}{R}\left(\dfrac{1}{T_1} - \dfrac{1}{T_2}\right) = \dfrac{75\,000}{8{,}314} \times 1{,}075 \times 10^{-4} \approx 0{,}97$, donc $k_2/k_1 \approx 2{,}6$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le doublement tous les 10 °C n'est qu'un ordre de grandeur : il dépend de $E_a$ et de $T$.
- Si C : Le rapport des températures n'intervient pas ainsi : $T$ est dans l'exposant.
- Si D : Cette valeur correspondrait à $E_a = 150\ \mathrm{kJ \cdot mol^{-1}}$, le double de l'énergie donnée.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-d-arrhenius-symbo-ana-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-08
statut: validated
---

**Question**
Un graphique de $\ln k$ en fonction de $1/T$ est une droite qui passe par les points $(3{,}00 \times 10^{-3}\ \mathrm{K^{-1}}\ ;\ -2{,}0)$ et $(3{,}40 \times 10^{-3}\ \mathrm{K^{-1}}\ ;\ -5{,}0)$. Quelle énergie d'activation en déduit-on ?

**Options**
- A. $E_a \approx 62\ \mathrm{kJ \cdot mol^{-1}}$
- B. $E_a \approx -62\ \mathrm{kJ \cdot mol^{-1}}$
- C. $E_a \approx 7{,}5\ \mathrm{kJ \cdot mol^{-1}}$
- D. $E_a \approx 0{,}90\ \mathrm{kJ \cdot mol^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La pente vaut $\dfrac{-5{,}0 - (-2{,}0)}{3{,}40 \times 10^{-3} - 3{,}00 \times 10^{-3}} = -7500\ \mathrm{K}$ ; $E_a = -\text{pente} \times R \approx 62\ \mathrm{kJ \cdot mol^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une énergie d'activation est positive : la pente est négative, d'où le signe moins dans $E_a = -R \times \text{pente}$.
- Si C : Vous avez oublié de multiplier par $R$ : la pente en kelvin n'est pas une énergie molaire.
- Si D : Vous avez divisé par $R$ au lieu de multiplier : $E_a = -R \times \text{pente}$.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-d-arrhenius-symbo-eva-001
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: loi-d-arrhenius--seules-les-endothermiques-accelerees
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève affirme : « Refroidir un mélange réactionnel ne ralentit que les réactions endothermiques ; une réaction exothermique produit de la chaleur et n'a pas besoin d'être chauffée. » Comment juger cette phrase ?

**Options**
- A. Fausse : la loi d'Arrhenius vaut pour toute réaction, exo- ou endothermique : $k$ diminue quand $T$ baisse
- B. Correcte : l'énergie thermique du milieu ne sert qu'aux réactions endothermiques, qui en absorbent
- C. Fausse : refroidir accélère les réactions exothermiques, car elles libèrent alors mieux leur chaleur, car elles libèrent alors mieux leur chaleur
- D. Correcte : $k$ est directement relié au signe de $\Delta_rH^\circ$ de la réaction considérée

**Réponse correcte** : A

**Feedback correct**
Le signe de $\Delta_rH^\circ$ renseigne sur le bilan énergétique, pas sur $E_a$. Toute réaction ayant une barrière d'activation ralentit quand $T$ baisse.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Même une réaction exothermique doit franchir une barrière : elle ralentit en refroidissant.
- Si C : Refroidir diminue la fraction de particules qui franchissent la barrière : la vitesse baisse.
- Si D : $k$ dépend de $E_a$ et de $T$, pas du signe de $\Delta_rH^\circ$.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-catalyseur-macro-com-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: com
misconception: catalyseur--catalyseur-augmente-rendement
date_validation: 2026-11-08
statut: validated
---

**Question**
On ajoute du dioxyde de manganèse $\ce{MnO2}$ en poudre à une solution de $\ce{H2O2}$ : le dégagement de $\ce{O2}$ devient vif. En fin de réaction, $\ce{MnO2}$ est récupéré intact et le volume total de $\ce{O2}$ est le même qu'en son absence. Que peut-on conclure ?

**Options**
- A. $\ce{MnO2}$ est un catalyseur : il accélère la réaction sans être consommé et sans changer la quantité finale de produit
- B. $\ce{MnO2}$ est un réactif : il apporte l'oxygène supplémentaire qui se dégage lors de la réaction
- C. $\ce{MnO2}$ augmente le rendement : il permet d'obtenir davantage de produit qu'en son absence
- D. $\ce{MnO2}$ est un intermédiaire : il est formé puis consommé au cours du mécanisme de la réaction

**Réponse correcte** : A

**Feedback correct**
Un catalyseur accélère l'approche de l'état final sans le modifier : il est régénéré, et la quantité finale de produit reste la même.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un réactif serait consommé ; ici $\ce{MnO2}$ est récupéré.
- Si C : La quantité finale de $\ce{O2}$ est identique : le rendement ne change pas.
- Si D : Un intermédiaire n'est ni présent au départ ni à l'arrivée ; $\ce{MnO2}$ est ajouté au départ et récupéré à la fin.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-catalyseur-parti-com-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: parti
type: com
misconception: catalyseur--catalyseur-apporte-de-l-energie
date_validation: 2026-11-08
statut: validated
---

**Question**
Au niveau particulaire, comment un catalyseur accélère-t-il une réaction ?

**Options**
- A. Il ouvre un autre chemin réactionnel, dont la barrière d'énergie d'activation est plus basse
- B. Il fournit de l'énergie aux particules de réactifs pour qu'elles franchissent plus facilement la barrière
- C. Il augmente la température locale du mélange réactionnel pendant les collisions entre les particules entre les particules
- D. Il déplace l'état final du système vers une proportion plus grande de produits, donc un meilleur rendement, donc un meilleur rendement

**Réponse correcte** : A

**Feedback correct**
Un catalyseur ne donne pas d'énergie : il offre un chemin différent où la barrière est plus basse, si bien que davantage de collisions sont efficaces.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un catalyseur n'apporte pas d'énergie ; il abaisse la barrière.
- Si C : Il ne chauffe pas le milieu : la température du mélange reste inchangée.
- Si D : L'état final est fixé par la thermodynamique ($K$) et un catalyseur ne le modifie pas.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-catalyseur-symbo-com-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: catalyseur--catalyseur-augmente-rendement
date_validation: 2026-11-08
statut: validated
---

**Question**
Quelles grandeurs un catalyseur ne modifie-t-il pas ? (plusieurs réponses)

**Options**
- A. L'enthalpie de réaction $\Delta_rH^\circ$
- B. L'enthalpie libre de réaction $\Delta_rG^\circ$
- C. La constante d'équilibre $K$
- D. L'énergie d'activation $E_a$ de la réaction

**Réponse correcte** : A, B, C

**Feedback correct**
Le catalyseur ne change que le chemin, pas les niveaux de départ et d'arrivée : $\Delta_rH^\circ$, $\Delta_rG^\circ$ et $K$ sont inchangés. Il abaisse en revanche $E_a$ (par le nouveau chemin).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : Le catalyseur diminue précisément $E_a$ : c'est son mode d'action.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-catalyseur-symbo-eva-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: catalyseur--catalyseur-confondu-intermediaire
date_validation: 2026-11-08
statut: validated
---

**Question**
Un mécanisme comporte deux étapes : (1) $\ce{A + C -> AC}$ ; (2) $\ce{AC + B -> P + C}$. Un élève affirme : « $\ce{AC}$ est le catalyseur, puisque c'est lui qui permet la réaction. » Comment juger cette phrase ?

**Options**
- A. Fausse : $\ce{C}$ est consommé puis régénéré (catalyseur), alors que $\ce{AC}$ est formé puis consommé (intermédiaire)
- B. Correcte : l'espèce qui est formée au milieu du mécanisme est toujours le catalyseur de la réaction
- C. Fausse : $\ce{C}$ est l'intermédiaire de la réaction et $\ce{AC}$ en est le catalyseur
- D. Fausse : ni $\ce{C}$ ni $\ce{AC}$ n'apparaissent dans le mécanisme, seuls les réactifs y figurent

**Réponse correcte** : A

**Feedback correct**
$\ce{C}$ figure au départ et à l'arrivée : c'est le catalyseur. $\ce{AC}$ n'existe qu'entre les deux étapes : c'est un intermédiaire. Le bilan $\ce{A + B -> P}$ ne contient ni l'un ni l'autre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une espèce formée puis consommée est un intermédiaire, pas un catalyseur.
- Si C : C'est l'inverse : $\ce{C}$ est régénéré, $\ce{AC}$ est consommé.
- Si D : Les deux espèces apparaissent dans les étapes du mécanisme.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-etape-elementaire-parti-sou-001
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: parti
type: sou
misconception: etape-elementaire--equation-bilan-egale-un-choc
date_validation: 2026-11-08
statut: validated
---

**Question**
Qu'est-ce qu'une étape élémentaire dans un mécanisme réactionnel ?

**Options**
- A. Un acte unique, choc ou décomposition, tel qu'il se produit réellement entre particules
- B. L'équation bilan de la réaction globale, écrite avec les plus petits coefficients entiers
- C. L'étape la plus rapide du mécanisme, celle qui n'a aucune barrière d'activation
- D. Une réaction intermédiaire qui ne forme jamais de produit final

**Réponse correcte** : A

**Feedback correct**
Une étape élémentaire décrit un événement réel au niveau des particules (une, deux, rarement trois) ; le mécanisme est la suite de ces étapes.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le bilan résume le résultat global ; il peut cacher plusieurs étapes élémentaires.
- Si C : Une étape élémentaire a sa propre barrière : sa rapidité n'est pas ce qui la définit.
- Si D : Un mécanisme comporte au moins une étape qui forme les produits finaux.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-parti-com-001
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: parti
type: com
misconception: etape-elementaire--equation-bilan-egale-un-choc
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi les étapes élémentaires font-elles rarement intervenir plus de deux particules ?

**Options**
- A. Parce que la rencontre simultanée de trois particules avec la bonne orientation et assez d'énergie est très improbable
- B. Parce qu'à partir de trois particules, l'énergie d'activation devient nulle pour toutes les réactions chimiques chimiques
- C. Parce que les molécules sont trop grosses pour pouvoir se rencontrer en nombre supérieur à deux à la fois
- D. Parce que la loi de vitesse interdit les ordres supérieurs à deux pour toute étape élémentaire du mécanisme

**Réponse correcte** : A

**Feedback correct**
Plus il faut de particules réunies au même instant, plus l'événement est rare : une réaction globale à nombreux réactifs passe par plusieurs étapes simples.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Rien ne supprime la barrière d'activation à partir de trois particules.
- Si C : La taille des molécules n'est pas la raison : c'est la probabilité d'une rencontre simultanée.
- Si D : La loi de vitesse d'une étape se lit sur ses coefficients : l'improbabilité des chocs à trois explique pourquoi ils sont rares, pas une interdiction formelle.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-app-001
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: etape-elementaire--equation-bilan-egale-un-choc
date_validation: 2026-11-08
statut: validated
---

**Question**
L'étape élémentaire $\ce{2 NO2 -> NO3 + NO}$ a lieu telle qu'écrite. Quelle est sa loi de vitesse ?

**Options**
- A. $v = k\,[\ce{NO2}]^2$
- B. $v = k\,[\ce{NO2}]$
- C. $v = k\,[\ce{NO3}]\,[\ce{NO}]$
- D. $v = k\,[\ce{NO2}]^2\,[\ce{NO3}]\,[\ce{NO}]$

**Réponse correcte** : A

**Feedback correct**
Pour une étape élémentaire, et seulement pour elle, la loi se lit sur les coefficients de ses réactifs : deux particules de $\ce{NO2}$ doivent se rencontrer, donc $v = k\,[\ce{NO2}]^2$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un exposant 1 ne tient pas compte du coefficient 2 de $\ce{NO2}$ dans l'étape élémentaire.
- Si C : $\ce{NO3}$ et $\ce{NO}$ sont des produits de l'étape : ils n'interviennent pas dans sa vitesse.
- Si D : La loi ne contient que les réactifs de l'étape, jamais ses produits.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-ana-001
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: catalyseur--catalyseur-confondu-intermediaire
date_validation: 2026-11-08
statut: validated
---

**Question**
Un mécanisme comporte deux étapes : (1) $\ce{2 NO2 -> NO3 + NO}$ ; (2) $\ce{NO3 + CO -> NO2 + CO2}$. Quelle description des espèces est correcte ?

**Options**
- A. $\ce{NO3}$ est un intermédiaire ; $\ce{NO2}$ est un réactif ; $\ce{NO}$ est un produit
- B. $\ce{NO3}$ est un catalyseur ; $\ce{NO}$ est un intermédiaire ; $\ce{CO}$ est un produit
- C. $\ce{NO3}$ est un produit ; $\ce{CO}$ est un intermédiaire ; $\ce{NO2}$ est un catalyseur
- D. $\ce{NO3}$ est un réactif ; $\ce{CO2}$ est un intermédiaire ; $\ce{NO}$ est un catalyseur

**Réponse correcte** : A

**Feedback correct**
La somme des deux étapes donne $\ce{NO2 + CO -> NO + CO2}$. $\ce{NO3}$ est formé puis consommé : intermédiaire. $\ce{NO2}$ est consommé (2 puis 1 régénéré), donc réactif net.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\ce{NO3}$ est consommé dans l'étape 2 : c'est un intermédiaire, pas un catalyseur ; $\ce{CO}$ est un réactif.
- Si C : $\ce{NO3}$ n'est pas dans le bilan : ce n'est pas un produit ; $\ce{CO}$ est consommé, c'est un réactif.
- Si D : $\ce{NO3}$ est formé dans l'étape 1 : ce n'est pas un réactif du bilan ; $\ce{CO2}$ est un produit.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-eva-001
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: etape-elementaire--equation-bilan-egale-un-choc
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève écrit : « Dans $4\,\ce{HBr} + \ce{O2} -> 2\,\ce{H2O} + 2\,\ce{Br2}$, cinq molécules doivent se heurter en même temps : le bilan est donc l'étape élémentaire, et $v = k\,[\ce{HBr}]^4\,[\ce{O2}]$. » Comment juger cette affirmation ?

**Options**
- A. Peu plausible : un choc simultané de cinq particules est quasi impossible ; la réaction passe par plusieurs étapes élémentaires
- B. Correcte : l'équation bilan décrit toujours le choc réel qui se produit entre les particules de réactifs
- C. Fausse : la réaction se fait en une seule étape à deux particules seulement, avec $v = k\,[\ce{HBr}]\,[\ce{O2}]$
- D. Correcte : les chocs à cinq particules sont à peu près aussi fréquents que les chocs à deux particules

**Réponse correcte** : A

**Feedback correct**
Un bilan à cinq particules n'est presque jamais une étape élémentaire. Le bilan est la somme de plusieurs étapes plus simples ; sa loi de vitesse se mesure.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le bilan décrit le résultat global, pas le choc réel entre particules.
- Si C : Rien n'impose une étape unique à deux particules ; plusieurs étapes simples ont lieu.
- Si D : Les chocs simultanés d'un grand nombre de particules sont extrêmement rares.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-com-001
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
misconception: etape-limitante--vitesse-somme-des-etapes
date_validation: 2026-11-08
statut: validated
---

**Question**
Pourquoi l'étape la plus lente d'un mécanisme fixe-t-elle la vitesse globale ?

**Options**
- A. Parce que les étapes suivantes ne peuvent pas consommer plus vite que l'étape lente ne fournit : c'est un goulot d'étranglement
- B. Parce que la vitesse globale du mécanisme est la somme des vitesses de toutes les étapes qui le composent
- C. Parce que l'étape lente est toujours la dernière étape du mécanisme, celle qui forme les produits
- D. Parce que la constante de vitesse de l'étape lente est la plus grande de toutes celles du mécanisme celles du mécanisme

**Réponse correcte** : A

**Feedback correct**
Comme le goulot d'une bouteille fixe le débit, l'étape la plus lente limite l'ensemble : les étapes rapides attendent les produits de l'étape lente.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les vitesses ne s'additionnent pas : la plus lente impose le rythme.
- Si C : L'étape lente peut être n'importe laquelle ; ce n'est pas une question de position.
- Si D : Une constante de vitesse plus grande signifie une étape plus rapide, pas plus lente.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-app-001
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
misconception: etape-limitante--vitesse-somme-des-etapes
date_validation: 2026-11-08
statut: validated
---

**Question**
Mécanisme : (1) $\ce{A + B -> I}$ (lente) ; (2) $\ce{I + B -> P}$ (rapide). Quelle est la loi de vitesse globale ?

**Options**
- A. $v = k\,[\ce{A}]\,[\ce{B}]$
- B. $v = k\,[\ce{A}]\,[\ce{B}]^2$
- C. $v = k\,[\ce{I}]\,[\ce{B}]$
- D. $v = k\,[\ce{P}]$

**Réponse correcte** : A

**Feedback correct**
L'étape (1) est limitante et élémentaire : sa loi $v = k\,[\ce{A}]\,[\ce{B}]$ donne la vitesse globale. L'intermédiaire $\ce{I}$ n'apparaît pas.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le bilan est $\ce{A + 2 B -> P}$, mais la vitesse est fixée par l'étape lente seule, donc ordre 1 en B.
- Si C : L'étape (2) est rapide : sa loi n'impose pas la vitesse globale, et un intermédiaire ne figure pas dans la loi finale.
- Si D : Un produit n'intervient pas dans la vitesse de l'étape limitante.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-ana-001
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
misconception: etape-limitante--vitesse-somme-des-etapes
date_validation: 2026-11-08
statut: validated
---

**Question**
Sur le profil énergétique d'un mécanisme à deux étapes (énergies prises depuis le niveau des réactifs), l'état de transition de l'étape 1 est à $+90\ \mathrm{kJ \cdot mol^{-1}}$, l'intermédiaire à $+20$ et l'état de transition de l'étape 2 à $+60$. Quelle étape est limitante ?

**Options**
- A. L'étape 1 : sa barrière ($90$ kJ/mol) est la plus haute
- B. L'étape 2 : sa barrière ($60$ kJ/mol) est la plus haute
- C. Aucune : la vitesse est la moyenne des deux barrières
- D. L'étape 2, parce que l'intermédiaire est plus bas que l'état de transition de l'étape 2

**Réponse correcte** : A

**Feedback correct**
Barrière de l'étape 1 : $90 - 0 = 90$ kJ/mol ; barrière de l'étape 2 : $60 - 20 = 40$ kJ/mol. L'étape 1 est la plus haute, donc limitante.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $60$ kJ/mol est le niveau de l'état de transition 2 mais sa barrière est $40$ kJ/mol, plus basse que $90$.
- Si C : Il n'y a pas de moyenne des barrières : la plus haute impose le rythme.
- Si D : La position de l'intermédiaire n'est pas un critère : on compare les barrières des deux étapes.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-eva-001
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
misconception: etape-limitante--etape-limitante-egale-premiere-etape
date_validation: 2026-11-08
statut: validated
---

**Question**
Un élève affirme : « L'étape limitante d'un mécanisme est toujours la première étape. » Comment juger cette phrase ?

**Options**
- A. Fausse : l'étape limitante est la plus lente, quelle que soit sa position ; ici nous nous limitons au cas où elle est la première
- B. Correcte : la première étape décide de tout dans le mécanisme, les suivantes n'agissent pas sur la vitesse
- C. Fausse : l'étape limitante est toujours la dernière du mécanisme, car c'est elle qui forme les produits
- D. Correcte : c'est la définition même de l'étape limitante d'un mécanisme réactionnel, sans exception

**Réponse correcte** : A

**Feedback correct**
L'étape limitante est définie par sa lenteur, pas par sa position. Dans ce chapitre, les exemples placent l'étape limitante en premier ; ce n'est qu'un cas particulier.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les étapes suivantes peuvent être limitantes ; la position n'est pas ce qui compte.
- Si C : Ce n'est pas non plus toujours la dernière : seule la lenteur compte.
- Si D : Ce n'est pas une définition : une étape limitante peut se trouver ailleurs qu'en premier.

**Référence manuel** : vitesse-de-reaction-mecanisme

---
id: q-vitesse-initiale-symbo-sou-001
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment obtient-on graphiquement la vitesse initiale d'une réaction à partir de la courbe $[\ce{X}](t)$ ?

**Options**
- A. En lisant la pente de la tangente à la courbe en $t = 0$
- B. En divisant la concentration finale par la durée totale de la réaction
- C. En lisant la pente de la corde entre deux points quelconques de la courbe
- D. En lisant l'ordonnée de la courbe à l'origine

**Réponse correcte** : A

**Feedback correct**
La vitesse initiale est la vitesse instantanée à $t = 0$ : c'est la pente de la tangente à la courbe en ce point (en valeur absolue, corrigée du coefficient stœchiométrique).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce quotient donne une vitesse moyenne sur toute la réaction, pas la vitesse à $t = 0$.
- Si C : La pente d'une corde est une vitesse moyenne sur l'intervalle choisi.
- Si D : L'ordonnée à l'origine est la concentration initiale $[\ce{X}]_0$, pas une vitesse.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-app-002
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $2\,\ce{X -> Z}$, la tangente à la courbe $[\ce{X}](t)$ à l'origine passe par le point $(0\ ;\ 0{,}60\ \mathrm{mol/L})$ et coupe l'axe des temps en $t = 100$ s. Quelle est la vitesse initiale $v_0$ de la réaction ?

**Options**
- A. $6{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $3{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $1{,}2 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $-3{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : B

**Feedback correct**
La pente de la tangente vaut $-0{,}60/100 = -6{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$ pour $\ce{X}$. Le coefficient de $\ce{X}$ est $2$ et $v$ est positive : $v_0 = \dfrac{1}{2} \times 6{,}0 \times 10^{-3} = 3{,}0 \times 10^{-3}$.

**Feedback incorrect**
- Si A : C'est la vitesse de disparition de $\ce{X}$ ; il faut encore diviser par le coefficient $2$ pour obtenir la vitesse de réaction.
- Si B : C'est une bonne réponse.
- Si C : Il faut diviser par le coefficient stœchiométrique, pas le multiplier.
- Si D : La vitesse de réaction est toujours positive : le signe négatif de la pente est compensé par le signe moins de la définition.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-ana-001
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $\ce{X -> produits}$, on mesure $[\ce{X}] = 1{,}00\ ;\ 0{,}80\ ;\ 0{,}64\ \mathrm{mol/L}$ aux instants $t = 0\ ;\ 10\ ;\ 20$ s. Quelles affirmations sont correctes ?

**Options**
- A. La vitesse moyenne entre $0$ et $10$ s vaut $2{,}0 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. La vitesse moyenne entre $10$ et $20$ s est plus grande que celle entre $0$ et $10$ s
- C. La vitesse initiale est supérieure à la vitesse moyenne entre $0$ et $10$ s
- D. La vitesse initiale est égale à la vitesse moyenne entre $0$ et $10$ s, car l'intervalle est court

**Réponse correcte** : A,C

**Feedback correct**
Entre $0$ et $10$ s : $(1{,}00 - 0{,}80)/10 = 2{,}0 \times 10^{-2}$. Entre $10$ et $20$ s : $(0{,}80 - 0{,}64)/10 = 1{,}6 \times 10^{-2}$ : la vitesse diminue au cours du temps. La vitesse initiale, prise à $t = 0$ là où la vitesse est la plus grande, dépasse donc la moyenne sur $[0\ ;\ 10]$ s.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est l'inverse : la vitesse moyenne entre $10$ et $20$ s vaut $1{,}6 \times 10^{-2}$, plus faible que $2{,}0 \times 10^{-2}$.
- Si C : C'est une bonne réponse.
- Si D : La vitesse diminue pendant l'intervalle : la vitesse à $t = 0$ n'est pas égale à la moyenne, même sur un intervalle court.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-ana-002
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $\ce{A + B -> C}$, on mesure : expérience 1, $[\ce{A}]_0 = 0{,}10$ et $[\ce{B}]_0 = 0{,}10\ \mathrm{mol/L}$, $v_0 = 2{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$ ; expérience 2, $[\ce{A}]_0 = 0{,}20$ et $[\ce{B}]_0 = 0{,}20\ \mathrm{mol/L}$, $v_0 = 1{,}6 \times 10^{-2}$. Un élève veut en déduire l'ordre partiel par rapport à $\ce{B}$. Que peut-on conclure ?

**Options**
- A. L'ordre par rapport à $\ce{B}$ est $3$, car $v_0$ est multipliée par $8$
- B. Rien sur $\ce{B}$ seul : les deux concentrations ont doublé ensemble, on ne déduit que l'ordre global, $3$
- C. L'ordre par rapport à $\ce{B}$ est $1$, car $[\ce{B}]$ a doublé
- D. L'ordre par rapport à $\ce{B}$ est $8$, car $v_0$ est multipliée par $8$

**Réponse correcte** : B

**Feedback correct**
Pour attribuer un ordre à un réactif, on ne fait varier que sa concentration. Ici $\ce{A}$ et $\ce{B}$ doublent en même temps et $v_0$ est multipliée par $8$, soit $2^3$ : on obtient seulement l'ordre global $m + n = 3$, sans pouvoir le répartir.

**Feedback incorrect**
- Si A : Le facteur $8$ résulte des deux variations à la fois ; il ne s'attribue pas à $\ce{B}$ seul.
- Si B : C'est une bonne réponse.
- Si C : Rien ne prouve cet ordre : l'effet de $\ce{A}$ est mélangé à celui de $\ce{B}$.
- Si D : Un ordre n'est pas le facteur de multiplication de $v_0$ : si $[\ce{B}]$ double, un facteur $8$ correspondrait à l'ordre $3$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-app-002
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction obéit à $v = k\,[\ce{A}]\,[\ce{B}]$. Avec $[\ce{A}] = 0{,}20\ \mathrm{mol/L}$ et $[\ce{B}] = 0{,}10\ \mathrm{mol/L}$, on mesure $v = 6{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$. Quelle est la valeur de $k$ ?

**Options**
- A. $0{,}30\ \mathrm{L \cdot mol^{-1} \cdot s^{-1}}$
- B. $0{,}30\ \mathrm{s^{-1}}$
- C. $3{,}0 \times 10^{-2}\ \mathrm{L \cdot mol^{-1} \cdot s^{-1}}$
- D. $1{,}2 \times 10^{-4}\ \mathrm{L \cdot mol^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$k = \dfrac{v}{[\ce{A}]\,[\ce{B}]} = \dfrac{6{,}0 \times 10^{-3}}{0{,}20 \times 0{,}10} = 0{,}30$, et l'ordre global $2$ impose les unités $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La valeur est juste, mais pour un ordre global $2$ l'unité est $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$ ; $\mathrm{s^{-1}}$ correspond à l'ordre $1$.
- Si C : Cette valeur ne divise que par $[\ce{A}]$ ; il faut diviser par $[\ce{A}]\,[\ce{B}]$.
- Si D : Il faut diviser $v$ par le produit des concentrations, pas le multiplier.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-ana-001
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour une réaction, on trouve $k = 2{,}5 \times 10^{-3}\ \mathrm{L^2 \cdot mol^{-2} \cdot s^{-1}}$. Que peut-on en déduire ?

**Options**
- A. L'ordre global de la réaction est $3$
- B. L'ordre global de la réaction est $2$
- C. L'ordre global de la réaction est $1$
- D. L'ordre global de la réaction est $0$

**Réponse correcte** : A

**Feedback correct**
Les unités de $k$ sont $\mathrm{mol^{1-p} \cdot L^{p-1} \cdot s^{-1}}$ pour un ordre global $p$. Avec $\mathrm{L^2 \cdot mol^{-2} \cdot s^{-1}}$, on a $p - 1 = 2$ : $p = 3$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'ordre global $2$ donne $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$.
- Si C : L'ordre global $1$ donne $\mathrm{s^{-1}}$.
- Si D : L'ordre global $0$ donne $\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-ana-002
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction d'ordre $1$ a un temps de demi-réaction de $40$ min à $25\ ^\circ\mathrm{C}$ et de $20$ min à $35\ ^\circ\mathrm{C}$, avec la même concentration initiale. Que peut-on affirmer ?

**Options**
- A. $k$ a doublé, et la vitesse initiale a doublé aussi
- B. $k$ n'a pas changé : seul le temps de demi-réaction varie
- C. $k$ a été divisée par $2$
- D. $k$ a doublé, mais la vitesse initiale n'a pas changé puisque la concentration est la même

**Réponse correcte** : A

**Feedback correct**
Pour l'ordre $1$, $t_{1/2} = \ln 2 / k$ : diviser $t_{1/2}$ par $2$ multiplie $k$ par $2$. Comme $v_0 = k\,[\ce{X}]_0$ et que $[\ce{X}]_0$ est inchangée, $v_0$ double aussi.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $k$ dépend de la température, et $t_{1/2}$ se déduit de $k$ : si $t_{1/2}$ change, $k$ a changé.
- Si C : $t_{1/2}$ et $k$ varient en sens inverse : un temps de demi-réaction plus court signifie un $k$ plus grand.
- Si D : $v_0 = k\,[\ce{X}]_0$ : à concentration égale, si $k$ double, $v_0$ double.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-etape-limitante-symbo-sou-001
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Sur le profil énergétique d'un mécanisme en deux étapes, quelle étape est limitante ?

**Options**
- A. Celle dont la barrière d'énergie est la plus haute
- B. Celle dont la barrière d'énergie est la plus basse
- C. Toujours la première étape
- D. Celle qui forme l'intermédiaire

**Réponse correcte** : A

**Feedback correct**
L'étape limitante est la plus lente, c'est-à-dire celle dont la barrière est la plus haute sur le profil.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une barrière basse se franchit vite : cette étape est rapide, pas limitante.
- Si C : Sa position ne la définit pas ; seule compte sa lenteur.
- Si D : Former l'intermédiaire n'est pas un critère : l'étape limitante peut aussi bien le consommer.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-app-002
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un mécanisme comporte deux étapes : (1) $2\,\ce{A -> I}$ (lente) ; (2) $\ce{I + B -> P}$ (rapide). Quelle est la loi de vitesse globale ?

**Options**
- A. $v = k\,[\ce{A}]^2$
- B. $v = k\,[\ce{A}]^2\,[\ce{B}]$
- C. $v = k\,[\ce{I}]\,[\ce{B}]$
- D. $v = k\,[\ce{A}]\,[\ce{B}]$

**Réponse correcte** : A

**Feedback correct**
L'étape 1 est limitante et élémentaire : sa loi se lit sur ses coefficients, $v = k\,[\ce{A}]^2$. L'étape rapide ne change pas la vitesse globale.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette loi serait lue sur le bilan $2\,\ce{A + B -> P}$ ; or $\ce{B}$ n'intervient que dans l'étape rapide.
- Si C : $\ce{I}$ est un intermédiaire et l'étape 2 n'est pas limitante : on ne l'utilise pas pour la loi globale.
- Si D : L'ordre par rapport à $\ce{A}$ se lit sur l'étape lente, où $\ce{A}$ a le coefficient $2$.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-ana-002
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
La réaction $2\,\ce{NO2 + F2 -> 2\,NO2F}$ se déroule en deux étapes : (1) $\ce{NO2 + F2 -> NO2F + F}$ (lente) ; (2) $\ce{NO2 + F -> NO2F}$ (rapide). On double $[\ce{NO2}]$ en gardant $[\ce{F2}]$ constante. Par quel facteur la vitesse est-elle multipliée ?

**Options**
- A. $2$
- B. $4$
- C. $1$ (elle ne change pas)
- D. $8$

**Réponse correcte** : A

**Feedback correct**
L'étape limitante est l'étape 1 : $v = k\,[\ce{NO2}]\,[\ce{F2}]$. L'ordre par rapport à $\ce{NO2}$ est $1$, malgré le coefficient $2$ du bilan : doubler $[\ce{NO2}]$ double $v$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce facteur viendrait de l'ordre $2$, lu sur le coefficient du bilan ; l'ordre se déduit de l'étape limitante.
- Si C : $\ce{NO2}$ intervient dans l'étape lente : sa concentration influence bien la vitesse.
- Si D : Ce facteur correspondrait à l'ordre $3$ : aucune étape ne le justifie.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-app-002
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
$\ce{N2O5 -> NO2 + NO3}$ est une étape élémentaire. Quelle est sa loi de vitesse, et de quel type d'étape s'agit-il ?

**Options**
- A. $v = k\,[\ce{N2O5}]$ ; étape unimoléculaire
- B. $v = k\,[\ce{N2O5}]^2$ ; étape bimoléculaire
- C. $v = k\,[\ce{NO2}]\,[\ce{NO3}]$ ; étape bimoléculaire
- D. $v = k$, indépendante des concentrations ; étape unimoléculaire

**Réponse correcte** : A

**Feedback correct**
Pour une étape élémentaire, la loi se lit sur les coefficients des réactifs : un seul réactif de coefficient $1$ donne $v = k\,[\ce{N2O5}]$. Une seule particule réagit : l'étape est unimoléculaire.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une seule particule de $\ce{N2O5}$ intervient : l'ordre est $1$, pas $2$.
- Si C : La vitesse dépend des concentrations des réactifs de l'étape, pas de celles des produits.
- Si D : Une étape unimoléculaire a une vitesse proportionnelle à la concentration du réactif.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-eva-002
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $2\,\ce{N2O5 -> 4\,NO2 + O2}$, un élève écrit $v = k\,[\ce{N2O5}]^2$ « d'après les coefficients ». L'expérience montre que $v$ double quand $[\ce{N2O5}]$ double. Comment juger sa démarche ?

**Options**
- A. Correcte : le coefficient $2$ donne l'ordre $2$
- B. Fausse : l'expérience donne l'ordre $1$ ; la loi ne se lit sur les coefficients que pour une étape élémentaire, pas pour un bilan
- C. Fausse : l'ordre devrait être $4$, d'après le nombre de moles de $\ce{NO2}$ formées
- D. Correcte : deux molécules de $\ce{N2O5}$ doivent se heurter pour que le bilan se produise

**Réponse correcte** : B

**Feedback correct**
Quand $v$ double si $[\ce{N2O5}]$ double, l'ordre est $1$. Le bilan résume plusieurs étapes élémentaires : seule une étape élémentaire a une loi lisible sur ses coefficients.

**Feedback incorrect**
- Si A : Les coefficients du bilan ne donnent pas les ordres ; la mesure ($v$ double) indique l'ordre $1$.
- Si B : C'est une bonne réponse.
- Si C : Les coefficients des produits n'interviennent pas dans les ordres.
- Si D : Le bilan n'est pas l'acte réel ; le mécanisme comporte des étapes plus simples, et l'expérience contredit l'ordre $2$.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-catalyseur-macro-sou-001
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Qu'est-ce qu'un catalyseur ?

**Options**
- A. Une substance qui accélère une réaction sans être consommée dans la transformation globale
- B. Une substance consommée par la réaction, qui augmente la quantité de produit obtenue
- C. Une substance qui déplace l'équilibre vers les produits
- D. Une substance qui élève la température du mélange réactionnel

**Réponse correcte** : A

**Feedback correct**
Un catalyseur offre un chemin plus rapide : il est régénéré et n'apparaît pas dans le bilan.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un catalyseur n'est pas consommé et ne change pas la quantité de produit à l'équilibre.
- Si C : Il accélère les deux sens de la réaction : l'équilibre est atteint plus vite, sans être déplacé.
- Si D : Il agit sur le chemin réactionnel, pas sur la température.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-loi-de-vitesse-symbo-ana-002
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $\ce{A + B -> C}$, on mesure les vitesses initiales suivantes.

| Expérience | $[\ce{A}]_0$ (mol/L) | $[\ce{B}]_0$ (mol/L) | $v_0$ ($\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$) |
|---|---|---|---|
| 1 | $0{,}10$ | $0{,}10$ | $1{,}0 \times 10^{-3}$ |
| 2 | $0{,}30$ | $0{,}10$ | $9{,}0 \times 10^{-3}$ |
| 3 | $0{,}30$ | $0{,}20$ | $9{,}0 \times 10^{-3}$ |

Quelle loi de vitesse en résulte ?

**Options**
- A. $v = k\,[\ce{A}]^2$
- B. $v = k\,[\ce{A}]^2\,[\ce{B}]$
- C. $v = k\,[\ce{A}]\,[\ce{B}]$
- D. $v = k\,[\ce{A}]^2\,[\ce{B}]^2$

**Réponse correcte** : A

**Feedback correct**
Expériences 1 et 2 : $[\ce{A}]$ triple et $v_0$ est multipliée par $9$, soit $3^2$ : ordre $2$ en $\ce{A}$. Expériences 2 et 3 : $[\ce{B}]$ double et $v_0$ ne change pas : ordre $0$ en $\ce{B}$, qui n'apparaît donc pas dans la loi.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une variation de $[\ce{B}]$ ne modifie pas $v_0$ entre les expériences 2 et 3 : l'ordre en $\ce{B}$ est nul.
- Si C : Cette loi serait lue sur l'équation bilan ; les données donnent d'autres ordres.
- Si D : L'ordre en $\ce{B}$ n'est pas $2$ : doubler $[\ce{B}]$ n'a eu aucun effet sur $v_0$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-temps-de-demi-reaction-symbo-eva-002
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour une réaction d'ordre $1$ de temps de demi-réaction $20$ s, un élève affirme : « Après $60$ s, soit $3\,t_{1/2}$, il reste un sixième du réactif. » Comment juger cette phrase ?

**Options**
- A. Correcte : trois temps de demi-réaction divisent la quantité par $3 \times 2 = 6$
- B. Fausse : la quantité est divisée par $2$ à chaque $t_{1/2}$ ; il reste $(1/2)^3 = 1/8$, soit $12{,}5\ \%$
- C. Fausse : il reste la moitié, puisque $t_{1/2}$ est le temps pour consommer la moitié du réactif
- D. Fausse : il reste $25\ \%$, car après deux temps de demi-réaction plus rien ne change

**Réponse correcte** : B

**Feedback correct**
À chaque intervalle de $20$ s, la concentration est divisée par $2$ : $\dfrac{1}{2} \times \dfrac{1}{2} \times \dfrac{1}{2} = \dfrac{1}{8}$.

**Feedback incorrect**
- Si A : Les divisions par $2$ se multiplient : le facteur est $2^3$, soit $8$, pas $3 \times 2$.
- Si B : C'est une bonne réponse.
- Si C : La moitié reste seulement après un premier $t_{1/2}$ ; à chaque intervalle suivant, la moitié de ce qui reste est consommée.
- Si D : La réaction continue : la concentration décroît sans jamais s'annuler en un temps fini.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-ordre-de-reaction-symbo-sou-501
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Que représente l'ordre partiel par rapport au réactif $\ce{A}$ dans une loi de vitesse ?

**Options**
- A. L'exposant de $[\ce{A}]$ dans la loi de vitesse, déterminé expérimentalement
- B. Le coefficient stœchiométrique de $\ce{A}$ dans l'équation bilan
- C. Le nombre de molécules de $\ce{A}$ qui se heurtent dans une étape
- D. La valeur de la constante de vitesse pour $\ce{A}$

**Réponse correcte** : A

**Feedback correct**
L'ordre partiel est l'exposant de la concentration dans la loi de vitesse. Il se mesure : il ne se lit pas sur l'équation bilan.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ordre et coefficient peuvent différer : l'ordre ne se lit pas sur le bilan.
- Si C : Ce nombre est la molécularité d'une étape élémentaire, notion distincte de l'ordre.
- Si D : La constante de vitesse est $k$, pas l'ordre.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-vitesse-de-reaction-symbo-sou-1101
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'unité usuelle de la vitesse volumique d'une réaction chimique ?

**Options**
- A. $\mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $\mathrm{mol \cdot s^{-1}}$
- C. $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$
- D. $\mathrm{s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La vitesse volumique est une variation de concentration par unité de temps : elle s'exprime en mol·L⁻¹·s⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette unité décrit une quantité de matière par seconde, sans tenir compte du volume du système.
- Si C : Cette unité est celle de la constante de vitesse d'une réaction d'ordre global 2, pas celle de la vitesse.
- Si D : Cette unité est celle de la constante de vitesse d'une réaction d'ordre 1, pas celle de la vitesse.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-de-reaction-symbo-app-1101
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $2\,\ce{A -> B}$, on mesure $[\ce{A}] = 1{,}00$ mol/L à $t = 0$ et $0{,}60$ mol/L à $t = 20$ s. Quelle est la vitesse de réaction moyenne sur cet intervalle ?

**Options**
- A. $0{,}010\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $0{,}020\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $0{,}030\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $0{,}0050\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La variation est de $0{,}40$ mol/L en $20$ s, soit $0{,}020$ mol·L⁻¹·s⁻¹ pour $\ce{A}$ ; en divisant par le coefficient $2$, la vitesse de réaction vaut $0{,}010$ mol·L⁻¹·s⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est la vitesse de disparition de $\ce{A}$ : il faut encore diviser par son coefficient stœchiométrique $2$.
- Si C : Cette valeur divise la concentration finale par la durée : il faut utiliser la variation de concentration.
- Si D : Cette valeur divise deux fois par le coefficient : une seule division par $2$ est nécessaire.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-app-1101
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
La concentration d'un réactif $\ce{X}$ passe de $0{,}50$ à $0{,}46$ mol/L pendant les $10$ premières secondes de la réaction $\ce{X -> Y}$. Quelle est une bonne estimation de la vitesse initiale ?

**Options**
- A. $4 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $4 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $4{,}6 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $5{,}0 \times 10^{-2}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
Sur un intervalle court, la vitesse moyenne approche la vitesse initiale : $0{,}04$ mol/L en $10$ s, soit $4 \times 10^{-3}$ mol·L⁻¹·s⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est dix fois trop grande : la variation de $0{,}04$ mol/L doit être divisée par la durée de $10$ s.
- Si C : Cette valeur divise la concentration finale par $10$ : il faut utiliser la variation de concentration, pas sa valeur finale.
- Si D : Cette valeur divise la concentration initiale par $10$ : il faut utiliser la variation de concentration.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-com-1101
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi mesure-t-on la vitesse initiale pour déterminer l'ordre d'une réaction par rapport à un réactif ?

**Options**
- A. Au début, les concentrations sont celles que l'on a préparées, et les produits n'ont pas encore perturbé la réaction
- B. Parce que la vitesse est alors à sa valeur la plus faible
- C. Parce que la vitesse ne dépend pas des concentrations au début
- D. Parce que le catalyseur n'agit qu'au début de la réaction

**Réponse correcte** : A

**Feedback correct**
À $t = 0$, les concentrations sont connues avec précision : en variant l'une d'elles, on isole son effet sur la vitesse.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La vitesse est au contraire maximale au début, quand les concentrations sont les plus élevées.
- Si C : La loi de vitesse relie la vitesse aux concentrations à tout instant, y compris au début.
- Si D : Un catalyseur agit tout au long de la réaction : ce n'est pas la raison du choix de la vitesse initiale.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-ana-1101
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{A + B -> C}$, on double $[\ce{A}]$ en gardant $[\ce{B}]$ constante : la vitesse double. On double $[\ce{B}]$ en gardant $[\ce{A}]$ constante : la vitesse est multipliée par $4$. Quelle loi de vitesse en déduit-on ?

**Options**
- A. $v = k\,[\ce{A}]\,[\ce{B}]^2$
- B. $v = k\,[\ce{A}]^2\,[\ce{B}]$
- C. $v = k\,[\ce{A}]\,[\ce{B}]$
- D. $v = k\,[\ce{A}]^2\,[\ce{B}]^2$

**Réponse correcte** : A

**Feedback correct**
Un facteur $2^n$ sur la vitesse quand on double une concentration indique un ordre $n$ : ici $2^1$ pour $\ce{A}$ et $2^2$ pour $\ce{B}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les ordres sont inversés : doubler $\ce{A}$ ne fait que doubler la vitesse, donc l'ordre par rapport à $\ce{A}$ est $1$.
- Si C : Doubler $\ce{B}$ multiplie la vitesse par $4$, soit $2^2$ : l'ordre par rapport à $\ce{B}$ est $2$, pas $1$.
- Si D : Doubler $\ce{A}$ ne fait que doubler la vitesse : l'ordre par rapport à $\ce{A}$ vaut $1$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-loi-de-vitesse-symbo-app-1101
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction suit la loi $v = k\,[\ce{A}]^2$ avec $k = 0{,}20\ \mathrm{L \cdot mol^{-1} \cdot s^{-1}}$. Quelle est la vitesse pour $[\ce{A}] = 0{,}50$ mol/L ?

**Options**
- A. $0{,}050\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $0{,}10\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $0{,}20\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $0{,}25\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$v = 0{,}20 \times (0{,}50)^2$, soit $0{,}050$ mol·L⁻¹·s⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat oublie l'exposant : la concentration doit être élevée au carré.
- Si C : Cette valeur est celle de la constante $k$ : il faut la multiplier par $[\ce{A}]^2$.
- Si D : Cette valeur est $[\ce{A}]^2$ seul : il faut la multiplier par la constante $k$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-app-1101
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction suit la loi $v = k\,[\ce{A}]\,[\ce{B}]^2$. Quel est son ordre global ?

**Options**
- A. $3$
- B. $2$
- C. $1$
- D. $2$ car la réaction fait intervenir deux réactifs

**Réponse correcte** : A

**Feedback correct**
L'ordre global est la somme des ordres partiels : $1 + 2 = 3$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cet ordre est celui par rapport à $\ce{B}$ seul : l'ordre global additionne les ordres partiels, $1 + 2$.
- Si C : Cet ordre est celui par rapport à $\ce{A}$ seul : il faut ajouter celui de $\ce{B}$.
- Si D : L'ordre se lit sur les exposants de la loi de vitesse, pas sur le nombre de réactifs.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-ordre-de-reaction-symbo-ana-1101
concept: ordre-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour une réaction $\ce{A -> produits}$, quadrupler $[\ce{A}]$ ne fait que doubler la vitesse. Quel est l'ordre par rapport à $\ce{A}$ ?

**Options**
- A. $1/2$
- B. $1$
- C. $2$
- D. $0$

**Réponse correcte** : A

**Feedback correct**
On cherche l'exposant $n$ pour lequel $4^{n}$ vaut $2$ : $n = 1/2$. Les ordres peuvent être fractionnaires.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un ordre $1$ quadruplerait la vitesse en même temps que la concentration.
- Si C : Un ordre $2$ multiplierait la vitesse par $16$.
- Si D : Un ordre $0$ laisserait la vitesse inchangée, alors qu'elle double.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-ana-1101
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour une réaction, on trouve $k = 3{,}0 \times 10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$. Que peut-on en déduire sur l'ordre global ?

**Options**
- A. L'ordre global est $0$, car $k$ a la même unité que la vitesse
- B. L'ordre global est $1$, car l'unité contient la seconde
- C. L'ordre global est $2$, car l'unité contient des mol/L
- D. L'ordre ne peut pas se déduire de l'unité

**Réponse correcte** : A

**Feedback correct**
Comme $v = k\,[\ce{A}]^0\cdots$, $k$ est homogène à une vitesse : mol·L⁻¹·s⁻¹ correspond à l'ordre global $0$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Pour un ordre $1$, l'unité de $k$ est $\mathrm{s^{-1}}$ : la concentration n'y figure pas.
- Si C : Pour un ordre $2$, l'unité de $k$ est $\mathrm{L \cdot mol^{-1} \cdot s^{-1}}$ : la concentration est au dénominateur.
- Si D : L'unité de $k$ dépend de l'ordre global : elle permet de le retrouver.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-constante-de-vitesse-symbo-eva-1101
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « La réaction $1$ a $k_1 = 2 \times 10^{-2}$ et la réaction $2$ a $k_2 = 5 \times 10^{-3}$ : la réaction $1$ est donc plus rapide. » Que penser de cette affirmation ?

**Options**
- A. On ne peut pas conclure : sans connaître les ordres, donc les unités, et les concentrations, les valeurs de $k$ ne se comparent pas
- B. Elle est correcte : la réaction au $k$ le plus grand est toujours la plus rapide
- C. Elle est correcte, mais seulement pour des réactions d'ordre $1$
- D. Elle est fausse : la vitesse dépend de $k$ à l'inverse, un petit $k$ donnant une réaction plus rapide

**Réponse correcte** : A

**Feedback correct**
$v = k\,[\ce{A}]^n\cdots$ : comparer deux $k$ n'a de sens que pour des réactions de même ordre, dans les mêmes conditions de concentration.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La vitesse dépend aussi des concentrations et des ordres : des $k$ d'unités différentes ne se comparent pas.
- Si C : Pour deux réactions d'ordre $1$ aux mêmes concentrations, la comparaison est valable ; l'énoncé ne précise pas les ordres.
- Si D : La vitesse est proportionnelle à $k$ : un plus grand $k$ donne une plus grande vitesse, toutes choses égales par ailleurs.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-temps-de-demi-reaction-symbo-app-1101
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction d'ordre $1$ a un temps de demi-réaction de $20$ min. Quelle fraction du réactif reste-t-il après $1$ h ?

**Options**
- A. $12{,}5\ \%$
- B. $25\ \%$
- C. $33\ \%$
- D. $6{,}25\ \%$

**Réponse correcte** : A

**Feedback correct**
$1$ h représente $3\,t_{1/2}$ : il reste $(1/2)^3$, soit $1/8$ ou $12{,}5\ \%$ du réactif.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette fraction correspond à deux temps de demi-réaction ($40$ min), pas trois.
- Si C : La disparition n'est pas linéaire : le réactif est divisé par $2$ à chaque temps de demi-réaction.
- Si D : Cette fraction correspond à quatre temps de demi-réaction ($80$ min).

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-temps-de-demi-reaction-symbo-sou-1101
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour une réaction d'ordre $1$, comment le temps de demi-réaction dépend-il de la concentration initiale ?

**Options**
- A. Il n'en dépend pas : il vaut $\ln 2 / k$ quelle que soit la concentration initiale
- B. Il est proportionnel à la concentration initiale
- C. Il est inversement proportionnel à la concentration initiale
- D. Il double chaque fois que la concentration initiale double

**Réponse correcte** : A

**Feedback correct**
Pour un ordre $1$, $t_{1/2} = \ln 2 / k$ : il ne dépend que de $k$, ce qui le distingue des autres ordres.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est le cas pour un ordre $0$, pas pour un ordre $1$.
- Si C : C'est le cas pour un ordre $2$, pas pour un ordre $1$.
- Si D : Pour un ordre $1$, le temps de demi-réaction est le même pour toutes les concentrations initiales.

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-loi-d-arrhenius-symbo-sou-1101
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Sur un graphique de $\ln k$ en fonction de $1/T$, que représente la pente de la droite obtenue ?

**Options**
- A. $-E_a/R$
- B. $E_a/R$
- C. $-E_a \cdot R$
- D. $\ln A$

**Réponse correcte** : A

**Feedback correct**
La loi d'Arrhenius s'écrit $\ln k = \ln A - \dfrac{E_a}{R}\cdot\dfrac{1}{T}$ : pente $-E_a/R$, ordonnée à l'origine $\ln A$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le signe est négatif : $k$ augmente avec la température, donc $\ln k$ diminue quand $1/T$ augmente.
- Si C : La pente fait intervenir $E_a$ divisée par $R$, pas multipliée.
- Si D : $\ln A$ est l'ordonnée à l'origine de la droite, pas sa pente.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-d-arrhenius-symbo-app-1101
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
La droite $\ln k = f(1/T)$ a pour pente $-6\,000$ K. Quelle est l'énergie d'activation, avec $R = 8{,}314\ \mathrm{J \cdot mol^{-1} \cdot K^{-1}}$ ?

**Options**
- A. $50\ \mathrm{kJ \cdot mol^{-1}}$
- B. $0{,}72\ \mathrm{kJ \cdot mol^{-1}}$
- C. $6{,}0\ \mathrm{kJ \cdot mol^{-1}}$
- D. $500\ \mathrm{kJ \cdot mol^{-1}}$

**Réponse correcte** : A

**Feedback correct**
$E_a = 6\,000 \times 8{,}314 \approx 5{,}0 \times 10^{4}$ J·mol⁻¹, soit $50$ kJ·mol⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat divise la pente par $R$ ; il faut la multiplier par $R$.
- Si C : Ce résultat oublie de multiplier par $R$.
- Si D : Ce résultat est dix fois trop grand : $6\,000 \times 8{,}314 \approx 5 \times 10^{4}$ J/mol, soit $50$ kJ/mol.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-energie-activation-symbo-com-1101
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Deux réactions ont le même facteur préexponentiel et la même température ; leurs énergies d'activation valent $40$ et $80$ kJ·mol⁻¹. Laquelle a la plus grande constante de vitesse ?

**Options**
- A. Celle de $40$ kJ·mol⁻¹, car une barrière plus basse est franchie par davantage de particules
- B. Celle de $80$ kJ·mol⁻¹, car une barrière plus haute libère plus d'énergie
- C. Les deux ont la même constante, puisque $A$ et $T$ sont identiques
- D. On ne peut pas comparer sans connaître $\Delta_rH^\circ$

**Réponse correcte** : A

**Feedback correct**
Dans $k = A\,e^{-E_a/RT}$, une énergie d'activation plus faible donne une exponentielle plus grande, donc un $k$ plus grand.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La hauteur de la barrière ne mesure pas l'énergie libérée : une barrière plus haute ralentit la réaction.
- Si C : $k = A\,e^{-E_a/RT}$ dépend aussi de $E_a$ : des barrières différentes donnent des constantes différentes.
- Si D : La comparaison des constantes de vitesse ne fait intervenir que $E_a$, $A$ et $T$.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-energie-activation-symbo-app-1101
concept: energie-activation
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction a $\Delta_rH^\circ = -25$ kJ·mol⁻¹ et une énergie d'activation $E_a = 60$ kJ·mol⁻¹ dans le sens direct. Quelle est l'énergie d'activation du sens inverse ?

**Options**
- A. $85$ kJ·mol⁻¹
- B. $35$ kJ·mol⁻¹
- C. $60$ kJ·mol⁻¹
- D. $-25$ kJ·mol⁻¹

**Réponse correcte** : A

**Feedback correct**
Sur le profil énergétique, $E_{a,\text{inverse}} = E_{a,\text{direct}} - \Delta_rH^\circ = 60 + 25 = 85$ kJ·mol⁻¹.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat soustrait $25$ à $60$ : la réaction inverse est endothermique, sa barrière est plus haute.
- Si C : Les barrières directe et inverse ne sont égales que si $\Delta_rH^\circ$ est nulle.
- Si D : Une énergie d'activation est toujours positive : $-25$ kJ·mol⁻¹ est l'enthalpie de réaction.

**Référence manuel** : vitesse-de-reaction-energie-activation

---

---
id: q-catalyseur-symbo-eva-1101
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Un catalyseur déplace l'équilibre vers les produits, car il accélère la réaction directe. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : il accélère les deux sens de la même façon, donc ne déplace pas l'équilibre
- B. Elle est correcte : plus la réaction directe est rapide, plus on forme de produits à l'équilibre
- C. Elle est correcte, mais seulement pour une réaction exothermique
- D. Elle est fausse : il modifie la constante d'équilibre $K$ dans le sens des réactifs

**Réponse correcte** : A

**Feedback correct**
Un catalyseur abaisse la barrière dans les deux sens : l'équilibre est atteint plus vite, mais sa composition et $K$ ne changent pas.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le catalyseur accélère aussi la réaction inverse : la composition à l'équilibre ne change pas.
- Si C : L'effet du catalyseur sur la composition à l'équilibre est nul, quelle que soit l'enthalpie de réaction.
- Si D : $K$ ne dépend que de la température : un catalyseur ne la modifie pas.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-catalyseur-symbo-app-1101
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un catalyseur abaisse l'énergie d'activation de $80$ à $60$ kJ·mol⁻¹, à $300$ K, sans changer le facteur préexponentiel. De quel ordre de grandeur $k$ est-elle multipliée ? On donne $R = 8{,}314\ \mathrm{J \cdot mol^{-1} \cdot K^{-1}}$.

**Options**
- A. $3 \times 10^{3}$
- B. $3 \times 10^{-4}$
- C. $8$
- D. On ne peut pas le calculer sans connaître $A$

**Réponse correcte** : A

**Feedback correct**
Le rapport vaut $\exp\!\big(\Delta E_a / RT\big)$ avec $\Delta E_a = 20\,000$ J·mol⁻¹ : exposant $\approx 8{,}0$, donc un facteur $\approx 3 \times 10^{3}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce facteur est l'inverse du bon : abaisser la barrière augmente $k$, il ne le diminue pas.
- Si C : Ce résultat est l'exposant $\Delta E_a / RT$ lui-même : il faut en prendre l'exponentielle.
- Si D : Le facteur préexponentiel est le même avant et après : il se simplifie dans le rapport des constantes.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-etape-elementaire-symbo-sou-1101
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Qu'appelle-t-on un intermédiaire réactionnel ?

**Options**
- A. Une espèce formée dans une étape et consommée dans une étape suivante, qui n'apparaît pas dans l'équation bilan
- B. Un réactif présent en excès par rapport à l'autre
- C. Une espèce qui accélère la réaction puis est régénérée
- D. Un produit stable formé à la fin de la réaction

**Réponse correcte** : A

**Feedback correct**
Un intermédiaire est produit par une étape et consommé par une autre : il s'élimine de la somme des étapes et ne figure pas dans le bilan.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un excès de réactif apparaît dans l'équation bilan : ce n'est pas un intermédiaire.
- Si C : Cette description correspond à un catalyseur, qui est consommé puis régénéré.
- Si D : Un intermédiaire est instable et disparaît avant la fin de la réaction, contrairement à un produit.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-elementaire-symbo-ana-1101
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Un mécanisme comporte deux étapes : (1) $\ce{O3 -> O2 + O}$ ; (2) $\ce{O + O3 -> 2 O2}$. Quels sont le bilan et l'intermédiaire réactionnel ?

**Options**
- A. Bilan $\ce{2 O3 -> 3 O2}$ ; l'intermédiaire est $\ce{O}$
- B. Bilan $\ce{O3 -> O2 + O}$ ; l'intermédiaire est $\ce{O2}$
- C. Bilan $\ce{2 O3 -> 3 O2}$ ; l'intermédiaire est $\ce{O3}$
- D. Bilan $\ce{O3 + O -> O2}$ ; il n'y a pas d'intermédiaire

**Réponse correcte** : A

**Feedback correct**
Additionnées, les deux étapes donnent $2\,\ce{O3 + O -> 3 O2 + O}$ ; $\ce{O}$, formé puis consommé, s'élimine : le bilan est $\ce{2 O3 -> 3 O2}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce n'est que la première étape : le bilan est la somme des deux étapes, et $\ce{O2}$ est un produit.
- Si C : $\ce{O3}$ est le réactif : il est consommé sans avoir été formé auparavant.
- Si D : Le bilan est la somme des deux étapes, et $\ce{O}$ y disparaît : c'est un intermédiaire.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-com-1101
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi une étape rapide qui suit une étape lente ne modifie-t-elle pas la vitesse globale ?

**Options**
- A. Parce que le produit de l'étape lente est consommé aussitôt : la vitesse est fixée par le goulot d'étranglement
- B. Parce que les étapes rapides n'interviennent pas dans le mécanisme
- C. Parce que la vitesse globale est la moyenne des vitesses des étapes
- D. Parce qu'une étape rapide est toujours une étape réversible

**Réponse correcte** : A

**Feedback correct**
Comme sur une chaîne de montage, le débit de l'ensemble est celui du poste le plus lent : accélérer une étape rapide ne change rien.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les étapes rapides font partie du mécanisme ; elles ne fixent simplement pas la vitesse.
- Si C : La vitesse globale est celle de l'étape la plus lente, pas une moyenne.
- Si D : Une étape rapide n'est pas forcément réversible : elle est seulement plus rapide que l'étape limitante.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-ana-1101
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Mécanisme : (1) $\ce{A + B -> I}$ (lente) ; (2) $\ce{I + C -> P}$ (rapide). On triple $[\ce{C}]$ sans toucher à $[\ce{A}]$ ni à $[\ce{B}]$. Que devient la vitesse de formation de $\ce{P}$ ?

**Options**
- A. Elle ne change pas : la loi de vitesse globale est $v = k\,[\ce{A}]\,[\ce{B}]$
- B. Elle est multipliée par $3$, comme $[\ce{C}]$
- C. Elle est multipliée par $9$, car $\ce{C}$ intervient deux fois
- D. Elle diminue, car $\ce{C}$ consomme l'intermédiaire $\ce{I}$

**Réponse correcte** : A

**Feedback correct**
L'étape lente est la seule à fixer la vitesse : $v = k\,[\ce{A}]\,[\ce{B}]$, sans $[\ce{C}]$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\ce{C}$ n'intervient que dans l'étape rapide : il n'apparaît pas dans la loi de vitesse globale.
- Si C : $\ce{C}$ n'intervient qu'une fois, et dans l'étape rapide : il est absent de la loi de vitesse.
- Si D : Consommer $\ce{I}$ plus vite n'accélère ni ne ralentit l'étape lente qui le forme.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-catalyseur-symbo-app-1701
concept: catalyseur
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un catalyseur multiplie par $50$ la constante de vitesse $k$ d'une réaction d'ordre $1$ ($v = k\,[\ce{A}]$). Que devient la vitesse initiale pour les mêmes concentrations et la même température ?

**Options**
- A. Elle est multipliée par $50$
- B. Elle est divisée par $50$
- C. Elle est inchangée
- D. Elle est multipliée par $\sqrt{50}$

**Réponse correcte** : A

**Feedback correct**
Avec $v = k\,[\ce{A}]$ et $[\ce{A}]$ inchangée, la vitesse est proportionnelle à $k$ : elle est multipliée par $50$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un catalyseur accélère la réaction : la vitesse augmente.
- Si C : La vitesse est proportionnelle à $k$ : si $k$ est multipliée par $50$, la vitesse l'est aussi.
- Si D : La vitesse d'une réaction d'ordre $1$ est proportionnelle à $k$, pas à sa racine carrée.

**Référence manuel** : vitesse-de-reaction-catalyseur

---

---
id: q-constante-de-vitesse-symbo-app-1701
concept: constante-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction d'ordre $1$ a pour loi de vitesse $v = k\,[\ce{A}]$, avec $k = 0{,}030\ \mathrm{s^{-1}}$. Quelle est la vitesse pour $[\ce{A}] = 0{,}50$ mol/L ?

**Options**
- A. $0{,}015\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $0{,}030\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $17\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $0{,}060\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La vitesse vaut $k$ fois $[\ce{A}]$, soit $0{,}030 \times 0{,}50$, donc $0{,}015\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur recopie $k$ sans la multiplier par la concentration.
- Si C : Ce résultat divise la concentration par $k$ au lieu de les multiplier.
- Si D : Ce résultat divise $k$ par la concentration au lieu de multiplier.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-etape-elementaire-symbo-sou-1701
concept: etape-elementaire
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment appelle-t-on une étape élémentaire dans laquelle deux particules entrent en collision pour réagir ?

**Options**
- A. Une étape bimoléculaire
- B. Une étape unimoléculaire
- C. Une étape trimoléculaire
- D. Un intermédiaire réactionnel

**Réponse correcte** : A

**Feedback correct**
La molécularité compte les particules qui réagissent dans l'étape : deux particules, c'est une étape bimoléculaire.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une étape unimoléculaire ne fait intervenir qu'une seule particule.
- Si C : Une étape trimoléculaire fait intervenir trois particules, ce qui est très rare.
- Si D : Un intermédiaire est une espèce formée puis consommée dans le mécanisme, et non un type d'étape.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-etape-limitante-symbo-app-1701
concept: etape-limitante
sous-partie: 10C
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un mécanisme comporte deux étapes : (1) $\ce{A -> I}$ (lente) ; (2) $\ce{I + B -> P}$ (rapide). Quelle est la loi de vitesse de la réaction globale ?

**Options**
- A. $v = k\,[\ce{A}]$
- B. $v = k\,[\ce{A}]\,[\ce{B}]$
- C. $v = k\,[\ce{I}]\,[\ce{B}]$
- D. $v = k\,[\ce{A}]^2$

**Réponse correcte** : A

**Feedback correct**
L'étape lente fixe la vitesse globale ; étant élémentaire et unimoléculaire, sa loi est $v = k\,[\ce{A}]$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\ce{B}$ intervient seulement dans l'étape rapide, qui ne limite pas la vitesse.
- Si C : Cette loi décrit l'étape rapide ; de plus $\ce{I}$ est un intermédiaire.
- Si D : L'étape lente est unimoléculaire : l'exposant de $[\ce{A}]$ est $1$.

**Référence manuel** : vitesse-de-reaction-mecanisme

---

---
id: q-loi-d-arrhenius-symbo-eva-1701
concept: loi-d-arrhenius
sous-partie: 10B
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « D'après la loi d'Arrhenius, plus l'énergie d'activation $E_a$ est grande, plus la constante de vitesse $k$ est grande. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : à température donnée, une $E_a$ plus grande donne un $k$ plus petit
- B. Elle est correcte : une grande $E_a$ signifie des collisions plus énergiques, donc plus de réactions
- C. Elle est correcte : $k$ est proportionnel à $E_a$
- D. Elle est fausse : $E_a$ n'a aucun effet sur $k$

**Réponse correcte** : A

**Feedback correct**
Dans $k = A\,e^{-E_a/RT}$, augmenter $E_a$ réduit l'exponentielle, donc $k$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une grande $E_a$ signifie qu'une barrière plus haute doit être franchie : moins de collisions réussissent.
- Si C : Dans la loi d'Arrhenius, $E_a$ apparaît dans un exposant négatif : $k$ diminue quand $E_a$ augmente.
- Si D : $E_a$ intervient dans l'exponentielle de la loi d'Arrhenius : son effet est considérable.

**Référence manuel** : vitesse-de-reaction-arrhenius

---

---
id: q-loi-de-vitesse-symbo-app-1701
concept: loi-de-vitesse
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction suit la loi $v = k\,[\ce{A}]^2\,[\ce{B}]$. Que devient la vitesse si l'on triple $[\ce{A}]$ et divise $[\ce{B}]$ par $3$ ?

**Options**
- A. Elle est multipliée par $3$
- B. Elle est inchangée
- C. Elle est multipliée par $9$
- D. Elle est multipliée par $27$

**Réponse correcte** : A

**Feedback correct**
Le facteur vaut $3^2 \times \tfrac{1}{3}$, soit $3$ : la vitesse est multipliée par $3$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'exposant $2$ de $[\ce{A}]$ fait agir le facteur $3$ au carré, ce qui ne se compense pas avec la division de $[\ce{B}]$ par $3$.
- Si C : Ce résultat oublie la division de $[\ce{B}]$ par $3$.
- Si D : Ce résultat applique le facteur $3$ trois fois, alors que $[\ce{B}]$ est divisée par $3$.

**Référence manuel** : vitesse-de-reaction-loi-vitesse

---

---
id: q-temps-de-demi-reaction-symbo-app-1701
concept: temps-de-demi-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une réaction d'ordre $1$ a un temps de demi-réaction de $10$ min. Avec $[\ce{A}]_0 = 0{,}80$ mol/L, quelle est la concentration après $30$ min ?

**Options**
- A. $0{,}10$ mol/L
- B. $0{,}27$ mol/L
- C. $0{,}20$ mol/L
- D. $0{,}40$ mol/L

**Réponse correcte** : A

**Feedback correct**
$30$ min représentent trois temps de demi-réaction : la concentration est divisée par $2^3$, soit $0{,}80 / 8 = 0{,}10$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat divise par $3$ ; en ordre $1$, la concentration est divisée par $2$ à chaque temps de demi-réaction.
- Si C : Cette valeur correspond à deux temps de demi-réaction ($20$ min), pas à trois.
- Si D : Cette valeur correspond à un seul temps de demi-réaction ($10$ min).

**Référence manuel** : vitesse-de-reaction-evolution

---

---
id: q-vitesse-de-reaction-symbo-app-1701
concept: vitesse-de-reaction
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{A + 3B -> 2C}$, le produit $\ce{C}$ apparaît à la vitesse de $0{,}12\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$. Quelle est la vitesse de la réaction ?

**Options**
- A. $0{,}060\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$
- B. $0{,}12\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$
- C. $0{,}24\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$
- D. $0{,}040\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La vitesse de réaction vaut la vitesse de formation de $\ce{C}$ divisée par son coefficient $2$ : $0{,}060\ \mathrm{mol \cdot L^{-1} \cdot min^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est la vitesse de formation de $\ce{C}$ ; la vitesse de réaction divise par le coefficient $2$.
- Si C : Ce résultat multiplie par le coefficient au lieu de diviser.
- Si D : Ce résultat divise par $3$, qui est le coefficient de $\ce{B}$ et non de $\ce{C}$.

**Référence manuel** : vitesse-de-reaction-mesure

---

---
id: q-vitesse-initiale-symbo-app-1701
concept: vitesse-initiale
sous-partie: 10A
chapitre: vitesse-de-reaction
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{X -> produits}$, la concentration de $\ce{X}$ passe de $1{,}00$ à $0{,}92$ mol/L pendant les $4{,}0$ premières secondes. Quelle est la vitesse initiale approchée ?

**Options**
- A. $0{,}020\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $0{,}080\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- C. $50\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- D. $0{,}23\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$

**Réponse correcte** : A

**Feedback correct**
La vitesse initiale approchée vaut la variation de concentration, $0{,}08$ mol/L, divisée par $4{,}0$ s : $0{,}020\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est la variation de concentration, qu'il faut diviser par la durée de $4{,}0$ s.
- Si C : Ce résultat divise la durée par la variation de concentration, au lieu de l'inverse.
- Si D : Ce résultat divise la concentration finale par la durée, au lieu de la variation de concentration.

**Référence manuel** : vitesse-de-reaction-mesure

---

