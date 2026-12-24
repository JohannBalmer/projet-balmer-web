# Banque de questions validées — Chapitre 07
# Introduction aux équilibres acido-basiques
# Slug : acido-basiques-intro

_Projet-Balmer / Balmer-Cloud — Généré le 2026-09-20_
_Sous-parties 7A (Arrhenius, Brønsted-Lowry, couple, autoprotolyse : 23 questions), 7B (force, pH, pOH, milieu : 26), 7C (neutralisation, conductivité, indicateurs : 19) et 7D (métaux, carbonates, oxydes : 12), soit 80 questions obligatoires minimum, relues et validées par l'enseignant le 2026-09-21. Six « super questions » (champ `outils:`, Charte §6.2bis) suivent en fin de fichier, validées le 2026-09-21 (86 questions au total). Voir `matrice-concepts-acido-basiques-intro.md` pour la cible complète._

---

<!-- LÉGENDE
Niveau R1 : macro = macroscopique | parti = particulaire | symbo = symbolique
Type      : 1 = identification | 2 = application directe | 3 = transfert
Statut    : validated | to_fix
-->

---

<!-- ============================================================ -->
<!-- SOUS-PARTIE 7A                                               -->
<!-- ============================================================ -->

---

<!-- ============================================================ -->
<!-- CONCEPT : acide-base-arrhenius — Acide et base (Arrhenius)   -->
<!-- 6 questions obligatoires : macro·T1, parti·T1, parti·T2×2    -->
<!-- (●², misconception h-dans-la-formule-egal-acide), symbo·T1,  -->
<!-- symbo·T2                                                     -->
<!-- ============================================================ -->

---
id: q-acide-base-arrhenius-macro-ana-001
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève affirme : « un acide est une substance qui pique, et une base est une substance au toucher savonneux ». Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. Toute substance qui pique est un acide d'Arrhenius, qu'elle libère ou non des ions $\ce{H+}$ en solution aqueuse
- B. Ce sont des impressions sensorielles réelles, mais elles ne constituent pas une définition chimique
- C. Une définition chimique peut se limiter à une sensation perçue au contact, à condition que tout le monde la ressente de la même façon
- D. Une définition chimique décrit ce qui est libéré ou échangé entre les espèces, par exemple des ions $\ce{H+}$ ou $\ce{OH-}$ chez Arrhenius

**Réponse correcte** : B,D

**Feedback correct**
Le caractère piquant et le toucher savonneux sont des observations sensorielles réelles, mais pas une définition chimique (B). Une définition chimique décrit ce qui est libéré ou échangé entre les espèces : des ions $\ce{H+}$ ou $\ce{OH-}$ selon Arrhenius, des protons selon Brønsted-Lowry (D).

**Feedback incorrect**
- Si A : Le caractère piquant est une sensation, pas ce qui définit un acide. Un acide d'Arrhenius se définit par la libération d'ions $\ce{H+}$ en solution aqueuse, pas par l'effet ressenti au contact.
- Si B : C'est une des réponses correctes.
- Si C : Même partagée par tous, une sensation ne dit rien de ce qui se passe entre les espèces chimiques. Une définition chimique porte sur ce qui est libéré ou échangé, pas sur l'impression ressentie.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-acides-bases

---
id: q-acide-base-arrhenius-parti-com-001
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, que se passe-t-il lorsque le chlorure d'hydrogène $\ce{HCl}$ est dissous dans l'eau, selon la définition d'Arrhenius ?

**Options**
- A. Chaque molécule $\ce{HCl}$ libère un ion $\ce{OH-}$, ce qui rend la solution acide
- B. Les molécules $\ce{HCl}$ restent intactes et se dispersent simplement entre les molécules d'eau
- C. Chaque molécule $\ce{HCl}$ libère un ion $\ce{H+}$ et un ion $\ce{Cl-}$ ; l'ion $\ce{H+}$ se lie aussitôt à une molécule d'eau pour former $\ce{H3O+}$
- D. Chaque molécule $\ce{HCl}$ cède un électron à une molécule d'eau

**Réponse correcte** : C

**Feedback correct**
Un acide d'Arrhenius libère des ions $\ce{H+}$ en solution aqueuse : $\ce{HCl -> H+ + Cl-}$. Comme les ions $\ce{H+}$ ne restent jamais libres en solution, ils se lient immédiatement à une molécule d'eau pour former l'ion hydronium $\ce{H3O+}$.

**Feedback incorrect**
- Si A : Ce sont les bases d'Arrhenius qui libèrent des ions $\ce{OH-}$. $\ce{HCl}$ est un acide : il libère un ion $\ce{H+}$, pas un ion $\ce{OH-}$.
- Si B : Selon Arrhenius, un acide libère des ions $\ce{H+}$ en solution aqueuse : les molécules $\ce{HCl}$ ne restent donc pas intactes. Elles se séparent en $\ce{H+}$ et $\ce{Cl-}$.
- Si C : C'est la bonne réponse.
- Si D : Ce qui est libéré est un ion $\ce{H+}$, le noyau de l'atome d'hydrogène, et non un électron. Les échanges d'électrons caractérisent les réactions d'oxydo-réduction.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acide-base-arrhenius-parti-ana-001
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: arrhenius--h-dans-la-formule-egal-acide
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, lesquelles de ces espèces libèrent, lorsqu'elles sont dissoutes dans l'eau, des ions $\ce{H+}$ ou des ions $\ce{OH-}$ (c'est-à-dire sont des acides ou des bases d'Arrhenius) ?

**Options**
- A. $\ce{Ca(OH)2}$
- B. $\ce{CH4}$
- C. $\ce{HBr}$
- D. $\ce{NaCl}$

**Réponse correcte** : A,C

**Feedback correct**
$\ce{HBr}$ libère des ions $\ce{H+}$ ($\ce{HBr -> H+ + Br-}$) et $\ce{Ca(OH)2}$ des ions $\ce{OH-}$ ($\ce{Ca(OH)2 -> Ca^{2+} + 2 OH-}$) : ce sont respectivement un acide et une base d'Arrhenius. Ce qui compte est ce que l'espèce libère dans l'eau, pas les atomes qui figurent dans sa formule.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : $\ce{CH4}$ contient des atomes d'hydrogène, mais ne libère aucun ion $\ce{H+}$ dans l'eau. Avoir des atomes $\ce{H}$ dans sa formule ne suffit pas à faire un acide d'Arrhenius.
- Si C : C'est une des réponses correctes.
- Si D : $\ce{NaCl}$ se dissocie dans l'eau en ions $\ce{Na+}$ et $\ce{Cl-}$, mais ne libère ni $\ce{H+}$ ni $\ce{OH-}$ : ce n'est ni un acide ni une base d'Arrhenius.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acide-base-arrhenius-parti-ana-002
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: arrhenius--h-dans-la-formule-egal-acide
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, lesquelles de ces espèces libèrent, lorsqu'elles sont dissoutes dans l'eau, des ions $\ce{H+}$ ou des ions $\ce{OH-}$ (c'est-à-dire sont des acides ou des bases d'Arrhenius) ?

**Options**
- A. $\ce{HNO3}$
- B. $\ce{C6H12O6}$ (glucose)
- C. $\ce{CH3OH}$ (méthanol)
- D. $\ce{KOH}$

**Réponse correcte** : A,D

**Feedback correct**
$\ce{HNO3}$ libère des ions $\ce{H+}$ ($\ce{HNO3 -> H+ + NO3-}$) et $\ce{KOH}$ des ions $\ce{OH-}$ ($\ce{KOH -> K+ + OH-}$) : ce sont un acide et une base d'Arrhenius. Ni le nombre d'atomes d'hydrogène ni la présence d'un groupe $\ce{OH}$ dans la formule ne suffisent : c'est la libération d'ions en solution aqueuse qui définit un acide ou une base d'Arrhenius.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Le glucose contient de nombreux atomes d'hydrogène, mais ne libère aucun ion $\ce{H+}$ dans l'eau. Des atomes $\ce{H}$ dans la formule ne font pas un acide d'Arrhenius.
- Si C : Dans $\ce{CH3OH}$, le groupe $\ce{OH}$ est lié au carbone et n'est pas libéré sous forme d'ion $\ce{OH-}$ dans l'eau. Ce n'est pas un hydroxyde comme $\ce{KOH}$, donc pas une base d'Arrhenius.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acide-base-arrhenius-symbo-ana-001
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces équations représentent correctement la libération d'ions par une base d'Arrhenius en solution aqueuse ?

**Options**
- A. $\ce{HBr (aq) -> H+ (aq) + Br- (aq)}$
- B. $\ce{Ca(OH)2 (aq) -> Ca^{2+} (aq) + 2 OH- (aq)}$
- C. $\ce{KOH (aq) -> K+ (aq) + OH- (aq)}$
- D. $\ce{Ca(OH)2 (aq) -> Ca^{2+} (aq) + OH- (aq)}$

**Réponse correcte** : B,C

**Feedback correct**
Une base d'Arrhenius libère des ions $\ce{OH-}$ en solution aqueuse. Dans $\ce{KOH}$ et $\ce{Ca(OH)2}$, ces ions sont déjà présents dans le composé ionique : un par ion $\ce{K+}$, deux par ion $\ce{Ca^{2+}}$, de sorte que les charges sont conservées dans chaque équation.

**Feedback incorrect**
- Si A : Cette équation représente la libération d'un ion $\ce{H+}$ : c'est celle d'un acide d'Arrhenius, pas d'une base.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : La charge n'est pas conservée : le membre de gauche est neutre, alors que celui de droite porte une charge totale de +1. Pour compenser les deux charges positives de $\ce{Ca^{2+}}$, il faut deux ions $\ce{OH-}$.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acide-base-arrhenius-symbo-ana-002
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Selon Arrhenius, l'acide sulfurique $\ce{H2SO4}$ libère ses protons en deux étapes. Lesquelles de ces équations décrivent correctement ces étapes ?

**Options**
- A. $\ce{H2SO4 -> H+ + HSO4-}$
- B. $\ce{H2SO4 -> H+ + SO4^{2-}}$
- C. $\ce{HSO4- <=> H+ + SO4^{2-}}$
- D. $\ce{HSO4- <=> 2 H+ + SO4^{2-}}$

**Réponse correcte** : A,C

**Feedback correct**
Une molécule $\ce{H2SO4}$ libère d'abord un proton pour donner $\ce{HSO4-}$ (A). L'ion $\ce{HSO4-}$ peut ensuite en libérer un second, pour donner $\ce{SO4^{2-}}$ (C) : c'est pourquoi $\ce{H2SO4}$ est un acide diprotique. Dans chaque équation, les atomes et les charges sont conservés.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : La charge n'est pas conservée : elle est nulle à gauche, mais vaut −1 à droite (+1 pour $\ce{H+}$, −2 pour $\ce{SO4^{2-}}$). Un seul proton est libéré à chaque étape : il faut passer par $\ce{HSO4-}$.
- Si C : C'est une des réponses correctes.
- Si D : $\ce{HSO4-}$ ne contient qu'un seul atome d'hydrogène : il ne peut libérer qu'un proton, pas deux. Cette équation ne conserve ni les atomes ni les charges.

**Référence manuel** : acido-basiques-intro-arrhenius

---

<!-- ============================================================ -->
<!-- CONCEPT : acide-base-bronsted-lowry — Acide et base (B-L)    -->
<!-- 8 questions obligatoires : parti·T1×2 (●², misconception     -->
<!-- proton-confondu-electron), parti·T2×2 (●², base-prise-pour-  -->
<!-- acide), parti·T3×2 (●², melange-modeles), symbo·T1, symbo·T2-->
<!-- ============================================================ -->

---
id: q-acide-base-bronsted-lowry-parti-ana-001
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--proton-confondu-electron
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, lesquelles de ces affirmations décrivent correctement ce qui se passe lors d'une réaction acido-basique selon Brønsted-Lowry ?

**Options**
- A. Un proton $\ce{H+}$ passe de l'acide vers la base
- B. Un électron passe de l'acide vers la base, comme dans une réaction d'oxydo-réduction
- C. L'espèce transférée est le noyau de l'atome d'hydrogène, sans aucun électron
- D. Un ion $\ce{OH-}$ passe de la base vers l'acide

**Réponse correcte** : A,C

**Feedback correct**
Selon Brønsted-Lowry, une réaction acido-basique est un transfert de proton de l'acide vers la base (A). Ce proton est le noyau de l'atome d'hydrogène : ce qui reste de l'atome quand il a perdu son électron (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Ce sont les réactions d'oxydo-réduction qui échangent des électrons. Dans une réaction acido-basique, l'espèce échangée est un proton, qui ne porte aucun électron.
- Si C : C'est une des réponses correctes.
- Si D : Ce qui est transféré est un proton $\ce{H+}$, non un ion $\ce{OH-}$. Il va de plus de l'acide vers la base, et non de la base vers l'acide.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-parti-ana-002
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--proton-confondu-electron
date_validation: 2026-09-21
statut: validated
---

**Question**
Lors de la réaction $\ce{HCl + H2O -> Cl- + H3O+}$, lesquelles de ces descriptions à l'échelle particulaire sont correctes ?

**Options**
- A. La molécule $\ce{HCl}$ cède un proton à une molécule d'eau
- B. La molécule $\ce{HCl}$ cède un électron à une molécule d'eau
- C. La molécule d'eau cède un ion $\ce{OH-}$ à la molécule $\ce{HCl}$
- D. Le proton est accepté par un doublet non liant de l'atome d'oxygène de l'eau

**Réponse correcte** : A,D

**Feedback correct**
La molécule $\ce{HCl}$ cède un proton (A) : c'est l'acide. L'eau, qui joue le rôle de base, accepte ce proton sur un doublet non liant de son atome d'oxygène (D), ce qui forme $\ce{H3O+}$ et laisse $\ce{Cl-}$.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Aucun électron n'est transféré à l'eau : $\ce{HCl}$ cède un proton, c'est-à-dire un $\ce{H+}$ sans électron. Les échanges d'électrons caractérisent l'oxydo-réduction.
- Si C : L'eau ne cède pas d'ion $\ce{OH-}$ : la formule $\ce{H3O+}$ montre qu'elle a gagné un $\ce{H+}$, et non qu'elle a perdu un groupe.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-parti-ana-003
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--base-prise-pour-acide
date_validation: 2026-09-21
statut: validated
---

**Question**
Dans le sens direct de la réaction $\ce{NH3 + H2O <=> NH4+ + OH-}$, lesquelles de ces affirmations sont correctes selon Brønsted-Lowry ?

**Options**
- A. $\ce{NH3}$ est un acide, car sa formule contient de l'hydrogène
- B. $\ce{NH3}$ est une base : il accepte un proton
- C. $\ce{H2O}$ est un acide : elle cède un proton
- D. $\ce{H2O}$ est une base : elle accepte un proton

**Réponse correcte** : B,C

**Feedback correct**
$\ce{NH3}$ devient $\ce{NH4+}$ : il gagne un $\ce{H+}$, donc il accepte un proton et se comporte comme une base (B). L'eau devient $\ce{OH-}$ : elle perd un $\ce{H+}$, donc elle cède un proton et se comporte comme un acide (C).

**Feedback incorrect**
- Si A : Ce n'est pas la présence d'hydrogène qui fait un acide, mais la capacité à céder un proton. Ici $\ce{NH3}$ en accepte un pour former $\ce{NH4+}$ : c'est une base.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Les rôles sont inversés : l'eau devient $\ce{OH-}$, elle a donc perdu un $\ce{H+}$. Une espèce qui cède un proton est un acide.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-parti-ana-004
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--base-prise-pour-acide
date_validation: 2026-09-21
statut: validated
---

**Question**
Dans le sens direct de la réaction $\ce{CO3^{2-} + H2O <=> HCO3- + OH-}$, lesquelles de ces affirmations sont correctes selon Brønsted-Lowry ?

**Options**
- A. $\ce{CO3^{2-}}$ est un acide : il cède un proton à l'eau
- B. $\ce{CO3^{2-}}$ est une base : il accepte un proton
- C. $\ce{H2O}$ est une base : elle accepte un proton de $\ce{CO3^{2-}}$
- D. $\ce{H2O}$ est un acide : elle cède un proton

**Réponse correcte** : B,D

**Feedback correct**
$\ce{CO3^{2-}}$ devient $\ce{HCO3-}$ : il gagne un $\ce{H+}$, donc il accepte un proton et se comporte comme une base (B). L'eau devient $\ce{OH-}$ : elle perd un $\ce{H+}$, donc elle cède un proton et se comporte comme un acide (D).

**Feedback incorrect**
- Si A : $\ce{CO3^{2-}}$ ne contient aucun atome d'hydrogène : il n'a aucun proton à céder. Il en gagne au contraire un pour donner $\ce{HCO3-}$, ce qui en fait une base.
- Si B : C'est une des réponses correctes.
- Si C : L'eau ne peut pas accepter de proton ici : elle se transforme en $\ce{OH-}$, ce qui signifie qu'elle en perd un. C'est $\ce{CO3^{2-}}$ qui en gagne un.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-parti-ana-005
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--melange-modeles
date_validation: 2026-09-21
statut: validated
---

**Question**
L'ammoniac $\ce{NH3}$ ne contient aucun ion $\ce{OH-}$, mais son atome d'azote porte un doublet non liant. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. $\ce{NH3}$ est une base de Brønsted-Lowry : son doublet non liant peut accepter un proton
- B. $\ce{NH3}$ n'est pas une base, car une base doit contenir des ions $\ce{OH-}$
- C. $\ce{NH3}$ est une base d'Arrhenius, car il rend la solution basique
- D. Toute base d'Arrhenius est aussi une base de Brønsted-Lowry, car la première théorie est un cas particulier de la seconde

**Réponse correcte** : A,D

**Feedback correct**
$\ce{NH3}$ peut accepter un proton grâce à son doublet non liant : c'est une base de Brønsted-Lowry (A), sans contenir d'ion $\ce{OH-}$. La théorie d'Arrhenius étant un cas particulier de celle de Brønsted-Lowry, toute base d'Arrhenius (comme $\ce{OH-}$) est aussi une base de Brønsted-Lowry (D) ; l'inverse est faux.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Exiger la présence d'ions $\ce{OH-}$ est la contrainte de la définition d'Arrhenius. Dans la théorie de Brønsted-Lowry, toute espèce capable d'accepter un proton est une base, ce que permet un doublet non liant.
- Si C : Une base d'Arrhenius libère des ions $\ce{OH-}$ en solution aqueuse, ce que $\ce{NH3}$ ne fait pas directement. Que la solution soit basique ne suffit pas : $\ce{NH3}$ est une base de Brønsted-Lowry, pas d'Arrhenius.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-parti-ana-006
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: bronsted-lowry--melange-modeles
date_validation: 2026-09-21
statut: validated
---

**Question**
L'ion phosphate $\ce{PO4^{3-}}$ ne contient aucun ion $\ce{OH-}$, mais ses atomes d'oxygène portent des doublets non liants. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. $\ce{PO4^{3-}}$ n'est pas une base de Brønsted-Lowry, car cette théorie exige aussi la libération d'ions $\ce{OH-}$
- B. $\ce{PO4^{3-}}$ n'est pas une base d'Arrhenius, car il ne libère pas d'ions $\ce{OH-}$
- C. $\ce{PO4^{3-}}$ est une base de Brønsted-Lowry, car il peut accepter un proton
- D. Les deux théories désignent toujours les mêmes espèces comme des bases

**Réponse correcte** : B,C

**Feedback correct**
Ne libérant pas d'ion $\ce{OH-}$, $\ce{PO4^{3-}}$ n'est pas une base d'Arrhenius (B). Il peut en revanche accepter un proton sur un doublet non liant : c'est une base de Brønsted-Lowry (C), théorie plus générale que celle d'Arrhenius.

**Feedback incorrect**
- Si A : La théorie de Brønsted-Lowry n'exige pas la libération d'ions $\ce{OH-}$ : elle demande seulement de pouvoir accepter un proton. C'est la définition d'Arrhenius qui exige des ions $\ce{OH-}$.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Les deux théories ne désignent pas les mêmes bases : celle de Brønsted-Lowry est plus large. Des espèces comme $\ce{NH3}$ ou $\ce{PO4^{3-}}$ sont des bases de Brønsted-Lowry sans être des bases d'Arrhenius.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-symbo-com-001
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
Dans l'équation générale $\ce{AH + B- -> A- + BH}$ d'une réaction acido-basique de Brønsted-Lowry, laquelle de ces descriptions est correcte ?

**Options**
- A. $\ce{B-}$ cède un proton à $\ce{AH}$ : $\ce{B-}$ est l'acide et $\ce{AH}$ est la base
- B. $\ce{A-}$ est l'acide et $\ce{BH}$ est la base, car ce sont les produits de la réaction
- C. $\ce{AH}$ cède un proton à $\ce{B-}$ : $\ce{AH}$ est l'acide et $\ce{B-}$ est la base
- D. $\ce{AH}$ cède un électron à $\ce{B-}$, comme dans une réaction d'oxydo-réduction

**Réponse correcte** : C

**Feedback correct**
Dans $\ce{AH + B- -> A- + BH}$, l'espèce $\ce{AH}$ perd un $\ce{H+}$ pour devenir $\ce{A-}$, tandis que $\ce{B-}$ en gagne un pour devenir $\ce{BH}$. $\ce{AH}$, qui cède un proton, est donc l'acide ; $\ce{B-}$, qui l'accepte, est la base.

**Feedback incorrect**
- Si A : Les rôles sont inversés : $\ce{AH}$ se transforme en $\ce{A-}$, donc il perd un $\ce{H+}$. L'espèce qui cède le proton est l'acide.
- Si B : L'acide et la base qui réagissent sont les réactifs. Les espèces $\ce{A-}$ et $\ce{BH}$ sont les espèces conjuguées qui se forment à partir d'eux.
- Si C : C'est la bonne réponse.
- Si D : Ce qui passe de $\ce{AH}$ à $\ce{B-}$ est un proton $\ce{H+}$, pas un électron : une réaction acido-basique n'est pas une réaction d'oxydo-réduction.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-symbo-app-001
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Laquelle de ces équations représente la réaction de l'ion fluorure $\ce{F-}$, agissant comme base de Brønsted-Lowry, avec l'eau ?

**Options**
- A. $\ce{F- + H2O <=> HF + H3O+}$
- B. $\ce{HF + OH- <=> F- + H2O}$
- C. $\ce{F- -> F + e-}$
- D. $\ce{F- + H2O <=> HF + OH-}$

**Réponse correcte** : D

**Feedback correct**
En tant que base, $\ce{F-}$ accepte un proton de l'eau et devient $\ce{HF}$ ; l'eau, qui cède ce proton, devient $\ce{OH-}$ : $\ce{F- + H2O <=> HF + OH-}$. Les atomes et les charges sont conservés de part et d'autre.

**Feedback incorrect**
- Si A : La charge n'est pas conservée : elle vaut −1 à gauche et +1 à droite. Si $\ce{F-}$ gagne un $\ce{H+}$, l'eau qui le perd devient $\ce{OH-}$, et non $\ce{H3O+}$.
- Si B : Dans cette équation, $\ce{F-}$ est un produit et non un réactif : elle décrit la réaction inverse, où $\ce{HF}$ cède un proton à $\ce{OH-}$. Elle ne représente pas l'action de $\ce{F-}$ sur l'eau.
- Si C : Cette équation représente la perte d'un électron, c'est-à-dire une oxydation. Une base de Brønsted-Lowry accepte un proton, elle ne cède pas d'électron.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

<!-- ============================================================ -->
<!-- CONCEPT : couple-acide-base — Couple acide/base conjugué     -->
<!-- 7 questions obligatoires : parti·T1×2 (●², misconception     -->
<!-- paire-ion-positif-negatif), parti·T2, symbo·T1, symbo·T2×2   -->
<!-- (●², conjugue-ecart-plus-dun-proton), symbo·T3               -->
<!-- ============================================================ -->

---
id: q-couple-acide-base-parti-com-001
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
misconception: couple-acide-base--paire-ion-positif-negatif
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, laquelle de ces descriptions caractérise le couple acide/base conjugué $\ce{CH3COOH}/\ce{CH3COO-}$ ?

**Options**
- A. Ce sont un cation et un anion, associés par une liaison ionique
- B. Les deux espèces ont la même structure, à un proton près : l'acide possède un $\ce{H+}$ de plus que sa base conjuguée
- C. Les deux espèces diffèrent d'un électron : l'acide en possède un de plus
- D. La base est formée à partir de l'acide par perte d'un ion $\ce{OH-}$

**Réponse correcte** : B

**Feedback correct**
Les deux espèces d'un couple conjugué ont la même structure, à un proton près : $\ce{CH3COOH}$ possède un $\ce{H+}$ de plus que $\ce{CH3COO-}$. Ici l'acide est une molécule neutre et sa base conjuguée un anion, ce qui montre qu'un couple n'est pas une paire d'ions.

**Feedback incorrect**
- Si A : Un couple acide/base n'est pas une paire cation/anion : $\ce{CH3COOH}$ est une molécule neutre. Ce qui relie les deux espèces est un proton, non une liaison ionique.
- Si B : C'est la bonne réponse.
- Si C : L'acide et sa base conjuguée diffèrent d'un proton $\ce{H+}$, pas d'un électron. Le lien entre les deux espèces est un transfert de proton.
- Si D : Passer de l'acide à sa base conjuguée, c'est perdre un proton $\ce{H+}$, et non un ion $\ce{OH-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-parti-com-002
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
misconception: couple-acide-base--paire-ion-positif-negatif
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, laquelle de ces affirmations sur le couple $\ce{NH4+}/\ce{NH3}$ est correcte ?

**Options**
- A. $\ce{NH4+}$ et $\ce{NH3}$ ne diffèrent que par un proton : $\ce{NH3}$ possède un doublet non liant qui peut accepter un $\ce{H+}$ pour redonner $\ce{NH4+}$
- B. Un couple acide/base est toujours formé d'un ion positif et d'un ion négatif, comme $\ce{NH4+}$ et $\ce{Cl-}$
- C. $\ce{NH4+}$ et $\ce{NH3}$ diffèrent d'un électron : $\ce{NH4+}$ en possède un de moins
- D. $\ce{NH4+}$ et $\ce{NH3}$ forment un couple parce qu'elles contiennent toutes deux de l'azote et de l'hydrogène

**Réponse correcte** : A

**Feedback correct**
$\ce{NH4+}$ possède un $\ce{H+}$ de plus que $\ce{NH3}$. En cédant ce proton, l'acide $\ce{NH4+}$ donne sa base conjuguée $\ce{NH3}$, dont le doublet non liant peut le réaccepter. Ici l'acide est un cation et la base une molécule neutre : un couple n'est pas une paire ion positif/ion négatif.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Un couple n'est pas formé d'un ion positif et d'un ion négatif : $\ce{NH4+}$ et $\ce{Cl-}$ n'échangent aucun proton entre eux et ne forment pas de couple. Dans $\ce{NH4+}/\ce{NH3}$, la base est une molécule neutre.
- Si C : L'acide et sa base conjuguée diffèrent d'un proton $\ce{H+}$, pas d'un électron.
- Si D : Partager les mêmes éléments ne suffit pas : deux espèces forment un couple conjugué lorsqu'elles ne diffèrent que d'un proton $\ce{H+}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-parti-ana-001
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lors du transfert d'un proton entre $\ce{HCl}$ et $\ce{H2O}$ ($\ce{HCl + H2O -> Cl- + H3O+}$), lesquelles de ces associations sont correctes ?

**Options**
- A. $\ce{H3O+}$ est la base conjuguée de $\ce{H2O}$
- B. $\ce{Cl-}$ est l'acide conjugué de $\ce{H2O}$
- C. $\ce{Cl-}$ est la base conjuguée de $\ce{HCl}$
- D. $\ce{H3O+}$ est l'acide conjugué de $\ce{H2O}$

**Réponse correcte** : C,D

**Feedback correct**
$\ce{HCl}$ a cédé un proton : $\ce{Cl-}$ est sa base conjuguée (C), ce qui forme le couple $\ce{HCl}/\ce{Cl-}$. $\ce{H2O}$ a accepté un proton : $\ce{H3O+}$ est son acide conjugué (D), ce qui forme le couple $\ce{H3O+}/\ce{H2O}$.

**Feedback incorrect**
- Si A : $\ce{H3O+}$ possède un $\ce{H+}$ de plus que $\ce{H2O}$ : c'est son acide conjugué, pas sa base conjuguée. Une base conjuguée se forme par perte d'un proton.
- Si B : $\ce{Cl-}$ et $\ce{H2O}$ ne diffèrent pas d'un simple proton : ils ne forment pas un couple. $\ce{Cl-}$ est la base conjuguée de $\ce{HCl}$.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-symbo-ana-001
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces paires sont des couples acide/base conjugué, notés dans l'ordre acide/base ?

**Options**
- A. $\ce{NH4+}/\ce{NH3}$
- B. $\ce{H3O+}/\ce{H2O}$
- C. $\ce{HCl}/\ce{H2O}$
- D. $\ce{NH3}/\ce{OH-}$

**Réponse correcte** : A,B

**Feedback correct**
Un couple associe un acide et sa base conjuguée, qui ne diffèrent que d'un proton, avec l'acide noté en premier. C'est le cas de $\ce{NH4+}/\ce{NH3}$ et de $\ce{H3O+}/\ce{H2O}$.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $\ce{HCl}$ et $\ce{H2O}$ sont deux réactifs qui échangent un proton : ce ne sont pas deux espèces conjuguées. Le couple de $\ce{HCl}$ est $\ce{HCl}/\ce{Cl-}$.
- Si D : $\ce{NH3}$ et $\ce{OH-}$ sont deux bases, et non un acide et sa base conjuguée : elles ne diffèrent pas d'un simple proton. Les couples respectifs sont $\ce{NH4+}/\ce{NH3}$ et $\ce{H2O}/\ce{OH-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-symbo-app-001
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
misconception: couple-acide-base--conjugue-ecart-plus-dun-proton
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel est l'acide conjugué de l'ion sulfate $\ce{SO4^{2-}}$ ?

**Options**
- A. $\ce{HSO4-}$
- B. $\ce{H2SO4}$
- C. $\ce{HSO3-}$
- D. $\ce{SO4^{3-}}$

**Réponse correcte** : A

**Feedback correct**
L'acide conjugué d'une base est l'espèce formée lorsque cette base accepte un proton : $\ce{SO4^{2-} + H+ -> HSO4-}$. Le couple est $\ce{HSO4-}/\ce{SO4^{2-}}$, avec un seul $\ce{H+}$ d'écart.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : $\ce{H2SO4}$ possède deux $\ce{H+}$ de plus que $\ce{SO4^{2-}}$ : c'est l'acide conjugué de $\ce{HSO4-}$, pas de $\ce{SO4^{2-}}$. Deux espèces conjuguées ne diffèrent que d'un seul proton.
- Si C : $\ce{HSO3-}$ contient un atome d'oxygène de moins que $\ce{SO4^{2-}}$ : ce n'est pas la même espèce plus un proton. L'acide conjugué de $\ce{SO4^{2-}}$ comporte les mêmes atomes, plus un $\ce{H+}$.
- Si D : Accepter un proton rend la charge plus positive, non plus négative : l'acide conjugué de $\ce{SO4^{2-}}$ a une charge de −1.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-symbo-app-002
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
misconception: couple-acide-base--conjugue-ecart-plus-dun-proton
date_validation: 2026-09-21
statut: validated
---

**Question**
Quelle est la base conjuguée de l'acide phosphorique $\ce{H3PO4}$ ?

**Options**
- A. $\ce{PO4^{3-}}$
- B. $\ce{HPO4^{2-}}$
- C. $\ce{H4PO4+}$
- D. $\ce{H2PO4-}$

**Réponse correcte** : D

**Feedback correct**
La base conjuguée d'un acide est l'espèce formée lorsque cet acide cède un proton : $\ce{H3PO4 -> H2PO4- + H+}$. Le couple est $\ce{H3PO4}/\ce{H2PO4-}$, avec un seul $\ce{H+}$ d'écart.

**Feedback incorrect**
- Si A : $\ce{PO4^{3-}}$ a perdu trois protons par rapport à $\ce{H3PO4}$ : c'est la base conjuguée de $\ce{HPO4^{2-}}$. Une base conjuguée ne diffère de son acide que d'un seul proton.
- Si B : $\ce{HPO4^{2-}}$ a perdu deux protons par rapport à $\ce{H3PO4}$ : c'est la base conjuguée de $\ce{H2PO4-}$, pas de $\ce{H3PO4}$.
- Si C : $\ce{H4PO4+}$ possède un proton de plus que $\ce{H3PO4}$ : ce serait son acide conjugué, non sa base conjuguée. Une base conjuguée se forme par perte d'un proton.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-symbo-ana-002
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
L'ion hydrogénosulfure $\ce{HS-}$ peut agir à la fois comme acide et comme base. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. $\ce{H2S}$ et $\ce{S^{2-}}$ forment un couple acide/base conjugué
- B. Une espèce ne peut appartenir qu'à un seul couple acide/base
- C. Dans le couple $\ce{H2S}/\ce{HS-}$, $\ce{HS-}$ joue le rôle de base
- D. Dans le couple $\ce{HS-}/\ce{S^{2-}}$, $\ce{HS-}$ joue le rôle d'acide

**Réponse correcte** : C,D

**Feedback correct**
$\ce{HS-}$ peut accepter un proton pour donner $\ce{H2S}$ : il est alors la base du couple $\ce{H2S}/\ce{HS-}$ (C). Il peut aussi en céder un pour donner $\ce{S^{2-}}$ : il est alors l'acide du couple $\ce{HS-}/\ce{S^{2-}}$ (D). Une espèce amphotère appartient donc à deux couples.

**Feedback incorrect**
- Si A : $\ce{H2S}$ et $\ce{S^{2-}}$ diffèrent de deux protons : ils ne forment pas un couple conjugué. Ils sont reliés par $\ce{HS-}$, qui forme un couple avec chacun d'eux.
- Si B : Une espèce amphotère appartient à deux couples : elle joue le rôle de base dans l'un et d'acide dans l'autre, comme $\ce{HS-}$ ici.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

<!-- ============================================================ -->
<!-- CONCEPT : autoprotolyse-eau — Autoprotolyse de l'eau         -->
<!-- 2 questions obligatoires : parti·T1, symbo·T1                -->
<!-- ============================================================ -->

---
id: q-autoprotolyse-eau-parti-com-001
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, que se passe-t-il dans l'eau pure ?

**Options**
- A. Elle ne contient que des molécules $\ce{H2O}$ intactes : aucun ion n'y est présent
- B. Deux molécules d'eau échangent un proton : l'une le cède (acide), l'autre l'accepte (base), ce qui forme des ions $\ce{H3O+}$ et $\ce{OH-}$
- C. Seuls des ions $\ce{H3O+}$ se forment, ce qui rend l'eau pure légèrement acide
- D. Les molécules d'eau se décomposent en dihydrogène et en dioxygène

**Réponse correcte** : B

**Feedback correct**
Lors de l'autoprotolyse de l'eau, une molécule d'eau cède un proton à une autre : $\ce{H2O + H2O <=> H3O+ + OH-}$. L'eau agit à la fois comme acide et comme base : on dit qu'elle est amphotère.

**Feedback incorrect**
- Si A : L'eau pure contient en réalité des ions : l'autoprotolyse forme en petite quantité des ions $\ce{H3O+}$ et $\ce{OH-}$.
- Si B : C'est la bonne réponse.
- Si C : L'autoprotolyse forme des ions $\ce{OH-}$ en même temps que des ions $\ce{H3O+}$ : la réaction produit les deux, et un seul type d'ion ne peut pas se former sans l'autre.
- Si D : La décomposition de l'eau en $\ce{H2}$ et $\ce{O2}$ est celle de l'électrolyse, qui exige un apport d'énergie électrique. L'autoprotolyse est un simple échange de protons entre molécules d'eau.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-autoprotolyse-eau-symbo-com-001
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
Laquelle de ces équations représente l'autoprotolyse de l'eau ?

**Options**
- A. $\ce{2 H2O <=> 2 H2 + O2}$
- B. $\ce{H2O + H2O <=> H3O+ + H3O+}$
- C. $\ce{H2O + H2O <=> H3O+ + OH}$
- D. $\ce{H2O + H2O <=> H3O+ + OH-}$

**Réponse correcte** : D

**Feedback correct**
Dans l'autoprotolyse, une molécule d'eau cède un proton à une autre : la première devient $\ce{OH-}$, la seconde $\ce{H3O+}$. Les atomes et les charges sont conservés, et la double flèche traduit un équilibre.

**Feedback incorrect**
- Si A : Cette équation représente la décomposition de l'eau en dihydrogène et en dioxygène, et non un échange de proton entre molécules d'eau.
- Si B : La charge n'est pas conservée : elle est nulle à gauche et vaut +2 à droite. Une molécule d'eau qui cède un proton ne forme pas $\ce{H3O+}$ : elle devient $\ce{OH-}$.
- Si C : La charge n'est pas conservée : elle est nulle à gauche et vaut +1 à droite. Une molécule d'eau qui perd un proton devient l'ion $\ce{OH-}$ (charge −1), et non un groupe $\ce{OH}$ neutre.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

<!-- ============================================================ -->
<!-- SOUS-PARTIE 7B                                               -->
<!-- ============================================================ -->

---

<!-- ============================================================ -->
<!-- CONCEPT : force-acide-base — Force des acides et des bases   -->
<!-- 9 questions obligatoires : macro·T1×2 (●², force-vs-         -->
<!-- concentration), parti·T1×2 (●², acide-faible-totalement-     -->
<!-- ionise), parti·T2, symbo·T1, symbo·T2, symbo·T3×2 (●²,       -->
<!-- diprotique-plus-fort / hydroxyde-pris-pour-faible)           -->
<!-- ============================================================ -->

---
id: q-autoprotolyse-eau-parti-com-002
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-11-01
statut: validated
---

**Question**
Pourquoi dit-on que l'eau est une espèce amphotère ?

**Options**
- A. Parce qu'elle peut passer de l'état solide à l'état gazeux en passant par l'état liquide
- B. Parce qu'une molécule d'eau peut céder ou accepter un proton, selon son partenaire
- C. Parce qu'elle dissout aussi bien les acides que les bases
- D. Parce que sa formule contient deux atomes d'hydrogène pour un atome d'oxygène

**Réponse correcte** : B

**Feedback correct**
Une molécule d'eau peut jouer le rôle d'acide (elle cède un proton $\ce{H+}$) ou celui de base (elle en accepte un). Dans l'autoprotolyse, les deux rôles sont tenus par deux molécules d'eau : on dit que l'eau est amphotère.

**Feedback incorrect**
- Si A : Les changements d'état ne concernent pas les propriétés acido-basiques. Amphotère décrit une espèce capable d'être acide ou base, selon le partenaire.
- Si B : C'est la bonne réponse.
- Si C : Dissoudre des acides et des bases est le rôle d'un solvant. Être amphotère signifie que l'espèce elle-même peut céder ou capter un proton.
- Si D : La composition $\ce{H2O}$ ne définit pas le caractère amphotère : c'est la capacité à céder ou à capter un proton qui le définit.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-autoprotolyse-eau-symbo-com-002
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-11-01
statut: validated
---

**Question**
Dans l'équation $\ce{H2O + H2O <=> H3O+ + OH-}$, quel rôle joue la molécule d'eau qui devient $\ce{OH-}$ ?

**Options**
- A. Celui de base : elle capte un proton
- B. Aucun : l'eau est neutre, donc elle ne participe pas à l'échange
- C. Celui d'oxydant : elle capte un électron
- D. Celui d'acide : elle cède un proton

**Réponse correcte** : D

**Feedback correct**
En devenant $\ce{OH-}$, la molécule a perdu un proton $\ce{H+}$ : elle se comporte comme un acide. L'autre molécule d'eau capte ce proton et devient $\ce{H3O+}$ : elle joue le rôle de base.

**Feedback incorrect**
- Si A : C'est le contraire : capter un proton ferait passer de $\ce{H2O}$ à $\ce{H3O+}$, pas à $\ce{OH-}$.
- Si B : Une espèce de charge nulle peut très bien échanger un proton : c'est exactement ce que font les deux molécules d'eau ici.
- Si C : Aucun électron n'est échangé : il s'agit d'un transfert de proton $\ce{H+}$, pas d'une réaction d'oxydoréduction.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-autoprotolyse-eau-symbo-com-003
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-11-01
statut: validated
---

**Question**
Parmi ces équations, laquelle décrit l'autoprotolyse de l'eau, c'est-à-dire un échange réversible de proton entre deux molécules d'eau ?

**Options**
- A. $\ce{2 H2O <=> H2 + H2O2}$
- B. $\ce{H2O + H2O -> H3O+ + OH-}$
- C. $\ce{H2O + H2O <=> H3O+ + OH-}$
- D. $\ce{H2O + H2O <=> H3O+ + O^2-}$

**Réponse correcte** : C

**Feedback correct**
Une molécule d'eau cède un proton (elle devient $\ce{OH-}$) et l'autre le capte (elle devient $\ce{H3O+}$). La double flèche indique un équilibre : la réaction se produit dans les deux sens.

**Feedback incorrect**
- Si A : Les atomes sont conservés, mais cette équation décrit une autre transformation : aucun proton n'est échangé, il s'agit d'une oxydoréduction.
- Si B : Les espèces sont les bonnes, mais la flèche simple décrit une réaction totale. L'autoprotolyse est un équilibre : $\ce{H3O+}$ et $\ce{OH-}$ se recombinent en eau.
- Si C : C'est la bonne réponse.
- Si D : La charge n'est pas conservée (0 à gauche, −1 à droite). Une molécule d'eau qui cède un proton devient $\ce{OH-}$, pas $\ce{O^2-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-autoprotolyse-eau-parti-com-003
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-11-01
statut: validated
---

**Question**
Dans l'eau pure à 25 °C, que peut-on dire des ions $\ce{H3O+}$ et $\ce{OH-}$ ?

**Options**
- A. Il y en a autant des deux sortes, soit $10^{-7}\ \text{mol/L}$ de chacun
- B. Il n'y en a aucun : l'eau pure ne contient que des molécules $\ce{H2O}$
- C. Il y a davantage d'ions $\ce{OH-}$, puisque l'eau est une base
- D. Il y a davantage d'ions $\ce{H3O+}$, puisque l'eau est un acide

**Réponse correcte** : A

**Feedback correct**
Chaque autoprotolyse forme un ion $\ce{H3O+}$ et un ion $\ce{OH-}$ en même temps : leurs quantités sont égales, $10^{-7}\ \text{mol/L}$ chacun à 25 °C. C'est pourquoi l'eau pure est neutre.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : L'autoprotolyse forme sans cesse de petites quantités d'ions : l'eau pure n'est pas faite que de molécules $\ce{H2O}$.
- Si C : L'eau est à la fois acide et base. Chaque autoprotolyse forme un $\ce{OH-}$ pour un $\ce{H3O+}$ : aucun des deux ne l'emporte.
- Si D : L'eau est à la fois acide et base. Chaque autoprotolyse forme un $\ce{H3O+}$ pour un $\ce{OH-}$ : aucun des deux ne l'emporte.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-force-acide-base-macro-ana-001
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: force-acide-base--force-vs-concentration
date_validation: 2026-09-21
statut: validated
---

**Question**
On prépare deux solutions : A, de l'acide chlorhydrique $\ce{HCl}$ à 0,001 mol/L (pH mesuré : 3,0), et B, de l'acide acétique $\ce{CH3COOH}$ à 1 mol/L (pH mesuré : 2,4). Un élève affirme que « l'acide acétique est un acide plus fort que l'acide chlorhydrique, puisque le pH de B est plus bas ». Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Un pH plus bas prouve toujours que l'acide dissous est plus fort
- B. Le pH de B est plus bas parce que B est beaucoup plus concentrée que A, et non parce que l'acide acétique est plus fort
- C. Pour comparer la force de deux acides, il faut comparer des solutions de même concentration
- D. $\ce{HCl}$ à 0,001 mol/L est un acide faible, car la solution est très diluée

**Réponse correcte** : B,C

**Feedback correct**
La force d'un acide est sa tendance à céder un proton à l'eau : elle ne dépend pas de la quantité d'acide dissous. Ici B est 1000 fois plus concentrée que A, ce qui explique son pH plus bas (B). Pour comparer des forces, on compare donc des solutions de même concentration (C), où l'acide fort $\ce{HCl}$ donne davantage d'ions que l'acide faible $\ce{CH3COOH}$.

**Feedback incorrect**
- Si A : Le pH dépend de la concentration de la solution autant que de la force de l'acide : une solution concentrée d'acide faible peut avoir un pH plus bas qu'une solution diluée d'acide fort. Le pH seul ne permet donc pas de comparer des forces.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Fort et faible ne signifient pas concentré et dilué : $\ce{HCl}$ reste un acide fort à toute concentration, sa dissociation dans l'eau est totale. La dilution change la concentration en ions, pas la force de l'acide.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-macro-ana-002
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: force-acide-base--force-vs-concentration
date_validation: 2026-09-21
statut: validated
---

**Question**
On dispose de deux solutions : A, d'acide nitrique $\ce{HNO3}$ à 0,001 mol/L, et B, d'acide formique $\ce{HCOOH}$ à 1 mol/L. Dans un montage de conductivité, l'ampoule brille davantage avec B qu'avec A. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. B conduit mieux parce qu'elle contient davantage d'ions par litre, ce qui ne prouve pas que $\ce{HCOOH}$ soit un acide plus fort que $\ce{HNO3}$
- B. L'ampoule brille plus avec B, donc $\ce{HCOOH}$ est un acide plus fort que $\ce{HNO3}$
- C. Un acide fort conduit toujours mieux qu'un acide faible, quelles que soient les concentrations
- D. $\ce{HNO3}$ reste un acide fort à 0,001 mol/L, même si sa solution conduit moins bien que B

**Réponse correcte** : A,D

**Feedback correct**
L'ampoule renseigne sur la quantité d'ions par litre, qui dépend de la concentration autant que de la force de l'acide (A). $\ce{HNO3}$ est un acide fort : sa dissociation est totale à toute concentration, même lorsque sa solution est diluée et conduit moins bien qu'une solution concentrée d'acide faible (D).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : La conductivité mesure la quantité d'ions par litre, pas la force. B est 1000 fois plus concentrée que A : elle peut contenir plus d'ions même si $\ce{HCOOH}$ ne cède qu'une petite fraction de ses protons.
- Si C : Ce n'est vrai qu'à concentration égale : un acide fort produit alors plus d'ions qu'un acide faible. Avec des concentrations très différentes, la comparaison n'est plus valable.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-parti-ana-001
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: force-acide-base--acide-faible-totalement-ionise
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, on observe une solution d'acide acétique $\ce{CH3COOH}$ à 0,1 mol/L. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Des molécules $\ce{CH3COOH}$ et des ions $\ce{CH3COO-}$ coexistent en solution
- B. Aucune molécule $\ce{CH3COOH}$ ne subsiste : elles ont toutes cédé leur proton à l'eau
- C. Environ 98,7 molécules sur 100 n'ont pas cédé leur proton
- D. Environ la moitié des molécules ont cédé leur proton

**Réponse correcte** : A,C

**Feedback correct**
$\ce{CH3COOH}$ est un acide faible : sa dissociation est partielle. À 0,1 mol/L, seules 1,3 % des molécules ont cédé leur proton, si bien que $\ce{CH3COOH}$ et $\ce{CH3COO-}$ coexistent (A) et qu'environ 98,7 molécules sur 100 restent intactes (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Ce serait le cas d'un acide fort, dont aucune molécule $\ce{AH}$ ne subsiste. Un acide faible ne cède pas tous ses protons : $\ce{CH3COOH}$ n'en cède que 1,3 % à cette concentration.
- Si C : C'est une des réponses correctes.
- Si D : Seules 1,3 % des molécules ont cédé leur proton, et non la moitié. Même pour un acide faible, la fraction dissociée est ici très petite.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-parti-ana-002
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: force-acide-base--acide-faible-totalement-ionise
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, on observe une solution d'acide formique $\ce{HCOOH}$ à 0,1 mol/L, dont le pourcentage de dissociation est de 4,1 %. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Aucune molécule $\ce{HCOOH}$ ne subsiste : tout est sous forme d'ions $\ce{HCOO-}$ et $\ce{H3O+}$
- B. Des molécules $\ce{HCOOH}$ et des ions $\ce{HCOO-}$ coexistent en solution
- C. Environ 4 molécules sur 100 n'ont pas cédé leur proton, les autres sont dissociées
- D. Environ 96 molécules sur 100 n'ont pas cédé leur proton

**Réponse correcte** : B,D

**Feedback correct**
$\ce{HCOOH}$ est un acide faible : à 0,1 mol/L, 4,1 % seulement des molécules cèdent leur proton, si bien que $\ce{HCOOH}$ et $\ce{HCOO-}$ coexistent (B) et qu'environ 96 molécules sur 100 restent intactes (D).

**Feedback incorrect**
- Si A : Aucune molécule $\ce{AH}$ ne subsiste seulement pour un acide fort. $\ce{HCOOH}$ est un acide faible : la plupart de ses molécules gardent leur proton.
- Si B : C'est une des réponses correctes.
- Si C : C'est l'inverse : 4,1 % des molécules ont cédé leur proton, et 95,9 % restent intactes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-parti-app-001
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On dispose de 20 000 particules de $\ce{CH3COOH}$ et de 20 000 particules de $\ce{HCOOH}$, chacun en solution à 0,1 mol/L. Le pourcentage de dissociation est de 1,3 % pour $\ce{CH3COOH}$ et de 4,1 % pour $\ce{HCOOH}$. Combien de particules ont cédé leur proton dans chaque cas, et quel est l'acide le plus fort ?

**Options**
- A. $\ce{CH3COOH}$ : 260 ; $\ce{HCOOH}$ : 820 ; les deux acides ont la même force, car ce sont tous deux des acides faibles
- B. $\ce{CH3COOH}$ : 19 740 ; $\ce{HCOOH}$ : 19 180 ; le plus fort est $\ce{HCOOH}$
- C. $\ce{CH3COOH}$ : 260 ; $\ce{HCOOH}$ : 820 ; le plus fort est $\ce{HCOOH}$
- D. $\ce{CH3COOH}$ : 2 600 ; $\ce{HCOOH}$ : 8 200 ; le plus fort est $\ce{HCOOH}$

**Réponse correcte** : C

**Feedback correct**
1,3 % de 20 000 particules, soit 260, ont cédé leur proton pour $\ce{CH3COOH}$ ; 4,1 % de 20 000 particules, soit 820, pour $\ce{HCOOH}$. L'acide le plus fort est celui dont la fraction de particules dissociées est la plus grande : ici $\ce{HCOOH}$.

**Feedback incorrect**
- Si A : Deux acides faibles n'ont pas forcément la même force : plus la fraction de particules ayant cédé leur proton est grande, plus l'acide est fort. Ici 4,1 % pour $\ce{HCOOH}$ contre 1,3 % pour $\ce{CH3COOH}$.
- Si B : Ces nombres sont ceux des particules qui n'ont PAS cédé leur proton (98,7 % et 95,9 %). La question porte sur celles qui l'ont cédé : 1,3 % et 4,1 %.
- Si C : C'est la bonne réponse.
- Si D : Le calcul est faux d'un facteur 10 : 1,3 % de 20 000 vaut 260, et 4,1 % de 20 000 vaut 820.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-symbo-ana-001
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces écritures sont cohérentes, c'est-à-dire que le type de flèche correspond à la proportion de molécules d'acide restantes indiquée ?

**Options**
- A. $\ce{HNO3 + H2O <=> NO3- + H3O+}$ — 0 % de $\ce{HNO3}$ restant
- B. $\ce{NH4+ + H2O -> NH3 + H3O+}$ — 99,992 % de $\ce{NH4+}$ restant
- C. $\ce{HCOOH + H2O <=> HCOO- + H3O+}$ — 95,9 % de $\ce{HCOOH}$ restant
- D. $\ce{HCl + H2O -> Cl- + H3O+}$ — 0 % de $\ce{HCl}$ restant

**Réponse correcte** : C,D

**Feedback correct**
La flèche simple traduit une réaction totale : aucune molécule d'acide ne subsiste (0 % restant), comme pour $\ce{HCl}$ (D). La double flèche traduit un équilibre où l'acide et sa base conjuguée coexistent, comme pour $\ce{HCOOH}$ avec 95,9 % restant (C).

**Feedback incorrect**
- Si A : Si 0 % de $\ce{HNO3}$ subsiste, la réaction est totale : elle s'écrit avec une flèche simple, car $\ce{HNO3}$ est un acide fort.
- Si B : Avec 99,992 % de $\ce{NH4+}$ restant, la réaction est très partielle : elle s'écrit avec une double flèche, car $\ce{NH4+}$ est un acide faible. Une flèche simple traduirait une réaction totale.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-symbo-ana-002
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: force-acide-base--acide-faible-totalement-ionise
date_validation: 2026-09-21
statut: validated
---

**Question**
Parmi ces équations, lesquelles décrivent correctement ce qui se passe dans l'eau ?

**Options**
- A. $\ce{HCl + H2O -> Cl- + H3O+}$
- B. $\ce{Cl- + H2O -> HCl + OH-}$
- C. $\ce{HCOOH + H2O <=> HCOO- + H3O+}$
- D. $\ce{CH3COOH + H2O -> CH3COO- + H3O+}$

**Réponse correcte** : A,C

**Feedback correct**
$\ce{HCl}$ est un acide fort : sa réaction avec l'eau est totale, avec une flèche simple (A). $\ce{HCOOH}$ est un acide faible : sa réaction est partielle, avec une double flèche (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : $\ce{Cl-}$ est la base conjuguée d'un acide fort : c'est une base négligeable, sans tendance à capter un proton à l'eau. Cette réaction n'a pas lieu.
- Si C : C'est une des réponses correctes.
- Si D : $\ce{CH3COOH}$ est un acide faible (1,3 % de dissociation à 0,1 mol/L) : sa réaction avec l'eau est partielle et s'écrit avec une double flèche. Une flèche simple traduirait une réaction totale.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-symbo-ana-003
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: force-acide-base--diprotique-plus-fort
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève affirme que $\ce{H3PO4}$ est un acide plus fort que $\ce{HNO3}$, « car il peut céder trois protons alors que $\ce{HNO3}$ n'en cède qu'un ». Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Plus une molécule peut céder de protons, plus l'acide est fort
- B. La force d'un acide mesure sa tendance à céder un proton à l'eau, et non le nombre de protons qu'il peut céder
- C. La base conjuguée de $\ce{H3PO4}$ est plus faible que celle de $\ce{HNO3}$
- D. $\ce{HNO3}$ est un acide fort et $\ce{H3PO4}$ un acide faible : $\ce{HNO3}$ est le plus fort des deux

**Réponse correcte** : B,D

**Feedback correct**
La force d'un acide se mesure à sa tendance à céder un proton à l'eau, non au nombre de protons qu'il peut céder (B). $\ce{HNO3}$ cède son proton en totalité : c'est un acide fort ; $\ce{H3PO4}$, bien que triprotique, n'en cède qu'une fraction : c'est un acide faible (D).

**Feedback incorrect**
- Si A : Le nombre de protons cédables n'entre pas dans la force : $\ce{H3PO4}$ peut céder trois protons, mais chacun est cédé difficilement, alors que $\ce{HNO3}$ cède son unique proton en totalité.
- Si B : C'est une des réponses correctes.
- Si C : La force d'un acide et celle de sa base conjuguée varient en sens opposé : $\ce{HNO3}$, acide fort, a une base conjuguée négligeable, alors que $\ce{H3PO4}$, acide faible, a une base conjuguée $\ce{H2PO4-}$ très faible mais plus forte que $\ce{NO3-}$.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-force

---
id: q-force-acide-base-symbo-ana-004
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: force-acide-base--hydroxyde-pris-pour-faible
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève affirme que « $\ce{KOH}$ et $\ce{NH3}$ sont tous deux des bases faibles ». Lesquelles de ces affirmations sont correctes ?

**Options**
- A. $\ce{KOH}$ libère en totalité ses ions $\ce{OH-}$ en solution aqueuse : c'est une base forte
- B. $\ce{KOH}$ est une base faible, car il ne contient qu'un seul ion $\ce{OH-}$ par unité formulaire
- C. $\ce{NH3}$ est une base faible : à 0,1 mol/L, seules 1,3 % des molécules captent un proton à l'eau
- D. L'acide conjugué de $\ce{NH3}$, l'ion $\ce{NH4+}$, est un acide négligeable

**Réponse correcte** : A,C

**Feedback correct**
$\ce{KOH}$ est un hydroxyde métallique : il libère en totalité l'ion $\ce{OH-}$, base forte (A). $\ce{NH3}$ ne capte qu'une petite fraction de protons à l'eau (1,3 % à 0,1 mol/L) : c'est une base faible (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Le nombre d'ions $\ce{OH-}$ par unité formulaire ne détermine pas la force : $\ce{KOH}$, comme $\ce{NaOH}$ ou $\ce{Ca(OH)2}$, libère ses ions $\ce{OH-}$ en totalité. C'est un hydroxyde, donc une base forte.
- Si C : C'est une des réponses correctes.
- Si D : $\ce{NH4+}$ est un acide faible (0,008 % de dissociation à 0,1 mol/L), et non négligeable : le conjugué d'une base faible est un acide faible.

**Référence manuel** : acido-basiques-intro-force

---

<!-- ============================================================ -->
<!-- CONCEPT : ph — pH d'une solution                             -->
<!-- 8 questions obligatoires : macro·T1, parti·T1, parti·T2×2    -->
<!-- (●², misconception echelle-lineaire), symbo·T1, symbo·T2×2   -->
<!-- (●²), symbo·T3                                               -->
<!-- ============================================================ -->

---
id: q-ph-macro-ana-001
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces affirmations sur le pH d'une solution aqueuse sont correctes ?

**Options**
- A. Plus le pH d'une solution est élevé, plus elle est acide
- B. Le pH d'une solution peut se mesurer avec un pH-mètre
- C. Plus le pH d'une solution est petit, plus elle est acide
- D. Le pH ne peut pas se mesurer : il ne peut que se calculer

**Réponse correcte** : B,C

**Feedback correct**
Le pH se mesure avec un pH-mètre, un papier pH ou un indicateur coloré (B). L'échelle varie en sens opposé de l'acidité : plus le pH est petit, plus la solution est acide (C).

**Feedback incorrect**
- Si A : L'échelle varie en sens opposé de l'acidité : au-dessus de 7, la solution est basique. Un pH élevé signifie une solution moins acide.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Le pH est une grandeur mesurable : le pH-mètre, le papier pH et les indicateurs colorés le donnent directement.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-parti-com-001
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, que traduit le pH d'une solution aqueuse ?

**Options**
- A. La quantité d'acide dissous dans la solution, quelle que soit sa force
- B. La concentration en ions $\ce{H3O+}$ : plus le pH est bas, plus il y a d'ions $\ce{H3O+}$ par litre
- C. La concentration en ions $\ce{H3O+}$ : plus le pH est bas, moins il y a d'ions $\ce{H3O+}$ par litre
- D. Le nombre de molécules d'eau par litre de solution

**Réponse correcte** : B

**Feedback correct**
Le pH résume la concentration en ions $\ce{H3O+}$ : $\text{pH} = -\log[\ce{H3O+}]$. Comme le logarithme est précédé d'un signe moins, plus le pH est petit, plus il y a d'ions $\ce{H3O+}$ par litre.

**Feedback incorrect**
- Si A : Le pH traduit la concentration en ions $\ce{H3O+}$, non la quantité d'acide dissous : un acide faible et un acide fort de même concentration ne donnent pas le même pH.
- Si B : C'est la bonne réponse.
- Si C : Le sens est inversé : le pH varie en sens opposé de la concentration en $\ce{H3O+}$.
- Si D : Le pH ne compte pas les molécules d'eau : il traduit la concentration en ions $\ce{H3O+}$.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-parti-app-001
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
misconception: ph--echelle-lineaire
date_validation: 2026-09-21
statut: validated
---

**Question**
Une solution A a un pH de 2 et une solution B un pH de 6. À l'échelle des ions, laquelle de ces affirmations est correcte ?

**Options**
- A. A contient 4 fois plus d'ions $\ce{H3O+}$ que B
- B. A contient 3 fois plus d'ions $\ce{H3O+}$ que B
- C. B contient 10 000 fois plus d'ions $\ce{H3O+}$ que A
- D. A contient 10 000 fois plus d'ions $\ce{H3O+}$ que B

**Réponse correcte** : D

**Feedback correct**
Une unité de pH correspond à un facteur 10 sur la concentration en $\ce{H3O+}$ ; quatre unités d'écart donnent donc un facteur 10 000. Ici $[\ce{H3O+}]$ vaut $10^{-2}$ mol/L pour A et $10^{-6}$ mol/L pour B.

**Feedback incorrect**
- Si A : L'échelle de pH n'est pas linéaire : elle est logarithmique. Chaque unité d'écart multiplie la concentration par 10, de sorte que 4 unités d'écart donnent un facteur $10^4$ et non un facteur 4.
- Si B : Le rapport 6/2 n'a pas de sens ici : le pH est un logarithme, non une concentration. C'est l'écart de pH qui compte, avec un facteur 10 par unité.
- Si C : Le sens est inversé : le pH le plus bas correspond à la solution la plus riche en ions $\ce{H3O+}$, donc à A.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-parti-app-002
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
misconception: ph--echelle-lineaire
date_validation: 2026-09-21
statut: validated
---

**Question**
On dilue 100 fois une solution d'acide nitrique $\ce{HNO3}$ de pH 1,5. Quel est le pH de la solution diluée ?

**Options**
- A. 0,015
- B. 2,5
- C. 3,5
- D. 150

**Réponse correcte** : C

**Feedback correct**
Diluer 100 fois divise la concentration en $\ce{H3O+}$ par 100, soit $10^2$. Comme une unité de pH correspond à un facteur 10, le pH augmente de 2 unités : 1,5 + 2 = 3,5.

**Feedback incorrect**
- Si A : Ce n'est pas le pH qui est divisé par 100, mais la concentration en $\ce{H3O+}$. Le pH est un logarithme : il augmente de 2 unités.
- Si B : Une augmentation d'une unité de pH correspond à une dilution par 10. Pour une dilution par 100, il faut deux unités.
- Si C : C'est la bonne réponse.
- Si D : Ce n'est pas le pH qui est multiplié par 100, mais la concentration en $\ce{H3O+}$ qui est divisée par 100. Le pH augmente de 2 unités seulement.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-symbo-ana-001
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces relations sont correctes ?

**Options**
- A. $\text{pH} = -\log[\ce{H3O+}]$
- B. $\text{pH} = \log[\ce{H3O+}]$
- C. $[\ce{H3O+}] = 10^{\text{pH}}$
- D. $[\ce{H3O+}] = 10^{-\text{pH}}$

**Réponse correcte** : A,D

**Feedback correct**
Le pH est l'opposé du logarithme décimal de la concentration en $\ce{H3O+}$ : $\text{pH} = -\log[\ce{H3O+}]$ (A), ce qui s'écrit aussi $[\ce{H3O+}] = 10^{-\text{pH}}$ (D).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Sans le signe moins, on obtiendrait l'opposé du pH : une concentration inférieure à 1 mol/L donnerait un pH négatif.
- Si C : L'exposant doit être $-\text{pH}$ : avec $10^{\text{pH}}$, une solution de pH 3 aurait une concentration de 1000 mol/L, ce qui est absurde.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-symbo-app-001
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel est le pH d'une solution d'acide nitrique $\ce{HNO3}$ à $4{,}5 \times 10^{-3}$ mol/L ?

**Options**
- A. −2,35
- B. 5,40
- C. 2,35
- D. 11,65

**Réponse correcte** : C

**Feedback correct**
$\ce{HNO3}$ est un acide fort : sa dissociation est totale, donc $[\ce{H3O+}]$ est égale à la concentration initiale de l'acide, soit $4{,}5 \times 10^{-3}$ mol/L. Le pH vaut alors $-\log(4{,}5 \times 10^{-3})$, soit 2,35.

**Feedback incorrect**
- Si A : Un pH négatif correspondrait à une concentration supérieure à 1 mol/L. Le signe moins de la définition est déjà pris en compte : $-\log(4{,}5 \times 10^{-3})$ est positif.
- Si B : 5,40 est le résultat du logarithme népérien. Le pH utilise le logarithme décimal, celui de la touche « log » de la calculatrice.
- Si C : C'est la bonne réponse.
- Si D : 11,65 vaut 14 − 2,35 : le pH a été transformé en pOH. Pour un acide fort, $[\ce{H3O+}] = C_0$ donne directement le pH.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-symbo-app-002
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quelle est la concentration en ions $\ce{H3O+}$ d'une solution de pH 4,6 ?

**Options**
- A. $3{,}98 \times 10^{4}$ mol/L
- B. $2{,}51 \times 10^{-5}$ mol/L
- C. $4{,}6 \times 10^{-5}$ mol/L
- D. $2{,}51 \times 10^{-4}$ mol/L

**Réponse correcte** : B

**Feedback correct**
$[\ce{H3O+}] = 10^{-\text{pH}} = 10^{-4{,}6} = 2{,}51 \times 10^{-5}$ mol/L. Cette valeur se situe entre $10^{-5}$ et $10^{-4}$ mol/L, plus près de $10^{-5}$, ce qui est cohérent avec un pH plus proche de 5 que de 4.

**Feedback incorrect**
- Si A : L'exposant doit être négatif : $10^{+4{,}6}$ donnerait une concentration de près de 40 000 mol/L, ce qui est absurde pour une solution acide usuelle.
- Si B : C'est la bonne réponse.
- Si C : Cette réponse recopie le pH dans la mantisse alors que le pH est l'exposant : $10^{-4{,}6}$ ne vaut pas $4{,}6 \times 10^{-5}$.
- Si D : $2{,}51 \times 10^{-4}$ mol/L correspondrait à un pH de 3,6. Un pH de 4,6 donne une concentration dix fois plus petite : $2{,}51 \times 10^{-5}$ mol/L.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-symbo-app-003
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On dissout 0,112 L de chlorure d'hydrogène gazeux $\ce{HCl}$ (conditions TPN, $V_m = 22{,}4$ L/mol) dans de l'eau, de façon à obtenir 200 mL de solution. Quel est le pH de cette solution ?

**Options**
- A. −1,60
- B. 2,30
- C. 3,00
- D. 1,60

**Réponse correcte** : D

**Feedback correct**
n(HCl) = 0,112 / 22,4 = 0,00500 mol, puis C = 0,00500 / 0,200 = 0,0250 mol/L. $\ce{HCl}$ étant un acide fort, $[\ce{H3O+}] = 0{,}0250$ mol/L et $\text{pH} = -\log(0{,}0250) = 1{,}60$.

**Feedback incorrect**
- Si A : Le signe moins de la définition est déjà pris en compte : le pH d'une solution d'acide fort de concentration inférieure à 1 mol/L est positif.
- Si B : Ce résultat oublie de diviser par le volume : la concentration se calcule en mol/L, et non en mol.
- Si C : 3,00 vient du produit n × V au lieu du quotient n / V : la concentration est une quantité de matière par litre de solution.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

---

<!-- ============================================================ -->
<!-- CONCEPT : poh — pOH et produit ionique de l'eau              -->
<!-- 5 questions obligatoires : symbo·T1×2 (●², poh--ph-acidite-  -->
<!-- poh-basicite / poh--kw-egal-10-7), symbo·T2×2 (●²), symbo·T3 -->
<!-- ============================================================ -->

---
id: q-poh-symbo-ana-001
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: poh--ph-acidite-poh-basicite
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève affirme : « le pH mesure l'acidité d'une solution et le pOH sa basicité ; ce sont deux grandeurs indépendantes ». Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Le pH et le pOH décrivent la même solution : ce sont deux expressions d'une même situation, liées par $\text{pH} + \text{pOH} = 14$ à 25 °C
- B. Une solution de pH 3 a un pOH de 11
- C. Le pOH ne se calcule que pour les bases, et le pH que pour les acides
- D. Connaître le pH d'une solution ne renseigne pas sur son pOH

**Réponse correcte** : A,B

**Feedback correct**
Le pH et le pOH sont le reflet l'un de l'autre, avec pH 7 comme axe : $\text{pH} + \text{pOH} = 14$ à 25 °C (A). Une solution de pH 3 a donc un pOH de 14 − 3 = 11 (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le pH et le pOH se calculent pour n'importe quelle solution aqueuse : une solution acide a un pH bas et un pOH élevé, une solution basique l'inverse.
- Si D : Les deux grandeurs sont liées par $\text{pH} + \text{pOH} = 14$ : connaître l'une donne immédiatement l'autre.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-ana-002
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: poh--kw-egal-10-7
date_validation: 2026-09-21
statut: validated
---

**Question**
À 25 °C, lesquelles de ces relations sont correctes pour une solution aqueuse ?

**Options**
- A. $[\ce{H3O+}] \times [\ce{OH-}] = 1{,}0 \times 10^{-14}$
- B. $[\ce{H3O+}] \times [\ce{OH-}] = 1{,}0 \times 10^{-7}$
- C. $\text{pH} + \text{pOH} = 14$
- D. $\text{pH} + \text{pOH} = 7$

**Réponse correcte** : A,C

**Feedback correct**
Dans l'eau pure, $[\ce{H3O+}] = [\ce{OH-}] = 10^{-7}$ mol/L : leur produit vaut $10^{-14}$ (A). En prenant le $-\log$ des deux côtés, on obtient $\text{pH} + \text{pOH} = 14$ (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : $10^{-7}$ mol/L est la concentration de chacun des deux ions dans l'eau pure, et non leur produit, qui vaut $10^{-7} \times 10^{-7} = 10^{-14}$.
- Si C : C'est une des réponses correctes.
- Si D : Dans l'eau pure, le pH et le pOH valent chacun 7, donc leur somme vaut 14, et non 7.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-app-001
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel est le pH d'une solution d'hydroxyde de sodium $\ce{NaOH}$ à $5{,}0 \times 10^{-3}$ mol/L (25 °C) ?

**Options**
- A. −2,30
- B. 2,30
- C. 11,70
- D. 16,30

**Réponse correcte** : C

**Feedback correct**
$\ce{NaOH}$ est une base forte : $[\ce{OH-}]$ est égale à la concentration initiale de la base, soit $5{,}0 \times 10^{-3}$ mol/L. Le pOH vaut $-\log(5{,}0 \times 10^{-3})$, soit 2,30, puis $\text{pH} = 14 - \text{pOH}$, soit 14 − 2,30 = 11,70.

**Feedback incorrect**
- Si A : Un pOH négatif correspondrait à une concentration en $\ce{OH-}$ supérieure à 1 mol/L. Le signe moins de la définition est déjà pris en compte, et le résultat est de toute façon un pOH, pas un pH.
- Si B : 2,30 est le pOH, pas le pH : il faut « retourner l'image » avec $\text{pH} = 14 - \text{pOH}$.
- Si C : C'est la bonne réponse.
- Si D : 16,30 vient de 14 + pOH. Il faut soustraire : $\text{pH} = 14 - \text{pOH}$. Dans les solutions usuelles, le pH ne dépasse d'ailleurs pas 14.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-app-002
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel est le pH d'une solution d'hydroxyde de calcium $\ce{Ca(OH)2}$ à $5{,}0 \times 10^{-3}$ mol/L (25 °C) ?

**Options**
- A. 2,00
- B. 11,70
- C. 11,40
- D. 12,00

**Réponse correcte** : D

**Feedback correct**
$\ce{Ca(OH)2}$ libère 2 ions $\ce{OH-}$ par unité formulaire : $[\ce{OH-}]$ vaut le double de la concentration de la base, soit $1{,}0 \times 10^{-2}$ mol/L. Le pOH vaut 2,00 et le pH vaut 14 − 2,00 = 12,00.

**Feedback incorrect**
- Si A : 2,00 est le pOH, pas le pH : il faut « retourner l'image » avec $\text{pH} = 14 - \text{pOH}$.
- Si B : 11,70 est le pH d'une solution où $[\ce{OH-}] = 5{,}0 \times 10^{-3}$ mol/L : ce calcul oublie que $\ce{Ca(OH)2}$ libère deux ions $\ce{OH-}$ par unité formulaire.
- Si C : 11,40 correspond à $[\ce{OH-}] = 2{,}5 \times 10^{-3}$ mol/L : la concentration a été divisée par 2 au lieu d'être multipliée par 2.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-ana-003
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Une solution aqueuse à 25 °C a un pH de 10,5. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. La solution est basique : elle ne contient plus d'ions $\ce{H3O+}$
- B. Son pOH vaut 3,5
- C. Sa concentration en ions $\ce{H3O+}$ vaut $3{,}2 \times 10^{-11}$ mol/L
- D. Sa concentration en ions $\ce{OH-}$ vaut $3{,}2 \times 10^{-11}$ mol/L

**Réponse correcte** : B,C

**Feedback correct**
Le pOH vaut 14 − 10,5 = 3,5 (B). La concentration en $\ce{H3O+}$ vaut $10^{-10{,}5} = 3{,}2 \times 10^{-11}$ mol/L (C) ; la solution est basique car $[\ce{OH-}] = 10^{-3{,}5} = 3{,}2 \times 10^{-4}$ mol/L domine.

**Feedback incorrect**
- Si A : Même dans une solution basique, il reste des ions $\ce{H3O+}$ : très peu, mais jamais zéro. Ici, $3{,}2 \times 10^{-11}$ mol/L.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Les deux valeurs sont inversées : $[\ce{OH-}] = 10^{-\text{pOH}} = 3{,}2 \times 10^{-4}$ mol/L, tandis que $3{,}2 \times 10^{-11}$ mol/L est $[\ce{H3O+}]$.

**Référence manuel** : acido-basiques-intro-ph

---

<!-- ============================================================ -->
<!-- CONCEPT : milieu-acide-neutre-basique — Milieu acide, neutre, basique -->
<!-- neutre ou basique                                            -->
<!-- 4 questions obligatoires : macro·T1, parti·T1×2 (●², ph-     -->
<!-- acide-plus-doh / ajout-acide-reste-neutre), parti·T2         -->
<!-- ============================================================ -->

---
id: q-milieu-acide-neutre-basique-macro-ana-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
À 25 °C, lesquelles de ces solutions sont basiques (pH mesuré entre parenthèses) ?

**Options**
- A. L'eau distillée (pH 7,0)
- B. Une solution d'hydrogénocarbonate de sodium (pH 8,3)
- C. Le café (pH 5,0)
- D. L'eau savonneuse (pH 10,0)

**Réponse correcte** : B,D

**Feedback correct**
À 25 °C, une solution est basique lorsque son pH est supérieur à 7 : c'est le cas de la solution d'hydrogénocarbonate de sodium (8,3) et de l'eau savonneuse (10,0).

**Feedback incorrect**
- Si A : Un pH de 7,0 correspond à une solution neutre à 25 °C, ni acide ni basique.
- Si B : C'est une des réponses correctes.
- Si C : Un pH de 5,0 est inférieur à 7 : le café est légèrement acide.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-milieu-acide-neutre-basique-parti-ana-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: milieu-acide-neutre-basique--ph-acide-plus-doh
date_validation: 2026-09-21
statut: validated
---

**Question**
Une solution aqueuse a un pH de 3. Lesquelles de ces affirmations sur les ions qu'elle contient sont correctes ?

**Options**
- A. Elle contient plus d'ions $\ce{H3O+}$ que d'ions $\ce{OH-}$
- B. Elle contient plus d'ions $\ce{OH-}$ que d'ions $\ce{H3O+}$
- C. Elle contient encore des ions $\ce{OH-}$, en très petite quantité
- D. Elle ne contient aucun ion $\ce{OH-}$

**Réponse correcte** : A,C

**Feedback correct**
À pH 3, $[\ce{H3O+}] = 10^{-3}$ mol/L domine largement (A). Mais le produit $[\ce{H3O+}] \times [\ce{OH-}] = 10^{-14}$ impose $[\ce{OH-}] = 10^{-11}$ mol/L : très peu, mais jamais zéro, car l'autoprotolyse en refabrique sans cesse (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est l'inverse : un pH inférieur à 7 signifie $[\ce{H3O+}] > [\ce{OH-}]$. La solution est acide parce que les ions $\ce{H3O+}$ dominent.
- Si C : C'est une des réponses correctes.
- Si D : Tant qu'il y a de l'eau, l'autoprotolyse fabrique des ions $\ce{OH-}$ : ils deviennent très rares, mais jamais nuls.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-milieu-acide-neutre-basique-parti-ana-002
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: milieu-acide-neutre-basique--ajout-acide-reste-neutre
date_validation: 2026-09-21
statut: validated
---

**Question**
On ajoute quelques gouttes d'acide chlorhydrique $\ce{HCl}$ à de l'eau pure (pH 7 à 25 °C). Lesquelles de ces affirmations, à l'échelle des ions, sont correctes ?

**Options**
- A. Le pH reste égal à 7, car l'eau pure est neutre
- B. Les ions $\ce{H3O+}$ apportés par $\ce{HCl}$ s'ajoutent à ceux de l'eau : $[\ce{H3O+}]$ augmente et le pH devient inférieur à 7
- C. Les ions $\ce{OH-}$ de l'eau deviennent très rares, mais l'autoprotolyse en refabrique un peu
- D. Les ions $\ce{OH-}$ de l'eau disparaissent complètement

**Réponse correcte** : B,C

**Feedback correct**
Les ions $\ce{H3O+}$ apportés par l'acide fort dominent : $[\ce{H3O+}] > [\ce{OH-}]$ et le pH passe sous 7 (B). Les $\ce{H3O+}$ retrouvent des ions $\ce{OH-}$ de l'eau et les transforment en eau : les $\ce{OH-}$ deviennent rares, mais jamais nuls, car l'autoprotolyse en refabrique un peu (C).

**Feedback incorrect**
- Si A : Le pH de 7 est celui de l'eau pure, sans acide ni base ajoutés. Dès qu'on ajoute $\ce{HCl}$, $[\ce{H3O+}]$ augmente et le pH baisse.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Tant qu'il reste de l'eau, l'autoprotolyse refabrique des ions $\ce{OH-}$ : ils deviennent très rares, mais ne disparaissent jamais complètement.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-milieu-acide-neutre-basique-parti-app-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
À 25 °C, une solution contient $[\ce{H3O+}] = 2{,}0 \times 10^{-9}$ mol/L et $[\ce{OH-}] = 5{,}0 \times 10^{-6}$ mol/L. Laquelle de ces descriptions est correcte ?

**Options**
- A. Elle est neutre, car les deux ions sont présents
- B. Elle est acide, car elle contient des ions $\ce{H3O+}$
- C. Elle est basique, car $[\ce{OH-}] > [\ce{H3O+}]$
- D. Elle est basique, car elle ne contient plus d'ions $\ce{H3O+}$

**Réponse correcte** : C

**Feedback correct**
Une solution est basique lorsque $[\ce{OH-}] > [\ce{H3O+}]$, ce qui correspond à un pH supérieur à 7. Ici les ions $\ce{OH-}$ sont 2500 fois plus concentrés que les ions $\ce{H3O+}$, et $\text{pH} = -\log(2{,}0 \times 10^{-9}) = 8{,}7$.

**Feedback incorrect**
- Si A : Les deux ions sont présents dans toute solution aqueuse, y compris acide ou basique : c'est le rapport de leurs concentrations qui décide. Une solution n'est neutre que si $[\ce{H3O+}] = [\ce{OH-}]$.
- Si B : La présence d'ions $\ce{H3O+}$ n'est pas un critère : ils existent dans toute solution aqueuse. Ce qui compte est l'ion qui domine, ici $\ce{OH-}$.
- Si C : C'est la bonne réponse.
- Si D : Il reste des ions $\ce{H3O+}$ ($2{,}0 \times 10^{-9}$ mol/L) : très peu, mais jamais zéro. Le caractère basique vient de la domination des ions $\ce{OH-}$, non de la disparition des ions $\ce{H3O+}$.

**Référence manuel** : acido-basiques-intro-ph

---

<!-- ============================================================ -->
<!-- SOUS-PARTIE 7C                                               -->
<!-- ============================================================ -->

---

<!-- ============================================================ -->
<!-- CONCEPT : neutralisation — Neutralisation acide fort / base  -->
<!-- forte                                                        -->
<!-- 10 questions obligatoires : macro·T1×2 (●², toujours-ph-7),  -->
<!-- parti·T1×2 (●², melange-physique-ou-destruction), parti·T2,  -->
<!-- symbo·T1, symbo·T2×2 (●²), symbo·T3×2 (●²)                   -->
<!-- ============================================================ -->

---
id: q-neutralisation-macro-app-001
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
misconception: neutralisation--toujours-ph-7
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 20,0 mL d'acide chlorhydrique $\ce{HCl}$ à 0,10 mol/L et 20,0 mL de soude $\ce{NaOH}$ à 0,10 mol/L. Laquelle de ces affirmations sur la solution obtenue est correcte ?

**Options**
- A. Elle est acide, car $\ce{HCl}$ est un acide
- B. Elle est neutre, car une neutralisation donne toujours une solution de pH 7, quelles que soient les quantités mélangées
- C. Elle est neutre (pH 7 à 25 °C) : l'acide et la base ont été mélangés en proportions stœchiométriques
- D. Elle est basique, car $\ce{NaOH}$ est une base

**Réponse correcte** : C

**Feedback correct**
Les quantités sont égales : $n(\ce{HCl})$ et $n(\ce{NaOH})$ valent chacune $2{,}00 \times 10^{-3}$ mol, soit des proportions stœchiométriques. La solution ne contient plus que de l'eau et du sel $\ce{NaCl}$ dissous : elle est neutre.

**Feedback incorrect**
- Si A : L'acide est entièrement neutralisé par la base : les quantités de $\ce{H3O+}$ et de $\ce{OH-}$ sont égales, aucun des deux n'est en excès. La solution n'est pas acide.
- Si B : La conclusion est juste ici, mais le raisonnement est faux : une neutralisation ne donne une solution neutre que si les quantités d'acide et de base sont dans les proportions stœchiométriques. Si l'un des deux est en excès, la solution finale est acide ou basique.
- Si C : C'est la bonne réponse.
- Si D : La base est entièrement neutralisée par l'acide : aucun des deux n'est en excès. La solution n'est pas basique.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-macro-app-002
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
misconception: neutralisation--toujours-ph-7
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 15,0 mL d'acide chlorhydrique $\ce{HCl}$ à 0,10 mol/L et 25,0 mL de soude $\ce{NaOH}$ à 0,10 mol/L. Laquelle de ces affirmations sur la solution obtenue est correcte ?

**Options**
- A. Elle est neutre, puisqu'on a mélangé un acide et une base
- B. Elle est basique : la base est en excès, il reste des ions $\ce{OH-}$ après la neutralisation
- C. Elle est acide, car $\ce{HCl}$ est un acide fort
- D. Elle est neutre : une neutralisation donne toujours du sel et de l'eau, donc un pH de 7

**Réponse correcte** : B

**Feedback correct**
$n(\ce{HCl})$ vaut $1{,}5 \times 10^{-3}$ mol et $n(\ce{NaOH})$ vaut $2{,}5 \times 10^{-3}$ mol : la base est en excès de $1{,}0 \times 10^{-3}$ mol. Une fois l'acide entièrement neutralisé, il reste des ions $\ce{OH-}$ : la solution est basique.

**Feedback incorrect**
- Si A : Mélanger un acide et une base ne suffit pas à obtenir une solution neutre : elle n'est neutre que si leurs quantités sont dans les proportions stœchiométriques. Ici la base est en excès.
- Si B : C'est la bonne réponse.
- Si C : $\ce{HCl}$ est bien un acide fort, mais c'est le réactif limitant : il est entièrement consommé. Ce qui reste en excès est de la base.
- Si D : Le mélange forme bien du sel et de l'eau, mais l'excès de $\ce{NaOH}$ laisse des ions $\ce{OH-}$ dans la solution, qui est donc basique.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-parti-ana-001
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: neutralisation--melange-physique-ou-destruction
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, lesquelles de ces affirmations décrivent correctement ce qui se passe lorsqu'on mélange $\ce{HCl}$ (aq) et $\ce{NaOH}$ (aq) en proportions stœchiométriques ?

**Options**
- A. L'acide est détruit par la base : les atomes de $\ce{HCl}$ disparaissent
- B. Les ions $\ce{H3O+}$ et $\ce{OH-}$ réagissent entre eux pour former des molécules d'eau
- C. Il ne reste que des molécules d'eau et des ions $\ce{Na+}$ et $\ce{Cl-}$ (le sel dissous)
- D. Les ions $\ce{H3O+}$ et $\ce{OH-}$ se mélangent sans réagir : les deux restent présents en quantités égales

**Réponse correcte** : B,C

**Feedback correct**
La neutralisation est une réaction entre particules : $\ce{H3O+ + OH- -> 2 H2O}$ (B), l'inverse de l'autoprotolyse de l'eau. Les ions $\ce{Na+}$ et $\ce{Cl-}$ ne participent pas à la réaction : il ne reste que de l'eau et du sel dissous (C).

**Feedback incorrect**
- Si A : Ce n'est pas une destruction : les atomes de $\ce{HCl}$ se retrouvent dans l'ion $\ce{Cl-}$ et dans les molécules d'eau formées. Rien ne disparaît, les particules se réorganisent.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Si les deux ions étaient présents sans réagir, la solution ne serait pas neutralisée. Ils réagissent pour former de l'eau : il n'en reste que les traces que fournit l'autoprotolyse.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-parti-ana-002
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: neutralisation--melange-physique-ou-destruction
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, lesquelles de ces affirmations décrivent correctement ce qui se passe lorsqu'on mélange $\ce{HNO3}$ (aq) et $\ce{KOH}$ (aq) en proportions stœchiométriques ?

**Options**
- A. Un proton passe d'un ion $\ce{H3O+}$ à un ion $\ce{OH-}$ : il se forme deux molécules d'eau
- B. Il ne se passe aucune réaction : les deux solutions se mélangent simplement
- C. Les ions $\ce{K+}$ et $\ce{NO3-}$ ne participent pas à la réaction et restent en solution
- D. La base décompose l'acide nitrique en ses atomes

**Réponse correcte** : A,C

**Feedback correct**
La réaction est $\ce{H3O+ + OH- -> 2 H2O}$ : un proton passe de $\ce{H3O+}$ à $\ce{OH-}$ (A). Les ions $\ce{K+}$ et $\ce{NO3-}$ ne participent pas à la réaction : ils restent en solution sous forme de sel dissous (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Si rien ne se passait, la solution ne serait pas neutralisée. Les ions $\ce{H3O+}$ et $\ce{OH-}$ réagissent entre eux pour former de l'eau.
- Si C : C'est une des réponses correctes.
- Si D : La base ne décompose pas l'acide en atomes : la réaction est un transfert de proton, dans lequel les atomes se réorganisent sans disparaître.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-parti-app-001
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 20,0 mL de $\ce{HCl}$ à 0,020 mol/L et 20,0 mL de $\ce{Ca(OH)2}$ à 0,020 mol/L. En comparant les quantités d'ions $\ce{H3O+}$ et $\ce{OH-}$ apportés, laquelle de ces affirmations est correcte ?

**Options**
- A. Les ions $\ce{OH-}$ sont en excès : $n(\ce{OH-}) = 8{,}0 \times 10^{-4}$ mol contre $n(\ce{H3O+}) = 4{,}0 \times 10^{-4}$ mol ; la solution est basique
- B. Les ions $\ce{H3O+}$ et $\ce{OH-}$ sont en quantités égales ($4{,}0 \times 10^{-4}$ mol chacun) : la solution est neutre
- C. Les ions $\ce{H3O+}$ sont en excès : la solution est acide
- D. Le réactif limitant est $\ce{Ca(OH)2}$ : il reste des ions $\ce{H3O+}$ dans la solution

**Réponse correcte** : A

**Feedback correct**
$n(\ce{H3O+})$ vaut $4{,}0 \times 10^{-4}$ mol, apportées par $\ce{HCl}$. Chaque unité de $\ce{Ca(OH)2}$ libère 2 ions $\ce{OH-}$ : $n(\ce{OH-})$ vaut le double de $n(\ce{Ca(OH)2})$, soit $8{,}0 \times 10^{-4}$ mol. Les ions $\ce{OH-}$ sont en excès : la solution est basique.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Cette réponse oublie que $\ce{Ca(OH)2}$ libère 2 ions $\ce{OH-}$ par unité formulaire : $n(\ce{OH-})$ vaut $8{,}0 \times 10^{-4}$ mol, et non $4{,}0 \times 10^{-4}$ mol. Des concentrations et des volumes égaux ne suffisent pas à conclure.
- Si C : Les ions $\ce{H3O+}$ sont en quantité moindre : $4{,}0 \times 10^{-4}$ mol contre $8{,}0 \times 10^{-4}$ mol d'ions $\ce{OH-}$.
- Si D : C'est l'inverse : les ions $\ce{OH-}$ sont en excès, donc c'est l'acide qui est entièrement consommé. Il ne reste pas d'ions $\ce{H3O+}$ en quantité notable.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-symbo-ana-001
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Lesquelles de ces équations représentent une neutralisation d'un acide fort par une base forte ?

**Options**
- A. $\ce{AH + OH- -> A- + H2O}$
- B. $\ce{HCl + H2O -> Cl- + H3O+}$
- C. $\ce{HBr + LiOH -> LiBr + H2O}$
- D. $\ce{KOH + NaCl -> KCl + NaOH}$

**Réponse correcte** : A,C

**Feedback correct**
Une neutralisation fait réagir un acide avec une base : $\ce{AH + OH- -> A- + H2O}$ (A), ou, avec les espèces complètes, $\ce{HBr + LiOH -> LiBr + H2O}$ (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est la réaction de l'acide fort avec l'eau, qui forme $\ce{H3O+}$. Aucune base forte n'intervient : ce n'est pas la neutralisation.
- Si C : C'est une des réponses correctes.
- Si D : Il n'y a aucun acide dans ce mélange : $\ce{KOH}$ est une base et $\ce{NaCl}$ un sel neutre. Aucun proton n'est échangé et il ne se forme pas d'eau.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-symbo-app-001
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel volume de soude $\ce{NaOH}$ à 0,15 mol/L faut-il verser dans 25,0 mL de $\ce{HBr}$ à 0,12 mol/L pour neutraliser exactement l'acide ?

**Options**
- A. 20,0 mL
- B. 25,0 mL
- C. 31,3 mL
- D. 40,0 mL

**Réponse correcte** : A

**Feedback correct**
$\ce{HBr + NaOH -> NaBr + H2O}$ : 1 mol de $\ce{HBr}$ réagit avec 1 mol de $\ce{NaOH}$. $n(\ce{HBr})$ vaut $0{,}12 \text{ mol/L} \times 0{,}0250 \text{ L}$, soit $3{,}00 \times 10^{-3}$ mol, donc $V(\ce{NaOH})$ vaut $3{,}00 \times 10^{-3} \text{ mol} / 0{,}15 \text{ mol/L}$, soit 0,0200 L, c'est-à-dire 20,0 mL.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Des volumes égaux ne conviennent que si les deux solutions ont la même concentration. Ici $\ce{NaOH}$ est plus concentrée (0,15 mol/L) que $\ce{HBr}$ (0,12 mol/L) : il en faut moins.
- Si C : Le calcul est à l'envers : 31,3 mL vient de 25,0 mL × 0,15 / 0,12. Il faut diviser la quantité de matière de $\ce{HBr}$ par la concentration de $\ce{NaOH}$.
- Si D : $\ce{HBr}$ et $\ce{NaOH}$ réagissent mole à mole : il n'y a aucun facteur 2 dans cette réaction.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-symbo-app-002
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quel volume d'acide nitrique $\ce{HNO3}$ à 0,040 mol/L faut-il verser dans 20,0 mL de $\ce{Ca(OH)2}$ à 0,030 mol/L pour neutraliser exactement la base ?

**Options**
- A. 15,0 mL
- B. 30,0 mL
- C. 20,0 mL
- D. 60,0 mL

**Réponse correcte** : B

**Feedback correct**
$\ce{Ca(OH)2 + 2 HNO3 -> Ca(NO3)2 + 2 H2O}$ : 1 mol de $\ce{Ca(OH)2}$ réagit avec 2 mol de $\ce{HNO3}$. $n(\ce{Ca(OH)2})$ vaut $6{,}0 \times 10^{-4}$ mol, donc $n(\ce{HNO3})$ vaut $1{,}2 \times 10^{-3}$ mol et $V(\ce{HNO3})$ vaut $1{,}2 \times 10^{-3} \text{ mol} / 0{,}040 \text{ mol/L}$, soit 0,0300 L, c'est-à-dire 30,0 mL.

**Feedback incorrect**
- Si A : 15,0 mL oublie le facteur 2 : $\ce{Ca(OH)2}$ libère 2 ions $\ce{OH-}$ et demande donc 2 $\ce{HNO3}$ par unité formulaire.
- Si B : C'est la bonne réponse.
- Si C : Des volumes égaux ne conviendraient que si les quantités de $\ce{H3O+}$ et de $\ce{OH-}$ étaient égales. Ici 20,0 mL de $\ce{HNO3}$ apportent $8{,}0 \times 10^{-4}$ mol de $\ce{H3O+}$, contre $1{,}2 \times 10^{-3}$ mol d'ions $\ce{OH-}$.
- Si D : 60,0 mL apporte $2{,}4 \times 10^{-3}$ mol de $\ce{HNO3}$, soit le double de ce qu'il faut : le facteur 2 a été appliqué deux fois.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-symbo-app-003
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 40,0 mL d'acide chlorhydrique $\ce{HCl}$ à 0,15 mol/L et 25,0 mL de soude $\ce{NaOH}$ à 0,10 mol/L. Quel est le pH de la solution obtenue ?

**Options**
- A. 2,46
- B. 1,27
- C. 1,06
- D. 12,73

**Réponse correcte** : B

**Feedback correct**
$n(\ce{HCl})$ vaut $6{,}0 \times 10^{-3}$ mol et $n(\ce{NaOH})$ vaut $2{,}5 \times 10^{-3}$ mol : $\ce{NaOH}$ est le réactif limitant, et il reste $3{,}5 \times 10^{-3}$ mol de $\ce{H3O+}$. Le volume final est de 40,0 + 25,0 = 65,0 mL, donc $[\ce{H3O+}]$ vaut $3{,}5 \times 10^{-3} \text{ mol} / 0{,}0650 \text{ L}$, soit $5{,}4 \times 10^{-2}$ mol/L, et le pH vaut 1,27.

**Feedback incorrect**
- Si A : Cette réponse oublie de diviser par le volume final : $[\ce{H3O+}]$ est une concentration, en mol/L, et non une quantité de matière.
- Si B : C'est la bonne réponse.
- Si C : Il faut diviser par le volume total du mélange (65,0 mL), et non par le seul volume d'acide (40,0 mL) : l'ajout de la base dilue la solution.
- Si D : Un pH de 12,73 serait celui d'une solution basique. Or c'est l'acide qui est en excès : la solution est acide, son pH est inférieur à 7.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-neutralisation-symbo-app-004
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 30,0 mL d'acide nitrique $\ce{HNO3}$ à 0,10 mol/L et 50,0 mL de potasse $\ce{KOH}$ à 0,10 mol/L. Quel est le pH de la solution obtenue ?

**Options**
- A. 1,43
- B. 1,60
- C. 11,30
- D. 12,40

**Réponse correcte** : D

**Feedback correct**
$n(\ce{HNO3})$ vaut $3{,}0 \times 10^{-3}$ mol et $n(\ce{KOH})$ vaut $5{,}0 \times 10^{-3}$ mol : $\ce{HNO3}$ est le réactif limitant, et il reste $2{,}0 \times 10^{-3}$ mol d'ions $\ce{OH-}$. Le volume final est de 30,0 + 50,0 = 80,0 mL, donc $[\ce{OH-}]$ vaut $2{,}0 \times 10^{-3} \text{ mol} / 0{,}0800 \text{ L}$, soit $2{,}5 \times 10^{-2}$ mol/L. Le pOH vaut 1,60 et le pH vaut 14 − 1,60 = 12,40.

**Feedback incorrect**
- Si A : 1,43 correspond à un calcul de $[\ce{H3O+}]$ avec la seule quantité d'acide, en ignorant la base. C'est la base qui est en excès : la solution est basique.
- Si B : 1,60 est le pOH : il faut encore « retourner l'image » avec $\text{pH} = 14 - \text{pOH}$.
- Si C : 11,30 oublie de diviser la quantité d'ions $\ce{OH-}$ en excès par le volume final (0,0800 L) : $[\ce{OH-}]$ est une concentration.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-neutralisation

---

<!-- ============================================================ -->
<!-- CONCEPT : conductivite — Conductivité électrique des solutions -->
<!-- solutions                                                    -->
<!-- 5 questions obligatoires : macro·T1×2 (●², conductivite--    -->
<!-- eau-pure-conductrice), macro·T2, parti·T1, parti·T2          -->
<!-- ============================================================ -->

---
id: q-conductivite-macro-ana-001
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: conductivite--eau-pure-conductrice
date_validation: 2026-09-21
statut: validated
---

**Question**
On plonge deux électrodes, reliées à une ampoule et à un générateur, dans de l'eau distillée. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. L'ampoule reste éteinte : l'eau distillée contient trop peu d'ions pour conduire le courant
- B. L'ampoule s'allume franchement, car l'eau contient beaucoup d'ions $\ce{H3O+}$ et $\ce{OH-}$
- C. Si l'on dissout du chlorure de sodium $\ce{NaCl}$ dans l'eau, l'ampoule s'allume : les ions $\ce{Na+}$ et $\ce{Cl-}$ sont mobiles
- D. Seule une solution acide ou basique peut conduire le courant

**Réponse correcte** : A,C

**Feedback correct**
Une solution conduit l'électricité si et seulement si elle contient des ions mobiles en quantité suffisante. L'autoprotolyse de l'eau en produit trop peu pour allumer l'ampoule (A), alors que $\ce{NaCl}$ dissous libère des ions $\ce{Na+}$ et $\ce{Cl-}$ (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : L'autoprotolyse ne forme que $10^{-7}$ mol/L de chaque ion : c'est trop peu pour allumer l'ampoule. L'eau distillée est considérée comme non conductrice.
- Si C : C'est une des réponses correctes.
- Si D : Une solution peut conduire sans être ni acide ni basique : $\ce{NaCl}$ dissous en est la preuve. Ce qui compte est la présence d'ions mobiles.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-conductivite-macro-ana-002
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: conductivite--eau-pure-conductrice
date_validation: 2026-09-21
statut: validated
---

**Question**
On compare deux béchers : l'un contient de l'eau distillée, l'autre une solution de glucose $\ce{C6H12O6}$ dans l'eau. On plonge les mêmes électrodes, reliées à une ampoule, dans chacun. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. L'eau distillée conduit bien, car elle contient des ions $\ce{H3O+}$ et $\ce{OH-}$ en abondance
- B. L'eau distillée conduit très mal : l'autoprotolyse produit très peu d'ions
- C. Une solution conduit dès qu'un composé est dissous dans l'eau
- D. La solution de glucose ne conduit pas mieux que l'eau distillée : le glucose reste sous forme de molécules neutres, sans ions mobiles

**Réponse correcte** : B,D

**Feedback correct**
Ce sont les ions mobiles qui transportent le courant. L'eau distillée en contient très peu (B), et le glucose, composé moléculaire, ne libère aucun ion : sa solution ne conduit pas mieux (D).

**Feedback incorrect**
- Si A : Les ions $\ce{H3O+}$ et $\ce{OH-}$ de l'eau distillée existent, mais à raison de $10^{-7}$ mol/L seulement : c'est bien trop peu pour conduire de façon notable.
- Si B : C'est une des réponses correctes.
- Si C : Il faut que le composé dissous libère des ions. Le glucose reste sous forme de molécules neutres : sa solution ne conduit pas.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-conductivite-macro-ana-003
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On compare trois liquides à la même concentration de 0,1 mol/L pour les solutions : soude $\ce{NaOH}$ (aq), ammoniac $\ce{NH3}$ (aq) et eau distillée. Quel classement, du moins conducteur au plus conducteur, est correct ?

**Options**
- A. $\ce{NaOH}$ < $\ce{NH3}$ < eau distillée
- B. $\ce{NH3}$ < eau distillée < $\ce{NaOH}$
- C. eau distillée < $\ce{NH3}$ < $\ce{NaOH}$
- D. eau distillée < $\ce{NaOH}$ < $\ce{NH3}$

**Réponse correcte** : C

**Feedback correct**
L'eau distillée contient très peu d'ions : elle conduit le moins. $\ce{NH3}$, base faible (protonation partielle), en forme peu ; $\ce{NaOH}$, base forte (dissociation totale), en libère le plus à cette concentration.

**Feedback incorrect**
- Si A : Ce classement est à l'envers : l'eau distillée, presque sans ions, est la moins conductrice, et $\ce{NaOH}$, dissocié en totalité, la plus conductrice.
- Si B : $\ce{NH3}$ capte des protons à l'eau et forme des ions $\ce{NH4+}$ et $\ce{OH-}$ : sa solution conduit, faiblement, mais mieux que l'eau distillée.
- Si C : C'est la bonne réponse.
- Si D : À même concentration, $\ce{NaOH}$, base forte dissociée en totalité, produit plus d'ions que $\ce{NH3}$, base faible : il conduit mieux.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-conductivite-parti-com-001
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, qu'est-ce qui transporte le courant électrique dans une solution aqueuse d'acide chlorhydrique ?

**Options**
- A. Des électrons libres, qui circulent entre les molécules d'eau
- B. Des ions mobiles : les ions $\ce{H3O+}$ et $\ce{Cl-}$
- C. Les molécules $\ce{HCl}$ restées intactes en solution
- D. Les molécules d'eau, qui se déplacent d'une électrode à l'autre

**Réponse correcte** : B

**Feedback correct**
Une solution conduit l'électricité grâce à des ions mobiles. $\ce{HCl}$, acide fort, libère en totalité des ions $\ce{H3O+}$ et $\ce{Cl-}$ : ce sont eux qui transportent le courant.

**Feedback incorrect**
- Si A : Dans une solution, ce ne sont pas des électrons libres qui transportent le courant, mais des ions. Les électrons circulent dans les fils et les électrodes.
- Si B : C'est la bonne réponse.
- Si C : Aucune molécule $\ce{HCl}$ ne subsiste en solution : c'est un acide fort. Une molécule neutre ne transporterait de toute façon pas le courant.
- Si D : Les molécules d'eau sont neutres : elles ne transportent pas le courant. Ce sont les ions qui le transportent.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-conductivite-parti-ana-001
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Deux solutions ont la même concentration, 0,1 mol/L : soude $\ce{NaOH}$ et ammoniac $\ce{NH3}$. La soude conduit nettement mieux. Lesquelles de ces explications, à l'échelle particulaire, sont correctes ?

**Options**
- A. $\ce{NH3}$ conduit aussi bien que $\ce{NaOH}$, car c'est une base
- B. $\ce{NH3}$ ne conduit pas du tout, car il ne contient aucun ion $\ce{OH-}$
- C. $\ce{NaOH}$ se dissocie totalement : la solution contient beaucoup d'ions $\ce{Na+}$ et $\ce{OH-}$
- D. $\ce{NH3}$ ne capte que partiellement des protons à l'eau (1,3 % à 0,1 mol/L) : la solution contient peu d'ions $\ce{NH4+}$ et $\ce{OH-}$

**Réponse correcte** : C,D

**Feedback correct**
La conductivité augmente avec le nombre d'ions par litre. $\ce{NaOH}$, base forte, libère tous ses ions $\ce{OH-}$ (C) ; $\ce{NH3}$, base faible, n'en forme que peu (D).

**Feedback incorrect**
- Si A : Deux bases de même concentration ne produisent pas le même nombre d'ions : la force de la base intervient. $\ce{NH3}$ étant une base faible, il en produit peu.
- Si B : $\ce{NH3}$ ne contient pas d'ion $\ce{OH-}$, mais il en forme en captant un proton à l'eau : $\ce{NH3 + H2O <=> NH4+ + OH-}$. Sa solution conduit faiblement, mais elle conduit.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-conductivite

---

<!-- ============================================================ -->
<!-- CONCEPT : indicateur-colore — Indicateurs colorés            -->
<!-- 4 questions obligatoires : macro·T1, macro·T2, parti·T1,     -->
<!-- parti·T2                                                     -->
<!-- ============================================================ -->

---
id: q-indicateur-colore-macro-ana-001
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
D'après les couleurs des indicateurs colorés, lesquelles de ces affirmations sont correctes ?

**Options**
- A. Le bleu de bromothymol (BBT) est jaune en milieu acide
- B. La phénolphtaléine est rose fuchsia en milieu acide
- C. L'extrait de chou rouge est jaune en milieu basique
- D. Le papier pH est bleu en milieu acide

**Réponse correcte** : A,C

**Feedback correct**
Le BBT est jaune en milieu acide et bleu en milieu basique (A). L'extrait de chou rouge est rouge en milieu acide et jaune en milieu basique (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : La phénolphtaléine est incolore en milieu acide et rose fuchsia en milieu basique.
- Si C : C'est une des réponses correctes.
- Si D : Le papier pH est rouge en milieu acide et bleu en milieu basique.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-indicateur-colore-macro-ana-002
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève dispose de deux solutions incolores. Une goutte de la première, déposée sur un papier pH, le colore en rouge. Dans la seconde, quelques gouttes de bleu de bromothymol (BBT) donnent une couleur bleue. Lesquelles de ces conclusions sont correctes ?

**Options**
- A. La première solution est basique
- B. La première solution est acide
- C. La seconde solution est basique
- D. La seconde solution est acide, car le BBT est jaune en milieu basique

**Réponse correcte** : B,C

**Feedback correct**
Le papier pH est rouge en milieu acide : la première solution est acide (B). Le BBT est bleu en milieu basique : la seconde solution est basique (C).

**Feedback incorrect**
- Si A : Le rouge du papier pH indique un milieu acide ; en milieu basique, il serait bleu.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Le BBT est jaune en milieu acide et bleu en milieu basique : la couleur bleue indique un milieu basique.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-indicateur-colore-parti-com-001
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, qu'est-ce qui explique qu'un indicateur coloré change de couleur selon le milieu ?

**Options**
- A. L'indicateur est lui-même un acide faible : sa forme acide et sa forme basique ont des couleurs différentes
- B. L'indicateur réagit avec l'eau pour former une molécule d'eau colorée
- C. L'indicateur est détruit par l'acide ou la base et remplacé par une substance colorée
- D. L'indicateur est un acide fort dont la couleur dépend seulement de sa concentration

**Réponse correcte** : A

**Feedback correct**
Un indicateur coloré est un acide faible $\ce{HIn}$ : sa forme acide $\ce{HIn}$ et sa forme basique $\ce{In-}$ n'ont pas la même couleur. La couleur observée est celle de la forme dominante, donc elle renseigne sur le milieu.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Aucune molécule d'eau colorée ne se forme : l'indicateur est un couple acide/base, $\ce{HIn}/\ce{In-}$, dont chacune des deux formes a sa propre couleur.
- Si C : L'indicateur n'est pas détruit : il passe simplement d'une forme à l'autre, $\ce{HIn}$ et $\ce{In-}$, par transfert de proton.
- Si D : Un indicateur est un acide faible, non un acide fort, et sa couleur dépend de la forme dominante (acide ou basique), donc du milieu, et non de sa seule concentration.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-indicateur-colore-parti-ana-001
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
La phénolphtaléine est un acide faible noté $\ce{HIn}$, incolore en milieu acide et rose fuchsia en milieu basique. On en ajoute quelques gouttes à une solution de soude $\ce{NaOH}$. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. La forme dominante est $\ce{HIn}$
- B. La solution devient rose fuchsia
- C. La solution reste incolore, car $\ce{NaOH}$ n'est pas un acide
- D. La forme dominante est $\ce{In-}$, la forme basique de l'indicateur

**Réponse correcte** : B,D

**Feedback correct**
En milieu basique, la forme basique $\ce{In-}$ domine (D) : elle est rose fuchsia, et la solution prend cette couleur (B).

**Feedback incorrect**
- Si A : $\ce{HIn}$ est la forme acide, dominante en milieu acide, où elle est incolore. En milieu basique, la forme dominante est $\ce{In-}$.
- Si B : C'est une des réponses correctes.
- Si C : La couleur d'un indicateur renseigne sur le milieu, acide ou basique, et non sur la nature acide du réactif ajouté. En milieu basique, la phénolphtaléine est rose fuchsia.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-indicateurs

---

<!-- ============================================================ -->
<!-- SOUS-PARTIE 7D                                               -->
<!-- ============================================================ -->

---

<!-- ============================================================ -->
<!-- CONCEPT : acides-metaux — Réaction des acides avec les métaux -->
<!-- métaux                                                       -->
<!-- 5 questions obligatoires : macro·T1, parti·T1×2 (●²,         -->
<!-- acides-metaux--echange-de-partenaires), symbo·T2, symbo·T3   -->
<!-- ============================================================ -->

---
id: q-acides-metaux-macro-ana-001
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On plonge un ruban de magnésium $\ce{Mg}$ dans une solution d'acide chlorhydrique $\ce{HCl}$. Des bulles se forment à la surface du métal. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Le gaz dégagé est du dioxyde de carbone $\ce{CO2}$
- B. Le gaz dégagé est du dihydrogène $\ce{H2}$
- C. Tous les métaux, y compris l'or, se dissolvent de la même façon dans l'acide chlorhydrique
- D. Le ruban de magnésium se dissout peu à peu

**Réponse correcte** : B,D

**Feedback correct**
Un acide réagit avec un métal pour donner un sel et du dihydrogène (B) : ici $\ce{2 HCl + Mg -> MgCl2 + H2}$. Le métal est consommé, donc le ruban se dissout peu à peu (D).

**Feedback incorrect**
- Si A : Le dioxyde de carbone est produit par la réaction d'un acide avec un carbonate, non avec un métal. Ici, le gaz dégagé est du dihydrogène $\ce{H2}$.
- Si B : C'est une des réponses correctes.
- Si C : Les métaux nobles, comme l'or $\ce{Au}$ et le platine $\ce{Pt}$, ne réagissent pas avec les acides courants. Seuls certains métaux, comme $\ce{Mg}$, $\ce{Zn}$, $\ce{Fe}$ ou $\ce{Al}$, se dissolvent.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-metaux-parti-ana-001
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: acides-metaux--echange-de-partenaires
date_validation: 2026-09-21
statut: validated
---

**Question**
Un morceau de zinc $\ce{Zn}$ plongé dans de l'acide chlorhydrique se dissout en dégageant du dihydrogène. Lesquelles de ces descriptions, à l'échelle particulaire, sont correctes ?

**Options**
- A. Les atomes de zinc et d'hydrogène « échangent leurs partenaires », sans aucun transfert d'électrons
- B. Les ions $\ce{H3O+}$ prennent des électrons aux atomes de zinc, qui passent en solution sous forme de cations $\ce{Zn^2+}$
- C. Les électrons cédés par le zinc sont captés par des protons, qui forment des molécules $\ce{H2}$
- D. Les atomes de zinc captent des protons $\ce{H+}$ pour former le dihydrogène

**Réponse correcte** : B,C

**Feedback correct**
Les ions $\ce{H3O+}$ arrachent des électrons aux atomes de zinc (B), qui se dissolvent sous forme de cations $\ce{Zn^2+}$. Ces électrons sont captés par des protons, qui forment des molécules $\ce{H2}$ (C).

**Feedback incorrect**
- Si A : Il ne s'agit pas d'un simple échange de partenaires : la réaction est un transfert d'électrons du métal vers les ions $\ce{H3O+}$.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : C'est l'inverse : le zinc cède des électrons, il ne capte pas de protons. Ce sont les protons qui captent les électrons pour former $\ce{H2}$.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-metaux-parti-ana-002
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: acides-metaux--echange-de-partenaires
date_validation: 2026-09-21
statut: validated
---

**Question**
Un morceau d'aluminium $\ce{Al}$ plongé dans de l'acide chlorhydrique se dissout en dégageant du dihydrogène. Lesquelles de ces descriptions, à l'échelle particulaire, sont correctes ?

**Options**
- A. Les ions $\ce{H3O+}$ prennent des électrons aux atomes d'aluminium, qui passent en solution sous forme de cations $\ce{Al^3+}$
- B. Les atomes d'aluminium et d'hydrogène « changent de partenaire », sans transfert d'électrons
- C. Les atomes d'aluminium captent des protons $\ce{H+}$ pour former le dihydrogène
- D. Les électrons pris à l'aluminium sont captés par des protons, qui forment des molécules $\ce{H2}$

**Réponse correcte** : A,D

**Feedback correct**
Les ions $\ce{H3O+}$ arrachent des électrons aux atomes d'aluminium (A), qui se dissolvent sous forme de cations $\ce{Al^3+}$. Ces électrons sont captés par des protons, qui forment des molécules $\ce{H2}$ (D).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Il ne s'agit pas d'un simple changement de partenaire : la réaction est un transfert d'électrons du métal vers les ions $\ce{H3O+}$.
- Si C : C'est l'inverse : l'aluminium cède des électrons, il ne capte pas de protons. Ce sont les protons qui captent les électrons pour former $\ce{H2}$.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-metaux-symbo-app-001
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quelle équation décrit correctement la réaction de l'aluminium $\ce{Al}$ avec l'acide sulfurique $\ce{H2SO4}$ ?

**Options**
- A. $\ce{Al + H2SO4 -> AlSO4 + H2}$
- B. $\ce{2 Al + 3 H2SO4 -> Al2(SO4)3 + 3 H2O}$
- C. $\ce{2 Al + 3 H2SO4 -> Al2(SO4)3 + 3 H2}$
- D. $\ce{2 Al + H2SO4 -> Al2(SO4)3 + H2}$

**Réponse correcte** : C

**Feedback correct**
Un acide et un métal donnent un sel et du dihydrogène. Le sel est $\ce{Al2(SO4)3}$ (deux $\ce{Al^3+}$ pour trois $\ce{SO4^2-}$) et l'équation est équilibrée : 2 Al, 3 S, 12 O et 6 H de chaque côté.

**Feedback incorrect**
- Si A : La formule $\ce{AlSO4}$ est impossible : les charges $\ce{Al^3+}$ et $\ce{SO4^2-}$ imposent $\ce{Al2(SO4)3}$.
- Si B : Le second produit est du dihydrogène $\ce{H2}$, non de l'eau ; l'oxygène n'est d'ailleurs pas conservé (12 atomes à gauche, 15 à droite).
- Si C : C'est la bonne réponse.
- Si D : La formule du sel est correcte, mais l'équation n'est pas équilibrée : il y a 3 atomes de soufre à droite pour un seul à gauche.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-metaux-symbo-app-002
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On fait réagir 2,43 g de magnésium $\ce{Mg}$ ($M = 24{,}31$ g/mol) avec un excès d'acide chlorhydrique : $\ce{Mg + 2 HCl -> MgCl2 + H2}$. Quel volume de dihydrogène est dégagé à TPN ($V_m = 22{,}4$ L/mol) ?

**Options**
- A. 1,12 L
- B. 2,24 L
- C. 4,48 L
- D. 54,4 L

**Réponse correcte** : B

**Feedback correct**
La quantité de magnésium est n(Mg) = 2,43 / 24,31 = 0,100 mol. Le rapport est de 1 mol de $\ce{H2}$ pour 1 mol de $\ce{Mg}$, donc n(H₂) = 0,100 mol. Le volume est V = 0,100 × 22,4 = 2,24 L.

**Feedback incorrect**
- Si A : 1,12 L correspond à 0,050 mol de $\ce{H2}$, soit la moitié de la valeur attendue : le rapport est de 1 mol de $\ce{H2}$ pour 1 mol de $\ce{Mg}$, non de 1 pour 2.
- Si B : C'est la bonne réponse.
- Si C : 4,48 L correspond à 0,200 mol de $\ce{H2}$ : le coefficient 2 de $\ce{HCl}$ a été appliqué à $\ce{H2}$, dont le coefficient est 1.
- Si D : 54,4 L s'obtient en multipliant directement la masse par 22,4 : il faut d'abord convertir la masse en quantité de matière, avec $n = m / M$.

**Référence manuel** : acido-basiques-intro-acides-metaux

---

<!-- ============================================================ -->
<!-- CONCEPT : acides-carbonates — Réaction des acides avec les carbonates -->
<!-- carbonates                                                   -->
<!-- 4 questions obligatoires : macro·T1, parti·T1, symbo·T2,     -->
<!-- symbo·T3                                                     -->
<!-- ============================================================ -->

---
id: q-acides-carbonates-macro-ana-001
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Une pastille effervescente contient de l'acide citrique et de l'hydrogénocarbonate de sodium $\ce{NaHCO3}$. Jetée dans un verre d'eau, elle produit de nombreuses bulles. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Les bulles sont du dihydrogène $\ce{H2}$
- B. L'eau se met à bouillir sous l'effet de la réaction
- C. Les bulles sont du dioxyde de carbone $\ce{CO2}$, produit par la réaction de l'acide avec l'hydrogénocarbonate
- D. La réaction est du même type que celle d'un acide sur du calcaire $\ce{CaCO3}$

**Réponse correcte** : C,D

**Feedback correct**
Un acide qui réagit avec un carbonate ou un hydrogénocarbonate donne un sel, du dioxyde de carbone et de l'eau (C). C'est le même type de réaction que $\ce{2 HCl + CaCO3 -> CaCl2 + CO2 + H2O}$ (D).

**Feedback incorrect**
- Si A : Le dihydrogène est produit par la réaction d'un acide avec un métal, non avec un hydrogénocarbonate. Ici, le gaz est du dioxyde de carbone.
- Si B : L'eau ne bout pas : les bulles sont un gaz produit par la réaction, le dioxyde de carbone, et non de la vapeur d'eau.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-acides-carbonates-parti-ana-001
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
L'acide chlorhydrique attaque le calcaire $\ce{CaCO3}$ avec dégagement de dioxyde de carbone. Lesquelles de ces descriptions, à l'échelle particulaire, sont correctes ?

**Options**
- A. Un proton passe d'un ion $\ce{H3O+}$ à un ion carbonate $\ce{CO3^2-}$, qui joue le rôle de base
- B. Les ions $\ce{H3O+}$ prennent des électrons à l'ion carbonate, ce qui forme du dihydrogène
- C. L'acide carbonique $\ce{H2CO3}$ formé est instable : il se décompose en eau et en dioxyde de carbone
- D. L'ion carbonate cède un proton à un ion $\ce{H3O+}$ : il joue le rôle d'acide

**Réponse correcte** : A,C

**Feedback correct**
L'ion carbonate est une base de Brønsted-Lowry : il capte un proton de $\ce{H3O+}$ (A) et forme $\ce{H2CO3}$. Cet acide instable se décompose en $\ce{H2O}$ et $\ce{CO2}$ (C), le gaz observé.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Il s'agit d'un transfert de proton, non d'un transfert d'électrons, et le gaz dégagé est du dioxyde de carbone, non du dihydrogène.
- Si C : C'est une des réponses correctes.
- Si D : C'est l'inverse : en présence d'un acide, l'ion carbonate capte un proton. C'est une base, non un acide.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-acides-carbonates-symbo-app-001
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Quelle équation décrit correctement la réaction de l'acide nitrique $\ce{HNO3}$ avec le carbonate de sodium $\ce{Na2CO3}$ ?

**Options**
- A. $\ce{HNO3 + Na2CO3 -> NaNO3 + CO2 + H2O}$
- B. $\ce{2 HNO3 + Na2CO3 -> 2 NaNO3 + H2 + CO2}$
- C. $\ce{2 HNO3 + Na2CO3 -> 2 NaNO3 + H2CO3}$
- D. $\ce{2 HNO3 + Na2CO3 -> 2 NaNO3 + CO2 + H2O}$

**Réponse correcte** : D

**Feedback correct**
Un acide et un carbonate donnent un sel, du dioxyde de carbone et de l'eau. L'équation est équilibrée : 2 Na, 2 N, 2 H, 1 C et 9 O de chaque côté.

**Feedback incorrect**
- Si A : L'équation n'est pas équilibrée : il y a 2 atomes de sodium à gauche pour un seul à droite. Il faut 2 $\ce{HNO3}$ et 2 $\ce{NaNO3}$.
- Si B : Le gaz produit n'est pas du dihydrogène, et l'oxygène n'est pas conservé (9 atomes à gauche, 8 à droite) : l'eau manque.
- Si C : L'acide carbonique $\ce{H2CO3}$ est instable : il se décompose en $\ce{H2O}$ et $\ce{CO2}$, qui doivent figurer dans l'équation bilan.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-acides-carbonates-symbo-app-002
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
On verse 100 mL d'acide chlorhydrique $\ce{HCl}$ à 0,250 mol/L sur 3,00 g de carbonate de calcium $\ce{CaCO3}$ ($M = 100{,}09$ g/mol) : $\ce{2 HCl + CaCO3 -> CaCl2 + CO2 + H2O}$. Quel volume de dioxyde de carbone est dégagé à TPA ($V_m = 24{,}5$ L/mol) ?

**Options**
- A. 0,306 L
- B. 0,613 L
- C. 0,734 L
- D. 0,153 L

**Réponse correcte** : A

**Feedback correct**
On a n(HCl) = 0,100 × 0,250 = 0,0250 mol et n(CaCO₃) = 3,00 / 100,09 = 0,0300 mol. Consommer tout le calcaire exigerait 0,0600 mol de $\ce{HCl}$ : l'acide est le réactif limitant. Avec 2 mol de $\ce{HCl}$ pour 1 mol de $\ce{CO2}$, n(CO₂) = 0,0250 / 2 = 0,0125 mol, donc V = 0,0125 × 24,5 = 0,306 L.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : 0,613 L suppose 1 mol de $\ce{CO2}$ par mole de $\ce{HCl}$ : le coefficient 2 de $\ce{HCl}$ a été oublié.
- Si C : 0,734 L s'obtient en prenant le calcaire comme réactif limitant, alors que c'est l'acide qui est en défaut.
- Si D : 0,153 L correspond à une division par 2 appliquée deux fois : la quantité de $\ce{CO2}$ vaut 0,0125 mol, non 0,00625 mol.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---

<!-- ============================================================ -->
<!-- CONCEPT : oxydes-acides-bases — Oxydes acides et oxydes basiques -->
<!-- basiques                                                     -->
<!-- 3 questions obligatoires : macro·T1, parti·T1, symbo·T2      -->
<!-- ============================================================ -->

---
id: q-oxydes-acides-bases-macro-ana-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On brûle du soufre $\ce{S}$ dans un flacon contenant un peu d'eau et du bleu de bromothymol (jaune en milieu acide, bleu en milieu basique). La solution devient jaune. On répète l'expérience avec du magnésium $\ce{Mg}$ : la solution devient bleue. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. La solution jaune est basique
- B. L'oxyde de soufre formé donne, avec l'eau, une solution acide
- C. L'oxyde de magnésium formé donne, avec l'eau, une solution basique
- D. Les acides et les bases ne peuvent être fabriqués qu'en laboratoire

**Réponse correcte** : B,C

**Feedback correct**
Le soufre, un non-métal, brûle en formant un oxyde qui donne avec l'eau une solution acide : le bleu de bromothymol est jaune (B). Le magnésium, un métal, forme un oxyde qui donne une solution basique : l'indicateur est bleu (C).

**Feedback incorrect**
- Si A : Le bleu de bromothymol est jaune en milieu acide, non en milieu basique. La solution jaune est donc acide.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Cette expérience montre le contraire : une simple combustion suivie d'un contact avec l'eau suffit à produire un acide ou une base. Les oxydes de soufre présents dans l'air sont d'ailleurs à l'origine des pluies acides.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-oxydes-acides-bases-parti-ana-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
À l'échelle particulaire, comment expliquer qu'un oxyde de métal donne une solution basique et un oxyde de non-métal une solution acide ? Lesquelles de ces affirmations sont correctes ?

**Options**
- A. L'ion oxyde $\ce{O^2-}$ d'un oxyde de métal est une base forte : il arrache un proton à l'eau ($\ce{O^2- + H2O -> 2 OH-}$)
- B. Un non-métal, très électronégatif, attire les électrons des liaisons O–H de l'eau, ce qui favorise la libération d'un proton
- C. Un oxyde de métal libère des protons $\ce{H+}$ dans l'eau
- D. Un oxyde de non-métal contient des ions $\ce{O^2-}$

**Réponse correcte** : A,B

**Feedback correct**
L'ion $\ce{O^2-}$ des oxydes de métaux capte un proton de l'eau et forme des ions $\ce{OH-}$ : la solution est basique (A). Un non-métal, très électronégatif, attire les électrons des liaisons O–H de l'eau, ce qui libère un proton : la solution est acide (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : C'est l'inverse : un oxyde de métal capte des protons de l'eau et fait apparaître des ions $\ce{OH-}$, ce qui rend la solution basique.
- Si D : Ce sont les oxydes de métaux qui contiennent l'ion $\ce{O^2-}$, non ceux de non-métaux.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-oxydes-acides-bases-symbo-app-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-09-21
statut: validated
---

**Question**
Laquelle de ces équations décrit correctement la réaction d'un oxyde avec l'eau, ainsi que la nature de la solution obtenue ?

**Options**
- A. $\ce{SO3 + H2O -> H2SO4}$ : solution acide
- B. $\ce{MgO + H2O -> Mg(OH)2}$ : solution acide
- C. $\ce{K2O + H2O -> KOH}$ : solution basique
- D. $\ce{SO2 + H2O -> H2SO4}$ : solution acide

**Réponse correcte** : A

**Feedback correct**
$\ce{SO3}$ est un oxyde de non-métal : avec l'eau, il donne un acide, $\ce{H2SO4}$. L'équation est équilibrée (1 S, 4 O et 2 H de chaque côté) et la solution est acide.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : L'équation est équilibrée, mais $\ce{MgO}$ est un oxyde de métal : il donne une base, $\ce{Mg(OH)2}$, et une solution basique, non acide.
- Si C : La solution est bien basique, mais l'équation n'est pas équilibrée : il y a 2 atomes de potassium à gauche pour un seul à droite. L'équation correcte est $\ce{K2O + H2O -> 2 KOH}$.
- Si D : $\ce{SO2}$ donne $\ce{H2SO3}$ avec l'eau, non $\ce{H2SO4}$ : l'oxygène n'est pas conservé (3 atomes à gauche, 4 à droite).

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---

<!-- ============================================================ -->
<!-- SUPER QUESTIONS (chantier 18, Charte §6.2bis) — champ outils: -->
<!-- 6 questions, une par contexte, chaque option testant son      -->
<!-- propre concept (notation tout-ou-rien par concept).           -->
<!-- Validées le 2026-09-21 (relecture Claude + contrôle indépendant). -->
<!-- Contextes inspirés d'annales du bac (labolycee.org) et du     -->
<!-- 1er tour de l'Olympiade suisse de chimie ; données changées. -->
<!-- ============================================================ -->

---
id: q-acides-carbonates-symbo-ana-001
concept: acides-carbonates
outils: A:acides-carbonates, B:acide-base-bronsted-lowry, C:force-acide-base, D:couple-acide-base
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On verse du vinaigre blanc (une solution d'acide acétique $\ce{CH3COOH}$) sur du bicarbonate de sodium $\ce{NaHCO3}$ : une mousse se forme aussitôt, à cause d'un dégagement gazeux. La réaction met en jeu l'acide acétique et l'ion hydrogénocarbonate $\ce{HCO3-}$. Parmi les affirmations suivantes, lesquelles sont exactes ?

**Options**
- A. Le gaz dégagé est du dihydrogène $\ce{H2}$, comme lorsqu'un acide attaque un métal.
- B. L'ion $\ce{HCO3-}$ capte un proton de l'acide acétique : il se comporte comme une base de Brønsted-Lowry.
- C. Puisque cet acide réagit visiblement avec le bicarbonate, l'acide acétique est un acide fort.
- D. L'ion acétate $\ce{CH3COO-}$ est la base conjuguée de l'acide acétique : les deux espèces forment le couple $\ce{CH3COOH}/\ce{CH3COO-}$.

**Réponse correcte** : B, D

**Feedback correct**
B. Dans la réaction $\ce{CH3COOH + HCO3- -> CH3COO- + CO2 + H2O}$, l'acide acétique cède un proton à l'ion $\ce{HCO3-}$ : c'est le rôle d'une base de Brønsted-Lowry. D. L'ion acétate est ce qui reste de l'acide acétique après la perte de son proton : les deux espèces ne diffèrent que d'un proton, ce qui définit un couple acide/base conjugué.

**Feedback incorrect**
- Si A : Le dihydrogène se forme lorsqu'un acide attaque un métal. Avec un carbonate ou un hydrogénocarbonate, l'acide forme de l'acide carbonique $\ce{H2CO3}$, instable, qui se décompose en eau et en dioxyde de carbone $\ce{CO2}$ : c'est ce gaz qui fait mousser.
- Si B : C'est une bonne réponse. L'ion $\ce{HCO3-}$ reçoit le proton cédé par l'acide acétique : il joue le rôle de base de Brønsted-Lowry.
- Si C : Réagir visiblement avec un hydrogénocarbonate ne mesure pas la force d'un acide. L'acide acétique est un acide faible : à 0,1 mol/L, seules 1,3 % de ses molécules cèdent leur proton à l'eau.
- Si D : C'est une bonne réponse. $\ce{CH3COO-}$ est la base conjuguée de $\ce{CH3COOH}$ : les deux espèces ne diffèrent que d'un proton.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-oxydes-acides-bases-symbo-ana-001
concept: oxydes-acides-bases
outils: A:oxydes-acides-bases, B:ph, C:acides-carbonates, D:force-acide-base
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
La combustion de combustibles fossiles rejette du dioxyde de soufre $\ce{SO2}$ dans l'atmosphère. Dissous dans l'eau de pluie, il contribue aux pluies acides, dont le pH est nettement inférieur à celui d'une pluie normale (environ 5,6). Parmi les affirmations suivantes, lesquelles sont exactes ?

**Options**
- A. Le dioxyde de soufre est un oxyde de non-métal : avec l'eau, il forme un acide, $\ce{SO2 + H2O -> H2SO3}$.
- B. Une pluie acide de pH 3,6 est environ 2 fois plus acide qu'une pluie normale de pH 5,6, puisque son pH est inférieur de 2 unités.
- C. Lorsque l'acide de la pluie attaque un monument en calcaire $\ce{CaCO3}$, un gaz se dégage : le dioxyde de carbone $\ce{CO2}$.
- D. Une solution d'acide nitrique $\ce{HNO3}$ à 0,038 mol/L a un pH de 1,42 : cette valeur montre que $\ce{HNO3}$ est un acide fort.

**Réponse correcte** : A, C, D

**Feedback correct**
A. $\ce{SO2}$ est un oxyde de non-métal : il forme un acide avec l'eau, ici l'acide sulfureux $\ce{H2SO3}$. C. Un acide attaque un carbonate selon acide + carbonate → sel + $\ce{CO2}$ + $\ce{H2O}$ : c'est ce qui érode les monuments calcaires. D. Pour un acide fort, la dissociation est totale : $[\ce{H3O+}] = C_0$, donc pH = −log(0,038) = 1,42, exactement la valeur mesurée.

**Feedback incorrect**
- Si A : C'est une bonne réponse. Les oxydes de non-métaux donnent un acide avec l'eau (ceux des métaux donnent une base) : $\ce{SO2 + H2O -> H2SO3}$.
- Si B : Le pH est une échelle logarithmique : 2 unités d'écart correspondent à un facteur 10 × 10 = 100. Une pluie de pH 3,6 contient 100 fois plus d'ions $\ce{H3O+}$ (environ 2,5 × 10⁻⁴ mol/L contre 2,5 × 10⁻⁶ mol/L) qu'une pluie de pH 5,6.
- Si C : C'est une bonne réponse. Acide + carbonate → sel + $\ce{CO2}$ + $\ce{H2O}$ : le gaz dégagé est du dioxyde de carbone.
- Si D : C'est une bonne réponse. Si $\ce{HNO3}$ était un acide faible, $[\ce{H3O+}]$ serait nettement inférieure à 0,038 mol/L et le pH nettement supérieur à 1,42 : la valeur pH = −log(0,038) = 1,42 confirme une dissociation totale.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-force-acide-base-symbo-ana-005
concept: force-acide-base
outils: A:poh, B:force-acide-base, C:acide-base-bronsted-lowry, D:couple-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Une lessive « maison » se prépare avec des cendres de bois, qui contiennent du carbonate de potassium $\ce{K2CO3}$. On dissout 3,0 g de $\ce{K2CO3}$ ($M = 138$ g/mol) dans de l'eau pour obtenir 100 mL de solution S, dont le pH mesuré est de 11,8. L'ion carbonate réagit avec l'eau selon $\ce{CO3^{2-} + H2O <=> HCO3- + OH-}$. Parmi les affirmations suivantes, lesquelles sont exactes ?

**Options**
- A. Le pOH de la solution S vaut 11,8, puisque la solution est basique.
- B. L'ion carbonate est une base faible : seule une petite partie des ions $\ce{CO3^{2-}}$ dissous a capté un proton.
- C. En se dissolvant, $\ce{K2CO3}$ libère directement des ions $\ce{OH-}$ : l'ion carbonate est donc une base d'Arrhenius.
- D. L'acide conjugué de l'ion carbonate est l'acide carbonique $\ce{H2CO3}$.

**Réponse correcte** : B

**Feedback correct**
B. À pH 11,8, le pOH vaut 14 − 11,8 = 2,2, donc $[\ce{OH-}]$ = 0,0063 mol/L. La quantité d'ions carbonate dissous est n = 3,0 / 138 = 0,0217 mol, soit c = 0,0217 / 0,100 = 0,217 mol/L. Chaque ion carbonate qui capte un proton forme un ion $\ce{OH-}$ : environ 3 % seulement des ions ont réagi. Une base forte les aurait tous protonés ($[\ce{OH-}]$ = 0,217 mol/L, pH proche de 13,3) : $\ce{CO3^{2-}}$ est une base faible.

**Feedback incorrect**
- Si A : Le pH de la solution vaut 11,8 ; le pOH s'en déduit par pH + pOH = 14, soit pOH = 14 − 11,8 = 2,2. Une solution basique a un pH élevé et un pOH faible : les deux valeurs se reflètent autour de 7.
- Si B : C'est une bonne réponse. Avec $[\ce{OH-}]$ = 0,0063 mol/L pour 0,217 mol/L d'ions carbonate dissous, environ 3 % seulement ont capté un proton : c'est le comportement d'une base faible.
- Si C : La dissolution de $\ce{K2CO3}$ libère des ions $\ce{K+}$ et $\ce{CO3^{2-}}$ : aucun ion $\ce{OH-}$ n'est libéré directement, ce n'est donc pas une base d'Arrhenius. Les ions $\ce{OH-}$ n'apparaissent que parce que $\ce{CO3^{2-}}$ capte un proton de l'eau : c'est une base de Brønsted-Lowry.
- Si D : L'acide conjugué d'une base ne diffère d'elle que d'un seul proton : pour $\ce{CO3^{2-}}$, c'est $\ce{HCO3-}$ (couple $\ce{HCO3-}/\ce{CO3^{2-}}$). $\ce{H2CO3}$ est l'acide conjugué de $\ce{HCO3-}$.

**Référence manuel** : acido-basiques-intro-force

---
id: q-neutralisation-symbo-ana-002
concept: neutralisation
outils: A:indicateur-colore, B:neutralisation, C:conductivite, D:ph
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On mélange 20,0 mL d'acide chlorhydrique $\ce{HCl}$ à 0,10 mol/L avec 30,0 mL de soude $\ce{NaOH}$ à 0,10 mol/L, en présence de quelques gouttes de bleu de bromothymol (BBT). Parmi les affirmations suivantes sur la solution obtenue, lesquelles sont exactes ?

**Options**
- A. Le BBT est bleu dans la solution finale.
- B. L'acide chlorhydrique est le réactif limitant : c'est la soude qui est en excès.
- C. La solution finale ne conduit pas le courant électrique, puisque l'acide et la base se sont neutralisés.
- D. Le pH de la solution finale est voisin de 12,3.

**Réponse correcte** : A, B, D

**Feedback correct**
B. n(HCl) = 0,0200 × 0,10 = 0,0020 mol et n(NaOH) = 0,0300 × 0,10 = 0,0030 mol : la réaction $\ce{HCl + NaOH -> NaCl + H2O}$ se fait mole à mole, l'acide est donc limitant et il reste 0,0010 mol de $\ce{NaOH}$. D. Ces 0,0010 mol sont dissoutes dans 0,0500 L : $[\ce{OH-}]$ = 0,0010 / 0,0500 = 0,020 mol/L, pOH = 1,70 et pH = 14 − 1,70 = 12,30. A. La solution est basique : le BBT y est bleu (il est jaune en milieu acide).

**Feedback incorrect**
- Si A : C'est une bonne réponse. Le mélange est basique (excès de soude) : le BBT, jaune en milieu acide, y est bleu.
- Si B : C'est une bonne réponse. Il y a 0,0020 mol d'acide pour 0,0030 mol de base : l'acide est entièrement consommé, la soude en excès.
- Si C : Une neutralisation ne supprime pas tous les ions : il reste du sel dissous (ions $\ce{Na+}$ et $\ce{Cl-}$) et, ici, un excès d'ions $\ce{OH-}$. Une solution conduit le courant dès qu'elle contient des ions mobiles : celle-ci conduit bien.
- Si D : C'est une bonne réponse. L'excès de 0,0010 mol de $\ce{NaOH}$ dans 50,0 mL donne $[\ce{OH-}]$ = 0,020 mol/L, pOH = 1,70, donc pH = 12,30.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-ph-symbo-ana-002
concept: ph
outils: A:ph, B:autoprotolyse-eau, C:milieu-acide-neutre-basique, D:poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
Un élève prépare une solution d'acide chlorhydrique $\ce{HCl}$ à $1{,}0 \times 10^{-9}$ mol/L. Il applique la formule $\text{pH} = -\log C_0$ et obtient $\text{pH} = 9$. Parmi les affirmations suivantes, lesquelles sont exactes ?

**Options**
- A. La formule $\text{pH} = -\log C_0$ reste valable à cette concentration : le pH de la solution est bien 9.
- B. Dans l'eau pure, l'autoprotolyse fournit déjà environ $10^{-7}$ mol/L d'ions $\ce{H3O+}$, bien plus que les $10^{-9}$ mol/L apportés par l'acide : elle ne peut pas être négligée.
- C. La solution reste acide, mais son pH est à peine inférieur à 7.
- D. Comme la solution est acide, elle ne contient plus d'ions $\ce{OH-}$ : son pOH n'a pas de valeur.

**Réponse correcte** : B, C

**Feedback correct**
B. L'autoprotolyse de l'eau pure fournit 10⁻⁷ mol/L de $\ce{H3O+}$, cent fois plus que les 10⁻⁹ mol/L apportés par l'acide : ce sont eux qui dominent. C. Les $\ce{H3O+}$ de l'acide s'ajoutent à ceux de l'eau : $[\ce{H3O+}]$ vaut à peine plus de 10⁻⁷ mol/L, donc $[\ce{H3O+}] > [\ce{OH-}]$ : le milieu est acide, mais avec un pH d'environ 7,0, à peine inférieur à 7.

**Feedback incorrect**
- Si A : La formule $\text{pH} = -\log C_0$ suppose que tous les ions $\ce{H3O+}$ viennent de l'acide. Ici elle donne 9, un pH basique pour une solution d'acide : résultat absurde, signe que l'hypothèse ne tient plus, car l'eau fournit bien plus de $\ce{H3O+}$ (10⁻⁷ mol/L) que l'acide (10⁻⁹ mol/L).
- Si B : C'est une bonne réponse. L'autoprotolyse de l'eau fournit 10⁻⁷ mol/L de $\ce{H3O+}$ : c'est cent fois plus que ce que l'acide apporte ici.
- Si C : C'est une bonne réponse. Ajouter un acide ne peut pas rendre l'eau basique : les $\ce{H3O+}$ de l'acide s'ajoutent à ceux de l'eau, le pH passe à peine sous 7.
- Si D : Même dans une solution acide, l'autoprotolyse refabrique des ions $\ce{OH-}$ : ils deviennent rares, mais jamais nuls (ici environ 10⁻⁷ mol/L). La relation pH + pOH = 14 reste valable : le pOH existe toujours (ici environ 7,0).

**Référence manuel** : acido-basiques-intro-ph

---
id: q-acides-metaux-symbo-ana-001
concept: acides-metaux
outils: A:acides-metaux, B:acides-metaux, C:acide-base-bronsted-lowry, D:ph
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-09-21
statut: validated
---

**Question**
On plonge un ruban de magnésium dans de l'acide chlorhydrique $\ce{HCl}$ dilué : des bulles se forment sur le métal, qui se dissout peu à peu. Le gaz recueilli explose avec un léger « pop » à l'approche d'une flamme. Parmi les affirmations suivantes, lesquelles sont exactes ?

**Options**
- A. Un métal noble comme l'or se dissoudrait de la même façon dans cette solution : tous les métaux réagissent avec un acide.
- B. Le gaz est du dihydrogène : $\ce{Mg + 2 HCl -> MgCl2 + H2}$.
- C. Cette transformation est un échange d'électrons entre le magnésium et les ions $\ce{H3O+}$ : ce n'est pas un transfert de proton d'un acide vers une base.
- D. Le pH de la solution diminue au fil de la réaction, puisque le métal libère des ions dans la solution.

**Réponse correcte** : B, C

**Feedback correct**
B. Un acide attaque un métal en formant un sel et du dihydrogène : $\ce{Mg + 2 HCl -> MgCl2 + H2}$ ; le « pop » à la flamme est la signature de $\ce{H2}$. C. Les ions $\ce{H3O+}$ arrachent des électrons au magnésium, qui se dissout sous forme d'ions $\ce{Mg^{2+}}$ : c'est un échange d'électrons, propre à l'oxydo-réduction, alors qu'une réaction acido-basique est un échange de protons.

**Feedback incorrect**
- Si A : Tous les métaux ne réagissent pas avec les acides : les métaux nobles, comme l'or ($\ce{Au}$) ou le platine ($\ce{Pt}$), résistent aux acides courants.
- Si B : C'est une bonne réponse. Acide + métal → sel + dihydrogène : le gaz qui fait « pop » à la flamme est $\ce{H2}$.
- Si C : C'est une bonne réponse. Les ions $\ce{H3O+}$ captent des électrons cédés par le métal : c'est un échange d'électrons (oxydo-réduction), non un transfert de proton.
- Si D : Les ions $\ce{H3O+}$ sont consommés par la réaction : ils captent les électrons cédés par le métal pour former du dihydrogène. $[\ce{H3O+}]$ diminue donc et le pH augmente, il ne diminue pas.

**Référence manuel** : acido-basiques-intro-acides-metaux

<!-- LOT QUESTIONS DIFFICILES (lot-ab.tmp.md, 02.11.2026) — statut to_fix -->

---
id: q-autoprotolyse-eau-macro-ana-301
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-11-02
statut: validated
---

**Question**
Dans l'eau pure à 25 °C, la concentration en ions $\ce{H3O+}$ vaut 1,0 · 10⁻⁷ mol/L. Un litre d'eau pure contient environ 55,5 mol de molécules d'eau. Quelles affirmations sont correctes ?

**Options**
- A. Environ la moitié des molécules d'eau sont ionisées en $\ce{H3O+}$ et $\ce{OH-}$
- B. Un litre d'eau pure contient environ 1,0 · 10⁻⁷ mol d'ions $\ce{H3O+}$
- C. Dans l'eau pure, les concentrations en $\ce{H3O+}$ et en $\ce{OH-}$ sont égales
- D. Il y a environ un ion $\ce{H3O+}$ pour 5 · 10⁸ molécules d'eau : l'autoprotolyse est très peu avancée

**Réponse correcte** : B, C, D

**Feedback correct**
Chaque réaction d'autoprotolyse, $\ce{H2O + H2O <=> H3O+ + OH-}$, produit un ion $\ce{H3O+}$ et un ion $\ce{OH-}$ : leurs concentrations sont égales dans l'eau pure. Le rapport entre les ions formés et les molécules d'eau est de $1{,}0 \cdot 10^{-7} / 55{,}5$, soit environ un ion $\ce{H3O+}$ pour $5{,}5 \cdot 10^{8}$ molécules d'eau : l'eau pure est presque entièrement constituée de molécules $\ce{H2O}$ intactes.

**Feedback incorrect**
- Si A : Au contraire, l'autoprotolyse est extrêmement limitée : il n'y a qu'un ion $\ce{H3O+}$ pour environ 5 · 10⁸ molécules d'eau.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-autoprotolyse-eau-macro-eva-302
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-02
statut: validated
---

**Question**
À 60 °C, le produit $[\ce{H3O+}] \times [\ce{OH-}]$ de l'eau pure vaut 9,6 · 10⁻¹⁴ (contre 1,0 · 10⁻¹⁴ à 25 °C), et le pH de l'eau pure est d'environ 6,5. Un élève affirme : « À 60 °C, l'eau pure est acide, puisque son pH est inférieur à 7 ». Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est correcte : tout pH inférieur à 7 indique une solution acide
- B. L'affirmation est fausse : l'eau pure reste neutre, car $[\ce{H3O+}] = [\ce{OH-}]$
- C. Le pH d'une solution neutre dépend de la température : il vaut 7 à 25 °C seulement
- D. À 60 °C, l'autoprotolyse de l'eau est plus avancée qu'à 25 °C

**Réponse correcte** : B, C, D

**Feedback correct**
L'autoprotolyse produit autant d'ions $\ce{H3O+}$ que d'ions $\ce{OH-}$ : l'eau pure est neutre à toute température. À 60 °C, le produit des concentrations est plus grand : il y a davantage d'ions formés, donc $[\ce{H3O+}]$ vaut environ $3{,}1 \cdot 10^{-7}$ mol/L, soit un pH d'environ 6,5. Le repère « pH = 7 » vaut seulement à 25 °C ; une solution est acide si $[\ce{H3O+}] > [\ce{OH-}]$.

**Feedback incorrect**
- Si A : Le critère « pH inférieur à 7 » n'est valable qu'à 25 °C. Une solution est acide quand $[\ce{H3O+}]$ dépasse $[\ce{OH-}]$ : or ces deux concentrations sont égales dans l'eau pure à toute température.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

<!-- LOT QUESTIONS DIFFICILES (lot-ab2.tmp.md, 02.11.2026) — statut to_fix -->

---
id: q-indicateur-colore-macro-sou-001
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
De quelle couleur est le bleu de bromothymol (BBT) en milieu basique ?

**Options**
- A. Incolore
- B. Bleu
- C. Jaune
- D. Rose fuchsia

**Réponse correcte** : B

**Feedback correct**
Le BBT est jaune en milieu acide et bleu en milieu basique : son nom rappelle sa couleur en milieu basique.

**Feedback incorrect**
- Si A : L'indicateur qui est incolore en milieu acide est la phénolphtaléine, pas le BBT, qui est coloré dans les deux milieux.
- Si B : Cette option est correcte parce que le BBT est bleu en milieu basique.
- Si C : Le BBT est jaune en milieu acide, pas en milieu basique.
- Si D : Le rose fuchsia est la couleur de la phénolphtaléine en milieu basique, pas celle du BBT.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-indicateur-colore-macro-app-001
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
Quelques gouttes de phénolphtaléine, ajoutées à une solution incolore, la colorent en rose fuchsia. On verse ensuite quelques gouttes de bleu de bromothymol (BBT) dans une autre portion de la même solution. Quelle couleur observe-t-on ?

**Options**
- A. Incolore
- B. Jaune
- C. Bleu
- D. Rose fuchsia

**Réponse correcte** : C

**Feedback correct**
La phénolphtaléine rose fuchsia indique une solution basique. Dans une solution basique, le BBT est bleu.

**Feedback incorrect**
- Si A : Le BBT est toujours coloré (jaune ou bleu) : il n'est jamais incolore.
- Si B : Le BBT est jaune en milieu acide. Or la phénolphtaléine ne devient rose fuchsia qu'en milieu basique : la solution n'est pas acide.
- Si C : Cette option est correcte parce que la solution est basique (phénolphtaléine rose fuchsia), et le BBT est bleu en milieu basique.
- Si D : Le rose fuchsia est la couleur de la phénolphtaléine, pas celle du BBT : chaque indicateur a ses propres couleurs. Ici, le BBT est bleu.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-indicateur-colore-macro-app-002
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
On verse un peu d'extrait de chou rouge dans du vinaigre (solution d'acide acétique), puis dans une solution de soude $\ce{NaOH}$. Quelles couleurs observe-t-on, dans cet ordre ?

**Options**
- A. Rouge dans les deux cas
- B. Jaune dans les deux cas
- C. Rouge, puis jaune
- D. Jaune, puis rouge

**Réponse correcte** : C

**Feedback correct**
L'extrait de chou rouge est rouge en milieu acide et jaune en milieu basique. Le vinaigre est acide ; la soude est une base.

**Feedback incorrect**
- Si A : La soude est une base : le chou rouge y est jaune. Il n'est rouge qu'en milieu acide.
- Si B : Le vinaigre est acide : le chou rouge y est rouge. Il n'est jaune qu'en milieu basique.
- Si C : Cette option est correcte parce que le vinaigre, acide, rend l'extrait rouge, et la soude, basique, le rend jaune.
- Si D : Les couleurs sont inversées : le chou rouge est rouge en milieu acide (vinaigre) et jaune en milieu basique (soude).

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-milieu-acide-neutre-basique-macro-sou-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
À 25 °C, une solution aqueuse a un pH de 9. Quel est son caractère ?

**Options**
- A. Acide
- B. Basique
- C. On ne peut pas le savoir sans connaître sa concentration
- D. Neutre

**Réponse correcte** : B

**Feedback correct**
À 25 °C, une solution de pH supérieur à 7 est basique ; elle est neutre à pH 7 et acide en dessous de 7.

**Feedback incorrect**
- Si A : Une solution est acide à pH inférieur à 7. À pH 9, elle est au-dessus de 7.
- Si B : Cette option est correcte parce qu'à 25 °C, un pH supérieur à 7 caractérise une solution basique.
- Si C : Le pH suffit : il est précisément défini à partir de la concentration en ions $\ce{H3O+}$. Il n'y a rien d'autre à connaître pour savoir si la solution est acide, neutre ou basique.
- Si D : La neutralité correspond à pH 7 exactement (à 25 °C), pas à pH 9.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-milieu-acide-neutre-basique-parti-com-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-11-02
statut: validated
---

**Question**
À 25 °C, qu'est-ce qui caractérise une solution basique à l'échelle des ions ?

**Options**
- A. Elle contient autant d'ions $\ce{OH-}$ que d'ions $\ce{H3O+}$
- B. Elle ne contient aucun ion $\ce{H3O+}$
- C. La concentration en ions $\ce{H3O+}$ est supérieure à $1{,}0 \times 10^{-7}$ mol/L
- D. Les ions $\ce{OH-}$ sont plus concentrés que les ions $\ce{H3O+}$

**Réponse correcte** : D

**Feedback correct**
Dans toute solution aqueuse, les ions $\ce{H3O+}$ et $\ce{OH-}$ coexistent. Une solution est basique lorsque $[\ce{OH-}] > [\ce{H3O+}]$, c'est-à-dire $[\ce{H3O+}] < 1{,}0 \times 10^{-7}$ mol/L.

**Feedback incorrect**
- Si A : Cette égalité caractérise une solution neutre, pas une solution basique : dans une solution basique, les ions $\ce{OH-}$ sont plus nombreux que les ions $\ce{H3O+}$.
- Si B : Il reste toujours des ions $\ce{H3O+}$ dans l'eau, même dans une solution très basique : leur concentration est faible, mais jamais nulle ($[\ce{H3O+}][\ce{OH-}] = 1{,}0 \times 10^{-14}$).
- Si C : C'est le contraire : une concentration en $\ce{H3O+}$ supérieure à $1{,}0 \times 10^{-7}$ mol/L correspond à une solution acide.
- Si D : Cette option est correcte parce que le caractère basique se définit par la comparaison des deux ions : les $\ce{OH-}$ dominent les $\ce{H3O+}$.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-milieu-acide-neutre-basique-macro-app-001
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
Une solution A a un pH de 3 et une solution B un pH de 5. Que peut-on dire de leur concentration en ions $\ce{H3O+}$ ?

**Options**
- A. Elle est 100 fois plus grande dans A que dans B
- B. Elle est 100 fois plus grande dans B que dans A
- C. Elle est 2 fois plus grande dans A que dans B
- D. Elle est la même : les deux solutions sont acides

**Réponse correcte** : A

**Feedback correct**
Le pH est un logarithme : une différence de 2 unités correspond à un facteur 100 (10 fois 10). À pH 3, $[\ce{H3O+}] = 10^{-3}$ mol/L ; à pH 5, $10^{-5}$ mol/L. La solution A, de pH plus petit, est la plus riche en $\ce{H3O+}$.

**Feedback incorrect**
- Si A : Cette option est correcte parce que $10^{-3} / 10^{-5} = 100$ : A contient 100 fois plus d'ions $\ce{H3O+}$ que B.
- Si B : Le sens est inversé : un pH plus petit signifie une concentration en $\ce{H3O+}$ plus grande. A est plus riche en $\ce{H3O+}$ que B.
- Si C : Le pH est logarithmique : 2 unités d'écart correspondent à un facteur 100 (10 fois 10), et non à un facteur 2.
- Si D : Les deux solutions sont acides, mais pas de la même façon : leurs concentrations en $\ce{H3O+}$ diffèrent d'un facteur 100.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-oxydes-acides-bases-macro-sou-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
On dissout dans l'eau un oxyde de non-métal, comme le dioxyde de carbone $\ce{CO2}$ ou le dioxyde de soufre $\ce{SO2}$. Quelle est la nature de la solution obtenue ?

**Options**
- A. Basique
- B. Neutre
- C. Elle dépend de l'indicateur coloré utilisé
- D. Acide

**Réponse correcte** : D

**Feedback correct**
Un oxyde de non-métal réagit avec l'eau pour former un acide. C'est l'origine des pluies acides, avec $\ce{SO2}$ et les oxydes d'azote.

**Feedback incorrect**
- Si A : Ce sont les oxydes de métaux qui forment des bases (hydroxydes) avec l'eau, pas les oxydes de non-métaux.
- Si B : Ces oxydes réagissent avec l'eau : ils ne la laissent pas neutre. La solution devient acide.
- Si C : La nature de la solution est une propriété de la solution elle-même. L'indicateur coloré ne fait que la révéler, quel que soit celui qu'on utilise.
- Si D : Cette option est correcte parce qu'un oxyde de non-métal donne un acide au contact de l'eau.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-oxydes-acides-bases-macro-app-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
On ajoute de l'oxyde de sodium $\ce{Na2O}$ à de l'eau contenant quelques gouttes de bleu de bromothymol (BBT). Que se passe-t-il ?

**Options**
- A. La solution devient basique et le BBT devient jaune
- B. La solution devient basique et le BBT devient bleu
- C. La solution devient acide et le BBT devient jaune
- D. La solution devient acide et le BBT devient bleu

**Réponse correcte** : B

**Feedback correct**
Le sodium est un métal : son oxyde réagit avec l'eau pour former une base, l'hydroxyde de sodium. Dans une solution basique, le BBT est bleu.

**Feedback incorrect**
- Si A : La solution est bien basique, mais le BBT est bleu en milieu basique : il n'est jaune qu'en milieu acide.
- Si B : Cette option est correcte parce que $\ce{Na2O}$ (oxyde de métal) donne une solution basique, dans laquelle le BBT est bleu.
- Si C : L'oxyde d'un métal donne une base avec l'eau, pas un acide. Le BBT ne serait donc pas jaune.
- Si D : La couleur bleue du BBT correspond à un milieu basique, pas acide. Et un oxyde de métal ne forme pas d'acide avec l'eau.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-oxydes-acides-bases-symbo-com-001
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-11-02
statut: validated
---

**Question**
Lequel de ces oxydes forme un acide au contact de l'eau ?

**Options**
- A. $\ce{MgO}$
- B. $\ce{K2O}$
- C. $\ce{CO2}$
- D. $\ce{CaO}$

**Réponse correcte** : C

**Feedback correct**
$\ce{CO2}$ est l'oxyde d'un non-métal, le carbone : il réagit avec l'eau pour former de l'acide carbonique, $\ce{CO2 + H2O -> H2CO3}$.

**Feedback incorrect**
- Si A : Le magnésium est un métal : $\ce{MgO}$ est un oxyde basique, qui forme un hydroxyde avec l'eau.
- Si B : Le potassium est un métal : $\ce{K2O}$ est un oxyde basique, qui forme l'hydroxyde de potassium avec l'eau.
- Si C : Cette option est correcte parce que $\ce{CO2}$ est un oxyde de non-métal : il forme un acide avec l'eau.
- Si D : Le calcium est un métal : $\ce{CaO}$ est un oxyde basique, qui forme $\ce{Ca(OH)2}$ avec l'eau.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---
id: q-acides-carbonates-macro-sou-001
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
Quel gaz se dégage lorsqu'on verse du vinaigre sur de la craie (carbonate de calcium) ?

**Options**
- A. Du dioxygène $\ce{O2}$
- B. Du dioxyde de carbone $\ce{CO2}$
- C. Du monoxyde de carbone $\ce{CO}$
- D. Du dihydrogène $\ce{H2}$

**Réponse correcte** : B

**Feedback correct**
Un acide qui attaque un carbonate forme un sel, de l'eau et du dioxyde de carbone : c'est lui qui produit les bulles.

**Feedback incorrect**
- Si A : Le dioxygène n'est pas un produit : les atomes d'oxygène du carbonate se retrouvent dans l'eau et dans le dioxyde de carbone.
- Si B : Cette option est correcte parce qu'un acide réagissant avec un carbonate libère du dioxyde de carbone.
- Si C : Le gaz formé est le dioxyde de carbone $\ce{CO2}$, pas le monoxyde de carbone $\ce{CO}$, qui est un gaz toxique issu des combustions incomplètes.
- Si D : Le dihydrogène se dégage quand un acide attaque un métal, pas un carbonate.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-acides-carbonates-symbo-app-003
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
Pour soulager des aigreurs d'estomac, on utilise le bicarbonate de sodium : $\ce{HCO3- + H3O+ -> CO2 + 2 H2O}$. Lorsque $0{,}0200$ mol d'ions $\ce{HCO3-}$ réagissent avec un excès d'acide, quelles quantités sont consommées et formées ?

**Options**
- A. $0{,}0200$ mol de $\ce{H3O+}$ consommées et $0{,}0400$ mol de $\ce{CO2}$ formées
- B. $0{,}0400$ mol de $\ce{H3O+}$ consommées et $0{,}0200$ mol de $\ce{CO2}$ formées
- C. $0{,}0200$ mol de $\ce{H3O+}$ consommées et $0{,}0100$ mol de $\ce{CO2}$ formées
- D. $0{,}0200$ mol de $\ce{H3O+}$ consommées et $0{,}0200$ mol de $\ce{CO2}$ formées

**Réponse correcte** : D

**Feedback correct**
Les coefficients stœchiométriques sont tous égaux à 1 pour $\ce{HCO3-}$, $\ce{H3O+}$ et $\ce{CO2}$ : chaque ion $\ce{HCO3-}$ consomme un ion $\ce{H3O+}$ et libère une molécule de $\ce{CO2}$.

**Feedback incorrect**
- Si A : La quantité de $\ce{CO2}$ ne peut pas dépasser celle de $\ce{HCO3-}$ : chaque ion $\ce{HCO3-}$ n'apporte qu'un seul atome de carbone.
- Si B : Les ions $\ce{CO3^{2-}}$ consomment deux $\ce{H3O+}$, mais pas $\ce{HCO3-}$ : ici, un seul $\ce{H3O+}$ est consommé par ion $\ce{HCO3-}$.
- Si C : Chaque ion $\ce{HCO3-}$ libère une molécule de $\ce{CO2}$, pas une demi-molécule : la quantité de $\ce{CO2}$ formée est égale à celle de $\ce{HCO3-}$.
- Si D : Cette option est correcte parce que $\ce{HCO3-}$, $\ce{H3O+}$ et $\ce{CO2}$ sont dans le rapport 1 : 1 : 1.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-conductivite-macro-sou-001
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
Laquelle de ces préparations conduit l'électricité ?

**Options**
- A. De l'éthanol $\ce{C2H5OH}$ dissous dans l'eau
- B. Du glucose $\ce{C6H12O6}$ dissous dans l'eau
- C. De l'eau distillée seule
- D. Du chlorure de sodium $\ce{NaCl}$ dissous dans l'eau

**Réponse correcte** : D

**Feedback correct**
Une solution conduit l'électricité si elle contient des ions mobiles. Le chlorure de sodium libère les ions $\ce{Na+}$ et $\ce{Cl-}$ en solution.

**Feedback incorrect**
- Si A : L'éthanol est lui aussi moléculaire : il se dissout sans libérer d'ions, donc la solution ne conduit pas.
- Si B : Le glucose est un composé moléculaire : il reste en molécules neutres dans l'eau et ne libère aucun ion.
- Si C : L'eau distillée contient trop peu d'ions pour conduire le courant de façon notable.
- Si D : Cette option est correcte parce que $\ce{NaCl}$ libère des ions mobiles, $\ce{Na+}$ et $\ce{Cl-}$.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-conductivite-parti-com-002
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-11-02
statut: validated
---

**Question**
L'acide acétique pur ne conduit pas l'électricité, alors que sa solution aqueuse conduit faiblement. Comment l'expliquer ?

**Options**
- A. L'acide acétique pur est une base : il ne libère jamais d'ions
- B. L'acide acétique ne forme des ions qu'en réagissant avec l'eau : sans eau, aucun ion n'est formé
- C. L'eau pure contient déjà beaucoup d'ions qui conduisent le courant
- D. L'acide acétique pur est trop concentré pour que les ions puissent se déplacer

**Réponse correcte** : B

**Feedback correct**
C'est la réaction de l'acide avec l'eau qui forme les ions $\ce{H3O+}$ et $\ce{CH3COO-}$. L'acide acétique pur ne contient pas d'eau : il n'y a donc aucun ion pour transporter le courant.

**Feedback incorrect**
- Si A : L'acide acétique est bien un acide, pas une base. Il ne forme simplement pas d'ions tant qu'il ne réagit pas avec l'eau.
- Si B : Cette option est correcte parce que les ions n'apparaissent que lorsque l'acide réagit avec l'eau.
- Si C : L'eau distillée conduit à peine : elle contient très peu d'ions. Ce sont les ions formés par la réaction de l'acide avec l'eau qui transportent le courant.
- Si D : Le problème n'est pas la concentration : sans eau, aucun ion n'est formé, donc aucun courant ne peut circuler.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-poh-symbo-sou-001
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
À 25 °C, quelle relation lie le pH et le pOH d'une solution aqueuse ?

**Options**
- A. $\text{pH} + \text{pOH} = 7$
- B. $\text{pH} \times \text{pOH} = 14$
- C. $\text{pH} + \text{pOH} = 14$
- D. $\text{pH} - \text{pOH} = 14$

**Réponse correcte** : C

**Feedback correct**
Comme $[\ce{H3O+}][\ce{OH-}] = 1{,}0 \times 10^{-14}$ à 25 °C, la somme $\text{pH} + \text{pOH}$ vaut 14.

**Feedback incorrect**
- Si A : 7 est la valeur du pH et du pOH de l'eau pure, chacun. Leur somme vaut 14.
- Si B : Le produit des concentrations vaut $10^{-14}$, mais ce sont les logarithmes qui s'additionnent : c'est la somme $\text{pH} + \text{pOH}$ qui vaut 14.
- Si C : Cette option est correcte parce qu'en prenant l'opposé du logarithme de $[\ce{H3O+}][\ce{OH-}] = 10^{-14}$, on obtient $\text{pH} + \text{pOH} = 14$.
- Si D : La différence n'est pas constante : elle vaut 0 dans l'eau pure (pH 7, pOH 7). Seule la somme est toujours égale à 14.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-app-003
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-11-02
statut: validated
---

**Question**
À 25 °C, une solution a un pOH de $4{,}00$. Quel est son pH et quel est son caractère ?

**Options**
- A. pH $= 10{,}00$, solution basique
- B. pH $= 4{,}00$, solution basique
- C. pH $= 10{,}00$, solution acide
- D. pH $= 4{,}00$, solution acide

**Réponse correcte** : A

**Feedback correct**
$\text{pH} = 14 - \text{pOH} = 14 - 4{,}00 = 10{,}00$. Un pH supérieur à 7 correspond à une solution basique.

**Feedback incorrect**
- Si A : Cette option est correcte parce que $\text{pH} = 14 - 4{,}00 = 10{,}00$, supérieur à 7 : la solution est basique.
- Si B : Le pH n'est pas égal au pOH : $\text{pH} = 14 - \text{pOH} = 10{,}00$. De plus, un pH de 4,00 correspondrait à une solution acide.
- Si C : Le calcul du pH est juste, mais pas la conclusion : un pH supérieur à 7 correspond à une solution basique, pas acide.
- Si D : Le pOH n'est pas le pH : il faut calculer $\text{pH} = 14 - \text{pOH} = 10{,}00$. Et un pH de 4 serait acide, mais ce n'est pas le pH de cette solution.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-acide-base-arrhenius-parti-sou-001
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: sou
date_validation: 2026-11-02
statut: validated
---

**Question**
Selon Arrhenius, quel ion libéré dans l'eau caractérise une base ?

**Options**
- A. L'ion hydroxyde $\ce{OH-}$
- B. L'ion hydronium $\ce{H3O+}$
- C. L'ion chlorure $\ce{Cl-}$
- D. L'ion sodium $\ce{Na+}$

**Réponse correcte** : A

**Feedback correct**
Pour Arrhenius, une base est une substance qui libère des ions hydroxyde $\ce{OH-}$ en solution aqueuse ; un acide libère des ions $\ce{H+}$ ($\ce{H3O+}$).

**Feedback incorrect**
- Si A : Cette option est correcte parce que, selon Arrhenius, une base libère des ions $\ce{OH-}$ dans l'eau.
- Si B : L'ion $\ce{H3O+}$ caractérise un acide, pas une base.
- Si C : L'ion chlorure est un ion spectateur : il est présent dans $\ce{HCl}$ (un acide) comme dans $\ce{NaCl}$ (un sel), et ne définit pas une base.
- Si D : Le sodium se retrouve dans la soude $\ce{NaOH}$, mais ce n'est pas lui qui rend la solution basique : c'est l'ion $\ce{OH-}$.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acides-metaux-macro-com-001
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: com
date_validation: 2026-11-02
statut: validated
---

**Question**
Parmi ces métaux, lequel ne réagit pas avec l'acide chlorhydrique dilué ?

**Options**
- A. L'or $\ce{Au}$
- B. L'aluminium $\ce{Al}$
- C. Le magnésium $\ce{Mg}$
- D. Le zinc $\ce{Zn}$

**Réponse correcte** : A

**Feedback correct**
Seuls les métaux plus réactifs que l'hydrogène sont attaqués par les ions $\ce{H+}$. L'or, métal noble, n'est pas attaqué par l'acide chlorhydrique dilué.

**Feedback incorrect**
- Si A : Cette option est correcte parce que l'or est un métal noble : les ions $\ce{H+}$ ne l'oxydent pas.
- Si B : L'aluminium réagit avec l'acide chlorhydrique dilué en dégageant du dihydrogène : $\ce{2 Al + 6 HCl -> 2 AlCl3 + 3 H2}$.
- Si C : Le magnésium réagit vivement avec les acides en dégageant du dihydrogène : $\ce{Mg + 2 HCl -> MgCl2 + H2}$.
- Si D : Le zinc est attaqué par l'acide chlorhydrique : $\ce{Zn + 2 HCl -> ZnCl2 + H2}$.

**Référence manuel** : acido-basiques-intro-acides-metaux

<!-- LOT ÉVALUER chap. 7 (27.11.2026) : 12 questions eva, contenu relu et validé par LUM le 27.11.2026 ; statut validated -->

---
id: q-acide-base-arrhenius-symbo-eva-401
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Deux élèves justifient que $\ce{HCl}$ est un acide d'Arrhenius. Léa : « parce que sa formule contient de l'hydrogène ». Tom : « parce que, dans l'eau, il libère des ions $\ce{H+}$ (sous la forme $\ce{H3O+}$) ». Quelles évaluations sont correctes ?

**Options**
- A. Le critère de Léa est insuffisant : le méthane $\ce{CH4}$ contient aussi de l'hydrogène sans être un acide d'Arrhenius
- B. Le critère de Tom est pertinent : il décrit ce qui se passe en solution aqueuse
- C. Les deux critères sont équivalents, car toute substance qui contient de l'hydrogène libère des ions $\ce{H+}$ dans l'eau
- D. La conclusion de Léa est fausse : $\ce{HCl}$ n'est pas un acide d'Arrhenius

**Réponse correcte** : A, B

**Feedback correct**
Un acide d'Arrhenius se définit par ce qu'il libère dans l'eau, les ions $\ce{H+}$, et non par la présence d'hydrogène dans sa formule : $\ce{CH4}$ en contient et ne libère pas d'ions $\ce{H+}$ dans l'eau. La conclusion de Léa est juste (HCl est bien un acide), mais son argument ne la justifie pas ; celui de Tom la justifie.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Beaucoup de substances qui contiennent de l'hydrogène, comme $\ce{CH4}$, ne libèrent aucun ion $\ce{H+}$ dans l'eau : les deux critères ne sont pas équivalents.
- Si D : La conclusion de Léa est juste : $\ce{HCl}$ libère bien des ions $\ce{H+}$ dans l'eau. C'est son argument qui est insuffisant, pas sa conclusion.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-acide-base-bronsted-lowry-parti-eva-402
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Du chlorure d'hydrogène gazeux $\ce{HCl}$ et de l'ammoniac gazeux $\ce{NH3}$ se rencontrent hors de toute solution : une fumée blanche de chlorure d'ammonium solide $\ce{NH4Cl}$ se forme. Un élève affirme : « il n'y a pas d'eau, donc ce n'est pas une réaction acide-base ». Quelles évaluations sont correctes ?

**Options**
- A. La définition d'Arrhenius ne permet pas d'interpréter cette réaction : elle porte sur des ions libérés dans l'eau
- B. La définition de Brønsted-Lowry l'interprète : $\ce{HCl}$ cède un ion $\ce{H+}$ à $\ce{NH3}$
- C. L'affirmation est correcte : sans eau, aucune réaction acide-base n'est possible
- D. La définition de Brønsted-Lowry est fausse, puisqu'elle contredit celle d'Arrhenius

**Réponse correcte** : A, B

**Feedback correct**
Dans cette réaction, $\ce{HCl}$ cède un ion $\ce{H+}$ à $\ce{NH3}$, qui le capte pour former $\ce{NH4+}$ : c'est un transfert d'ions $\ce{H+}$, donc une réaction acide-base au sens de Brønsted-Lowry, même sans eau. La définition d'Arrhenius, limitée aux solutions aqueuses, ne peut pas la décrire.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Une réaction acide-base est un transfert d'ions $\ce{H+}$ ; elle peut avoir lieu sans eau, comme ici entre deux gaz.
- Si D : La définition de Brønsted-Lowry ne contredit pas celle d'Arrhenius : elle la généralise. Tout ce qu'Arrhenius décrit entre aussi dans la définition de Brønsted-Lowry.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-symbo-eva-403
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Un élève affirme : « l'eau est une base, jamais un acide ». On considère les réactions $\ce{HCl + H2O -> Cl- + H3O+}$ et $\ce{NH3 + H2O <=> NH4+ + OH-}$. Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est fausse : dans la seconde réaction, l'eau cède un ion $\ce{H+}$, donc elle joue le rôle d'acide
- B. Dans la première réaction, l'eau capte un ion $\ce{H+}$, donc elle joue le rôle de base
- C. Le rôle d'une espèce chimique est fixe : une espèce est soit un acide, soit une base, quelle que soit la réaction
- D. L'eau appartient à deux couples acide/base : $\ce{H3O+/H2O}$ et $\ce{H2O/OH-}$

**Réponse correcte** : A, B, D

**Feedback correct**
L'eau capte un ion $\ce{H+}$ avec $\ce{HCl}$ (elle est la base du couple $\ce{H3O+/H2O}$) et en cède un à $\ce{NH3}$ (elle est l'acide du couple $\ce{H2O/OH-}$). Une espèce qui peut jouer les deux rôles, selon son partenaire, est dite amphotère.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le rôle dépend de la réaction : l'eau est une base face à $\ce{HCl}$ et un acide face à $\ce{NH3}$.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-force-acide-base-macro-eva-404
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
On mesure le pH de deux solutions de même concentration, 0,10 mol/L : l'acide chlorhydrique $\ce{HCl}$ (pH = 1,0) et l'acide éthanoïque $\ce{CH3COOH}$ (pH ≈ 2,9). Un élève conclut : « $\ce{HCl}$ est un acide plus fort, puisque son pH est plus bas ». Quelles évaluations sont correctes ?

**Options**
- A. La conclusion est justifiée : les concentrations sont égales, donc la différence de pH vient d'une différence d'ionisation des deux acides
- B. Dans la solution de $\ce{HCl}$, $[\ce{H3O+}] = 0{,}10$ mol/L : l'acide est ionisé en totalité
- C. Dans la solution de $\ce{CH3COOH}$, $[\ce{H3O+}]$ est très inférieure à 0,10 mol/L : l'acide n'est que partiellement ionisé
- D. La conclusion est fausse : un acide fort a toujours un pH plus élevé qu'un acide faible

**Réponse correcte** : A, B, C

**Feedback correct**
À concentration égale, la comparaison du pH est valable : $\text{pH} = 1{,}0$ correspond à $[\ce{H3O+}] = 0{,}10$ mol/L, soit une ionisation totale de $\ce{HCl}$, alors que $\text{pH} = 2{,}9$ correspond à environ $1{,}3 \cdot 10^{-3}$ mol/L, soit une ionisation très partielle de $\ce{CH3COOH}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : C'est l'inverse : à concentration égale, plus l'acide est fort, plus il libère d'ions $\ce{H3O+}$, donc plus le pH est bas.

**Référence manuel** : acido-basiques-intro-force

---
id: q-ph-symbo-eva-405
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
À 25 °C, un élève dilue 1000 fois une solution d'acide chlorhydrique de pH = 2, puis dilue encore 1000 fois la solution obtenue. Il annonce : « le pH final est 8 ». Quelles évaluations sont correctes ?

**Options**
- A. Après la première dilution, le pH vaut environ 5
- B. Chaque dilution par 1000 augmente le pH d'une seule unité
- C. Le pH final ne peut pas valoir 8 : ajouter de l'eau à un acide ne le rend pas basique, le pH s'approche de 7 sans le dépasser
- D. Quand la concentration de l'acide devient comparable à celle des ions de l'eau pure ($1{,}0 \cdot 10^{-7}$ mol/L), il faut en tenir compte, et le calcul « pH + 3 » n'est plus valable

**Réponse correcte** : A, C, D

**Feedback correct**
Une dilution par 1000 divise $[\ce{H3O+}]$ par 1000, donc le pH augmente de 3 unités : on passe de 2 à 5. Une seconde dilution donnerait 8 d'après la formule, mais la solution reste acide : à ces concentrations, les ions $\ce{H3O+}$ de l'eau pure ($1{,}0 \cdot 10^{-7}$ mol/L) comptent autant que ceux de l'acide, et le pH final est un peu inférieur à 7.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Diviser la concentration par 1000 augmente le pH de 3 unités, car le pH est le logarithme décimal négatif de $[\ce{H3O+}]$.
- Si C : C'est une bonne réponse.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-eva-406
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
À 25 °C, on mesure pour une solution : pOH = 2,0. Un élève affirme : « le pOH est plus petit que 7, donc la solution est acide ». Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est fausse : à 25 °C, pH + pOH = 14, donc le pH vaut 12
- B. La solution est basique
- C. Un pOH inférieur à 7 indique toujours une solution acide
- D. La concentration en ions $\ce{OH-}$ vaut $1{,}0 \cdot 10^{-2}$ mol/L

**Réponse correcte** : A, B, D

**Feedback correct**
Le pOH mesure les ions $\ce{OH-}$ comme le pH mesure les ions $\ce{H3O+}$ : un pOH bas veut dire beaucoup d'ions $\ce{OH-}$, donc une solution basique. Avec $\text{pH} + \text{pOH} = 14$ à 25 °C, on trouve $\text{pH} = 12$ et $[\ce{OH-}] = 10^{-2}$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : C'est l'inverse : un pOH inférieur à 7 correspond à une concentration en $\ce{OH-}$ supérieure à celle de l'eau pure, donc à une solution basique.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-conductivite-macro-eva-407
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
On mesure la conductivité de deux solutions de même concentration, 0,10 mol/L : l'acide chlorhydrique $\ce{HCl}$ conduit bien, l'acide éthanoïque $\ce{CH3COOH}$ conduit beaucoup moins. Un élève affirme : « l'acide éthanoïque ne libère aucun ion, c'est pourquoi il conduit moins ». Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est fausse : la solution conduit un peu, donc elle contient des ions, formés par une réaction partielle de l'acide avec l'eau
- B. La conductivité plus faible s'explique par une concentration en ions plus faible dans la solution d'acide éthanoïque
- C. La conductivité plus faible montre que la solution d'acide éthanoïque est moins concentrée en soluté
- D. $\ce{HCl}$ conduit mieux parce que presque toutes ses molécules sont ionisées dans l'eau

**Réponse correcte** : A, B, D

**Feedback correct**
La conductivité dépend de la quantité d'ions mobiles. $\ce{HCl}$ est ionisé presque totalement, donc la solution contient beaucoup d'ions. $\ce{CH3COOH}$ ne l'est que partiellement : il y a peu d'ions, mais pas aucun, d'où une conduction faible, et non nulle.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Les deux solutions ont la même concentration de soluté, 0,10 mol/L. La différence vient de la quantité d'ions formés, pas de la quantité d'acide dissous.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-indicateur-colore-macro-eva-408
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Un élève ajoute du bleu de bromothymol à une solution : elle devient verte. Il écrit dans son rapport : « le pH de la solution vaut exactement 7,00 ». Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est excessive : la teinte verte indique seulement que le pH se situe dans la zone de virage de l'indicateur, autour de 7
- B. Pour connaître une valeur de pH précise, il est préférable d'utiliser un pH-mètre
- C. Un indicateur coloré donne toujours la valeur exacte du pH
- D. Si le bleu de bromothymol était jaune, la solution serait basique

**Réponse correcte** : A, B

**Feedback correct**
Un indicateur coloré change de couleur sur un petit intervalle de pH, sa zone de virage : la couleur renseigne sur le caractère acide, neutre ou basique, pas sur la valeur exacte. Le bleu de bromothymol est jaune en milieu acide, bleu en milieu basique, vert entre les deux.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Un indicateur ne donne qu'un encadrement du pH, pas sa valeur exacte.
- Si D : Le bleu de bromothymol est jaune en milieu acide, pas en milieu basique.

**Référence manuel** : acido-basiques-intro-indicateurs

---
id: q-neutralisation-symbo-eva-409
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
À 25 °C, on mélange 100 mL d'acide chlorhydrique $\ce{HCl}$ à 0,10 mol/L et 100 mL de soude $\ce{NaOH}$ à 0,20 mol/L. Un élève affirme : « c'est une neutralisation, la solution finale est neutre ». Quelles évaluations sont correctes ?

**Options**
- A. L'affirmation est fausse : les quantités de matière ne sont pas égales, $n(\ce{HCl}) = 0{,}010$ mol et $n(\ce{NaOH}) = 0{,}020$ mol
- B. Il reste 0,010 mol d'ions $\ce{OH-}$ en excès après la réaction
- C. La solution finale est basique
- D. Une neutralisation donne toujours une solution neutre, quelles que soient les quantités mélangées

**Réponse correcte** : A, B, C

**Feedback correct**
Les ions $\ce{H3O+}$ et $\ce{OH-}$ réagissent un pour un. Avec 0,010 mol de $\ce{H3O+}$ pour 0,020 mol de $\ce{OH-}$, il reste 0,010 mol de $\ce{OH-}$ : la solution est basique. La solution n'est neutre que si les quantités de $\ce{H3O+}$ et de $\ce{OH-}$ sont égales.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : C'est une bonne réponse.
- Si D : La solution finale n'est neutre que si l'acide et la base sont mélangés en proportions stœchiométriques. Ici, la base est en excès.

**Référence manuel** : acido-basiques-intro-neutralisation

---
id: q-acides-metaux-macro-eva-410
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Un fabricant propose de stocker de l'acide chlorhydrique $\ce{HCl}$ dans un récipient en zinc $\ce{Zn}$, « pour son prix avantageux ». Quelles évaluations sont correctes ?

**Options**
- A. C'est une mauvaise idée : le zinc réagit avec l'acide chlorhydrique
- B. Le récipient serait peu à peu attaqué et finirait par se percer
- C. Le gaz qui se dégagerait est du dioxyde de carbone $\ce{CO2}$
- D. Le gaz qui se dégagerait, le dihydrogène $\ce{H2}$, est inflammable : il y aurait un risque d'explosion dans un récipient fermé

**Réponse correcte** : A, B, D

**Feedback correct**
Le zinc réagit avec les ions $\ce{H3O+}$ de l'acide : $\ce{Zn + 2 H3O+ -> Zn^{2+} + H2 + 2 H2O}$. Le métal se dissout et du dihydrogène, gaz inflammable, se forme.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le gaz libéré par l'action d'un acide sur un métal est du dihydrogène $\ce{H2}$. Le dioxyde de carbone se forme avec un carbonate.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-carbonates-macro-eva-411
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Pour détartrer une bouilloire (le tartre est surtout du calcaire $\ce{CaCO3}$), un élève propose d'utiliser de la soude $\ce{NaOH}$, « parce que c'est plus puissant que le vinaigre ». Quelles évaluations sont correctes ?

**Options**
- A. La proposition est mauvaise : le calcaire ne réagit pas avec une base, quelle que soit sa « puissance »
- B. Un acide, comme le vinaigre ou l'acide citrique, convient : il réagit avec le calcaire en formant notamment du dioxyde de carbone
- C. Une base forte réagit avec les carbonates comme le fait un acide, en libérant du $\ce{CO2}$
- D. Les bulles observées avec un acide sont du dioxyde de carbone $\ce{CO2}$

**Réponse correcte** : A, B, D

**Feedback correct**
Ce qui dissout le calcaire, c'est sa réaction avec les ions $\ce{H3O+}$ d'un acide : $\ce{CaCO3 + 2 H3O+ -> Ca^{2+} + CO2 + 3 H2O}$. Une base ne fournit pas d'ions $\ce{H3O+}$ et n'attaque pas le calcaire. Le dégagement de bulles de $\ce{CO2}$ est le signe de la réaction.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Seuls les acides réagissent avec les carbonates en libérant du $\ce{CO2}$ ; une base ne le fait pas.
- Si D : C'est une bonne réponse.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-oxydes-acides-bases-macro-eva-412
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: eva
date_validation: 2026-11-27
statut: validated
---

**Question**
Un lac est acidifié par des pluies chargées en dioxyde de soufre $\ce{SO2}$. Une commune propose d'y répandre de la chaux vive $\ce{CaO}$ pour corriger l'acidité. Quelles évaluations sont correctes ?

**Options**
- A. La proposition est cohérente : $\ce{CaO}$ est l'oxyde d'un métal, il forme avec l'eau une solution basique
- B. L'ajout de chaux peut faire remonter le pH du lac
- C. Pour corriger l'acidité, il faut ajouter un oxyde de non-métal, comme $\ce{SO2}$
- D. La même quantité de chaux peut être répandue dans tous les lacs, sans mesurer leur pH

**Réponse correcte** : A, B

**Feedback correct**
Les oxydes de non-métaux, comme $\ce{SO2}$, donnent des solutions acides dans l'eau ; ceux des métaux, comme $\ce{CaO}$, donnent des solutions basiques. La base apportée par la chaux réagit avec l'acide présent et fait remonter le pH. La quantité à utiliser dépend de l'acidité de chaque lac.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Un oxyde de non-métal comme $\ce{SO2}$ donne une solution acide : il aggraverait l'acidité au lieu de la corriger.
- Si D : Un excès de chaux rendrait le lac basique, ce qui est aussi nuisible. La quantité doit être adaptée à l'acidité de chaque lac, donc au pH mesuré.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---

---
id: q-acide-base-bronsted-lowry-symbo-sou-601
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Selon Brønsted-Lowry, qu'est-ce qu'un acide ?

**Options**
- A. Une espèce capable de céder un ion $\ce{H+}$
- B. Une espèce capable de capter un ion $\ce{H+}$
- C. Une espèce capable de libérer des ions $\ce{OH-}$ dans l'eau
- D. Une espèce capable de céder un électron

**Réponse correcte** : A

**Feedback correct**
Un acide de Brønsted-Lowry cède un proton $\ce{H+}$ ; une base en capte un.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est la définition d'une base.
- Si C : C'est la définition d'une base selon Arrhenius.
- Si D : Le transfert d'électrons relève de l'oxydoréduction, pas des acides et des bases.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

---
id: q-couple-acide-base-symbo-sou-601
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est la base conjuguée de l'acide $\ce{HCl}$ ?

**Options**
- A. $\ce{Cl-}$
- B. $\ce{Cl2}$
- C. $\ce{H2Cl+}$
- D. $\ce{OH-}$

**Réponse correcte** : A

**Feedback correct**
La base conjuguée s'obtient en retirant un $\ce{H+}$ à l'acide : $\ce{HCl -> H+ + Cl-}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le dichlore ne s'obtient pas en retirant un proton.
- Si C : Cette espèce s'obtient en ajoutant un proton, pas en le retirant.
- Si D : Cet ion est la base conjuguée de l'eau, pas de $\ce{HCl}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

---
id: q-autoprotolyse-eau-symbo-sou-601
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle réaction décrit l'autoprotolyse de l'eau ?

**Options**
- A. $\ce{2 H2O <=> H3O+ + OH-}$
- B. $\ce{H2O -> H2 + O2}$
- C. $\ce{H2O + HCl -> H3O+ + Cl-}$
- D. $\ce{H3O+ + OH- -> H2O}$

**Réponse correcte** : A

**Feedback correct**
Une molécule d'eau cède un proton à une autre : l'eau joue à la fois le rôle d'acide et de base.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette réaction est une décomposition, pas un échange de proton.
- Si C : Ici, c'est un acide ajouté qui réagit avec l'eau.
- Si D : C'est la réaction inverse, et il en faut deux molécules d'eau au départ.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

---
id: q-force-acide-base-symbo-sou-601
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Qu'est-ce qui distingue un acide fort d'un acide faible ?

**Options**
- A. Un acide fort réagit totalement avec l'eau, un acide faible seulement en partie
- B. Un acide fort est toujours préparé à une concentration plus élevée qu'un acide faible
- C. Un acide fort cède plusieurs protons
- D. Un acide fort ne se dissocie pas dans l'eau

**Réponse correcte** : A

**Feedback correct**
La force d'un acide mesure sa tendance à céder son proton à l'eau, indépendamment de la quantité dissoute.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La force ne dépend pas de la concentration préparée.
- Si C : Le nombre de protons cédables ne détermine pas la force.
- Si D : C'est l'inverse : il se dissocie complètement.

**Référence manuel** : acido-basiques-intro-force

---

---
id: q-ph-symbo-sou-601
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Comment varie le pH d'une solution quand sa concentration en $\ce{H3O+}$ est multipliée par $10$ ?

**Options**
- A. Il diminue d'une unité
- B. Il augmente d'une unité
- C. Il est multiplié par $10$
- D. Il ne change pas

**Réponse correcte** : A

**Feedback correct**
Comme $\mathrm{pH} = -\log[\ce{H3O+}]$, multiplier $[\ce{H3O+}]$ par $10$ retire une unité au pH.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une concentration plus grande en $\ce{H3O+}$ rend la solution plus acide : le pH baisse.
- Si C : L'échelle de pH est logarithmique, pas proportionnelle.
- Si D : Le pH dépend directement de $[\ce{H3O+}]$.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-neutralisation-symbo-sou-601
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quels sont les produits de la réaction entre l'acide chlorhydrique et la soude ($\ce{NaOH}$) ?

**Options**
- A. Un sel ($\ce{NaCl}$) et de l'eau
- B. Du dihydrogène et un sel
- C. Du dioxyde de carbone et de l'eau
- D. Un acide plus fort et un sel

**Réponse correcte** : A

**Feedback correct**
Une neutralisation entre un acide et une base forme un sel et de l'eau.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le dihydrogène se forme avec un métal, pas avec une base.
- Si C : Le dioxyde de carbone se forme avec un carbonate, pas avec une base.
- Si D : Une neutralisation ne produit pas d'acide plus fort.

**Référence manuel** : acido-basiques-intro-neutralisation

---

---
id: q-acides-metaux-symbo-sou-601
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel gaz se dégage quand un acide réagit avec un métal comme le zinc ?

**Options**
- A. Du dihydrogène $\ce{H2}$
- B. Du dioxygène $\ce{O2}$
- C. Du dioxyde de carbone $\ce{CO2}$
- D. De la vapeur d'eau

**Réponse correcte** : A

**Feedback correct**
Le métal est oxydé en ion métallique, et les ions $\ce{H+}$ de l'acide sont réduits en $\ce{H2}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le dioxygène ne se forme pas dans cette réaction.
- Si C : Ce gaz se forme avec un carbonate, pas avec un métal.
- Si D : L'eau se forme lors d'une neutralisation, pas ici.

**Référence manuel** : acido-basiques-intro-acides-metaux

---

---
id: q-milieu-acide-neutre-basique-symbo-eva-701
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Une solution de pH $3$ est trois fois plus acide qu'une solution de pH $6$. » Quelles affirmations évaluent correctement ce raisonnement ?

**Options**
- A. L'affirmation est fausse : la solution de pH $3$ contient $1000$ fois plus d'ions $\ce{H3O+}$ que celle de pH $6$
- B. Comparer des pH exige de raisonner en puissances de $10$, car l'échelle est logarithmique
- C. L'affirmation est correcte : le pH est proportionnel à l'acidité de la solution
- D. L'affirmation est fausse : la solution de pH $6$ est la plus acide des deux

**Réponse correcte** : A,B

**Feedback correct**
Trois unités de pH d'écart correspondent à un facteur $10^3$ (mille) sur $[\ce{H3O+}]$, et non à un facteur $3$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le pH est un logarithme : des écarts de pH correspondent à des facteurs $10$, pas à des rapports simples.
- Si D : Un pH plus bas correspond à une solution plus acide : celle de pH $3$ l'est davantage.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-acide-base-arrhenius-symbo-app-801
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Laquelle de ces équations montre que $\ce{HNO3}$ est un acide d'Arrhenius ?

**Options**
- A. $\ce{HNO3 -> H+ + NO3-}$ dans l'eau
- B. $\ce{HNO3 -> OH- + NO2+}$ dans l'eau
- C. $\ce{HNO3 -> H2 + NO3}$ dans l'eau
- D. $\ce{HNO3 + H+ -> H2NO3+}$ dans l'eau

**Réponse correcte** : A

**Feedback correct**
Selon Arrhenius, un acide est une substance qui libère des ions $\ce{H+}$ en solution aqueuse.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un acide d'Arrhenius libère des ions $\ce{H+}$, pas des ions $\ce{OH-}$.
- Si C : Il n'y a pas de formation de dihydrogène : c'est l'ion $\ce{H+}$ qui est libéré.
- Si D : Cette équation décrit la fixation d'un proton, et non sa libération.

**Référence manuel** : acido-basiques-intro-arrhenius

---

---
id: q-autoprotolyse-eau-symbo-app-801
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À $25\ ^\circ\text{C}$, $K_e = 1{,}0 \times 10^{-14}$. Dans une solution, $[\ce{H3O+}] = 1{,}0 \times 10^{-9}$ mol/L. Quelle est la concentration en $\ce{OH-}$ ?

**Options**
- A. $1{,}0 \times 10^{-5}$ mol/L
- B. $1{,}0 \times 10^{-23}$ mol/L
- C. $1{,}0 \times 10^{-9}$ mol/L
- D. $1{,}0 \times 10^{-7}$ mol/L

**Réponse correcte** : A

**Feedback correct**
$[\ce{OH-}] = K_e / [\ce{H3O+}] = 10^{-14} / 10^{-9} = 10^{-5}$ mol/L : la solution est basique.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce calcul multiplie les deux concentrations au lieu de diviser $K_e$ par $[\ce{H3O+}]$.
- Si C : Cette valeur serait celle d'une solution où les deux concentrations sont égales, ce qui n'est pas le cas ici.
- Si D : Cette valeur correspond à l'eau pure, non à cette solution basique.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

---
id: q-force-acide-base-symbo-com-801
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi une solution d'acide faible concentrée peut-elle avoir un pH plus bas qu'une solution d'acide fort très diluée ?

**Options**
- A. La force mesure la part de molécules dissociées ; la concentration fixe la quantité d'acide présent
- B. Parce qu'un acide faible est toujours plus corrosif qu'un acide fort, quelle que soit la concentration
- C. Parce que la concentration n'a aucun effet sur le pH d'une solution d'acide faible
- D. Parce qu'un acide fort ne libère jamais de protons si on le dilue

**Réponse correcte** : A

**Feedback correct**
Force et concentration sont deux grandeurs indépendantes : le pH dépend des deux.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La force et le caractère corrosif ne sont pas la même propriété.
- Si C : Le pH dépend aussi de la concentration de l'acide.
- Si D : Un acide fort reste totalement dissocié, même dilué : seul le nombre de protons libérés diminue.

**Référence manuel** : acido-basiques-intro-force

---

---
id: q-poh-symbo-com-801
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Que vaut la somme $\mathrm{pH} + \mathrm{pOH}$ dans une solution aqueuse à $25\ ^\circ\text{C}$ ?

**Options**
- A. $14$, quelle que soit la solution
- B. $7$, quelle que soit la solution
- C. $0$, car le pOH est l'opposé du pH
- D. $14$ seulement si la solution est neutre

**Réponse correcte** : A

**Feedback correct**
Comme $K_e = [\ce{H3O+}][\ce{OH-}] = 10^{-14}$, on obtient $\mathrm{pH} + \mathrm{pOH} = 14$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $7$ est le pH d'une solution neutre, pas la somme du pH et du pOH.
- Si C : Le pOH n'est pas l'opposé du pH ; les deux sont liés par $K_e$.
- Si D : La relation vaut pour toute solution aqueuse à cette température, neutre ou non.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-neutralisation-symbo-com-801
concept: neutralisation
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi le mélange d'un acide fort et d'une base forte en quantités équivalentes est-il neutre à $25\ ^\circ\text{C}$ ?

**Options**
- A. Il ne reste que de l'eau et des ions spectateurs qui n'influencent pas le pH
- B. Parce que les ions $\ce{H3O+}$ et $\ce{OH-}$ restent en excès tous les deux
- C. Parce que le sel formé est toujours un acide faible
- D. Parce que l'eau formée est un acide

**Réponse correcte** : A

**Feedback correct**
La réaction $\ce{H3O+ + OH- -> 2 H2O}$ consomme les deux ions ; les ions restants n'ont pas de caractère acide ou basique.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ils réagissent entre eux pour former de l'eau ; aucun n'est en excès.
- Si C : Le sel d'un acide fort et d'une base forte ne modifie pas le pH.
- Si D : L'eau formée est neutre.

**Référence manuel** : acido-basiques-intro-neutralisation

---

---
id: q-conductivite-symbo-app-801
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Deux solutions de même concentration, $0{,}10$ mol/L, l'une d'acide chlorhydrique, l'autre d'acide éthanoïque. Laquelle conduit le mieux le courant ?

**Options**
- A. L'acide chlorhydrique, car il est totalement dissocié et libère plus d'ions
- B. L'acide éthanoïque, car il contient plus de molécules par litre de solution
- C. Les deux de façon identique, puisque la concentration est la même
- D. Aucune des deux, car un acide n'est pas un conducteur

**Réponse correcte** : A

**Feedback correct**
La conductivité d'une solution dépend de la concentration en ions : un acide fort en libère davantage qu'un acide faible de même concentration.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La conductivité dépend du nombre d'ions, pas du nombre de molécules.
- Si C : L'acide faible ne se dissocie que partiellement : il libère moins d'ions.
- Si D : Les ions libérés rendent la solution conductrice.

**Référence manuel** : acido-basiques-intro-conductivite

---

---
id: q-acides-carbonates-symbo-com-801
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi du vinaigre versé sur du calcaire ($\ce{CaCO3}$) produit-il des bulles ?

**Options**
- A. L'acide réagit avec le carbonate et libère du dioxyde de carbone
- B. Le vinaigre fait bouillir le calcaire
- C. L'acide libère du dihydrogène en réagissant avec le calcium
- D. Le calcaire se dissout sans former de gaz

**Réponse correcte** : A

**Feedback correct**
Les ions carbonate sont des bases : $\ce{CO3^2- + 2 H+ -> CO2 + H2O}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La réaction n'élève pas la température au point de faire bouillir quoi que ce soit.
- Si C : Le dihydrogène se forme avec un métal, pas avec un carbonate.
- Si D : La dissolution s'accompagne ici d'un dégagement de gaz.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---

---
id: q-indicateur-colore-symbo-app-1401
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On ajoute quelques gouttes de bleu de bromothymol à une solution dont le pH vaut $2$ à 25 °C. Quelle couleur observe-t-on ?

**Options**
- A. Jaune
- B. Bleue
- C. Verte
- D. Incolore

**Réponse correcte** : A

**Feedback correct**
En milieu acide, le bleu de bromothymol est jaune.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le bleu de bromothymol est bleu en milieu basique ; un pH de $2$ correspond à un milieu acide.
- Si C : Le bleu de bromothymol est vert en milieu proche de la neutralité, et la solution est ici fortement acide.
- Si D : Le bleu de bromothymol est toujours coloré ; c'est la phénolphtaléine qui est incolore en milieu acide.

**Référence manuel** : acido-basiques-intro-indicateurs

---

---
id: q-indicateur-colore-symbo-sou-1401
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
De quelle couleur est la phénolphtaléine en milieu acide ?

**Options**
- A. Incolore
- B. Rose
- C. Jaune
- D. Bleue

**Réponse correcte** : A

**Feedback correct**
La phénolphtaléine est incolore en milieu acide et rose en milieu basique.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La phénolphtaléine est rose en milieu basique, pas en milieu acide.
- Si C : Le jaune est la couleur du bleu de bromothymol en milieu acide.
- Si D : Le bleu est la couleur du bleu de bromothymol en milieu basique.

**Référence manuel** : acido-basiques-intro-indicateurs

---

---
id: q-milieu-acide-neutre-basique-symbo-app-1401
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À 25 °C, une solution a une concentration $[\ce{H3O+}] = 1{,}0 \times 10^{-4}$ mol/L. Quel est son pH et quel est son caractère ?

**Options**
- A. pH $4$ : la solution est acide
- B. pH $10$ : la solution est basique
- C. pH $4$ : la solution est basique
- D. pH $-4$ : la solution est acide

**Réponse correcte** : A

**Feedback correct**
Le pH vaut $-\log(1{,}0 \times 10^{-4})$, soit $4$ : inférieur à $7$, la solution est acide.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette valeur confond le pH avec le pOH ; le pH se calcule avec la concentration en ions oxonium.
- Si C : Le calcul est juste, mais un pH inférieur à $7$ indique un milieu acide.
- Si D : Le pH vaut l'opposé du logarithme de la concentration, donc $+4$ et non $-4$.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-milieu-acide-neutre-basique-symbo-eva-1401
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Une solution de pH $0$ ne contient aucun ion oxonium $\ce{H3O+}$. » Que penser de cette affirmation ?

**Options**
- A. Elle est fausse : $[\ce{H3O+}]$ vaut alors $1$ mol/L, ce qui est très acide
- B. Elle est correcte : un pH nul signifie qu'il n'y a pas d'ions $\ce{H3O+}$
- C. Elle est fausse : $[\ce{H3O+}]$ vaut alors $0{,}1$ mol/L, ce qui est faiblement acide
- D. Elle est correcte : une solution de pH $0$ est neutre

**Réponse correcte** : A

**Feedback correct**
Le pH vaut $-\log[\ce{H3O+}]$ : pour un pH nul, $[\ce{H3O+}] = 10^{0} = 1$ mol/L.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Un pH nul correspond à une concentration de $10^{0}$, soit $1$ mol/L : c'est une solution très riche en ions.
- Si C : Une concentration de $0{,}1$ mol/L correspond à un pH de $1$, et un tel milieu est déjà nettement acide.
- Si D : Le milieu neutre correspond à un pH de $7$ à 25 °C, pas à $0$.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-oxydes-acides-bases-symbo-ana-1401
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Lesquels de ces oxydes donnent une solution basique lorsqu'ils sont dissous dans l'eau ?

**Options**
- A. $\ce{Na2O}$
- B. $\ce{CaO}$
- C. $\ce{SO2}$
- D. $\ce{CO2}$

**Réponse correcte** : A,B

**Feedback correct**
Les oxydes de métaux comme $\ce{Na2O}$ et $\ce{CaO}$ libèrent des ions hydroxyde dans l'eau.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le dioxyde de soufre est un oxyde de non-métal : il donne une solution acide.
- Si D : Le dioxyde de carbone est un oxyde de non-métal : il donne une solution faiblement acide.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---

---
id: q-oxydes-acides-bases-symbo-sou-1401
concept: oxydes-acides-bases
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel type d'oxyde donne en général une solution basique lorsqu'on le dissout dans l'eau ?

**Options**
- A. Un oxyde de métal
- B. Un oxyde de non-métal
- C. Tous les oxydes, sans exception
- D. Aucun oxyde, car l'eau est neutre

**Réponse correcte** : A

**Feedback correct**
Un oxyde de métal réagit avec l'eau en formant des ions hydroxyde : la solution est basique.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les oxydes de non-métaux donnent des solutions acides.
- Si C : Les oxydes de non-métaux donnent des solutions acides ; le caractère dépend de l'élément.
- Si D : L'eau réagit avec beaucoup d'oxydes, et le milieu cesse alors d'être neutre.

**Référence manuel** : acido-basiques-intro-origine-acides-bases

---

---
id: q-acide-base-arrhenius-symbo-app-1401
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle équation montre que l'hydroxyde de sodium est une base d'Arrhenius ?

**Options**
- A. $\ce{NaOH -> Na+ + OH-}$
- B. $\ce{NaOH -> Na+ + H3O+}$
- C. $\ce{NaOH -> Na + OH}$
- D. $\ce{NaOH -> Na2+ + OH-}$

**Réponse correcte** : A

**Feedback correct**
Dans l'eau, $\ce{NaOH}$ se dissocie en $\ce{Na+}$ et $\ce{OH-}$ : il libère des ions hydroxyde.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une base d'Arrhenius libère des ions hydroxyde ; les ions oxonium caractérisent un acide.
- Si C : Les produits sont des ions : l'équation doit faire apparaître leurs charges.
- Si D : Les charges ne sont pas conservées : $\ce{Na+}$ et $\ce{OH-}$ se compensent exactement.

**Référence manuel** : acido-basiques-intro-arrhenius

---

---
id: q-acides-carbonates-symbo-app-1401
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On fait réagir $0{,}050$ mol de carbonate de calcium $\ce{CaCO3}$ avec un excès d'acide chlorhydrique : $\ce{CaCO3 + 2 HCl -> CaCl2 + CO2 + H2O}$. Quelle quantité de dioxyde de carbone se forme ?

**Options**
- A. $0{,}050$ mol
- B. $0{,}10$ mol
- C. $0{,}025$ mol
- D. $0{,}15$ mol

**Réponse correcte** : A

**Feedback correct**
Les coefficients de $\ce{CaCO3}$ et de $\ce{CO2}$ valent tous deux $1$ : l'acide étant en excès, il se forme $0{,}050$ mol de $\ce{CO2}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat applique le coefficient $2$ de l'acide chlorhydrique, alors que $\ce{CO2}$ a le même coefficient que $\ce{CaCO3}$.
- Si C : Ce résultat divise par $2$ sans raison : les coefficients de $\ce{CaCO3}$ et de $\ce{CO2}$ sont tous deux égaux à $1$.
- Si D : Ce résultat additionne des quantités qui ne s'additionnent pas ; il suffit de comparer les coefficients de $\ce{CaCO3}$ et de $\ce{CO2}$.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---

---
id: q-acides-metaux-symbo-app-1401
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle équation décrit la réaction du fer avec l'acide chlorhydrique, le fer devenant l'ion $\ce{Fe^{2+}}$ ?

**Options**
- A. $\ce{Fe + 2 H+ -> Fe^{2+} + H2}$
- B. $\ce{Fe + 2 H+ -> Fe^{3+} + H2}$
- C. $\ce{Fe + H+ -> Fe^{2+} + H2}$
- D. $\ce{Fe + 2 H+ -> FeH2 + 2 e-}$

**Réponse correcte** : A

**Feedback correct**
Le fer cède deux électrons et les deux ions $\ce{H+}$ forment $\ce{H2}$ : $\ce{Fe + 2 H+ -> Fe^{2+} + H2}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cette équation fait apparaître l'ion $\ce{Fe^{3+}}$, alors que l'énoncé impose $\ce{Fe^{2+}}$ ; de plus les charges ne sont pas conservées.
- Si C : Cette équation n'est pas équilibrée : il faut deux ions $\ce{H+}$ pour former $\ce{H2}$ et compenser la charge $2+$.
- Si D : Aucun hydrure de fer ne se forme ici : le gaz dégagé est le dihydrogène.

**Référence manuel** : acido-basiques-intro-acides-metaux

---

---
id: q-conductivite-symbo-ana-1401
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Lesquelles de ces solutions aqueuses conduisent le courant électrique ?

**Options**
- A. Une solution de chlorure de sodium $\ce{NaCl}$
- B. Une solution d'hydroxyde de potassium $\ce{KOH}$
- C. Une solution de saccharose (sucre)
- D. Une solution d'éthanol

**Réponse correcte** : A,B

**Feedback correct**
Seules les solutions contenant des ions mobiles, comme $\ce{NaCl}$ et $\ce{KOH}$, conduisent le courant.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est une bonne réponse.
- Si C : Le saccharose se dissout sans former d'ions : la solution ne conduit pas le courant.
- Si D : L'éthanol se dissout sans former d'ions : la solution ne conduit pas le courant.

**Référence manuel** : acido-basiques-intro-conductivite

---

---
id: q-couple-acide-base-symbo-app-1401
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est l'acide conjugué de l'ion hydrogénocarbonate $\ce{HCO3-}$ ?

**Options**
- A. $\ce{H2CO3}$
- B. $\ce{CO3^{2-}}$
- C. $\ce{H3O+}$
- D. $\ce{OH-}$

**Réponse correcte** : A

**Feedback correct**
L'acide conjugué d'une base s'obtient en ajoutant un proton : $\ce{HCO3- + H+ -> H2CO3}$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Cet ion est la base conjuguée de $\ce{HCO3-}$ : il a perdu un proton.
- Si C : Cet ion est l'acide conjugué de l'eau et non de l'ion hydrogénocarbonate.
- Si D : Cet ion est la base conjuguée de l'eau et non un acide conjugué de $\ce{HCO3-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---

---
id: q-poh-symbo-app-1401
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À 25 °C, une solution a une concentration $[\ce{OH-}] = 1{,}0 \times 10^{-3}$ mol/L. Quels sont son pOH et son pH ?

**Options**
- A. pOH $= 3$ et pH $= 11$
- B. pOH $= 11$ et pH $= 3$
- C. pOH $= 3$ et pH $= 3$
- D. pOH $= -3$ et pH $= 17$

**Réponse correcte** : A

**Feedback correct**
Le pOH vaut $-\log(1{,}0 \times 10^{-3})$, soit $3$ ; comme pH $+$ pOH $= 14$ à 25 °C, le pH vaut $11$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les deux grandeurs sont permutées : le pOH se calcule avec $[\ce{OH-}]$.
- Si C : Le pH ne vaut pas le pOH ; à 25 °C, leur somme vaut $14$.
- Si D : Le pOH vaut l'opposé du logarithme de la concentration, donc $+3$ et non $-3$.

**Référence manuel** : acido-basiques-intro-ph

---

---
id: q-acide-base-bronsted-lowry-symbo-ana-001
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
On vous propose quatre équations. Dans laquelle l'ion hydrogénosulfite $\ce{HSO3-}$ agit-il comme une base de Brønsted-Lowry dans le sens direct ?

**Options**
- A. $\ce{HSO3- + H2O <=> SO3^{2-} + H3O+}$
- B. $\ce{HSO3- + H3O+ <=> H2SO3 + H2O}$
- C. $\ce{HSO3- + OH- <=> SO3^{2-} + H2O}$
- D. $\ce{HSO3- + NH3 <=> SO3^{2-} + NH4+}$

**Réponse correcte** : B

**Feedback correct**
Une base de Brønsted-Lowry accepte un proton : dans cette équation, $\ce{HSO3-}$ en reçoit un de $\ce{H3O+}$ et devient $\ce{H2SO3}$.

**Feedback incorrect**
- Si A : Ici, $\ce{HSO3-}$ devient $\ce{SO3^{2-}}$ : il a perdu un proton, cédé à l'eau. Il agit donc comme un acide.
- Si B : C'est la bonne réponse.
- Si C : $\ce{HSO3-}$ cède un proton à $\ce{OH-}$ et devient $\ce{SO3^{2-}}$. C'est $\ce{OH-}$ qui joue le rôle de base.
- Si D : $\ce{HSO3-}$ cède un proton à $\ce{NH3}$. La charge négative de $\ce{HSO3-}$ ne suffit pas à en faire une base : il faut regarder s'il gagne ou perd un proton.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-acide-base-bronsted-lowry-symbo-ana-002
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: bronsted-lowry--proton-confondu-electron
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
Parmi les équations suivantes, laquelle représente un transfert de proton entre un acide et une base de Brønsted-Lowry ?

**Options**
- A. $\ce{Zn + Cu^{2+} -> Zn^{2+} + Cu}$
- B. $\ce{Ag+ + Cl- -> AgCl}$
- C. $\ce{CH3NH2 + HBr -> CH3NH3+ + Br-}$
- D. $\ce{2 Na + Cl2 -> 2 NaCl}$

**Réponse correcte** : C

**Feedback correct**
$\ce{HBr}$ cède un proton à $\ce{CH3NH2}$, qui l'accepte et devient $\ce{CH3NH3+}$ : c'est un transfert de proton d'un acide vers une base.

**Feedback incorrect**
- Si A : Le zinc cède des électrons à l'ion cuivre : c'est une réaction d'oxydo-réduction. Aucun proton $\ce{H+}$ n'est échangé.
- Si B : Les deux ions s'associent pour former un solide. Aucune espèce ne cède de proton à une autre.
- Si C : C'est la bonne réponse.
- Si D : Le sodium cède des électrons au dichlore. Un transfert d'électrons n'est pas un transfert de proton.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-acide-base-bronsted-lowry-symbo-ana-003
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: bronsted-lowry--base-prise-pour-acide
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
On considère, dans le sens direct, l'équation $\ce{C5H5N + HNO2 <=> C5H5NH+ + NO2-}$, où $\ce{C5H5N}$ est la pyridine. Quelle analyse des rôles est correcte ?

**Options**
- A. La pyridine est l'acide, car sa formule contient cinq atomes d'hydrogène qu'elle peut céder
- B. $\ce{HNO2}$ est la base, car il se transforme en un ion négatif
- C. La pyridine n'est pas une base, car sa formule ne contient aucun groupe $\ce{OH}$
- D. $\ce{HNO2}$ est l'acide et la pyridine est la base

**Réponse correcte** : D

**Feedback correct**
$\ce{HNO2}$ perd un proton et devient $\ce{NO2-}$ : c'est l'acide. La pyridine gagne ce proton et devient $\ce{C5H5NH+}$ : c'est la base.

**Feedback incorrect**
- Si A : La présence d'atomes d'hydrogène dans une formule ne suffit pas à désigner un acide. Dans le sens direct, la pyridine gagne un proton : elle passe de $\ce{C5H5N}$ à $\ce{C5H5NH+}$.
- Si B : $\ce{HNO2}$ devient un ion négatif précisément parce qu'il a cédé un proton $\ce{H+}$. Il est donc l'acide.
- Si C : La nécessité de libérer $\ce{OH-}$ relève du modèle d'Arrhenius. Selon Brønsted-Lowry, il suffit d'accepter un proton pour être une base, ce que fait la pyridine.
- Si D : C'est la bonne réponse.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-acide-base-bronsted-lowry-symbo-app-002
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
L'acide cyanhydrique $\ce{HCN}$ agit comme un acide de Brønsted-Lowry face à l'eau. Quelle équation traduit cette réaction ?

**Options**
- A. $\ce{HCN + H2O <=> H2CN+ + OH-}$
- B. $\ce{HCN + H2O <=> CN- + H3O+}$
- C. $\ce{HCN + H2O <=> CN+ + H3O-}$
- D. $\ce{HCN + H2O <=> CN^{2-} + H3O^{2+}}$

**Réponse correcte** : B

**Feedback correct**
En tant qu'acide, $\ce{HCN}$ cède un proton $\ce{H+}$ à l'eau : il devient $\ce{CN-}$ et l'eau devient l'ion hydronium $\ce{H3O+}$.

**Feedback incorrect**
- Si A : Dans cette équation, $\ce{HCN}$ gagne un proton et l'eau en perd un : $\ce{HCN}$ y joue le rôle de base, à l'inverse de ce qui est demandé.
- Si B : C'est la bonne réponse.
- Si C : Les charges sont inversées. En perdant $\ce{H+}$, $\ce{HCN}$ devient négatif, et l'eau devient positive en le recevant.
- Si D : Un seul proton, de charge $1+$, est transféré. Les produits ne peuvent donc pas porter des charges $2-$ et $2+$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-acide-base-bronsted-lowry-symbo-app-003
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: app
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
L'ion amidure $\ce{NH2-}$ réagit avec le méthanol $\ce{CH3OH}$ : l'ion amidure joue le rôle de base et le méthanol celui d'acide. Lesquelles de ces affirmations sont correctes pour cette réaction ?

**Options**
- A. L'équation de la réaction s'écrit $\ce{NH2- + CH3OH -> NH3 + CH3O-}$
- B. L'équation de la réaction s'écrit $\ce{NH2- + CH3OH -> NH^{2-} + CH3OH2+}$
- C. L'ion $\ce{CH3O-}$ formé est la base conjuguée du méthanol
- D. Le méthanol joue le rôle d'acide car il cède un ion $\ce{OH-}$ : $\ce{CH3OH -> CH3+ + OH-}$

**Réponse correcte** : A,C

**Feedback correct**
La base $\ce{NH2-}$ accepte un proton et devient $\ce{NH3}$ ; ce proton est cédé par le méthanol, qui devient $\ce{CH3O-}$, d'où l'équation (A). Le méthanol, en perdant $\ce{H+}$, donne sa base conjuguée $\ce{CH3O-}$ (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes : l'ion amidure capte le proton cédé par le méthanol. Si vous ne cochez que A, vous n'avez pas identifié $\ce{CH3O-}$ comme base conjuguée du méthanol (C).
- Si B : Les rôles sont inversés : ici $\ce{NH2-}$ cède un proton au méthanol, alors qu'il doit en accepter un.
- Si C : C'est une des réponses correctes : $\ce{CH3OH}$ et $\ce{CH3O-}$ forment un couple acide/base. Si vous ne cochez que C, vous n'avez pas écrit l'équation complète du transfert (A).
- Si D : Un acide de Brønsted-Lowry cède un proton $\ce{H+}$, pas un ion $\ce{OH-}$. Le méthanol devient $\ce{CH3O-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-bronsted-lowry-symbo-com-002
concept: acide-base-bronsted-lowry
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
Une réaction de Brønsted-Lowry est notée de façon générale $\ce{XH+ + Y -> X + YH+}$. Lesquelles de ces interprétations de cette écriture sont correctes ?

**Options**
- A. $\ce{XH+}$ est l'acide, car il cède un proton et devient $\ce{X}$
- B. $\ce{Y}$ est l'acide, car il se retrouve chargé positivement après la réaction
- C. $\ce{Y}$ est la base, car il accepte un proton et devient $\ce{YH+}$
- D. La charge positive passe de gauche à droite parce que $\ce{Y}$ cède un électron à $\ce{XH+}$

**Réponse correcte** : A,C

**Feedback correct**
Un acide cède un proton et une base l'accepte : $\ce{XH+}$ est donc l'acide (A) et $\ce{Y}$ la base (C).

**Feedback incorrect**
- Si A : Vous avez identifié l'acide, mais un proton cédé doit être reçu : $\ce{Y}$, qui devient $\ce{YH+}$, est la base.
- Si B : $\ce{Y}$ devient positif parce qu'il a reçu un proton $\ce{H+}$. Recevoir un proton caractérise une base.
- Si C : Vous avez identifié la base, mais le proton qu'elle reçoit vient de $\ce{XH+}$, qui est donc l'acide.
- Si D : La charge se déplace avec le proton $\ce{H+}$, qui va de $\ce{XH+}$ vers $\ce{Y}$. Aucun électron n'est échangé comme dans une oxydo-réduction.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-couple-acide-base-parti-ana-002
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
misconception: couple-acide-base--paire-ion-positif-negatif
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
Dans un flacon, des molécules de fluorure d'hydrogène rencontrent des molécules de méthylamine, et chaque rencontre efficace donne deux ions : $\ce{HF + CH3NH2 -> CH3NH3+ + F-}$. En suivant le trajet du proton, laquelle de ces paires de particules forme un couple acide/base conjugué ?

**Options**
- A. $\ce{CH3NH3+}$ et $\ce{F-}$
- B. $\ce{HF}$ et $\ce{CH3NH2}$
- C. $\ce{CH3NH3+}$ et $\ce{CH3NH2}$
- D. $\ce{HF}$ et $\ce{CH3NH3+}$

**Réponse correcte** : C

**Feedback correct**
$\ce{CH3NH3+}$ et $\ce{CH3NH2}$ ne diffèrent que d'un proton $\ce{H+}$ : l'ion est l'acide conjugué de la molécule de méthylamine, qui a accepté ce proton.

**Feedback incorrect**
- Si A : Un ion positif et un ion négatif formés ensemble ne constituent pas pour autant un couple. $\ce{CH3NH3+}$ et $\ce{F-}$ ne se transforment pas l'un en l'autre par le gain ou la perte d'un proton.
- Si B : $\ce{HF}$ et $\ce{CH3NH2}$ sont les deux réactifs, l'un donneur et l'autre accepteur de proton, mais ils appartiennent à deux couples différents.
- Si C : C'est la bonne réponse : les deux particules ne diffèrent que d'un proton.
- Si D : $\ce{HF}$ et $\ce{CH3NH3+}$ sont les deux acides de cette réaction (chacun peut céder un proton), pas un acide et sa base conjuguée.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-couple-acide-base-parti-ana-003
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-11
statut: validated
origine: auto
---

**Question**
Un ion hydrogénophosphate $\ce{HPO4^{2-}}$ rencontre un ion hydroxyde et la réaction suivante se produit : $\ce{HPO4^{2-} + OH- <=> PO4^{3-} + H2O}$. En comparant les particules avant et après le transfert, laquelle de ces analyses est correcte ?

**Options**
- A. $\ce{PO4^{3-}}$ est la base conjuguée de $\ce{HPO4^{2-}}$, qui a cédé un proton
- B. $\ce{H2O}$ est la base conjuguée de $\ce{OH-}$, qui a accepté un proton
- C. $\ce{PO4^{3-}}$ est la base conjuguée de $\ce{OH-}$, car les deux sont des ions négatifs
- D. $\ce{HPO4^{2-}}$ est la base conjuguée de $\ce{PO4^{3-}}$, car il porte moins de charges négatives

**Réponse correcte** : A

**Feedback correct**
En cédant un proton $\ce{H+}$, la particule $\ce{HPO4^{2-}}$ devient $\ce{PO4^{3-}}$ : elles forment le couple $\ce{HPO4^{2-}}/\ce{PO4^{3-}}$.

**Feedback incorrect**
- Si A : C'est la bonne réponse : les deux ions ne diffèrent que du proton cédé.
- Si B : $\ce{OH-}$ a bien accepté un proton, mais la particule obtenue, $\ce{H2O}$, est alors son acide conjugué, puisqu'elle possède un proton de plus.
- Si C : La charge négative commune ne crée pas un couple. Les deux particules d'un couple ne diffèrent que d'un proton : le partenaire de $\ce{OH-}$ dans cette réaction est $\ce{H2O}$.
- Si D : Les rôles sont inversés. $\ce{HPO4^{2-}}$ possède un proton de plus que $\ce{PO4^{3-}}$ : il en est l'acide conjugué.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-couple-acide-base-symbo-ana-003
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: couple-acide-base--conjugue-ecart-plus-dun-proton
date_validation: 2026-12-11
statut: validated
origine: auto
---

**Question**
On vous donne quatre espèces : $\ce{H3AsO4}$, $\ce{H2AsO4-}$, $\ce{HAsO4^{2-}}$ et $\ce{AsO4^{3-}}$. Un camarade les associe deux à deux, en écrivant l'acide en premier. Quelle association respecte la définition d'un couple acide/base conjugué ?

**Options**
- A. $\ce{H3AsO4}/\ce{HAsO4^{2-}}$
- B. $\ce{H2AsO4-}/\ce{AsO4^{3-}}$
- C. $\ce{H3AsO4}/\ce{AsO4^{3-}}$
- D. $\ce{HAsO4^{2-}}/\ce{AsO4^{3-}}$

**Réponse correcte** : D

**Feedback correct**
$\ce{HAsO4^{2-}}$ et $\ce{AsO4^{3-}}$ ne diffèrent que d'un proton $\ce{H+}$ : le premier est l'acide, le second sa base conjuguée.

**Feedback incorrect**
- Si A : Il y a deux protons d'écart entre $\ce{H3AsO4}$ et $\ce{HAsO4^{2-}}$. La base conjuguée de $\ce{H3AsO4}$ est $\ce{H2AsO4-}$.
- Si B : Il y a deux protons d'écart entre $\ce{H2AsO4-}$ et $\ce{AsO4^{3-}}$. La base conjuguée de $\ce{H2AsO4-}$ est $\ce{HAsO4^{2-}}$.
- Si C : Ces deux espèces sont séparées par trois protons. Appartenir à la même famille de formules ne suffit pas pour former un couple.
- Si D : C'est la bonne réponse : un seul proton sépare les deux espèces.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-couple-acide-base-parti-com-003
concept: couple-acide-base
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
misconception: couple-acide-base--paire-ion-positif-negatif
date_validation: 2026-12-11
statut: validated
origine: auto
---

**Question**
Imaginez que vous suivez une seule molécule d'acide nitreux $\ce{HNO2}$ qui devient un ion nitrite $\ce{NO2-}$. Lesquelles de ces descriptions de ce couple sont correctes ?

**Options**
- A. La molécule $\ce{HNO2}$ devient l'ion $\ce{NO2-}$ en cédant un proton à une autre particule
- B. L'ion $\ce{NO2-}$ peut redevenir une molécule $\ce{HNO2}$ en acceptant un proton
- C. La molécule $\ce{HNO2}$ devient l'ion $\ce{NO2-}$ en captant un électron
- D. L'ion $\ce{NO2-}$ doit s'associer à un ion positif pour former avec lui un couple acide/base conjugué

**Réponse correcte** : A,B

**Feedback correct**
Un couple acide/base conjugué réunit deux espèces qui ne diffèrent que d'un proton : l'acide $\ce{HNO2}$ peut le céder (A) et sa base conjuguée $\ce{NO2-}$ peut l'accepter (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes, mais elle ne décrit que le rôle de donneur : la base conjuguée peut aussi reprendre un proton.
- Si B : C'est une des réponses correctes, mais elle ne décrit que le rôle d'accepteur : l'acide du couple peut aussi céder son proton.
- Si C : C'est un proton $\ce{H+}$ qui quitte la molécule, pas un électron qui arrive. La charge devient négative parce qu'une charge positive est partie, et il manque alors un atome d'hydrogène dans la formule.
- Si D : Un couple n'est pas une paire formée d'un ion positif et d'un ion négatif. Le partenaire de $\ce{NO2-}$ dans son couple est la molécule neutre $\ce{HNO2}$.
- Si A et C : La perte du proton est bien décrite, mais aucun électron n'est capté. Vous n'avez pas retenu que $\ce{NO2-}$ peut reprendre un proton.
- Si A et D : La perte du proton est bien décrite, mais le partenaire de $\ce{NO2-}$ est $\ce{HNO2}$, et non un ion positif quelconque.
- Si B et C : Le gain d'un proton par $\ce{NO2-}$ est correct, mais le passage inverse se fait par la perte de ce proton, pas par la capture d'un électron.
- Si B et D : Le gain d'un proton par $\ce{NO2-}$ est correct, et il donne justement son partenaire de couple, $\ce{HNO2}$ : aucun ion positif supplémentaire n'est requis.
- Si C et D : Le couple repose uniquement sur l'échange d'un proton, ni sur un échange d'électron ni sur l'association de charges opposées.
- Si A, B et C : Les deux descriptions par le proton sont justes, mais la transformation n'implique aucune capture d'électron.
- Si A, B et D : Les deux descriptions par le proton sont justes et suffisent à définir le couple : aucun ion positif n'a besoin d'être associé à $\ce{NO2-}$.
- Si A, C et D : Seule la perte du proton est correcte ici. Il manque le gain d'un proton par $\ce{NO2-}$, et le couple ne fait intervenir ni capture d'électron ni ion positif partenaire.
- Si B, C et D : Seul le gain d'un proton est correct ici. Il manque la perte d'un proton par $\ce{HNO2}$, et le couple ne fait intervenir ni capture d'électron ni ion positif partenaire.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acide-base-arrhenius-macro-ana-002
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
On dissout du chlorure d'hydrogène gazeux $\ce{HCl}$ dans l'eau. La solution obtenue conduit le courant électrique et fait virer le papier pH au rouge. Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. La conduction du courant prouve à elle seule que la solution contient un acide d'Arrhenius
- B. Le virage du papier pH au rouge est cohérent avec la présence d'ions $\ce{H+}$ libérés dans l'eau
- C. $\ce{HCl}$ est un acide d'Arrhenius, car il libère des ions $\ce{H+}$ lorsqu'il est dissous dans l'eau
- D. $\ce{HCl}$ est une base d'Arrhenius, car il libère des ions $\ce{Cl-}$ lorsqu'il est dissous dans l'eau

**Réponse correcte** : B,C

**Feedback correct**
Un acide d'Arrhenius se définit par la libération d'ions $\ce{H+}$ dans l'eau (C), ce que le virage du papier pH au rouge confirme (B). La conduction du courant montre seulement la présence d'ions, pas leur nature.

**Feedback incorrect**
- Si A : Beaucoup de solutions conduisent le courant sans contenir d'acide (une solution de sel de cuisine, par exemple) : la conduction révèle des ions, pas des ions $\ce{H+}$.
- Si B : C'est une des réponses correctes. Si vous ne cochez que B, vous n'avez pas relié l'observation à la définition d'Arrhenius (C).
- Si C : C'est une des réponses correctes. Si vous ne cochez que C, vous n'avez pas confronté la définition à l'observation du papier pH (B).
- Si D : Une base d'Arrhenius libère des ions $\ce{OH-}$ dans l'eau. Les ions $\ce{Cl-}$ ne définissent ni un acide ni une base.

**Référence manuel** : acido-basiques-intro-acides-bases

---
id: q-acide-base-arrhenius-macro-ana-003
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
Un technicien compare plusieurs solutions aqueuses incolores utilisées pour détartrer, déboucher ou assaisonner. Lesquelles de ces affirmations sont correctes pour distinguer une définition d'usage d'une définition chimique d'Arrhenius ?

**Options**
- A. Deux solutions aqueuses incolores et d'aspect identique peuvent différer par les ions que la substance dissoute y libère
- B. Une substance est une base d'Arrhenius dès qu'on l'utilise pour déboucher ou nettoyer, même si l'on ignore ce qu'elle libère dans l'eau
- C. Le goût aigre d'un aliment montre qu'il contient une substance qui libère des ions $\ce{OH-}$
- D. Dire d'une substance qu'elle est un acide d'Arrhenius, c'est préciser ce qu'elle libère quand on la dissout dans l'eau : des ions $\ce{H+}$

**Réponse correcte** : A,D

**Feedback correct**
Ce que l'on voit ne dit pas ce qui est libéré : deux solutions incolores peuvent libérer des ions différents (A). La définition d'Arrhenius précise justement cette libération, des ions $\ce{H+}$ pour un acide (D).

**Feedback incorrect**
- Si A : C'est une des réponses correctes : l'aspect ne permet pas d'identifier les ions libérés.
- Si B : L'usage domestique est une observation de terrain. Une base d'Arrhenius se définit par la libération d'ions $\ce{OH-}$ dans l'eau, et non par son emploi.
- Si C : Même en admettant que le goût aigre soit un indice, il ne définit rien, et il ne renvoie pas aux ions $\ce{OH-}$, qui caractérisent les bases.
- Si D : C'est une des réponses correctes : un acide d'Arrhenius libère des ions $\ce{H+}$ en solution aqueuse.

**Référence manuel** : acido-basiques-intro-acides-bases
---
id: q-acide-base-arrhenius-parti-ana-003
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
Quatre flacons sont étiquetés par la formule de la substance qu'ils contiennent. À l'échelle particulaire, laquelle de ces substances libère des ions $\ce{OH-}$ lorsqu'elle est dissoute dans l'eau ?

**Options**
- A. $\ce{C2H5OH}$, car sa formule se termine par un groupe $\ce{OH}$
- B. $\ce{LiOH}$
- C. $\ce{HI}$
- D. $\ce{LiCl}$

**Réponse correcte** : B

**Feedback correct**
$\ce{LiOH}$ est un composé ionique qui libère des ions $\ce{Li+}$ et $\ce{OH-}$ dans l'eau : c'est une base d'Arrhenius.

**Feedback incorrect**
- Si A : Dans $\ce{C2H5OH}$, le groupe $\ce{OH}$ est lié de façon covalente au reste de la molécule et n'est pas libéré sous forme d'ion $\ce{OH-}$. Présenter un groupe $\ce{OH}$ dans la formule ne suffit pas.
- Si B : C'est la bonne réponse : $\ce{LiOH}$ libère des ions $\ce{OH-}$ dans l'eau.
- Si C : $\ce{HI}$ libère des ions $\ce{H+}$ (sous forme $\ce{H3O+}$) : c'est un acide d'Arrhenius, pas une base.
- Si D : $\ce{LiCl}$ libère des ions $\ce{Li+}$ et $\ce{Cl-}$, mais ni $\ce{H+}$ ni $\ce{OH-}$ : ce n'est ni un acide ni une base d'Arrhenius.

**Référence manuel** : acido-basiques-intro-arrhenius
---
id: q-acide-base-arrhenius-parti-com-002
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-14
statut: validated
origine: auto
---

**Question**
À l'échelle particulaire, que se passe-t-il lorsque l'hydroxyde de lithium $\ce{LiOH}$ est dissous dans l'eau, selon la définition d'Arrhenius ?

**Options**
- A. Les ions $\ce{Li+}$ et $\ce{OH-}$ du solide se séparent et se dispersent entourés de molécules d'eau : la substance a libéré des ions $\ce{OH-}$
- B. Le solide se dissocie en ions $\ce{Li+}$ et $\ce{H+}$, ce qui en fait un acide d'Arrhenius
- C. Les entités $\ce{LiOH}$ restent intactes dans l'eau, sans libérer aucun ion
- D. Les molécules d'eau se décomposent en $\ce{H2}$ et $\ce{O2}$ sous l'action de $\ce{LiOH}$

**Réponse correcte** : A

**Feedback correct**
En se dissolvant, $\ce{LiOH}$ libère des ions $\ce{OH-}$ (et des ions $\ce{Li+}$) dans l'eau, ce qui correspond à la définition d'une base d'Arrhenius.

**Feedback incorrect**
- Si A : C'est la bonne réponse : la dissociation de $\ce{LiOH}$ libère des ions $\ce{OH-}$.
- Si B : La formule $\ce{LiOH}$ contient un atome d'hydrogène, mais il fait partie du groupe $\ce{OH-}$ et non d'un ion $\ce{H+}$. La substance libère des ions $\ce{OH-}$ : c'est une base.
- Si C : Si $\ce{LiOH}$ restait intact sans libérer d'ions, il ne serait ni acide ni base au sens d'Arrhenius. Or il se dissocie bien en ions dans l'eau.
- Si D : L'eau n'est pas décomposée en $\ce{H2}$ et $\ce{O2}$ : elle joue le rôle de solvant qui entoure les ions libérés.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-autoprotolyse-eau-parti-com-004
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-15
statut: to_fix
origine: auto
---

**Question**
Lors d'une autoprotolyse de l'eau, une molécule d'eau notée (1) cède un proton à une molécule d'eau voisine notée (2). Que deviennent ces deux molécules ?

**Options**
- A. La molécule (1) devient $\ce{H3O+}$ et la molécule (2) devient $\ce{OH-}$
- B. Les deux molécules deviennent des ions $\ce{H3O+}$
- C. La molécule (1) devient $\ce{OH-}$ et la molécule (2) devient $\ce{H3O+}$
- D. La molécule (1) perd un atome d'hydrogène neutre et devient $\ce{OH}$, la molécule (2) devient $\ce{H3O+}$

**Réponse correcte** : C

**Feedback correct**
La molécule qui cède un proton H⁺ joue le rôle d'acide et devient $\ce{OH-}$ ; celle qui le capte joue le rôle de base et devient $\ce{H3O+}$ : l'eau est amphotère.

**Feedback incorrect**
- Si A : Les rôles sont inversés. Une molécule qui perd un proton perd une charge positive : elle ne peut pas devenir un cation, elle devient $\ce{OH-}$. C'est la molécule qui capte le proton qui devient $\ce{H3O+}$.
- Si B : Un seul proton est transféré, et il ne peut être capté que par une seule molécule. Celle qui l'a cédé devient $\ce{OH-}$, pas $\ce{H3O+}$ ; la charge totale serait d'ailleurs de $+2$ au lieu de $0$.
- Si C : C'est la bonne réponse : la molécule qui cède le proton devient $\ce{OH-}$ et celle qui le capte devient $\ce{H3O+}$.
- Si D : Ce qui est transféré est un proton $\ce{H+}$, c'est-à-dire un atome d'hydrogène privé de son électron, et non un atome d'hydrogène neutre. L'électron reste sur la molécule donneuse, qui devient l'ion $\ce{OH-}$ et non l'espèce neutre $\ce{OH}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-autoprotolyse-eau-symbo-com-004
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-12-15
statut: to_fix
origine: auto
---

**Question**
On considère l'équation $\ce{H2O + H2O <=> H3O+ + OH-}$. Lesquelles de ces lectures de l'équation sont correctes ?

**Options**
- A. La double flèche indique que l'eau se transforme totalement en $\ce{H3O+}$ et $\ce{OH-}$
- B. La charge totale est nulle de chaque côté : la charge $+1$ de $\ce{H3O+}$ compense la charge $-1$ de $\ce{OH-}$
- C. Dans cette équation, l'eau intervient uniquement comme base, car elle capte un proton pour former $\ce{H3O+}$
- D. Dans le sens inverse, $\ce{H3O+}$ cède un proton à $\ce{OH-}$ et on retrouve deux molécules d'eau

**Réponse correcte** : B, D

**Feedback correct**
L'équation respecte la conservation des atomes (4 H et 2 O de chaque côté) et de la charge (0 de chaque côté). La double flèche signifie que la réaction se produit dans les deux sens : le sens inverse est lui aussi un transfert de proton, de $\ce{H3O+}$ vers $\ce{OH-}$.

**Feedback incorrect**
- Si A : La double flèche $\ce{<=>}$ représente une réaction qui se produit dans les deux sens, et non une transformation totale. Dans l'eau pure, très peu de molécules sont transformées en ions.
- Si B : C'est une des deux réponses correctes : elle montre que l'équation respecte la conservation de la charge. Elle est incomplète seule : la lecture du sens inverse (D) est également correcte.
- Si C : Une des deux molécules capte bien un proton (rôle de base), mais l'autre en cède un pour devenir $\ce{OH-}$ (rôle d'acide). L'eau joue donc les deux rôles : elle est amphotère.
- Si D : C'est une des deux réponses correctes : le sens inverse est un transfert de proton de $\ce{H3O+}$ (acide) vers $\ce{OH-}$ (base). Elle est incomplète seule : la conservation de la charge (B) est également à reconnaître.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-force-acide-base-parti-app-002
concept: force-acide-base
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
misconception: force-acide-base--acide-faible-totalement-ionise
date_validation: 2026-12-15
statut: to_fix
origine: auto
---

**Question**
Vous observez, à l'échelle particulaire, deux échantillons de 4 000 particules : l'un d'acide fluorhydrique $\ce{HF}$, l'autre d'acide benzoïque $\ce{C6H5COOH}$, chacun en solution à 0,50 mol/L. Le pourcentage de dissociation est de 3,7 % pour $\ce{HF}$ et de 1,1 % pour $\ce{C6H5COOH}$. Combien de particules ont cédé leur proton dans chaque échantillon, et quel est l'acide le plus fort ?

**Options**
- A. 148 particules de $\ce{HF}$ et 44 particules de $\ce{C6H5COOH}$ ; $\ce{HF}$ est l'acide le plus fort
- B. 148 particules de $\ce{HF}$ et 44 particules de $\ce{C6H5COOH}$ ; les deux acides ont la même force, car ils partent du même nombre de particules
- C. 3 852 particules de $\ce{HF}$ et 3 956 particules de $\ce{C6H5COOH}$ ; $\ce{C6H5COOH}$ est l'acide le plus fort
- D. 4 000 particules de chaque acide, car un acide dissous cède tous ses protons ; les deux acides sont forts

**Réponse correcte** : A

**Feedback correct**
Le nombre de particules ayant cédé leur proton vaut 4 000 × 0,037 = 148 pour $\ce{HF}$ et 4 000 × 0,011 = 44 pour $\ce{C6H5COOH}$. À même concentration et même nombre de particules de départ, la proportion de particules dissociées plus grande pour $\ce{HF}$ indique qu'il cède plus facilement son proton : c'est l'acide le plus fort.

**Feedback incorrect**
- Si A : C'est la bonne réponse : 148 contre 44 particules dissociées, donc $\ce{HF}$ est le plus fort.
- Si B : Les nombres sont corrects, mais la conclusion ne l'est pas. Partir du même nombre de particules permet justement la comparaison : la force se lit dans la proportion de particules dissociées, et elle diffère (3,7 % contre 1,1 %).
- Si C : Vous avez compté les particules restées sous forme $\ce{AH}$ (4 000 − 148 et 4 000 − 44) au lieu de celles qui ont cédé leur proton. Plus un acide garde de particules intactes, plus il est faible : $\ce{C6H5COOH}$ est ici le plus faible.
- Si D : Un acide faible ne se dissocie que partiellement : des molécules $\ce{AH}$ et des ions $\ce{A-}$ coexistent en solution. Seule une dissociation totale (acide fort) donnerait 4 000 particules dissociées, ce qui n'est le cas d'aucun de ces deux acides.

**Référence manuel** : acido-basiques-intro-force

---
id: q-autoprotolyse-eau-parti-com-005
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-16
statut: to_fix
origine: auto
---

**Question**
Dans de l'eau pure, un ion $\ce{H3O+}$ formé par autoprotolyse se retrouve au contact d'un ion $\ce{OH-}$. Que peut-il se passer à l'échelle des particules ?

**Options**
- A. L'ion $\ce{H3O+}$ cède un proton à l'ion $\ce{OH-}$ : les deux particules redonnent deux molécules d'eau
- B. L'ion $\ce{H3O+}$ reste intact indéfiniment : une fois formé, il ne réagit plus avec aucune autre particule
- C. L'ion $\ce{H3O+}$ se décompose en une molécule d'eau et un atome d'hydrogène $\ce{H}$, qui se sépare de l'ion $\ce{OH-}$
- D. L'ion $\ce{H3O+}$ capte un proton à l'ion $\ce{OH-}$, ce qui forme deux molécules $\ce{H3O}$

**Réponse correcte** : A

**Feedback correct**
L'autoprotolyse, $\ce{H2O + H2O <=> H3O+ + OH-}$, est un équilibre : l'ion $\ce{H3O+}$, acide, peut céder un proton à l'ion $\ce{OH-}$, base, et les deux redonnent deux molécules d'eau. Le transfert de proton se fait dans les deux sens.

**Feedback incorrect**
- Si A : C'est la bonne réponse : la réaction inverse de l'autoprotolyse est un transfert de proton de $\ce{H3O+}$ vers $\ce{OH-}$.
- Si B : L'autoprotolyse n'est pas une réaction qui s'arrête après la formation des ions : le signe ⇌ indique que les ions formés se recombinent en molécules d'eau, tandis que d'autres molécules s'ionisent.
- Si C : Ce n'est pas un atome $\ce{H}$ qui est échangé, mais un proton $\ce{H+}$ : la charge de l'ion $\ce{H3O+}$ ne serait pas conservée par une telle décomposition.
- Si D : Cette espèce $\ce{H3O}$ n'existe pas ici et les charges ne sont pas conservées. Dans un transfert de proton, l'acide $\ce{H3O+}$ cède un proton, il n'en capte pas à l'ion $\ce{OH-}$ qui est une base.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-autoprotolyse-eau-symbo-com-005
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-12-16
statut: to_fix
origine: auto
---

**Question**
Un élève doit noter dans son cahier que l'eau pure échange des protons avec elle-même. Lesquelles de ces écritures peuvent convenir ?

**Options**
- A. $\ce{H2O + H2O <=> H3O+ + OH-}$
- B. $\ce{H2O <=> H+ + OH-}$
- C. $\ce{2 H2O -> 2 H2 + O2}$
- D. $\ce{H2O + H2O <=> H3O+ + OH}$

**Réponse correcte** : A, B

**Feedback correct**
Les deux écritures conservent les atomes et les charges et traduisent un même échange de proton : A le montre entre deux molécules d'eau avec l'ion hydronium $\ce{H3O+}$, B note le proton sous la forme simplifiée $\ce{H+}$.

**Feedback incorrect**
- Si A : C'est une des réponses correctes, mais pas la seule : l'écriture B décrit le même phénomène avec le proton noté $\ce{H+}$ au lieu de $\ce{H3O+}$. Ne retenir que A suppose que la notation $\ce{H+}$ désigne autre chose qu'un proton en solution aqueuse.
- Si B : C'est une des réponses correctes, mais pas la seule : l'écriture A détaille l'échange de proton entre deux molécules d'eau, avec l'ion hydronium $\ce{H3O+}$, forme sous laquelle le proton existe dans l'eau. Ne retenir que B laisse de côté la participation de la seconde molécule d'eau.
- Si C : Cette équation décrit la décomposition de l'eau en dihydrogène et dioxygène, pas un échange de proton : aucun ion n'apparaît et l'eau ne joue pas le rôle d'acide et de base.
- Si D : Les charges ne sont pas conservées : à gauche la charge totale est nulle, à droite elle vaut +1 car $\ce{OH}$ est neutre. Le produit basique de l'autoprotolyse est l'ion $\ce{OH-}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-milieu-acide-neutre-basique-macro-ana-002
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-12-17
statut: to_fix
origine: auto
---

**Question**
À 25 °C, on mesure le pH de quatre liquides du quotidien. Lesquelles de ces affirmations sont correctes ?

**Options**
- A. Le vinaigre blanc (pH 2,9) est acide
- B. Le lait (pH 6,6) est neutre, car son pH est proche de 7
- C. Le sang (pH 7,4) est légèrement basique
- D. L'eau distillée (pH 7,0) est acide, car elle contient des ions $\ce{H3O+}$

**Réponse correcte** : A,C

**Feedback correct**
À 25 °C, le critère est strict : acide si le pH est inférieur à 7, neutre s'il vaut 7, basique s'il dépasse 7. Le vinaigre (2,9) est donc acide (A) et le sang (7,4), même proche de 7, est légèrement basique (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : Seul un pH égal à 7 correspond à une solution neutre à 25 °C : 6,6 est inférieur à 7, le lait est très légèrement acide, même si son pH est proche de 7.
- Si C : C'est une des réponses correctes.
- Si D : Les ions $\ce{H3O+}$ sont présents dans toute solution aqueuse, y compris l'eau distillée : leur présence ne décide de rien. À pH 7,0, les ions $\ce{H3O+}$ et $\ce{OH-}$ sont aussi concentrés l'un que l'autre : l'eau est neutre.

**Référence manuel** : acido-basiques-intro-ph
---
id: q-milieu-acide-neutre-basique-parti-app-002
concept: milieu-acide-neutre-basique
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: app
date_validation: 2026-12-17
statut: to_fix
origine: auto
---

**Question**
À 25 °C, une solution aqueuse est neutre. Quelles sont les concentrations en ions $\ce{H3O+}$ et $\ce{OH-}$ dans cette solution ?

**Options**
- A. $[\ce{H3O+}] = [\ce{OH-}] = 1{,}0 \times 10^{-7}$ mol/L
- B. $[\ce{H3O+}] = 1{,}0 \times 10^{-7}$ mol/L et $[\ce{OH-}] = 0$ mol/L
- C. $[\ce{H3O+}] = [\ce{OH-}] = 0$ mol/L
- D. $[\ce{H3O+}] = [\ce{OH-}] = 1{,}0 \times 10^{-14}$ mol/L

**Réponse correcte** : A

**Feedback correct**
Une solution est neutre lorsque $[\ce{H3O+}] = [\ce{OH-}]$. À 25 °C, leur produit vaut $1{,}0 \times 10^{-14}$, donc chaque concentration vaut $\sqrt{1{,}0 \times 10^{-14}} = 1{,}0 \times 10^{-7}$ mol/L.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Les ions $\ce{OH-}$ ne disparaissent jamais d'une solution aqueuse : l'autoprotolyse de l'eau en produit sans cesse. Une solution neutre contient autant d'ions $\ce{OH-}$ que d'ions $\ce{H3O+}$, et non aucun.
- Si C : Une solution neutre n'est pas dépourvue d'ions : l'autoprotolyse de l'eau fournit toujours les deux ions, en quantités égales ($1{,}0 \times 10^{-7}$ mol/L chacun à 25 °C).
- Si D : $1{,}0 \times 10^{-14}$ est la valeur du produit $[\ce{H3O+}] \times [\ce{OH-}]$, non celle de chaque concentration : chacune vaut la racine carrée de ce produit, soit $1{,}0 \times 10^{-7}$ mol/L.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-poh-symbo-ana-004
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-12-17
statut: to_fix
origine: auto
---

**Question**
À 25 °C, une solution aqueuse est acide. Lesquelles de ces valeurs de pOH sont possibles pour cette solution ?

**Options**
- A. pOH = 3,0
- B. pOH = 9,5
- C. pOH = 12,0
- D. pOH = 7,0

**Réponse correcte** : B,C

**Feedback correct**
Une solution acide a un pH inférieur à 7, donc un pOH supérieur à 7 puisque $\text{pH} + \text{pOH} = 14$ à 25 °C : un pOH de 9,5 correspond à un pH de 4,5 (B) et un pOH de 12,0 à un pH de 2,0 (C).

**Feedback incorrect**
- Si A : Un pOH de 3,0 correspond à un pH de 11,0 : la solution est basique. Un pOH faible signale une solution riche en ions $\ce{OH-}$, donc basique, non acide.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Un pOH de 7,0 correspond à un pH de 7,0 : la solution est neutre, ni acide ni basique.

**Référence manuel** : acido-basiques-intro-ph
---
id: q-poh-symbo-ana-005
concept: poh
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: poh--ph-acidite-poh-basicite
date_validation: 2026-12-17
statut: validated
origine: auto
---

**Question**
À 25 °C, on compare deux solutions : S1 a un pH de 11,2 et S2 a un pOH de 4,5. Quelle affirmation est correcte ?

**Options**
- A. S1 est plus basique que S2, car son pOH (2,8) est plus petit que celui de S2
- B. S2 est plus basique que S1, car 4,5 est plus petit que 11,2
- C. S2 est acide, car son pOH est inférieur à 7
- D. S1 et S2 sont aussi basiques l'une que l'autre, car pH + pOH = 14 dans chacune

**Réponse correcte** : A

**Feedback correct**
Pour comparer, on exprime les deux solutions avec la même grandeur : S1 a un pOH de 14 − 11,2 = 2,8 et S2 un pH de 14 − 4,5 = 9,5. La plus basique est celle dont le pH est le plus élevé, donc le pOH le plus faible : S1.

**Feedback incorrect**
- Si A : C'est la bonne réponse.
- Si B : Vous comparez un pOH (4,5) à un pH (11,2), qui ne sont pas sur la même échelle. S2 a un pH de 14 − 4,5 = 9,5, inférieur à celui de S1 : elle est moins basique.
- Si C : Un pOH inférieur à 7 correspond à un pH supérieur à 7 : S2 (pH 9,5) est basique, non acide.
- Si D : La relation pH + pOH = 14 est vraie pour toute solution à 25 °C, mais elle ne rend pas deux solutions équivalentes : S1 (pH 11,2) et S2 (pH 9,5) n'ont pas la même basicité.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-ph-macro-ana-002
concept: ph
sous-partie: 7B
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: ph--echelle-lineaire
date_validation: 2026-12-18
statut: to_fix
origine: auto
---

**Question**
Vous mesurez à 25 °C, avec un pH-mètre étalonné, le pH de trois liquides : une boisson A (pH 3,0), une boisson B (pH 5,0) et de l'eau pure C (pH 7,0). Laquelle de ces affirmations est correcte ?

**Options**
- A. La boisson A est 2 fois plus acide que la boisson B
- B. La boisson A contient 100 fois plus d'ions $\ce{H3O+}$ que la boisson B
- C. L'eau pure C, de pH 7,0, ne contient aucun ion $\ce{H3O+}$
- D. Diluer 10 fois la boisson A avec de l'eau pure fait passer son pH à 30

**Réponse correcte** : B

**Feedback correct**
Le pH vaut $-\log[\ce{H3O+}]$ : un écart de 2 unités de pH correspond à un facteur $10^2 = 100$ sur la concentration en $\ce{H3O+}$, la boisson A en contient donc 100 fois plus que la boisson B.

**Feedback incorrect**
- Si A : L'échelle de pH n'est pas linéaire, elle est logarithmique. Passer de pH 5 à pH 3 multiplie [$\ce{H3O+}$] par 100, pas par 2.
- Si B : C'est la bonne réponse : deux unités de pH d'écart correspondent à un facteur 100 sur [$\ce{H3O+}$].
- Si C : Une solution neutre n'est pas dépourvue d'ions $\ce{H3O+}$ : à 25 °C, l'eau pure contient $\ce{H3O+}$ et $\ce{OH-}$ en quantités égales, chacun à $10^{-7}$ mol/L (autoprotolyse de l'eau).
- Si D : Diluer une solution acide diminue [$\ce{H3O+}$] et fait donc augmenter le pH, mais d'une seule unité pour une dilution par 10 (de 3,0 à 4,0). Le pH ne se multiplie pas : il varie comme le logarithme de la concentration, et une solution acide diluée ne devient jamais basique.

**Référence manuel** : acido-basiques-intro-ph

---
id: q-acide-base-arrhenius-symbo-ana-003
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
date_validation: 2026-12-20
statut: to_fix
origine: auto
---

**Question**
Vous devez montrer que le bromure d'hydrogène $\ce{HBr}$ est un acide d'Arrhenius. Vous vérifiez, pour chaque équation proposée, la conservation des atomes et des charges ainsi que la nature de l'ion libéré. Laquelle de ces équations représente correctement sa dissolution dans l'eau ?

**Options**
- A. $\ce{HBr -> H+ + Br-}$
- B. $\ce{HBr -> H+ + Br}$
- C. $\ce{HBr -> H+ + Br2-}$
- D. $\ce{HBr -> H- + Br+}$

**Réponse correcte** : A

**Feedback correct**
Les atomes sont conservés (un H, un Br de chaque côté), la charge totale est nulle de part et d'autre ($+1 - 1 = 0$), et l'ion libéré est $\ce{H+}$, ce qui caractérise un acide d'Arrhenius.

**Feedback incorrect**
- Si A : C'est la bonne réponse : atomes et charges sont conservés et l'ion libéré est $\ce{H+}$.
- Si B : La charge n'est pas conservée : le membre de gauche est neutre, celui de droite vaut $+1$. Le brome qui reste après le départ de $\ce{H+}$ est l'ion $\ce{Br-}$, pas un atome neutre.
- Si C : Les atomes ne sont pas conservés : il y a un seul atome de brome à gauche et deux à droite. L'ion formé est $\ce{Br-}$.
- Si D : La charge totale est bien nulle, mais l'ion libéré est $\ce{H-}$ et non $\ce{H+}$. Un acide d'Arrhenius libère des ions $\ce{H+}$, et le brome ne peut pas devenir $\ce{Br+}$ en gardant l'électron cédé à l'hydrogène.

**Référence manuel** : acido-basiques-intro-arrhenius
---
id: q-acide-base-arrhenius-parti-com-003
concept: acide-base-arrhenius
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-20
statut: validated
origine: auto
---

**Question**
À l'échelle particulaire, que se passe-t-il lorsque l'hydroxyde de baryum $\ce{Ba(OH)2}$ solide est dissous dans l'eau, selon la définition d'Arrhenius ?

**Options**
- A. Chaque unité $\ce{Ba(OH)2}$ se dissocie en un ion $\ce{Ba^2+}$ et deux ions $\ce{OH-}$ : c'est la libération d'ions $\ce{OH-}$ qui en fait une base
- B. Chaque unité $\ce{Ba(OH)2}$ libère un ion $\ce{Ba^2+}$ et un seul ion $\ce{OH-}$, l'autre groupe $\ce{OH}$ restant lié au baryum
- C. Chaque unité $\ce{Ba(OH)2}$ libère des ions $\ce{H+}$, car sa formule contient des atomes d'hydrogène
- D. Les unités $\ce{Ba(OH)2}$ restent intactes et sont simplement dispersées entre les molécules d'eau, sans libérer d'ions

**Réponse correcte** : A

**Feedback correct**
Selon Arrhenius, une base libère des ions $\ce{OH-}$ en solution aqueuse. Ici, $\ce{Ba(OH)2}$ donne un ion $\ce{Ba^2+}$ et deux ions $\ce{OH-}$ par unité, ce qui conserve les atomes et la charge.

**Feedback incorrect**
- Si A : C'est la bonne réponse : l'unité $\ce{Ba(OH)2}$ libère $\ce{Ba^2+}$ et deux $\ce{OH-}$.
- Si B : La charge ne serait pas conservée : $\ce{Ba^2+}$ et un seul $\ce{OH-}$ donnent $+1$, alors que l'unité de départ est neutre. Les deux groupes $\ce{OH}$ sont libérés sous forme d'ions $\ce{OH-}$.
- Si C : La présence d'atomes d'hydrogène dans la formule ne fait pas un acide. Ici, l'hydrogène est dans le groupe $\ce{OH}$ libéré sous forme d'ion $\ce{OH-}$, ce qui caractérise une base.
- Si D : Une base d'Arrhenius agit précisément en libérant des ions $\ce{OH-}$ dans l'eau. Une simple dispersion d'unités intactes ne décrit pas ce qui se passe et n'expliquerait pas le caractère basique de la solution.

**Référence manuel** : acido-basiques-intro-arrhenius

---
id: q-autoprotolyse-eau-parti-com-006
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-20
statut: to_fix
origine: auto
---

**Question**
Lors de l'autoprotolyse de l'eau, une molécule $\ce{H2O}$ se transforme en ion $\ce{OH-}$. Quelle description compare correctement cet ion à la molécule dont il provient ?

**Options**
- A. Il a perdu un atome d'hydrogène entier, électron compris, et il reste électriquement neutre
- B. Il a perdu un proton $\ce{H+}$ et il conserve l'atome d'oxygène : il porte donc une charge négative
- C. Il a gagné un électron sans avoir perdu de proton, et il contient toujours deux atomes d'hydrogène
- D. Il a perdu l'atome d'oxygène et il ne contient plus que de l'hydrogène

**Réponse correcte** : B

**Feedback correct**
Une base de Brønsted-Lowry capte un proton ; ici, la molécule d'eau qui devient $\ce{OH-}$ est celle qui a cédé un proton $\ce{H+}$ (le noyau d'hydrogène seul) à l'autre molécule. Elle garde les électrons de la liaison rompue et son atome d'oxygène, d'où la charge $-1$.

**Feedback incorrect**
- Si A : Ce qui est transféré est un proton $\ce{H+}$, sans son électron. L'électron reste sur la particule qui cède le proton, ce qui la rend négative et non neutre.
- Si B : C'est la bonne réponse : perte d'un proton, oxygène conservé, charge $-1$.
- Si C : L'ion $\ce{OH-}$ ne contient qu'un atome d'hydrogène : il a perdu un proton, il n'en a pas gardé deux. Sa charge négative vient de cette perte, pas d'un électron ajouté.
- Si D : L'atome d'oxygène reste dans l'ion $\ce{OH-}$. Seul un proton quitte la molécule d'eau, aucun atome d'oxygène n'est perdu.

**Référence manuel** : acido-basiques-intro-bronsted-lowry
---
id: q-autoprotolyse-eau-symbo-com-006
concept: autoprotolyse-eau
sous-partie: 7A
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: com
date_validation: 2026-12-20
statut: to_fix
origine: auto
---

**Question**
Un élève veut contrôler que l'équation $\ce{H2O + H2O <=> H3O+ + OH-}$ est bien écrite. Lesquelles de ces vérifications sont exactes ?

**Options**
- A. Les atomes sont conservés : il y a 4 atomes d'hydrogène et 2 atomes d'oxygène de chaque côté
- B. La charge totale est conservée : elle est nulle à gauche, et à droite les charges $+1$ et $-1$ se compensent
- C. La charge totale n'est pas conservée : elle passe de 0 à gauche à $+2$ à droite, puisque deux ions apparaissent
- D. La double flèche indique que toute l'eau est transformée en ions $\ce{H3O+}$ et $\ce{OH-}$

**Réponse correcte** : A, B

**Feedback correct**
Une équation chimique doit conserver les atomes et la charge. Ici, $2\,\ce{H2O}$ contient 4 H et 2 O, comme $\ce{H3O+} + \ce{OH-}$ ; la charge vaut $0$ avant et $(+1) + (-1) = 0$ après.

**Feedback incorrect**
- Si A : Cette vérification est exacte, mais elle ne suffit pas : il faut aussi contrôler la charge, qui est conservée elle aussi (réponse B).
- Si B : Cette vérification est exacte, mais elle ne suffit pas : il faut aussi contrôler les atomes, qui sont conservés (réponse A).
- Si C : Il faut additionner les charges algébriquement : $+1$ et $-1$ donnent 0, et non $+2$. La charge totale est donc bien conservée.
- Si D : La double flèche signale une réaction limitée qui s'équilibre, et non une transformation totale. Dans l'eau pure, presque toutes les molécules restent sous forme $\ce{H2O}$.

**Référence manuel** : acido-basiques-intro-bronsted-lowry

---
id: q-acides-metaux-macro-ana-002
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
misconception: acides-metaux--echange-de-partenaires
date_validation: 2026-12-20
statut: validated
origine: auto
---

**Question**
Vous plongez un clou en fer $\ce{Fe}$ dans de l'acide sulfurique $\ce{H2SO4}$ dilué, en excès de clou, et vous suivez le pH de la solution avec un pH-mètre pendant la réaction. Des bulles apparaissent sur le clou. Laquelle de ces observations est cohérente avec la réaction ?

**Options**
- A. Le pH de la solution diminue peu à peu
- B. Le pH de la solution augmente peu à peu
- C. La masse du clou augmente, car l'hydrogène se dépose sur le métal à la place du fer
- D. Le gaz dégagé est du dioxygène $\ce{O2}$, qui ravive une allumette incandescente

**Réponse correcte** : B

**Feedback correct**
La réaction consomme des ions $\ce{H3O+}$ de l'acide : leur concentration diminue, donc le pH augmente peu à peu (B).

**Feedback incorrect**
- Si A : Une diminution du pH signifierait que la solution devient plus acide. Or les ions $\ce{H3O+}$ sont consommés par la réaction avec le métal, donc le milieu devient moins acide.
- Si B : C'est la bonne réponse.
- Si C : L'hydrogène ne « prend pas la place » du fer. Le fer cède des électrons aux ions $\ce{H3O+}$, passe en solution sous forme d'ions $\ce{Fe^{2+}}$ et le clou perd de la masse. Il ne la gagne pas.
- Si D : Le gaz dégagé est du dihydrogène $\ce{H2}$, qui détone au contact d'une flamme. Le dioxygène n'est pas produit par la réaction d'un acide avec un métal.

**Référence manuel** : acido-basiques-intro-acides-metaux
---
id: q-acides-metaux-symbo-ana-002
concept: acides-metaux
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: symbo
type: ana
misconception: acides-metaux--echange-de-partenaires
date_validation: 2026-12-20
statut: to_fix
origine: auto
---

**Question**
Du zinc $\ce{Zn}$ réagit avec une solution d'acide sulfurique diluée, qui contient des ions $\ce{H3O+}$ et des ions $\ce{SO4^{2-}}$. Lesquelles de ces affirmations sont exactes ?

**Options**
- A. L'équation $\ce{Zn + 2 H3O+ -> Zn^{2+} + H2 + 2 H2O}$ est équilibrée en charges : la charge totale vaut $+2$ de chaque côté
- B. Les ions sulfate $\ce{SO4^{2-}}$ n'apparaissent pas dans l'équation ionique, car ils ne participent pas à la réaction
- C. Le zinc est réduit : il capte des électrons fournis par les ions $\ce{H3O+}$
- D. L'équation $\ce{Zn + H3O+ -> Zn^{2+} + H2 + H2O}$ est équilibrée, puisque chaque élément figure des deux côtés

**Réponse correcte** : A,B

**Feedback correct**
Dans l'équation ionique, la charge $+2$ à gauche (deux $\ce{H3O+}$) égale celle de droite ($\ce{Zn^{2+}}$), ce qui valide l'équilibrage en charges (A). Les ions $\ce{SO4^{2-}}$ restent inchangés : ce sont des ions spectateurs, absents de l'équation ionique (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes. L'équilibrage en charges est vérifié, mais l'affirmation B est aussi exacte : les ions sulfate sont spectateurs.
- Si B : C'est une des réponses correctes. Les ions sulfate sont spectateurs, mais l'affirmation A est aussi exacte : la charge est conservée dans l'équation ionique donnée.
- Si C : Le sens du transfert est inversé. Le zinc cède deux électrons et devient $\ce{Zn^{2+}}$ (il est oxydé), et ce sont les ions $\ce{H3O+}$ qui captent ces électrons pour former $\ce{H2}$.
- Si D : Avoir les mêmes éléments des deux côtés ne suffit pas. Ici le nombre d'atomes ne s'équilibre pas (2 H à droite contre 3 à gauche pour $\ce{H3O+}$ seul) et la charge non plus ($+1$ à gauche, $+2$ à droite). Il faut 2 $\ce{H3O+}$ pour 1 $\ce{Zn}$.

**Référence manuel** : acido-basiques-intro-acides-metaux

---
id: q-acides-carbonates-macro-ana-002
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: macro
type: ana
date_validation: 2026-12-22
statut: validated
origine: auto
---

**Question**
Un jardinier veut savoir si la terre de son potager contient un carbonate. Il dépose du jus de citron sur trois échantillons de terre prélevés à des endroits différents. L'échantillon 1 mousse aussitôt, les échantillons 2 et 3 restent inchangés. Il recueille le gaz de l'échantillon 1 et le fait barboter dans de l'eau de chaux, qui se trouble. Quelle conclusion est correcte ?

**Options**
- A. L'échantillon 1 contient un carbonate : l'acide du jus de citron l'a attaqué et a dégagé du dioxyde de carbone $\ce{CO2}$
- B. Le gaz est du dihydrogène $\ce{H2}$, produit par l'attaque d'un métal de la terre par l'acide
- C. Les bulles montrent que la terre de l'échantillon 1 est elle-même très acide
- D. En remplaçant le jus de citron par de l'eau pure, on observerait les mêmes bulles sur l'échantillon 1

**Réponse correcte** : A

**Feedback correct**
Un acide qui réagit avec un carbonate libère du dioxyde de carbone, gaz qui trouble l'eau de chaux. Seul l'échantillon 1 a donc réagi, ce qui indique la présence d'un carbonate.

**Feedback incorrect**
- Si A : C'est la bonne réponse : le dégagement de gaz qui trouble l'eau de chaux est la signature de $\ce{CO2}$ formé par un acide sur un carbonate.
- Si B : Le dihydrogène se forme par action d'un acide sur un métal, et il ne trouble pas l'eau de chaux. Le gaz qui la trouble est le dioxyde de carbone, formé ici par action de l'acide sur un carbonate.
- Si C : Ce n'est pas la terre qui est acide : c'est l'acide ajouté, le jus de citron, qui réagit avec le carbonate. Un sol riche en carbonate est plutôt basique.
- Si D : L'eau pure ne contient pas d'acide en quantité notable et ne provoque pas cette effervescence. C'est la présence de l'acide du citron qui déclenche la réaction avec le carbonate.

**Référence manuel** : acido-basiques-intro-acides-carbonates
---
id: q-acides-carbonates-parti-ana-002
concept: acides-carbonates
sous-partie: 7D
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
On verse un excès de solution d'acide chlorhydrique dans une solution de carbonate de potassium $\ce{K2CO3}$ : un gaz se dégage. En considérant les entités présentes dans le mélange (ions et molécules), lesquelles de ces affirmations sont correctes ?

**Options**
- A. L'ion carbonate $\ce{CO3^2-}$ cède un proton aux ions $\ce{H3O+}$
- B. L'ion carbonate $\ce{CO3^2-}$ capte un proton cédé par un ion $\ce{H3O+}$ : il joue le rôle de base de Brønsted-Lowry
- C. Les ions $\ce{K+}$ et $\ce{Cl-}$ ne participent pas au transfert de proton et restent présents en solution
- D. Les ions $\ce{Cl-}$ captent les protons des ions $\ce{H3O+}$, ce qui libère le gaz

**Réponse correcte** : B,C

**Feedback correct**
L'ion carbonate est une base de Brønsted-Lowry : il capte un proton de $\ce{H3O+}$, ce qui conduit finalement à $\ce{CO2}$ et à de l'eau (B). Les ions $\ce{K+}$ et $\ce{Cl-}$ sont des ions spectateurs : ils restent en solution (C).

**Feedback incorrect**
- Si A : Le sens du transfert est inversé. L'ion $\ce{CO3^2-}$ n'a pas de proton à céder : il en capte un, c'est donc une base et non un acide.
- Si B : C'est une des réponses correctes, mais elle ne suffit pas. Il faut aussi identifier les ions qui ne participent pas au transfert de proton, c'est-à-dire $\ce{K+}$ et $\ce{Cl-}$ (C).
- Si C : C'est une des réponses correctes, mais elle ne suffit pas. Il faut aussi identifier l'entité qui capte le proton : l'ion carbonate, base de Brønsted-Lowry (B).
- Si D : L'ion $\ce{Cl-}$ est la base conjuguée d'un acide fort : c'est une espèce négligeable, sans tendance à capter un proton. Le proton est capté par l'ion carbonate, et le gaz formé est du dioxyde de carbone.

**Référence manuel** : acido-basiques-intro-acides-carbonates

---
id: q-conductivite-parti-ana-002
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
On dispose d'une solution aqueuse d'hydroxyde de potassium $\ce{KOH}$ à $0{,}040$ mol/L. On la dilue avec de l'eau distillée pour obtenir une solution à $0{,}010$ mol/L. Les mêmes électrodes, reliées à une ampoule, montrent que la solution diluée conduit moins bien. Laquelle de ces explications, à l'échelle particulaire, est correcte ?

**Options**
- A. L'eau ajoutée détruit une partie des ions $\ce{K+}$ et $\ce{OH-}$ en les transformant en molécules neutres
- B. Les ions $\ce{K+}$ et $\ce{OH-}$ restent totalement dissociés, mais il y en a moins par unité de volume, donc moins de porteurs de charge mobiles
- C. En solution diluée, $\ce{KOH}$ n'est plus que partiellement dissocié, ce qui réduit le nombre d'ions
- D. Les ions $\ce{K+}$ et $\ce{OH-}$ perdent une partie de leur charge électrique lorsqu'ils sont plus éloignés les uns des autres

**Réponse correcte** : B

**Feedback correct**
La conductivité dépend du nombre d'ions mobiles par unité de volume. $\ce{KOH}$ reste totalement dissocié, mais la dilution disperse les mêmes ions dans un plus grand volume : il y a moins de porteurs de charge par litre.

**Feedback incorrect**
- Si A : Les ions ne sont pas détruits par la dilution : la quantité de matière en ions reste la même, seule leur concentration diminue. L'eau distillée ne les transforme pas en molécules neutres.
- Si B : C'est la bonne réponse.
- Si C : La dissociation de $\ce{KOH}$ est totale à toute concentration. Ce n'est pas le taux de dissociation qui change, mais le nombre d'ions par unité de volume.
- Si D : La charge d'un ion est une propriété de l'ion ($+1$ pour $\ce{K+}$, $-1$ pour $\ce{OH-}$) ; elle ne dépend pas de la distance entre ions. Seul leur nombre par litre diminue.

**Référence manuel** : acido-basiques-intro-conductivite
---
id: q-conductivite-parti-ana-003
concept: conductivite
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-22
statut: validated
origine: auto
---

**Question**
On compare deux solutions aqueuses de même concentration, $0{,}030$ mol/L : l'une de chlorure de sodium $\ce{NaCl}$, l'autre de chlorure de magnésium $\ce{MgCl2}$. La solution de $\ce{MgCl2}$ conduit mieux le courant. Lesquelles de ces explications, à l'échelle particulaire, sont correctes ?

**Options**
- A. Une mole de $\ce{MgCl2}$ dissous libère trois moles d'ions ($\ce{Mg^2+}$ et deux $\ce{Cl-}$), contre deux pour une mole de $\ce{NaCl}$ : il y a plus de porteurs de charge par litre
- B. L'ion $\ce{Mg^2+}$ porte deux charges élémentaires, alors que $\ce{Na+}$ n'en porte qu'une : chaque ion transporte davantage de charge
- C. Les entités $\ce{MgCl2}$ restent intactes en solution et transportent le courant mieux que les ions $\ce{Na+}$ et $\ce{Cl-}$
- D. $\ce{NaCl}$ n'est que partiellement dissocié dans l'eau, alors que $\ce{MgCl2}$ l'est totalement

**Réponse correcte** : A,B

**Feedback correct**
Les deux sels sont totalement dissociés, mais $\ce{MgCl2}$ fournit plus d'ions par unité de formule (A) et l'ion $\ce{Mg^2+}$ porte une charge double (B) : les deux facteurs augmentent la capacité de la solution à conduire le courant.

**Feedback incorrect**
- Si A : C'est une des réponses correctes, mais incomplète : le nombre d'ions n'est pas le seul facteur, la charge portée par chaque ion intervient aussi (B).
- Si B : C'est une des réponses correctes, mais incomplète : la charge de l'ion ne suffit pas, il faut aussi compter combien d'ions chaque sel libère (A).
- Si C : Un sel ionique dissous se dissocie en ions ; il n'existe pas d'entités $\ce{MgCl2}$ intactes en solution, et ce sont les ions mobiles qui transportent le courant.
- Si D : $\ce{NaCl}$ est un sel totalement dissocié dans l'eau, comme $\ce{MgCl2}$. La différence de conductivité ne vient pas d'une dissociation partielle de $\ce{NaCl}$.

**Référence manuel** : acido-basiques-intro-conductivite

---
id: q-indicateur-colore-parti-ana-002
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: ana
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
Le bleu de bromothymol est un acide faible noté $\ce{HIn}$ : sa forme acide $\ce{HIn}$ est jaune et sa forme basique $\ce{In-}$ est bleue. On en verse quelques gouttes dans une solution d'acide chlorhydrique. Quelle affirmation décrit correctement la situation à l'échelle particulaire ?

**Options**
- A. Les ions $\ce{H3O+}$ sont très nombreux : la forme $\ce{HIn}$ est largement majoritaire, ce qui donne une solution jaune.
- B. L'indicateur cède tous ses protons à l'eau : seule la forme $\ce{In-}$ subsiste, ce qui donne une solution bleue.
- C. Les ions $\ce{H3O+}$ réagissent avec l'indicateur et le détruisent : la solution reste incolore.
- D. Les formes $\ce{HIn}$ et $\ce{In-}$ ne peuvent pas coexister : une seule des deux est présente, quel que soit le milieu.

**Réponse correcte** : A

**Feedback correct**
Dans un milieu riche en ions $\ce{H3O+}$, l'acide faible $\ce{HIn}$ cède peu de protons : la forme acide, jaune, prédomine et colore la solution.

**Feedback incorrect**
- Si A : C'est la bonne réponse : en milieu acide, la forme $\ce{HIn}$ prédomine et la solution est jaune.
- Si B : Une dissociation totale caractériserait un acide fort ; or l'indicateur est un acide faible, et en milieu acide il cède très peu de protons à l'eau.
- Si C : L'indicateur n'est pas détruit par les ions $\ce{H3O+}$ : il change simplement de forme dominante, $\ce{HIn}$ ou $\ce{In-}$, chacune ayant sa couleur.
- Si D : Comme tout acide faible, l'indicateur est partiellement dissocié : $\ce{HIn}$ et $\ce{In-}$ coexistent toujours, seule la forme dominante change avec le milieu.

**Référence manuel** : acido-basiques-intro-indicateurs
---
id: q-indicateur-colore-parti-com-002
concept: indicateur-colore
sous-partie: 7C
chapitre: acido-basiques-intro
niveau: DF
r1: parti
type: com
date_validation: 2026-12-22
statut: to_fix
origine: auto
---

**Question**
Un indicateur coloré est présenté comme un acide faible $\ce{HIn}$ dont la base conjuguée est $\ce{In-}$. Que signifie « acide faible » pour comprendre son fonctionnement dans l'eau ?

**Options**
- A. Toutes les molécules $\ce{HIn}$ cèdent leur proton à l'eau : seule la forme $\ce{In-}$ est présente.
- B. Les molécules $\ce{HIn}$ ne cèdent qu'en partie leur proton à l'eau : $\ce{HIn}$ et $\ce{In-}$ coexistent, et la forme dominante dépend du milieu.
- C. Les molécules $\ce{HIn}$ ne réagissent pas avec l'eau : l'indicateur reste uniquement sous la forme $\ce{HIn}$.
- D. Les molécules $\ce{HIn}$ captent un proton à l'eau pour former $\ce{In-}$, qui est donc l'acide conjugué de l'indicateur.

**Réponse correcte** : B

**Feedback correct**
Un acide faible est partiellement dissocié : $\ce{HIn}$ et $\ce{In-}$ coexistent, et comme leurs couleurs diffèrent, la forme dominante renseigne sur le milieu.

**Feedback incorrect**
- Si A : Une dissociation totale est celle d'un acide fort ; pour un acide faible, des molécules $\ce{HIn}$ subsistent toujours en solution.
- Si B : C'est la bonne réponse : la dissociation est partielle, donc les deux formes coexistent.
- Si C : L'acide faible réagit bien avec l'eau, mais de façon partielle ; sans cette réaction, la forme $\ce{In-}$ n'existerait pas et aucun changement de couleur ne serait possible.
- Si D : $\ce{In-}$ se forme quand $\ce{HIn}$ cède un proton, et non quand il en capte un ; $\ce{In-}$ est la base conjuguée de $\ce{HIn}$, pas son acide conjugué.

**Référence manuel** : acido-basiques-intro-indicateurs
