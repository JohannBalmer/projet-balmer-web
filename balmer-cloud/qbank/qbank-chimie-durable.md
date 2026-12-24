# Banque de questions — Chapitre 14
# Chimie et durabilité
# Slug : chimie-durable

_Projet-Balmer / Balmer-Cloud — Généré le 2026-12-10 (S6, lots 1 à 3 ; S7, lots 4 à 6)_
_Statut : toutes les questions sont `to_fix` ; le script `generateur-variantes/calculs_chap14_s6.py` et `calculs_chap14_s7.py` calculent les nombres. Promotion seulement après l'échantillon (1 sur 5) de LUM._

---

<!-- LÉGENDE
Niveau R1 : macro = macroscopique | parti = particulaire | symbo = symbolique
Niveau    : sou = se souvenir | com = comprendre | app = appliquer | ana = analyser | eva = évaluer (Anderson & Krathwohl, 2001)
Statut    : validated | rejected | to_fix
Niveau    : OS (chapitre entier, voir toc.yaml)
-->

<!-- CONCEPT : economie-atomes — Économie d'atomes -->
<!-- CONCEPT : bilan-matiere — Bilan de matière -->
<!-- CONCEPT : facteur-e — Facteur E -->
<!-- CONCEPT : equilibre-haber — Équilibre de la synthèse de NH₃ (K et composition) -->
<!-- CONCEPT : recyclage-conversion — Conversion par passage et recyclage -->
<!-- CONCEPT : origine-h2 — Origine du dihydrogène (reformage, électrolyse) -->
<!-- CONCEPT : intensite-carbone — Intensité carbone de l'électricité -->
<!-- CONCEPT : co2-eau-acidite — CO₂ dissous et acidification de l'océan -->
<!-- CONCEPT : comparaison-procedes — Comparer deux procédés -->

---
<!-- LOT 1 — sous-partie 14A (économie d'atomes, bilan de matière, facteur E) -->

---
id: q-economie-atomes-macro-com-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
misconception: economie-atomes--ae-egale-rendement
date_validation: 2026-12-14
statut: validated
---

**Question**
On chauffe du calcaire $\ce{CaCO3}$ pour obtenir de la chaux vive $\ce{CaO}$ ; la réaction est totale (rendement de $100\ \%$). L'économie d'atomes de $\ce{CaCO3 -> CaO + CO2}$ vaut $56{,}0\ \%$. Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. Il y a une contradiction : un rendement de $100\ \%$ impose une économie d'atomes de $100\ \%$
- B. Aucun produit visé n'est perdu : le rendement compare ce que l'on obtient au maximum que l'équation permet
- C. $44{,}0\ \%$ de la masse engagée quitte le four sous forme de $\ce{CO2}$
- D. Le rendement et l'économie d'atomes sont deux grandeurs distinctes : l'une dépend de la façon dont on conduit la réaction, l'autre seulement de l'équation

**Réponse correcte** : B,C,D

**Feedback correct**
Un rendement de $100\ \%$ signifie qu'on obtient tout le $\ce{CaO}$ que l'équation permet (B) ; l'économie d'atomes de $56{,}0\ \%$ montre que $44{,}0\ \%$ de la masse engagée part en $\ce{CO2}$ (C) ; les deux grandeurs mesurent des choses différentes (D).

**Feedback incorrect**
- Si A : Le rendement compare le produit obtenu au maximum permis par l'équation ; l'économie d'atomes ne dépend que de l'équation. Avec un rendement de $100\ \%$, l'économie d'atomes vaut quand même $56{,}0\ \%$.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-sou-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle expression donne l'économie d'atomes (AE) d'une réaction, pour un produit visé de coefficient $\nu_P$ et de masse molaire $M_P$ ?

**Options**
- A. $\text{AE} = \dfrac{\nu_P M_P}{\sum_i \nu_i M_i} \times 100\ \%$, la somme portant sur tous les réactifs
- B. $\text{AE} = \dfrac{m_\text{produit obtenu}}{m_\text{produit théorique}} \times 100\ \%$
- C. $\text{AE} = \dfrac{\nu_P M_P}{\sum_j \nu_j M_j} \times 100\ \%$, la somme portant sur tous les produits
- D. $\text{AE} = \dfrac{m_\text{déchets}}{m_\text{produit}}$

**Réponse correcte** : A

**Feedback correct**
L'économie d'atomes est le rapport de la masse du produit visé à la masse de tous les réactifs, d'après l'équation équilibrée.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : C'est la définition du rendement, qui dépend de l'expérience ; l'économie d'atomes ne dépend que de l'équation.
- Si C : Au dénominateur figure la masse des réactifs, non celle des produits : ce choix donnerait toujours $100\ \%$ par conservation de la masse si l'on prenait tous les produits.
- Si D : C'est la définition du facteur E, qui compte les déchets par unité de produit.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-app-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: economie-atomes--coefficients-oublies
date_validation: 2026-12-10
statut: validated
---

**Question**
On prépare du dihydrogène avec $\ce{Zn + 2 HCl -> ZnCl2 + H2}$ ($M(\ce{Zn}) = 65{,}38$, $M(\ce{HCl}) = 36{,}46$, $M(\ce{H2}) = 2{,}016$ g/mol). Quelle est l'économie d'atomes pour $\ce{H2}$ ?

**Options**
- A. $1{,}98\ \%$
- B. $98{,}5\ \%$
- C. $2{,}92\ \%$
- D. $1{,}46\ \%$

**Réponse correcte** : D

**Feedback correct**
$\text{AE} = 2{,}016/(65{,}38 + 2 \times 36{,}46) = 1{,}46\ \%$ : presque toute la masse engagée finit dans le sel $\ce{ZnCl2}$.

**Feedback incorrect**
- Si A : Le coefficient $2$ de $\ce{HCl}$ a été oublié au dénominateur : il faut $M(\ce{Zn}) + 2\,M(\ce{HCl}) = 138{,}30$ g/mol.
- Si B : 98{,}5 $\%$ est la part de la masse engagée qui finit dans $\ce{ZnCl2}$, le sous-produit, non dans le produit visé.
- Si C : Le numérateur doit compter une seule mole de $\ce{H2}$ ($\nu_P = 1$) : le coefficient $2$ appartient à $\ce{HCl}$.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-app-002
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
L'urée se fabrique selon $\ce{2 NH3 + CO2 -> CO(NH2)2 + H2O}$ ($M(\ce{NH3}) = 17{,}03$, $M(\ce{CO2}) = 44{,}01$, $M(\ce{CO(NH2)2}) = 60{,}06$ g/mol). Quelle est l'économie d'atomes pour l'urée ?

**Options**
- A. $98{,}4\ \%$
- B. $76{,}9\ \%$
- C. $23{,}1\ \%$
- D. $100{,}0\ \%$

**Réponse correcte** : B

**Feedback correct**
$\text{AE} = 60{,}06/(2 \times 17{,}03 + 44{,}01) = 76{,}9\ \%$ ; le sous-produit est l'eau.

**Feedback incorrect**
- Si A : Le coefficient $2$ de $\ce{NH3}$ a été oublié au dénominateur.
- Si B : C'est une bonne réponse.
- Si C : 23{,}1 $\%$ est la part de la masse engagée qui part dans l'eau, non dans l'urée.
- Si D : $100\ \%$ n'est atteint que par une réaction à un seul produit ; ici l'eau est un second produit.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-parti-com-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: parti
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi la synthèse $\ce{N2 + 3 H2 -> 2 NH3}$ a-t-elle une économie d'atomes de $100\ \%$ ?

**Options**
- A. La réaction est totale : aucun réactif ne reste à la fin
- B. Il n'y a qu'un seul produit : tous les atomes des réactifs se retrouvent dans $\ce{NH3}$
- C. Un catalyseur au fer accélère la réaction, donc rien n'est gaspillé
- D. Les atomes de $\ce{N2}$ et de $\ce{H2}$ sont conservés, alors que ceux d'une décomposition ne le sont pas

**Réponse correcte** : B

**Feedback correct**
L'économie d'atomes dépend du nombre de produits de l'équation. Avec un seul produit, tous les atomes engagés s'y retrouvent ; c'est le cas de toute synthèse (ou addition) à un seul produit.

**Feedback incorrect**
- Si A : Dire que la réaction est totale concerne le rendement, non l'équation ; cette synthèse est d'ailleurs un équilibre.
- Si B : C'est une bonne réponse.
- Si C : Le catalyseur n'est pas consommé et n'entre pas dans le calcul de l'économie d'atomes ; il n'agit que sur la vitesse.
- Si D : Une équation équilibrée conserve les atomes dans tous les cas, décomposition comprise ; ce qui change est qu'une décomposition les répartit entre plusieurs produits.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-eva-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: economie-atomes--reversible-limite-ae
date_validation: 2026-12-14
statut: validated
---

**Question**
Une élève affirme : « La synthèse de l'ammoniac est réversible, donc son économie d'atomes est inférieure à $100\ \%$. » Quelles réponses sont correctes ?

**Options**
- A. La réversibilité limite le rendement, non l'économie d'atomes
- B. Une économie d'atomes de $100\ \%$ est compatible avec un rendement inférieur à $100\ \%$
- C. C'est juste : une réaction réversible laisse des réactifs, qui sont autant d'atomes non utilisés
- D. C'est juste, mais seulement si l'on travaille à basse pression

**Réponse correcte** : A,B

**Feedback correct**
L'économie d'atomes ne dépend que de l'équation (un seul produit, $\text{AE} = 100\ \%$), alors que la réversibilité réduit ce que l'on obtient, donc le rendement (A) ; les deux grandeurs sont indépendantes (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Les réactifs restants font baisser le rendement ; l'économie d'atomes se calcule sur l'équation, pas sur ce qui reste.
- Si D : La pression change la composition à l'équilibre, donc le rendement, jamais l'économie d'atomes.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-eva-002
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: economie-atomes--ae-suffit-durabilite
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « La synthèse de l'ammoniac a une économie d'atomes de $100\ \%$, donc le procédé est propre. » Que répondre ?

**Options**
- A. C'est insuffisant : elle ignore l'énergie dépensée et l'origine du dihydrogène
- B. C'est juste : une économie d'atomes de $100\ \%$ garantit qu'aucun déchet n'est produit
- C. C'est faux : l'économie d'atomes vaut en réalité moins de $100\ \%$ dès qu'on compte le catalyseur
- D. C'est insuffisant : il faut d'abord multiplier l'économie d'atomes par le rendement pour obtenir la vraie valeur

**Réponse correcte** : A

**Feedback correct**
L'économie d'atomes ne décrit que l'étape de la synthèse. Le dihydrogène doit être fabriqué, ce qui coûte de l'énergie et émet du $\ce{CO2}$ : le bilan de durabilité se joue en amont.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La valeur de $100\ \%$ ne dit rien des déchets des étapes qui fournissent le dihydrogène, ni de l'énergie du procédé.
- Si C : Un catalyseur n'est pas consommé : il ne figure pas dans le calcul de l'économie d'atomes.
- Si D : Le rendement est une autre grandeur : on ne multiplie pas l'économie d'atomes par le rendement ; sa limite est surtout de ne rien dire de l'énergie, des solvants ni de l'origine des réactifs.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-macro-app-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On chauffe $100$ kg de calcaire $\ce{CaCO3}$ ; la réaction $\ce{CaCO3 -> CaO + CO2}$ est totale. Quelle masse de $\ce{CO2}$ l'équation impose-t-elle d'émettre ?

**Options**
- A. $56{,}0$ kg
- B. $39{,}6$ kg
- C. $44{,}0$ kg
- D. $100{,}0$ kg

**Réponse correcte** : C

**Feedback correct**
$m(\ce{CO2}) = 100 \times 44{,}01/100{,}09 = 44{,}0$ kg, même à rendement de $100\ \%$ : aucun progrès de laboratoire ne supprime ce $\ce{CO2}$.

**Feedback incorrect**
- Si A : $56{,}0$ kg est la masse de chaux $\ce{CaO}$, le produit visé.
- Si B : $39{,}6$ kg correspondrait à un rendement de $90\ \%$ ; l'énoncé indique une réaction totale.
- Si C : C'est une bonne réponse.
- Si D : $100$ kg est la masse de calcaire engagée, non celle de $\ce{CO2}$ ; la masse se répartit entre $\ce{CaO}$ et $\ce{CO2}$.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-bilan-matiere-macro-sou-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
misconception: bilan-matiere--seul-le-produit-compte
date_validation: 2026-12-14
statut: validated
---

**Question**
Un procédé est vu comme une boîte noire. Quelles relations traduisent la conservation de la masse ?

**Options**
- A. $m_\text{entrées} = m_\text{produit}$
- B. $m_\text{produit} = m_\text{entrées} + m_\text{déchets}$
- C. $m_\text{entrées} = m_\text{produit} + m_\text{déchets}$
- D. $m_\text{déchets} = m_\text{entrées} - m_\text{produit}$

**Réponse correcte** : C,D

**Feedback correct**
Tout ce qui entre sort, sous forme de produit ou de déchets (C) ; la même relation se lit en isolant les déchets (D).

**Feedback incorrect**
- Si A : Cette relation oublie les déchets : une partie de la matière entrante ne devient pas produit.
- Si B : Le produit ne peut pas peser plus que ce qui entre : les déchets ne s'ajoutent pas aux entrées, ils en font partie.
- Si C : C'est une des réponses correctes.
- Si D : C'est une des réponses correctes.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-app-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-14
statut: validated
---

**Question**
On chauffe $100$ kg de calcaire $\ce{CaCO3}$ avec un rendement de $90\ \%$ ($\ce{CaCO3 -> CaO + CO2}$). Quelles affirmations sont correctes sur les déchets ?

**Options**
- A. Le $\ce{CO2}$ émis pèse environ $39{,}6$ kg
- B. Il reste $10{,}0$ kg de calcaire non converti
- C. Les déchets pèsent $10{,}00$ kg : seul le calcaire non converti compte
- D. Les déchets pèsent $50{,}43$ kg, soit la masse de chaux obtenue

**Réponse correcte** : A,B

**Feedback correct**
À $90\ \%$, $90$ kg de calcaire réagissent et donnent $39{,}6$ kg de $\ce{CO2}$ (A) ; $10{,}0$ kg ne réagissent pas (B) ; les déchets totalisent donc $49{,}57$ kg.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le $\ce{CO2}$ émis est aussi un déchet : $39{,}6$ kg s'ajoutent aux $10$ kg de calcaire.
- Si D : $50{,}43$ kg est la masse de chaux vive obtenue, c'est-à-dire le produit, non les déchets.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-com-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
misconception: bilan-matiere--gaz-sans-masse
date_validation: 2026-12-14
statut: validated
---

**Question**
$100$ kg de calcaire donnent, à rendement total, $56$ kg de chaux vive. Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. Les $44$ kg manquants ont disparu : un gaz qui s'échappe emporte de la matière qui n'existe plus
- B. Les $44$ kg manquants sont dans le $\ce{CO2}$ gazeux qui quitte le four
- C. Le $\ce{CO2}$ étant un gaz, sa masse est négligeable : le bilan des sorties se limite aux $56$ kg de chaux vive
- D. Les masses de $\ce{CaO}$ et de $\ce{CO2}$ réunies valent $100$ kg, comme celle du calcaire

**Réponse correcte** : B,D

**Feedback correct**
Le calcaire se décompose en chaux vive et en $\ce{CO2}$ gazeux, qui emporte les $44$ kg manquants (B) ; la masse se conserve : $56 + 44 = 100$ kg (D).

**Feedback incorrect**
- Si A : Un gaz a une masse : la matière ne disparaît pas, elle quitte le four sous forme de $\ce{CO2}$.
- Si B : C'est une des réponses correctes.
- Si C : Un gaz a une masse : les $44$ kg de $\ce{CO2}$ comptent parmi les sorties, sinon le bilan ne se ferme pas.
- Si D : C'est une des réponses correctes.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-parti-com-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: parti
type: com
misconception: bilan-matiere--moles-conservees
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans $\ce{N2 + 3 H2 -> 2 NH3}$, quatre moles de réactifs donnent deux moles de produit. Que peut-on dire des masses ?

**Options**
- A. La masse est divisée par deux, comme le nombre de moles
- B. La masse se conserve : $34{,}06$ g de réactifs donnent $34{,}06$ g de produit
- C. La masse des produits est supérieure, car les liaisons formées sont plus fortes
- D. On ne peut rien dire : la conservation ne s'applique qu'au nombre de moles

**Réponse correcte** : B

**Feedback correct**
Une équation équilibrée conserve les atomes, donc la masse. Le nombre de moles, lui, peut varier : ce sont les molécules qui changent, non les atomes.

**Feedback incorrect**
- Si A : Le nombre de moles de molécules diminue, mais chaque molécule de $\ce{NH3}$ est plus lourde qu'une molécule de $\ce{H2}$ ; la masse totale est inchangée.
- Si B : C'est une bonne réponse.
- Si C : La formation de liaisons libère de l'énergie mais ne modifie pas la masse des atomes mis en jeu.
- Si D : La conservation porte sur les atomes, donc sur la masse ; le nombre de moles n'est pas conservé en général.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-ana-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: bilan-matiere--seul-le-produit-compte
date_validation: 2026-12-14
statut: validated
---

**Question**
Un procédé engage $100$ kg de réactifs et $300$ kg de solvant, et fournit $50$ kg de produit. Le solvant est récupéré et réutilisé à $90\ \%$ ; le reste est perdu. Quelles affirmations sont correctes ?

**Options**
- A. Le procédé produit $80$ kg de déchets
- B. Le solvant perdu en représente $30$ kg
- C. Le procédé produit $350$ kg de déchets : tout ce qui entre sans devenir produit
- D. Le procédé produit $50$ kg de déchets, le solvant étant ignoré

**Réponse correcte** : A,B

**Feedback correct**
Le solvant perdu pèse $10\ \% \times 300 = 30$ kg (B) ; avec les $50$ kg de réactifs qui ne deviennent pas produit, les déchets pèsent $50 + 30 = 80$ kg (A).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le solvant récupéré est réutilisé, il ne sort pas du procédé : il n'est pas un déchet.
- Si D : Le solvant perdu est un déchet : $30$ kg s'ajoutent aux $50$ kg de réactifs non transformés.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-sou-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: sou
misconception: facteur-e--formule-inversee
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est la définition du facteur E d'un procédé ?

**Options**
- A. La masse de produit obtenue par unité de masse de déchets : $E = m_\text{produit}/m_\text{déchets}$
- B. La masse de déchets rapportée à la masse des entrées : $E = m_\text{déchets}/m_\text{entrées}$
- C. La masse de produit rapportée à la masse des entrées : $E = m_\text{produit}/m_\text{entrées}$
- D. Les déchets par unité de masse de produit : $E = m_\text{déchets}/m_\text{produit}$

**Réponse correcte** : D

**Feedback correct**
E s'exprime en kg de déchets par kg de produit ; il vaut $0$ pour un procédé sans déchet, et croît avec les déchets.

**Feedback incorrect**
- Si A : Cette grandeur est l'inverse de E ; elle augmenterait quand les déchets diminuent.
- Si B : Le dénominateur est la masse de produit, non celle des entrées : E peut dépasser $1$.
- Si C : Ce rapport est l'économie d'atomes (à un rendement de $100\ \%$) ou le rendement massique, non le facteur E.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-app-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: facteur-e--formule-inversee
date_validation: 2026-12-10
statut: validated
---

**Question**
La fabrication de chaux à partir de $100$ kg de calcaire, avec un rendement de $90\ \%$, donne $50{,}43$ kg de chaux et $49{,}57$ kg de déchets. Quel est le facteur E ?

**Options**
- A. $0{,}98$
- B. $1{,}02$
- C. $0{,}50$
- D. $0{,}78$

**Réponse correcte** : A

**Feedback correct**
$E = 49{,}57/50{,}43 = 0{,}98$ kg de déchets par kg de chaux.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $1{,}02$ est le rapport inverse, produit sur déchets.
- Si C : $0{,}50$ divise les déchets par la masse des entrées, non par celle du produit.
- Si D : $0{,}785$ est la valeur minimale de E, obtenue à un rendement de $100\ \%$ ; à $90\ \%$, E est plus élevé.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-app-002
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: facteur-e--formule-inversee
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour la chaux ($\text{AE} = 0{,}560$ en fraction), quel est le facteur E minimal $E_\text{min} = 1/\text{AE} - 1$ ?

**Options**
- A. $1{,}78$
- B. $-0{,}98$
- C. $0{,}785$
- D. $0{,}44$

**Réponse correcte** : C

**Feedback correct**
$E_\text{min} = 1/0{,}560 - 1 = 0{,}785$ : même parfait, le procédé produit $0{,}785$ kg de $\ce{CO2}$ par kg de chaux.

**Feedback incorrect**
- Si A : $1{,}78$ oublie de retrancher $1$ : $1/\text{AE}$ est la masse d'entrées par kg de produit, non la masse de déchets.
- Si B : $-0{,}98$ utilise AE en pourcentage ($56$) au lieu de la fraction ($0{,}56$) ; le résultat serait négatif.
- Si C : C'est une bonne réponse.
- Si D : $0{,}44$ est la part de déchets dans les entrées, non la masse de déchets par masse de produit.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-ana-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: facteur-e--bon-rendement-propre
date_validation: 2026-12-14
statut: validated
---

**Question**
Le procédé A a un rendement de $95\ \%$ mais perd $18$ kg de solvant par kg de produit ; le procédé B a un rendement de $80\ \%$, sans solvant, et produit $0{,}4$ kg de déchets par kg de produit. Quelles affirmations sont correctes ?

**Options**
- A. Le procédé B est plus propre : $E \approx 0{,}4$ contre $18$ pour A
- B. Le rendement seul ne suffit pas à classer les procédés selon la propreté
- C. Le procédé A est plus propre : son rendement est plus élevé, donc il produit moins de déchets
- D. Les deux se valent : le rendement et le facteur E mesurent la même chose

**Réponse correcte** : A,B

**Feedback correct**
Le facteur E rapporte tous les déchets à la masse de produit : $E \approx 0{,}4$ pour B, $E \approx 18$ pour A (A) ; le rendement ignore le solvant, il ne suffit donc pas à juger la propreté (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Un bon rendement n'empêche pas de perdre beaucoup de solvant : A rejette $18$ kg par kg de produit.
- Si D : Le rendement ne compte que la transformation des réactifs ; le facteur E compte aussi le solvant et les autres déchets.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-eva-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: facteur-e--e-grand-meilleur
date_validation: 2026-12-14
statut: validated
---

**Question**
Le facteur E de l'industrie pharmaceutique va de $25$ à plus de $100$ kg de déchets par kg de produit, contre environ $0{,}1$ pour le raffinage. Un élève conclut que la pharmacie est le secteur le plus sobre. Quelles réponses sont correctes ?

**Options**
- A. Un facteur E élevé signifie beaucoup de déchets par kg de produit
- B. La comparaison entre secteurs reste possible, car E est rapporté au kg de produit
- C. C'est juste : un facteur E élevé traduit un procédé qui valorise bien ses réactifs
- D. On ne peut pas comparer deux secteurs avec le facteur E, car il dépend de la masse de produit

**Réponse correcte** : A,B

**Feedback correct**
Le facteur E mesure les déchets par kg de produit : plus il est élevé, moins le procédé est sobre (A) ; comme il est rapporté au kg de produit, on peut comparer des secteurs de tailles différentes (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Un facteur E élevé indique davantage de déchets, non une meilleure valorisation des réactifs.
- Si D : Le facteur E est rapporté à la masse de produit : justement, il ne dépend pas de la quantité produite.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-macro-com-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
misconception: facteur-e--convention-dechets
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans la convention du chapitre, quel rejet d'un procédé ne compte pas dans les déchets du facteur E ?

**Options**
- A. Le $\ce{CO2}$ émis dans l'air
- B. Le dioxygène $\ce{O2}$ rejeté sans être valorisé
- C. Un solvant perdu après usage
- D. L'eau non contaminée

**Réponse correcte** : D

**Feedback correct**
Le $\ce{CO2}$ émis, le $\ce{O2}$ rejeté et les solvants perdus comptent ; l'eau non contaminée et les réactifs ou solvants récupérés et réutilisés ne comptent pas.

**Feedback incorrect**
- Si A : Le $\ce{CO2}$ émis compte comme déchet dans notre convention.
- Si B : Le $\ce{O2}$ rejeté sans valorisation compte comme déchet, même s'il est inoffensif.
- Si C : Un solvant perdu est un déchet ; seul un solvant récupéré et réutilisé n'en est plus un.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-ana-002
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: facteur-e--convention-dechets
date_validation: 2026-12-14
statut: validated
---

**Question**
Pour l'urée ($\text{AE} = 0{,}769$), le seul coproduit est l'eau non contaminée. Quelles affirmations sont correctes selon la convention du chapitre ?

**Options**
- A. $E_\text{min} = 0$
- B. Le facteur E peut être nul alors que l'économie d'atomes est inférieure à $100\ \%$
- C. $E_\text{min} = 0{,}30$, d'après $1/\text{AE} - 1$
- D. $E_\text{min} = 23{,}1$, la part de masse partant dans l'eau

**Réponse correcte** : A,B

**Feedback correct**
L'eau non contaminée ne compte pas comme déchet : $E_\text{min} = 0$ (A), bien que $\text{AE} = 76{,}9\ \%$ (B) ; la formule $1/\text{AE} - 1$ suppose que tout coproduit est un déchet.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : La formule $1/\text{AE} - 1 = 0{,}30$ compterait l'eau comme déchet, ce que la convention du chapitre exclut.
- Si D : $23{,}1$ est un pourcentage de la masse, non un rapport de masses, et l'eau non contaminée n'est pas un déchet.

**Référence manuel** : chimie-durable-facteur-e

---

<!-- LOT 2 — sous-partie 14B (Haber chiffré, recyclage, origine du dihydrogène, intensité carbone) -->

---
id: q-equilibre-haber-macro-sou-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-14
statut: validated
---

**Question**
Parmi les conditions suivantes, lesquelles sont utilisées industriellement pour la synthèse de l'ammoniac ?

**Options**
- A. Un catalyseur au fer
- B. Une température de $400$ à $500\ ^\circ$C
- C. Une pression élevée, de $150$ à $300$ atm environ
- D. Un catalyseur au platine, à température ambiante et sous $1$ atm

**Réponse correcte** : A,B,C

**Feedback correct**
La réaction est exothermique : on aurait intérêt à refroidir, mais la vitesse l'interdit ; le catalyseur au fer (A) et une température élevée (B) la rendent assez rapide, et une pression élevée (C) compense la perte d'équilibre.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Le catalyseur du procédé est à base de fer ; à température ambiante la réaction serait beaucoup trop lente, et sous $1$ atm l'équilibre serait très défavorable.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-app-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: equilibre-haber--k-egal-fraction
date_validation: 2026-12-14
statut: validated
---

**Question**
Avec $\Delta_r H^\circ = -92$ kJ et $\Delta_r S^\circ = -199$ J/K (supposés constants), quelles affirmations sont correctes pour $\ce{N2 + 3 H2 <=> 2 NH3}$ à $500$ K ?

**Options**
- A. $K \approx 0{,}17$
- B. $\Delta_r G^\circ > 0$
- C. $K \approx 5{,}4 \times 10^{5}$
- D. $K \approx 6{,}1$

**Réponse correcte** : A,B

**Feedback correct**
$\Delta_r G^\circ = -92 + 500 \times 0{,}199 \approx +7{,}5$ kJ/mol, positif (B) ; $K = e^{-\Delta_r G^\circ/RT} = e^{-1{,}80} \approx 0{,}17$ (A), inférieur à $1$.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Cette valeur est celle de $K$ à $298$ K ; à $500$ K, $K$ est beaucoup plus petit, car la réaction est exothermique.
- Si D : Un $K$ supérieur à $1$ supposerait $\Delta_r G^\circ < 0$ ; or $-T\Delta_r S^\circ = +99{,}5$ kJ l'emporte sur $\Delta_r H^\circ = -92$ kJ.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-com-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: com
misconception: equilibre-haber--vitesse-et-equilibre-melanges
date_validation: 2026-12-14
statut: validated
---

**Question**
$K$ vaut $5{,}4 \times 10^{5}$ à $298$ K et $6{,}6 \times 10^{-5}$ à $773$ K. Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. $\Delta_r H^\circ < 0$ : la synthèse est exothermique
- B. $K$ diminue quand $T$ augmente
- C. $\Delta_r H^\circ > 0$ : la synthèse est endothermique, donc $K$ augmente avec $T$
- D. À $773$ K, $K$ est très petit : la réaction y est donc lente

**Réponse correcte** : A,B

**Feedback correct**
$K$ passe de $5{,}4 \times 10^{5}$ à $6{,}6 \times 10^{-5}$ quand $T$ augmente : $K$ diminue avec $T$ (B), ce qui caractérise une réaction exothermique, $\Delta_r H^\circ < 0$ (A). Ni $K$ ni le signe de $\Delta_r H^\circ$ ne renseignent sur la vitesse.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Si la réaction était endothermique, $K$ augmenterait avec $T$ ; or il diminue.
- Si D : La valeur de $K$ renseigne sur la composition à l'équilibre, non sur la vitesse : à $773$ K, la réaction est au contraire plus rapide qu'à $298$ K.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-macro-ana-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: equilibre-haber--vitesse-et-equilibre-melanges
date_validation: 2026-12-10
statut: validated
---

**Question**
À $25\ ^\circ$C, $K$ est très favorable à l'ammoniac, mais l'industrie travaille vers $450\ ^\circ$C. Pourquoi ?

**Options**
- A. Parce que $K$ augmente avec la température, donc chauffer améliore le rendement à l'équilibre
- B. Parce que le catalyseur au fer ne fonctionne qu'au-dessus de $400\ ^\circ$C et déplace l'équilibre vers $\ce{NH3}$
- C. À $25\ ^\circ$C la réaction est trop lente : chauffer coûte en équilibre mais gagne en vitesse
- D. Parce que la compression des gaz exige une température élevée pour éviter la liquéfaction de $\ce{NH3}$

**Réponse correcte** : C

**Feedback correct**
Température basse : bon équilibre, vitesse négligeable. Température haute : vitesse suffisante, équilibre moins favorable ; la pression et le recyclage compensent.

**Feedback incorrect**
- Si A : Pour la synthèse de $\ce{NH3}$ exothermique, $K$ diminue quand $T$ augmente.
- Si B : Un catalyseur accélère la réaction sans modifier la position de l'équilibre ; il n'impose pas non plus de seuil de $400\ ^\circ$C dans ce modèle.
- Si C : C'est une bonne réponse.
- Si D : L'ammoniac est volontairement liquéfié par refroidissement dans la boucle pour être séparé ; la température du réacteur est choisie pour la vitesse.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-com-002
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: com
misconception: equilibre-haber--k-depend-pression
date_validation: 2026-12-10
statut: validated
---

**Question**
À $723$ K, la fraction molaire de $\ce{NH3}$ à l'équilibre passe de $0{,}25$ à $100$ atm à $0{,}48$ à $400$ atm. Que se passe-t-il pour $K$ ?

**Options**
- A. $K$ augmente avec la pression, ce qui explique le gain en $\ce{NH3}$
- B. $K$ diminue avec la pression, car le milieu devient plus encombré
- C. $K$ ne change pas : il ne dépend que de la température
- D. $K$ est multiplié par $4$, comme la pression

**Réponse correcte** : C

**Feedback correct**
À $723$ K, $K$ vaut $1{,}8 \times 10^{-4}$ quelle que soit la pression. Comme $4$ moles de gaz donnent $2$ moles, une pression plus élevée favorise $\ce{NH3}$ : l'équilibre se déplace.

**Feedback incorrect**
- Si A : $K$ est une constante à température donnée ; la pression déplace l'équilibre sans changer $K$.
- Si B : $K$ ne dépend pas de la pression ; la pression favorise ici les produits en déplaçant l'équilibre.
- Si C : C'est une bonne réponse.
- Si D : $K$ ne varie pas avec la pression, même si les pressions partielles varient.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-eva-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: equilibre-haber--k-egal-fraction
date_validation: 2026-12-10
statut: validated
---

**Question**
À $723$ K, $K = 1{,}8 \times 10^{-4}$. Un élève en déduit : « $0{,}018\ \%$ des gaz sont de l'ammoniac à l'équilibre. » Que répondre ?

**Options**
- A. C'est faux : $K$ n'est pas une fraction ; à $200$ atm, $x(\ce{NH3}) \approx 0{,}36$
- B. C'est juste : $K$ est la fraction molaire de $\ce{NH3}$ à l'équilibre, exprimée en pourcentage
- C. C'est faux : la fraction de $\ce{NH3}$ vaut $1/K$, soit plus de $5000$
- D. C'est juste à $1$ atm seulement : à cette pression la fraction vaut exactement $K$

**Réponse correcte** : A

**Feedback correct**
$K = \dfrac{p(\ce{NH3})^2}{p(\ce{N2})\,p(\ce{H2})^3}$ n'est pas une fraction. La composition se calcule à partir de $K$ et de la pression, par la méthode de l'avancement.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Une fraction molaire est comprise entre $0$ et $1$ ; $K$ est un quotient de pressions partielles.
- Si C : $1/K$ n'est pas une fraction non plus, et une fraction ne peut excéder $1$.
- Si D : Même à $1$ atm la fraction est de $0{,}004$ et non $K$ : il n'y a pas de pression où elle égale $K$.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-ana-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-14
statut: validated
---

**Question**
Pour améliorer $x(\ce{NH3})$ à partir de $723$ K et $200$ atm ($x = 0{,}36$), on peut soit monter à $400$ atm ($x = 0{,}48$), soit descendre à $673$ K ($x = 0{,}46$). Quelles affirmations sont correctes ?

**Options**
- A. La pression gagne un peu plus ($0{,}12$ contre $0{,}10$) mais coûte de l'énergie
- B. Refroidir gagne aussi sur $x(\ce{NH3})$, mais ralentit la réaction
- C. Refroidir gagne plus que comprimer, donc c'est toujours la meilleure option
- D. Les deux leviers sont équivalents : ils donnent le même gain sur $x(\ce{NH3})$

**Réponse correcte** : A,B

**Feedback correct**
Comprimer gagne $0{,}12$ et refroidir $0{,}10$ (A) ; refroidir déplace l'équilibre vers $\ce{NH3}$, mais ralentit la réaction (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Refroidir gagne $0{,}10$, moins que comprimer ($0{,}12$) ; et il ralentit la réaction.
- Si D : Les gains diffèrent : $0{,}12$ pour la pression, $0{,}10$ pour la température.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-com-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
misconception: equilibre-haber--conversion-faible-gaspillage
date_validation: 2026-12-10
statut: validated
---

**Question**
La conversion par passage de la synthèse de $\ce{NH3}$ n'est que de $15\ \%$ environ. Que devient le mélange non converti ?

**Options**
- A. Il est rejeté dans l'atmosphère, car il n'est plus utilisable
- B. Il est renvoyé dans le réacteur après retrait de $\ce{NH3}$ liquide
- C. Il est brûlé dans une chaudière pour chauffer le réacteur
- D. Il est stocké, puis vendu comme un sous-produit de l'usine

**Réponse correcte** : B

**Feedback correct**
Une conversion faible par passage n'est donc pas un gaspillage de matière : $\ce{NH3}$ est condensé et retiré, les gaz non convertis reviennent à l'entrée.

**Feedback incorrect**
- Si A : Rejeter les réactifs serait une perte de matière et d'énergie ; l'usine les recycle.
- Si B : C'est une bonne réponse.
- Si C : $\ce{N2}$ et $\ce{H2}$ sont les réactifs : on ne les brûle pas ; on les renvoie sur le catalyseur.
- Si D : Les réactifs non convertis restent dans le circuit de synthèse ; ils ne sont pas un sous-produit à vendre.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-symbo-app-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: recyclage-conversion--rendement-global-un-passage
date_validation: 2026-12-10
statut: validated
---

**Question**
Avec un recyclage complet et sans purge, quelle masse minimale de $\ce{N2}$ faut-il introduire pour fabriquer $1$ t de $\ce{NH3}$ ? ($M(\ce{N2}) = 28{,}01$, $M(\ce{NH3}) = 17{,}03$ g/mol)

**Options**
- A. $5482$ kg, car il faut tenir compte du rendement de $15\ \%$ par passage
- B. $822$ kg, soit $0{,}822$ t : tout l'azote entrant finit dans $\ce{NH3}$
- C. $411$ kg, soit la moitié, car $\ce{N2}$ a un coefficient $1$ pour $2$ de $\ce{NH3}$
- D. $1000$ kg, car la masse de $\ce{N2}$ est celle de $\ce{NH3}$

**Réponse correcte** : B

**Feedback correct**
Pour $1000$ kg de $\ce{NH3}$ (soit $58720$ mol), il faut la moitié de cette quantité de $\ce{N2}$ : $822$ kg. Le recyclage renvoie ce qui n'a pas réagi ; la conversion par passage n'augmente pas la consommation.

**Feedback incorrect**
- Si A : Avec le recyclage, le faible rendement par passage ne multiplie pas la consommation ; $5482$ kg serait la quantité sans recyclage, avec perte de tous les gaz non convertis.
- Si B : C'est une bonne réponse.
- Si C : Le rapport $1$ pour $2$ vaut pour les moles, non pour les masses : $\ce{N2}$ a une masse molaire supérieure à celle de $\ce{NH3}$, d'où $822$ kg.
- Si D : Les masses ne sont pas égales : la masse de $\ce{N2}$ est inférieure, car $\ce{NH3}$ contient aussi de l'hydrogène.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-parti-com-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: parti
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans la boucle de synthèse de l'ammoniac, que contiennent les gaz renvoyés à l'entrée du réacteur ?

**Options**
- A. Uniquement des molécules de $\ce{NH3}$ qui n'ont pas pu se condenser
- B. Des atomes isolés d'azote et d'hydrogène
- C. Des molécules de $\ce{N2}$, de $\ce{H2}$ et de $\ce{NH3}$ en proportions égales
- D. Des molécules $\ce{N2}$ et $\ce{H2}$ non converties, séparées de $\ce{NH3}$

**Réponse correcte** : D

**Feedback correct**
$\ce{NH3}$ se condense à plus haute température que $\ce{N2}$ et $\ce{H2}$ : refroidi, il est retiré sous forme liquide, et les deux autres gaz repartent vers le catalyseur.

**Feedback incorrect**
- Si A : Le produit $\ce{NH3}$ est retiré, non recyclé ; son retrait déplace d'ailleurs l'équilibre vers la formation de $\ce{NH3}$.
- Si B : Ce sont des molécules $\ce{N2}$ et $\ce{H2}$ qui sont recyclées, non des atomes isolés.
- Si C : Les proportions sont celles de l'alimentation, soit environ $1$ pour $3$ de $\ce{N2}$ pour $\ce{H2}$, et sans $\ce{NH3}$ pour l'essentiel.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-app-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
misconception: equilibre-haber--conversion-faible-gaspillage
date_validation: 2026-12-10
statut: validated
---

**Question**
Sans recyclage, avec une conversion de $15\ \%$ par passage, quelle fraction des réactifs introduits serait rejetée sans avoir réagi ?

**Options**
- A. $85\ \%$ des réactifs, perdus avec les gaz de sortie
- B. $15\ \%$ des réactifs
- C. $0\ \%$, car la réaction est exothermique
- D. $100\ \%$ des réactifs, car l'équilibre empêche toute conversion

**Réponse correcte** : A

**Feedback correct**
Sans recyclage, $85\ \%$ de la matière sortirait inchangée : c'est précisément pour cela que le procédé industriel recycle.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $15\ \%$ est la fraction convertie, non celle rejetée.
- Si C : Le caractère exothermique n'a rien à voir avec la fraction de réactifs qui sort sans réagir.
- Si D : À l'équilibre une part importante est convertie ; la conversion n'est pas nulle.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-ana-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: facteur-e--convention-dechets
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi le recyclage des gaz non convertis diminue-t-il le facteur E de la synthèse de $\ce{NH3}$ ?

**Options**
- A. Il augmente le rendement de la réaction à chaque passage dans le réacteur
- B. Il diminue l'économie d'atomes, donc la masse de produit par kg de réactifs
- C. Un réactif récupéré et réutilisé n'est plus un déchet
- D. Il ne change rien : le facteur E ne dépend que de l'équation

**Réponse correcte** : C

**Feedback correct**
D'après la convention du chapitre, un réactif récupéré et réutilisé n'est pas un déchet ; sans recyclage, les gaz non convertis seraient rejetés.

**Feedback incorrect**
- Si A : Le recyclage ne modifie pas la conversion par passage ; il agit sur ce qui est rejeté.
- Si B : L'économie d'atomes ne dépend que de l'équation, et reste à $100\ \%$ ici.
- Si C : C'est une bonne réponse.
- Si D : Le facteur E dépend du procédé réel (pertes, solvants, recyclage) ; c'est l'économie d'atomes qui ne dépend que de l'équation.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-origine-h2-symbo-app-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-14
statut: validated
---

**Question**
La première étape du reformage, $\ce{CH4 + H2O -> CO + 3 H2}$, a $\Delta_r H^\circ = +206$ kJ et $\Delta_r S^\circ = +216$ J/K. Quelles affirmations sont correctes ?

**Options**
- A. Sa température d'inversion vaut environ $954$ K
- B. Elle est spontanée au-dessus de cette température
- C. Sa température d'inversion vaut environ $0{,}95$ K
- D. Elle est spontanée en dessous de cette température

**Réponse correcte** : A,B

**Feedback correct**
$T_\text{inv} = \Delta_r H^\circ/\Delta_r S^\circ = 206000/216 \approx 954$ K (A) ; comme $\Delta_r H^\circ > 0$ et $\Delta_r S^\circ > 0$, on a $\Delta_r G^\circ < 0$ au-dessus de $T_\text{inv}$ (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Erreur d'unité : $\Delta_r H^\circ$ est en kJ et $\Delta_r S^\circ$ en J/K ; il faut convertir avant de diviser.
- Si D : La réaction est endothermique : c'est l'entropie qui la rend spontanée, donc à haute température.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-macro-com-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
misconception: origine-h2--co2-reformage-combustion-seule
date_validation: 2026-12-14
statut: validated
---

**Question**
Parmi les affirmations suivantes sur le $\ce{CO2}$ du reformage $\ce{CH4 + 2 H2O -> CO2 + 4 H2}$, lesquelles sont correctes ?

**Options**
- A. Le $\ce{CO2}$ est un produit de l'équation : le carbone du méthane doit sortir
- B. Chauffer le réacteur avec une source sans $\ce{CO2}$ supprimerait celui de la combustion, mais pas celui de l'équation
- C. Il vient uniquement de la combustion du gaz qui chauffe le réacteur, qu'on pourrait remplacer
- D. Il vient d'un défaut de la réaction : un catalyseur plus sélectif l'éviterait

**Réponse correcte** : A,B

**Feedback correct**
Le carbone du méthane doit sortir de l'équation sous forme de $\ce{CO2}$ (A) : changer la source de chaleur n'agit que sur le $\ce{CO2}$ de la combustion, pas sur celui de l'équation (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : La combustion ajoute du $\ce{CO2}$, mais celui de l'équation est présent même sans elle.
- Si D : Aucun catalyseur ne change l'équation : le carbone du méthane se retrouve forcément dans un produit carboné.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-app-002
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: economie-atomes--coefficients-oublies
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle est l'économie d'atomes de $\ce{CH4 + 2 H2O -> CO2 + 4 H2}$ pour $\ce{H2}$ ? ($M(\ce{CH4}) = 16{,}04$, $M(\ce{H2O}) = 18{,}02$, $M(\ce{H2}) = 2{,}016$ g/mol)

**Options**
- A. $50{,}3\ \%$
- B. $100{,}0\ \%$
- C. $3{,}9\ \%$
- D. $15{,}5\ \%$

**Réponse correcte** : D

**Feedback correct**
$\text{AE} = 4 \times 2{,}016/(16{,}04 + 2 \times 18{,}02) = 15{,}5\ \%$ : la plus grande part de la masse engagée finit dans $\ce{CO2}$.

**Feedback incorrect**
- Si A : 50{,}3 $\%$ oublie l'eau parmi les réactifs.
- Si B : $100\ \%$ ne vaut que pour une réaction à un seul produit.
- Si C : Le numérateur doit compter les $4$ moles de $\ce{H2}$ formées, non une seule.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-eva-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: origine-h2--electrolyse-toujours-propre
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « L'électrolyse de l'eau ne rejette que du dioxygène : le dihydrogène obtenu est donc toujours sans émission de $\ce{CO2}$. » Que répondre ?

**Options**
- A. C'est juste : l'équation de l'électrolyse ne contient pas de carbone, donc aucun $\ce{CO2}$ n'est émis
- B. C'est faux : le bilan carbone dépend de l'électricité utilisée
- C. C'est faux : l'électrolyse rejette aussi du $\ce{CO2}$ à l'anode
- D. C'est juste, à condition que l'électrolyseur ait un rendement de $100\ \%$

**Réponse correcte** : B

**Feedback correct**
L'électrolyse elle-même n'émet pas de $\ce{CO2}$, mais l'électricité qui l'alimente peut en émettre : l'empreinte dépend du réseau.

**Feedback incorrect**
- Si A : L'équation ignore l'origine de l'énergie ; c'est l'angle mort des outils qui comptent des masses.
- Si B : C'est une bonne réponse.
- Si C : À l'anode se forme du dioxygène ; il n'y a pas de carbone dans l'eau.
- Si D : Le rendement de l'électrolyseur change la consommation d'électricité, donc les émissions, mais ne les annule pas.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-app-003
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle énergie électrique minimale (en kWh par kg de $\ce{H2}$) l'électrolyse exige-t-elle à partir de $\Delta_r G^\circ = +237{,}1$ kJ par mole de $\ce{H2}$ ? ($M(\ce{H2}) = 2{,}016$ g/mol, $1$ kWh $= 3{,}6 \times 10^6$ J)

**Options**
- A. $65{,}3$ kWh/kg
- B. $32{,}7$ kWh/kg
- C. $39{,}4$ kWh/kg
- D. $0{,}033$ kWh/kg

**Réponse correcte** : B

**Feedback correct**
$237100$ J pour $2{,}016$ g donnent $117600$ J/g, soit $32{,}7$ kWh/kg. Les électrolyseurs réels consomment $50$ à $55$ kWh/kg.

**Feedback incorrect**
- Si A : Ce résultat double la bonne valeur : $237{,}1$ kJ correspond à une mole de $\ce{H2}$, de masse $2{,}016$ g.
- Si B : C'est une bonne réponse.
- Si C : $39{,}4$ kWh/kg est la valeur déduite de l'enthalpie ($286$ kJ/mol), non de l'enthalpie libre.
- Si D : Un oubli de conversion entre grammes et kilogrammes donne un résultat mille fois trop petit.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-app-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: intensite-carbone--unites-g-kg
date_validation: 2026-12-10
statut: validated
---

**Question**
Un électrolyseur consomme $50$ kWh d'électricité par kg de $\ce{H2}$ ; l'électricité émet $400$ g de $\ce{CO2}$ par kWh. Quelle masse de $\ce{CO2}$ est émise par kg de $\ce{H2}$ ?

**Options**
- A. $20000$ kg
- B. $0{,}125$ kg
- C. $8{,}0$ kg
- D. $20$ kg

**Réponse correcte** : D

**Feedback correct**
$50 \times 400$ donne $20000$ g, soit $20$ kg de $\ce{CO2}$ par kg de $\ce{H2}$ : bien plus que les $10$ à $12$ kg du reformage.

**Feedback incorrect**
- Si A : $20000$ est en grammes : il faut diviser par $1000$ pour convertir en kilogrammes.
- Si B : $0{,}125$ résulte de la division $50/400$ ; il faut multiplier l'énergie par l'intensité.
- Si C : Un produit $50 \times 400$ ne donne pas $8$ ; il s'agit d'un autre calcul.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-app-002
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: comparaison-procedes--classement-independant-du-reseau
date_validation: 2026-12-10
statut: validated
---

**Question**
Le reformage émet $11$ kg de $\ce{CO2}$ par kg de $\ce{H2}$ ; l'électrolyse consomme $50$ kWh/kg. Jusqu'à quelle intensité carbone de l'électricité (en g/kWh) l'électrolyse émet-elle moins que le reformage ?

**Options**
- A. $220$ g/kWh
- B. $4{,}5$ g/kWh
- C. $550$ g/kWh
- D. $0{,}22$ g/kWh

**Réponse correcte** : A

**Feedback correct**
$11000$ g$/50$ kWh $= 220$ g/kWh. Avec $10$ à $12$ kg/kg, la limite est de $200$ à $240$ g/kWh.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Ce résultat inverse le rapport : $50/11$ n'a pas d'unité de g/kWh.
- Si C : Un produit $11 \times 50$ n'a pas de sens physique ici : il faut diviser les émissions par la consommation.
- Si D : $0{,}22$ est en kg/kWh ; en g/kWh la valeur est mille fois plus grande.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-macro-com-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: com
date_validation: 2026-12-10
statut: validated
---

**Question**
Le reformage émet environ $11$ kg de $\ce{CO2}$ par kg de $\ce{H2}$ ; l'électrolyse consomme $50$ kWh/kg. Avec des électricités à $30$, $400$ et $800$ g/kWh, laquelle rend l'électrolyse moins émettrice que le reformage ?

**Options**
- A. Celles à $30$ et à $400$ g/kWh, les moins émettrices du réseau
- B. Les trois : l'électrolyse ne rejette que du dioxygène
- C. Seulement celle à $30$ g/kWh : $1{,}5$ kg de $\ce{CO2}$ par kg de $\ce{H2}$
- D. Aucune : l'électrolyse émet toujours plus que le reformage

**Réponse correcte** : C

**Feedback correct**
Les émissions de l'électrolyse valent $50$ kWh $\times$ intensité : $1{,}5$ kg à $30$ g/kWh, $20$ kg à $400$ g/kWh, $40$ kg à $800$ g/kWh.

**Feedback incorrect**
- Si A : À $400$ g/kWh l'électrolyse émet $20$ kg, soit près du double du reformage.
- Si B : L'électrolyse elle-même n'émet pas de $\ce{CO2}$, mais l'électricité si : l'empreinte dépend du réseau.
- Si C : C'est une bonne réponse.
- Si D : À $30$ g/kWh, l'électrolyse émet $1{,}5$ kg de $\ce{CO2}$ par kg de $\ce{H2}$, très en dessous du reformage.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-eva-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: intensite-carbone--intensite-du-procede
date_validation: 2026-12-14
statut: validated
---

**Question**
Un élève dit : « Un électrolyseur ne rejette que du $\ce{O2}$ : son intensité carbone est nulle, quel que soit le réseau. » Pour un électrolyseur de $50$ kWh/kg, face au reformage ($11$ kg de $\ce{CO2}$ par kg de $\ce{H2}$), quelles réponses sont correctes ?

**Options**
- A. L'intensité carbone de l'hydrogène dépend de celle de l'électricité consommée
- B. À $30$ g/kWh, l'électrolyse émet moins que le reformage
- C. À $800$ g/kWh, l'électrolyse émet plus que le reformage
- D. C'est juste : l'intensité carbone se mesure aux rejets du procédé lui-même

**Réponse correcte** : A,B,C

**Feedback correct**
Le $\ce{CO2}$ est émis en amont, par la production d'électricité (A) : $1{,}5$ kg par kg de $\ce{H2}$ à $30$ g/kWh, donc moins que les $11$ kg du reformage (B) ; $40$ kg à $800$ g/kWh, donc plus (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Le bilan carbone inclut l'électricité consommée, pas seulement les rejets sur place.

**Référence manuel** : chimie-durable-origine-h2

---

<!-- LOT 3 — sous-partie 14C (CO₂ et acidité, comparaison de procédés) -->

---
id: q-co2-eau-acidite-symbo-app-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-14
statut: validated
---

**Question**
À $\text{pH} = 8{,}1$, dans une eau douce avec $\text{p}K_{a1} = 6{,}35$, quelles affirmations sont correctes ?

**Options**
- A. Le rapport $[\ce{HCO3-}]/[\ce{CO2}]$ vaut environ $56$
- B. Le rapport $[\ce{HCO3-}]/[\ce{CO2}]$ vaut environ $0{,}018$
- C. $\ce{HCO3-}$ est beaucoup plus abondant que $\ce{CO2}$ dissous
- D. Le rapport $[\ce{HCO3-}]/[\ce{CO2}]$ vaut $1{,}75$, soit l'écart entre le pH et le $\text{p}K_{a1}$

**Réponse correcte** : A,C

**Feedback correct**
$\text{pH} - \text{p}K_{a1} = 1{,}75$, donc $[\ce{HCO3-}]/[\ce{CO2}] = 10^{1{,}75} \approx 56$ (A) : $\ce{HCO3-}$ domine largement $\ce{CO2}$ dissous (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : $0{,}018$ est l'inverse du rapport : $\ce{HCO3-}$ est l'espèce majoritaire, non $\ce{CO2}$.
- Si C : C'est une des réponses correctes.
- Si D : $1{,}75$ est l'écart $\text{pH} - \text{p}K_{a1}$ ; le rapport vaut $10$ puissance cet écart.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-app-002
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: co2-eau-acidite--ph-lineaire
date_validation: 2026-12-14
statut: validated
---

**Question**
Le pH de l'eau de surface baisse de $0{,}1$ unité. Parmi les affirmations suivantes, lesquelles décrivent correctement la variation de $[\ce{H3O+}]$ ?

**Options**
- A. Elle est multipliée par $1{,}10$
- B. Elle est multipliée par $1{,}26$
- C. Elle augmente d'environ $26\ \%$
- D. Elle est multipliée par $10$

**Réponse correcte** : B,C

**Feedback correct**
$[\ce{H3O+}] = 10^{-\text{pH}}$ : une baisse de $0{,}1$ unité multiplie $[\ce{H3O+}]$ par $10^{0{,}1} \approx 1{,}26$ (B), soit une hausse d'environ $26\ \%$ (C).

**Feedback incorrect**
- Si A : $1{,}10$ correspondrait à une variation linéaire de $10\ \%$ ; l'échelle de pH est logarithmique.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Un facteur $10$ correspond à une baisse de $1$ unité de pH, non de $0{,}1$.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-macro-eva-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: co2-eau-acidite--reste-basique-donc-pas-acidification
date_validation: 2026-12-14
statut: validated
---

**Question**
Le pH de l'eau de mer est d'environ $8{,}1$, donc supérieur à $7$. Un élève conclut qu'il n'y a pas d'acidification de l'océan. Quelles réponses sont correctes ?

**Options**
- A. « Acidification » désigne la baisse du pH, même si l'eau reste basique
- B. L'eau de mer reste basique, mais devient moins basique
- C. C'est juste : une eau de pH supérieur à $7$ ne peut pas devenir plus acide
- D. Le pH de l'océan est déjà inférieur à $7$ : il est déjà acide

**Réponse correcte** : A,B

**Feedback correct**
L'acidification est la baisse du pH (A) ; à $8{,}1$, l'eau de mer reste basique, mais elle l'est moins (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le pH peut baisser en restant supérieur à $7$ : l'eau devient plus acide sans devenir acide.
- Si D : Le pH de l'eau de mer est d'environ $8{,}1$, supérieur à $7$.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-parti-com-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: parti
type: com
misconception: co2-eau-acidite--cause-acidification-erronee
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi l'absorption de $\ce{CO2}$ par l'océan fait-elle baisser la concentration en ions carbonate $\ce{CO3^{2-}}$ ?

**Options**
- A. Le $\ce{CO2}$ précipite les ions carbonate sous forme de $\ce{CaCO3}$
- B. $\ce{H3O+}$ libéré par $\ce{CO2}$ transforme $\ce{CO3^{2-}}$ en $\ce{HCO3-}$
- C. Les ions $\ce{CO3^{2-}}$ s'échappent dans l'air sous forme de $\ce{CO2}$ gazeux
- D. Le $\ce{CO2}$ dilue l'eau de mer, ce qui diminue toutes les concentrations

**Réponse correcte** : B

**Feedback correct**
Bilan : $\ce{CO2 + CO3^{2-} + H2O -> 2 HCO3-}$. Or $\ce{CO3^{2-}}$ sert à construire les coquilles de $\ce{CaCO3}$ : sa baisse les rend plus difficiles à former.

**Feedback incorrect**
- Si A : Le $\ce{CO2}$ n'ajoute pas de $\ce{Ca^{2+}}$ ; la baisse de $[\ce{CO3^{2-}}]$ diminue au contraire la tendance à précipiter.
- Si B : C'est une bonne réponse.
- Si C : C'est l'inverse : le $\ce{CO2}$ est absorbé par l'océan, et $\ce{CO3^{2-}}$ se transforme en $\ce{HCO3-}$.
- Si D : L'ajout d'un gaz dissous ne dilue pas de façon sensible l'eau de mer ; la baisse de $[\ce{CO3^{2-}}]$ vient d'une réaction.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-ana-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: co2-eau-acidite--espece-dominante-ph-marin
date_validation: 2026-12-14
statut: validated
---

**Question**
Une eau douce a un pH d'environ $8{,}1$. Avec $\text{p}K_{a1} = 6{,}35$ et $\text{p}K_{a2} = 10{,}25$, quelles affirmations sont correctes ?

**Options**
- A. $\ce{HCO3-}$ est l'espèce dominante du carbone dissous
- B. $\ce{CO3^{2-}}$ ne deviendrait l'espèce dominante qu'à un pH supérieur à $10{,}25$
- C. $\ce{CO3^{2-}}$ domine, car l'eau est basique
- D. $\ce{CO2}$ dissous domine, car l'eau est en contact avec l'atmosphère

**Réponse correcte** : A,B

**Feedback correct**
Comme $\text{p}K_{a1} < \text{pH} < \text{p}K_{a2}$, $\ce{HCO3-}$ domine (A) ; $\ce{CO3^{2-}}$ ne l'emporte qu'au-dessus de $\text{p}K_{a2} = 10{,}25$ (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $\ce{CO3^{2-}}$ ne domine qu'au-dessus de $\text{p}K_{a2} = 10{,}25$.
- Si D : L'eau est en contact avec l'atmosphère, mais à ce pH, la plus grande part du carbone dissous est déjà sous forme de $\ce{HCO3-}$.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-ana-002
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-14
statut: validated
---

**Question**
L'eau de surface est sursaturée en $\ce{CaCO3}$ : $Q = [\ce{Ca^{2+}}][\ce{CO3^{2-}}] > K_s$. Le $\ce{CO2}$ absorbé fait baisser $[\ce{CO3^{2-}}]$. Quelles affirmations sont correctes ?

**Options**
- A. $Q$ diminue et se rapproche de $K_s$
- B. Tant que $Q$ reste supérieur à $K_s$, la dissolution des coquilles n'est pas favorable, mais en construire devient plus difficile
- C. Dès que $[\ce{CO3^{2-}}]$ baisse, $Q$ passe sous $K_s$ et les coquilles se dissolvent
- D. $Q$ augmente et s'éloigne de $K_s$, ce qui favorise la précipitation

**Réponse correcte** : A,B

**Feedback correct**
$[\ce{Ca^{2+}}]$ est inchangé et $[\ce{CO3^{2-}}]$ baisse : $Q$ diminue et se rapproche de $K_s$ (A). Tant que $Q > K_s$, l'eau reste sursaturée : la dissolution de $\ce{CaCO3}$ n'est pas favorable, mais construire une coquille devient plus difficile (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $Q$ diminue progressivement : la dissolution ne devient favorable que si $Q$ passe sous $K_s$.
- Si D : Moins de $\ce{CO3^{2-}}$ donne un produit $[\ce{Ca^{2+}}][\ce{CO3^{2-}}]$ plus petit : $Q$ diminue.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-comparaison-procedes-symbo-app-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
La voie A fabrique $\ce{NH3}$ selon $\ce{3 CH4 + 6 H2O + 4 N2 -> 8 NH3 + 3 CO2}$ ($M(\ce{NH3}) = 17{,}03$, $M(\ce{CH4}) = 16{,}04$, $M(\ce{H2O}) = 18{,}02$, $M(\ce{N2}) = 28{,}01$ g/mol). Quelle est son économie d'atomes ?

**Options**
- A. $41{,}5\ \%$
- B. $87{,}2\ \%$
- C. $50{,}8\ \%$
- D. $100{,}0\ \%$

**Réponse correcte** : C

**Feedback correct**
$\text{AE} = 8 \times 17{,}03/(3 \times 16{,}04 + 6 \times 18{,}02 + 4 \times 28{,}01) = 50{,}8\ \%$.

**Feedback incorrect**
- Si A : 41{,}5 $\%$ est l'économie d'atomes de la voie B (électrolyse).
- Si B : Cette valeur oublie $\ce{N2}$ parmi les réactifs.
- Si C : C'est une bonne réponse.
- Si D : $100\ \%$ est celle de l'étape de synthèse seule ; la chaîne complète inclut la production de $\ce{H2}$.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-symbo-app-002
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: comparaison-procedes--classement-independant-du-reseau
date_validation: 2026-12-14
statut: validated
---

**Question**
La voie A émet $1{,}7$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$ ; la voie B consomme $8{,}88$ MWh d'électricité par tonne. Quelles affirmations sont correctes ?

**Options**
- A. Au-dessus de $191$ g/kWh, la voie B émet plus que la voie A
- B. Le classement des deux voies dépend donc de l'intensité carbone du réseau qui alimente la voie B
- C. La voie B émet plus que la voie A à partir de $5{,}2$ g/kWh
- D. La voie B émet plus que la voie A à partir de $15{,}1$ g/kWh

**Réponse correcte** : A,B

**Feedback correct**
Le seuil vaut $1{,}7\ \text{t} / 8{,}88\ \text{MWh} \approx 0{,}191$ t/MWh, soit $191$ g/kWh : au-dessus, la voie B émet plus que la voie A (A) ; en dessous, elle émet moins : le classement dépend du réseau (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $5{,}2$ est le rapport inverse $8{,}88/1{,}7$ ; le seuil est la masse de $\ce{CO2}$ de A divisée par l'électricité de B.
- Si D : $15{,}1$ est le produit $1{,}7 \times 8{,}88$ ; le seuil se calcule par une division.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-eva-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: comparaison-procedes--un-seul-critere
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève conclut : « La voie A a la meilleure économie d'atomes ($50{,}8\ \%$ contre $41{,}5\ \%$), donc c'est la plus durable. » Que répondre ?

**Options**
- A. C'est insuffisant : sur le $\ce{CO2}$, tout dépend de l'électricité de la voie B
- B. C'est juste : l'économie d'atomes suffit à juger deux procédés qui fabriquent le même produit
- C. C'est faux : la voie B a une meilleure économie d'atomes
- D. C'est juste, car le $\ce{CO2}$ émis par A est inoffensif

**Réponse correcte** : A

**Feedback correct**
Aucun outil n'est suffisant seul : l'économie d'atomes ignore l'énergie et la nature des déchets ($\ce{CO2}$ pour A, $\ce{O2}$ inoffensif pour B).

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'économie d'atomes ne tient pas compte de l'énergie ni de la nature des déchets.
- Si C : L'économie d'atomes de la voie B est de $41{,}5\ \%$, inférieure à celle de A.
- Si D : Le $\ce{CO2}$ est un gaz à effet de serre, et il s'accumule dans l'atmosphère et l'océan.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-ana-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: comparaison-procedes--classement-independant-du-reseau
date_validation: 2026-12-10
statut: validated
---

**Question**
Avec une électricité à $400$ g/kWh, quelle voie émet le moins de $\ce{CO2}$ par tonne de $\ce{NH3}$ (voie A : $1{,}7$ t ; voie B : $8{,}88$ MWh) ?

**Options**
- A. La voie B : $3{,}55$ t contre $1{,}7$ t pour la voie A
- B. Les deux émettent autant à cette intensité
- C. La voie B, car elle ne rejette que du dioxygène
- D. La voie A : $1{,}7$ t contre $3{,}55$ t pour la voie B

**Réponse correcte** : D

**Feedback correct**
Voie B : $8880$ kWh à $0{,}400$ kg/kWh donnent $3552$ kg, soit $3{,}55$ t ; ce classement s'inverse sous $191$ g/kWh.

**Feedback incorrect**
- Si A : Le sens est inversé : $3{,}55$ t est supérieur à $1{,}7$ t.
- Si B : L'égalité n'a lieu qu'à $191$ g/kWh environ.
- Si C : Le rejet de $\ce{O2}$ est inoffensif, mais l'électricité consommée émet du $\ce{CO2}$ ailleurs.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-symbo-com-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: com
misconception: comparaison-procedes--frontiere-du-bilan
date_validation: 2026-12-10
statut: validated
---

**Question**
L'étape de synthèse seule a $\text{AE} = 100\ \%$, mais la chaîne complète de la voie A a $\text{AE} = 50{,}8\ \%$. Pourquoi ?

**Options**
- A. La chaîne complète a un rendement plus faible que l'étape de synthèse
- B. La chaîne inclut la production de $\ce{H2}$, dont le coproduit $\ce{CO2}$ pèse
- C. La chaîne complète utilise un catalyseur de plus, qui fait baisser l'économie d'atomes
- D. Les deux valeurs sont contradictoires : l'une des deux est fausse

**Réponse correcte** : B

**Feedback correct**
L'économie d'atomes dépend de la frontière du bilan : plus on remonte vers les matières premières, plus les coproduits comptent.

**Feedback incorrect**
- Si A : Le rendement n'intervient pas dans l'économie d'atomes ; c'est l'équation du bilan qui change.
- Si B : C'est une bonne réponse.
- Si C : Un catalyseur n'est pas consommé et n'entre pas dans le calcul.
- Si D : Les deux valeurs sont justes : elles ne portent pas sur la même frontière.

**Référence manuel** : chimie-durable-comparer-procedes

---

<!-- LOT 4 — sous-partie 14A (S7 : économie d'atomes, bilan de matière, facteur E) -->

---
id: q-economie-atomes-macro-sou-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quelle grandeur l'économie d'atomes d'une réaction mesure-t-elle ?

**Options**
- A. La part du produit visé réellement obtenue par rapport au maximum
- B. La part de la masse des réactifs qui se retrouve dans le produit visé
- C. La masse de déchets formée par kilogramme de produit visé
- D. La part des réactifs qui ont réagi avant la fin de la réaction

**Réponse correcte** : B

**Feedback correct**
C'est une grandeur de l'équation : elle compare la masse du produit visé à celle de tous les réactifs, sans rien supposer sur l'expérience.

**Feedback incorrect**
- Si A : C'est le rendement, qui dépend de l'expérience.
- Si B : C'est une bonne réponse.
- Si C : C'est le facteur E, qui compte les déchets et non les atomes utiles.
- Si D : C'est la conversion : elle mesure l'avancement de la réaction, non la destination des atomes.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-parti-app-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: parti
type: app
bascule: symbo→parti
date_validation: 2026-12-14
statut: validated
---

**Question**
Dans $\ce{Zn + 2 HCl -> ZnCl2 + H2}$, quels atomes des réactifs ne se retrouvent pas dans le produit visé $\ce{H2}$ ?

**Options**
- A. Les deux atomes d'hydrogène de $\ce{HCl}$
- B. L'atome de zinc
- C. Les deux atomes de chlore
- D. Aucun : la matière se conserve, donc tous les atomes des réactifs sont dans le produit visé

**Réponse correcte** : B,C

**Feedback correct**
Les deux atomes d'hydrogène forment $\ce{H2}$ ; $\ce{Zn}$ et $\ce{Cl}$ vont dans $\ce{ZnCl2}$ (B et C), d'où une économie d'atomes très faible.

**Feedback incorrect**
- Si A : Ces deux atomes d'hydrogène sont ceux qui forment $\ce{H2}$, le produit visé.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Les atomes se conservent dans l'ensemble des produits, non dans le seul produit visé : $\ce{ZnCl2}$ en emporte une partie.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-ana-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: economie-atomes--ae-suffit-durabilite
date_validation: 2026-12-10
statut: validated
---

**Question**
Le dihydrogène s'obtient par reformage, $\ce{CH4 + 2 H2O -> CO2 + 4 H2}$ ($\text{AE} = 15{,}5\ \%$), ou par électrolyse, $\ce{2 H2O -> 2 H2 + O2}$ ($\text{AE} = 11{,}2\ \%$). Que montre la comparaison de ces deux valeurs ?

**Options**
- A. Le reformage gagne $4{,}3$ points d'AE, mais cette grandeur ignore l'énergie et la nature du déchet
- B. L'électrolyse utilise mieux la masse engagée, car elle ne rejette que du dioxygène
- C. Les deux voies sont équivalentes, car elles fournissent le même dihydrogène
- D. Le reformage est le plus durable, car la valeur la plus élevée désigne le meilleur procédé

**Réponse correcte** : A

**Feedback correct**
L'économie d'atomes compare les masses des réactifs et du produit visé ; elle ne dit rien de l'énergie consommée ni du caractère inoffensif ou non du déchet.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : L'électrolyse a la valeur la plus faible : sa masse engagée est donc moins bien utilisée ; son avantage tient à la nature du déchet, non à l'AE.
- Si C : Les valeurs diffèrent ($15{,}5\ \%$ contre $11{,}2\ \%$) : les deux voies ne sont pas équivalentes sur ce critère.
- Si D : Une valeur plus élevée est meilleure sur ce critère seulement ; elle ne suffit pas à juger la durabilité.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-economie-atomes-symbo-com-001
concept: economie-atomes
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: com
misconception: economie-atomes--ae-egale-rendement
date_validation: 2026-12-10
statut: validated
---

**Question**
Pourquoi l'économie d'atomes ne peut-elle jamais dépasser $100\ \%$ ?

**Options**
- A. Parce que le rendement d'une réaction ne peut pas dépasser $100\ \%$
- B. Parce qu'une réaction ne peut former qu'un seul produit à la fois
- C. Par conservation de la masse, le produit visé ne peut peser plus que l'ensemble des réactifs
- D. Parce que la définition impose de plafonner la valeur à $100\ \%$

**Réponse correcte** : C

**Feedback correct**
Le produit visé n'est qu'une partie des produits, dont la masse totale égale celle des réactifs : l'économie d'atomes vaut au plus $100\ \%$, et exactement $100\ \%$ s'il n'y a pas de coproduit.

**Feedback incorrect**
- Si A : Le rendement et l'économie d'atomes sont deux grandeurs distinctes ; la limite de l'une ne fixe pas celle de l'autre.
- Si B : Une réaction peut former plusieurs produits ; c'est précisément ce qui fait baisser l'économie d'atomes.
- Si C : C'est une bonne réponse.
- Si D : Aucun plafonnement artificiel n'intervient : la limite vient de la conservation de la masse.

**Référence manuel** : chimie-durable-economie-atomes

---

---
id: q-bilan-matiere-symbo-app-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On chauffe $200$ kg de calcaire $\ce{CaCO3}$ avec un rendement de $85\ \%$ ($\ce{CaCO3 -> CaO + CO2}$, $M(\ce{CaCO3}) = 100{,}09$ g/mol, $M(\ce{CaO}) = 56{,}08$ g/mol). Quelle masse de chaux vive $\ce{CaO}$ obtient-on ?

**Options**
- A. $170{,}0$ kg
- B. $112{,}1$ kg
- C. $95{,}3$ kg
- D. $74{,}7$ kg

**Réponse correcte** : C

**Feedback correct**
Masse théorique : $200 \times 56{,}08/100{,}09 = 112{,}1$ kg ; avec $85\ \%$ de rendement, on obtient $95{,}3$ kg.

**Feedback incorrect**
- Si A : $170$ kg est $85\ \%$ de la masse de calcaire : le passage de $\ce{CaCO3}$ à $\ce{CaO}$ a été oublié, alors que $\ce{CO2}$ s'échappe.
- Si B : C'est la masse théorique, à rendement de $100\ \%$ ; il faut encore multiplier par $0{,}85$.
- Si C : C'est une bonne réponse.
- Si D : C'est la masse de $\ce{CO2}$ formée (au rendement près), non celle de la chaux.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-eva-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: bilan-matiere--gaz-sans-masse
date_validation: 2026-12-10
statut: validated
---

**Question**
Un élève affirme : « Le $\ce{CO2}$ qui s'échappe est un gaz, il ne pèse rien : on ne le compte pas dans le bilan de masse. » Que répondre ?

**Options**
- A. C'est faux : un gaz a une masse, et le bilan doit le compter parmi les sorties
- B. C'est juste : un gaz qui quitte le procédé n'entre pas dans la comptabilité des masses
- C. C'est juste, car sa masse est négligeable devant celle des solides obtenus
- D. C'est faux, mais seulement si le gaz émis est toxique ou dangereux

**Réponse correcte** : A

**Feedback correct**
Un gaz a une masse : $200$ kg de calcaire en libèrent $87{,}9$ kg sous forme de $\ce{CO2}$, presque autant que la chaux obtenue.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La conservation de la masse vaut pour tous les états de la matière, gaz compris.
- Si C : Pour $200$ kg de calcaire, le gaz pèse près de $90$ kg : il est loin d'être négligeable.
- Si D : Toxique ou non, un gaz compte dans le bilan de masse : la masse ne dépend pas de la dangerosité.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-parti-ana-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: parti
type: ana
date_validation: 2026-12-14
statut: validated
---

**Question**
Un réacteur reçoit $100$ molécules de $\ce{N2}$ et $300$ molécules de $\ce{H2}$. Après réaction ($15\ \%$ du $\ce{N2}$ converti), le mélange contient $85$ $\ce{N2}$, $255$ $\ce{H2}$ et $30$ $\ce{NH3}$. Quelles affirmations sont correctes ?

**Options**
- A. Le mélange contient $200$ atomes d'azote
- B. Le mélange contient $600$ atomes d'hydrogène
- C. Le mélange contient $170$ atomes d'azote, ceux des seules molécules de $\ce{N2}$ restantes
- D. Le mélange contient $230$ atomes d'azote, en comptant deux atomes par molécule de $\ce{NH3}$

**Réponse correcte** : A,B

**Feedback correct**
Azote : $85 \times 2 + 30 = 200$ atomes, autant qu'au départ ($100 \times 2$) (A) ; hydrogène : $255 \times 2 + 30 \times 3 = 600$, autant qu'au départ ($300 \times 2$) (B) : les atomes se conservent.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Les atomes d'azote des $30$ $\ce{NH3}$ comptent aussi : $170 + 30 = 200$.
- Si D : Une molécule de $\ce{NH3}$ ne contient qu'un atome d'azote : $170 + 30 = 200$.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-app-002
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un procédé reçoit $120$ kg de matières (réactifs et solvant) et fournit $35$ kg de produit ; rien ne s'accumule dans l'installation. Quelle masse de déchets sort du procédé ?

**Options**
- A. $155$ kg
- B. $85$ kg
- C. $3{,}4$ kg
- D. $35$ kg

**Réponse correcte** : B

**Feedback correct**
Les entrées valent les sorties : $120$ kg entrent, $35$ kg sont du produit, le reste soit $85$ kg est jeté.

**Feedback incorrect**
- Si A : $155$ s'obtient en additionnant entrées et produit : le produit fait partie des sorties.
- Si B : C'est une bonne réponse.
- Si C : $3{,}4$ est le rapport entrées sur produit, non une masse de déchets.
- Si D : $35$ kg est la masse du produit, non celle des déchets.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-app-003
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
On introduit $100$ kg de réactifs et $300$ kg de solvant ; $280$ kg de solvant sont récupérés et réutilisés ; on obtient $50$ kg de produit. Quelle masse de déchets quitte le procédé ?

**Options**
- A. $350$ kg
- B. $70$ kg
- C. $20$ kg
- D. $50$ kg

**Réponse correcte** : B

**Feedback correct**
Entrées $400$ kg $=$ produit $50$ + solvant récupéré $280$ + déchets : déchets $= 70$ kg.

**Feedback incorrect**
- Si A : $350$ kg oublie que le solvant récupéré ne sort pas comme déchet.
- Si B : C'est une bonne réponse.
- Si C : $20$ kg est le solvant non récupéré seul ; les $50$ kg de réactifs non transformés en produit sont aussi des déchets.
- Si D : $50$ kg est la masse du produit, non celle des déchets.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-symbo-sou-001
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: sou
misconception: bilan-matiere--moles-conservees
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel bilan traduit la conservation de la masse pour $\ce{2 H2 + O2 -> 2 H2O}$ ?

**Options**
- A. $2$ mol de $\ce{H2}$ $+$ $1$ mol de $\ce{O2}$ donnent $3$ mol de $\ce{H2O}$
- B. $2$ g de $\ce{H2}$ $+$ $1$ g de $\ce{O2}$ donnent $2$ g de $\ce{H2O}$
- C. $4{,}03$ g de $\ce{H2}$ $+$ $32{,}00$ g de $\ce{O2}$ donnent $18{,}02$ g de $\ce{H2O}$
- D. $4{,}03$ g de $\ce{H2}$ $+$ $32{,}00$ g de $\ce{O2}$ donnent $36{,}03$ g de $\ce{H2O}$

**Réponse correcte** : D

**Feedback correct**
La masse se conserve, pas le nombre de moles : $3$ mol de réactifs donnent $2$ mol de produit, mais $36{,}03$ g des deux côtés.

**Feedback incorrect**
- Si A : Ce bilan en moles est faux et ne traduit pas la conservation de la masse ; les moles ne se conservent pas ici.
- Si B : Les coefficients ne sont pas des masses : $2$ g, $1$ g et $2$ g ne se conservent pas.
- Si C : La masse d'eau est celle d'une seule mole ; l'équation en produit deux, soit $2 \times 18{,}02$ g.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-bilan-matiere-macro-ana-002
concept: bilan-matiere
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: bilan-matiere--seul-le-produit-compte
date_validation: 2026-12-10
statut: validated
---

**Question**
Une boîte noire reçoit $300$ kg/h de matières et rejette $120$ kg/h de produit et $150$ kg/h de déchets. Que conclure ?

**Options**
- A. $30$ kg/h s'accumulent dans l'installation, ou ont été mal comptés
- B. Le bilan est équilibré : produit et déchets font bien les $300$ kg/h d'entrée
- C. Il manque $30$ kg/h de produit, car le rendement est inférieur à $100\ \%$
- D. Il manque $180$ kg/h : seuls les $120$ kg/h de produit comptent comme sortie

**Réponse correcte** : A

**Feedback correct**
Sorties $120 + 150 = 270$ kg/h pour $300$ kg/h d'entrée : l'écart de $30$ kg/h est stocké dans l'installation ou mal mesuré ; la masse ne disparaît pas.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $120 + 150 = 270$, non $300$ : le bilan n'est pas équilibré.
- Si C : Le rendement fixe la répartition entre produit et déchets, non l'écart global entre entrées et sorties.
- Si D : Les déchets sont des sorties comme le produit : ils comptent dans le bilan.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-macro-app-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
misconception: facteur-e--formule-inversee
date_validation: 2026-12-10
statut: validated
---

**Question**
Un procédé consomme $12$ kg de réactifs et $38$ kg de solvant ; à part le produit, tout est jeté. Il fournit $4$ kg de produit. Quel est son facteur E ?

**Options**
- A. $12{,}5$
- B. $0{,}087$
- C. $11{,}5$
- D. $0{,}92$

**Réponse correcte** : C

**Feedback correct**
Déchets $= 12 + 38 - 4 = 46$ kg ; $E = 46/4 = 11{,}5$ kg de déchets par kg de produit.

**Feedback incorrect**
- Si A : $12{,}5 = 50/4$ divise les entrées totales par le produit : le produit lui-même n'est pas un déchet.
- Si B : $0{,}087 = 4/46$ est l'inverse de $E$ : $E$ place les déchets au numérateur.
- Si C : C'est une bonne réponse.
- Si D : $0{,}92 = 46/50$ divise par les entrées au lieu de la masse de produit.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-eva-002
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
date_validation: 2026-12-10
statut: validated
---

**Question**
Un fabricant annonce $E = 0{,}2$ pour un procédé d'économie d'atomes $80\ \%$ et de rendement $50\ \%$, sans autre déchet. L'annonce est-elle crédible ?

**Options**
- A. Oui : un $E$ inférieur à $1$ est normal quand l'économie d'atomes dépasse $50\ \%$
- B. Non : $E$ vaut $0{,}25$, valeur qui ne dépend que de l'économie d'atomes
- C. Non : pour $100$ kg de réactifs, il y a $40$ kg de produit, donc $E = 1{,}5$ au moins
- D. Oui : le rendement ne modifie pas $E$, seule l'équation de la réaction compte

**Réponse correcte** : C

**Feedback correct**
Produit $= 100 \times 0{,}80 \times 0{,}50 = 40$ kg, déchets $60$ kg : $E = 60/40 = 1{,}5$. La valeur $0{,}25$ n'est atteinte qu'à rendement de $100\ \%$.

**Feedback incorrect**
- Si A : Avec $50\ \%$ de rendement, la moitié du produit possible manque : $E$ dépasse $1$.
- Si B : $0{,}25$ est la valeur à $100\ \%$ de rendement ; ici le rendement de $50\ \%$ augmente $E$.
- Si C : C'est une bonne réponse.
- Si D : Le rendement intervient : un rendement plus faible laisse plus de réactifs inutilisés, donc plus de déchets.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-macro-sou-001
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel secteur a le facteur E le plus faible parmi ceux-ci ?

**Options**
- A. Le raffinage du pétrole, avec environ $0{,}1$ kg de déchets par kg de produit
- B. La pharmacie, grâce à ses contrôles de qualité très exigeants
- C. La chimie fine, parce que ses volumes de production sont petits
- D. Aucun : le facteur E est du même ordre dans tous les secteurs

**Réponse correcte** : A

**Feedback correct**
Les ordres de grandeur de Sheldon : raffinage $\approx 0{,}1$ ; chimie de base de moins de $1$ à $5$ ; chimie fine $5$ à $50$ ; pharmacie $25$ à plus de $100$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La pharmacie a le facteur E le plus élevé : $25$ à plus de $100$, à cause des synthèses en plusieurs étapes.
- Si C : La chimie fine va de $5$ à $50$ : de petits volumes n'impliquent pas un E faible.
- Si D : Les valeurs s'étendent sur plus de trois ordres de grandeur selon le secteur.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-macro-app-002
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
misconception: facteur-e--formule-inversee
date_validation: 2026-12-14
statut: validated
---

**Question**
Un atelier produit $3{,}5$ t de produit par mois avec $E = 8$. Quelles affirmations sont correctes ?

**Options**
- A. Il produit $28$ t de déchets par mois
- B. Il consomme $31{,}5$ t d'entrées par mois
- C. Il produit $0{,}44$ t de déchets par mois
- D. Il produit $11{,}5$ t de déchets par mois

**Réponse correcte** : A,B

**Feedback correct**
$E = m_\text{déchets}/m_\text{produit}$, donc $m_\text{déchets} = 8 \times 3{,}5 = 28$ t (A) ; par conservation de la masse, les entrées pèsent $3{,}5 + 28 = 31{,}5$ t (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $0{,}44$ t est $3{,}5/8$ : le facteur E se multiplie par la masse de produit, il ne la divise pas.
- Si D : $11{,}5$ t est la somme $8 + 3{,}5$ : $E$ est un rapport de masses, non une masse.

**Référence manuel** : chimie-durable-facteur-e

---

---
id: q-facteur-e-symbo-ana-003
concept: facteur-e
sous-partie: 14A
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Un procédé rejette $18$ kg de solvant et $0{,}6$ kg d'autres déchets par kg de produit. On recycle $90\ \%$ du solvant. Quel est le nouveau facteur E ?

**Options**
- A. $16{,}7$
- B. $2{,}4$
- C. $1{,}8$
- D. $0{,}6$

**Réponse correcte** : B

**Feedback correct**
Solvant perdu $= 18 \times 0{,}10 = 1{,}8$ kg par kg de produit ; $E = 1{,}8 + 0{,}6 = 2{,}4$.

**Feedback incorrect**
- Si A : $16{,}7 = 18{,}6 \times 0{,}9$ réduit tous les déchets de $10\ \%$ au lieu de $90\ \%$ du solvant seul.
- Si B : C'est une bonne réponse.
- Si C : $1{,}8$ ne compte que le solvant restant ; les $0{,}6$ kg d'autres déchets subsistent.
- Si D : $0{,}6$ suppose un recyclage complet du solvant, alors que $10\ \%$ restent perdus.

**Référence manuel** : chimie-durable-facteur-e

---

<!-- LOT 5 — sous-partie 14B (S7 : Haber chiffré, recyclage, origine du dihydrogène, intensité carbone) -->

---
id: q-equilibre-haber-parti-com-001
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: parti
type: com
misconception: equilibre-haber--vitesse-et-equilibre-melanges
date_validation: 2026-12-10
statut: validated
---

**Question**
À haute température, pourquoi la fraction d'ammoniac à l'équilibre diminue-t-elle ?

**Options**
- A. Les molécules vont plus vite et se rencontrent moins souvent, donc elles réagissent moins
- B. La réaction directe est exothermique : chauffer favorise le sens qui absorbe l'énergie, le sens inverse
- C. Le catalyseur perd son activité à haute température et ne forme plus d'ammoniac
- D. La pression du gaz augmente avec la température et déplace l'équilibre vers les réactifs

**Réponse correcte** : B

**Feedback correct**
$K$ diminue quand la température monte pour une réaction exothermique : l'équilibre se déplace vers les réactifs. C'est une propriété de l'équilibre, indépendante de la vitesse.

**Feedback incorrect**
- Si A : Des molécules plus rapides se rencontrent plus souvent ; la vitesse influe sur le temps pour atteindre l'équilibre, non sur sa position.
- Si B : C'est une bonne réponse.
- Si C : Le catalyseur ne change pas la position de l'équilibre ; la diminution de $x(\ce{NH3})$ vient de $K$.
- Si D : La température change $K$ ; à pression imposée, la pression n'est pas la cause.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-app-002
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Avec $\Delta_r H^\circ = -92$ kJ/mol et $\Delta_r S^\circ = -199$ J/(mol·K), supposés constants, quelle est la constante $K$ de la synthèse de $\ce{NH3}$ à $700$ K ?

**Options**
- A. $0{,}17$
- B. $4{,}2 \times 10^{1}$
- C. $1{,}8 \times 10^{17}$
- D. $3{,}0 \times 10^{-4}$

**Réponse correcte** : D

**Feedback correct**
$\Delta_r G^\circ = -92 + 700 \times 0{,}199 = +47{,}3$ kJ/mol, donc $K = e^{-\Delta_r G^\circ/(RT)} = 3{,}0 \times 10^{-4}$.

**Feedback incorrect**
- Si A : $0{,}17$ est la valeur à $500$ K ; $K$ diminue encore entre $500$ et $700$ K.
- Si B : Cette valeur correspond à une température plus basse ; à $700$ K, $K$ est beaucoup plus petit.
- Si C : Le signe du terme $T\Delta_r S^\circ$ a été inversé : $\Delta_r S^\circ < 0$ rend $-T\Delta_r S^\circ$ positif.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-eva-002
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: equilibre-haber--vitesse-et-equilibre-melanges
date_validation: 2026-12-14
statut: validated
---

**Question**
Un élève dit : « Avec un catalyseur au fer, on obtient davantage d'ammoniac à l'équilibre. » Quelles réponses sont correctes ?

**Options**
- A. Le catalyseur accélère les deux sens : $K$ et la composition à l'équilibre restent les mêmes
- B. Le catalyseur permet d'atteindre l'équilibre plus vite
- C. C'est juste : le catalyseur abaisse l'énergie d'activation, ce qui déplace l'équilibre vers l'ammoniac
- D. C'est faux : le catalyseur diminue $K$, car il favorise aussi la réaction inverse

**Réponse correcte** : A,B

**Feedback correct**
Le catalyseur accélère les deux sens de la même façon : il n'agit ni sur $K$ ni sur la composition à l'équilibre (A), mais il permet de l'atteindre plus vite (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Abaisser l'énergie d'activation accélère la réaction, sans déplacer l'équilibre.
- Si D : Le catalyseur accélère les deux sens ; $K$ ne dépend que de la température.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-ana-002
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: equilibre-haber--k-depend-pression
date_validation: 2026-12-14
statut: validated
---

**Question**
À $723$ K, $x(\ce{NH3}) = 0{,}36$ à $200$ atm et $0{,}48$ à $400$ atm (mélange initial $\ce{N2}$ : $\ce{H2}$ = $1:3$, gaz parfaits). Quelles affirmations sont correctes à $300$ atm ?

**Options**
- A. $x$ se situe entre $0{,}36$ et $0{,}48$
- B. $x$ augmente avec la pression, car la synthèse fait passer de $4$ à $2$ mol de gaz
- C. $x$ vaut environ $0{,}54$ : $x$ est proportionnel à la pression
- D. $x$ vaut exactement $0{,}36$ : $K$ ne dépend pas de la pression, donc $x$ non plus

**Réponse correcte** : A,B

**Feedback correct**
$K$ est constant à $723$ K, mais $x$ augmente avec la pression (B) sans lui être proportionnel ; à $300$ atm, il se situe donc entre $0{,}36$ et $0{,}48$ (A).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Entre $200$ et $400$ atm, $x$ passe de $0{,}36$ à $0{,}48$ : il augmente, mais bien moins que la pression, qui double.
- Si D : $K$ ne dépend pas de la pression, mais la composition à l'équilibre en dépend : comprimer favorise le sens qui diminue le nombre de moles de gaz.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-equilibre-haber-symbo-ana-003
concept: equilibre-haber
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
À $200$ atm, $x(\ce{NH3})$ vaut $0{,}46$ à $673$ K et $0{,}28$ à $773$ K. Quel est l'effet d'une hausse de $100$ K ?

**Options**
- A. La fraction augmente d'environ $0{,}18$, car la réaction est plus rapide à chaud
- B. La fraction ne change pas, car la température n'agit que sur la vitesse
- C. La fraction diminue d'environ $0{,}18$ : le gain de vitesse se paie en rendement à l'équilibre
- D. La fraction diminue de $18\ \%$ de la quantité d'ammoniac formée

**Réponse correcte** : C

**Feedback correct**
$0{,}46 - 0{,}28 = 0{,}18$ en fraction molaire ; en valeur relative, la perte est de $39\ \%$ de l'ammoniac.

**Feedback incorrect**
- Si A : Un équilibre exothermique recule quand la température monte : $x$ diminue.
- Si B : La température modifie $K$, donc la composition à l'équilibre.
- Si C : C'est une bonne réponse.
- Si D : $0{,}18$ est une différence de fractions molaires ; en valeur relative, la perte est de $39\ \%$.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-parti-app-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: parti
type: app
misconception: equilibre-haber--conversion-faible-gaspillage
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans le réacteur entrent $100$ molécules de $\ce{N2}$ ; $15\ \%$ sont converties à chaque passage. Combien de molécules de $\ce{N2}$ non converties repartent vers l'entrée par le recyclage ?

**Options**
- A. $85$
- B. $15$
- C. $100$
- D. $0$, car elles sont perdues

**Réponse correcte** : A

**Feedback correct**
$100 - 15 = 85$ molécules reviennent : elles seront converties aux passages suivants.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : $15$ est le nombre de molécules converties, non celles qui reviennent.
- Si C : $100$ suppose qu'aucune molécule n'est convertie.
- Si D : Les molécules non converties ne sont pas perdues : la boucle les renvoie vers l'entrée.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-symbo-com-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: com
date_validation: 2026-12-14
statut: validated
---

**Question**
Après chaque passage, on retire l'ammoniac du mélange, ce qui permet de continuer à produire. Parmi les affirmations suivantes, lesquelles sont correctes ?

**Options**
- A. La constante $K$ augmente quand on retire un produit, donc l'équilibre se déplace
- B. Le quotient $Q$ redevient inférieur à $K$ : la réaction directe peut reprendre
- C. $K$ ne change pas : seule sa comparaison avec $Q$ change
- D. Le catalyseur est libéré de l'ammoniac qui le bloque et retrouve son activité

**Réponse correcte** : B,C

**Feedback correct**
Retirer $\ce{NH3}$ diminue $Q$ sans changer $K$ (C) : $Q$ repasse sous $K$ et la réaction directe peut reprendre (B).

**Feedback incorrect**
- Si A : $K$ ne dépend que de la température : retirer un produit change $Q$, pas $K$.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Le catalyseur n'est pas bloqué par l'ammoniac ; c'est le quotient $Q$, devenu égal à $K$, qui arrête la progression de la réaction.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-symbo-eva-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: recyclage-conversion--rendement-global-un-passage
date_validation: 2026-12-14
statut: validated
---

**Question**
Un élève dit : « Avec le recyclage, la conversion par passage n'a plus d'importance. » Quelles réponses sont correctes ?

**Options**
- A. Une conversion faible impose de faire circuler et de refroidir un débit de gaz bien plus grand, ce qui coûte de l'énergie
- B. La conversion globale peut rester élevée même si la conversion par passage est faible
- C. Une conversion par passage deux fois plus faible divise par deux la conversion globale
- D. C'est juste : avec un recyclage complet, tout est converti et le débit n'a plus d'effet

**Réponse correcte** : A,B

**Feedback correct**
Pour une même production, une faible conversion par passage oblige à faire circuler et à refroidir un débit de gaz bien plus grand (A) ; le recyclage maintient malgré tout une conversion globale élevée (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le recyclage renvoie les gaz non convertis au réacteur : la conversion globale reste élevée ; ce qui change, c'est le débit à faire circuler.
- Si D : Avec un recyclage complet, la conversion globale est bien totale, mais le débit nécessaire dépend de la conversion par passage.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-app-002
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour produire $1$ t de $\ce{NH3}$ par heure en recyclage complet, il faut convertir $822$ kg/h de $\ce{N2}$. Avec $15\ \%$ de conversion par passage, quelle masse de $\ce{N2}$ est recyclée chaque heure ?

**Options**
- A. $822$ kg/h
- B. environ $4660$ kg/h
- C. $5482$ kg/h
- D. $699$ kg/h

**Réponse correcte** : B

**Feedback correct**
Le réacteur reçoit $5482$ kg/h de $\ce{N2}$ ($822/0{,}15$) ; $822$ kg/h sont convertis, le reste, soit $4660$ kg/h, est recyclé.

**Feedback incorrect**
- Si A : C'est la masse de $\ce{N2}$ convertie, non celle qui est recyclée.
- Si B : C'est une bonne réponse.
- Si C : C'est la masse de $\ce{N2}$ qui entre dans le réacteur ; il faut en retrancher la masse convertie.
- Si D : Multiplier par $0{,}85$ la masse convertie ne donne pas la masse recyclée, qui vaut $N_\text{entrée} - N_\text{converti}$.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-sou-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est l'ordre de grandeur de la conversion par passage dans la synthèse industrielle de l'ammoniac ?

**Options**
- A. Environ $95\ \%$, grâce à la pression élevée
- B. Environ $50\ \%$, la moitié des réactifs
- C. Environ $1\ \%$, car $K$ est très petit
- D. Environ $15\ \%$ des réactifs

**Réponse correcte** : D

**Feedback correct**
Le réacteur ne convertit qu'environ $15\ \%$ des réactifs par passage ; le recyclage porte la conversion globale à près de $100\ \%$.

**Feedback incorrect**
- Si A : Une conversion de $95\ \%$ par passage n'est pas atteinte ; c'est la conversion globale qui est élevée.
- Si B : À $450\,^\circ$C, l'équilibre limite la conversion bien en dessous de $50\ \%$.
- Si C : $K$ est petit, mais la pression et le recyclage permettent une conversion de l'ordre de $15\ \%$ par passage.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-symbo-ana-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: recyclage-conversion--rendement-global-un-passage
date_validation: 2026-12-10
statut: validated
---

**Question**
Un meilleur catalyseur fait passer la conversion par passage de $15\ \%$ à $30\ \%$. Par quel facteur le débit de gaz recyclé par tonne d'ammoniac change-t-il ?

**Options**
- A. Il est divisé par $2{,}4$ environ
- B. Il est divisé par $2$, comme la conversion est doublée
- C. Il est multiplié par $2$, car la conversion double
- D. Il ne change pas, car le bilan global reste le même

**Réponse correcte** : A

**Feedback correct**
Le débit recyclé vaut $(1/X) - 1$ fois le débit frais : $5{,}67$ à $15\ \%$ et $2{,}33$ à $30\ \%$, soit un facteur $2{,}4$.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le débit recyclé n'est pas proportionnel à $1/X$ : il vaut $(1/X) - 1$.
- Si C : Doubler la conversion diminue le débit recyclé ; il ne l'augmente pas.
- Si D : Le bilan global est inchangé, mais le débit qui circule dans la boucle dépend de $X$.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-recyclage-conversion-macro-eva-001
concept: recyclage-conversion
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: equilibre-haber--conversion-faible-gaspillage
date_validation: 2026-12-14
statut: validated
---

**Question**
Un élève dit : « Avec $15\ \%$ de conversion, $85\ \%$ des réactifs sont gaspillés. » Quelles réponses sont correctes dans une boucle de recyclage ?

**Options**
- A. Ils ne sont pas perdus : ils retournent au réacteur et finissent par être convertis
- B. Seule une petite purge évacue une partie du gaz de la boucle
- C. C'est juste : seuls $15\ \%$ des réactifs sont utiles, le reste est un déchet
- D. Le gaz non converti est brûlé pour fournir de l'énergie

**Réponse correcte** : A,B

**Feedback correct**
Le gaz non converti est séparé de $\ce{NH3}$ puis renvoyé au réacteur (A) ; seule une petite purge en évacue une partie (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Les réactifs non convertis ne sont pas des déchets : ils reviennent au réacteur.
- Si D : Le gaz non converti n'est pas brûlé : il est renvoyé à l'entrée du réacteur.

**Référence manuel** : chimie-durable-haber-chiffre

---

---
id: q-origine-h2-parti-ana-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: parti
type: ana
bascule: symbo→parti
date_validation: 2026-12-14
statut: validated
---

**Question**
Dans $\ce{CH4 + 2 H2O -> CO2 + 4 H2}$, quelles affirmations sont correctes ?

**Options**
- A. Quatre des huit atomes d'hydrogène des quatre $\ce{H2}$ viennent de $\ce{CH4}$ et quatre des deux $\ce{H2O}$
- B. Les deux atomes d'oxygène du $\ce{CO2}$ viennent de l'eau
- C. Tous les atomes d'hydrogène viennent du méthane
- D. Tous les atomes d'hydrogène viennent de l'eau ; le méthane ne fournit que le carbone

**Réponse correcte** : A,B

**Feedback correct**
Le méthane fournit $4$ atomes d'hydrogène, les deux molécules d'eau en fournissent $4$ autres (A) ; l'oxygène du $\ce{CO2}$ vient de l'eau, car le méthane n'en contient pas (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le méthane n'a que $4$ atomes d'hydrogène, pour $8$ dans les $\ce{H2}$ : l'eau fournit les $4$ autres.
- Si D : Le méthane apporte aussi ses $4$ atomes d'hydrogène, pas seulement le carbone.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-macro-sou-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
En 2023, quelle matière première fournissait près des deux tiers du dihydrogène mondial ?

**Options**
- A. Le gaz naturel, sans captage du $\ce{CO2}$
- B. L'électrolyse de l'eau avec de l'électricité renouvelable
- C. Le charbon, qui fournissait plus que le gaz naturel
- D. La biomasse, transformée en gaz de synthèse

**Réponse correcte** : A

**Feedback correct**
Près des deux tiers venaient du gaz naturel sans captage, environ $20\ \%$ du charbon, moins de $1\ \%$ de voies à faibles émissions.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les voies à faibles émissions, électrolyse comprise, pèsent moins de $1\ \%$ du total.
- Si C : Le charbon fournit environ $20\ \%$, soit moins que le gaz naturel.
- Si D : La biomasse n'a qu'un rôle marginal dans la production de dihydrogène.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-ana-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-10
statut: validated
---

**Question**
Pour le dihydrogène, $E_\text{min} = 5{,}5$ pour le reformage et $7{,}9$ pour l'électrolyse. Que conclut-on de ces deux valeurs ?

**Options**
- A. L'électrolyse est la plus polluante des deux, car son facteur E est plus élevé
- B. Le reformage est préférable, car un facteur E plus faible garantit moins d'émissions de $\ce{CO2}$
- C. Les valeurs sont incompatibles, car un même dihydrogène n'a qu'un facteur E
- D. Sur la seule masse, l'électrolyse paraît moins bonne, bien que son déchet $\ce{O2}$ soit inoffensif

**Réponse correcte** : D

**Feedback correct**
Le facteur E compte des masses sans distinguer un déchet inerte d'un gaz à effet de serre, et ignore l'énergie : il ne suffit pas à comparer ces deux voies.

**Feedback incorrect**
- Si A : Le déchet de l'électrolyse est du dioxygène, inoffensif : un E plus grand ne signifie pas plus de pollution.
- Si B : Un E plus faible dit moins de masse de déchets, non moins d'émissions de $\ce{CO2}$ ; le reformage émet du $\ce{CO2}$.
- Si C : Chaque voie a son propre facteur E : les deux valeurs sont compatibles.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-app-004
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Le reformage global $\ce{CH4 + 2 H2O -> CO2 + 4 H2}$ a $\Delta_r H^\circ = +165$ kJ/mol et $\Delta_r S^\circ = +174$ J/(mol·K). À partir de quelle température est-il spontané ?

**Options**
- A. environ $954$ K
- B. environ $948$ K
- C. $0{,}948$ K
- D. environ $948$ °C

**Réponse correcte** : B

**Feedback correct**
$\Delta_r G^\circ < 0$ pour $T > \Delta_r H^\circ/\Delta_r S^\circ$ ; avec $165000$ J et $174$ J/K, on trouve $948$ K, soit environ $675\ ^\circ$C.

**Feedback incorrect**
- Si A : $954$ K est la température d'inversion de la première étape seule, non celle de la réaction globale.
- Si B : C'est une bonne réponse.
- Si C : Il faut convertir $\Delta_r H^\circ$ en joules avant de diviser par $\Delta_r S^\circ$.
- Si D : Le résultat du calcul est en kelvins ; $948$ °C est une autre température.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-symbo-app-005
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-14
statut: validated
---

**Question**
Un électrolyseur consomme $50$ kWh par kg de $\ce{H2}$ ; le minimum thermodynamique est de $32{,}7$ kWh/kg. Quelles affirmations sont correctes ?

**Options**
- A. Son rendement énergétique vaut environ $65\ \%$
- B. Il consomme $17{,}3$ kWh/kg de plus que le minimum
- C. Son rendement énergétique vaut $153\ \%$
- D. Son rendement énergétique vaut $17{,}3\ \%$

**Réponse correcte** : A,B

**Feedback correct**
Le rendement est le minimum divisé par la consommation réelle : $32{,}7/50 \approx 65\ \%$ (A) ; l'écart vaut $50 - 32{,}7 = 17{,}3$ kWh/kg (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $153\ \%$ est le rapport inversé $50/32{,}7$ : le rendement est le minimum divisé par la consommation réelle.
- Si D : $17{,}3$ kWh/kg est l'écart à l'énergie minimale, non un rendement.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-parti-app-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: parti
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Dans $\ce{CO + H2O -> CO2 + H2}$, combien de molécules de $\ce{H2}$ supplémentaires obtient-on par molécule de $\ce{CO}$ consommée ?

**Options**
- A. Deux : un $\ce{H2}$ pour le $\ce{CO}$ et un pour l'eau
- B. Aucune : le $\ce{CO}$ est consommé sans libérer d'hydrogène
- C. Trois : comme dans l'étape de reformage
- D. Une : les deux atomes d'hydrogène de $\ce{H2O}$ forment une molécule de $\ce{H2}$

**Réponse correcte** : D

**Feedback correct**
Le coefficient de $\ce{H2}$ est $1$ : l'oxygène de l'eau passe sur $\ce{CO}$ pour former $\ce{CO2}$, ce qui libère le dihydrogène.

**Feedback incorrect**
- Si A : $\ce{CO}$ ne contient pas d'hydrogène ; il ne peut en libérer aucun.
- Si B : L'hydrogène vient de l'eau : $\ce{H2O}$ en libère un $\ce{H2}$ par molécule consommée.
- Si C : Les trois $\ce{H2}$ sont ceux de la première étape ; le gaz à l'eau n'en forme qu'un.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-origine-h2-macro-eva-001
concept: origine-h2
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: origine-h2--electrolyse-toujours-propre
bascule: macro→symbo
date_validation: 2026-12-10
statut: validated
---

**Question**
Un journal écrit : « Remplacer le reformage par l'électrolyse supprime les émissions de $\ce{CO2}$ liées à l'hydrogène. » Que répondre ?

**Options**
- A. C'est exact pour l'électrolyse elle-même, mais le $\ce{CO2}$ est alors émis par la production de l'électricité
- B. C'est exact : l'électrolyse ne rejette que du dioxygène, donc il n'y a aucune émission
- C. C'est faux : l'électrolyse émet toujours plus de $\ce{CO2}$ que le reformage
- D. C'est exact, car l'électricité consommée n'émet jamais de $\ce{CO2}$

**Réponse correcte** : A

**Feedback correct**
Le bilan carbone de l'électrolyse est celui de l'électricité utilisée : faible avec un réseau très décarboné, élevé avec du charbon.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Il faut compter les émissions de l'électricité consommée, produites en amont.
- Si C : L'électrolyse émet moins de $\ce{CO2}$ que le reformage si l'électricité est assez décarbonée.
- Si D : Une partie de l'électricité vient de centrales fossiles : elle émet du $\ce{CO2}$ selon son intensité.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-macro-sou-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
misconception: intensite-carbone--unites-g-kg
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est l'ordre de grandeur de l'intensité carbone médiane d'une centrale à charbon (GIEC, cycle de vie) ?

**Options**
- A. Environ $82$ g de $\ce{CO2}$-équivalent par kWh
- B. Environ $8200$ g de $\ce{CO2}$-équivalent par kWh
- C. Environ $820$ g de $\ce{CO2}$-équivalent par kWh
- D. Environ $48$ g de $\ce{CO2}$-équivalent par kWh

**Réponse correcte** : C

**Feedback correct**
Médianes du GIEC : charbon $820$ ; gaz en cycle combiné $490$ ; solaire photovoltaïque $48$ ; nucléaire $12$ ; éolien terrestre $11$ g par kWh.

**Feedback incorrect**
- Si A : $82$ g/kWh est dix fois trop faible pour le charbon.
- Si B : $8200$ g/kWh dépasse de dix fois la valeur médiane.
- Si C : C'est une bonne réponse.
- Si D : $48$ g/kWh est l'ordre de grandeur du solaire photovoltaïque.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-ana-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: intensite-carbone--intensite-du-procede
date_validation: 2026-12-14
statut: validated
---

**Question**
Un électrolyseur de $50$ kWh/kg est alimenté par trois réseaux : $30$, $400$ et $800$ g/kWh. Le reformage émet $11$ kg de $\ce{CO2}$ par kg de $\ce{H2}$. Quelles affirmations sont correctes ?

**Options**
- A. À $30$ g/kWh, l'électrolyse émet $1{,}5$ kg de $\ce{CO2}$ par kg de $\ce{H2}$
- B. À $400$ g/kWh, elle émet $20$ kg par kg de $\ce{H2}$, plus que le reformage
- C. L'électrolyse émet moins que le reformage pour les trois réseaux, car elle ne rejette que du $\ce{O2}$
- D. L'électrolyse émet moins que le reformage à $30$ et à $400$ g/kWh, qui sont inférieurs à $800$

**Réponse correcte** : A,B

**Feedback correct**
Les émissions valent $50 \times$ l'intensité : $1{,}5$ kg à $30$ g/kWh (A), $20$ kg à $400$ g/kWh, donc plus que les $11$ kg du reformage (B) ; le seuil se situe à $220$ g/kWh.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Le $\ce{CO2}$ est émis en amont, par la production de l'électricité : à $800$ g/kWh, l'électrolyse émet $40$ kg par kg de $\ce{H2}$.
- Si D : À $400$ g/kWh, l'électrolyse émet $20$ kg par kg de $\ce{H2}$ : plus que les $11$ kg du reformage. Être inférieur à $800$ ne suffit pas.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-macro-eva-001
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
bascule: macro→symbo
date_validation: 2026-12-10
statut: validated
---

**Question**
Un pays produit presque toute son électricité avec du charbon (environ $800$ g/kWh). Un ministre veut remplacer le reformage par l'électrolyse « pour le climat ». Que répondre ?

**Options**
- A. À $800$ g/kWh, l'électrolyse émet environ $40$ kg de $\ce{CO2}$ par kg de $\ce{H2}$, plus de trois fois le reformage
- B. Bonne idée : l'électrolyse ne rejette que du dioxygène, quelle que soit l'électricité
- C. Bonne idée si le pays améliore son électrolyseur jusqu'au minimum thermodynamique
- D. Inutile : l'électrolyse émet autant que le reformage, quelle que soit l'intensité

**Réponse correcte** : A

**Feedback correct**
$50 \times 0{,}800 = 40$ kg contre $11$ kg pour le reformage. Même à $32{,}7$ kWh/kg, on aurait $26{,}2$ kg.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Le dioxygène est inoffensif, mais le charbon brûlé pour produire l'électricité émet du $\ce{CO2}$.
- Si C : Même à $32{,}7$ kWh/kg, on émettrait environ $26$ kg de $\ce{CO2}$ par kg de $\ce{H2}$, plus que le reformage.
- Si D : Les émissions de l'électrolyse dépendent de l'intensité : elles sont inférieures à celles du reformage sous environ $220$ g/kWh.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-app-003
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: intensite-carbone--unites-g-kg
date_validation: 2026-12-10
statut: validated
---

**Question**
Un électrolyseur de $50$ kWh/kg est alimenté par une électricité à $800$ g/kWh. Quelle masse de $\ce{CO2}$ est émise par kg de $\ce{H2}$ ?

**Options**
- A. $0{,}0625$ kg
- B. $40000$ kg
- C. $4{,}0$ kg
- D. $40$ kg

**Réponse correcte** : D

**Feedback correct**
$50\ \text{kWh} \times 800\ \text{g/kWh} = 40\,000$ g $= 40$ kg.

**Feedback incorrect**
- Si A : $0{,}0625 = 50/800$ divise au lieu de multiplier.
- Si B : $40\,000$ est en grammes : il faut convertir en kilogrammes.
- Si C : $4{,}0$ kg résulte d'une erreur de facteur $10$ sur la conversion.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-app-004
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: intensite-carbone--unites-g-kg
date_validation: 2026-12-14
statut: validated
---

**Question**
Une intensité de $400$ g de $\ce{CO2}$ par kWh correspond à quelles valeurs ?

**Options**
- A. $0{,}4$ kg de $\ce{CO2}$ par MWh
- B. $400$ kg de $\ce{CO2}$ par MWh
- C. $0{,}4$ kg de $\ce{CO2}$ par kWh
- D. $40$ kg de $\ce{CO2}$ par MWh

**Réponse correcte** : B,C

**Feedback correct**
$400$ g par kWh valent $0{,}4$ kg par kWh (C) ; un MWh vaut $1000$ kWh, donc $400$ kg par MWh (B).

**Feedback incorrect**
- Si A : Ce serait $1000$ fois trop peu : $1$ MWh vaut $1000$ kWh, la masse est multipliée par $1000$.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Ce serait dix fois trop peu : un MWh vaut $1000$ kWh, donc $0{,}4$ kg par kWh donnent $400$ kg par MWh.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-app-005
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Un électrolyseur consomme $55$ kWh/kg ; le reformage émet $11$ kg de $\ce{CO2}$ par kg de $\ce{H2}$. À quelle intensité l'électrolyse devient-elle moins émettrice ?

**Options**
- A. En dessous de $5$ g/kWh
- B. En dessous de $200$ g/kWh
- C. En dessous de $605$ g/kWh
- D. En dessous de $0{,}2$ g/kWh

**Réponse correcte** : B

**Feedback correct**
$55\ \text{kWh} \times I < 11\ \text{kg}$ donne $I < 0{,}200$ kg/kWh, soit $200$ g/kWh.

**Feedback incorrect**
- Si A : $5$ résulte de $55/11$, rapport inversé.
- Si B : C'est une bonne réponse.
- Si C : $605 = 55 \times 11$ multiplie au lieu de diviser.
- Si D : $0{,}2$ est en kg/kWh, non en g/kWh.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-macro-sou-002
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Que mesure l'intensité carbone d'une électricité ?

**Options**
- A. La masse de $\ce{CO2}$ émise par une centrale en une heure, quelle que soit sa puissance
- B. La part de l'électricité produite à partir de combustibles fossiles
- C. La masse de $\ce{CO2}$ évitée par kWh en comparant avec le charbon
- D. La masse de $\ce{CO2}$-équivalent émise, sur le cycle de vie, par kWh produit

**Réponse correcte** : D

**Feedback correct**
C'est une masse de $\ce{CO2}$-équivalent par énergie fournie (g/kWh), cycle de vie compris.

**Feedback incorrect**
- Si A : Une masse par heure dépend de la puissance de la centrale ; l'intensité est ramenée à l'énergie fournie.
- Si B : C'est une fraction ; l'intensité carbone est une masse par énergie.
- Si C : L'intensité carbone mesure les émissions, non les émissions évitées.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-origine-h2

---

---
id: q-intensite-carbone-symbo-ana-002
concept: intensite-carbone
sous-partie: 14B
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: intensite-carbone--intensite-du-procede
date_validation: 2026-12-10
statut: validated
---

**Question**
Un réseau produit la moitié de son électricité au gaz ($490$ g/kWh) et l'autre moitié par éolien ($11$ g/kWh). L'électrolyse à $50$ kWh/kg y est-elle moins émettrice que le reformage ($11$ kg par kg de $\ce{H2}$) ?

**Options**
- A. Non : le mélange émet environ $250$ g/kWh, donc $12{,}5$ kg de $\ce{CO2}$ par kg de $\ce{H2}$
- B. Oui : la moitié éolienne suffit à passer sous le seuil
- C. Oui : seules comptent les $11$ g/kWh de l'éolien
- D. Non : la somme des deux valeurs, $501$ g/kWh, dépasse le seuil

**Réponse correcte** : A

**Feedback correct**
Intensité moyenne $(490 + 11)/2 = 250$ g/kWh ; émissions $50 \times 0{,}2505 = 12{,}5$ kg, au-dessus de $11$ kg. Le seuil est à $220$ g/kWh.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : La moitié éolienne ne ramène pas la moyenne sous $220$ g/kWh.
- Si C : Les deux sources comptent, pondérées par leur part du mélange.
- Si D : L'intensité d'un mélange est une moyenne pondérée, non une somme.

**Référence manuel** : chimie-durable-origine-h2

---

<!-- LOT 6 — sous-partie 14C (S7 : CO₂ et acidité, comparaison de procédés) -->

---
id: q-co2-eau-acidite-macro-sou-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Depuis le début de l'ère industrielle, de combien le pH de l'eau de surface de l'océan a-t-il baissé ?

**Options**
- A. D'environ $1$ unité, de $8{,}2$ à $7{,}2$
- B. D'environ $0{,}001$ unité, une variation négligeable
- C. D'environ $0{,}1$ unité, de $8{,}2$ à $8{,}1$
- D. D'environ $3$ unités, de $8{,}2$ à $5{,}2$

**Réponse correcte** : C

**Feedback correct**
Le pH est passé d'environ $8{,}2$ à $8{,}1$ ; l'échelle étant logarithmique, cela représente environ $30\ \%$ d'acidité en plus.

**Feedback incorrect**
- Si A : Une baisse d'une unité multiplierait $[\ce{H3O+}]$ par $10$ ; l'océan n'en est pas là.
- Si B : La baisse est faible mais mesurable, et elle a des conséquences ; $0{,}001$ est beaucoup trop petit.
- Si C : C'est une bonne réponse.
- Si D : Une baisse de $3$ unités multiplierait $[\ce{H3O+}]$ par $1000$ : ce n'est pas le cas.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-eva-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: eva
misconception: co2-eau-acidite--ph-lineaire
date_validation: 2026-12-14
statut: validated
---

**Question**
Un élève dit : « Une baisse de $0{,}1$ unité de pH est négligeable. » Quelles réponses sont correctes ?

**Options**
- A. L'échelle de pH est logarithmique
- B. $[\ce{H3O+}]$ augmente d'environ $26\ \%$
- C. Une baisse de $1$ unité de pH multiplie $[\ce{H3O+}]$ par $10$
- D. C'est juste : $0{,}1$ unité sur une échelle de $0$ à $14$ correspond à moins de $1\ \%$

**Réponse correcte** : A,B,C

**Feedback correct**
Le pH est un logarithme : $[\ce{H3O+}] = 10^{-\text{pH}}$ (A). Une baisse de $0{,}1$ unité multiplie $[\ce{H3O+}]$ par $10^{0{,}1} \approx 1{,}26$, soit $+26\ \%$ (B), et une baisse de $1$ unité la multiplie par $10$ (C).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : C'est une des réponses correctes.
- Si D : Sur une échelle logarithmique, la largeur de l'échelle ne mesure pas l'importance de la variation de concentration.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-parti-ana-001
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: parti
type: ana
bascule: symbo→parti
date_validation: 2026-12-14
statut: validated
---

**Question**
Après absorption de $\ce{CO2}$ par l'eau de mer, quelles concentrations augmentent ?

**Options**
- A. $[\ce{H3O+}]$
- B. $[\ce{HCO3-}]$
- C. $[\ce{CO3^{2-}}]$
- D. Aucune des trois : le $\ce{CO2}$ est un gaz neutre

**Réponse correcte** : A,B

**Feedback correct**
$\ce{CO2}$ réagit avec l'eau : il libère $\ce{H3O+}$ (A) et forme $\ce{HCO3-}$ (B), tandis que $\ce{H3O+}$ consomme $\ce{CO3^{2-}}$ pour donner $\ce{HCO3-}$ : $[\ce{CO3^{2-}}]$ diminue.

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $\ce{H3O+}$ transforme $\ce{CO3^{2-}}$ en $\ce{HCO3-}$ : sa concentration diminue.
- Si D : $\ce{CO2}$ dissous réagit avec l'eau et libère des ions $\ce{H3O+}$ : il n'est pas neutre.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-app-003
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
À $\text{pH} = 8{,}1$, quel est le rapport $[\ce{CO3^{2-}}]/[\ce{HCO3-}]$ dans une eau douce, avec $\text{p}K_{a2} = 10{,}25$ ?

**Options**
- A. $141$
- B. $2{,}15$
- C. $0{,}79$
- D. $0{,}0071$

**Réponse correcte** : D

**Feedback correct**
$\log\left([\ce{CO3^{2-}}]/[\ce{HCO3-}]\right) = \text{pH} - \text{p}K_{a2} = -2{,}15$, donc le rapport vaut $10^{-2{,}15} = 0{,}0071$.

**Feedback incorrect**
- Si A : C'est l'inverse : à ce pH, $\ce{HCO3-}$ domine largement $\ce{CO3^{2-}}$.
- Si B : $2{,}15$ est la différence des deux nombres, non le rapport ; il faut prendre une puissance de dix.
- Si C : Ce quotient n'a pas de sens ici ; la relation utilisée est $\text{pH} - \text{p}K_a = \log(\text{base}/\text{acide})$.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-app-004
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Quel est le pH quand $[\ce{HCO3-}]/[\ce{CO2}] = 100$, avec $\text{p}K_{a1} = 6{,}35$ ?

**Options**
- A. $4{,}35$
- B. $8{,}35$
- C. $6{,}35$
- D. $2{,}00$

**Réponse correcte** : B

**Feedback correct**
$\text{pH} = \text{p}K_{a1} + \log 100$, avec $\log 100$ égal à $2$ : le pH vaut donc $8{,}35$.

**Feedback incorrect**
- Si A : $4{,}35$ soustrait le logarithme au lieu de l'ajouter : la base domine, le pH dépasse $\text{p}K_a$.
- Si B : C'est une bonne réponse.
- Si C : $\text{pH} = \text{p}K_a$ quand le rapport vaut $1$, non $100$.
- Si D : $2$ est le logarithme du rapport, non le pH.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-co2-eau-acidite-symbo-app-005
concept: co2-eau-acidite
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: app
misconception: co2-eau-acidite--ph-lineaire
date_validation: 2026-12-10
statut: validated
---

**Question**
Le pH de l'eau de surface baisse de $0{,}2$ unité. Par quel facteur $[\ce{H3O+}]$ est-elle multipliée ?

**Options**
- A. $1{,}2$
- B. $1{,}6$
- C. $2{,}0$
- D. $0{,}63$

**Réponse correcte** : B

**Feedback correct**
$10^{0{,}2} = 1{,}58$ : la concentration en $\ce{H3O+}$ augmente d'environ $58\ \%$.

**Feedback incorrect**
- Si A : $1{,}2$ suppose une variation linéaire : l'échelle est logarithmique.
- Si B : C'est une bonne réponse.
- Si C : $2{,}0$ correspond à une baisse d'environ $0{,}3$ unité de pH.
- Si D : $0{,}63$ est l'effet d'une hausse du pH de $0{,}2$.

**Référence manuel** : chimie-durable-co2-eau-acidite

---

---
id: q-comparaison-procedes-symbo-sou-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: sou
date_validation: 2026-12-10
statut: validated
---

**Question**
Laquelle de ces questions fait partie des quatre questions du chapitre pour juger un procédé ?

**Options**
- A. Quel procédé a le prix de vente le plus élevé ?
- B. Quelle entreprise détient le brevet du procédé ?
- C. Quel pays produit le plus de ce composé ?
- D. D'où vient l'énergie, et quelle est son empreinte ?

**Réponse correcte** : D

**Feedback correct**
Les quatre questions : que permet l'équation, que perd le procédé réel, d'où vient l'énergie, quelle est la nature des déchets.

**Feedback incorrect**
- Si A : Le prix ne fait pas partie des quatre critères chimiques du chapitre.
- Si B : Le titulaire du brevet n'intervient pas dans le jugement chimique d'un procédé.
- Si C : La production par pays ne caractérise pas le procédé lui-même.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-app-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-14
statut: validated
---

**Question**
La voie B consomme $8{,}88$ MWh par tonne de $\ce{NH3}$ ; la voie A émet $1{,}7$ t de $\ce{CO2}$ par tonne. Avec une électricité à $30$ g/kWh, quelles affirmations sont correctes pour la voie B ?

**Options**
- A. Elle émet $0{,}27$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$
- B. Elle émet environ six fois moins que la voie A
- C. Elle émet $2{,}7$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$
- D. Elle émet $7{,}10$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$

**Réponse correcte** : A,B

**Feedback correct**
$8880$ kWh $\times\ 30$ g/kWh $= 266\,400$ g, soit $0{,}27$ t par tonne de $\ce{NH3}$ (A), environ six fois moins que les $1{,}7$ t de la voie A (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : $2{,}7$ t viendrait d'une erreur d'unité d'un facteur $10$ : $266\,400$ g valent $0{,}27$ t.
- Si D : $7{,}10$ t correspond à $800$ g/kWh, non à $30$ g/kWh.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-symbo-ana-001
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
date_validation: 2026-12-14
statut: validated
---

**Question**
À $30$ g/kWh, la voie A a une économie d'atomes de $50{,}8\ \%$ et émet $1{,}7$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$ ; la voie B, $41{,}5\ \%$ et $0{,}27$ t. Les émissions de la voie B sont proportionnelles à l'intensité carbone du réseau. Quelles affirmations sont correctes ?

**Options**
- A. À $30$ g/kWh, A gagne sur l'économie d'atomes et B sur le $\ce{CO2}$ émis : le classement dépend du critère
- B. Sur un réseau à $400$ g/kWh, la voie B émettrait environ $3{,}6$ t : A gagnerait alors sur les deux critères
- C. B gagne sur les deux critères, car son $\ce{CO2}$ est plus faible
- D. À $30$ g/kWh, A gagne sur les deux critères, car son économie d'atomes est la plus élevée

**Réponse correcte** : A,B

**Feedback correct**
À $30$ g/kWh, A a la meilleure économie d'atomes ($50{,}8\ \%$ contre $41{,}5\ \%$) et B émet le moins de $\ce{CO2}$ ($0{,}27$ t contre $1{,}7$ t) : le classement dépend du critère (A). À $400$ g/kWh, B émettrait $0{,}27 \times 400/30 \approx 3{,}6$ t, plus que les $1{,}7$ t de A (B).

**Feedback incorrect**
- Si A : C'est une des réponses correctes.
- Si B : C'est une des réponses correctes.
- Si C : Sur l'économie d'atomes, A l'emporte ($50{,}8\ \%$ contre $41{,}5\ \%$).
- Si D : Sur le $\ce{CO2}$ émis, B l'emporte ($0{,}27$ t contre $1{,}7$ t).

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-ana-002
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: ana
misconception: comparaison-procedes--classement-independant-du-reseau
date_validation: 2026-12-10
statut: validated
---

**Question**
Un pays fait passer son électricité de $400$ à $100$ g/kWh. Que devient le classement des voies A ($1{,}7$ t de $\ce{CO2}$ par tonne de $\ce{NH3}$) et B ?

**Options**
- A. A reste meilleure, car le seuil de $191$ g/kWh est dépassé
- B. B reste moins bonne : le classement ne dépend pas du réseau
- C. B passe de plus émettrice ($3{,}55$ t) à moins émettrice ($0{,}89$ t) que A
- D. Les deux voies s'égalent, car $100$ g/kWh est proche de $191$

**Réponse correcte** : C

**Feedback correct**
Seuil d'égalité : $191$ g/kWh. À $400$ g/kWh la voie B émet $3{,}55$ t ; à $100$ g/kWh, $0{,}89$ t, moins que les $1{,}7$ t de A.

**Feedback incorrect**
- Si A : $100$ g/kWh est en dessous du seuil de $191$ g/kWh, non au-dessus.
- Si B : Le classement dépend de l'intensité de l'électricité : il s'inverse au seuil.
- Si C : C'est une bonne réponse.
- Si D : $0{,}89$ t est loin de $1{,}7$ t : les voies ne sont pas égales.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-app-002
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: app
date_validation: 2026-12-10
statut: validated
---

**Question**
Une usine produit $1000$ t de $\ce{NH3}$ par an avec une électricité à $400$ g/kWh. Quel surplus de $\ce{CO2}$ la voie B (qui consomme $8{,}88$ MWh par tonne) émet-elle par rapport à la voie A ($1{,}7$ t par tonne) ?

**Options**
- A. environ $1850$ t par an
- B. environ $1850$ kg par an
- C. environ $1{,}85$ t par an
- D. aucun surplus : B émet moins

**Réponse correcte** : A

**Feedback correct**
B émet $3{,}55$ t par tonne contre $1{,}7$ t pour A : $(3{,}55 - 1{,}7) \times 1000 \approx 1850$ t de plus par an.

**Feedback incorrect**
- Si A : C'est une bonne réponse.
- Si B : Les unités sont des tonnes, non des kilogrammes.
- Si C : $1{,}85$ t est le surplus par tonne de $\ce{NH3}$ ; il faut multiplier par $1000$ t produites.
- Si D : À $400$ g/kWh, B dépasse le seuil de $191$ g/kWh : il émet plus que A.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-macro-eva-002
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: macro
type: eva
misconception: comparaison-procedes--frontiere-du-bilan
bascule: macro→symbo
date_validation: 2026-12-10
statut: validated
---

**Question**
Une brochure affirme : « Notre ammoniac par électrolyse est zéro carbone. » Qu'est-ce qui manque pour juger ?

**Options**
- A. Rien : l'électrolyse ne produit pas de $\ce{CO2}$, donc l'affirmation est exacte
- B. Le prix de l'électricité, qui fixe à lui seul les émissions
- C. Le rendement de l'étape de synthèse, qui change l'économie d'atomes
- D. L'intensité de l'électricité, car sans elle on ignore le $\ce{CO2}$ émis en amont

**Réponse correcte** : D

**Feedback correct**
Le $\ce{CO2}$ d'une voie électrique est émis par la production d'électricité : la frontière du bilan doit inclure l'amont.

**Feedback incorrect**
- Si A : L'électrolyse elle-même ne rejette pas de $\ce{CO2}$, mais l'électricité consommée peut en émettre beaucoup.
- Si B : Le prix ne détermine pas les émissions : c'est l'intensité du réseau qui les fixe.
- Si C : L'économie d'atomes ne renseigne pas sur les émissions de l'amont.
- Si D : C'est une bonne réponse.

**Référence manuel** : chimie-durable-comparer-procedes

---

---
id: q-comparaison-procedes-symbo-ana-002
concept: comparaison-procedes
sous-partie: 14C
chapitre: chimie-durable
niveau: OS
r1: symbo
type: ana
misconception: comparaison-procedes--classement-independant-du-reseau
date_validation: 2026-12-10
statut: validated
---

**Question**
Une amélioration ramène la consommation de la voie B à $7{,}0$ MWh par tonne de $\ce{NH3}$. Comment le seuil d'égalité avec la voie A ($1{,}7$ t) évolue-t-il ?

**Options**
- A. Il descend à environ $151$ g/kWh, car B consomme moins d'électricité
- B. Il monte à environ $243$ g/kWh : B est préférable sur davantage de réseaux
- C. Il reste à $191$ g/kWh, car il ne dépend que de la voie A
- D. Il devient égal à $1700$ g/kWh

**Réponse correcte** : B

**Feedback correct**
Seuil $= 1{,}7\ \text{t}/7000\ \text{kWh} = 243$ g/kWh : une consommation plus faible élargit l'ensemble des réseaux où B émet moins.

**Feedback incorrect**
- Si A : Consommer moins d'électricité rend B moins sensible à son intensité : le seuil monte.
- Si B : C'est une bonne réponse.
- Si C : Le seuil dépend de la consommation de B comme des émissions de A.
- Si D : $1700$ g/kWh est le résultat d'une erreur d'unités ; le seuil reste de l'ordre de $200$ g/kWh.

**Référence manuel** : chimie-durable-comparer-procedes

---

_Projet-Balmer_
