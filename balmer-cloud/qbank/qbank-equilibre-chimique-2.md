# Banque de questions — Chapitre 12
# Équilibre chimique 2 — produit de solubilité
# Slug : equilibre-chimique-2

_Projet-Balmer / Balmer-Cloud — Généré le 2026-11-09_
_Statut : lots en cours de rédaction, toutes les questions sont `to_fix` tant que LUM n'a pas relu l'échantillon._

---

<!-- LÉGENDE
Niveau R1 : macro = macroscopique | parti = particulaire | symbo = symbolique
Niveau    : sou = se souvenir | com = comprendre | app = appliquer | ana = analyser | eva = évaluer (Anderson & Krathwohl, 2001)
Statut    : validated | rejected | to_fix
Niveau    : OS (chapitre entier, voir toc.yaml)
-->

<!-- CONCEPT : produit-solubilite — Produit de solubilité Ks -->
<!-- CONCEPT : solubilite — Solubilité molaire s -->
<!-- CONCEPT : solubilite-massique — Solubilité massique S -->
<!-- CONCEPT : precipite — Précipité -->
<!-- CONCEPT : quotient-reactionnel-ks — Quotient Q et comparaison à Ks -->
<!-- CONCEPT : etats-saturation — États de saturation -->
<!-- CONCEPT : effet-ion-commun — Effet d’ion commun -->
<!-- CONCEPT : table-solubilite — Table de solubilité -->
<!-- CONCEPT : solubilite-temperature — Solubilité et température -->

---
id: q-produit-solubilite-parti-com-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: parti
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Une solution saturée de chlorure d'argent $\ce{AgCl}$ est en contact avec du solide, à 25 °C. Que traduit, au niveau particulaire, la valeur constante de $K_s = [\ce{Ag+}][\ce{Cl-}]$ ?

**Options**
- A. Les ions ne quittent plus jamais le cristal une fois la saturation atteinte
- B. Les ions $\ce{Ag+}$ et $\ce{Cl-}$ sont toujours présents en quantités égales dans toute solution
- C. Des ions passent du cristal à la solution et inversement, à la même vitesse
- D. La quantité de solide reste égale à la quantité introduite au départ

**Réponse correcte** : C

**Feedback correct**
À saturation, la dissolution du cristal et la précipitation des ions se compensent : c'est un équilibre dynamique, dont $K_s$ fixe le produit des concentrations ioniques à $T$ donnée.

**Feedback incorrect**
- Si A : Le cristal échange en permanence des ions avec la solution ; les concentrations sont stables parce que les échanges se compensent.
- Si B : L'égalité $[\ce{Ag+}] = [\ce{Cl-}]$ n'est vraie que si les ions proviennent uniquement du sel ; $K_s$ ne l'exige pas.
- Si C : C'est une bonne réponse.
- Si D : Le solide en excès peut varier (un peu se dissout, un peu se reforme) sans changer les concentrations à saturation.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-sou-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est l'expression du produit de solubilité du phosphate de calcium $\ce{Ca3(PO4)2}$ ?

**Options**
- A. $K_s = [\ce{Ca^{2+}}]^3\,[\ce{PO4^{3-}}]^2$
- B. $K_s = [\ce{Ca^{2+}}]^2\,[\ce{PO4^{3-}}]^3$
- C. $K_s = [\ce{Ca^{2+}}]\,[\ce{PO4^{3-}}]$
- D. $K_s = 3[\ce{Ca^{2+}}]\times 2[\ce{PO4^{3-}}]$

**Réponse correcte** : A

**Feedback correct**
L'équilibre $\ce{Ca3(PO4)2(s) <=> 3 Ca^{2+}(aq) + 2 PO4^{3-}(aq)}$ donne $K_s = [\ce{Ca^{2+}}]^3[\ce{PO4^{3-}}]^2$ : chaque concentration est élevée à son coefficient stœchiométrique.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les exposants sont inversés : $\ce{Ca^{2+}}$ a le coefficient 3 et $\ce{PO4^{3-}}$ le coefficient 2 dans l'équation de dissolution.
- Si C : Les coefficients stœchiométriques deviennent des exposants ; ils ne peuvent pas être omis.
- Si D : Les coefficients sont des exposants, pas des facteurs multiplicatifs.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-com-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
misconception: produit-solubilite--solide-dans-ks
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour l'équilibre $\ce{AgCl(s) <=> Ag+(aq) + Cl-(aq)}$, l'expression du produit de solubilité est $K_s = [\ce{Ag+}][\ce{Cl-}]$. Pourquoi le solide $\ce{AgCl}$ n'y figure-t-il pas ?

**Options**
- A. Parce que sa concentration est trop faible pour être mesurée
- B. Parce que $\ce{AgCl}$ est insoluble et ne participe donc pas à l'équilibre
- C. Parce que seuls les produits d'une équation figurent dans une constante d'équilibre
- D. Parce que l'activité d'un solide pur est égale à 1

**Réponse correcte** : D

**Feedback correct**
Un solide pur a une activité égale à 1 (ch. 11) : il ne modifie pas le quotient. Il est pourtant bien présent à l'équilibre, sans quoi il n'y aurait pas de solution saturée.

**Feedback incorrect**
- Si A : Le solide n'a pas de concentration au sens d'un soluté ; c'est son activité, égale à 1, qui compte.
- Si B : Le solide participe à l'équilibre (il se dissout et se reforme) ; son absence dans $K_s$ vient de son activité égale à 1.
- Si C : Une constante d'équilibre est un rapport produits sur réactifs ; ici, le seul réactif est un solide pur, d'activité 1.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-app-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans une solution saturée de chlorure de plomb(II) $\ce{PbCl2}$ à 25 °C, on mesure $[\ce{Pb^{2+}}] = 1{,}6 \times 10^{-2}$ mol/L et $[\ce{Cl-}] = 3{,}2 \times 10^{-2}$ mol/L. Quelle est la valeur de $K_s$ ?

**Options**
- A. $5{,}1 \times 10^{-4}$
- B. $1{,}6 \times 10^{-5}$
- C. $4{,}8 \times 10^{-2}$
- D. $8{,}2 \times 10^{-6}$

**Réponse correcte** : B

**Feedback correct**
$K_s = [\ce{Pb^{2+}}][\ce{Cl-}]^2$ avec $[\ce{Pb^{2+}}] = 1{,}6\times10^{-2}$ et $[\ce{Cl-}]$ au carré, soit $K_s \approx 1{,}6 \times 10^{-5}$.

**Feedback incorrect**
- Si A : Cette valeur est obtenue en oubliant l'exposant 2 sur $[\ce{Cl-}]$ ; le coefficient stœchiométrique 2 de $\ce{Cl-}$ en est l'exposant.
- Si B : C'est une bonne réponse.
- Si C : Il s'agit de la somme des concentrations ; $K_s$ est un produit.
- Si D : L'exposant 2 a été appliqué à $[\ce{Pb^{2+}}]$ au lieu de $[\ce{Cl-}]$ ; c'est $\ce{Cl-}$ qui a le coefficient 2.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-app-002
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans une solution saturée de chromate d'argent $\ce{Ag2CrO4}$ à 25 °C, on mesure $[\ce{Ag+}] = 1{,}3 \times 10^{-4}$ mol/L et $[\ce{CrO4^{2-}}] = 6{,}5 \times 10^{-5}$ mol/L. Quelle est la valeur de $K_s$ ?

**Options**
- A. $8{,}5 \times 10^{-9}$
- B. $5{,}5 \times 10^{-13}$
- C. $1{,}1 \times 10^{-12}$
- D. $1{,}9 \times 10^{-4}$

**Réponse correcte** : C

**Feedback correct**
$K_s = [\ce{Ag+}]^2[\ce{CrO4^{2-}}] = (1{,}3\times10^{-4})^2 \times 6{,}5\times10^{-5} \approx 1{,}1 \times 10^{-12}$.

**Feedback incorrect**
- Si A : Le produit simple $[\ce{Ag+}][\ce{CrO4^{2-}}]$ oublie l'exposant 2 de $[\ce{Ag+}]$.
- Si B : L'exposant 2 a été appliqué à $[\ce{CrO4^{2-}}]$ ; c'est $\ce{Ag+}$ qui a le coefficient 2 dans $\ce{Ag2CrO4}$.
- Si C : C'est une bonne réponse.
- Si D : Il s'agit de la somme des deux concentrations ; $K_s$ est un produit avec exposants.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-eva-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: produit-solubilite--ks-depend-concentration
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève écrit : « Dans une solution de $\ce{NaCl}$ à 0,10 mol/L, le $K_s$ de $\ce{AgCl}$ est plus petit que dans l'eau pure, parce que $[\ce{Cl-}]$ est plus grand et que $\ce{AgCl}$ se dissout moins. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : la solubilité diminue, mais $K_s$ reste égal à température constante
- B. Elle est correcte, mais seulement si la solution est saturée
- C. Elle est correcte : $K_s$ mesure la quantité de $\ce{AgCl}$ qui peut se dissoudre
- D. Elle est fausse : $K_s$ augmente, car il y a plus d'ions en solution et plus de sel dissous

**Réponse correcte** : A

**Feedback correct**
$K_s$ est une constante qui ne dépend que de $T$. L'ion commun fait diminuer la solubilité $s$ de $\ce{AgCl}$, mais le produit $[\ce{Ag+}][\ce{Cl-}]$ à saturation reste égal à $K_s$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Même à saturation, $K_s$ ne change pas avec l'ajout d'un ion commun : seule la température le modifie.
- Si C : $K_s$ n'est pas une quantité dissoute : c'est le produit ionique de la solution saturée. La quantité dissoute est la solubilité $s$.
- Si D : $K_s$ ne dépend pas des concentrations : plus d'ions en solution ne l'augmente pas.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-symbo-eva-002
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: produit-solubilite--comparer-ks-stoechiometries-differentes
date_validation: 2026-11-09
statut: validated
---

**Question**
On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$ et $K_s(\ce{Ag2CrO4}) = 1{,}1 \times 10^{-12}$ à 25 °C. Un élève conclut : « $\ce{Ag2CrO4}$ a le plus petit $K_s$, donc c'est le moins soluble des deux sels. » Cette conclusion est-elle justifiée ?

**Options**
- A. Oui, mais uniquement si les deux solutions sont saturées
- B. Oui : le sel au plus petit $K_s$ est toujours le moins soluble, quelle que soit sa formule
- C. Non : les deux sels ont la même solubilité, puisque ce sont deux sels d'argent
- D. Non : $s(\ce{Ag2CrO4}) \approx 6{,}5 \times 10^{-5}$ mol/L dépasse $s(\ce{AgCl}) \approx 1{,}3 \times 10^{-5}$ mol/L

**Réponse correcte** : D

**Feedback correct**
Les deux sels n'ont pas la même stœchiométrie : $K_s = s^2$ pour $\ce{AgCl}$ et $K_s = 4s^3$ pour $\ce{Ag2CrO4}$. On ne compare les $K_s$ qu'entre sels de même formule (type $\ce{AB}$ avec $\ce{AB}$) ; sinon, on compare les solubilités $s$.

**Feedback incorrect**
- Si A : La saturation est l'état considéré dans les deux cas ; elle ne change pas le raisonnement : il faut comparer $s$, pas $K_s$.
- Si B : Cette règle n'est valable qu'entre sels de même stœchiométrie. Ici $K_s = s^2$ d'un côté et $4s^3$ de l'autre, ce qui inverse le classement.
- Si C : Un même cation ne garantit pas une même solubilité : l'anion et la stœchiométrie changent la relation entre $K_s$ et $s$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-produit-solubilite-macro-com-001
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
misconception: produit-solubilite--ks-depend-concentration
date_validation: 2026-11-09
statut: validated
---

**Question**
Parmi ces modifications d'une solution saturée de chlorure d'argent, laquelle fait varier la valeur du produit de solubilité $K_s$ de $\ce{AgCl}$ ?

**Options**
- A. Ajouter du chlorure de sodium solide
- B. Changer la température de la solution
- C. Ajouter du chlorure d'argent solide
- D. Diluer la solution avec de l'eau pure en maintenant le solide

**Réponse correcte** : B

**Feedback correct**
Seule la température modifie $K_s$ (relation de Van't Hoff). Les autres opérations déplacent l'équilibre ou changent les concentrations, mais la constante reste la même.

**Feedback incorrect**
- Si A : L'ajout de $\ce{NaCl}$ apporte un ion commun : la solubilité diminue, mais $K_s$ garde sa valeur.
- Si B : C'est une bonne réponse.
- Si C : Un solide pur a une activité égale à 1 : en ajouter ne modifie ni l'équilibre ni $K_s$.
- Si D : La dilution change les concentrations, pas la constante d'équilibre.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-solubilite-macro-sou-001
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Que représente la solubilité $s$ d'un sel à une température donnée ?

**Options**
- A. La masse de sel qu'il faut ajouter pour former un précipité
- B. La concentration du solide dans l'eau
- C. La quantité maximale de sel dissous par litre de solution (mol/L)
- D. La constante d'équilibre de la réaction de dissolution du sel, sans unité

**Réponse correcte** : C

**Feedback correct**
La solubilité $s$ est la quantité maximale de soluté (en mol) qui peut être dissoute par litre de solution à $T$ donnée, c'est-à-dire la concentration de la solution saturée.

**Feedback incorrect**
- Si A : La solubilité est une limite de dissolution, exprimée par litre ; elle n'est pas la masse nécessaire pour former un précipité.
- Si B : Un solide n'a pas de concentration dans l'eau ; la solubilité décrit la quantité dissoute.
- Si C : C'est une bonne réponse.
- Si D : La constante d'équilibre de la dissolution est le produit de solubilité $K_s$, pas la solubilité $s$.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-com-001
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour l'iodure de plomb(II) $\ce{PbI2}$, dont la solubilité est $s$ (mol/L), quelle relation lie les concentrations ioniques de la solution saturée à $s$ ?

**Options**
- A. $[\ce{Pb^{2+}}] = s$ et $[\ce{I-}] = 2s$
- B. $[\ce{Pb^{2+}}] = s/2$ et $[\ce{I-}] = s$
- C. $[\ce{Pb^{2+}}] = 2s$ et $[\ce{I-}] = s$
- D. $[\ce{Pb^{2+}}] = s$ et $[\ce{I-}] = s$

**Réponse correcte** : A

**Feedback correct**
$\ce{PbI2(s) <=> Pb^{2+} + 2 I-}$ : une mole de sel dissous libère une mole de $\ce{Pb^{2+}}$ et deux moles de $\ce{I-}$, donc $[\ce{Pb^{2+}}] = s$ et $[\ce{I-}] = 2s$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les ions dissous sont plus nombreux que le sel dissous, jamais moins : aucun rapport $s/2$ ici.
- Si C : Les rôles sont inversés : c'est l'iodure qui a le coefficient 2.
- Si D : Cela suppose un sel $\ce{AB}$ ; $\ce{PbI2}$ libère deux ions iodure par ion plomb.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-app-001
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
misconception: solubilite--confondre-ks-et-s
date_validation: 2026-11-09
statut: validated
---

**Question**
Le sulfate de baryum $\ce{BaSO4}$ a pour produit de solubilité $K_s = 1{,}1 \times 10^{-10}$ à 25 °C. Quelle est sa solubilité $s$ dans l'eau pure ?

**Options**
- A. $2{,}1 \times 10^{-5}$ mol/L
- B. $5{,}5 \times 10^{-11}$ mol/L
- C. $1{,}1 \times 10^{-10}$ mol/L
- D. $1{,}0 \times 10^{-5}$ mol/L

**Réponse correcte** : D

**Feedback correct**
$\ce{BaSO4(s) <=> Ba^{2+} + SO4^{2-}}$ donne $K_s = s^2$, donc $s = \sqrt{1{,}1\times10^{-10}} \approx 1{,}0 \times 10^{-5}$ mol/L.

**Feedback incorrect**
- Si A : Le facteur 2 n'a pas lieu d'être ici : $[\ce{Ba^{2+}}] = [\ce{SO4^{2-}}] = s$ pour un sel $\ce{AB}$.
- Si B : Diviser $K_s$ par 2 ne correspond à aucune relation : il faut prendre la racine carrée.
- Si C : Cela revient à poser $s = K_s$ ; la relation est $K_s = s^2$ pour un sel $\ce{AB}$.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-app-002
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
misconception: solubilite--confondre-ks-et-s
date_validation: 2026-11-09
statut: validated
---

**Question**
L'hydroxyde de calcium $\ce{Ca(OH)2}$ a pour produit de solubilité $K_s = 7{,}8 \times 10^{-6}$ à 25 °C. Quelle est sa solubilité $s$ dans l'eau pure ?

**Options**
- A. $7{,}8 \times 10^{-6}$ mol/L
- B. $1{,}2 \times 10^{-2}$ mol/L
- C. $2{,}8 \times 10^{-3}$ mol/L
- D. $1{,}6 \times 10^{-2}$ mol/L

**Réponse correcte** : B

**Feedback correct**
$K_s = [\ce{Ca^{2+}}][\ce{OH-}]^2$ avec $[\ce{Ca^{2+}}] = s$ et $[\ce{OH-}] = 2s$, soit $K_s = 4s^3$, donc $s = \sqrt[3]{K_s/4} = \sqrt[3]{1{,}95\times10^{-6}} \approx 1{,}2 \times 10^{-2}$ mol/L.

**Feedback incorrect**
- Si A : Cela revient à poser $s = K_s$ ; la solubilité se déduit de $K_s = 4s^3$.
- Si B : C'est une bonne réponse.
- Si C : Cette valeur correspond à $\sqrt{K_s}$, valable pour un sel $\ce{AB}$ ; $\ce{Ca(OH)2}$ est de type $\ce{AB2}$ et suit $K_s = 4s^3$.
- Si D : Cette valeur vient de $\sqrt[3]{K_s/2}$ : le facteur est 4, car $K_s = s\,(2s)^2$.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-ana-001
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Deux sels peu solubles ont le même produit de solubilité $K_s = 1{,}0 \times 10^{-12}$ à 25 °C : le sel X, de type $\ce{AB}$, et le sel Y, de type $\ce{AB2}$. Que peut-on dire de leurs solubilités ?

**Options**
- A. Elles sont égales, puisque les deux sels ont le même $K_s$ à la même température
- B. Y est moins soluble, car il libère trois ions par unité formulaire dissoute
- C. Y est plus soluble : $s(\ce{Y}) \approx 6{,}3 \times 10^{-5}$ mol/L contre $1{,}0 \times 10^{-6}$ mol/L pour X
- D. X est plus soluble, car sa formule est plus simple et libère moins d'ions

**Réponse correcte** : C

**Feedback correct**
Pour X, $K_s = s^2$ donne $s = 1{,}0\times10^{-6}$ mol/L. Pour Y, $K_s = 4s^3$ donne $s = \sqrt[3]{2{,}5\times10^{-13}} \approx 6{,}3\times10^{-5}$ mol/L. À $K_s$ égal, le sel $\ce{AB2}$ est environ 60 fois plus soluble.

**Feedback incorrect**
- Si A : À $K_s$ égal, la solubilité dépend de la stœchiométrie : $s = \sqrt{K_s}$ pour $\ce{AB}$ mais $s = \sqrt[3]{K_s/4}$ pour $\ce{AB2}$.
- Si B : Libérer plus d'ions ne rend pas le sel moins soluble : pour une même valeur de $K_s$, la solubilité du sel $\ce{AB2}$ est la plus grande.
- Si C : C'est une bonne réponse.
- Si D : La simplicité de la formule n'est pas un critère ; seule la relation $K_s = f(s)$ compte.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-ana-002
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Un sel P de type $\ce{AB}$ a $K_s = 4{,}0 \times 10^{-10}$ ; un sel R de type $\ce{AB2}$ a $K_s = 3{,}2 \times 10^{-14}$ (à 25 °C). Que peut-on dire de leurs solubilités ?

**Options**
- A. Elles sont égales : $s(\ce{P}) = s(\ce{R}) = 2{,}0 \times 10^{-5}$ mol/L
- B. P est plus soluble que R : $s(\ce{P}) = 2{,}0 \times 10^{-5}$ mol/L et $s(\ce{R}) = 2{,}0 \times 10^{-7}$ mol/L
- C. R est plus soluble que P, car il libère davantage d'ions
- D. R est beaucoup moins soluble que P, car son $K_s$ est $10^4$ fois plus petit

**Réponse correcte** : A

**Feedback correct**
$s(\ce{P}) = \sqrt{4{,}0\times10^{-10}} = 2{,}0\times10^{-5}$ mol/L et $s(\ce{R}) = \sqrt[3]{3{,}2\times10^{-14}/4} = \sqrt[3]{8\times10^{-15}} = 2{,}0\times10^{-5}$ mol/L. Deux $K_s$ très différents peuvent donc correspondre à la même solubilité.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La racine cubique est mal calculée : $\sqrt[3]{8\times10^{-15}} = 2{,}0\times10^{-5}$, non $2{,}0\times10^{-7}$.
- Si C : Le nombre d'ions libérés intervient dans la relation $K_s = f(s)$, mais ne suffit pas à conclure sans calcul ; ici les deux solubilités sont égales.
- Si D : Les $K_s$ ne se comparent pas directement entre $\ce{AB}$ et $\ce{AB2}$ : le calcul donne la même solubilité pour les deux sels.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-symbo-eva-001
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: solubilite--confondre-ks-et-s
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « La solubilité de $\ce{AgCl}$ est de $1{,}8 \times 10^{-10}$ mol/L, puisque son produit de solubilité vaut $1{,}8 \times 10^{-10}$. » Que répondre ?

**Options**
- A. C'est correct : pour tout sel, la solubilité en mol/L est égale à $K_s$
- B. C'est faux : $s = K_s^2$, soit environ $3{,}2 \times 10^{-20}$ mol/L
- C. C'est correct, mais seulement pour les sels d'argent de formule $\ce{AB}$
- D. C'est faux : $K_s = s^2$, donc $s = \sqrt{K_s} \approx 1{,}3 \times 10^{-5}$ mol/L

**Réponse correcte** : D

**Feedback correct**
$K_s$ et $s$ ne sont pas égaux : $K_s$ est une constante sans unité, $s$ une concentration. Pour $\ce{AgCl}$, $K_s = [\ce{Ag+}][\ce{Cl-}] = s^2$, d'où $s \approx 1{,}3\times10^{-5}$ mol/L.

**Feedback incorrect**
- Si A : La relation entre $K_s$ et $s$ dépend de la stœchiométrie ; elle n'est jamais $s = K_s$.
- Si B : Le carré est du mauvais côté : c'est $K_s = s^2$, donc $s = \sqrt{K_s}$.
- Si C : Aucun lien avec l'argent : la relation $K_s = s^2$ vient de la stœchiométrie 1:1.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-macro-sou-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle relation lie la solubilité massique $S$ (en g/L) à la solubilité $s$ (en mol/L) d'un sel de masse molaire $M$ ?

**Options**
- A. $S = s + M$
- B. $S = s \times M$
- C. $S = s / M$
- D. $S = M / s^2$

**Réponse correcte** : B

**Feedback correct**
On convertit des mol/L en g/L en multipliant par la masse molaire : $S = s \times M$.

**Feedback incorrect**
- Si A : Les deux grandeurs n'ont pas la même unité : elles ne peuvent pas s'additionner.
- Si B : C'est une bonne réponse.
- Si C : Diviser par $M$ ferait passer de g/L à mol/L, soit le sens inverse.
- Si D : Aucune relation de ce type : la conversion est un simple produit par $M$.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-macro-app-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
À 25 °C, la solubilité du sulfate de baryum est $s = 1{,}0 \times 10^{-5}$ mol/L ($M = 233{,}4$ g/mol). Quelle masse maximale de $\ce{BaSO4}$ peut-on dissoudre dans 5,0 L d'eau ?

**Options**
- A. $5{,}0 \times 10^{-5}$ mg
- B. 2,3 mg
- C. 11,7 mg
- D. 117 mg

**Réponse correcte** : C

**Feedback correct**
$S = s \times M = 1{,}0\times10^{-5} \times 233{,}4 = 2{,}33\times10^{-3}$ g/L, soit $2{,}33$ mg/L. Pour 5,0 L : $5{,}0 \times 2{,}33 \approx 11{,}7$ mg.

**Feedback incorrect**
- Si A : Cela correspond à une quantité de matière (en mol), non à une masse.
- Si B : Cette valeur correspond à 1,0 L ; il faut multiplier par le volume de 5,0 L.
- Si C : C'est une bonne réponse.
- Si D : Il y a une erreur d'un facteur 10 sur la puissance de dix dans la conversion.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-symbo-com-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est la différence entre la solubilité $s$ et la solubilité massique $S$ d'un même sel ?

**Options**
- A. $s$ en mol/L, $S$ en g/L : même quantité dissoute, avec $S = s \times M$
- B. $s$ et $S$ sont égales pour tous les sels, quelle que soit leur masse molaire
- C. $s$ concerne les solides et $S$ les liquides
- D. $s$ dépend de la température, mais pas $S$, qui est propre au sel

**Réponse correcte** : A

**Feedback correct**
$s$ et $S$ décrivent la même saturation, exprimée en quantité de matière par litre ou en masse par litre. Les deux dépendent de la température.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $S = s\,M$ : elles ne sont égales que si $M = 1$ g/mol.
- Si C : Les deux grandeurs concernent la dissolution d'un même solide ; seule l'unité diffère.
- Si D : La solubilité massique varie avec la température comme la solubilité molaire, puisqu'elle en dérive.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-symbo-app-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Le chlorure d'argent a pour solubilité $s \approx 1{,}34 \times 10^{-5}$ mol/L à 25 °C ($M = 143{,}32$ g/mol). Quelle est sa solubilité massique $S$ ?

**Options**
- A. $1{,}3 \times 10^{-5}$ g/L
- B. $2{,}6 \times 10^{-8}$ g/L
- C. $9{,}4 \times 10^{-8}$ g/L
- D. $1{,}9 \times 10^{-3}$ g/L

**Réponse correcte** : D

**Feedback correct**
$S = s \times M = 1{,}34\times10^{-5} \times 143{,}32 \approx 1{,}9\times10^{-3}$ g/L, soit environ 1,9 mg par litre.

**Feedback incorrect**
- Si A : Cette valeur est celle de $s$ : la conversion par la masse molaire a été oubliée.
- Si B : Cette valeur multiplie $K_s$ (et non $s$) par $M$ : on a utilisé la mauvaise grandeur.
- Si C : La division par $M$ fait passer dans le mauvais sens : on multiplie par $M$ pour obtenir des g/L.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-symbo-app-002
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Le chromate d'argent $\ce{Ag2CrO4}$ a pour produit de solubilité $K_s = 1{,}1 \times 10^{-12}$ à 25 °C ($M = 331{,}7$ g/mol). Quelle est sa solubilité massique $S$ ?

**Options**
- A. $3{,}4 \times 10^{-2}$ g/L
- B. $2{,}2 \times 10^{-2}$ g/L
- C. $2{,}0 \times 10^{-7}$ g/L
- D. $3{,}5 \times 10^{-4}$ g/L

**Réponse correcte** : B

**Feedback correct**
$K_s = 4s^3$ donne $s = \sqrt[3]{K_s/4} \approx 6{,}5\times10^{-5}$ mol/L, puis $S = s \times M \approx 6{,}5\times10^{-5} \times 331{,}7 \approx 2{,}2\times10^{-2}$ g/L.

**Feedback incorrect**
- Si A : Cette valeur est obtenue avec $s = \sqrt[3]{K_s}$ : le facteur 4 de $K_s = 4s^3$ a été oublié.
- Si B : C'est une bonne réponse.
- Si C : Cette valeur correspond à une division par $M$ au lieu d'une multiplication.
- Si D : Cette valeur est obtenue avec $s = \sqrt{K_s}$ (sel $\ce{AB}$) ; $\ce{Ag2CrO4}$ suit $K_s = 4s^3$.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-symbo-ana-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Un sel de type $\ce{AB}$, de masse molaire $M = 100$ g/mol, a une solubilité massique $S = 2{,}4$ mg/L à 25 °C. Quelle est la valeur de son produit de solubilité ?

**Options**
- A. $5{,}8 \times 10^{-6}$
- B. $1{,}4 \times 10^{-14}$
- C. $5{,}8 \times 10^{-10}$
- D. $2{,}4 \times 10^{-5}$

**Réponse correcte** : C

**Feedback correct**
$s = S/M = 2{,}4\times10^{-3}/100 = 2{,}4\times10^{-5}$ mol/L, puis $K_s = s^2 \approx 5{,}8\times10^{-10}$.

**Feedback incorrect**
- Si A : Ce calcul élève au carré $S$ en g/L, sans passer par $s$ en mol/L.
- Si B : Cette valeur applique $K_s = s^3$, valable pour un sel de type $\ce{AB2}$ (avec le facteur 4), non pour $\ce{AB}$.
- Si C : C'est une bonne réponse.
- Si D : Cette valeur est $s$ elle-même : il manque l'étape $K_s = s^2$.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-solubilite-massique-symbo-eva-001
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève compare deux sels peu solubles : « Le sel X a une solubilité massique de 0,50 g/L et le sel Y de 0,10 g/L, donc X est plus soluble que Y en mol/L. » On donne $M(\ce{X}) = 500$ g/mol et $M(\ce{Y}) = 50$ g/mol. Cette conclusion est-elle justifiée ?

**Options**
- A. Non : $s(\ce{X}) = 1{,}0 \times 10^{-3}$ mol/L et $s(\ce{Y}) = 2{,}0 \times 10^{-3}$ mol/L
- B. Non : X et Y ont la même solubilité molaire, malgré des solubilités massiques différentes
- C. Oui : une masse dissoute plus grande correspond toujours à une quantité de matière plus grande
- D. Oui, mais seulement si les deux sels sont de même type ($\ce{AB}$) et de même charge

**Réponse correcte** : A

**Feedback correct**
Comparer des solubilités demande de comparer des quantités de matière : $s = S/M$. Ici $s(\ce{X})$ vaut 0,50 g/L divisé par 500 g/mol, soit $1{,}0\times10^{-3}$ mol/L, et $s(\ce{Y})$ vaut 0,10 g/L divisé par 50 g/mol, soit $2{,}0\times10^{-3}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le calcul $s = S/M$ donne deux valeurs différentes : $1{,}0\times10^{-3}$ et $2{,}0\times10^{-3}$ mol/L.
- Si C : Les masses molaires diffèrent d'un facteur 10 : une plus grande masse peut correspondre à moins de moles.
- Si D : Le type de sel est sans importance pour comparer des $s$ ; la conversion par $M$ est indispensable.

**Référence manuel** : equilibre-chimique-2-solubilite

---
id: q-precipite-macro-sou-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Qu'appelle-t-on un précipité en chimie des solutions ?

**Options**
- A. Un gaz qui se dégage lors du mélange de deux solutions
- B. Un liquide dense qui se dépose au fond du récipient après le mélange
- C. Un sel complètement dissous dans l'eau, sous forme d'ions hydratés
- D. Un solide en équilibre avec la solution saturée dont il provient

**Réponse correcte** : D

**Feedback correct**
Un précipité est un composé solide (par exemple un sel cristallin) en équilibre thermodynamique avec une solution saturée, souvent formé par le mélange de deux solutions.

**Feedback incorrect**
- Si A : Le dégagement d'un gaz est un autre phénomène : un précipité est une phase solide.
- Si B : Un précipité est un solide dispersé, non un liquide.
- Si C : Un sel complètement dissous est en solution ; le précipité est la partie qui reste ou apparaît à l'état solide.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-precipite-macro-com-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
misconception: precipite--precipitation-sans-sens-particulaire
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange une solution limpide contenant des ions $\ce{Ag+}$ et une solution limpide contenant des ions $\ce{Cl-}$. Dans quel cas un précipité de $\ce{AgCl}$ apparaît-il ?

**Options**
- A. Dès que les deux solutions sont mélangées, quelles que soient leurs concentrations
- B. Lorsque, après mélange, le produit $[\ce{Ag+}][\ce{Cl-}]$ dépasse $K_s$
- C. Seulement si les deux solutions ont la même concentration
- D. Seulement si on chauffe le mélange

**Réponse correcte** : B

**Feedback correct**
Un précipité se forme lorsque la solution devient sursaturée, c'est-à-dire lorsque $Q = [\ce{Ag+}][\ce{Cl-}] > K_s$ avec les concentrations après mélange. Des solutions très diluées peuvent être mélangées sans précipité.

**Feedback incorrect**
- Si A : Le mélange seul ne suffit pas : si $Q < K_s$, tous les ions restent dissous.
- Si B : C'est une bonne réponse.
- Si C : Des concentrations égales ne garantissent rien : c'est la valeur du produit $Q$ par rapport à $K_s$ qui décide.
- Si D : Chauffer n'est pas nécessaire ; la condition porte sur $Q$ et $K_s$, la température intervenant seulement via $K_s$.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-precipite-parti-com-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: parti
type: com
misconception: precipite--precipitation-sans-sens-particulaire
date_validation: 2026-11-09
statut: validated
---

**Question**
Au niveau particulaire, que se passe-t-il lors de la formation d'un précipité de chlorure d'argent ?

**Options**
- A. Des molécules de $\ce{AgCl}$, déjà présentes dans la solution, se rassemblent
- B. Des ions $\ce{Ag+}$ et $\ce{Cl-}$ forment une liaison covalente et restent dissous
- C. Des ions $\ce{Ag+}$ et $\ce{Cl-}$ s'assemblent en un réseau cristallin ionique
- D. Des molécules d'eau forment un solide autour des ions

**Réponse correcte** : C

**Feedback correct**
Dans un sel dissous, il n'y a pas de molécules $\ce{AgCl}$ mais des ions hydratés. Au-delà de la saturation, ces ions s'organisent en un réseau cristallin, qui forme le précipité.

**Feedback incorrect**
- Si A : Un sel ionique n'existe pas sous forme de molécules en solution : il est dissocié en ions hydratés.
- Si B : La liaison dans le cristal est ionique, et le précipité n'est pas dissous : c'est une phase solide.
- Si C : C'est une bonne réponse.
- Si D : L'eau hydrate les ions dissous ; elle ne forme pas le solide, qui est constitué des ions du sel.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-precipite-symbo-app-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange une solution de nitrate de plomb(II) $\ce{Pb(NO3)2}$ et une solution d'iodure de sodium $\ce{NaI}$ assez concentrées. L'iodure de plomb(II) $\ce{PbI2}$ est peu soluble ; les nitrates et les sels de sodium sont solubles. Quelle est l'équation de la précipitation ?

**Options**
- A. $\ce{Pb^{2+}(aq) + 2 I-(aq) -> PbI2(s)}$
- B. $\ce{Pb^{2+}(aq) + I-(aq) -> PbI(s)}$
- C. $\ce{Na+(aq) + NO3-(aq) -> NaNO3(s)}$
- D. $\ce{Pb^{2+}(aq) + 2 NO3-(aq) -> Pb(NO3)2(s)}$

**Réponse correcte** : A

**Feedback correct**
Seul $\ce{PbI2}$ est peu soluble : les ions $\ce{Pb^{2+}}$ et $\ce{I-}$ précipitent en proportion 1:2, les ions $\ce{Na+}$ et $\ce{NO3-}$ restent spectateurs.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La formule du précipité doit respecter la neutralité : $\ce{Pb^{2+}}$ s'associe à deux ions $\ce{I-}$.
- Si C : $\ce{NaNO3}$ est soluble : les ions $\ce{Na+}$ et $\ce{NO3-}$ restent en solution.
- Si D : $\ce{Pb(NO3)2}$ est soluble, il ne précipite pas.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-precipite-symbo-app-002
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange une solution de chlorure de calcium $\ce{CaCl2}$ et une solution de carbonate de sodium $\ce{Na2CO3}$ assez concentrées. Le carbonate de calcium $\ce{CaCO3}$ est peu soluble ; les chlorures et les sels de sodium sont solubles. Quelle est l'équation de la précipitation ?

**Options**
- A. $\ce{Ca^{2+}(aq) + 2 CO3^{2-}(aq) -> Ca(CO3)2(s)}$
- B. $\ce{2 Na+(aq) + CO3^{2-}(aq) -> Na2CO3(s)}$
- C. $\ce{Ca^{2+}(aq) + 2 Cl-(aq) -> CaCl2(s)}$
- D. $\ce{Ca^{2+}(aq) + CO3^{2-}(aq) -> CaCO3(s)}$

**Réponse correcte** : D

**Feedback correct**
Seul $\ce{CaCO3}$ est peu soluble : $\ce{Ca^{2+}}$ et $\ce{CO3^{2-}}$ précipitent en proportion 1:1 ; les ions $\ce{Na+}$ et $\ce{Cl-}$ restent spectateurs.

**Feedback incorrect**
- Si A : La formule du précipité doit respecter la neutralité : $\ce{Ca^{2+}}$ et $\ce{CO3^{2-}}$ s'associent en $\ce{CaCO3}$, non $\ce{Ca(CO3)2}$.
- Si B : $\ce{Na2CO3}$ est soluble : ses ions restent en solution.
- Si C : $\ce{CaCl2}$ est soluble : ses ions restent en solution.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-precipite-macro-ana-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Un échantillon d'eau incolore est réparti dans deux tubes. Dans le tube 1, l'ajout de nitrate d'argent donne un précipité blanc. Dans le tube 2, l'ajout de chlorure de baryum ne donne aucun précipité. On suppose que $\ce{AgCl}$ et $\ce{BaSO4}$ sont peu solubles et que $\ce{Ag2SO4}$ reste soluble aux concentrations utilisées. Que peut-on conclure ?

**Options**
- A. Des ions chlorure et des ions sulfate sont tous deux présents
- B. Des ions chlorure sont présents ; les ions sulfate sont absents ou trop dilués
- C. Ni ions chlorure ni ions sulfate ne sont présents dans l'échantillon
- D. Des ions sulfate sont présents, et les ions chlorure sont absents de l'eau

**Réponse correcte** : B

**Feedback correct**
Le précipité blanc du tube 1 est $\ce{AgCl}$ : $\ce{Cl-}$ est présent. L'absence de précipité dans le tube 2 montre que $\ce{SO4^{2-}}$ n'est pas présent en quantité suffisante pour que $Q > K_s(\ce{BaSO4})$.

**Feedback incorrect**
- Si A : Si le sulfate était présent, le tube 2 donnerait un précipité de $\ce{BaSO4}$.
- Si B : C'est une bonne réponse.
- Si C : Le précipité blanc du tube 1 prouve la présence d'ions chlorure.
- Si D : Le sulfate précipiterait avec le baryum dans le tube 2 : l'absence de précipité l'exclut. Et $\ce{Ag2SO4}$ resterait soluble dans le tube 1.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-quotient-reactionnel-ks-symbo-sou-001
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
misconception: quotient-reactionnel-ks--precipite-si-q-egal-ks
date_validation: 2026-11-09
statut: validated
---

**Question**
On considère une solution contenant des ions $\ce{Ag+}$ et $\ce{Cl-}$ avec le quotient $Q = [\ce{Ag+}][\ce{Cl-}]$. Quelle affirmation est correcte ?

**Options**
- A. Si $Q > K_s$, la solution est insaturée et peut encore dissoudre du sel
- B. Si $Q < K_s$, un précipité se forme jusqu'à ce que $Q = K_s$
- C. Si $Q > K_s$, la solution est sursaturée et un précipité se forme
- D. Si $Q = K_s$, la solution est sursaturée et un précipité se forme

**Réponse correcte** : C

**Feedback correct**
$Q < K_s$ : solution insaturée, pas de précipité ; $Q = K_s$ : solution saturée, à l'équilibre ; $Q > K_s$ : solution sursaturée, qui précipite jusqu'à $Q = K_s$.

**Feedback incorrect**
- Si A : Une solution insaturée correspond à $Q < K_s$, non à $Q > K_s$.
- Si B : À $Q < K_s$, la solution peut encore dissoudre du sel : aucun précipité ne se forme.
- Si C : C'est une bonne réponse.
- Si D : À $Q = K_s$, le système est à l'équilibre : solution saturée, sans formation nette de précipité.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-com-001
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
misconception: quotient-reactionnel-ks--oublier-dilution-au-melange
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange 50 mL de nitrate de plomb(II) à 0,010 mol/L et 50 mL de chlorure de sodium à 0,10 mol/L. Pour calculer $Q$ et le comparer à $K_s$, quelles concentrations faut-il utiliser ?

**Options**
- A. Celles après mélange : chacune est divisée par deux (volume doublé)
- B. La moyenne des deux concentrations de départ
- C. Celles d'une solution saturée de $\ce{PbCl2}$
- D. Celles des solutions de départ : 0,010 mol/L et 0,10 mol/L, sans modification

**Réponse correcte** : A

**Feedback correct**
$Q$ se calcule avec les concentrations dans la solution finale. Le volume total est de 100 mL : chaque concentration est divisée par 2 (dilution).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une moyenne n'a pas de sens ici : chaque ion se dilue séparément selon le volume total.
- Si C : Les concentrations d'une solution saturée correspondent à $Q = K_s$ ; on cherche au contraire à savoir où se situe le mélange par rapport à $K_s$.
- Si D : Les concentrations de départ ne sont plus celles de la solution finale : le mélange dilue chaque réactif.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-app-001
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange 50 mL de $\ce{Pb(NO3)2}$ à 0,010 mol/L et 50 mL de $\ce{NaCl}$ à 0,10 mol/L. On donne $K_s(\ce{PbCl2}) = 1{,}6 \times 10^{-5}$. Que se passe-t-il ?

**Options**
- A. $Q = 2{,}5 \times 10^{-4} > K_s$ : un précipité se forme
- B. $Q = 1{,}6 \times 10^{-5} = K_s$ : la solution est saturée
- C. $Q = 1{,}0 \times 10^{-4} > K_s$ : un précipité se forme
- D. $Q = 1{,}25 \times 10^{-5} < K_s$ : pas de précipité

**Réponse correcte** : D

**Feedback correct**
Après mélange (100 mL) : $[\ce{Pb^{2+}}] = 5{,}0\times10^{-3}$ mol/L et $[\ce{Cl-}] = 5{,}0\times10^{-2}$ mol/L, d'où $Q = [\ce{Pb^{2+}}][\ce{Cl-}]^2 \approx 1{,}25\times10^{-5}$, valeur inférieure à $K_s$ : pas de précipité.

**Feedback incorrect**
- Si A : L'exposant 2 de $[\ce{Cl-}]$ a été oublié alors que la dilution a été prise en compte ($5{,}0\times10^{-3} \times 5{,}0\times10^{-2}$).
- Si B : Cette valeur est celle de $K_s$, pas celle de $Q$ : on ne suppose pas $Q = K_s$ sans calcul.
- Si C : Cette valeur correspond aux concentrations de départ ($0{,}010 \times 0{,}10^2$) : la dilution au mélange a été oubliée.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-app-002
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange 40 mL de nitrate d'argent à $2{,}0 \times 10^{-5}$ mol/L et 10 mL de chlorure de sodium à $1{,}0 \times 10^{-5}$ mol/L. On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$. Que se passe-t-il ?

**Options**
- A. $Q = 1{,}8 \times 10^{-10} = K_s$ : la solution est saturée
- B. $Q = 3{,}2 \times 10^{-11} < K_s$ : pas de précipité
- C. $Q = 2{,}0 \times 10^{-10} > K_s$ : un précipité se forme
- D. $Q = 3{,}2 \times 10^{-11} > K_s$ : un précipité se forme

**Réponse correcte** : B

**Feedback correct**
Après mélange (50 mL) : $[\ce{Ag+}] = 2{,}0\times10^{-5} \times 40/50 = 1{,}6\times10^{-5}$ mol/L et $[\ce{Cl-}] = 1{,}0\times10^{-5} \times 10/50 = 2{,}0\times10^{-6}$ mol/L, d'où $Q = 3{,}2\times10^{-11} < K_s$ : pas de précipité.

**Feedback incorrect**
- Si A : Cette valeur est celle de $K_s$ : on confond $Q$ et $K_s$.
- Si B : C'est une bonne réponse.
- Si C : Cette valeur correspond aux concentrations de départ ($2{,}0\times10^{-5} \times 1{,}0\times10^{-5}$) : la dilution a été oubliée, ce qui fait conclure à tort à une précipitation.
- Si D : Le calcul de $Q$ est juste mais la comparaison est inversée : $3{,}2\times10^{-11}$ est inférieur à $K_s$.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-ana-001
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
À 100 mL d'une solution de chlorure de sodium à 0,010 mol/L, on ajoute goutte à goutte une solution concentrée de nitrate d'argent (variation de volume négligeable). À partir de quelle concentration en $\ce{Ag+}$ le précipité de $\ce{AgCl}$ apparaît-il ? On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$.

**Options**
- A. $1{,}8 \times 10^{-12}$ mol/L
- B. $1{,}3 \times 10^{-5}$ mol/L
- C. $1{,}8 \times 10^{-8}$ mol/L
- D. $1{,}8 \times 10^{-10}$ mol/L

**Réponse correcte** : C

**Feedback correct**
Le précipité apparaît dès que $Q = [\ce{Ag+}][\ce{Cl-}]$ atteint $K_s$ : $[\ce{Ag+}] = K_s/[\ce{Cl-}] = 1{,}8\times10^{-10}/0{,}010 = 1{,}8\times10^{-8}$ mol/L.

**Feedback incorrect**
- Si A : On a multiplié $K_s$ par $[\ce{Cl-}]$ au lieu de le diviser : on obtient $K_s \times 0{,}010$.
- Si B : Cette valeur est $\sqrt{K_s}$, soit la concentration en eau pure ; ici, les ions $\ce{Cl-}$ déjà présents abaissent le seuil.
- Si C : C'est une bonne réponse.
- Si D : Cette valeur est celle de $K_s$ : on a oublié de diviser par $[\ce{Cl-}]$.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-ana-002
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
À 250 mL d'une solution de sulfate de sodium à $1{,}0 \times 10^{-3}$ mol/L, on ajoute goutte à goutte une solution concentrée de chlorure de baryum (variation de volume négligeable). À partir de quelle concentration en $\ce{Ba^{2+}}$ le précipité de $\ce{BaSO4}$ apparaît-il ? On donne $K_s(\ce{BaSO4}) = 1{,}1 \times 10^{-10}$.

**Options**
- A. $1{,}1 \times 10^{-7}$ mol/L
- B. $1{,}1 \times 10^{-13}$ mol/L
- C. $1{,}1 \times 10^{-10}$ mol/L
- D. $1{,}0 \times 10^{-5}$ mol/L

**Réponse correcte** : A

**Feedback correct**
Le précipité apparaît quand $Q = K_s$ : $[\ce{Ba^{2+}}] = K_s/[\ce{SO4^{2-}}] = 1{,}1\times10^{-10}/1{,}0\times10^{-3} = 1{,}1\times10^{-7}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : On a multiplié par $1{,}0\times10^{-3}$ au lieu de diviser.
- Si C : Cette valeur est celle de $K_s$ : on a oublié de diviser par $[\ce{SO4^{2-}}]$.
- Si D : Cette valeur est $\sqrt{K_s}$, valable en eau pure ; les ions sulfate déjà présents abaissent le seuil.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-ana-003
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
misconception: produit-solubilite--comparer-ks-stoechiometries-differentes
date_validation: 2026-11-09
statut: validated
---

**Question**
Une solution contient $\ce{Cl-}$ à 0,010 mol/L et $\ce{CrO4^{2-}}$ à 0,010 mol/L. On y ajoute lentement des ions $\ce{Ag+}$ (variation de volume négligeable). On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$ et $K_s(\ce{Ag2CrO4}) = 1{,}1 \times 10^{-12}$. Quel solide précipite en premier ?

**Options**
- A. $\ce{Ag2CrO4}$, car son $K_s$ est le plus petit des deux
- B. Aucun, car les concentrations sont trop faibles pour précipiter
- C. Les deux en même temps, car les concentrations en anions sont égales
- D. $\ce{AgCl}$ : son seuil ($1{,}8 \times 10^{-8}$ mol/L en $\ce{Ag+}$) est le plus bas

**Réponse correcte** : D

**Feedback correct**
Seuil pour $\ce{AgCl}$ : $[\ce{Ag+}] = K_s/[\ce{Cl-}] = 1{,}8\times10^{-8}$ mol/L. Seuil pour $\ce{Ag2CrO4}$ : $[\ce{Ag+}] = \sqrt{K_s/[\ce{CrO4^{2-}}]} = \sqrt{1{,}1\times10^{-10}} \approx 1{,}0\times10^{-5}$ mol/L. Le seuil de $\ce{AgCl}$ est atteint le premier.

**Feedback incorrect**
- Si A : Les $K_s$ ne se comparent pas entre sels de stœchiométries différentes : il faut comparer les concentrations en $\ce{Ag+}$ nécessaires à la précipitation.
- Si B : Avec ces concentrations, le seuil de $\ce{AgCl}$ est très vite atteint ($1{,}8\times10^{-8}$ mol/L).
- Si C : Les deux seuils diffèrent d'un facteur supérieur à 500 : les précipités n'apparaissent pas au même moment.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-quotient-reactionnel-ks-symbo-eva-001
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: quotient-reactionnel-ks--memes-concentrations-saturation
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « En mélangeant 100 mL de nitrate d'argent à 0,010 mol/L et 100 mL de chlorure de sodium à 0,010 mol/L, on obtient $Q = K_s$, puisque les deux solutions ont la même concentration : la solution est saturée, sans précipité. » On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$. Que répondre ?

**Options**
- A. C'est correct, mais seulement si le mélange est agité pendant une heure
- B. C'est faux : $Q \approx 2{,}5 \times 10^{-5}$, très supérieur à $K_s$ : un précipité se forme
- C. C'est correct : des concentrations de départ égales conduisent à $Q = K_s$
- D. C'est faux : $Q$ est inférieur à $K_s$, donc la solution est insaturée

**Réponse correcte** : B

**Feedback correct**
Après mélange, $[\ce{Ag+}] = [\ce{Cl-}] = 5{,}0\times10^{-3}$ mol/L et $Q = 2{,}5\times10^{-5}$, très supérieur à $K_s = 1{,}8\times10^{-10}$. L'égalité des concentrations de départ n'a aucun lien avec l'égalité $Q = K_s$.

**Feedback incorrect**
- Si A : L'agitation n'intervient pas dans la comparaison de $Q$ et $K_s$.
- Si B : C'est une bonne réponse.
- Si C : Des concentrations égales n'impliquent pas $Q = K_s$ : $Q$ se compare à la constante $K_s$, qui vaut ici $1{,}8\times10^{-10}$.
- Si D : Le calcul donne $Q = 2{,}5\times10^{-5}$, bien supérieur à $K_s$ : la solution est sursaturée, pas insaturée.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-etats-saturation-macro-sou-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Quels sont les trois états possibles d'une solution vis-à-vis d'un soluté peu soluble ?

**Options**
- A. Diluée, concentrée, saturée
- B. Acide, neutre, basique
- C. Insaturée, saturée, sursaturée
- D. Soluble, peu soluble, insoluble

**Réponse correcte** : C

**Feedback correct**
Une solution est insaturée si elle peut encore dissoudre du soluté ($Q < K_s$), saturée si elle est à l'équilibre avec le solide ($Q = K_s$) et sursaturée si elle contient plus de soluté dissous que la saturation ne le permet ($Q > K_s$).

**Feedback incorrect**
- Si A : Diluée et concentrée décrivent la quantité de soluté sans référence à la limite de dissolution.
- Si B : Acide, neutre et basique qualifient le pH, non la saturation.
- Si C : C'est une bonne réponse.
- Si D : Soluble, peu soluble et insoluble qualifient un composé, non l'état d'une solution.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-etats-saturation-macro-com-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Une solution saturée de chlorure d'argent contient un dépôt de solide au fond du bécher. On ajoute à nouveau quelques cristaux de $\ce{AgCl}$ et on agite. Que devient la concentration en ions dissous ?

**Options**
- A. Elle reste constante : la solution est déjà saturée
- B. Elle double, car la masse de solide a doublé
- C. Elle augmente proportionnellement à la masse ajoutée
- D. Elle diminue, car le solide ajouté retire des ions de la solution

**Réponse correcte** : A

**Feedback correct**
À saturation, la solution contient déjà la quantité maximale d'ions dissous à cette température. Ajouter du solide ne la change pas ; seul le dépôt augmente.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Aucun mécanisme ne double une concentration saturée : elle est fixée par $K_s$ et reste constante.
- Si C : La concentration est limitée par la saturation ; elle ne croît plus avec la quantité de solide.
- Si D : Du solide ajouté ne retire pas d'ions de la solution saturée.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-etats-saturation-parti-com-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: parti
type: com
misconception: etats-saturation--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans une solution saturée avec solide en excès, laquelle de ces descriptions particulaires est correcte ?

**Options**
- A. Aucun ion ne passe plus du solide à la solution
- B. Seuls les ions de la solution se déplacent, le solide est inerte
- C. Le solide continue à se dissoudre plus vite qu'il ne se reforme
- D. Des ions passent du solide à la solution et inversement, à la même vitesse

**Réponse correcte** : D

**Feedback correct**
À saturation, la vitesse de dissolution du solide est égale à la vitesse de précipitation des ions : c'est un équilibre dynamique, sans variation apparente des concentrations.

**Feedback incorrect**
- Si A : Les échanges continuent en permanence ; ils se compensent, ce qui fixe les concentrations.
- Si B : Le solide échange en permanence des ions avec la solution ; il n'est pas inerte.
- Si C : Si la dissolution était plus rapide que la précipitation, les concentrations augmenteraient, ce qui n'est pas le cas à saturation.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-etats-saturation-parti-ana-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: parti
type: ana
misconception: etats-saturation--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans un bécher contenant une solution saturée et un cristal de sel, on marque au moyen d'un isotope les ions du cristal. Au bout d'une heure, la concentration totale en ions dissous n'a pas changé, mais des ions marqués sont apparus en solution et des ions non marqués se sont incorporés au cristal. Que peut-on en conclure ?

**Options**
- A. Le cristal ne participe plus à l'équilibre
- B. Équilibre dynamique : dissolution et précipitation se compensent
- C. La dissolution s'est arrêtée ; seule la précipitation continue
- D. La solution est insaturée, puisque des ions du cristal passent en solution

**Réponse correcte** : B

**Feedback correct**
Des échanges d'ions dans les deux sens, sans changement de concentration, caractérisent un équilibre dynamique : à saturation, dissolution et précipitation se compensent.

**Feedback incorrect**
- Si A : Le cristal échange des ions avec la solution, puisque des ions marqués sont passés en solution.
- Si B : C'est une bonne réponse.
- Si C : La présence d'ions marqués en solution prouve que la dissolution continue.
- Si D : Une solution insaturée verrait sa concentration augmenter ; ici elle est stable, donc saturée.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-etats-saturation-symbo-app-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans une solution aqueuse exempte de précipité, on mesure à 25 °C $[\ce{Ag+}] = 1{,}0 \times 10^{-5}$ mol/L et $[\ce{Cl-}] = 2{,}0 \times 10^{-5}$ mol/L. On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$. Dans quel état se trouve cette solution ?

**Options**
- A. On ne peut pas savoir
- B. Insaturée
- C. Sursaturée
- D. Saturée

**Réponse correcte** : C

**Feedback correct**
$Q = [\ce{Ag+}][\ce{Cl-}] = 1{,}0\times10^{-5} \times 2{,}0\times10^{-5} = 2{,}0\times10^{-10} > K_s = 1{,}8\times10^{-10}$ : la solution est sursaturée, un précipité va se former.

**Feedback incorrect**
- Si A : Les concentrations et $K_s$ suffisent : il suffit de calculer $Q$.
- Si B : Pour être insaturée, il faudrait $Q < K_s$ ; or $Q = 2{,}0\times10^{-10}$ dépasse $K_s$.
- Si C : C'est une bonne réponse.
- Si D : Saturée suppose $Q = K_s$ : $Q$ est ici un peu plus grand que $K_s$.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---
id: q-etats-saturation-symbo-eva-001
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: etats-saturation--equilibre-statique
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Dans une solution saturée en contact avec du solide, plus rien ne se dissout. » Que répondre ?

**Options**
- A. C'est faux : la dissolution et la précipitation continuent à la même vitesse
- B. C'est vrai : à saturation, tout s'arrête et le solide ne se dissout plus
- C. C'est vrai si on chauffe la solution
- D. C'est faux : la solution n'est pas saturée tant qu'il reste du solide

**Réponse correcte** : A

**Feedback correct**
À saturation, le système est à l'équilibre dynamique : les ions continuent de passer du solide à la solution et inversement, mais les vitesses sont égales, donc les concentrations sont stables.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'équilibre de dissolution est dynamique : rien ne s'arrête, les échanges se compensent.
- Si C : Chauffer déplace l'équilibre (via $K_s$) mais n'arrête rien : la dissolution et la précipitation se poursuivent.
- Si D : Un reste de solide en contact avec la solution est justement la marque d'une solution saturée.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-etats-saturation-symbo-eva-002
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Si le solide ajouté ne se dissout plus, la solution est sursaturée. » Cette affirmation est-elle correcte ?

**Options**
- A. Non : c'est la définition d'une solution insaturée
- B. Oui, mais seulement à haute température
- C. Oui : c'est la définition d'une solution sursaturée, au sens usuel
- D. Non : c'est une solution saturée ; sursaturée signifie $Q > K_s$

**Réponse correcte** : D

**Feedback correct**
Quand le solide ne se dissout plus, la solution est saturée ($Q = K_s$). La solution sursaturée, elle, est un état instable où $Q > K_s$ : le soluté excédentaire précipite jusqu'à retrouver $Q = K_s$.

**Feedback incorrect**
- Si A : Une solution insaturée peut encore dissoudre du solide, ce qui est le contraire de la situation décrite.
- Si B : La température ne change pas la définition des états : seule la valeur de $K_s$ varie.
- Si C : Cette définition est celle d'une solution saturée, non sursaturée.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---
id: q-effet-ion-commun-macro-com-001
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
misconception: effet-ion-commun--augmente-solubilite
date_validation: 2026-11-09
statut: validated
---

**Question**
On sature de chlorure d'argent d'abord de l'eau pure, puis une solution de chlorure de sodium à 0,10 mol/L, à la même température. Comment se comparent les quantités de $\ce{AgCl}$ dissoutes ?

**Options**
- A. Elle est nulle dans la solution de $\ce{NaCl}$
- B. Elle est plus petite dans la solution de $\ce{NaCl}$
- C. Elle est plus grande dans la solution de $\ce{NaCl}$
- D. Elle est identique dans les deux cas

**Réponse correcte** : B

**Feedback correct**
Les ions chlorure apportés par $\ce{NaCl}$ sont un ion commun avec $\ce{AgCl}$ : l'équilibre de dissolution se déplace vers le solide et la solubilité diminue, sans devenir nulle.

**Feedback incorrect**
- Si A : La solubilité diminue mais ne s'annule pas : $[\ce{Ag+}] = K_s/[\ce{Cl-}]$ reste non nul.
- Si B : C'est une bonne réponse.
- Si C : L'ion commun diminue la solubilité : il ne la fait pas augmenter.
- Si D : Les ions $\ce{Cl-}$ déjà présents déplacent l'équilibre de dissolution : la solubilité n'est plus la même qu'en eau pure.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-parti-com-001
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: parti
type: com
misconception: effet-ion-commun--augmente-solubilite
date_validation: 2026-11-09
statut: validated
---

**Question**
Pourquoi l'ajout d'ions $\ce{Cl-}$ (par du $\ce{NaCl}$) diminue-t-il la solubilité de $\ce{AgCl}$ ?

**Options**
- A. Les ions $\ce{Cl-}$ ajoutés réagissent avec l'eau du solvant
- B. Le produit de solubilité $K_s$ diminue quand $[\ce{Cl-}]$ augmente
- C. Le déplacement de l'équilibre vers le solide consomme $\ce{Ag+}$ et $\ce{Cl-}$
- D. Les ions $\ce{Cl-}$ ralentissent la vitesse de dissolution du solide

**Réponse correcte** : C

**Feedback correct**
Conformément au principe de Le Châtelier, une augmentation de $[\ce{Cl-}]$ déplace l'équilibre de dissolution dans le sens qui consomme cet ion, c'est-à-dire vers la formation du solide.

**Feedback incorrect**
- Si A : Les ions chlorure ne réagissent pas avec l'eau : ils sont des ions spectateurs vis-à-vis de l'eau.
- Si B : $K_s$ ne dépend que de la température ; c'est la composition du système qui s'ajuste.
- Si C : C'est une bonne réponse.
- Si D : Il ne s'agit pas d'un effet cinétique : l'équilibre est déplacé, indépendamment de la vitesse de dissolution.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-symbo-app-001
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est la solubilité $s'$ de $\ce{AgCl}$ ($K_s = 1{,}8 \times 10^{-10}$) dans une solution de $\ce{NaCl}$ à 0,10 mol/L, en utilisant l'approximation $[\ce{Cl-}] \approx 0{,}10$ mol/L ?

**Options**
- A. $1{,}8 \times 10^{-9}$ mol/L
- B. $1{,}8 \times 10^{-11}$ mol/L
- C. $1{,}8 \times 10^{-10}$ mol/L
- D. $1{,}3 \times 10^{-5}$ mol/L

**Réponse correcte** : A

**Feedback correct**
$s' = [\ce{Ag+}] = K_s/[\ce{Cl-}] \approx 1{,}8\times10^{-10}/0{,}10 = 1{,}8\times10^{-9}$ mol/L : environ $10^4$ fois moins qu'en eau pure.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : On a divisé $K_s$ par $[\ce{Cl-}]^2$ (comme pour $\ce{AB2}$), alors que $\ce{AgCl}$ est de type $\ce{AB}$.
- Si C : Cette valeur est celle de $K_s$, non de $s'$ : il manque la division par $[\ce{Cl-}]$.
- Si D : Cette valeur est la solubilité dans l'eau pure ($\sqrt{K_s}$), sans prise en compte de l'ion commun.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-symbo-app-002
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
misconception: effet-ion-commun--solubilite-ks-plus-apport
date_validation: 2026-11-09
statut: validated
---

**Question**
Quelle est la solubilité $s'$ de $\ce{BaSO4}$ ($K_s = 1{,}1 \times 10^{-10}$) dans une solution de sulfate de sodium à 0,020 mol/L, en utilisant l'approximation $[\ce{SO4^{2-}}] \approx 0{,}020$ mol/L ?

**Options**
- A. $0{,}020$ mol/L
- B. $1{,}0 \times 10^{-5}$ mol/L
- C. $2{,}8 \times 10^{-9}$ mol/L
- D. $5{,}5 \times 10^{-9}$ mol/L

**Réponse correcte** : D

**Feedback correct**
$s' = [\ce{Ba^{2+}}] = K_s/[\ce{SO4^{2-}}] \approx 1{,}1\times10^{-10}/0{,}020 = 5{,}5\times10^{-9}$ mol/L.

**Feedback incorrect**
- Si A : Cette valeur est la concentration de l'ion commun apporté (0,020 mol/L) : on a additionné $c_0$ et une quantité minuscule, comme si $s' = c_0 + K_s$. La solubilité est la concentration en $\ce{Ba^{2+}}$, soit $K_s/c_0$.
- Si B : Cette valeur est la solubilité en eau pure ($\sqrt{K_s}$), sans prise en compte de l'ion commun.
- Si C : Le sulfate de sodium apporte un seul ion sulfate par unité formulaire : la concentration à utiliser est bien 0,020 mol/L, sans la doubler.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-symbo-ana-001
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
On veut calculer la solubilité $s'$ de $\ce{PbI2}$ ($K_s = 1{,}0 \times 10^{-9}$) dans une solution d'iodure de potassium à $1{,}0 \times 10^{-3}$ mol/L, avec l'approximation $[\ce{I-}] \approx 1{,}0 \times 10^{-3}$ mol/L, ce qui donne $s' = K_s/[\ce{I-}]^2 = 1{,}0 \times 10^{-3}$ mol/L. Cette approximation est-elle valable ?

**Options**
- A. Non, car $s'$ est numériquement supérieure à $K_s$
- B. Non : $2s'$ n'est pas négligeable devant $c_0$
- C. Oui, car $s'$ est inférieure à $c_0$ : l'ion commun reste majoritaire
- D. Oui, car $K_s$ est très petit devant $c_0$

**Réponse correcte** : B

**Feedback correct**
L'approximation exige que l'apport d'ions iodure par $\ce{PbI2}$, soit $2s'$, soit négligeable devant $c_0$. Ici $2s' = 2{,}0\times10^{-3}$ est supérieur à $c_0$ : le résultat est incohérent et il faut résoudre sans approximation.

**Feedback incorrect**
- Si A : Comparer $s'$ à $K_s$ n'a pas de sens : ce sont des grandeurs d'unités différentes.
- Si B : C'est une bonne réponse.
- Si C : La comparaison pertinente est $2s'$ avec $c_0$, car chaque unité formulaire libère deux ions iodure ; $s' < c_0$ ne suffit pas.
- Si D : La petitesse de $K_s$ ne garantit pas la validité : tout dépend de la comparaison avec $c_0$, qui ici est très faible.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-symbo-ana-002
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
On veut calculer la solubilité $s'$ de $\ce{Ag2CrO4}$ ($K_s = 1{,}1 \times 10^{-12}$) dans une solution de chromate de potassium à 0,10 mol/L, avec l'approximation $[\ce{CrO4^{2-}}] \approx 0{,}10$ mol/L. On trouve $[\ce{Ag+}] = \sqrt{K_s/0{,}10} \approx 3{,}3 \times 10^{-6}$ mol/L, donc $s' = [\ce{Ag+}]/2 \approx 1{,}7 \times 10^{-6}$ mol/L. Cette approximation est-elle valable ?

**Options**
- A. Non : $[\ce{Ag+}]$ devrait être égal à $c_0$
- B. Non : $s'$ est supérieure à la solubilité dans l'eau pure
- C. Oui : $s' \approx 1{,}7 \times 10^{-6}$ mol/L est négligeable devant $c_0$
- D. On ne peut pas conclure sans calculer la solubilité dans l'eau pure

**Réponse correcte** : C

**Feedback correct**
Les ions chromate supplémentaires apportés par le sel dissous valent $s' \approx 1{,}7\times10^{-6}$ mol/L, soit moins de 0,01 % de $c_0$ (0,10 mol/L) : l'approximation est excellente.

**Feedback incorrect**
- Si A : $[\ce{Ag+}]$ et $[\ce{CrO4^{2-}}]$ n'ont pas de raison d'être égales : $\ce{Ag2CrO4}$ libère deux ions $\ce{Ag+}$ par ion chromate.
- Si B : La solubilité en présence d'ion commun ($1{,}7\times10^{-6}$) est inférieure à celle en eau pure ($6{,}5\times10^{-5}$ mol/L), non supérieure.
- Si C : C'est une bonne réponse.
- Si D : La validité se vérifie en comparant la quantité d'ion commun libérée par le sel à $c_0$, sans référence à l'eau pure.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-effet-ion-commun-symbo-eva-001
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: effet-ion-commun--augmente-solubilite
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Si l'on ajoute du chlorure de sodium à une solution saturée de chlorure d'argent, la quantité de $\ce{AgCl}$ dissous augmente, puisqu'on ajoute des ions. » Que répondre ?

**Options**
- A. C'est faux : l'équilibre se déplace vers le solide, la solubilité diminue
- B. C'est faux : l'ajout de $\ce{NaCl}$ n'a aucun effet sur la solubilité de $\ce{AgCl}$
- C. C'est correct, car $K_s$ augmente
- D. C'est correct : plus d'ions en solution signifie plus de sel dissous

**Réponse correcte** : A

**Feedback correct**
L'ajout d'ions chlorure, ion commun, rend $Q = [\ce{Ag+}][\ce{Cl-}]$ supérieur à $K_s$ : du $\ce{AgCl}$ précipite jusqu'à retrouver $Q = K_s$, donc la quantité de sel dissous diminue.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'effet est réel : l'ajout d'un ion commun diminue la solubilité.
- Si C : $K_s$ ne dépend que de la température ; il ne varie pas avec l'ajout de $\ce{NaCl}$.
- Si D : Les ions ajoutés sont un ion commun : ils déplacent l'équilibre vers le solide et la solubilité diminue.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---
id: q-table-solubilite-macro-sou-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Dans la table de solubilité du manuel, que signifient les lettres S et I ?

**Options**
- A. S : sel ; I : ion, selon la nature de l'espèce
- B. S : saturé ; I : insaturé, selon l'état de la solution
- C. S : solide ; I : ionique, selon l'état du composé
- D. S : soluble ; I : peu soluble (seuil de 1 g/L)

**Réponse correcte** : D

**Feedback correct**
Une table de solubilité indique, pour chaque couple cation-anion, si le composé est soluble (S, plus de 1 g/L dans l'eau) ou peu soluble (I, moins de 1 g/L).

**Feedback incorrect**
- Si A : Les lettres S et I classent un composé selon sa solubilité.
- Si B : Saturé et insaturé qualifient une solution, non un couple cation-anion.
- Si C : Les lettres décrivent la solubilité du composé dans l'eau, non son état physique.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-macro-com-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
date_validation: 2026-11-09
statut: validated
---

**Question**
Pourquoi une table de solubilité ne remplace-t-elle pas la connaissance de $K_s$ ?

**Options**
- A. $K_s$ ne s'applique qu'aux sels solubles, non aux sels peu solubles
- B. Elle est qualitative : S ou I seulement, sans solubilité exacte ni concentrations
- C. Elle est peu fiable : ses valeurs sont fausses pour la plupart des sels
- D. Elle ne concerne que les sels de sodium et de potassium, solubles par nature

**Réponse correcte** : B

**Feedback correct**
La table donne une information qualitative (soluble ou peu soluble) ; seul $K_s$ permet de calculer des concentrations et de prévoir précisément une précipitation.

**Feedback incorrect**
- Si A : $K_s$ s'applique justement aux sels peu solubles, où l'équilibre de dissolution est limité.
- Si B : C'est une bonne réponse.
- Si C : La table est une synthèse fiable, mais seulement qualitative.
- Si D : La table couvre de nombreux cations et anions, pas seulement le sodium.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-macro-app-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange des solutions de nitrate de baryum $\ce{Ba(NO3)2}$ et de sulfate de potassium $\ce{K2SO4}$. D'après la table de solubilité (les nitrates et les sels de potassium sont solubles ; $\ce{BaSO4}$ est peu soluble), un précipité peut-il se former ?

**Options**
- A. Oui, de $\ce{Ba(NO3)2}$
- B. Non, aucun précipité ne peut se former
- C. Oui, de $\ce{BaSO4}$
- D. Oui, de $\ce{KNO3}$

**Réponse correcte** : C

**Feedback correct**
Les ions $\ce{Ba^{2+}}$ et $\ce{SO4^{2-}}$ forment $\ce{BaSO4}$, classé I : il peut précipiter. $\ce{KNO3}$ est soluble : ses ions restent en solution.

**Feedback incorrect**
- Si A : $\ce{Ba(NO3)2}$ est un nitrate : il est soluble et ne précipite pas.
- Si B : La combinaison $\ce{Ba^{2+}}$ et $\ce{SO4^{2-}}$ est de type I dans la table : un précipité peut se former.
- Si C : C'est une bonne réponse.
- Si D : $\ce{KNO3}$ est un sel de potassium et un nitrate : il est soluble.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-macro-app-002
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange des solutions de nitrate d'argent $\ce{AgNO3}$ et de chlorure de calcium $\ce{CaCl2}$. D'après la table de solubilité (les nitrates sont solubles ; $\ce{AgCl}$ est peu soluble), quel précipité peut se former ?

**Options**
- A. $\ce{AgCl}$
- B. $\ce{Ca(NO3)2}$
- C. Aucun
- D. $\ce{AgNO3}$

**Réponse correcte** : A

**Feedback correct**
Les ions $\ce{Ag+}$ et $\ce{Cl-}$ forment $\ce{AgCl}$, classé I dans la table. $\ce{Ca(NO3)2}$ est un nitrate : il est soluble.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $\ce{Ca(NO3)2}$ est un nitrate, donc soluble : ses ions restent en solution.
- Si C : $\ce{AgCl}$ est classé I : un précipité peut se former.
- Si D : $\ce{AgNO3}$ est un nitrate : il est soluble et ne précipite pas.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-macro-ana-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Trois flacons contiennent chacun une solution incolore de $\ce{NaCl}$, de $\ce{Na2SO4}$ ou de $\ce{NaNO3}$. Le tube X donne un précipité avec $\ce{Ag+}$ mais pas avec $\ce{Ba^{2+}}$ ; le tube Y donne un précipité avec $\ce{Ba^{2+}}$ mais pas avec $\ce{Ag+}$ ; le tube Z ne donne rien. (Dans la table, $\ce{AgCl}$ et $\ce{BaSO4}$ sont de type I ; $\ce{Ag2SO4}$ est soluble.) Quelle attribution est correcte ?

**Options**
- A. X = $\ce{NaCl}$, Y = $\ce{NaNO3}$, Z = $\ce{Na2SO4}$
- B. X = $\ce{Na2SO4}$, Y = $\ce{NaCl}$, Z = $\ce{NaNO3}$
- C. X = $\ce{NaNO3}$, Y = $\ce{NaCl}$, Z = $\ce{Na2SO4}$
- D. X = $\ce{NaCl}$, Y = $\ce{Na2SO4}$, Z = $\ce{NaNO3}$

**Réponse correcte** : D

**Feedback correct**
X précipite avec $\ce{Ag+}$ : c'est $\ce{NaCl}$ (précipité $\ce{AgCl}$). Y précipite avec $\ce{Ba^{2+}}$ : c'est $\ce{Na2SO4}$ (précipité $\ce{BaSO4}$). Z ne précipite avec aucun des deux : c'est $\ce{NaNO3}$.

**Feedback incorrect**
- Si A : Le sulfate précipite avec $\ce{Ba^{2+}}$ : il ne peut pas être le tube Z, qui ne donne rien.
- Si B : Le sulfate précipite avec le baryum (tube Y), non avec l'argent (tube X) puisque $\ce{Ag2SO4}$ est soluble dans l'énoncé.
- Si C : Le nitrate ne donne aucun précipité : il ne peut pas être X ou Y.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-symbo-app-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
On mélange une solution de nitrate de plomb(II) et une solution de sulfate de potassium. D'après la table de solubilité (les nitrates et les sels de potassium sont solubles ; $\ce{PbSO4}$ est peu soluble), quelle est l'équation de la précipitation ?

**Options**
- A. $\ce{2 K+(aq) + SO4^{2-}(aq) -> K2SO4(s)}$
- B. $\ce{Pb^{2+}(aq) + SO4^{2-}(aq) -> PbSO4(s)}$
- C. $\ce{Pb^{2+}(aq) + 2 NO3-(aq) -> Pb(NO3)2(s)}$
- D. $\ce{K+(aq) + NO3-(aq) -> KNO3(s)}$

**Réponse correcte** : B

**Feedback correct**
Seul $\ce{PbSO4}$ est peu soluble : $\ce{Pb^{2+}}$ et $\ce{SO4^{2-}}$ précipitent en proportion 1:1, les ions $\ce{K+}$ et $\ce{NO3-}$ restent spectateurs.

**Feedback incorrect**
- Si A : $\ce{K2SO4}$ est soluble : ses ions restent en solution.
- Si B : C'est une bonne réponse.
- Si C : $\ce{Pb(NO3)2}$ est soluble : il ne précipite pas.
- Si D : $\ce{KNO3}$ est soluble : ses ions restent en solution.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-table-solubilite-symbo-eva-001
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Un composé noté I dans la table de solubilité n'envoie aucun ion dans la solution. » Que répondre ?

**Options**
- A. C'est faux : un composé I est très soluble, donc fortement dissocié
- B. C'est correct, mais seulement à basse température, où la dissolution s'arrête
- C. C'est faux : I signifie peu soluble, donc des ions sont présents en petite quantité
- D. C'est correct : « I » signifie insoluble, donc aucun ion en solution

**Réponse correcte** : C

**Feedback correct**
I signifie « peu soluble » (moins de 1 g/L) et non « strictement insoluble » : tout sel ionique se dissout un peu, et $K_s$, de valeur non nulle, fixe une concentration ionique petite mais réelle à saturation.

**Feedback incorrect**
- Si A : I désigne un composé peu soluble, l'inverse de très soluble.
- Si B : La température modifie $K_s$ mais n'annule jamais la dissolution.
- Si C : C'est une bonne réponse.
- Si D : Aucun sel ionique n'est rigoureusement insoluble : $K_s$ est une constante non nulle.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---
id: q-solubilite-temperature-macro-sou-001
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: sou
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour un sel dont la dissolution est endothermique, comment varie la solubilité lorsque la température augmente ?

**Options**
- A. Elle augmente
- B. Elle passe par un minimum puis augmente
- C. Elle reste constante
- D. Elle diminue

**Réponse correcte** : A

**Feedback correct**
Si la dissolution est endothermique ($\Delta_r H^\circ > 0$), $K_s$ augmente avec $T$ (relation de Van't Hoff) : le sel se dissout davantage à chaud.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Pour une dissolution endothermique, la variation est monotone : la solubilité augmente avec $T$.
- Si C : $K_s$ dépend de la température : la solubilité varie.
- Si D : Une solubilité qui diminue avec $T$ correspond à une dissolution exothermique.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-macro-com-001
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: macro
type: com
misconception: solubilite-temperature--chauffer-dissout-toujours
date_validation: 2026-11-09
statut: validated
---

**Question**
On chauffe de 20 °C à 100 °C une solution saturée d'acétate de calcium $\ce{Ca(CH3COO)2}$, dont la solubilité vaut 34,7 g/100 mL à 20 °C et 29,7 g/100 mL à 100 °C. Qu'observe-t-on ?

**Options**
- A. Le sel se dissout davantage et la solution devient insaturée
- B. Le sel se décompose en espèces gazeuses, l'équilibre disparaît
- C. Rien ne change, car $K_s$ ne dépend pas de la température dans ce cas
- D. Un précipité apparaît : la solubilité diminue quand $T$ augmente

**Réponse correcte** : D

**Feedback correct**
La solubilité passe de 34,7 à 29,7 g/100 mL : l'excès, soit 5,0 g par 100 mL, précipite. La dissolution de $\ce{Ca(CH3COO)2}$ est exothermique : chauffer la fait diminuer.

**Feedback incorrect**
- Si A : Cela suppose que chauffer augmente toujours la solubilité ; or elle diminue ici.
- Si B : L'énoncé ne suggère aucune décomposition : seule la solubilité change.
- Si C : $K_s$, comme toute constante d'équilibre, varie avec la température (relation de Van't Hoff).
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-symbo-app-001
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-11-09
statut: validated
---

**Question**
La dissolution d'un sel a pour enthalpie $\Delta_r H^\circ = +25$ kJ/mol et son produit de solubilité vaut $1{,}0 \times 10^{-5}$ à 298 K. Quelle est la valeur approchée de $K_s$ à 323 K, d'après la relation de Van't Hoff ($R = 8{,}314$ J/(mol·K)) ?

**Options**
- A. $4{,}6 \times 10^{-6}$
- B. $2{,}2 \times 10^{-5}$
- C. $1{,}0 \times 10^{-4}$
- D. $1{,}0 \times 10^{-5}$

**Réponse correcte** : B

**Feedback correct**
$\ln\dfrac{K_s(323)}{K_s(298)} = -\dfrac{\Delta_r H^\circ}{R}\left(\dfrac{1}{323} - \dfrac{1}{298}\right) \approx 0{,}78$, soit un facteur $e^{0{,}78} \approx 2{,}2$ : $K_s(323) \approx 2{,}2 \times 10^{-5}$. La dissolution est endothermique : $K_s$ augmente avec $T$.

**Feedback incorrect**
- Si A : Cette valeur correspond à un facteur inversé (division par 2,2) : $K_s$ diminuerait, ce qui serait le cas d'une dissolution exothermique.
- Si B : C'est une bonne réponse.
- Si C : Un facteur 10 est trop grand : le calcul donne $e^{0{,}78} \approx 2{,}2$.
- Si D : $K_s$ dépend de la température : elle ne reste pas constante.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-symbo-ana-001
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour un sel M, on mesure $K_s = 2{,}0 \times 10^{-5}$ à 25 °C et $K_s = 6{,}0 \times 10^{-5}$ à 60 °C. Que peut-on en déduire ?

**Options**
- A. $\Delta_r H^\circ > 0$ : chauffer une solution saturée peut faire précipiter le sel
- B. $\Delta_r H^\circ < 0$ : refroidir une solution saturée peut faire précipiter le sel
- C. $\Delta_r H^\circ > 0$ : refroidir une solution saturée peut faire précipiter le sel
- D. $\Delta_r H^\circ = 0$ : la température n'influence pas la solubilité

**Réponse correcte** : C

**Feedback correct**
$K_s$ augmente avec $T$ : par la relation de Van't Hoff, $\Delta_r H^\circ > 0$ (environ $+26$ kJ/mol). En refroidissant, $K_s$ diminue : la solution saturée devient sursaturée et le sel précipite.

**Feedback incorrect**
- Si A : Si $\Delta_r H^\circ > 0$, chauffer augmente la solubilité : il n'y a pas de précipité par chauffage.
- Si B : Une dissolution exothermique ferait diminuer $K_s$ quand $T$ augmente, l'inverse de l'observation.
- Si C : C'est une bonne réponse.
- Si D : $K_s$ varie ici d'un facteur 3 : $\Delta_r H^\circ$ n'est pas nul.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-symbo-ana-002
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-11-09
statut: validated
---

**Question**
Pour un sel N, on mesure $K_s = 8{,}0 \times 10^{-7}$ à 10 °C et $K_s = 3{,}0 \times 10^{-7}$ à 50 °C. Que peut-on en déduire ?

**Options**
- A. $\Delta_r H^\circ < 0$ : chauffer une solution saturée de N peut faire précipiter N
- B. $\Delta_r H^\circ > 0$ : refroidir une solution saturée de N peut faire précipiter N
- C. $\Delta_r H^\circ < 0$ : refroidir une solution saturée de N peut faire précipiter N
- D. $\Delta_r H^\circ > 0$ : chauffer une solution saturée de N peut faire précipiter N

**Réponse correcte** : A

**Feedback correct**
$K_s$ diminue quand $T$ augmente : par la relation de Van't Hoff, $\Delta_r H^\circ < 0$ (environ $-19$ kJ/mol). En chauffant, $K_s$ diminue et le sel en excès précipite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le signe de $\Delta_r H^\circ$ est inversé, et le refroidissement augmenterait ici la solubilité.
- Si C : Le signe est bon, mais pas la conséquence : en refroidissant, $K_s$ augmente et le sel se dissout davantage.
- Si D : Le signe de $\Delta_r H^\circ$ est inversé : $K_s$ diminue quand $T$ augmente, donc $\Delta_r H^\circ < 0$.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-symbo-eva-001
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
misconception: solubilite-temperature--chauffer-dissout-toujours
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Chauffer une solution augmente toujours la solubilité d'un sel. » Que répondre ?

**Options**
- A. C'est faux : la température n'a aucune influence sur la solubilité des sels ioniques
- B. C'est correct, mais seulement pour les sels de calcium et de baryum
- C. C'est correct, pour tous les sels ioniques, car dissoudre demande de l'énergie
- D. C'est faux : cela dépend du signe de l'enthalpie de dissolution

**Réponse correcte** : D

**Feedback correct**
La relation de Van't Hoff relie la variation de $K_s$ à $\Delta_r H^\circ$ : la solubilité augmente avec $T$ si la dissolution est endothermique, diminue si elle est exothermique.

**Feedback incorrect**
- Si A : $K_s$ varie avec la température : l'influence est réelle, de signe variable.
- Si B : Le sens de variation dépend de l'enthalpie de dissolution, non de la nature du cation.
- Si C : La règle admet des exceptions, comme $\ce{Ca(CH3COO)2}$, dont la solubilité décroît avec la température.
- Si D : C'est une bonne réponse.

**Référence manuel** : equilibre-chimique-2-temperature

---
id: q-solubilite-temperature-symbo-eva-002
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-11-09
statut: validated
---

**Question**
Un élève affirme : « Pour un sel dont la dissolution est exothermique, refroidir une solution saturée provoque la précipitation du sel. » Que répondre ?

**Options**
- A. C'est faux : la température n'influence pas la solubilité des sels exothermiques
- B. C'est faux : si la dissolution est exothermique, $K_s$ augmente quand $T$ diminue
- C. C'est correct, car refroidir une solution diminue toujours $K_s$
- D. C'est correct : à basse température le sel est toujours moins soluble

**Réponse correcte** : B

**Feedback correct**
Si $\Delta_r H^\circ < 0$, $K_s$ diminue quand $T$ augmente et augmente quand $T$ diminue. En refroidissant, le sel se dissout davantage : aucun précipité ne se forme, c'est le chauffage qui en provoque.

**Feedback incorrect**
- Si A : La température influence $K_s$ pour tous les sels : seul le sens change.
- Si B : C'est une bonne réponse.
- Si C : Refroidir ne diminue pas toujours $K_s$ ; cela dépend du signe de $\Delta_r H^\circ$.
- Si D : C'est l'inverse : à froid, un sel à dissolution exothermique est plus soluble.

**Référence manuel** : equilibre-chimique-2-temperature

---

---
id: q-precipite-symbo-eva-001
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
À $25\ ^\circ\mathrm{C}$, $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$ et $K_s(\ce{Ag2CrO4}) = 1{,}1 \times 10^{-12}$. Un élève affirme : « $K_s$ est plus petit pour $\ce{Ag2CrO4}$, donc ce sel est le moins soluble. » Comment juger cette affirmation ?

**Options**
- A. Correcte : à température égale, le $K_s$ le plus petit désigne toujours le sel le moins soluble
- B. Fausse : les deux sels n'ont pas la même stœchiométrie ; les solubilités valent environ $1{,}3 \times 10^{-5}$ mol/L pour $\ce{AgCl}$ et $6{,}5 \times 10^{-5}$ mol/L pour $\ce{Ag2CrO4}$
- C. Fausse : pour $\ce{AgCl}$, la solubilité vaut $K_s$, soit $1{,}8 \times 10^{-10}$ mol/L, donc $\ce{AgCl}$ est le moins soluble
- D. Fausse : la solubilité ne dépend que de la masse molaire du sel, pas de $K_s$

**Réponse correcte** : B

**Feedback correct**
On ne peut comparer directement les $K_s$ que pour des sels de même formule. Pour $\ce{AgCl}$, $s = \sqrt{K_s} \approx 1{,}3 \times 10^{-5}$ mol/L ; pour $\ce{Ag2CrO4}$, $K_s = 4 s^3$ donne $s \approx 6{,}5 \times 10^{-5}$ mol/L : ce dernier est le plus soluble malgré son $K_s$ plus petit.

**Feedback incorrect**
- Si A : Cette règle ne vaut que pour des sels de même type ($1{:}1$ avec $1{:}1$, par exemple) ; ici les stœchiométries diffèrent.
- Si B : C'est une bonne réponse.
- Si C : Pour $\ce{AgCl}$, $K_s = s^2$, donc $s = \sqrt{K_s}$ et non $K_s$.
- Si D : La solubilité est déterminée par $K_s$ et la stœchiométrie ; la masse molaire sert seulement à la convertir en g/L.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-produit-solubilite-symbo-ana-501
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
$K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$. On mélange des volumes égaux d'une solution de $\ce{AgNO3}$ à $2{,}0 \times 10^{-5}$ mol/L et d'une solution de $\ce{NaCl}$ à $2{,}0 \times 10^{-5}$ mol/L. Que se passe-t-il ?

**Options**
- A. Aucun précipité : le quotient vaut $1{,}0 \times 10^{-10}$, inférieur à $K_s$
- B. Un précipité se forme : le quotient vaut $4{,}0 \times 10^{-10}$, supérieur à $K_s$
- C. Un précipité se forme : les deux concentrations dépassent $\sqrt{K_s}$
- D. Aucun précipité : un précipité n'apparaît que si l'un des ions est en excès

**Réponse correcte** : A

**Feedback correct**
Après mélange, chaque concentration est divisée par $2$, soit $1{,}0 \times 10^{-5}$ mol/L pour $\ce{Ag+}$ et pour $\ce{Cl-}$. Le quotient $Q$ vaut $1{,}0 \times 10^{-10}$, inférieur à $K_s$ : la solution reste limpide.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce calcul oublie la dilution : le volume double lors du mélange, donc les concentrations sont divisées par $2$.
- Si C : Ce n'est pas le critère ; après dilution, les concentrations valent $1{,}0 \times 10^{-5}$ mol/L, inférieures à $\sqrt{K_s} \approx 1{,}3 \times 10^{-5}$ mol/L.
- Si D : Le critère est $Q > K_s$ ; il n'exige pas un excès d'un des ions.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

---
id: q-effet-ion-commun-symbo-sou-501
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est l'effet de l'ajout d'un ion commun sur la solubilité d'un sel peu soluble ?

**Options**
- A. La solubilité diminue
- B. La solubilité augmente
- C. La solubilité ne change pas
- D. La solubilité s'annule

**Réponse correcte** : A

**Feedback correct**
L'ion ajouté déplace l'équilibre de dissolution vers le solide, et la quantité de sel dissous diminue. Le produit de solubilité $K_s$ reste constant.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un ion déjà présent dans l'équilibre favorise la précipitation, pas la dissolution.
- Si C : La concentration de l'ion commun intervient dans l'expression de $K_s$ : la solubilité change.
- Si D : Elle diminue, mais ne devient pas nulle : $K_s$ fixe une valeur non nulle.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---

---
id: q-produit-solubilite-symbo-sou-1101
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'expression du produit de solubilité de l'hydroxyde d'aluminium $\ce{Al(OH)3}$ ?

**Options**
- A. $K_s = [\ce{Al^{3+}}]\,[\ce{HO-}]^3$
- B. $K_s = [\ce{Al^{3+}}]^3\,[\ce{HO-}]$
- C. $K_s = \dfrac{[\ce{Al^{3+}}]\,[\ce{HO-}]^3}{[\ce{Al(OH)3}]}$
- D. $K_s = [\ce{Al^{3+}}] + 3\,[\ce{HO-}]$

**Réponse correcte** : A

**Feedback correct**
Pour $\ce{Al(OH)3(s) <=> Al^{3+} + 3\,HO-}$, $K_s$ est le produit des concentrations des ions, élevées à leurs coefficients.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les exposants sont inversés : ils correspondent aux coefficients, donc $1$ pour $\ce{Al^{3+}}$ et $3$ pour $\ce{HO-}$.
- Si C : Le solide a une activité de $1$ : il n'apparaît pas au dénominateur.
- Si D : L'expression est un produit de concentrations élevées à leurs coefficients, pas une somme.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

---
id: q-produit-solubilite-symbo-app-1101
concept: produit-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans une solution saturée d'iodure de plomb(II) $\ce{PbI2}$, on mesure $[\ce{I-}] = 2{,}4 \times 10^{-3}$ mol/L. Quelle est la valeur de $K_s$ ?

**Options**
- A. $6{,}9 \times 10^{-9}$
- B. $2{,}9 \times 10^{-6}$
- C. $1{,}4 \times 10^{-8}$
- D. $5{,}8 \times 10^{-6}$

**Réponse correcte** : A

**Feedback correct**
$[\ce{Pb^{2+}}] = 1{,}2 \times 10^{-3}$ mol/L, donc $K_s = [\ce{Pb^{2+}}]\,[\ce{I-}]^2$, soit $1{,}2 \times 10^{-3}$ multiplié par $(2{,}4 \times 10^{-3})^2$, donc environ $6{,}9 \times 10^{-9}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat oublie le carré de $[\ce{I-}]$ dans l'expression de $K_s$.
- Si C : Ce résultat prend $[\ce{Pb^{2+}}] = [\ce{I-}]$, alors qu'il vaut la moitié de $[\ce{I-}]$.
- Si D : Ce résultat est $[\ce{I-}]^2$ seul : il faut le multiplier par $[\ce{Pb^{2+}}]$.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

---
id: q-solubilite-symbo-app-1101
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est la solubilité de l'hydroxyde de magnésium $\ce{Mg(OH)2}$, de produit de solubilité $K_s = 5{,}6 \times 10^{-12}$ ?

**Options**
- A. $1{,}1 \times 10^{-4}$ mol/L
- B. $2{,}4 \times 10^{-6}$ mol/L
- C. $1{,}8 \times 10^{-4}$ mol/L
- D. $1{,}4 \times 10^{-12}$ mol/L

**Réponse correcte** : A

**Feedback correct**
Avec $[\ce{Mg^{2+}}] = s$ et $[\ce{HO-}] = 2s$, $K_s = 4\,s^3$, donc $s = (K_s/4)^{1/3} \approx 1{,}1 \times 10^{-4}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat prend la racine carrée de $K_s$, valable pour un sel de type $\ce{AB}$ : ici $K_s = 4\,s^3$.
- Si C : Ce résultat prend la racine cubique de $K_s$ sans diviser par $4$.
- Si D : Ce résultat divise $K_s$ par $4$ sans prendre la racine cubique.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-solubilite-symbo-ana-1101
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
On donne $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$, $K_s(\ce{AgBr}) = 5{,}0 \times 10^{-13}$ et $K_s(\ce{AgI}) = 8{,}5 \times 10^{-17}$ à $25$ °C. Quel est l'ordre de solubilité croissante de ces trois sels ?

**Options**
- A. $\ce{AgI}$ < $\ce{AgBr}$ < $\ce{AgCl}$
- B. $\ce{AgCl}$ < $\ce{AgBr}$ < $\ce{AgI}$
- C. $\ce{AgBr}$ < $\ce{AgCl}$ < $\ce{AgI}$
- D. Les trois sels ont la même solubilité, car ils contiennent tous de l'argent

**Réponse correcte** : A

**Feedback correct**
Les trois sels sont de type $\ce{AB}$, avec $s = \sqrt{K_s}$ : l'ordre des solubilités suit celui des $K_s$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est l'ordre inverse : à type de sel égal, le plus grand $K_s$ correspond au sel le plus soluble.
- Si C : $\ce{AgI}$ a le plus petit $K_s$ : c'est le moins soluble, pas le plus soluble.
- Si D : La solubilité dépend de $K_s$ ; ces trois $K_s$ diffèrent de plusieurs ordres de grandeur.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-solubilite-massique-symbo-app-1101
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
L'hydroxyde de calcium $\ce{Ca(OH)2}$ ($M = 74{,}1$ g/mol) a une solubilité $s = 1{,}25 \times 10^{-2}$ mol/L à $25$ °C. Quelle est sa solubilité massique ?

**Options**
- A. $0{,}93$ g/L
- B. $1{,}7 \times 10^{-4}$ g/L
- C. $0{,}012$ g/L
- D. $3{,}7$ g/L

**Réponse correcte** : A

**Feedback correct**
$S = s \times M = 1{,}25 \times 10^{-2} \times 74{,}1 \approx 0{,}93$ g/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat divise $s$ par $M$ : il faut multiplier $s$ par $M$.
- Si C : Ce résultat garde la valeur de $s$ en changeant seulement l'unité : il faut multiplier par la masse molaire.
- Si D : Ce résultat est quatre fois trop grand : $S = s \times M$ sans autre facteur.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-solubilite-massique-symbo-eva-1101
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Le sel X a une solubilité massique plus grande que le sel Y, donc son produit de solubilité $K_s$ est plus grand. » Que penser de cette affirmation ?

**Options**
- A. Elle n'est pas toujours vraie : la comparaison des $K_s$ dépend aussi des masses molaires et de la formule des sels
- B. Elle est toujours vraie : $K_s$ et solubilité massique varient dans le même sens
- C. Elle est toujours fausse : $K_s$ ne dépend jamais de la solubilité
- D. Elle est vraie si les deux sels sont solubles à plus de $1$ g/L

**Réponse correcte** : A

**Feedback correct**
Il faut passer de $S$ (g/L) à $s$ (mol/L) avec $M$, puis tenir compte de la stœchiométrie du sel pour comparer des $K_s$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une solubilité massique dépend de la masse molaire, et le lien entre $s$ et $K_s$ dépend du type de sel.
- Si C : $K_s$ et $s$ sont liés pour un sel donné, mais le lien dépend de sa formule.
- Si D : Aucune valeur seuil de solubilité ne rend la comparaison automatique.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-precipite-symbo-app-1101
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On mélange une solution de sulfate de cuivre(II) et une solution d'hydroxyde de sodium : un précipité bleu se forme. Quelle équation traduit la précipitation ?

**Options**
- A. $\ce{Cu^{2+}(aq) + 2\,HO-(aq) -> Cu(OH)2(s)}$
- B. $\ce{CuSO4(aq) + 2\,NaOH(aq) -> Cu(OH)2(s) + Na2SO4(aq)}$
- C. $\ce{Na+(aq) + SO4^{2-}(aq) -> Na2SO4(s)}$
- D. $\ce{Cu(s) + 2\,HO-(aq) -> Cu(OH)2(s)}$

**Réponse correcte** : A

**Feedback correct**
Seuls les ions qui s'associent en solide figurent dans l'équation de précipitation ; $\ce{Na+}$ et $\ce{SO4^{2-}}$ restent en solution.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette équation fait figurer les ions spectateurs $\ce{Na+}$ et $\ce{SO4^{2-}}$ sous forme de sels : l'équation ionique de précipitation ne les contient pas.
- Si C : Le sulfate de sodium est soluble : il ne précipite pas.
- Si D : Le cuivre se trouve dans la solution sous forme d'ions $\ce{Cu^{2+}}$, pas de métal solide.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-precipite-symbo-eva-1101
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève écrit l'équation de précipitation du chlorure d'argent : $\ce{Ag+(aq) + NO3-(aq) + Na+(aq) + Cl-(aq) -> AgCl(s) + Na+(aq) + NO3-(aq)}$. Que penser de cette écriture ?

**Options**
- A. Elle est correcte mais alourdie : $\ce{Na+}$ et $\ce{NO3-}$ sont spectateurs et s'omettent de l'équation de précipitation
- B. Elle est fausse : $\ce{NaNO3}$ précipite aussi
- C. Elle est fausse : un précipité ne peut pas se former à partir d'ions
- D. Elle est fausse : les ions spectateurs doivent disparaître de l'état final

**Réponse correcte** : A

**Feedback correct**
L'équation de précipitation se réduit à $\ce{Ag+(aq) + Cl-(aq) -> AgCl(s)}$ : les ions spectateurs ne participent pas.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le nitrate de sodium est soluble : ses ions restent en solution.
- Si C : Un précipité se forme précisément par association d'ions de charges opposées.
- Si D : Les ions spectateurs se retrouvent inchangés avant et après : on les omet seulement de l'équation simplifiée.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-quotient-reactionnel-ks-symbo-sou-1101
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans une solution contenant des ions $\ce{Ag+}$ et $\ce{Cl-}$, que signifie $Q = [\ce{Ag+}][\ce{Cl-}] < K_s(\ce{AgCl})$ ?

**Options**
- A. La solution n'est pas saturée : aucun précipité ne se forme, et du solide présent se dissoudrait
- B. La solution est saturée : le précipité est en équilibre avec les ions
- C. La solution est sursaturée : un précipité va se former
- D. Le $K_s$ a diminué : la température a baissé

**Réponse correcte** : A

**Feedback correct**
Si $Q < K_s$, il y a moins d'ions que l'équilibre n'en autoriserait : la dissolution est favorisée et rien ne précipite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : À la saturation, $Q$ est égal à $K_s$, pas inférieur.
- Si C : La précipitation se produit quand $Q$ dépasse $K_s$, pas quand il lui est inférieur.
- Si D : $K_s$ ne change qu'avec la température et reste une constante de comparaison ; c'est $Q$ qui est plus petit.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---

---
id: q-quotient-reactionnel-ks-symbo-app-1101
concept: quotient-reactionnel-ks
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On mélange $20$ mL de nitrate d'argent à $1{,}0 \times 10^{-3}$ mol/L et $20$ mL de chlorure de sodium à $1{,}0 \times 10^{-3}$ mol/L. Un précipité de $\ce{AgCl}$ ($K_s = 1{,}8 \times 10^{-10}$) se forme-t-il ?

**Options**
- A. Oui : après mélange $Q = 2{,}5 \times 10^{-7}$, supérieur à $K_s$
- B. Non : les solutions de départ sont trop diluées pour précipiter
- C. Non : $Q = 2{,}5 \times 10^{-7}$ est inférieur à $K_s$
- D. Oui : $Q$ est égal à $K_s$, la solution est saturée

**Réponse correcte** : A

**Feedback correct**
Chaque concentration est divisée par $2$ au mélange : $[\ce{Ag+}] = [\ce{Cl-}] = 5{,}0 \times 10^{-4}$ mol/L, donc $Q = 2{,}5 \times 10^{-7} > K_s$ : il précipite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La précipitation dépend du produit des concentrations comparé à $K_s$, pas de la dilution des solutions de départ prise seule.
- Si C : Le nombre $2{,}5 \times 10^{-7}$ est supérieur à $1{,}8 \times 10^{-10}$ : la comparaison est inversée.
- Si D : $Q$ vaut ici environ mille fois $K_s$ : la solution est sursaturée, pas simplement saturée.

**Référence manuel** : equilibre-chimique-2-melange-sans-ion-commun

---

---
id: q-etats-saturation-symbo-app-1101
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans une solution, $[\ce{Ag+}] = 2{,}0 \times 10^{-5}$ mol/L et $[\ce{Cl-}] = 1{,}0 \times 10^{-5}$ mol/L (sans précipité). Sachant que $K_s(\ce{AgCl}) = 1{,}8 \times 10^{-10}$, dans quel état se trouve la solution ?

**Options**
- A. Sursaturée : $Q = 2{,}0 \times 10^{-10}$ est supérieur à $K_s$, la précipitation est possible
- B. Saturée : $Q$ est du même ordre de grandeur que $K_s$
- C. Non saturée : $Q$ est inférieur à $K_s$
- D. Non saturée : il n'y a pas de précipité visible

**Réponse correcte** : A

**Feedback correct**
$Q = 2{,}0 \times 10^{-5} \times 1{,}0 \times 10^{-5} = 2{,}0 \times 10^{-10}$, au-dessus de $K_s$ : la solution est sursaturée, donc instable.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La saturation exige $Q = K_s$ exactement ; ici $Q$ est supérieur à $K_s$.
- Si C : $2{,}0 \times 10^{-10}$ est supérieur à $1{,}8 \times 10^{-10}$ : la comparaison est inversée.
- Si D : L'absence de solide ne suffit pas : une solution peut être sursaturée sans solide, tant qu'aucun germe ne se forme.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-etats-saturation-symbo-com-1101
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Que se passe-t-il quand on ajoute un cristal de sel dans une solution sursaturée de ce sel ?

**Options**
- A. Le sel en excès précipite sur le cristal jusqu'à ce que $Q$ redevienne égal à $K_s$
- B. Le cristal se dissout complètement
- C. Rien ne se produit, car la solution est stable
- D. La solution devient non saturée

**Réponse correcte** : A

**Feedback correct**
Le cristal sert de germe : le solide se dépose jusqu'à ce que la solution soit saturée, avec $Q = K_s$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une solution sursaturée contient déjà plus d'ions que l'équilibre n'en admet : elle ne peut pas dissoudre davantage.
- Si C : Une solution sursaturée est instable : un germe suffit à déclencher la précipitation.
- Si D : La précipitation retire des ions de la solution jusqu'à la saturation, pas au-delà.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-effet-ion-commun-symbo-app-1101
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est la solubilité du bromure d'argent $\ce{AgBr}$ ($K_s = 5{,}0 \times 10^{-13}$) dans une solution de bromure de sodium à $0{,}010$ mol/L ?

**Options**
- A. $5{,}0 \times 10^{-11}$ mol/L
- B. $7{,}1 \times 10^{-7}$ mol/L
- C. $5{,}0 \times 10^{-13}$ mol/L
- D. $0{,}010$ mol/L

**Réponse correcte** : A

**Feedback correct**
Comme $[\ce{Br-}] \approx 0{,}010$ mol/L, $s' = [\ce{Ag+}] = K_s / 0{,}010 = 5{,}0 \times 10^{-11}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur est la solubilité dans l'eau pure ($\sqrt{K_s}$) : elle ignore l'effet de l'ion commun.
- Si C : Cette valeur est $K_s$ lui-même : il faut diviser $K_s$ par la concentration en $\ce{Br-}$.
- Si D : Cette valeur est la concentration en $\ce{Br-}$ apporté par $\ce{NaBr}$, pas la solubilité de $\ce{AgBr}$.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---

---
id: q-effet-ion-commun-symbo-ana-1101
concept: effet-ion-commun
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans laquelle de ces solutions, toutes à $0{,}10$ mol/L, le chlorure d'argent est-il le moins soluble ?

**Options**
- A. Chlorure de sodium $\ce{NaCl}$
- B. Eau pure
- C. Nitrate de sodium $\ce{NaNO3}$
- D. Acide nitrique $\ce{HNO3}$

**Réponse correcte** : A

**Feedback correct**
Seul $\ce{NaCl}$ apporte l'ion $\ce{Cl-}$ commun : il déplace l'équilibre de dissolution vers le solide.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'eau pure ne contient pas d'ion commun : la solubilité y est plus grande.
- Si C : Les ions $\ce{Na+}$ et $\ce{NO3-}$ ne sont pas communs avec $\ce{AgCl}$ : la solubilité ne diminue pas.
- Si D : Les ions $\ce{H3O+}$ et $\ce{NO3-}$ ne sont pas communs avec $\ce{AgCl}$ : pas d'effet d'ion commun.

**Référence manuel** : equilibre-chimique-2-effet-ion-commun

---

---
id: q-table-solubilite-symbo-app-1101
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On mélange des solutions de chlorure de fer(III) $\ce{FeCl3}$ et d'hydroxyde de sodium $\ce{NaOH}$. D'après la table de solubilité, quel solide se forme ?

**Options**
- A. $\ce{Fe(OH)3}$, un hydroxyde insoluble
- B. $\ce{NaCl}$, car le chlorure de sodium est insoluble
- C. $\ce{FeCl3}$, car il se reforme à partir de ses ions
- D. Aucun solide, car le sodium et le fer sont des métaux

**Réponse correcte** : A

**Feedback correct**
Les combinaisons possibles sont $\ce{NaCl}$ (soluble) et $\ce{Fe(OH)3}$ (insoluble) : la table indique que $\ce{Fe(OH)3}$ précipite.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le chlorure de sodium est soluble : ses ions restent dans la solution.
- Si C : Le chlorure de fer(III) est soluble : il ne se reforme pas en solide.
- Si D : La formation d'un précipité dépend de la solubilité des composés possibles, pas du caractère métallique des éléments.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

---
id: q-table-solubilite-symbo-com-1101
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
On mélange des solutions de nitrate d'argent $\ce{AgNO3}$ et de nitrate de sodium $\ce{NaNO3}$. Pourquoi n'obtient-on aucun précipité ?

**Options**
- A. Parce que tous les nitrates sont solubles : aucune association d'ions ne donne un solide
- B. Parce que l'argent ne forme jamais de précipité
- C. Parce que les deux solutions contiennent le même ion nitrate
- D. Parce que les solutions sont trop concentrées

**Réponse correcte** : A

**Feedback correct**
Les seuls composés possibles sont $\ce{AgNO3}$ et $\ce{NaNO3}$, tous deux solubles : les ions restent en solution.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'argent précipite avec les ions chlorure, bromure, iodure, chromate et d'autres anions.
- Si C : Un ion commun ne suffit pas à empêcher la précipitation : c'est la solubilité des composés possibles qui compte.
- Si D : Une concentration élevée favorise au contraire la précipitation lorsque le composé est peu soluble.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

---
id: q-solubilite-temperature-symbo-sou-1101
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour un sel dont la dissolution est exothermique, que devient le produit de solubilité quand la température augmente ?

**Options**
- A. Il diminue : l'élévation de température défavorise la dissolution exothermique
- B. Il augmente, comme pour tout sel
- C. Il reste constant, puisque c'est une constante
- D. Il devient nul au-dessus d'une certaine température

**Réponse correcte** : A

**Feedback correct**
Une élévation de température déplace l'équilibre dans le sens endothermique ; si la dissolution est exothermique, $K_s$ diminue.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le sens de variation dépend du signe de l'enthalpie de dissolution : il augmente seulement pour une dissolution endothermique.
- Si C : $K_s$ est constant à une température donnée ; il varie avec la température.
- Si D : $K_s$ reste positif : la solubilité diminue sans s'annuler.

**Référence manuel** : equilibre-chimique-2-temperature

---

---
id: q-solubilite-temperature-symbo-ana-1101
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour un sel de type $\ce{AB}$, on mesure $K_s = 1{,}0 \times 10^{-8}$ à $20$ °C et $4{,}0 \times 10^{-8}$ à $60$ °C. Que peut-on conclure ?

**Options**
- A. La dissolution est endothermique, et la solubilité double entre $20$ et $60$ °C
- B. La dissolution est exothermique, et la solubilité double entre $20$ et $60$ °C
- C. La dissolution est endothermique, et la solubilité quadruple
- D. La dissolution est exothermique, et la solubilité est divisée par $2$

**Réponse correcte** : A

**Feedback correct**
$K_s$ augmente avec $T$ : dissolution endothermique ; avec $s = \sqrt{K_s}$, $s$ passe de $1{,}0 \times 10^{-4}$ à $2{,}0 \times 10^{-4}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Quand $K_s$ augmente avec la température, la dissolution est endothermique.
- Si C : Pour un sel $\ce{AB}$, $s = \sqrt{K_s}$ : un facteur $4$ sur $K_s$ donne un facteur $2$ sur la solubilité.
- Si D : $K_s$ a augmenté : la solubilité augmente aussi.

**Référence manuel** : equilibre-chimique-2-temperature

---

---
id: q-etats-saturation-symbo-com-1701
concept: etats-saturation
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment peut-on obtenir une solution sursaturée ?

**Options**
- A. En refroidissant lentement, sans agitation, une solution saturée à chaud sans que le solide ne cristallise
- B. En ajoutant un grand excès de solide dans une solution à température constante
- C. En diluant une solution saturée avec de l'eau
- D. En agitant vigoureusement une solution saturée

**Réponse correcte** : A

**Feedback correct**
Une solution sursaturée contient plus de soluté dissous que la saturation ne le permet : état instable, qui cristallise au moindre germe.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un excès de solide non dissous donne une solution saturée avec dépôt, et non sursaturée.
- Si C : La dilution diminue les concentrations : on obtient une solution non saturée.
- Si D : L'agitation favorise la cristallisation ; elle ne produit pas de sursaturation.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-precipite-symbo-app-1701
concept: precipite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle équation décrit la précipitation du bromure d'argent à partir des ions $\ce{Ag+}$ et $\ce{Br-}$ ?

**Options**
- A. $\ce{Ag+(aq) + Br-(aq) -> AgBr(s)}$
- B. $\ce{Ag+(aq) + Br-(aq) -> AgBr(aq)}$
- C. $\ce{Na+(aq) + Br-(aq) -> NaBr(s)}$
- D. $\ce{Ag+(aq) + NO3-(aq) -> AgNO3(s)}$

**Réponse correcte** : A

**Feedback correct**
Les ions $\ce{Ag+}$ et $\ce{Br-}$ s'associent en un solide ionique : $\ce{Ag+(aq) + Br-(aq) -> AgBr(s)}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un précipité est un solide : l'état physique du produit doit être $(s)$.
- Si C : Le bromure de sodium est soluble : les ions $\ce{Na+}$ n'interviennent pas dans le précipité.
- Si D : Le nitrate d'argent est soluble : cette équation ne décrit pas le précipité de bromure d'argent.

**Référence manuel** : equilibre-chimique-2-equilibres-solide-solution

---

---
id: q-solubilite-symbo-app-1701
concept: solubilite
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Le bromure d'argent $\ce{AgBr}$ a un produit de solubilité $K_s = 5{,}0 \times 10^{-13}$ à 25 °C. Quelle est sa solubilité dans l'eau pure ?

**Options**
- A. $7{,}1 \times 10^{-7}$ mol/L
- B. $5{,}0 \times 10^{-13}$ mol/L
- C. $2{,}5 \times 10^{-13}$ mol/L
- D. $7{,}1 \times 10^{-6}$ mol/L

**Réponse correcte** : A

**Feedback correct**
Pour $\ce{AgBr}$, $K_s = s^2$ : $s$ vaut la racine carrée de $5{,}0 \times 10^{-13}$, soit $7{,}1 \times 10^{-7}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur recopie $K_s$ ; pour un sel $\ce{AB}$, la solubilité est la racine carrée de $K_s$.
- Si C : Ce résultat divise $K_s$ par $2$ ; la bonne opération est la racine carrée.
- Si D : Cette valeur est erronée d'un ordre de grandeur : la racine carrée de $5{,}0 \times 10^{-13}$ vaut environ $7{,}1 \times 10^{-7}$.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-solubilite-massique-symbo-app-1701
concept: solubilite-massique
sous-partie: 12B
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Le sulfate de calcium $\ce{CaSO4}$ ($M = 136$ g/mol) a une solubilité $s = 7{,}0 \times 10^{-3}$ mol/L à 25 °C. Quelle est sa solubilité massique ?

**Options**
- A. $0{,}95$ g/L
- B. $7{,}0 \times 10^{-3}$ g/L
- C. $5{,}1 \times 10^{-5}$ g/L
- D. $1{,}9$ g/L

**Réponse correcte** : A

**Feedback correct**
$S$ vaut $s$ multipliée par $M$ : $7{,}0 \times 10^{-3} \times 136$, soit environ $0{,}95$ g/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur recopie la solubilité en mol/L sans la multiplier par la masse molaire.
- Si C : Ce résultat divise la solubilité par la masse molaire au lieu de la multiplier.
- Si D : Ce résultat double la solubilité, alors que $\ce{CaSO4}$ libère un ion de chaque sorte : $S$ vaut $s$ fois $M$.

**Référence manuel** : equilibre-chimique-2-solubilite

---

---
id: q-solubilite-temperature-symbo-app-1701
concept: solubilite-temperature
sous-partie: 12C
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
La dissolution d'un sel est exothermique. On chauffe une solution saturée de ce sel, en contact avec un peu de solide. Que se passe-t-il ?

**Options**
- A. La quantité de solide augmente : une partie du sel précipite
- B. La quantité de solide diminue : le sel se dissout davantage
- C. Rien ne change, car la température n'agit pas sur la solubilité
- D. Le sel se décompose en ses éléments

**Réponse correcte** : A

**Feedback correct**
Chauffer déplace l'équilibre dans le sens endothermique : pour une dissolution exothermique, c'est la précipitation. $K_s$ diminue.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est le comportement d'une dissolution endothermique ; ici, chauffer défavorise la dissolution.
- Si C : La solubilité dépend de la température, via $K_s$.
- Si D : Chauffer modérément déplace l'équilibre de dissolution sans décomposer le sel.

**Référence manuel** : equilibre-chimique-2-temperature

---

---
id: q-table-solubilite-symbo-app-1701
concept: table-solubilite
sous-partie: 12A
chapitre: equilibre-chimique-2
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
D'après la table de solubilité usuelle, les hydroxydes sont insolubles, sauf ceux des alcalins. Que se passe-t-il quand on mélange une solution de nitrate de magnésium $\ce{Mg(NO3)2}$ et une solution d'hydroxyde de sodium $\ce{NaOH}$ ?

**Options**
- A. Il se forme un précipité d'hydroxyde de magnésium $\ce{Mg(OH)2}$
- B. Il se forme un précipité de nitrate de sodium $\ce{NaNO3}$
- C. Il ne se passe rien, car les deux solutions sont limpides
- D. Il se forme un précipité d'hydroxyde de sodium $\ce{NaOH}$

**Réponse correcte** : A

**Feedback correct**
Les ions $\ce{Mg^{2+}}$ et $\ce{OH-}$ forment $\ce{Mg(OH)2}$, insoluble ; $\ce{Na+}$ et $\ce{NO3-}$ restent en solution.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les nitrates sont solubles : $\ce{NaNO3}$ reste dissous.
- Si C : Deux solutions limpides peuvent former un précipité : $\ce{Mg(OH)2}$ est insoluble.
- Si D : L'hydroxyde de sodium est soluble, comme tous les hydroxydes d'alcalins.

**Référence manuel** : equilibre-chimique-2-produit-solubilite

---

