# Banque de questions — Chapitre 11
# Équilibre chimique 1 — constante d'équilibre K
# Slug : equilibre-chimique-1

_Projet-Balmer / Balmer-Cloud — Généré le 2026-11-09_
_Statut : lots en cours de rédaction, toutes les questions sont `to_fix` tant que LUM n'a pas relu l'échantillon._

---

<!-- LÉGENDE
Niveau R1 : macro = macroscopique | parti = particulaire | symbo = symbolique
Niveau    : sou = se souvenir | com = comprendre | app = appliquer | ana = analyser | eva = évaluer (Anderson & Krathwohl, 2001)
Statut    : validated | rejected | to_fix
Niveau    : OS (chapitre entier, voir toc.yaml)
-->

<!-- CONCEPT : equilibre-dynamique — Équilibre dynamique -->
<!-- CONCEPT : loi-action-masse — Loi d’action de masse -->
<!-- CONCEPT : activite-chimique — Activité chimique -->
<!-- CONCEPT : constante-kp — Constante d’équilibre Kp -->
<!-- CONCEPT : constante-kc — Constante d’équilibre Kc -->
<!-- CONCEPT : quotient-reactionnel — Quotient réactionnel Q -->
<!-- CONCEPT : principe-le-chatelier — Principe de Le Châtelier -->
<!-- CONCEPT : methode-variable-x — Méthode de la variable x -->
<!-- CONCEPT : catalyseur-equilibre — Catalyseur et équilibre -->

---
id: q-equilibre-dynamique-macro-sou-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: sou
misconception: equilibre-dynamique--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle définition de l'équilibre dynamique est correcte ?

**Options**
- A. Les réactions directe et inverse se sont arrêtées ; les concentrations ne changent plus
- B. Les réactifs ont été entièrement consommés
- C. Les concentrations des réactifs et des produits sont égales
- D. Les deux réactions ont même vitesse ; les concentrations sont constantes

**Réponse correcte** : D

**Feedback correct**
À l'équilibre, la réaction directe et la réaction inverse se poursuivent à la même vitesse : les concentrations macroscopiques sont constantes parce que ce qui est formé est aussitôt reconsommé.

**Feedback incorrect**
- Si A : Les réactions ne s'arrêtent pas : ce sont leurs effets qui se compensent.
- Si B : À l'équilibre, réactifs et produits coexistent ; aucun n'est épuisé.
- Si C : L'égalité des vitesses n'implique pas l'égalité des concentrations : celles-ci dépendent de $K$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-macro-com-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: equilibre-dynamique--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
On enferme du dioxyde d'azote brun $\ce{NO2}$ dans un récipient fermé. La teinte s'atténue puis reste identique. Quelle explication est correcte ?

**Options**
- A. Le $\ce{NO2}$ est entièrement consommé : il ne reste que du $\ce{N2O4}$ incolore
- B. Plus aucune collision n'a lieu dans le récipient fermé
- C. La réaction inverse s'est arrêtée : tout le $\ce{N2O4}$ formé est conservé
- D. Les réactions directe et inverse se poursuivent à la même vitesse

**Réponse correcte** : D

**Feedback correct**
Une teinte constante traduit des concentrations constantes, pas l'arrêt des réactions : $\ce{NO2}$ se transforme en $\ce{N2O4}$ aussi vite que $\ce{N2O4}$ redonne $\ce{NO2}$.

**Feedback incorrect**
- Si A : Si tout le $\ce{NO2}$ avait disparu, la teinte serait nulle ; or une teinte brune subsiste.
- Si B : Les collisions continuent ; ce sont leurs effets nets qui s'annulent.
- Si C : La réaction inverse continue : $\ce{N2O4}$ se dissocie en $\ce{NO2}$ à la même vitesse qu'il se forme.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-parti-com-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
misconception: equilibre-dynamique--concentrations-egales
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans le récipient de l'équilibre $\ce{2 NO2 <=> N2O4}$, que décrit correctement le niveau particulaire ?

**Options**
- A. Autant de $\ce{NO2}$ se combinent que de $\ce{N2O4}$ se dissocient
- B. Les molécules de $\ce{N2O4}$ formées restent liées et ne se dissocient plus
- C. Les molécules ne se rencontrent plus, car le système est immobile
- D. Les molécules de $\ce{NO2}$ et de $\ce{N2O4}$ sont en nombre égal

**Réponse correcte** : A

**Feedback correct**
À l'échelle des molécules, les transformations directe et inverse continuent sans cesse ; leurs vitesses étant égales, les nombres de molécules de chaque espèce restent constants.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La dissociation de $\ce{N2O4}$ se poursuit : c'est elle qui compense la formation.
- Si C : Les molécules restent en mouvement permanent ; l'équilibre est dynamique.
- Si D : L'égalité des vitesses d'échange n'impose pas l'égalité des nombres de molécules.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-parti-ana-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: ana
misconception: equilibre-dynamique--vitesse-directe-croit
date_validation: 2026-11-09
statut: validated
---

**Question**
On part de $\ce{NO2}$ pur dans un récipient fermé. Comment évoluent les vitesses $v_\text{directe}$ (formation de $\ce{N2O4}$) et $v_\text{inverse}$ jusqu'à l'équilibre ?

**Options**
- A. Les deux vitesses restent constantes et égales depuis le début
- B. $v_\text{directe}$ augmente jusqu'à l'équilibre, $v_\text{inverse}$ reste nulle
- C. $v_\text{directe}$ diminue et $v_\text{inverse}$ augmente, jusqu'à l'égalité
- D. Les deux vitesses s'annulent à l'équilibre

**Réponse correcte** : C

**Feedback correct**
Au départ seule la réaction directe a lieu (vitesse maximale) ; elle ralentit au fil de la consommation de $\ce{NO2}$ tandis que la réaction inverse s'accélère avec $[\ce{N2O4}]$, jusqu'à l'égalité.

**Feedback incorrect**
- Si A : Au départ il n'y a pas de $\ce{N2O4}$ : $v_\text{inverse}=0$ et $v_\text{directe}$ est maximale.
- Si B : $v_\text{directe}$ diminue car $[\ce{NO2}]$ diminue ; $v_\text{inverse}$ n'est nulle qu'au départ.
- Si C : C'est une bonne réponse.
- Si D : À l'équilibre les vitesses sont égales, mais non nulles : l'équilibre est dynamique.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-symbo-eva-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: equilibre-dynamique--concentrations-egales
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève écrit : « à l'équilibre $\ce{2 NO2 <=> N2O4}$, on a forcément $[\ce{NO2}]=[\ce{N2O4}]$ ». Que penser de cette affirmation ?

**Options**
- A. Elle est vraie si la constante d'équilibre vaut $K=1$
- B. Elle est vraie : des vitesses égales entraînent des concentrations égales
- C. Elle est fausse : les vitesses sont égales, pas les concentrations
- D. Elle est vraie uniquement à haute température

**Réponse correcte** : C

**Feedback correct**
Les vitesses sont égales à l'équilibre, pas les concentrations : celles-ci obéissent à $K=[\ce{N2O4}]/[\ce{NO2}]^2$, qui peut donner des concentrations très différentes.

**Feedback incorrect**
- Si A : Ici $K=[\ce{N2O4}]/[\ce{NO2}]^2$ : $K=1$ n'impose pas $[\ce{NO2}]=[\ce{N2O4}]$ (les unités de concentration ne s'annulent pas).
- Si B : Confusion entre vitesses et concentrations : des vitesses égales n'impliquent pas des concentrations égales.
- Si C : C'est une bonne réponse.
- Si D : La température modifie $K$, donc les concentrations d'équilibre, mais pas leur rapport « égal » par principe.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-symbo-eva-002
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: equilibre-dynamique--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « puisque les concentrations ne changent plus, il ne se passe plus rien dans le récipient ». Quelles propositions sont correctes ?

**Options**
- A. L'affirmation est vraie : à l'équilibre $Q=K$, donc les réactions ont cessé
- B. La composition macroscopique constante résulte d'une compensation entre transformation directe et inverse
- C. L'affirmation est vraie : les réactifs ont été entièrement consommés
- D. L'affirmation est fausse : les deux réactions se poursuivent à vitesses égales

**Réponse correcte** : B,D

**Feedback correct**
Des concentrations constantes sont un bilan net nul, non l'absence de réactions : les deux sens se poursuivent à la même vitesse.

**Feedback incorrect**
- Si A : $Q=K$ signale l'équilibre, pas l'arrêt des réactions.
- Si B : C'est une bonne réponse.
- Si C : Aucun réactif n'est épuisé à l'équilibre.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-loi-action-masse-macro-com-001
concept: loi-action-masse
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
On prépare quatre mélanges différents de $\ce{H2}$, $\ce{I2}$ et $\ce{HI}$ à 425 °C et on attend l'équilibre. Quelle grandeur a la même valeur dans les quatre mélanges ?

**Options**
- A. La concentration de $\ce{HI}$ à l'équilibre dans chaque mélange
- B. Le rapport $K_c=[\ce{HI}]^2/([\ce{H2}][\ce{I2}])$
- C. La concentration de $\ce{H2}$ à l'équilibre dans chaque mélange
- D. La durée nécessaire pour atteindre l'équilibre dans chaque mélange

**Réponse correcte** : B

**Feedback correct**
À température fixée, $K_c$ est la même quel que soit le mélange de départ : les compositions d'équilibre diffèrent, mais le rapport $[\ce{HI}]^2/([\ce{H2}][\ce{I2}])$ vaut toujours environ 54.

**Feedback incorrect**
- Si A : $[\ce{HI}]$ dépend de la composition initiale ; seul le rapport de $K_c$ est fixe.
- Si B : C'est une bonne réponse.
- Si C : $[\ce{H2}]$ varie d'un mélange à l'autre.
- Si D : $K$ ne renseigne pas sur la vitesse d'approche de l'équilibre.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-loi-action-masse-macro-eva-001
concept: loi-action-masse
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: eva
misconception: loi-action-masse--k-grand-reaction-rapide
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « la constante d'une réaction vaut $K=10^{20}$, donc l'équilibre est atteint en quelques secondes ». Que penser de cette affirmation ?

**Options**
- A. Elle est vraie : une grande valeur de $K$ signifie une réaction rapide
- B. Elle est fausse : une grande valeur de $K$ signifie que la réaction est impossible
- C. Elle est fausse : $K$ renseigne sur la position, pas sur la vitesse
- D. Elle est vraie, mais seulement à haute température

**Réponse correcte** : C

**Feedback correct**
$K$ décrit où se situe l'équilibre ; la vitesse dépend de l'énergie d'activation (chapitre 10). Une réaction très favorable peut être très lente.

**Feedback incorrect**
- Si A : Une grande valeur de $K$ indique une forte proportion de produits, non une vitesse élevée.
- Si B : Une grande valeur de $K$ signifie au contraire que les produits sont fortement favorisés.
- Si C : C'est une bonne réponse.
- Si D : La température n'établit pas de lien général entre $K$ et la vitesse.

**Référence manuel** : equilibre-chimique-1-interpretation

---

---
id: q-loi-action-masse-macro-eva-002
concept: loi-action-masse
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: eva
misconception: loi-action-masse--k-grand-reaction-rapide
date_validation: 2026-11-09
statut: validated
---

**Question**
La synthèse de l'ammoniac $\ce{N2 + 3 H2 <=> 2 NH3}$ a $K\approx 6{,}1\times10^{5}$ à 298 K. Un élève conclut : « le mélange $\ce{N2}$/$\ce{H2}$ doit donc former de l'ammoniac en quelques secondes à 25 °C ». Quelles propositions sont correctes ?

**Options**
- A. Le raisonnement est erroné : $K$ indique la composition d'équilibre, pas le temps nécessaire pour l'atteindre
- B. Une grande valeur de $K$ prouve que la réaction est exothermique donc rapide
- C. La valeur de $K$ est fausse : un mélange qui ne réagit pas a forcément $K<1$
- D. La liaison $\ce{N#N}$ est très solide : la barrière d'activation est élevée et la réaction est très lente à 25 °C sans catalyseur

**Réponse correcte** : A,D

**Feedback correct**
Thermodynamiquement favorable ne veut pas dire rapide : $K$ renseigne sur la position de l'équilibre, tandis que la vitesse est gouvernée par l'énergie d'activation.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le signe de $\Delta_rH^\circ$ ne détermine pas la vitesse, et $K$ non plus.
- Si C : Un système peut avoir $K$ grand et rester cinétiquement bloqué.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-interpretation

---

---
id: q-loi-action-masse-parti-com-001
concept: loi-action-masse
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pourquoi une même valeur de $K$ est-elle compatible avec une infinité de compositions du mélange ?

**Options**
- A. Parce que les molécules n'interagissent pas entre elles à l'équilibre
- B. Parce que la composition d'équilibre ne dépend pas des quantités de matière initiales ni de $K$
- C. Parce que la réaction s'arrête dès qu'un des réactifs manque
- D. Parce que seul un rapport d'activités est imposé : plusieurs compositions le donnent

**Réponse correcte** : D

**Feedback correct**
$K$ ne fixe qu'un rapport entre les activités : différentes compositions initiales conduisent à des compositions d'équilibre différentes, mais toutes vérifient ce rapport.

**Feedback incorrect**
- Si A : Les interactions (collisions réactives) se poursuivent dans les deux sens.
- Si B : La composition dépend bien de $K$ et des quantités de départ.
- Si C : Un équilibre se caractérise par la coexistence de tous les constituants.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-loi-action-masse-symbo-sou-001
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
misconception: loi-action-masse--constituants-independants
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est l'expression de $K_c$ pour $\ce{2 SO2(g) + O2(g) <=> 2 SO3(g)}$ ?

**Options**
- A. $K_c=\dfrac{2[\ce{SO3}]}{2[\ce{SO2}]+[\ce{O2}]}$
- B. $K_c=\dfrac{[\ce{SO3}]^2}{[\ce{SO2}]^2[\ce{O2}]}$
- C. $K_c=\dfrac{[\ce{SO2}]^2\,[\ce{O2}]}{[\ce{SO3}]^2}$
- D. $K_c=\dfrac{[\ce{SO3}]}{[\ce{SO2}]\,[\ce{O2}]}$

**Réponse correcte** : B

**Feedback correct**
$K_c$ est le rapport des concentrations des produits sur celles des réactifs, chacune élevée à son coefficient stœchiométrique.

**Feedback incorrect**
- Si A : Les coefficients sont des exposants, pas des facteurs multiplicatifs, et les concentrations des réactifs se multiplient.
- Si B : C'est une bonne réponse.
- Si C : L'expression est inversée : les produits sont au numérateur.
- Si D : Les exposants égaux aux coefficients stœchiométriques ont été oubliés.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-loi-action-masse-symbo-com-001
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans $K_c$ de $\ce{N2 + 3 H2 <=> 2 NH3}$, pourquoi $[\ce{H2}]$ est-elle élevée à la puissance 3 ?

**Options**
- A. Parce que $\ce{H2}$ est le réactif le plus abondant
- B. Parce que l'exposant est le coefficient de $\ce{H2}$
- C. Parce que la loi de vitesse est du troisième ordre en $\ce{H2}$
- D. Parce que $\ce{H2}$ est un gaz

**Réponse correcte** : B

**Feedback correct**
L'exposant de chaque activité dans $K$ est le coefficient stœchiométrique de l'espèce dans l'équation écrite.

**Feedback incorrect**
- Si A : L'abondance n'intervient pas dans l'écriture de l'expression de $K$.
- Si B : C'est une bonne réponse.
- Si C : L'ordre d'une loi de vitesse est expérimental ; l'exposant de $K$ vient de la stœchiométrie.
- Si D : Un gaz ou une espèce en solution sont traités de la même façon : l'exposant est le coefficient stœchiométrique.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-loi-action-masse-symbo-app-001
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À 425 °C, $K=54$ pour $\ce{H2(g) + I2(g) <=> 2 HI(g)}$. Quelle est $K$ pour $\ce{HI(g) <=> 1/2 H2(g) + 1/2 I2(g)}$ à la même température ?

**Options**
- A. $0{,}019$
- B. $27$
- C. $0{,}14$
- D. $7{,}3$

**Réponse correcte** : C

**Feedback correct**
Inversion : $1/54$ ; coefficients divisés par 2 : puissance $\tfrac12$. $K=(1/54)^{1/2}=\sqrt{0{,}0185}\approx0{,}14$.

**Feedback incorrect**
- Si A : Cette valeur correspond à l'inversion seule ($1/54$) : il faut en plus tenir compte du facteur $\tfrac12$ (racine carrée).
- Si B : Diviser les coefficients par 2 ne divise pas $K$ par 2 : $K$ est élevée à la puissance $\tfrac12$.
- Si C : C'est une bonne réponse.
- Si D : C'est $\sqrt{54}$ : il faut aussi inverser la réaction.

**Référence manuel** : equilibre-chimique-1-manipulations

---

---
id: q-loi-action-masse-symbo-app-002
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À 298 K, $K=6{,}1\times10^{5}$ pour $\ce{N2 + 3 H2 <=> 2 NH3}$. Quelle est $K$ pour $\ce{1/2 N2 + 3/2 H2 <=> NH3}$ ?

**Options**
- A. $3{,}1\times10^{5}$
- B. $3{,}7\times10^{11}$
- C. $7{,}8\times10^{2}$
- D. $1{,}6\times10^{-6}$

**Réponse correcte** : C

**Feedback correct**
Coefficients multipliés par $\tfrac12$ : $K'=K^{1/2}=\sqrt{6{,}1\times10^{5}}\approx7{,}8\times10^{2}$.

**Feedback incorrect**
- Si A : Diviser les coefficients par 2 ne divise pas $K$ par 2 : $K$ est élevée à la puissance $\tfrac12$.
- Si B : C'est $K^2$ : les coefficients sont divisés par 2, donc la puissance est $\tfrac12$ et non 2.
- Si C : C'est une bonne réponse.
- Si D : Cette valeur correspond à l'inverse ($1/K$) ; la réaction n'est pas inversée ici.

**Référence manuel** : equilibre-chimique-1-manipulations

---

---
id: q-loi-action-masse-symbo-ana-001
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
On connaît $K_1$ pour $\ce{N2 + O2 <=> 2 NO}$ et $K_2$ pour $\ce{2 NO + O2 <=> 2 NO2}$. Quelle expression donne $K$ pour $\ce{N2 + 2 O2 <=> 2 NO2}$ ?

**Options**
- A. $K=K_1+K_2$
- B. $K=K_1/K_2$
- C. $K=\sqrt{K_1\times K_2}$
- D. $K=K_1\times K_2$

**Réponse correcte** : D

**Feedback correct**
La somme des deux équations donne l'équation cherchée ($\ce{NO}$ s'élimine) : la constante est le produit des deux constantes.

**Feedback incorrect**
- Si A : Quand on additionne des équations, les constantes se multiplient (les enthalpies libres s'additionnent).
- Si B : Le quotient correspondrait à la différence des deux équations.
- Si C : La racine carrée interviendrait si les coefficients étaient divisés par 2 : ici aucun coefficient n'est modifié.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-manipulations

---

---
id: q-activite-chimique-macro-com-001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: activite-chimique--solide-dans-k
date_validation: 2026-11-09
statut: validated
---

**Question**
On ajoute du $\ce{CaCO3}$ solide à un système en équilibre $\ce{CaCO3(s) <=> CaO(s) + CO2(g)}$, à température constante. Pourquoi la pression de $\ce{CO2}$ à l'équilibre ne change-t-elle pas ?

**Options**
- A. La pression de $\ce{CO2}$ dépend uniquement de la quantité de $\ce{CaO}$ présent
- B. L'activité d'un solide pur vaut 1 : sa quantité n'intervient pas dans $K$
- C. L'ajout de solide accélère de la même façon la réaction directe et la réaction inverse
- D. Le solide ajouté ne réagit pas, car il est déjà en excès dans le récipient

**Réponse correcte** : B

**Feedback correct**
Pour $\ce{CaCO3(s) <=> CaO(s) + CO2(g)}$, $K=p_{\ce{CO2}}$ : les solides purs ont une activité de 1 et n'apparaissent pas. À $T$ constante, $p_{\ce{CO2}}$ est fixée, quelle que soit la quantité de solide.

**Feedback incorrect**
- Si A : La quantité de $\ce{CaO}$ n'intervient pas non plus : à $T$ donnée, $p_{\ce{CO2}}=K$.
- Si B : C'est une bonne réponse.
- Si C : La vitesse n'est pas en cause : la position de l'équilibre est fixée par $K$, qui ne contient pas la quantité de solide.
- Si D : Un solide en excès peut très bien réagir ; c'est son activité constante, et non son inertie, qui explique l'absence d'effet.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-activite-chimique-symbo-sou-001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
misconception: activite-chimique--solide-dans-k
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelles affirmations sur les activités chimiques sont correctes ?

**Options**
- A. L'activité d'un soluté vaut $[\ce{X}]/c^\circ$ : elle n'a pas d'unité
- B. L'activité d'un gaz vaut $p_i/p^\circ$ : elle n'a pas d'unité
- C. L'activité d'un soluté s'exprime en mol/L
- D. Un solide ou un liquide pur a une activité égale à 1

**Réponse correcte** : A,B,D

**Feedback correct**
Gaz : $p_i/p^\circ$ ; soluté : $[\ce{X}]/c^\circ$ ; solide ou liquide pur : 1. Toutes ces grandeurs sont sans unité.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : L'activité est un nombre sans unité : on divise la concentration par la concentration de référence $c^\circ=1$ mol/L.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-activite-chimique-symbo-app-001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
misconception: activite-chimique--solide-dans-k
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est l'expression de $K$ pour $\ce{Zn(s) + Cu^2+(aq) <=> Zn^2+(aq) + Cu(s)}$ ?

**Options**
- A. $K=[\ce{Zn^2+}][\ce{Cu^2+}]$
- B. $K=\dfrac{[\ce{Zn^2+}]}{[\ce{Cu^2+}]}$
- C. $K=\dfrac{[\ce{Cu^2+}]}{[\ce{Zn^2+}]}$
- D. $K=\dfrac{[\ce{Zn^2+}][\ce{Cu}]}{[\ce{Zn}][\ce{Cu^2+}]}$

**Réponse correcte** : B

**Feedback correct**
Les solides $\ce{Zn}$ et $\ce{Cu}$ ont une activité de 1. Il reste $K=[\ce{Zn^2+}]/[\ce{Cu^2+}]$ (activités = concentrations en mol/L).

**Feedback incorrect**
- Si A : Les produits se placent au numérateur et les réactifs au dénominateur : ce n'est pas un produit de tous les ions.
- Si B : C'est une bonne réponse.
- Si C : L'expression est inversée : les produits sont au numérateur.
- Si D : Les solides purs $\ce{Zn}$ et $\ce{Cu}$ ont une activité de 1 : ils ne figurent pas dans $K$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-activite-chimique-symbo-eva-001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: activite-chimique--solide-dans-k
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève écrit $K=\dfrac{[\ce{CaO}][\ce{CO2}]}{[\ce{CaCO3}]}$ pour $\ce{CaCO3(s) <=> CaO(s) + CO2(g)}$ et précise « $K$ s'exprime en mol/L ». Quelles critiques sont fondées ?

**Options**
- A. L'expression est correcte : tous les constituants de l'équation figurent dans $K$
- B. $K$ est sans unité, car les activités sont des grandeurs sans unité
- C. Il faudrait diviser par la masse de solide présent
- D. Les solides purs ont une activité de 1 et ne figurent pas dans $K$

**Réponse correcte** : B,D

**Feedback correct**
Ici $K=p_{\ce{CO2}}$ : les deux solides sont absents, et $K$ est un nombre sans unité.

**Feedback incorrect**
- Si A : Seuls les constituants dont l'activité varie (gaz, solutés) figurent dans $K$ ; les solides purs en sont absents.
- Si B : C'est une bonne réponse.
- Si C : La quantité de solide n'intervient pas : son activité vaut 1 quelle que soit sa masse.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-constante-kp-macro-com-001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans un mélange gazeux à température constante, que peut-on affirmer de la pression partielle $p_i$ d'un gaz ?

**Options**
- A. Elle vaut la pression totale divisée par le nombre de gaz présents
- B. La somme des pressions partielles est égale à la pression totale
- C. $p_i=x_i\,p_\text{tot}$, où $x_i$ est la fraction molaire de ce gaz
- D. Elle est identique pour tous les gaz du mélange

**Réponse correcte** : B,C

**Feedback correct**
La pression partielle d'un gaz est la part de la pression totale qui lui revient : $p_i=x_i\,p_\text{tot}$, et $\sum p_i=p_\text{tot}$.

**Feedback incorrect**
- Si A : Cela supposerait des fractions molaires égales ; en général $p_i=x_i\,p_\text{tot}$.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : La pression partielle dépend de la quantité de gaz : elle est proportionnelle à sa fraction molaire.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-sou-001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est l'expression de $K_p$ pour $\ce{N2O4(g) <=> 2 NO2(g)}$ ?

**Options**
- A. $K_p=\dfrac{p_{\ce{NO2}}^{\,2}}{p_{\ce{N2O4}}}$, sans unité
- B. $K_p=\dfrac{2\,p_{\ce{NO2}}}{p_{\ce{N2O4}}}$, sans unité
- C. $K_p=\dfrac{p_{\ce{N2O4}}}{p_{\ce{NO2}}^{\,2}}$, sans unité
- D. $K_p=\dfrac{p_{\ce{NO2}}^{\,2}}{p_{\ce{N2O4}}}$, exprimée en atm

**Réponse correcte** : A

**Feedback correct**
$K_p$ est le rapport des pressions partielles (divisées par $p^\circ=1$ atm), chacune élevée à son coefficient : $K_p=p_{\ce{NO2}}^2/p_{\ce{N2O4}}$, sans unité.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le coefficient stœchiométrique est un exposant, pas un facteur.
- Si C : L'expression est inversée : le produit $\ce{NO2}$ est au numérateur.
- Si D : Les pressions sont divisées par $p^\circ=1$ atm : $K_p$ est sans unité.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-com-001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour lesquels de ces équilibres gazeux a-t-on $K_p=K_c$ ?

**Options**
- A. $\ce{N2 + 3 H2 <=> 2 NH3}$
- B. $\ce{N2O4 <=> 2 NO2}$
- C. $\ce{H2 + I2 <=> 2 HI}$
- D. $\ce{CO + H2O <=> CO2 + H2}$

**Réponse correcte** : C,D

**Feedback correct**
$K_p=K_c\,(RT)^{\Delta n}$ : les deux constantes sont égales seulement si $\Delta n=0$, c'est-à-dire autant de moles de gaz de chaque côté.

**Feedback incorrect**
- Si A : Ici $\Delta n=2-4=-2$ : $K_p=K_c\,(RT)^{-2}$, donc $K_p\neq K_c$.
- Si B : Ici $\Delta n=2-1=+1$ : $K_p=K_c\,RT$, donc $K_p\neq K_c$.
- Si C : C'est une bonne réponse.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-app-001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À l'équilibre $\ce{2 SO2(g) + O2(g) <=> 2 SO3(g)}$, on mesure $p_{\ce{SO2}}=0{,}20$ atm, $p_{\ce{O2}}=0{,}10$ atm et $p_{\ce{SO3}}=0{,}60$ atm. Quelle est la valeur de $K_p$ ?

**Options**
- A. $18$
- B. $90$
- C. $30$
- D. $0{,}011$

**Réponse correcte** : B

**Feedback correct**
$K_p=\dfrac{0{,}60^2}{0{,}20^2\times0{,}10}=\dfrac{0{,}36}{0{,}0040}=90$.

**Feedback incorrect**
- Si A : L'exposant 2 a été oublié pour $\ce{SO2}$ au dénominateur.
- Si B : C'est une bonne réponse.
- Si C : Les exposants stœchiométriques ont été oubliés : $0{,}60/(0{,}20\times0{,}10)=30$.
- Si D : C'est l'inverse de la valeur correcte : les produits doivent figurer au numérateur.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-app-002
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À 298 K, $K_c=4{,}6\times10^{-3}$ pour $\ce{N2O4(g) <=> 2 NO2(g)}$. Quelle est $K_p$ à cette température ? ($R=0{,}0821$ L·atm·mol⁻¹·K⁻¹)

**Options**
- A. $2{,}8$
- B. $4{,}6\times10^{-3}$
- C. $0{,}11$
- D. $1{,}9\times10^{-4}$

**Réponse correcte** : C

**Feedback correct**
$\Delta n=2-1=+1$, donc $K_p=K_c\,RT=4{,}6\times10^{-3}\times0{,}0821\times298\approx0{,}11$.

**Feedback incorrect**
- Si A : L'exposant de $RT$ est $\Delta n=+1$, pas 2.
- Si B : $K_p=K_c$ seulement si $\Delta n=0$ ; ici $\Delta n=2-1=+1$.
- Si C : C'est une bonne réponse.
- Si D : L'exposant de $RT$ a le mauvais signe : $\Delta n=+1$, donc $K_p=K_c\,RT$ et non $K_c/RT$.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-eva-001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: constante-kp--k-depend-pression
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « si on double la pression totale d'un mélange à l'équilibre $\ce{N2 + 3 H2 <=> 2 NH3}$ à $T$ constante, $K_p$ double aussi ». Quelle évaluation est correcte ?

**Options**
- A. Faux : $K_p$ est divisée par deux
- B. Vrai : $K_p$ est proportionnelle aux pressions partielles
- C. Faux : $K_p$ ne dépend que de la température
- D. Vrai seulement si $\Delta n\neq0$, ce qui est le cas ici

**Réponse correcte** : C

**Feedback correct**
$K_p$ ne dépend que de la température. Doubler la pression totale déplace la composition (ici vers $\ce{NH3}$), mais $K_p$ garde sa valeur.

**Feedback incorrect**
- Si A : $K_p$ ne varie pas du tout : elle ne dépend que de $T$.
- Si B : $K_p$ est un rapport de pressions partielles à des puissances : il ne varie pas avec la pression totale.
- Si C : C'est une bonne réponse.
- Si D : Quand $\Delta n\neq0$ la composition se déplace, mais la valeur de $K_p$ reste la même à $T$ constante.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kc-macro-com-001
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-11-09
statut: validated
---

**Question**
On prépare quatre mélanges de $\ce{H2}$, $\ce{I2}$ et $\ce{HI}$ de compositions initiales différentes, à la même température. Que peut-on prédire à l'équilibre ?

**Options**
- A. Le rapport dépend de la composition initiale choisie
- B. Seule la concentration de $\ce{HI}$ est la même dans les quatre mélanges
- C. Les concentrations de $\ce{H2}$, $\ce{I2}$ et $\ce{HI}$ sont identiques dans les quatre mélanges
- D. Le rapport $[\ce{HI}]^2/([\ce{H2}][\ce{I2}])$ est le même dans les quatre mélanges

**Réponse correcte** : D

**Feedback correct**
À $T$ fixée, plusieurs compositions à l'équilibre sont possibles, mais le rapport qui définit $K_c$ est toujours le même.

**Feedback incorrect**
- Si A : À $T$ donnée, $K_c$ ne dépend pas de la composition initiale.
- Si B : Aucune concentration n'est imposée individuellement : seul le rapport l'est.
- Si C : Les concentrations dépendent de la composition initiale ; seul le rapport $K_c$ est fixé.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-constante-kc-symbo-sou-001
concept: constante-kc
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est l'expression de $K_c$ pour $\ce{N2(g) + 3 H2(g) <=> 2 NH3(g)}$ ?

**Options**
- A. $K_c=\dfrac{[\ce{NH3}]^2}{[\ce{N2}][\ce{H2}]^3}$, en L²·mol⁻²
- B. $K_c=\dfrac{[\ce{N2}][\ce{H2}]^3}{[\ce{NH3}]^2}$, sans unité
- C. $K_c=\dfrac{[\ce{NH3}]^2}{[\ce{N2}][\ce{H2}]^3}$, sans unité
- D. $K_c=\dfrac{[\ce{NH3}]}{[\ce{N2}][\ce{H2}]}$, sans unité

**Réponse correcte** : C

**Feedback correct**
$K_c$ est le rapport des concentrations (divisées par $c^\circ$) à la puissance de leur coefficient, produits sur réactifs : sans unité.

**Feedback incorrect**
- Si A : Les concentrations sont divisées par $c^\circ=1$ mol/L : $K_c$ est sans unité.
- Si B : L'expression est inversée : le produit est au numérateur.
- Si C : C'est une bonne réponse.
- Si D : Les exposants égaux aux coefficients stœchiométriques ont été oubliés.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kc-symbo-app-001
concept: constante-kc
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À l'équilibre $\ce{N2(g) + 3 H2(g) <=> 2 NH3(g)}$, on mesure $[\ce{N2}]=0{,}50$, $[\ce{H2}]=0{,}20$ et $[\ce{NH3}]=0{,}10$ mol/L. Quelle est la valeur de $K_c$ ?

**Options**
- A. $0{,}10$
- B. $2{,}5$
- C. $1{,}0$
- D. $0{,}40$

**Réponse correcte** : B

**Feedback correct**
$K_c=\dfrac{0{,}10^2}{0{,}50\times0{,}20^3}=\dfrac{0{,}010}{0{,}0040}=2{,}5$.

**Feedback incorrect**
- Si A : Les exposants de $\ce{NH3}$ (2) et de $\ce{H2}$ (3) ont été oubliés ou mal appliqués.
- Si B : C'est une bonne réponse.
- Si C : Les exposants stœchiométriques ont été oubliés : $0{,}10/(0{,}50\times0{,}20)=1{,}0$.
- Si D : C'est l'inverse de la valeur correcte : les produits doivent figurer au numérateur.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kc-symbo-app-002
concept: constante-kc
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À l'équilibre $\ce{H2(g) + I2(g) <=> 2 HI(g)}$, on mesure $[\ce{H2}]=0{,}0040$, $[\ce{I2}]=0{,}0050$ et $[\ce{HI}]=0{,}030$ mol/L. Quelle est la valeur de $K_c$ ?

**Options**
- A. $45$
- B. $1{,}5\times10^{3}$
- C. $0{,}022$
- D. $0{,}10$

**Réponse correcte** : A

**Feedback correct**
$K_c=\dfrac{0{,}030^2}{0{,}0040\times0{,}0050}=\dfrac{9{,}0\times10^{-4}}{2{,}0\times10^{-5}}=45$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'exposant 2 de $[\ce{HI}]$ a été oublié.
- Si C : C'est l'inverse de la valeur correcte : $\ce{HI}$ doit figurer au numérateur.
- Si D : Les concentrations des réactifs se multiplient au dénominateur, elles ne s'additionnent pas.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kc-symbo-ana-001
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{H2 + I2 <=> 2 HI}$ à température constante, deux expériences donnent à l'équilibre : (A) $[\ce{H2}]=[\ce{I2}]=0{,}0100$ et $[\ce{HI}]=0{,}0700$ mol/L ; (B) $[\ce{H2}]=0{,}0020$, $[\ce{I2}]=0{,}0400$ et $[\ce{HI}]=0{,}0626$ mol/L. Que conclure ?

**Options**
- A. $K_c=49$ pour A mais $K_c\approx98$ pour B, car B contient plus de $\ce{I2}$
- B. Une des expériences n'est pas à l'équilibre, car les concentrations diffèrent
- C. $K_c$ est la moyenne des concentrations de $\ce{HI}$
- D. $K_c\approx49$ dans les deux cas : $K_c$ est unique

**Réponse correcte** : D

**Feedback correct**
A : $0{,}0700^2/(0{,}0100\times0{,}0100)=49$. B : $0{,}0626^2/(0{,}0020\times0{,}0400)\approx49$. Même $K_c$ pour des compositions différentes.

**Feedback incorrect**
- Si A : Le calcul de B donne $0{,}0626^2/(0{,}0020\times0{,}0400)\approx49$ : la valeur est la même.
- Si B : Des compositions différentes sont possibles à l'équilibre ; c'est le rapport $K_c$ qui doit être égal.
- Si C : $K_c$ est un rapport de concentrations, pas une moyenne.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-constante-kc-symbo-eva-001
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « après ajout de $\ce{H2}$ à l'équilibre $\ce{N2 + 3 H2 <=> 2 NH3}$, à $T$ constante, $K_c$ augmente puisqu'il se forme plus de $\ce{NH3}$ ». Quelle évaluation est correcte ?

**Options**
- A. Vrai : $K_c$ diminue d'abord puis augmente
- B. Vrai : $K_c$ augmente chaque fois qu'on ajoute un réactif
- C. Faux : $K_c$ devient nulle jusqu'au retour à l'équilibre
- D. Faux : $K_c$ reste inchangée à $T$ constante

**Réponse correcte** : D

**Feedback correct**
L'ajout de $\ce{H2}$ diminue $Q$ ; le système évolue vers $\ce{NH3}$ jusqu'à $Q=K_c$. La valeur de $K_c$ ne change pas.

**Feedback incorrect**
- Si A : $K_c$ ne varie à aucun moment : seul $Q$ est modifié par l'ajout.
- Si B : Ajouter un réactif modifie $Q$, pas $K_c$ : le système évolue jusqu'à retrouver $Q=K_c$.
- Si C : $K_c$ est une constante à $T$ donnée ; elle ne s'annule jamais.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-constante-kc-symbo-eva-002
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: constante-kc--k-independante-temperature
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « $K_c$ de $\ce{N2 + 3 H2 <=> 2 NH3}$ est la même à 298 K et à 700 K ». Quelle évaluation est correcte ?

**Options**
- A. Vrai : $K_c$ ne dépend que de la stœchiométrie de l'équation
- B. Faux, mais seulement pour les réactions endothermiques
- C. Faux : $K_c$ dépend de la température
- D. Vrai : seules la pression et les concentrations modifient $K_c$

**Réponse correcte** : C

**Feedback correct**
$K_c$ est une fonction de la température : elle diminue avec $T$ pour une réaction exothermique comme la synthèse de $\ce{NH3}$.

**Feedback incorrect**
- Si A : La stœchiométrie fixe l'expression de $K_c$, mais sa valeur varie avec $T$ ($\Delta_rG^\circ=-RT\ln K$).
- Si B : $K_c$ varie avec $T$ dès que $\Delta_rH^\circ\neq0$, que la réaction soit endothermique ou exothermique.
- Si C : C'est une bonne réponse.
- Si D : Au contraire, ni la pression ni les concentrations ne modifient $K_c$ ; la température le fait.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-quotient-reactionnel-macro-com-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
La composition d'un mélange réactionnel, à température constante, ne change plus au cours du temps. Que peut-on affirmer ?

**Options**
- A. Les concentrations des réactifs et des produits sont égales
- B. Le quotient réactionnel $Q$ vaut 1
- C. Le quotient réactionnel $Q$ est égal à $K$
- D. Le quotient réactionnel $Q$ est différent de $K$, mais la réaction est bloquée

**Réponse correcte** : C

**Feedback correct**
$Q$ a la même expression que $K$, mais avec la composition du moment. Une composition qui n'évolue plus correspond à $Q=K$.

**Feedback incorrect**
- Si A : L'équilibre n'impose pas l'égalité des concentrations, mais l'égalité $Q=K$.
- Si B : $Q=1$ n'est pas une condition d'équilibre : c'est $Q=K$, et $K$ n'est pas égale à 1 en général.
- Si C : C'est une bonne réponse.
- Si D : Si $Q\neq K$, le système évolue spontanément : la composition ne peut pas rester constante.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-parti-com-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Un mélange contient trop de réactifs par rapport à l'équilibre ($Q<K$). Que se passe-t-il à l'échelle particulaire ?

**Options**
- A. La réaction directe est plus fréquente que l'inverse
- B. Les deux réactions s'arrêtent tant que $Q\neq K$
- C. La réaction inverse se produit plus souvent que la réaction directe
- D. Seules les molécules de produit peuvent réagir

**Réponse correcte** : A

**Feedback correct**
Quand $Q<K$, il y a trop de réactifs : la réaction directe est plus fréquente que l'inverse, jusqu'à ce que les deux se compensent ($Q=K$).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les réactions ne s'arrêtent pas : leur fréquence relative change jusqu'à ce qu'elles se compensent.
- Si C : Avec un excès de réactifs, ce sont les transformations réactifs → produits qui l'emportent.
- Si D : Les molécules de réactif réagissent aussi, et plus souvent que les produits ne se reforment.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-sou-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelles affirmations sur le sens d'évolution d'un système sont correctes ?

**Options**
- A. Si $Q<K$, le système évolue dans le sens direct
- B. Si $Q=K$, le système évolue dans le sens direct jusqu'à épuisement des réactifs
- C. Si $Q>K$, le système évolue dans le sens direct
- D. Si $Q>K$, le système évolue dans le sens inverse

**Réponse correcte** : A,D

**Feedback correct**
$Q<K$ : sens direct ; $Q>K$ : sens inverse ; $Q=K$ : équilibre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Si $Q=K$, le système est à l'équilibre : aucune évolution globale.
- Si C : Si $Q>K$, il y a trop de produits : le système évolue dans le sens inverse.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-com-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Un mélange a un quotient réactionnel $Q>K$. Que peut-on affirmer sur $\Delta_rG=RT\ln(Q/K)$ et sur le sens d'évolution ?

**Options**
- A. $\Delta_rG>0$ : évolution dans le sens inverse
- B. $\Delta_rG>0$ : le système évolue dans le sens direct
- C. $\Delta_rG=0$ : le système est à l'équilibre
- D. $\Delta_rG<0$ : le système évolue dans le sens inverse

**Réponse correcte** : A

**Feedback correct**
$Q>K$ donne $\ln(Q/K)>0$, donc $\Delta_rG>0$ : la réaction directe n'est pas spontanée, le système évolue dans le sens inverse.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\Delta_rG>0$ signifie que le sens direct n'est pas spontané : le système évolue dans le sens inverse.
- Si C : $\Delta_rG=0$ correspond à $Q=K$, ce qui n'est pas le cas ici.
- Si D : Si $Q>K$, le logarithme est positif, donc $\Delta_rG>0$.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-app-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{H2(g) + I2(g) <=> 2 HI(g)}$, $K_c=54$ à 425 °C. Un mélange contient $[\ce{H2}]=0{,}50$, $[\ce{I2}]=0{,}50$ et $[\ce{HI}]=2{,}0$ mol/L. Quelle est la conclusion ?

**Options**
- A. $Q=0{,}063<K$ : sens inverse
- B. $Q=16<K$ : sens inverse
- C. $Q=16<K$ : sens direct
- D. $Q=8<K$ : sens direct

**Réponse correcte** : C

**Feedback correct**
$Q=\dfrac{2{,}0^2}{0{,}50\times0{,}50}=\dfrac{4{,}0}{0{,}25}=16<54$ : il y a trop de réactifs, le système évolue dans le sens direct.

**Feedback incorrect**
- Si A : $Q$ a été inversé (réactifs au numérateur) et la règle de comparaison est fausse.
- Si B : Quand $Q<K$, le système évolue dans le sens direct, vers les produits.
- Si C : C'est une bonne réponse.
- Si D : L'exposant 2 de $[\ce{HI}]$ a été oublié : $Q=2{,}0^2/(0{,}50\times0{,}50)=16$.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-app-002
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{N2O4(g) <=> 2 NO2(g)}$, $K_c=4{,}6\times10^{-3}$ à 298 K. Un mélange contient $[\ce{N2O4}]=0{,}10$ et $[\ce{NO2}]=0{,}050$ mol/L. Quelle est la conclusion ?

**Options**
- A. $Q=40>K$ : évolution dans le sens direct
- B. $Q=0{,}025>K$ : sens direct, vers les produits
- C. $Q=0{,}025>K$ : sens inverse
- D. $Q=0{,}50>K$ : sens inverse

**Réponse correcte** : C

**Feedback correct**
$Q=\dfrac{0{,}050^2}{0{,}10}=0{,}025>4{,}6\times10^{-3}$ : trop de produits, le système évolue dans le sens inverse.

**Feedback incorrect**
- Si A : $Q$ a été inversé (réactif au numérateur) et le sens déduit est faux.
- Si B : Quand $Q>K$, il y a trop de produits : le système évolue dans le sens inverse.
- Si C : C'est une bonne réponse.
- Si D : L'exposant 2 de $[\ce{NO2}]$ a été oublié : la valeur correcte est $Q=0{,}025$.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-ana-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Le système $\ce{H2 + I2 <=> 2 HI}$ ($K_c=54$) est à l'équilibre avec $[\ce{H2}]=[\ce{I2}]=0{,}0100$ et $[\ce{HI}]=0{,}0735$ mol/L. On double brusquement $[\ce{HI}]$ ($0{,}147$ mol/L). Que conclure ?

**Options**
- A. $Q=216=4K$ : sens inverse
- B. $Q=54$ : $K$ est constante, donc le système n'évolue pas
- C. $Q=108=2K$ : $Q>K$, le système évolue dans le sens inverse
- D. $Q=216$ : $Q>K$, le système évolue dans le sens direct

**Réponse correcte** : A

**Feedback correct**
Avant l'ajout, $Q=K=54$. Après : $Q=0{,}147^2/0{,}0100^2\approx216=4K>K$ : le système revient à l'équilibre en formant $\ce{H2}$ et $\ce{I2}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $K$ est constante, mais $Q$ ne l'est pas : l'ajout modifie $Q$.
- Si C : $Q$ dépend de $[\ce{HI}]^2$ : doubler $[\ce{HI}]$ multiplie $Q$ par 4, pas par 2.
- Si D : Si $Q>K$, il y a trop de produits : le sens d'évolution est inverse.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-eva-001
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève écrit : « $Q>K$, donc le système évolue dans le sens direct, vers les produits, pour atteindre l'équilibre ». Quelle évaluation est correcte ?

**Options**
- A. Faux : $Q>K$ signifie que le système est déjà à l'équilibre
- B. Vrai : un $Q$ élevé indique que la réaction directe est favorisée
- C. Vrai : c'est $K$ qui augmente jusqu'à rejoindre $Q$
- D. Faux : $Q>K$ impose une évolution inverse

**Réponse correcte** : D

**Feedback correct**
Le système évolue de façon que $Q$ se rapproche de $K$ : si $Q>K$, $Q$ doit diminuer, donc les produits sont consommés (sens inverse).

**Feedback incorrect**
- Si A : L'équilibre correspond à $Q=K$, pas à $Q>K$.
- Si B : Un $Q$ élevé indique déjà beaucoup de produits ; le système doit en consommer pour revenir à $Q=K$.
- Si C : $K$ ne change pas à $T$ constante : c'est $Q$ qui évolue jusqu'à rejoindre $K$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-methode-variable-x-symbo-sou-001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quel est l'ordre correct des étapes de la méthode de la variable $x$ ?

**Options**
- A. Tableau en $x$ ; résoudre ; comparer $Q$ à $K$ ; $K$ en fonction de $x$ ; vérifier
- B. Comparer $Q$ à $K$ ; tableau en $x$ ; $K$ en fonction de $x$ ; résoudre ; vérifier
- C. $K$ en fonction de $x$ ; tableau en $x$ ; comparer $Q$ à $K$ ; résoudre ; vérifier
- D. Résoudre ; vérifier ; tableau en $x$ ; $K$ en fonction de $x$ ; comparer $Q$ à $K$

**Réponse correcte** : B

**Feedback correct**
Cinq étapes : (1) comparer $Q$ à $K$, (2) tableau d'avancement, (3) $K$ en fonction de $x$, (4) résoudre, (5) calculer et vérifier.

**Feedback incorrect**
- Si A : On ne peut pas résoudre avant d'avoir exprimé $K$ en fonction de $x$.
- Si B : C'est une bonne réponse.
- Si C : Le tableau en $x$ précède l'écriture de $K$ en fonction de $x$.
- Si D : La résolution et la vérification se font en dernier.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-com-001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{N2 + 3 H2 <=> 2 NH3}$, on écrit $-x$ pour $\ce{N2}$, $-3x$ pour $\ce{H2}$ et $+2x$ pour $\ce{NH3}$. Pourquoi un seul $x$ suffit-il ?

**Options**
- A. Une seule inconnue suffit pour toutes les équations chimiques, quelle que soit la stœchiométrie
- B. La stœchiométrie relie les variations de toutes les espèces à un même avancement
- C. $x$ désigne la concentration de $\ce{NH3}$ à l'équilibre
- D. Les trois espèces varient de la même quantité $x$

**Réponse correcte** : B

**Feedback correct**
Si $x$ mol/L de $\ce{N2}$ réagissent, $3x$ de $\ce{H2}$ réagissent et $2x$ de $\ce{NH3}$ se forment : un seul $x$ commande tout le tableau.

**Feedback incorrect**
- Si A : C'est la stœchiométrie de l'équation étudiée qui permet de relier les espèces entre elles.
- Si B : C'est une bonne réponse.
- Si C : $x$ est une variation de concentration (avancement), pas une concentration à l'équilibre.
- Si D : Les variations sont proportionnelles aux coefficients stœchiométriques ($1$, $3$ et $2$), pas égales.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-app-001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On place $\ce{H2}$ et $\ce{I2}$ à $1{,}0$ mol/L chacun, sans $\ce{HI}$. Pour $\ce{H2 + I2 <=> 2 HI}$, $K_c=54$. Quelle est $[\ce{HI}]$ à l'équilibre ?

**Options**
- A. $0{,}79$ mol/L
- B. $0{,}21$ mol/L
- C. $1{,}93$ mol/L
- D. $1{,}57$ mol/L

**Réponse correcte** : D

**Feedback correct**
$\dfrac{(2x)^2}{(1{,}0-x)^2}=54$, donc $\dfrac{2x}{1{,}0-x}=\sqrt{54}=7{,}35$ et $x=0{,}786$. Ainsi $[\ce{HI}]=2x\approx1{,}57$ mol/L.

**Feedback incorrect**
- Si A : C'est la valeur de $x$ ; $[\ce{HI}]=2x$ d'après le tableau d'avancement.
- Si B : C'est $[\ce{H2}]_\text{éq}=1{,}0-x$ ; la question porte sur $[\ce{HI}]$.
- Si C : La racine carrée de $K$ a été oubliée : $(2x)/(1-x)=\sqrt{54}$ et non $54$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-app-002
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
misconception: methode-variable-x--algorithme-sans-controle
date_validation: 2026-11-09
statut: validated
---

**Question**
On dissout $0{,}20$ mol/L d'acide acétique ($K_a=1{,}8\times10^{-5}$). Avec l'approximation $0{,}20-x\approx0{,}20$, quelle est $[\ce{H3O+}]$ et l'approximation est-elle valide ?

**Options**
- A. $1{,}8\times10^{-5}$ mol/L ; valide
- B. $1{,}9\times10^{-3}$ mol/L ; non valide, car $x$ n'est pas nul
- C. $1{,}9\times10^{-3}$ mol/L ; valide ($x/0{,}20<5\,\%$)
- D. $3{,}6\times10^{-6}$ mol/L ; valide

**Réponse correcte** : C

**Feedback correct**
$x^2\approx K_a\times0{,}20=3{,}6\times10^{-6}$, donc $x\approx1{,}9\times10^{-3}$ mol/L. Vérification : $x/0{,}20\approx1\,\%<5\,\%$.

**Feedback incorrect**
- Si A : Cette valeur est celle de $K_a$, pas de $x$.
- Si B : L'approximation est valide si $x$ représente moins de 5 % de la concentration initiale, pas seulement s'il est nul.
- Si C : C'est une bonne réponse.
- Si D : C'est $x^2$ : il faut encore prendre la racine carrée pour obtenir $x$.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-ana-001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
misconception: methode-variable-x--algorithme-sans-controle
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{H2 + I2 <=> 2 HI}$ ($K_c=50$) avec $[\ce{H2}]_0=1{,}0$, $[\ce{I2}]_0=0{,}50$ et $[\ce{HI}]_0=0$ mol/L, l'équation en $x$ a deux racines : $x_1\approx1{,}163$ et $x_2\approx0{,}467$ mol/L. Laquelle retenir ?

**Options**
- A. $x_2\approx0{,}467$, car $x$ ne peut pas dépasser $0{,}50$ mol/L
- B. $x_2\approx0{,}467$, car la plus petite racine est toujours la bonne
- C. $x_1\approx1{,}163$, car la plus grande racine est plus proche de l'équilibre
- D. Les deux sont acceptables : on garde leur moyenne

**Réponse correcte** : A

**Feedback correct**
$x$ est borné par le réactif limitant ($\ce{I2}$, $0{,}50$ mol/L). Avec $x_2$ : $[\ce{I2}]=0{,}033$, $[\ce{H2}]=0{,}533$, $[\ce{HI}]=0{,}934$ mol/L, soit $Q\approx50$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le bon résultat, mais pour une mauvaise raison : il faut vérifier que toutes les concentrations restent positives.
- Si C : Avec $x_1$, $[\ce{I2}]=0{,}50-1{,}163<0$ : une concentration négative n'a pas de sens physique.
- Si D : Une seule racine est physiquement acceptable ; la moyenne ne vérifie pas l'équation.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-eva-001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{N2O4 <=> 2 NO2}$ avec $[\ce{N2O4}]_0=0{,}10$ mol/L, un élève pose $[\ce{N2O4}]=0{,}10-x$ et $[\ce{NO2}]=x$, puis écrit $K_c=x^2/(0{,}10-x)$. Quelle évaluation est correcte ?

**Options**
- A. Incohérent : $\ce{NO2}$ doit augmenter de $2x$
- B. Incohérent : $[\ce{N2O4}]$ devrait augmenter de $x$
- C. Correct : un seul $x$ désigne la même variation pour toutes les espèces
- D. Correct, mais seulement si $K_c\ll1$

**Réponse correcte** : A

**Feedback correct**
Le tableau donne $[\ce{NO2}]=2x$, d'où $K_c=(2x)^2/(0{,}10-x)$. Oublier le coefficient 2 fausse toute la résolution.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\ce{N2O4}$ est le réactif ; il diminue lorsque la réaction avance dans le sens direct.
- Si C : Les variations sont proportionnelles aux coefficients : $2x$ pour $\ce{NO2}$.
- Si D : La valeur de $K_c$ n'autorise pas à ignorer la stœchiométrie dans le tableau.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-principe-le-chatelier-macro-com-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelles affirmations sur le déplacement d'un équilibre sont correctes ?

**Options**
- A. Une hausse de température déplace l'équilibre dans le sens endothermique
- B. Retirer un produit déplace l'équilibre vers les produits
- C. Après la perturbation, le système revient exactement à son état initial
- D. Ajouter un réactif déplace l'équilibre dans le sens qui le consomme

**Réponse correcte** : A,B,D

**Feedback correct**
Le système évolue dans le sens qui s'oppose à la perturbation et en modère l'effet, vers un nouvel état d'équilibre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le système s'adapte : le nouvel équilibre est différent de l'état initial, il ne revient pas en arrière.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-macro-app-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{N2(g) + 3 H2(g) <=> 2 NH3(g)}$ (exothermique), quelles perturbations déplacent l'équilibre vers $\ce{NH3}$ ?

**Options**
- A. Augmenter la température
- B. Retirer $\ce{NH3}$ au fur et à mesure de sa formation
- C. Ajouter de l'argon à volume constant
- D. Augmenter la pression

**Réponse correcte** : B,D

**Feedback correct**
Compression : $\Delta n=-2$, donc déplacement vers le côté qui a le moins de moles gazeuses ($\ce{NH3}$). Retirer $\ce{NH3}$ diminue $Q$ : le système en reforme.

**Feedback incorrect**
- Si A : La réaction directe est exothermique : chauffer déplace l'équilibre dans le sens inverse, endothermique.
- Si B : C'est une bonne réponse.
- Si C : À volume constant, les pressions partielles des constituants ne changent pas : aucun déplacement.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-macro-app-002
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{2 SO2(g) + O2(g) <=> 2 SO3(g)}$, $\Delta_rH^\circ=-198$ kJ/mol. Quelles perturbations déplacent l'équilibre vers $\ce{SO2}$ (sens inverse) ?

**Options**
- A. Comprimer le mélange
- B. Ajouter du $\ce{O2}$
- C. Ajouter du $\ce{SO3}$
- D. Chauffer le mélange

**Réponse correcte** : C,D

**Feedback correct**
Chauffer favorise le sens endothermique (inverse). Ajouter $\ce{SO3}$ augmente $Q$ au-dessus de $K$ : le système évolue dans le sens inverse.

**Feedback incorrect**
- Si A : La compression favorise le côté qui a le moins de moles gazeuses, c'est-à-dire $\ce{SO3}$ (sens direct).
- Si B : Ajouter un réactif déplace l'équilibre vers les produits, donc vers $\ce{SO3}$.
- Si C : C'est une bonne réponse.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-macro-ana-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour synthétiser $\ce{NH3}$ (exothermique), on travaille vers 450 °C et non à 25 °C. Quelle analyse est correcte ?

**Options**
- A. Compromis : réaction trop lente à 25 °C, mais $K$ plus faible à 450 °C
- B. $K$ est plus grande à 450 °C qu'à 25 °C, ce qui augmente le rendement
- C. À 450 °C, la réaction devient endothermique et favorise $\ce{NH3}$
- D. La température n'influence que la vitesse, jamais la composition à l'équilibre

**Réponse correcte** : A

**Feedback correct**
Basse température : $K$ grande mais cinétique trop lente. Haute température : cinétique rapide mais $K$ plus faible. Les conditions industrielles sont un compromis.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La réaction est exothermique : $K$ diminue quand la température augmente.
- Si C : Le signe de $\Delta_rH^\circ$ ne change pas avec la température dans ce contexte.
- Si D : La température modifie $K$, donc la composition à l'équilibre.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-macro-eva-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: eva
misconception: principe-le-chatelier--temperature-exo-vitesse-directe-baisse
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « chauffer une réaction exothermique ralentit la réaction directe, et l'équilibre se déplace donc vers les réactifs ». Quelle évaluation est correcte ?

**Options**
- A. Vrai : une réaction exothermique libère de la chaleur, ce qui la ralentit
- B. Vrai : le système s'oppose à la perturbation en ralentissant la réaction directe
- C. Faux : chauffer n'a aucun effet sur les vitesses, seulement sur $K$
- D. Faux : chauffer accélère les deux réactions, l'inverse davantage

**Réponse correcte** : D

**Feedback correct**
Les deux vitesses augmentent avec $T$. Le sens endothermique est plus accéléré : $K$ diminue pour une réaction exothermique.

**Feedback incorrect**
- Si A : Le caractère exothermique ne fait pas décroître la vitesse quand $T$ augmente.
- Si B : Chauffer ne ralentit aucune des deux réactions ; le déplacement vient de leur accélération inégale.
- Si C : La température augmente les vitesses des deux réactions ; $K$ change parce qu'elles ne sont pas accélérées de la même façon.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-parti-com-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
On ajoute un réactif à un système à l'équilibre, à $T$ constante. Quelle explication particulaire est correcte ?

**Options**
- A. Les deux réactions s'arrêtent le temps que le système retrouve $K$
- B. Les chocs directs sont plus fréquents : $Q<K$ jusqu'à $Q=K$
- C. Le système retourne à son état initial en consommant l'excès
- D. $K$ diminue, ce qui force la réaction directe à se produire

**Réponse correcte** : B

**Feedback correct**
L'ajout de réactif rend la réaction directe plus fréquente : $Q$ passe sous $K$, puis le système évolue jusqu'à $Q=K$.

**Feedback incorrect**
- Si A : Les réactions ne s'arrêtent pas ; leurs fréquences relatives changent.
- Si B : C'est une bonne réponse.
- Si C : Le nouvel équilibre est différent de l'état initial.
- Si D : À $T$ constante, $K$ ne varie pas : c'est $Q$ qui change.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-symbo-com-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle perturbation modifie la valeur de $K$ d'un équilibre ?

**Options**
- A. Une compression du mélange gazeux
- B. Une variation de température
- C. Le retrait d'un produit
- D. L'ajout d'un réactif

**Réponse correcte** : B

**Feedback correct**
Seule la température modifie $K$ ($\Delta_rG^\circ=-RT\ln K$). Pressions et concentrations ne modifient que $Q$.

**Feedback incorrect**
- Si A : La pression modifie les pressions partielles, donc $Q$, mais pas $K$.
- Si B : C'est une bonne réponse.
- Si C : Retirer un produit modifie $Q$ ; $K$ reste inchangée.
- Si D : L'ajout d'un réactif modifie $Q$, pas $K$.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-symbo-ana-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
misconception: principe-le-chatelier--application-aveugle
date_validation: 2026-11-09
statut: validated
---

**Question**
Le système $\ce{N2 + 3 H2 <=> 2 NH3}$ est à l'équilibre dans un récipient de volume constant. On ajoute de l'argon. Quelle analyse est correcte ?

**Options**
- A. $K$ augmente, car la pression totale augmente
- B. L'équilibre se déplace vers $\ce{NH3}$, car la pression totale augmente
- C. Rien ne change : les pressions partielles restent les mêmes, donc $Q=K$
- D. L'équilibre se déplace vers les réactifs, car l'argon diminue la proportion de gaz réactifs

**Réponse correcte** : C

**Feedback correct**
Les pressions partielles de $\ce{N2}$, $\ce{H2}$ et $\ce{NH3}$ sont inchangées : $Q$ reste égale à $K$, sans déplacement.

**Feedback incorrect**
- Si A : $K$ ne dépend que de la température.
- Si B : À volume constant, l'argon n'est pas un réactif et ne modifie pas les pressions partielles des constituants réactifs.
- Si C : C'est une bonne réponse.
- Si D : Les quantités de gaz réactifs et le volume ne changent pas : leurs pressions partielles non plus.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-symbo-eva-001
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: principe-le-chatelier--application-aveugle
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour $\ce{C(s) + CO2(g) <=> 2 CO(g)}$ à l'équilibre, un élève affirme : « j'ajoute du carbone, donc l'équilibre se déplace vers $\ce{CO}$ ». Quelle évaluation est correcte ?

**Options**
- A. Faux : l'activité du carbone solide vaut 1
- B. Faux : l'équilibre se déplace vers $\ce{CO2}$
- C. Vrai, mais seulement si on double la masse de carbone
- D. Vrai : ajouter un réactif déplace toujours l'équilibre vers les produits

**Réponse correcte** : A

**Feedback correct**
L'activité d'un solide pur vaut 1 : $Q=p_{\ce{CO}}^2/p_{\ce{CO2}}$ ne change pas, il n'y a pas de déplacement. Appliquer le principe sans réfléchir mène à l'erreur.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Aucun déplacement n'a lieu : ajouter un solide pur ne modifie pas $Q$.
- Si C : La masse de solide n'intervient pas dans $Q$, quelle que soit sa valeur.
- Si D : Cette règle ne s'applique pas à un solide pur : son activité ne varie pas avec sa quantité.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-principe-le-chatelier-symbo-eva-002
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: principe-le-chatelier--vitesse-sens-favorise-seul
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « comprimer $\ce{N2 + 3 H2 <=> 2 NH3}$ accélère la réaction directe et ralentit l'inverse, d'où le déplacement vers $\ce{NH3}$ ». Quelle évaluation est correcte ?

**Options**
- A. Vrai : le sens favorisé accélère, l'autre ralentit
- B. Faux : la compression accélère les deux réactions
- C. Faux : la compression ralentit les deux réactions
- D. Vrai : la réaction inverse s'arrête pendant la compression

**Réponse correcte** : B

**Feedback correct**
Après compression, les deux vitesses augmentent. La directe croît davantage, donc elle l'emporte jusqu'à ce que $Q=K$ de nouveau.

**Feedback incorrect**
- Si A : Aucune des deux réactions ne ralentit : les concentrations plus élevées accélèrent les deux.
- Si B : C'est une bonne réponse.
- Si C : Comprimer augmente les concentrations, donc les fréquences de collision et les vitesses.
- Si D : La réaction inverse ne s'arrête jamais ; elle est seulement moins favorisée.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-catalyseur-equilibre-macro-com-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: catalyseur-equilibre--catalyseur-deplace-equilibre
date_validation: 2026-11-09
statut: validated
---

**Question**
On laisse atteindre l'équilibre à la même température, avec et sans catalyseur. Que compare-t-on ?

**Options**
- A. La durée est la même, mais il y a plus de produit avec le catalyseur
- B. Avec le catalyseur, $K$ est plus grande
- C. Il y a plus de produit à l'équilibre avec le catalyseur
- D. Même composition finale, atteinte plus vite avec catalyseur

**Réponse correcte** : D

**Feedback correct**
Le catalyseur ne change que le temps nécessaire pour atteindre l'équilibre : il accélère, mais il ne mène pas plus loin.

**Feedback incorrect**
- Si A : C'est l'inverse : la durée change, la composition finale non.
- Si B : $K$ ne dépend que de la température.
- Si C : Le catalyseur ne modifie ni la composition à l'équilibre ni $K$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-macro-ana-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: ana
misconception: catalyseur-equilibre--catalyseur-deplace-equilibre
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans le procédé Haber, on utilise un catalyseur. Quelle analyse est correcte ?

**Options**
- A. Il rend la vitesse acceptable à une $T$ modérée, sans modifier $K$
- B. Il augmente $K$, donc le rendement à l'équilibre
- C. Il permet de supprimer toute contrainte sur la température et la pression
- D. Il déplace l'équilibre vers $\ce{NH3}$ en consommant $\ce{N2}$

**Réponse correcte** : A

**Feedback correct**
Sans catalyseur, la réaction serait trop lente à une température où $K$ reste favorable. Le catalyseur accélère l'atteinte de l'équilibre sans le déplacer.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le catalyseur ne modifie pas $K$ : le rendement à l'équilibre dépend de $T$ et de la pression.
- Si C : La température et la pression fixent encore la position de l'équilibre et le compromis industriel.
- Si D : Le catalyseur n'est pas un réactif et ne déplace pas l'équilibre.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-parti-com-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
misconception: catalyseur-equilibre--catalyseur-favorise-sens-direct
date_validation: 2026-11-09
statut: validated
---

**Question**
Comment un catalyseur accélère-t-il une réaction à l'échelle particulaire ?

**Options**
- A. Il modifie les énergies des réactifs et des produits
- B. Il abaisse la barrière d'activation du sens direct uniquement
- C. Il augmente l'énergie cinétique moyenne des particules
- D. Il offre un chemin à barrière plus basse dans les deux sens

**Réponse correcte** : D

**Feedback correct**
Le catalyseur ouvre un mécanisme alternatif dont aucune étape n'a une barrière aussi haute. Les énergies des réactifs et des produits restent les mêmes.

**Feedback incorrect**
- Si A : Les états initial et final ne changent pas : seul le chemin entre eux change.
- Si B : La barrière est abaissée dans les deux sens, du même montant.
- Si C : L'énergie cinétique moyenne dépend de la température, pas de la présence d'un catalyseur.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-symbo-com-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pourquoi un catalyseur ne modifie-t-il ni $\Delta_rG^\circ$ ni $K$ ?

**Options**
- A. Parce que le catalyseur figure dans $K$, mais au numérateur et au dénominateur
- B. Parce que le catalyseur est consommé définitivement pendant la réaction
- C. Parce que $K$ ne dépend que de la pression
- D. $\Delta_rG^\circ$ ne dépend que des états initial et final

**Réponse correcte** : D

**Feedback correct**
$\Delta_rG^\circ$ est une fonction d'état ; avec $\Delta_rG^\circ=-RT\ln K$, $K$ est inchangée.

**Feedback incorrect**
- Si A : Le catalyseur ne figure pas dans le bilan, donc pas dans l'expression de $K$.
- Si B : Le catalyseur est régénéré ; et ce n'est pas la raison pour laquelle $K$ est inchangée.
- Si C : $K$ ne dépend que de la température.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-symbo-ana-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
misconception: catalyseur-equilibre--catalyseur-favorise-sens-direct
date_validation: 2026-11-09
statut: validated
---

**Question**
Sans catalyseur : $E_a(\text{directe})=120$ kJ/mol, $E_a(\text{inverse})=180$ kJ/mol, $\Delta_rH^\circ=-60$ kJ/mol. Un catalyseur abaisse $E_a(\text{directe})$ de 40 kJ/mol. Quelles valeurs obtient-on ?

**Options**
- A. $E_a(\text{inverse})=100$ kJ/mol ; $\Delta_rH^\circ=-20$ kJ/mol
- B. $E_a(\text{inverse})=180$ kJ/mol ; $\Delta_rH^\circ=-100$ kJ/mol
- C. $E_a(\text{inverse})=140$ kJ/mol ; $\Delta_rH^\circ=-60$ kJ/mol
- D. $E_a(\text{inverse})=180$ kJ/mol ; $\Delta_rH^\circ=-60$ kJ/mol

**Réponse correcte** : C

**Feedback correct**
Les deux barrières baissent de 40 kJ/mol : $E_a(\text{inverse})=140$ kJ/mol. L'écart des barrières reste $-60$ kJ/mol, égal à $\Delta_rH^\circ$.

**Feedback incorrect**
- Si A : La baisse est de 40 kJ/mol pour les deux sens, et $\Delta_rH^\circ$ est inchangée.
- Si B : Le catalyseur abaisse aussi $E_a(\text{inverse})$ ; et $\Delta_rH^\circ$ ne change pas.
- Si C : C'est une bonne réponse.
- Si D : La barrière du sens inverse est abaissée du même montant que celle du sens direct.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-symbo-eva-001
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: catalyseur-equilibre--catalyseur-deplace-equilibre
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « avec un catalyseur, la synthèse de $\ce{SO3}$ donne un meilleur rendement à l'équilibre, car il déplace l'équilibre ». Quelle évaluation est correcte ?

**Options**
- A. Faux : la composition à l'équilibre est inchangée
- B. Vrai : un catalyseur augmente toujours la quantité de produit
- C. Vrai, mais seulement pour les réactions exothermiques
- D. Faux : le catalyseur diminue le rendement à l'équilibre

**Réponse correcte** : A

**Feedback correct**
Le catalyseur ne modifie ni $K$ ni la composition à l'équilibre ; il réduit la durée nécessaire pour l'atteindre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le catalyseur ne modifie pas la quantité de produit à l'équilibre.
- Si C : Le catalyseur ne déplace l'équilibre d'aucune réaction, exothermique ou non.
- Si D : Il ne le diminue pas non plus : la composition est la même avec ou sans catalyseur.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-symbo-eva-002
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: catalyseur-equilibre--catalyseur-favorise-sens-direct
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « un catalyseur accélère la réaction directe, donc on obtient plus de produits ». Quelle évaluation est correcte ?

**Options**
- A. Vrai : sinon l'équilibre ne pourrait pas se déplacer vers les produits
- B. Faux : il accélère autant la réaction inverse que la directe
- C. Faux : il ralentit la réaction inverse pour compenser
- D. Vrai, mais seulement si la réaction directe est exothermique

**Réponse correcte** : B

**Feedback correct**
Les deux barrières baissent du même montant : les deux vitesses sont multipliées par le même facteur, donc le rapport, et $K$, ne changent pas.

**Feedback incorrect**
- Si A : L'équilibre ne se déplace pas : les deux sens sont accélérés dans les mêmes proportions.
- Si B : C'est une bonne réponse.
- Si C : Le catalyseur ne ralentit aucun sens ; il abaisse les deux barrières d'activation.
- Si D : Le caractère exothermique ou endothermique n'intervient pas dans l'effet du catalyseur sur la position de l'équilibre.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-activite-chimique-symbo-ana-002
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{CaCO3(s) <=> CaO(s) + CO2(g)}$, on a $K = 0{,}10$ à la température de l'expérience (avec $p^\circ = 1$ atm). Dans une enceinte contenant $\ce{CaCO3}$ et $\ce{CaO}$ solides, on impose $p_{\ce{CO2}} = 0{,}25$ atm. Que se passe-t-il ?

**Options**
- A. La réaction évolue dans le sens inverse : $p_{\ce{CO2}}$ diminue vers $0{,}10$ atm
- B. La réaction évolue dans le sens direct : $p_{\ce{CO2}}$ augmente
- C. Le système est déjà à l'équilibre, puisque les deux solides sont présents
- D. La réaction évolue dans le sens inverse jusqu'à la disparition complète du $\ce{CO2}$

**Réponse correcte** : A

**Feedback correct**
Les solides ont une activité égale à $1$ : le quotient vaut $Q = p_{\ce{CO2}}/p^\circ = 0{,}25$, plus grand que $K = 0{,}10$. Le système évolue dans le sens inverse (consommation de $\ce{CO2}$) jusqu'à ce que $p_{\ce{CO2}}$ atteigne $0{,}10$ atm.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le sens direct est celui où $Q$ augmente ; ici $Q > K$, donc le sens inverse est favorisé.
- Si C : La présence des solides est nécessaire, mais pas suffisante : il faut aussi $Q = K$, ce qui n'est pas le cas.
- Si D : L'évolution s'arrête dès que $Q$ redevient égal à $K$, c'est-à-dire pour $p_{\ce{CO2}} = 0{,}10$ atm, pas à zéro.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-constante-kp-symbo-ana-002
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
À une température donnée, $K_p = 0{,}16$ pour $\ce{N2O4(g) <=> 2 NO2(g)}$. Quelles affirmations sont correctes ?

**Options**
- A. Pour $\ce{1/2 N2O4(g) <=> NO2(g)}$, la constante vaut $0{,}40$
- B. Pour $\ce{1/2 N2O4(g) <=> NO2(g)}$, la constante vaut $0{,}08$
- C. Pour $\ce{2 NO2(g) <=> N2O4(g)}$, la constante vaut $6{,}25$
- D. Pour $\ce{2 NO2(g) <=> N2O4(g)}$, la constante vaut $-0{,}16$

**Réponse correcte** : A,C

**Feedback correct**
Diviser les coefficients par $2$ élève la constante à la puissance $1/2$ : la racine carrée de $0{,}16$ donne $0{,}40$. Inverser l'équation prend l'inverse de la constante : $1/0{,}16$ donne $6{,}25$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Diviser les coefficients par $2$ ne divise pas la constante par $2$ ; on prend sa racine carrée.
- Si C : C'est une bonne réponse.
- Si D : Une constante d'équilibre est toujours positive ; inverser l'équation prend l'inverse de $K$.

**Référence manuel** : equilibre-chimique-1-manipulations

---

---
id: q-equilibre-dynamique-symbo-app-001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans un récipient fermé, $\ce{2 NO2 <=> N2O4}$ a atteint l'équilibre. La vitesse de formation de $\ce{N2O4}$ par la réaction directe vaut $3{,}0 \times 10^{-4}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$. Quelle est la vitesse de disparition de $\ce{N2O4}$ par la réaction inverse ?

**Options**
- A. $3{,}0 \times 10^{-4}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$
- B. $0\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$, puisque plus rien ne change
- C. $6{,}0 \times 10^{-4}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$, à cause du coefficient $2$ de $\ce{NO2}$
- D. $1{,}5 \times 10^{-4}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$, la moitié de la vitesse directe

**Réponse correcte** : A

**Feedback correct**
À l'équilibre, les vitesses des réactions directe et inverse sont égales. Chaque seconde, autant de $\ce{N2O4}$ disparaît qu'il s'en forme : les concentrations restent constantes.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les concentrations sont constantes, mais les deux réactions continuent : l'équilibre est dynamique.
- Si C : On compare ici les vitesses pour la même espèce, $\ce{N2O4}$ ; le coefficient de $\ce{NO2}$ n'intervient pas.
- Si D : Rien n'impose une vitesse inverse moitié de la directe ; l'égalité des deux est précisément ce qui définit l'équilibre.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-methode-variable-x-symbo-ana-002
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{PCl5 <=> PCl3 + Cl2}$, $K_c = 0{,}040$. On part de $[\ce{PCl5}] = 0{,}20$, $[\ce{PCl3}] = 0{,}10$ et $[\ce{Cl2}] = 0{,}10$ mol/L, et on pose $[\ce{PCl5}] = 0{,}20 - x$. Quelle affirmation est correcte ?

**Options**
- A. $Q = 0{,}050$ est supérieur à $K_c$ : le système évolue dans le sens inverse, donc $x < 0$
- B. $Q = 0{,}050$ est supérieur à $K_c$ : le système évolue dans le sens direct, donc $x > 0$
- C. $Q = 0{,}020$ est inférieur à $K_c$ : le système évolue dans le sens direct, donc $x > 0$
- D. $Q = K_c$ : le système est à l'équilibre, donc $x = 0$

**Réponse correcte** : A

**Feedback correct**
Le quotient initial vaut $0{,}10 \times 0{,}10 / 0{,}20 = 0{,}050$, supérieur à $K_c = 0{,}040$. Le système évolue dans le sens inverse : $\ce{PCl5}$ est formé et $x$, défini dans le sens direct, est négatif.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Pour $Q > K_c$, le système consomme des produits : c'est le sens inverse, pas le sens direct.
- Si C : Ce calcul de $Q$ est faux : le numérateur est le produit $0{,}10 \times 0{,}10$, le dénominateur $0{,}20$.
- Si D : $Q$ et $K_c$ sont différents : le système n'est pas à l'équilibre.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-activite-chimique-symbo-com-002
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi n'écrit-on pas $[\ce{H2O}]$ dans l'expression de $K_a$ de $\ce{CH3COOH + H2O <=> CH3COO- + H3O+}$, en solution diluée ?

**Options**
- A. Parce que l'eau, solvant en très grand excès, a une activité pratiquement égale à $1$
- B. Parce que l'eau ne participe pas à la réaction
- C. Parce que l'eau est un liquide, donc son activité vaut $0$
- D. Parce que l'eau figure dans les deux membres de l'équation et se simplifie

**Réponse correcte** : A

**Feedback correct**
En solution diluée, la quantité d'eau consommée est négligeable devant celle du solvant : son activité reste pratiquement égale à $1$ et n'apparaît pas dans $K_a$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'eau participe bien à la réaction : elle capte le proton de l'acide pour former $\ce{H3O+}$.
- Si C : Une activité nulle rendrait $K$ nul ; l'activité du solvant est proche de $1$.
- Si D : L'eau est un réactif d'un côté seulement, et $\ce{H3O+}$ est un produit différent ; rien ne se simplifie.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-activite-chimique-symbo-app-002
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'expression de $K$ pour $\ce{CaCO3(s) + 2 H+(aq) <=> Ca^2+(aq) + CO2(g) + H2O(l)}$ ? (les $c^\circ$ et $p^\circ$ sont omises)

**Options**
- A. $K = \dfrac{[\ce{Ca^2+}]\ p_{\ce{CO2}}}{[\ce{H+}]^2}$
- B. $K = \dfrac{[\ce{Ca^2+}]\,[\ce{CO2}]\,[\ce{H2O}]}{[\ce{CaCO3}]\,[\ce{H+}]^2}$
- C. $K = \dfrac{[\ce{Ca^2+}]}{[\ce{H+}]^2}$
- D. $K = \dfrac{[\ce{Ca^2+}]\ p_{\ce{CO2}}\,[\ce{H2O}]}{[\ce{H+}]^2}$

**Réponse correcte** : A

**Feedback correct**
Le solide $\ce{CaCO3}$ et l'eau liquide ont une activité égale à $1$ : ils disparaissent de $K$. Le gaz s'écrit par sa pression partielle, les ions par leur concentration, avec l'exposant $2$ pour $\ce{H+}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un solide et le solvant ne s'écrivent pas dans $K$, et un gaz s'exprime par sa pression partielle.
- Si C : Le dioxyde de carbone gazeux est un produit : sa pression partielle apparaît au numérateur.
- Si D : L'eau liquide a une activité égale à $1$ : elle n'apparaît pas dans $K$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-principe-le-chatelier-symbo-sou-501
concept: principe-le-chatelier
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment s'énonce le principe de Le Chatelier ?

**Options**
- A. Un système à l'équilibre soumis à une perturbation évolue dans le sens qui s'oppose à cette perturbation
- B. Un système à l'équilibre soumis à une perturbation évolue dans le sens qui l'amplifie
- C. Un système à l'équilibre revient toujours exactement à son état initial après une perturbation
- D. Un système à l'équilibre ne réagit pas aux perturbations extérieures

**Réponse correcte** : A

**Feedback correct**
Le système évolue de façon à atténuer la perturbation (ajout de réactif, changement de température ou de pression) et atteint un nouvel état d'équilibre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'évolution atténue la perturbation ; elle ne l'amplifie pas.
- Si C : Le nouvel équilibre a en général une composition différente de l'ancien.
- Si D : Un équilibre réagit aux perturbations : c'est l'objet même du principe.

**Référence manuel** : equilibre-chimique-1-le-chatelier

---

---
id: q-catalyseur-equilibre-symbo-sou-501
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est l'effet d'un catalyseur sur un système chimique à l'équilibre ?

**Options**
- A. Il accélère l'établissement de l'équilibre sans changer $K$ ni la composition à l'équilibre
- B. Il déplace l'équilibre vers les produits
- C. Il augmente la valeur de $K$
- D. Il ne modifie que la vitesse de la réaction directe

**Réponse correcte** : A

**Feedback correct**
Un catalyseur accélère de la même façon les deux sens de la réaction. La constante $K$ et la composition finale restent identiques.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le catalyseur ne favorise aucun sens : l'équilibre n'est pas déplacé.
- Si C : $K$ ne dépend que de la température.
- Si D : Il accélère les deux sens de la réaction, directe et inverse.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-catalyseur-equilibre-symbo-app-502
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{A <=> B}$ à température constante, $K_c = 4{,}0$. Sans catalyseur, on mesure à l'équilibre $[\ce{A}] = 0{,}20$ mol/L et $[\ce{B}] = 0{,}80$ mol/L. On refait l'expérience avec les mêmes quantités de départ et un catalyseur. Quelle composition obtient-on à l'équilibre ?

**Options**
- A. $[\ce{A}] = 0{,}20$ mol/L et $[\ce{B}] = 0{,}80$ mol/L, atteinte plus vite
- B. $[\ce{A}] = 0{,}10$ mol/L et $[\ce{B}] = 0{,}90$ mol/L
- C. $[\ce{A}] = 0{,}20$ mol/L et $[\ce{B}] = 1{,}6$ mol/L
- D. $[\ce{A}] = 0{,}40$ mol/L et $[\ce{B}] = 0{,}60$ mol/L

**Réponse correcte** : A

**Feedback correct**
Le catalyseur ne change ni $K_c$ ni la composition d'équilibre : on retrouve les mêmes concentrations, plus rapidement.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cela supposerait un $K_c$ plus grand ; or le catalyseur ne modifie pas $K_c$.
- Si C : Cela correspond à un $K_c$ doublé, ce qu'un catalyseur ne peut pas provoquer.
- Si D : Ce rapport donne un $K_c$ plus petit que $4{,}0$ ; un catalyseur ne peut pas le modifier.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-activite-chimique-symbo-sou-1001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle activité attribue-t-on à un solide pur et au solvant dans l'expression d'une constante d'équilibre ?

**Options**
- A. Une activité égale à $1$ : ils n'apparaissent pas dans l'expression de $K$
- B. Leur concentration en mol/L, comme n'importe quelle autre espèce
- C. Une activité égale à $0$ : ils annulent l'expression de $K$
- D. Une activité égale à leur masse volumique

**Réponse correcte** : A

**Feedback correct**
Un corps pur condensé ou le solvant en grand excès a une composition qui ne change pas : son activité vaut $1$ et il disparaît de l'expression de $K$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Seules les espèces dissoutes ont une activité qui dépend de leur concentration ; un solide pur ou le solvant ont une activité constante.
- Si C : Une activité nulle ferait disparaître $K$ : on leur attribue au contraire $1$, valeur neutre dans un produit.
- Si D : Les masses volumiques ne servent pas pour l'activité d'un corps pur : elle vaut $1$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-activite-chimique-symbo-app-1001
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'expression de la constante d'équilibre de la réaction $\ce{CaCO3(s) <=> CaO(s) + CO2(g)}$ ?

**Options**
- A. $K = p(\ce{CO2})/p^\circ$
- B. $K = \dfrac{[\ce{CaO}]\,[\ce{CO2}]}{[\ce{CaCO3}]}$
- C. $K = 1/p(\ce{CO2})$
- D. $K = 1$ à toute température

**Réponse correcte** : A

**Feedback correct**
Seul le gaz $\ce{CO2}$ a une activité qui varie : $K = p(\ce{CO2})/p^\circ$, tandis que les deux solides valent $1$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les solides ont une activité égale à $1$ : ils ne figurent pas dans l'expression de $K$.
- Si C : La constante est au numérateur le produit des gaz formés : l'inverse correspondrait à la réaction opposée.
- Si D : $K$ est constante à une température donnée mais n'est pas égale à $1$ : elle vaut $p(\ce{CO2})/p^\circ$ à l'équilibre.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-constante-kc-symbo-app-1001
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $\ce{N2 + 3 H2 <=> 2 NH3}$, la constante $K_c$ vaut $36$ à une température donnée. Que vaut $K_c'$ pour l'écriture $\ce{1/2 N2 + 3/2 H2 <=> NH3}$, à la même température ?

**Options**
- A. $6$
- B. $18$
- C. $36$
- D. $1\,296$

**Réponse correcte** : A

**Feedback correct**
Quand tous les coefficients sont multipliés par un facteur $n$, la constante est élevée à la puissance $n$ : ici $n = 1/2$, donc $K_c' = \sqrt{36} = 6$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Diviser les coefficients par $2$ élève la constante à la puissance $1/2$, pas la divise par $2$.
- Si C : La constante change avec l'écriture de l'équation : ici elle est élevée à la puissance $1/2$.
- Si D : Ce résultat est le carré de $K_c$ : il correspondrait à une équation dont les coefficients sont doublés, pas divisés par $2$.

**Référence manuel** : equilibre-chimique-1-manipulations

---

---
id: q-constante-kc-symbo-eva-1001
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « La constante $K_c$ d'un équilibre dépend des concentrations initiales choisies. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : $K_c$ ne dépend que de la température, quelles que soient les concentrations initiales
- B. Elle est correcte : si on double les concentrations initiales, $K_c$ double
- C. Elle est correcte : $K_c$ dépend de la quantité de catalyseur présente
- D. Elle est fausse : $K_c$ dépend du volume du récipient

**Réponse correcte** : A

**Feedback correct**
La constante d'équilibre ne dépend que de la température : les concentrations initiales fixent seulement le chemin vers un même équilibre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les concentrations à l'équilibre s'ajustent de sorte que $K_c$ reste la même à température fixée.
- Si C : Un catalyseur accélère l'approche de l'équilibre mais ne modifie pas $K_c$.
- Si D : Le volume modifie les concentrations mais pas la valeur de $K_c$ à température fixée.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-constante-kp-symbo-sou-1001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans quel cas a-t-on $K_p = K_c$ pour une réaction en phase gazeuse ?

**Options**
- A. Quand la quantité de matière gazeuse ne change pas au cours de la réaction, comme pour $\ce{H2 + I2 <=> 2 HI}$
- B. Quand la réaction est exothermique
- C. Quand la température vaut $0$ °C
- D. Toujours, car les deux constantes décrivent le même équilibre

**Réponse correcte** : A

**Feedback correct**
Comme $K_p = K_c\,(RT)^{\Delta n}$, les deux constantes sont égales quand $\Delta n = 0$, c'est-à-dire sans variation de quantité de gaz.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le signe de l'enthalpie de réaction n'intervient pas dans le lien entre $K_p$ et $K_c$.
- Si C : Le lien dépend de la variation de quantité de gaz, pas d'une température particulière.
- Si D : $K_p$ et $K_c$ diffèrent dès que le nombre de moles de gaz change : $K_p = K_c\,(RT)^{\Delta n}$.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-constante-kp-symbo-app-1001
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle relation lie $K_p$ et $K_c$ pour la réaction $\ce{2 SO2(g) + O2(g) <=> 2 SO3(g)}$ ?

**Options**
- A. $K_p = K_c\,(RT)^{-1}$
- B. $K_p = K_c\,(RT)$
- C. $K_p = K_c$
- D. $K_p = K_c\,(RT)^{-3}$

**Réponse correcte** : A

**Feedback correct**
La quantité de gaz passe de $3$ à $2$ moles : $\Delta n = -1$, donc $K_p = K_c\,(RT)^{-1}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'exposant vaut $\Delta n$, la variation de quantité de gaz : elle est ici négative, pas positive.
- Si C : Les deux constantes sont égales seulement si la quantité de gaz ne change pas, ce qui n'est pas le cas ici.
- Si D : L'exposant est $2 - (2 + 1) = -1$ : le calcul ne doit pas compter le nombre total de moles de réactifs seul.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-equilibre-dynamique-symbo-sou-1001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Que se passe-t-il au niveau particulaire lorsqu'un système a atteint son équilibre chimique ?

**Options**
- A. Les réactions directe et inverse se poursuivent, avec la même vitesse
- B. Plus aucune réaction n'a lieu : le système est figé
- C. Seule la réaction inverse se poursuit, jusqu'à épuisement des produits
- D. Les concentrations de tous les constituants deviennent égales

**Réponse correcte** : A

**Feedback correct**
À l'équilibre, la vitesse de la réaction directe égale celle de la réaction inverse : les concentrations ne varient plus, mais les molécules continuent de réagir.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'équilibre est dynamique : les transformations continuent dans les deux sens, sans effet global visible.
- Si C : L'équilibre n'est pas un épuisement des produits : les deux réactions ont lieu simultanément.
- Si D : À l'équilibre, les concentrations sont constantes dans le temps mais pas forcément égales entre elles.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-equilibre-dynamique-symbo-eva-1001
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Quand un équilibre est atteint, les concentrations des réactifs et des produits sont égales. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : elles sont constantes, mais leurs valeurs dépendent de $K$ et de l'état initial
- B. Elle est correcte : c'est la définition de l'équilibre chimique
- C. Elle est correcte pour les réactions réversibles, fausse pour les autres
- D. Elle est fausse : à l'équilibre, tous les réactifs ont disparu

**Réponse correcte** : A

**Feedback correct**
Un équilibre est atteint quand les concentrations cessent de varier ; leurs valeurs sont fixées par $K$, qui peut favoriser les produits comme les réactifs.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'équilibre est défini par des concentrations constantes dans le temps, pas par des concentrations égales.
- Si C : Toute réaction réversible atteint un équilibre, avec des concentrations constantes mais pas égales en général.
- Si D : Dans un équilibre, réactifs et produits coexistent : la réaction n'est pas totale.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-methode-variable-x-symbo-sou-1001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la réaction $\ce{A + B <=> 2 C}$ avec des concentrations initiales $a$ en $\ce{A}$, $b$ en $\ce{B}$ et $0$ en $\ce{C}$, quelles sont les concentrations à l'équilibre en fonction de l'avancement volumique $x$ ?

**Options**
- A. $[\ce{A}] = a - x$ ; $[\ce{B}] = b - x$ ; $[\ce{C}] = 2x$
- B. $[\ce{A}] = a - x$ ; $[\ce{B}] = b - x$ ; $[\ce{C}] = x$
- C. $[\ce{A}] = a + x$ ; $[\ce{B}] = b + x$ ; $[\ce{C}] = 2x$
- D. $[\ce{A}] = a - 2x$ ; $[\ce{B}] = b - 2x$ ; $[\ce{C}] = 2x$

**Réponse correcte** : A

**Feedback correct**
Chaque concentration varie de son coefficient stœchiométrique multiplié par $x$ : $-x$ pour $\ce{A}$ et $\ce{B}$, $+2x$ pour $\ce{C}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le coefficient stœchiométrique $2$ de $\ce{C}$ impose $[\ce{C}] = 2x$ : quand $x$ mole de $\ce{A}$ réagit, il se forme $2x$ de $\ce{C}$.
- Si C : Les réactifs sont consommés : leurs concentrations diminuent de $x$ au lieu d'augmenter.
- Si D : Les coefficients de $\ce{A}$ et $\ce{B}$ valent $1$ : leurs concentrations diminuent de $x$, pas de $2x$.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-methode-variable-x-symbo-app-1001
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{A + B <=> C + D}$ avec $K_c = 4$ et des concentrations initiales de $1{,}0$ mol/L en $\ce{A}$ et en $\ce{B}$ (rien en $\ce{C}$ ni $\ce{D}$), quelle est la concentration de $\ce{C}$ à l'équilibre ?

**Options**
- A. $0{,}67$ mol/L
- B. $0{,}50$ mol/L
- C. $0{,}80$ mol/L
- D. $0{,}33$ mol/L

**Réponse correcte** : A

**Feedback correct**
$K_c = \dfrac{x^2}{(1-x)^2} = 4$ donne $\dfrac{x}{1-x} = 2$, donc $x = \dfrac{2}{3} \approx 0{,}67$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur correspondrait à $K_c = 1$ : avec $K_c = 4$, l'équilibre est davantage déplacé vers les produits.
- Si C : Cette valeur donnerait $K_c = 16$ : la condition $\dfrac{x}{1-x} = 2$ conduit à une valeur plus petite.
- Si D : Cette valeur donnerait $K_c = 0{,}25$ : elle favorise les réactifs, à l'inverse de ce que $K_c = 4$ indique.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-quotient-reactionnel-symbo-app-1601
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{N2 + 3H2 <=> 2NH3}$, $K_c = 36$. Un mélange contient $[\ce{N2}] = 1{,}0$, $[\ce{H2}] = 1{,}0$ et $[\ce{NH3}] = 2{,}0$ mol/L. Dans quel sens évolue-t-il ?

**Options**
- A. Dans le sens direct, car $Q = 4{,}0$ est inférieur à $K_c$
- B. Dans le sens inverse, car $Q$ est inférieur à $K_c$
- C. Il est à l'équilibre, car les concentrations sont simples
- D. Dans le sens direct, car $Q = 36$ est égal à $K_c$

**Réponse correcte** : A

**Feedback correct**
$Q$ vaut $2{,}0^2$ divisé par $1{,}0 \times 1{,}0^3$, soit $4{,}0$ : inférieur à $K_c$, le mélange forme du produit.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Quand $Q$ est inférieur à $K$, le système forme des produits : il évolue dans le sens direct.
- Si C : L'équilibre exige $Q$ égal à $K_c$, soit $36$, ce qui n'est pas le cas ici.
- Si D : $Q$ vaut $4{,}0$ pour ce mélange ; $36$ est la valeur de $K_c$.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-quotient-reactionnel-symbo-com-1601
concept: quotient-reactionnel
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est la valeur du quotient réactionnel $Q$ à l'instant où l'on mélange uniquement des réactifs, sans aucun produit, et que peut-on en déduire ?

**Options**
- A. $Q$ vaut $0$, donc inférieur à $K$ : le système évolue dans le sens direct
- B. $Q$ vaut $1$, donc le système est à l'équilibre
- C. $Q$ est infini, donc le système évolue dans le sens inverse
- D. $Q$ vaut $0$, donc le système ne peut pas évoluer

**Réponse correcte** : A

**Feedback correct**
Le numérateur de $Q$ contient les concentrations des produits, nulles au départ : $Q = 0 < K$, la réaction progresse vers les produits.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $Q$ vaut $1$ seulement par hasard ; sans produits, le numérateur est nul.
- Si C : Le numérateur contient les concentrations des produits, ici nulles : $Q$ est nul et non infini.
- Si D : Un $Q$ inférieur à $K$ indique au contraire que la réaction doit avancer dans le sens direct.

**Référence manuel** : equilibre-chimique-1-quotient

---

---
id: q-activite-chimique-symbo-sou-1601
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'activité d'un soluté dilué en solution aqueuse, de concentration $c$ ?

**Options**
- A. $c / c^\circ$, avec $c^\circ = 1$ mol/L
- B. $1$, comme pour tout soluté
- C. $0$, car le soluté est dilué
- D. $c$ en mol/L, avec son unité

**Réponse correcte** : A

**Feedback correct**
L'activité d'un soluté dilué est sa concentration rapportée à $c^\circ = 1$ mol/L : une grandeur sans unité.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'activité vaut $1$ pour un solide pur ou un solvant, pas pour un soluté dilué.
- Si C : L'activité d'un soluté dilué est proportionnelle à sa concentration, et n'est pas nulle.
- Si D : L'activité est sans unité : on divise $c$ par la concentration de référence $c^\circ$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-catalyseur-equilibre-symbo-com-1601
concept: catalyseur-equilibre
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Si un catalyseur ne modifie pas la constante d'équilibre, pourquoi l'utilise-t-on dans un procédé industriel ?

**Options**
- A. Parce qu'il permet d'atteindre l'équilibre beaucoup plus vite
- B. Parce qu'il augmente le rendement à l'équilibre
- C. Parce qu'il déplace l'équilibre vers les produits
- D. Parce qu'il est consommé par la réaction et devient un produit

**Réponse correcte** : A

**Feedback correct**
Le catalyseur accélère les deux sens de la réaction : la composition d'équilibre est inchangée, mais elle est atteinte plus vite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le rendement à l'équilibre est fixé par $K$, que le catalyseur ne change pas.
- Si C : L'équilibre n'est pas déplacé : les deux sens sont accélérés dans les mêmes proportions.
- Si D : Un catalyseur est régénéré : il n'apparaît ni dans les réactifs ni dans les produits.

**Référence manuel** : equilibre-chimique-1-catalyseurs

---

---
id: q-constante-kc-symbo-app-1601
concept: constante-kc
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À l'équilibre $\ce{2NO2 <=> N2O4}$, on mesure $[\ce{NO2}] = 0{,}050$ mol/L et $[\ce{N2O4}] = 0{,}020$ mol/L. Que vaut $K_c$ ?

**Options**
- A. $8{,}0$
- B. $0{,}40$
- C. $0{,}12$
- D. $5{,}0 \times 10^{-5}$

**Réponse correcte** : A

**Feedback correct**
$K_c$ vaut $[\ce{N2O4}]$ divisé par $[\ce{NO2}]^2$, soit $0{,}020$ divisé par $0{,}0025$, donc $8{,}0$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat divise $[\ce{N2O4}]$ par $[\ce{NO2}]$ sans élever au carré, alors que le coefficient du dioxyde d'azote est $2$.
- Si C : Ce résultat inverse le quotient : $K_c$ a le produit au numérateur.
- Si D : Ce résultat multiplie les concentrations au lieu de diviser par le carré de $[\ce{NO2}]$.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-constante-kp-symbo-app-1601
concept: constante-kp
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À $425\ ^\circ\text{C}$, $K_c = 54$ pour $\ce{H2(g) + I2(g) <=> 2HI(g)}$. Que vaut $K_p$ à cette température ?

**Options**
- A. $54$
- B. Environ $3 \times 10^{3}$
- C. Environ $0{,}9$
- D. Environ $7{,}3$

**Réponse correcte** : A

**Feedback correct**
La quantité de gaz ne varie pas ($2 \to 2$) : l'exposant de $RT$ est nul et $K_p$ vaut $K_c$, soit $54$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat multiplie par $RT$ ; or la variation de quantité de gaz est nulle ici.
- Si C : Ce résultat divise par $RT$ ; la variation de quantité de gaz est nulle, donc le facteur vaut $1$.
- Si D : Ce résultat extrait la racine carrée de $K_c$, ce que la relation entre $K_p$ et $K_c$ ne demande pas.

**Référence manuel** : equilibre-chimique-1-kp-kc

---

---
id: q-equilibre-dynamique-symbo-com-1601
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment peut-on montrer expérimentalement qu'un équilibre chimique est dynamique ?

**Options**
- A. En ajoutant une espèce marquée par un isotope : on la retrouve ensuite dans les autres espèces du système
- B. En constatant que les concentrations ne varient plus
- C. En chauffant le système jusqu'à ce que la réaction s'arrête
- D. En mesurant la masse totale du système avant et après

**Réponse correcte** : A

**Feedback correct**
Si un isotope ajouté se retrouve dans les autres espèces alors que les concentrations restent constantes, les deux réactions se poursuivent.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette constatation est vraie aussi pour une réaction arrêtée : elle ne prouve pas que les deux sens continuent.
- Si C : Un chauffage modifie l'équilibre ; il ne prouve pas son caractère dynamique.
- Si D : La masse se conserve dans tous les cas : elle ne révèle pas le caractère dynamique.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---

---
id: q-loi-action-masse-symbo-app-1601
concept: loi-action-masse
sous-partie: 11B
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À $425\ ^\circ\text{C}$, $K = 54$ pour $\ce{H2 + I2 <=> 2HI}$. Quelle est la constante de $\ce{2H2 + 2I2 <=> 4HI}$ à la même température ?

**Options**
- A. Environ $2{,}9 \times 10^{3}$
- B. $108$
- C. $216$
- D. $7{,}3$

**Réponse correcte** : A

**Feedback correct**
Multiplier tous les coefficients par $2$ élève la constante au carré : $54^2$ vaut environ $2{,}9 \times 10^{3}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat multiplie $K$ par $2$ ; multiplier les coefficients par $2$ élève $K$ au carré.
- Si C : Ce résultat multiplie $K$ par $4$ ; il faut élever $K$ au carré.
- Si D : Ce résultat prend la racine carrée de $K$, qui correspond à la division des coefficients par $2$.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---

---
id: q-methode-variable-x-symbo-app-1601
concept: methode-variable-x
sous-partie: 11C
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour $\ce{A <=> B}$ avec $K_c = 4{,}0$, on part de $[\ce{A}]_0 = 1{,}0$ mol/L et $[\ce{B}]_0 = 0$. Quelle est $[\ce{B}]$ à l'équilibre ?

**Options**
- A. $0{,}80$ mol/L
- B. $0{,}20$ mol/L
- C. $0{,}50$ mol/L
- D. $4{,}0$ mol/L

**Réponse correcte** : A

**Feedback correct**
On écrit $x/(1{,}0 - x) = 4{,}0$, d'où $x = 0{,}80$ mol/L : c'est $[\ce{B}]$ à l'équilibre.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est $[\ce{A}]$ à l'équilibre, et non $[\ce{B}]$.
- Si C : Cette valeur suppose un partage égal entre $\ce{A}$ et $\ce{B}$, ce qui correspondrait à $K_c$ égale à $1$.
- Si D : Cette valeur recopie $K_c$ ; elle dépasserait même la quantité initiale d'$\ce{A}$.

**Référence manuel** : equilibre-chimique-1-variable-x

---

---
id: q-activite-chimique-symbo-eva-002
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: eva
misconception: activite-chimique--solide-dans-k
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
Un élève étudie $\ce{C(s) + CO2(g) <=> 2 CO(g)}$ et écrit $K=\dfrac{(p_{\ce{CO}}/p^\circ)^2}{p_{\ce{CO2}}/p^\circ}$. Il ajoute : « $K$ s'exprime en atm, et si j'ajoute du carbone solide, $K$ augmente. » Lesquelles de ces évaluations sont correctes ?

**Options**
- A. L'expression de $K$ est correcte : le carbone solide pur en est absent car son activité vaut 1
- B. $K$ s'exprime en atm, puisque des pressions partielles y figurent
- C. Ajouter du carbone solide fait augmenter $K$, car il y a davantage de réactif
- D. $K$ est sans unité, car chaque pression partielle y est divisée par $p^\circ$

**Réponse correcte** : A, D

**Feedback correct**
Le solide pur (activité 1) n'apparaît pas dans $K$, et chaque activité gazeuse $p_i/p^\circ$ est sans unité, donc $K$ aussi.

**Feedback incorrect**
- Si A : C'est une des réponses correctes : l'activité du carbone solide pur vaut 1, il ne figure donc pas dans $K$. Il manque l'autre bonne réponse, sur l'unité de $K$.
- Si B : Les pressions sont divisées par $p^\circ$ : les activités, et donc $K$, sont sans unité. Écrire $K$ en atm confond $p_i$ et $p_i/p^\circ$.
- Si C : La quantité de solide n'intervient pas dans $K$, qui ne dépend que de la température ; ajouter du carbone ne le modifie pas.
- Si D : C'est une des réponses correctes : les rapports $p_i/p^\circ$ sont sans unité. Il manque l'autre bonne réponse, sur l'absence du solide dans $K$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse
---
id: q-activite-chimique-macro-com-002
concept: activite-chimique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: activite-chimique--solide-dans-k
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
Une enceinte fermée, maintenue à température constante, contient de l'eau liquide en équilibre avec sa vapeur : $\ce{H2O(l) <=> H2O(g)}$. On injecte de l'eau liquide supplémentaire, sans que le liquide occupe tout le volume. Après retour à l'équilibre, la pression de vapeur mesurée est inchangée. Pourquoi ?

**Options**
- A. L'eau liquide pure a une activité de 1 : $K=p_{\ce{H2O}}/p^\circ$ ne dépend pas de sa quantité, et la température n'a pas varié
- B. Le système s'oppose à l'ajout en consommant l'excès de liquide, ce qui annule exactement la perturbation
- C. La pression d'un gaz ne dépend jamais de la quantité de liquide ni de la température
- D. L'évaporation et la condensation s'arrêtent dès que l'on ajoute du liquide

**Réponse correcte** : A

**Feedback correct**
Le liquide pur a une activité de 1 : sa quantité n'intervient pas dans $K$, qui ne dépend que de la température, donc $p_{\ce{H2O}}$ à l'équilibre reste la même.

**Feedback incorrect**
- Si A : C'est la bonne réponse : activité du liquide pur égale à 1 et température inchangée.
- Si B : C'est une mauvaise application de Le Châtelier : la quantité de liquide n'entre pas dans $K$, il n'y a donc aucune perturbation à compenser.
- Si C : La pression de vapeur dépend de la température, puisque $K$ en dépend ; c'est seulement la quantité de liquide qui n'a pas d'effet.
- Si D : L'équilibre est dynamique : évaporation et condensation se poursuivent à la même vitesse, sans s'arrêter.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---
id: q-constante-kc-symbo-ana-002
concept: constante-kc
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: symbo
type: ana
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-12-23
statut: to_fix
origine: auto
---

**Question**
Pour $\ce{CO(g) + H2O(g) <=> CO2(g) + H2(g)}$, trois mesures de concentrations (en mol/L) sont effectuées dans des enceintes maintenues à la même température : (1) $[\ce{CO}]=0{,}12$, $[\ce{H2O}]=0{,}25$, $[\ce{CO2}]=0{,}60$, $[\ce{H2}]=0{,}30$ ; (2) $[\ce{CO}]=0{,}15$, $[\ce{H2O}]=0{,}40$, $[\ce{CO2}]=0{,}90$, $[\ce{H2}]=0{,}40$ ; (3) $[\ce{CO}]=0{,}35$, $[\ce{H2O}]=0{,}45$, $[\ce{CO2}]=0{,}18$, $[\ce{H2}]=0{,}25$. Les mesures (1) et (2) sont faites à l'équilibre. Lesquelles des conclusions suivantes sont correctes ?

**Options**
- A. Les mesures (1) et (2) donnent la même valeur $K_c=6{,}0$, malgré des compositions différentes
- B. La mesure (3) donne $\dfrac{[\ce{CO2}][\ce{H2}]}{[\ce{CO}][\ce{H2O}]}\approx0{,}29$, différent de $K_c$ : l'enceinte (3) n'est pas à l'équilibre à cette température
- C. $K_c$ est plus grande pour (2) que pour (1), car (2) contient plus de $\ce{CO2}$ et de $\ce{H2}$
- D. À cette température, $K_c$ vaut environ $4{,}1$, moyenne des trois rapports calculés

**Réponse correcte** : A, B

**Feedback correct**
(1) : $0{,}60\times0{,}30/(0{,}12\times0{,}25)=6{,}0$ ; (2) : $0{,}90\times0{,}40/(0{,}15\times0{,}40)$ n'est pas le bon calcul : $0{,}90\times0{,}40/(0{,}15\times0{,}40)$ doit se lire avec $[\ce{H2O}]=0{,}40$ au dénominateur, soit $0{,}36/0{,}060=6{,}0$. Pour (3), le rapport vaut $0{,}045/0{,}1575\approx0{,}29\neq K_c$ : ce n'est pas un état d'équilibre à cette température.

**Feedback incorrect**
- Si A : C'est une des réponses correctes : $K_c=6{,}0$ dans (1) et (2). Mais elle est incomplète : il faut aussi comparer la mesure (3) à cette valeur, qui ne la vérifie pas.
- Si B : C'est une des réponses correctes : le rapport de (3) vaut $\approx0{,}29$, donc (3) n'est pas à l'équilibre. Mais il faut aussi vérifier que (1) et (2) donnent bien la même valeur $6{,}0$, ce qui fonde la comparaison.
- Si C : Les compositions diffèrent, mais le rapport des concentrations est le même pour (1) et (2), soit $6{,}0$ : $K_c$ ne dépend pas des concentrations.
- Si D : Une moyenne de rapports n'a pas de sens : à une température donnée $K_c$ est unique (ici $6{,}0$), et un rapport différent signale un système qui n'est pas à l'équilibre.

**Référence manuel** : equilibre-chimique-1-un-seul-k

---
id: q-equilibre-dynamique-parti-ana-002
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: ana
misconception: equilibre-dynamique--vitesse-directe-croit
date_validation: 2026-12-23
statut: validated
origine: auto
---

**Question**
Dans un récipient fermé à température constante, on introduit du dihydrogène et du diiode gazeux. L'équilibre $\ce{H2 + I2 <=> 2 HI}$ s'établit. On relève les vitesses des deux réactions (en $10^{-3}\ \mathrm{mol \cdot L^{-1} \cdot s^{-1}}$) :

| $t$ (s) | 0 | 20 | 40 | 60 | 80 |
|---|---|---|---|---|---|
| $v_\text{directe}$ (formation de $\ce{HI}$) | 9,0 | 5,6 | 4,1 | 3,8 | 3,8 |
| $v_\text{inverse}$ (disparition de $\ce{HI}$) | 0 | 1,8 | 3,3 | 3,8 | 3,8 |

Lesquelles de ces lectures du tableau sont correctes ?

**Options**
- A. Entre 0 et 60 s, $v_\text{directe}$ diminue et $v_\text{inverse}$ augmente : les réactifs se consomment et $\ce{HI}$ apparaît
- B. À partir de 60 s, les deux vitesses sont égales et non nulles : les deux réactions se poursuivent et se compensent
- C. $v_\text{directe}$ est maximale à l'équilibre, car la réaction directe s'accélère jusqu'à l'atteindre
- D. À partir de 60 s, $[\ce{H2}]=[\ce{HI}]$, puisque les deux vitesses sont égales

**Réponse correcte** : A, B

**Feedback correct**
La vitesse directe décroît avec la consommation de $\ce{H2}$ et $\ce{I2}$ tandis que la vitesse inverse croît avec $[\ce{HI}]$ (lecture de la tendance), et dès qu'elles sont égales et non nulles l'équilibre est dynamique (lecture du palier).

**Feedback incorrect**
- Si A : C'est une bonne lecture de la tendance, mais elle est incomplète : le palier à partir de 60 s montre en plus que les vitesses restent égales et non nulles, donc que les réactions continuent.
- Si B : C'est une bonne lecture du palier, mais elle est incomplète : il faut aussi lire l'évolution avant 60 s, où $v_\text{directe}$ diminue et $v_\text{inverse}$ augmente.
- Si C : Faux : $v_\text{directe}$ vaut 9,0 au départ, sa valeur la plus élevée, puis diminue car les réactifs se consomment. Elle est minimale, et non maximale, à l'équilibre.
- Si D : L'égalité des vitesses ne dit rien sur l'égalité des concentrations ; ce sont deux grandeurs distinctes, et rien dans le tableau ne permet de comparer $[\ce{H2}]$ et $[\ce{HI}]$.

**Référence manuel** : equilibre-chimique-1-loi-action-masse
---
id: q-equilibre-dynamique-macro-com-002
concept: equilibre-dynamique
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: equilibre-dynamique--equilibre-statique
date_validation: 2026-12-23
statut: to_fix
origine: auto
---

**Question**
On mélange une solution incolore d'ions fer(III) $\ce{Fe^{3+}}$ et une solution d'ions thiocyanate $\ce{SCN^-}$ dans un tube fermé, à température constante. Il se forme l'ion complexe rouge $\ce{[Fe(SCN)]^{2+}}$ selon l'équilibre $\ce{Fe^{3+} + SCN^- <=> [Fe(SCN)]^{2+}}$. Après quelques minutes, l'absorbance de la solution, mesurée au spectrophotomètre, ne varie plus. Lesquelles de ces interprétations sont correctes ?

**Options**
- A. La concentration en complexe rouge est devenue constante, ce qui ne signifie pas qu'elle soit égale à celle de $\ce{Fe^{3+}}$
- B. Cette stabilité est compatible avec des réactions directe et inverse qui se poursuivent à des vitesses égales
- C. Une absorbance constante prouve que le complexe cesse de se former : la réaction directe s'est arrêtée
- D. L'absorbance est constante parce que les concentrations en $\ce{Fe^{3+}}$ et en complexe sont devenues égales

**Réponse correcte** : A, B

**Feedback correct**
L'absorbance mesure la concentration en complexe, qui est stable à l'équilibre sans être égale à celle des réactifs, et cette stabilité macroscopique résulte de l'égalité des vitesses des réactions directe et inverse, non de leur arrêt.

**Feedback incorrect**
- Si A : C'est exact sur ce que mesure l'absorbance, mais incomplet : il faut aussi expliquer l'origine de cette stabilité, à savoir des réactions qui se poursuivent à vitesses égales.
- Si B : C'est exact sur l'origine de la stabilité, mais incomplet : il faut aussi préciser ce que la mesure indique, une concentration en complexe constante, sans égalité avec celle de $\ce{Fe^{3+}}$.
- Si C : Une grandeur constante ne prouve pas que les réactions se sont arrêtées : le complexe continue de se former et de se dissocier à la même vitesse, l'équilibre étant dynamique et non statique.
- Si D : Confusion entre égalité des vitesses et égalité des concentrations : à l'équilibre, les concentrations sont constantes, mais pas nécessairement égales.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---
id: q-loi-action-masse-macro-com-002
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
date_validation: 2026-12-23
statut: validated
origine: auto
---

**Question**
À 25 °C, on étudie l'équilibre $\ce{butane(g) <=> isobutane(g)}$ dans des enceintes fermées de même volume. Lesquelles des observations suivantes sont cohérentes avec l'existence d'une constante d'équilibre $K$ à cette température ?

**Options**
- A. Quelle que soit la composition initiale, le rapport des concentrations $[\ce{isobutane}]/[\ce{butane}]$ mesuré à l'équilibre est toujours le même.
- B. En partant de butane pur ou d'isobutane pur, avec la même quantité de matière totale, on aboutit à la même composition du mélange à l'équilibre.
- C. Si l'on double la quantité initiale de butane, le rapport $[\ce{isobutane}]/[\ce{butane}]$ à l'équilibre est lui aussi doublé.
- D. Un mélange initial plus riche en isobutane conduit à un rapport $[\ce{isobutane}]/[\ce{butane}]$ plus élevé à l'équilibre.

**Réponse correcte** : A, B

**Feedback correct**
À température donnée, $K$ fixe la position de l'équilibre : le rapport des activités est unique (A), et le mélange final ne dépend pas du côté d'où l'on part (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes, mais incomplète : le rapport imposé par $K$ implique aussi que la composition finale est la même en partant de butane pur ou d'isobutane pur (B).
- Si B : C'est une des réponses correctes, mais incomplète : cette identité de composition vient du fait que le rapport à l'équilibre est fixé par $K$ seule, quelle que soit la composition initiale (A).
- Si C : Le rapport à l'équilibre est fixé par $K$ à température donnée ; il ne dépend pas de la quantité initiale. Seules les quantités absolues changent.
- Si D : La composition initiale n'influence pas la valeur du rapport à l'équilibre : tous les chemins mènent à la même position, imposée par $K$.

**Référence manuel** : equilibre-chimique-1-un-seul-k
---
id: q-loi-action-masse-parti-com-002
concept: loi-action-masse
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: parti
type: com
misconception: loi-action-masse--constituants-independants
date_validation: 2026-12-23
statut: to_fix
origine: auto
---

**Question**
Dans un récipient fermé de volume fixé, à température constante, des molécules de $\ce{PCl5}$ se dissocient selon $\ce{PCl5(g) <=> PCl3(g) + Cl2(g)}$. Lesquelles des affirmations suivantes, à l'échelle des molécules, expliquent pourquoi l'expression de $K_c$ fait intervenir les trois constituants ensemble ?

**Options**
- A. Chaque molécule de $\ce{PCl5}$ qui se dissocie fait apparaître une molécule de $\ce{PCl3}$ et une molécule de $\ce{Cl2}$ : les nombres de molécules des trois espèces varient de façon liée.
- B. À l'équilibre, les nombres de molécules de $\ce{PCl5}$, $\ce{PCl3}$ et $\ce{Cl2}$ ne sont pas indépendants : une seule relation, fixée par $K_c$, les relie.
- C. À l'équilibre, le nombre de molécules de chaque espèce dépend uniquement de son propre nombre initial.
- D. À l'équilibre, le nombre de molécules de $\ce{PCl5}$ est égal au nombre de molécules de $\ce{PCl3}$ et de $\ce{Cl2}$.

**Réponse correcte** : A, B

**Feedback correct**
Les nombres de molécules varient de façon liée par la stœchiométrie (A), et à l'équilibre ils sont reliés par la relation unique que traduit $K_c$ (B) : on ne peut pas raisonner sur un constituant isolé.

**Feedback incorrect**
- Si A : C'est une des réponses correctes, mais incomplète : la stœchiométrie explique le lien entre les variations, et $K_c$ fixe en plus la relation entre les nombres de molécules à l'équilibre (B).
- Si B : C'est une des réponses correctes, mais incomplète : cette relation unique s'appuie sur le lien stœchiométrique entre les variations des nombres de molécules (A).
- Si C : C'est traiter chaque constituant indépendamment des autres. Les trois espèces sont couplées par la réaction et par $K_c$.
- Si D : Rien n'impose l'égalité des nombres de molécules à l'équilibre ; c'est le rapport défini par $K_c$ qui est fixé, avec ses exposants stœchiométriques.

**Référence manuel** : equilibre-chimique-1-loi-action-masse

---
id: q-constante-kc-macro-com-002
concept: constante-kc
sous-partie: 11A
chapitre: equilibre-chimique-1
niveau: OS
r1: macro
type: com
misconception: constante-kc--k-depend-concentrations
date_validation: 2026-12-24
statut: validated
origine: auto
---

**Question**
Quatre réacteurs thermostatés à 500 K reçoivent chacun, au départ, une composition différente pour l'équilibre $\ce{PCl5(g) <=> PCl3(g) + Cl2(g)}$ : du $\ce{PCl5}$ seul, un mélange de $\ce{PCl3}$ et $\ce{Cl2}$ seuls, un mélange des trois gaz, puis du $\ce{PCl5}$ en plus grande quantité. Chaque système atteint ensuite l'équilibre. Lesquelles des affirmations suivantes sont correctes ?

**Options**
- A. À l'équilibre, les quatre réacteurs contiennent exactement les mêmes concentrations de $\ce{PCl5}$, de $\ce{PCl3}$ et de $\ce{Cl2}$.
- B. Dans les quatre réacteurs, le rapport $[\ce{PCl3}][\ce{Cl2}]/[\ce{PCl5}]$ mesuré à l'équilibre a la même valeur, c'est-à-dire $K_c$ à 500 K.
- C. Le réacteur qui a reçu le plus de $\ce{PCl5}$ au départ possède, à l'équilibre, la plus grande valeur de $K_c$.
- D. D'un réacteur à l'autre, la concentration de $\ce{PCl5}$ à l'équilibre peut être différente, sans que cela remette en cause l'unicité de $K_c$.

**Réponse correcte** : B, D

**Feedback correct**
À température fixée, $K_c$ ne dépend pas de la composition initiale : le rapport des concentrations à l'équilibre est identique dans les quatre réacteurs (B), alors que les concentrations elles-mêmes dépendent du point de départ (D).

**Feedback incorrect**
- Si A : Seul le rapport de concentrations, donc $K_c$, est le même ; les concentrations prises une à une dépendent de la composition initiale. Si vous avez aussi coché B ou D, vous avez reconnu une partie du résultat, mais cette affirmation confond $K_c$ et composition d'équilibre.
- Si B : C'est une des réponses correctes : $K_c$ est unique à 500 K quelle que soit la composition de départ. Il manque l'autre : les concentrations d'équilibre, elles, peuvent différer d'un réacteur à l'autre.
- Si C : $K_c$ ne dépend que de la température, pas de la quantité de réactif introduite ; une quantité plus grande de $\ce{PCl5}$ modifie la composition d'équilibre, pas $K_c$.
- Si D : C'est une des réponses correctes : les compositions d'équilibre diffèrent selon le départ. Il manque l'autre : malgré ces différences, le rapport $[\ce{PCl3}][\ce{Cl2}]/[\ce{PCl5}]$ garde la même valeur $K_c$ dans les quatre réacteurs.

**Référence manuel** : equilibre-chimique-1-un-seul-k
