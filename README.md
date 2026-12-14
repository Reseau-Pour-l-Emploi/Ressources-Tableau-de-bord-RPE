# Ressources Tableau de bord RPE

Site à trois pages : **Accueil** (actualités, agenda, webinaires, ressources, contact - éditable sans code), **Glossaire** (indicateurs et champs du tableau de bord RPE, contributif) et un bouton d'accès direct au Tableau de Bord RPE.

## Structure

```
index.html                     Accueil (contenu éditable via l'admin, stocké dans Firestore)
glossaire.html                  Glossaire public (ex-index.html)
admin.html                      back-office : propositions, édition directe, contenu du site, export/import
firebase-config.js              config Firebase + email(s) admin (A COMPLETER)
firestore.rules                 règles de sécurité à publier dans Firebase
data/, sources/, scripts/       ancien modèle du glossaire : lus une seule fois par la migration, supprimables ensuite
assets/, fonts/                 identité visuelle RPE
```

## Page d'accueil : contenu éditable sans code

Tout le contenu de `index.html` (texte d'intro, vidéos, textes réglementaires, agenda, actualités, newsletters, webinaires, ressources complémentaires, contact, liens de pied de page, et l'URL du bouton "Accéder au Tableau de Bord RPE" utilisée sur toutes les pages) est stocké dans un seul document Firestore `site_content/homepage` et édité depuis l'onglet **"📄 Contenu du site"** de `admin.html` - ajout/suppression/modification d'éléments via des formulaires répétables, sans toucher au code. Si ce document n'existe pas encore (première utilisation), la page affiche un contenu par défaut identique à celui fourni à la création du site ; la première sauvegarde depuis l'admin crée le document.

## Mise en place Firebase (une fois)

1. Créer un projet sur https://console.firebase.google.com
2. Firestore Database > créer en mode production.
3. Authentication > Sign-in method > activer **Anonyme** et **Email/mot de passe**.
4. Authentication > Users > créer le compte administrateur (email + mot de passe de ton choix).
5. Paramètres du projet > Vos applications > Web > copier `firebaseConfig` dans `firebase-config.js`, et renseigner ce même email dans `ADMIN_EMAILS`.
6. Reporter cet email dans `firestore.rules` (fonction `isAdmin`), puis publier ces règles dans Firestore Database > Règles.

Connexion ensuite sur `admin.html` avec l'email et le mot de passe choisis à l'étape 4.

## Déploiement

Pousser le dépôt sur GitHub, activer GitHub Pages (branche `main`, racine).

## Stockage et mise à jour du glossaire

Le glossaire est stocké **uniquement dans Firestore** :
- `glossaire_entrees/{id}` : une fiche complète par document (libellé, type, source, pages, définition, groupe, hiérarchie, cas d'usage...). `cle_import` relie une fiche de tableau personnalisé à son champ dans le tableau de bord ; `retire_par_import` signale une fiche archivée par un import.
- `glossaire_meta/referentiel` : `{pages, sources, page_definitions}`.
- `glossaire_imports/{auto}` : journal des imports (admin uniquement).

**Migration (une seule fois)** : admin > 📚 Glossaire > "🔄 Mise à jour depuis le TdB" > "Migrer le glossaire vers Firebase". Fusionne `data/glossary.json` et les contributions (`glossaire_overrides`, `glossaire_ajouts`) dans `glossaire_entrees`. Tant que la migration n'est pas faite, le site lit l'ancien modèle. Ensuite, `data/`, `sources/`, `scripts/` et les collections `glossaire_overrides` / `glossaire_ajouts` ne sont plus utilisés.

**Mise à jour depuis le tableau de bord** (même onglet) : coller ou déposer le HTML du panneau "Dimensions / Mesures" de chaque tableau personnalisé (un ou plusieurs). La page est détectée automatiquement (modifiable). "Analyser" affiche l'aperçu sans rien écrire, "Appliquer" enregistre :
- nouveau champ → nouvelle fiche à compléter ;
- champ existant apparu sur une page → page ajoutée à la fiche ;
- champ disparu d'une page → page retirée ; s'il n'est plus sur aucune page, la fiche est archivée (masquée, contenu conservé) puis réactivée automatiquement s'il revient ;
- définitions, groupes, hiérarchies, cas d'usage, sources, noms techniques : jamais modifiés.
- Les variantes de libellé d'une page à l'autre (ex. "Top contrainte Famille" / "Familiale") sont rapprochées via `GLOSS_ALIASES` dans `admin.html`.
- Un même import relancé ne produit aucune modification.

**Assistant de scan du tableau de bord** (même onglet) : favori `javascript:` à glisser dans la barre de favoris, exécuté dans DigDash. Même méthode que l'assistant "liens directs" : lecture du menu (`[id$="_0_menu_title_text"]`, `.dashboard_page[role="main"][uid]`) et ouverture des pages par `ddCtrl.changePage(uid)`.
1. Repérage rapide à l'ouverture du panneau (lecture du menu, sans ouvrir de page) : liste des pages "Synthèse" et des pages "Tableau personnalisé".
2. "▶️ Scanner toutes les pages" : efface les captures précédentes, puis capture une par une chaque page repérée. Synthèse : composants finaux `[id^="frame_"]` avec leur titre, hors sous-éléments techniques (`_breadcrumb`, `_dropzones`, `_wait`, filtres `_c_...`), dès que leur nombre est stable (20 s maximum). Tableau personnalisé : panneau `.editToolbar` dès qu'il apparaît (30 s maximum).
3. Deux nouvelles tentatives, avec une attente plus longue, pour les captures en échec.
Options d'affichage : les cases à cocher DigDash (`input.custom-check` + `label`, ex. "Inclure les demandeurs soumis à l'actualisation hybride") sont capturées sur les pages Synthèse et Tableau personnalisé. À l'import, elles deviennent des fiches de nature `source: 'option'` (badge ☑️ Option, bloc et filtre dédiés dans le glossaire, type "Option" dans l'export Excel), avec les mêmes règles que les champs (ajout, retrait de page, archivage) mais un périmètre séparé : un import de tableau ne retire jamais une option, et inversement.
Structure : le favori lit tout le menu (page > vues) ; une page sans vue "Synthèse" mais composée d'une seule vue est scannée comme sa synthèse. Le fichier contient la structure (`rpe-scan-meta`) et la page de chaque tableau personnalisé : l'admin signale les nouvelles pages (ajout au référentiel `glossaire_meta/referentiel` en un clic, ou automatiquement à l'application de l'import) et les pages du glossaire absentes du menu.
Infobulles « Description » : le favori survole l'icône description de chaque composant (2 passages, jusqu'à 3,5 s d'attente) et contrôle le libellé de l'infobulle (`<ins>`) : une infobulle affichée en retard est rattachée au composant portant ce libellé ou ignorée. Côté admin, un composant est rattaché à la fiche de même libellé sur la page, sinon à un libellé très proche (80 % au moins), sinon à une fiche de même libellé sur une autre page ; une fiche ne reçoit qu'une définition par scan.
Notes de page : le favori lit aussi les zones de texte des pages (`.gwt-HTML[id^="html_"]`, ex. "Note de page"). Une phrase "Le/La/Les <libellé> correspond(ent) à / désigne / représente <définition>" fournit la définition de l'indicateur de même libellé (ou très proche, 80 %) sur la même page, si son composant n'a pas d'infobulle "Description". Exemple : "Le nombre de participants uniques correspond au nombre de personnes ayant participé à au moins un évènement (sans double compte)." donne pour "Nombre de participants uniques" : "Nombre de personnes ayant participé à au moins un évènement (sans double compte)." Ces définitions restent automatiques (🤖).
Structure des pages : le fichier de scan contient l'arborescence complète des pages visibles (`arbre` : rubrique, page, vues, dans l'ordre du menu). À la mise à jour, `glossaire_meta/referentiel` reçoit `structure` (cette arborescence, limitée aux pages qui ont des fiches ou ont été scannées), `structure_maj` et `pages` (ordre du menu, puis les anciennes pages qui ont encore des fiches). Le filtre "Page" du glossaire public suit cet ordre, regroupé par rubrique.
Mise à jour en 3 étapes (onglet "🔄 Mise à jour depuis le TdB") : 1. scanner (favori), 2. déposer le fichier du scan (analyse automatique, aucune écriture), 3. vérifier puis "✅ Mettre à jour le glossaire" (un seul bouton). L'étape 3 montre : les pages scannées absentes du glossaire (nouvelle page, ou "remplace" une ancienne page renommée dans le tableau de bord, proposée automatiquement par nom ou par champs/indicateurs communs ; le glossaire adopte alors le nom du tableau de bord : fiches, définitions par page, référentiel), le bilan des champs par page (nouveaux / ajoutés / retirés) et les descriptions reprises (cochées par défaut). Seules les pages cochées dans le favori figurent dans le fichier et dans l'étape 3.
Descriptions (survol) : DigDash n'affiche l'infobulle "Description" (élément unique en bas de page) qu'au survol de l'icône description de la barre d'outils du composant (`toolBar_<id>` > `.x-tool-description`) ; le favori simule ce survol pour chaque composant puis lit l'infobulle. Le libellé en `<ins>` devient le titre du composant, la mention "Cliquez pour plus de détails" est retirée.
Descriptions : les infobulles DigDash (`.dd-tooltip-container`, section "Description") sont rattachées au composant qui les contient, qui les référence (aria-describedby...) ou le plus proche (100 px). L'admin propose, case par case, de les reprendre comme définition des fiches indicateur (ou de créer la fiche si elle n'existe pas). Elles restent automatiques (`description_saisie: false`, `definition_source: 'tdb'`, 🤖) et ne remplacent jamais une description saisie.
4. Fichier téléchargé automatiquement à la fin, à déposer dans l'import. Les composants des pages Synthèse donnent un rapport indicatif, sans écriture automatique.

**Suivi des descriptions** (admin > ✏️ Mode édition, en haut) : champs des tableaux personnalisés, options d'affichage et indicateurs des pages ajoutés ou complétés par un scan (`date_import`, `nouvelle_import` ou `definition_source: 'tdb'` ; les indicateurs historiques sont exclus), filtrables par catégorie, classés en 🆕 Nouvelles (créées par un import, `nouvelle_import`), ✍️ En attente (sans description ou description automatique non validée, signalée 🤖) et ✅ Saisies (`description_saisie: true`), avec taux d'avancement. Une définition modifiée dans l'admin (édition, proposition validée, import Excel) passe la fiche en "Saisies" ; la case "Description rédigée ou validée par moi" permet aussi de valider un texte automatique tel quel. Colonne "Statut description" dans l'export Excel.

## Notions clés

- **Pages** : ne sont pas des fiches du glossaire, uniquement un filtre. Sélectionner une page dans le filtre affiche sa définition sous l'en-tête ; l'étiquette d'une page révèle cette même définition au survol (infobulle), partout où elle apparaît. Ces définitions sont stockées dans `glossaire_meta/referentiel` (`page_definitions`).
- **Mesure/Dimension** : cette étiquette n'apparaît que sur les fiches "champ de tableau personnalisé" - jamais sur les indicateurs de page.
- **Indicateur de page** (`source: "indicateur"`) vs **champ de tableau personnalisé** (`source: "champ_tableau"`) : deux natures de fiches distinctes, jamais fusionnées même à libellé identique ; tags visuels différents (📄 vs 🗂️). Filtrable via "Nature de fiche".
- **KPI** (`kpi: true`) : indicateur clé mis en avant sur une page, identifié par 🗝️.
- **Catégorie** : regroupement fonctionnel d'un champ de tableau personnalisé (ex. "3. Public") - à ne pas confondre avec le **groupe** (données aux définitions proches, ex. "Accès à l'emploi", consolidées en une fiche).
- **Variable hiérarchique** : mêmes données à différents niveaux d'agrégation (`hierarchie: {nom, niveau}`, niveau 0 = plus détaillé), avec ex æquo possibles.
- **Compteurs** (`compteurs/{id}`) : nombre de demandes en attente par fiche. En cas d'incohérence, bouton "🔄 Réparer les compteurs" dans `admin.html`.
- **Propositions** : `ajout`, `modification`, `suppression`, `groupe_lot`, `hierarchie_lot`, `groupe_suppression`, `hierarchie_suppression`. Chacune est visible et éditable par l'admin avant validation, qui écrit dans `glossaire_entrees`.

## Purge des propositions

Bouton **"🧹 Purger la base"** dans `admin.html` : supprime toutes les propositions et les compteurs de demandes (`propositions`, `compteurs`) après confirmation. Le glossaire (`glossaire_entrees`) n'est jamais touché.

## Vue "Tout"

Un bouton "Tout" apparaît à côté de la barre alphabétique : il affiche l'ensemble du glossaire (filtré par type/nature/page si un filtre est actif), organisé en blocs par lettre, plutôt que de devoir cliquer lettre par lettre.

## Affichage organisé par nature, repliable

Toute liste de résultats (lettre, page, "Tout", recherche) est désormais organisée en 3 blocs repliables dans cet ordre : 📘 Définitions de page, 📄 Indicateurs de page, 🗂️ Champs des tableaux personnalisés - séparés par une ligne, chacun affichant son nombre de fiches. En mode "Tout", chaque bloc est lui-même sous-organisé par lettre. Les compteurs sous les lettres de la barre A-Z reflètent les filtres type/nature actifs (recalculés à chaque changement de filtre).

## Tags vs éléments de définition

Tags visibles à côté d'un libellé : Mesure/Dimension, Indicateur de page/Champ tableau, 🗝️ KPI, Groupe - X variables, X niveaux hiérarchiques. La **catégorie** d'un champ de tableau personnalisé (ex. "3. Public") n'est pas un tag : elle apparaît en italique sous le titre dans la liste, et dans une section "Catégorie" dédiée du détail - c'est une information de définition, pas un badge de filtrage.

## Indicateurs Accueil fusionnés

Quand un indicateur de la page "Accueil" porte exactement le même libellé qu'un indicateur déjà présent sur sa page dédiée, `build_glossary.py` ne crée pas de seconde fiche : il rattache "Accueil" à la liste des pages de la fiche existante (et propage le KPI si besoin). Aucune définition n'est donc dupliquée pour ces cas.

## Mode édition directe (admin)

Bouton **"✏️ Mode édition"** dans `admin.html` : bascule vers un onglet permettant de chercher n'importe quelle fiche publiée par libellé, de la modifier (tous les champs, y compris groupe/hiérarchie/pages/sources) et d'enregistrer **directement** dans `glossaire_entrees`, sans passer par une proposition ni attendre de validation. Un bouton "🗑️ Supprimer cette fiche" permet aussi la suppression immédiate. Le bouton "+ Nouvelle fiche" ouvre un formulaire vierge pour créer une fiche de toutes pièces (écrite dans `glossaire_entrees`).

À utiliser pour les corrections rapides côté admin ; le circuit normal (proposition → validation) reste recommandé pour les contributions d'utilisateurs.

## Indicateurs homonymes fusionnés (hors Accueil)

Quand un indicateur porte exactement le même libellé sur plusieurs pages **non-Accueil**, une seule fiche est créée, avec une définition propre à chaque contexte (`definitions_par_page: {contexte: définition}`). Le détail public affiche alors un tableau "Page / Définition" au lieu d'un simple texte.

Cette fusion fonctionne aussi quand le même libellé se répète **plusieurs fois sur une même page** (ex. les catégories de ventilation "BRSA", "Bénéficiaires de l'obligation d'emploi"... citées une fois pour "Accès à l'emploi" et une fois pour "Présence en emploi" sur la page "Accès / Présence en emploi") : `build_glossary.py` détecte ces sections en repérant, dans l'ordre du fichier source, le dernier indicateur "principal" (non catégorie de ventilation) qui précède chaque catégorie, et l'utilise comme contexte - uniquement quand le libellé se répète réellement sur cette page (sinon le nom de la page seul suffit). La liste des catégories de ventilation reconnues (`BREAKDOWN_LABELS_RAW`) est en tête du script.

## Mode édition (ergonomie)

Le formulaire du mode édition admin reprend la mise en page de la fiche de consultation publique (titre, badges Type/Nature/KPI, sections Définition/Modalités/Cas d'usage/Pages/Sources/Groupe/Hiérarchie) mais chaque zone est directement modifiable en place, avec un bouton Enregistrer et un bouton Supprimer.

## Libellés proches fusionnés

Certains libellés désignent la même donnée sous une forme différente (ex. "BRSA" et "Bénéficiaires du RSA"). Une table `LABEL_ALIASES` en tête de `build_glossary.py` les fait fusionner sous un nom canonique commun ("Bénéficiaires du RSA / BRSA"), avec une définition par contexte comme les autres homonymes. À compléter si d'autres rapprochements de ce type sont identifiés.

## Groupes et hiérarchies : uniquement pour les champs

`groupe` et `hierarchie` ne sont désormais assignés qu'aux fiches `source: "champ_tableau"` - jamais aux indicateurs de page (qui restent des fiches individuelles, dédupliquées par libellé/contexte comme décrit ci-dessus, mais jamais consolidées derrière une fiche "Groupe"). Les mesures de tableaux personnalisés homonymes entre pages sont elles aussi fusionnées en une seule fiche avec une définition par page (même mécanisme que pour les indicateurs).

**KPI et groupe** : si un membre d'un groupe est KPI (`kpi: true`), le groupe entier est marqué KPI (icône 🗝️ affichée sur la fiche groupe).

## Tags renommés et réordonnés

Ordre d'affichage des étiquettes à côté d'un intitulé : **Indicateur/Champ** → **Mesure/Dimension** (uniquement si Champ) → **🗝️ KPI** (le cas échéant) → **Groupe - X variables** → **X niveaux hiérarchiques**.

- "Champ tableau perso." → **"Champ"**, infobulle "Champ présent dans un tableau personnalisé".
- "Indicateur de page" → **"Indicateur"**, infobulle "Indicateur présent sur une page de synthèse".
- KPI : icône 🗝️ seule (plus de texte), infobulle "Indicateur stratégique défini par le Comité National pour l'Emploi".

## Groupes : jamais de mélange indicateur/champ

Un groupe (ex. "Accès à l'emploi") peut exister à la fois côté indicateurs et côté champs de tableaux, mais ce sont deux fiches "Groupe" distinctes - jamais fusionnées entre elles. `build_glossary.py` assigne `groupe` à toute fiche correspondant à la règle, quelle que soit sa nature ; c'est `glossaire.html` (`buildDisplayItems`) qui consolide les membres par clé `(groupe, source)`, garantissant qu'un groupe ne mélange jamais indicateurs et champs.

## Familles de groupes reconnues

`GROUP_RULES` (en tête de `build_glossary.py`) : "Accès à l'emploi", "Présence en emploi", "Nombre d'accès à un emploi", "Nombre d'individus en emploi", "Délai moyen d'accès à l'emploi", "Inscrits depuis plus de X mois". Un groupe qui ne compterait qu'un seul membre après application des règles est automatiquement annulé (pas de groupe à un seul élément). À compléter si d'autres familles de libellés proches sont identifiées.

`CHAMP_LABEL_ALIASES` : variantes orthographiques d'un même champ de tableau personnalisé (ex. "Top 50 ans et +" / "Top 50 ans et plus"), fusionnées comme `LABEL_ALIASES` pour les indicateurs.

## Champs enrichis par leur indicateur homonyme

Un champ de tableau personnalisé sans définition (`""`) reprend automatiquement celle de l'indicateur portant exactement le même libellé, s'il en existe un. Ne remplace jamais une définition déjà renseignée. 18 champs concernés actuellement.

## Export Excel complet (public + admin)

Bouton **"📊 Exporter en Excel"** présent aussi bien sur le site public (`glossaire.html`, exporte le glossaire complet publié) que dans `admin.html`. Deux onglets :

- **Indicateurs** : ID, Libellé, KPI, Pages, Définition, Définitions par page (si différentes), Cas d'usage, Groupe, Période de calcul, Sources, Noms techniques.
- **Champs** : ID, Libellé, Type, Catégorie, Pages, Définition, Définitions par page (si différentes), Modalités, Cas d'usage, Groupe, Hiérarchie - Nom, Hiérarchie - Niveau, Période de calcul, Sources, Noms techniques.

La colonne **ID** est l'identifiant technique de la fiche : c'est elle qui permet la réimportation (voir ci-dessous).

## Import Excel : mise à jour globale (admin)

Bouton **"📥 Importer un Excel"** dans `admin.html` : accepte un fichier au même format que l'export (onglets "Indicateurs"/"Champs", mêmes colonnes). Pour chaque ligne :
- **ID renseigné et existant** → met à jour la fiche correspondante.
- **ID vide ou inconnu** → crée une nouvelle fiche, avec un id dérivé du libellé.

Une confirmation (nombre de lignes par onglet) est affichée avant toute écriture. Permet de corriger en masse le glossaire dans Excel (définitions, groupes, hiérarchie...) puis de réimporter en un clic, sans repasser par le mode édition fiche par fiche.

## Page d'accueil : mise en page

Style sobre (fonds clairs, bordures fines, radius modestes, peu d'ombres). Zone de contenu élargie (1360px), deux colonnes : contenu principal (actualités en bandeaux discrets, **Le Kiosque** - webinaires/newsletters/autres événements fusionnés en une seule grille de vignettes triée automatiquement du plus récent au plus ancien, limitée à 5 puis "Afficher plus", ressources en **véritable carrousel** avec flèches précédent/suivant) et colonne latérale flottante (agenda façon calendrier avec pastille jour/mois, bloc contact). Site responsive (mobile/tablette) sur les trois pages.

Le bandeau d'introduction accepte du HTML simple (paragraphes, listes, gras) pour un texte structuré.

**Agenda et disparition automatique** : un événement d'agenda dont la date est dépassée disparaît du calendrier le lendemain (J+1) - géré côté navigateur à l'affichage, aucune action admin nécessaire.

**Le Kiosque** n'affiche que les événements déjà passés (ou sans date) ; un événement à venir doit être saisi dans l'**Agenda**, pas dans le Kiosque - il y apparaîtra automatiquement une fois sa date passée si vous le dupliquez aussi côté Kiosque, ou ajoutez-le directement au Kiosque avec sa date : il restera invisible tant que la date n'est pas atteinte.

## Abonnement newsletter

Bouton "S'abonner à la newsletter" / "Se désabonner" sur la page d'accueil (dans le bloc Le Kiosque) : recueille un email, écrit dans la collection Firestore `newsletter_subscribers` (lecture réservée à l'admin). Dans l'admin (onglet 🏠 Accueil) : export de la liste en Excel, et import d'une liste d'emails (colonne "Email") pour ajouter/mettre à jour des abonnés en masse.

## Console admin : Glossaire vs Accueil

La barre d'outils admin distingue deux groupes d'onglets : **📚 Glossaire** (Propositions en attente / Mode édition) et **🏠 Accueil** (Contenu du site + Abonnés newsletter). Dans "Contenu du site", chaque bloc (agenda, actualités, Le Kiosque, ressources, liens de pied de page) affiche les **éléments existants pré-remplis** (pas seulement un formulaire d'ajout) : modifiez-les directement, supprimez-en avec "🗑️ Supprimer", ou ajoutez-en avec "+ Ajouter". Le contenu par défaut chargé dans cet éditeur avant toute sauvegarde est strictement identique à celui affiché publiquement (`DEFAULT_SITE_CONTENT` dans `admin.html` = `DEFAULT_CONTENT` dans `index.html`) : à maintenir synchronisé si l'un des deux est modifié directement dans le code.

## Module FAQ

Page publique `faq.html` : bandeau de cadrage (modération, intérêt collectif, absence d'engagement de délai, redirection e-mail), recherche en temps réel (pondérée sujet > description > réponse), bouton "Poser une question" ouvrant un formulaire dont les listes "Périmètre concerné" puis "Précision" se construisent dynamiquement selon le "Type de demande" choisi. Seules les questions publiées (répondues) sont visibles, chacune avec un bouton "j'aime" indépendant sur la question et sur la réponse (un like par question/réponse et par navigateur, via `localStorage`).

Gérée depuis l'admin (❓ FAQ, deux sous-onglets) :
- **Modération** : file d'attente (répondre puis publier, génère un lien `mailto:` pré-rempli vers l'auteur), liste des questions publiées (modifier la réponse ou dépublier), ajout manuel d'un couple question/réponse sans passer par un utilisateur.
- **Arborescence** : les référentiels partagés ("Pages du tableau de bord", "Objets techniques") sont des listes uniques modifiables en un point ; chaque "Type de demande" pointe vers un référentiel (+ options propres à la branche) pour construire son périmètre, et peut déclencher un niveau de précision supplémentaire (référentiel + libellé) sur un choix de périmètre précis. Toute modification d'un référentiel se répercute automatiquement sur toutes les branches qui le référencent.

### Modèle de données Firestore
- `faq_referentiels/config` → `{data: {pages: {nom, items:[]}, objets_techniques: {nom, items:[]}}}`
- `faq_arbre/config` → `{data: {types: [{nom, perimetre_label, perimetre_source, perimetre_extra:[], precision: null|{trigger, label, source}}]}}` (`perimetre_source`/`precision.source` valent `"referentiel:pages"`, `"referentiel:objets_techniques"` ou `""`)
- `faq_content/config` → `{data: {contact_email}}`
- `faq_emails/{id}` → `{email}` (même id que la question ; lecture réservée à l'admin)
- Lien direct vers une question publiée : `faq.html#q=<id>` (utilisé par le bouton "📧 Préparer la réponse" de la modération, qui ouvre un e-mail prérempli à l'auteur).
- `faq_questions/{id}` → pseudo, type, perimetre, precision, sujet, description, impact, lien, reponse, statut (`en_attente`|`publiee`), date_creation, date_reponse, likes_question, likes_reponse

## Feuille de route (roadmap)

Popup plein écran (bouton "✕ Fermer"), ouverte en cliquant sur le lien "Voir la feuille de route" de l'actualité "Backlog des évolutions". Organisée en Epics > Domaines > Tâches (arborescence repliable) ; chaque tâche affiche une barre sur une frise chronologique si au moins une date est renseignée (début/fin de dev, début/fin de recette, livraison estimée), avec défilement horizontal pour parcourir tout le calendrier. Une légende de couleurs par typologie (Cadrage/Conception, Fonctionnalité/Évolution, Interface utilisateur/Design, Données/Ingénierie, Sécurité & Droits, Accompagnement au changement) est affichée en haut.

Gérée intégralement depuis l'admin (🗺️ Roadmap) : ajout/suppression/modification/réordonnancement (▲/▼) à chaque niveau (epic, domaine, tâche), stockée dans le document Firestore `site_content/roadmap` (déjà couvert par les règles existantes : lecture publique, écriture admin).

## Score EcoIndex (éco-conception)

Badge lettre (A à G, fond vert) affiché en bas à droite du pied de page sur `index.html` et `glossaire.html`, lien vers le détail du résultat sur ecoindex.fr. Éditable sans code depuis l'admin (🏠 Accueil > Contenu du site > "Score EcoIndex"). Contrairement au RGAA, l'EcoIndex (GreenIT.fr) repose sur une formule publique et entièrement automatisable (nombre d'éléments DOM, poids de la page, nombre de requêtes) : à recalculer sur https://www.ecoindex.fr après toute évolution significative du site, et à mettre à jour ici avec le nouvel id de résultat.

## Notes

- Aucune donnée personnelle stockée côté client : l'email des contributeurs n'est lisible que par l'admin (règles Firestore).
