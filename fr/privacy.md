---
title: Politique de confidentialité de Calcul d’IMC
lang: fr
---

# Politique de confidentialité de BMI Calculator: Weight Journal

*Ceci est une traduction. En cas de divergence avec la [version anglaise](../privacy), la version anglaise prévaut.*

Date d’entrée en vigueur : 2026-12-06

Cette politique explique comment BMI Calculator: Weight Journal (affichée « Calcul d’IMC » sur votre écran d’accueil, l’« App »), développée par Stanislau Malchanau (« nous »), traite vos informations. En bref : **nous ne collectons, ne vendons ni ne partageons vos données personnelles. Votre poids et vos mesures corporelles restent sur votre iPhone et dans Apple Santé, si vous la connectez. Aucun chiffre concernant votre corps n’est jamais envoyé, ni à nous, ni à nos statistiques, ni à qui que ce soit. L’App n’est pas un dispositif médical et ne donne pas de conseils médicaux.**

## 1. Données conservées par l’App

L’App conserve sur votre appareil : vos pesées (le poids, l’unité dans laquelle vous l’avez saisi, la date, l’heure et le fuseau horaire, une note facultative et leur provenance, par exemple une saisie dans l’App, Apple Santé ou un fichier que vous avez importé), vos mesures de taille et de tour de taille, votre année et votre mois de naissance (ou la date complète, si Apple Santé la connaît), votre sexe si l’App a eu besoin de le demander (uniquement pour les moins de 20 ans, voir la section 9), votre objectif (perdre, prendre, maintenir ou simplement suivre votre poids, avec son poids cible, son rythme et ses dates), les pauses que vous définissez (avec leur raison, comme une maladie, des vacances ou une grossesse), à quelle fréquence et à quel moment vous souhaitez vous peser, vos réponses aux questions du premier lancement et vos réglages (unités, seuils d’IMC, « Sans chiffres », sons et vibrations). Les pesées supprimées restent 30 jours dans « Supprimés récemment » pour que vous puissiez les restaurer.

Ces données décrivent votre corps, et de nombreuses lois les considèrent comme des données de santé. Elles ne quittent jamais votre appareil et les endroits que vous choisissez (Apple Santé, section 2 ; un fichier que vous exportez, section 8). Nous n’exploitons aucun serveur qui reçoit vos données, nous n’y avons pas accès, et l’App ne les envoie jamais à un service d’IA en ligne ni à qui que ce soit.

## 2. Apple Santé

L’utilisation d’Apple Santé est facultative ; le journal fonctionne sans. Si vous l’autorisez, l’App :

- écrit dans Apple Santé chaque pesée que vous ajoutez dans l’App, votre taille, votre tour de taille et votre indice de masse corporelle, pour que d’autres apps et celles de votre médecin puissent les utiliser ;
- lit dans Apple Santé votre poids (par exemple celui d’une balance connectée ou d’une autre app), votre taille, votre tour de taille, votre pourcentage de masse grasse, votre masse maigre, votre date de naissance et votre sexe biologique, pour que les pesées de votre balance rejoignent votre tendance et que votre IMC soit évalué selon votre âge. Elle peut être réveillée en arrière-plan lorsqu’un nouveau poids arrive dans Apple Santé.

Ce que l’App lit dans Apple Santé reste sur votre iPhone. Les données de santé ne sont jamais utilisées pour la publicité ou le marketing, jamais vendues, jamais envoyées à nos statistiques d’utilisation (section 6), jamais stockées dans iCloud par l’App (section 3) et jamais partagées avec qui que ce soit. Apple Santé conserve et synchronise ses propres données conformément à la Politique de confidentialité d’Apple (https://www.apple.com/legal/privacy/). Vous pouvez modifier à tout moment ce que l’App peut lire et écrire dans Réglages iOS > Confidentialité et sécurité > Santé > Calcul d’IMC, ou dans l’app Santé.

## 3. iCloud

Si vous êtes connecté à iCloud, l’App synchronise uniquement ceux de ses réglages qui ne contiennent aucun chiffre concernant votre corps (comme les unités, les heures de rappel, la fréquence des pesées et « Sans chiffres ») via CloudKit d’Apple, dans la base de données privée de votre propre compte iCloud, afin qu’ils soient là sur un nouveau téléphone. Vos pesées, votre taille et vos autres mesures ne sont jamais stockées dans iCloud par l’App ; sur un nouvel iPhone, elles reviennent d’Apple Santé, qui les transfère elle-même entre vos appareils. Nous ne pouvons ni voir ni lire vos données iCloud. Lorsqu’un réglage change, le service push d’Apple peut réveiller l’App pour qu’elle récupère la modification ; cette notification ne contient aucune de vos données. La sauvegarde iCloud de votre iPhone peut aussi inclure les données de l’App, selon les conditions d’Apple.

## 4. Notifications, widgets et Activité en direct du matin

Les rappels de pesée sont programmés sur votre iPhone, et seulement si vous autorisez les notifications. Ils ne contiennent aucun chiffre. Les widgets lisent les données de l’App sur votre appareil ; sur l’écran verrouillé, ils masquent les chiffres jusqu’au déverrouillage de l’iPhone, et en mode « Sans chiffres » ils n’en affichent aucun.

Si vous activez l’Activité en direct du matin, elle apparaît sur votre écran verrouillé à l’heure choisie, même lorsque l’App n’est pas ouverte. Pour cela, l’App envoie à notre petit serveur relais le jeton push d’Apple qui permet de lancer l’Activité en direct, les jours et l’heure que vous avez choisis et votre fuseau horaire. Aucun poids, aucun autre chiffre concernant votre corps, aucun nom, aucune adresse e-mail, aucun compte ni aucun identifiant d’appareil n’est envoyé. À l’heure dite, le serveur demande au service push d’Apple de lancer l’Activité en direct sur votre iPhone. Le serveur ne conserve le jeton et le programme que tant que l’Activité en direct du matin est activée, et les supprime lorsque vous la désactivez. Le serveur fonctionne sur Cloudflare Workers ; comme tout service internet, Cloudflare voit l’adresse IP d’une requête pendant qu’il la transmet et peut conserver des journaux techniques de courte durée pour la sécurité et la fiabilité, selon sa propre politique de confidentialité (https://www.cloudflare.com/privacypolicy/) ; nous ne conservons pas cette adresse. Si vous désactivez les Activités en direct de l’App dans Réglages iOS, rien n’est envoyé.

## 5. Achats

Les abonnements sont vendus et traités par Apple via l’App Store. Nous ne recevons pas vos informations de paiement. Apple indique à l’App si votre abonnement est actif, quelle formule vous avez choisie et son prix, si le renouvellement est activé et si une offre est disponible pour votre compte Apple ; la section 6 précise ce qui en est transmis à nos statistiques d’utilisation.

## 6. Statistiques d’utilisation et rapports de plantage

Pour savoir quelles fonctions aident et où l’App gêne, l’App envoie des signaux d’utilisation anonymes à TelemetryDeck, un service d’analyse de TelemetryDeck GmbH (Augsbourg, Allemagne) dont les serveurs sont dans l’UE. Son code est le seul code de l’App qui ne vient ni d’Apple ni de nous. Un signal désigne une action dans l’App : par exemple, qu’une étape du premier lancement a été terminée et laquelle de ses réponses à choix multiple a été choisie (ce qui vous parlait, le type d’objectif choisi dans la liste, combien de fois par semaine vous souhaitez vous peser, si vous avez touché le bouton pour connecter Apple Santé et si vous avez autorisé les rappels), combien de temps a pris la première pesée, qu’une pesée a été ajoutée dans l’App et dans quelle unité, qu’un objectif a été fixé (son type uniquement), qu’une fenêtre a été ouverte, qu’un rapport PDF a été créé (sa période et son nombre de pages) ou qu’un fichier a été importé (avec un nombre approximatif de ses lignes), que l’écran d’abonnement ou une offre a été affiché, qu’une formule a été choisie ou qu’un abonnement a commencé, a été renouvelé, restauré ou remboursé, que l’App a demandé une note, ou, sous forme de code d’erreur court, que quelque chose n’a pas fonctionné, par exemple que l’App Store n’a pas répondu. Il est accompagné d’un horodatage arrondi à l’heure et de détails techniques généraux : les versions de l’App et d’iOS, le modèle de l’appareil, la langue, la région et le fuseau horaire, et des réglages d’affichage et d’accessibilité comme le mode sombre ou la taille du texte. Lorsqu’un abonnement commence ou est renouvelé, son signal comporte aussi la formule, son prix converti en dollars américains, la devise et le pays de votre App Store, afin que nous voyions quelles formules les gens choisissent.

Un signal ne contient jamais votre poids, votre taille, votre tour de taille, votre IMC, votre masse grasse, votre poids cible ni aucun autre chiffre concernant votre corps, ni votre âge ou votre sexe, ni vos notes, ni rien de ce que l’App lit dans Apple Santé (pas même le fait qu’une pesée en provient), ni votre nom, votre adresse e-mail, votre compte Apple ou votre position. Votre installation n’est identifiée que par un identifiant aléatoire que l’App sale et hache avant l’envoi, de sorte que les signaux ne peuvent pas remonter jusqu’à vous ni vous suivre d’une app à l’autre. TelemetryDeck ne conserve aucune adresse IP et n’utilise pas de cookies. Nous n’utilisons ces signaux que comme statistiques pour améliorer l’App ; nous ne les vendons pas, ne les partageons pas avec des annonceurs et ne les utilisons pas pour vous suivre. L’App ne contient aucun code publicitaire ou de suivi et ne vous suit pas à travers d’autres apps ou sites web.

Par ailleurs, si vous choisissez de partager des analyses avec les développeurs d’apps dans Réglages iOS > Confidentialité et sécurité > Analyses et améliorations, Apple peut nous fournir des statistiques d’utilisation et des rapports de plantage agrégés et anonymes. Ils ne vous identifient pas.

## 7. Game Center

Si vous êtes connecté à Game Center, les succès liés à la régularité de vos pesées sont transmis à Game Center d’Apple sous votre compte Game Center et traités conformément à la Politique de confidentialité d’Apple. Un succès indique seulement qu’une série ou un palier a été atteint ; aucun poids ni aucun autre chiffre concernant votre corps n’est envoyé, et il n’y a pas de classements. Nous ne recevons pas votre identité Game Center.

## 8. Import et rapport PDF

L’import d’un fichier CSV venant d’une autre app de suivi du poids, et le rapport PDF d’une période pour votre médecin, se font sur votre appareil. L’App ne lit que le fichier que vous choisissez, et un rapport ne va que là où vous l’envoyez avec la feuille de partage ; il contient les pesées, la taille, l’âge, le sexe et l’objectif de cette période : ne le partagez donc qu’avec des personnes de confiance.

## 9. IMC et informations de santé

L’App affiche votre indice de masse corporelle et une plage de poids santé à titre indicatif uniquement. Elle utilise les plages de l’Organisation mondiale de la Santé pour les adultes, ou celles des autorités de santé du Japon, de la Corée ou de Taïwan lorsque la région de votre iPhone y est réglée (vous pouvez changer les seuils dans les Réglages) ; pour les moins de 20 ans, les percentiles d’IMC selon l’âge des Centres pour le contrôle et la prévention des maladies des États-Unis (CDC) ; et le rapport tour de taille / taille. L’App ne fixe aucun poids cible pour les moins de 18 ans. L’App n’est pas un dispositif médical ; elle ne diagnostique, ne traite ni ne prévient aucune affection et ne donne pas de conseils médicaux. Parlez-en à un médecin avant de modifier volontairement votre poids, surtout si vous êtes enceinte, si vous avez moins de 18 ans ou si vous vivez avec un trouble du comportement alimentaire ou un autre problème de santé.

## 10. Ce que l’App ne fait pas

L’App ne lit ni votre position, ni vos contacts, ni votre photothèque, ni votre appareil photo, ni votre micro, et elle n’a ni compte, ni connexion, ni publicité, ni messagerie, ni fil public.

## 11. Enfants

L’App ne s’adresse pas aux enfants de moins de 13 ans et ne collecte sciemment aucune information personnelle auprès de quiconque, y compris les enfants de moins de 13 ans (ou l’âge équivalent dans votre pays). Tout ce qu’une personne saisit reste sur son appareil et dans sa propre app Santé.

## 12. Conservation et suppression des données

Les données restent tant que vous les gardez. Vous pouvez supprimer une pesée dans l’App à tout moment ; elle attend 30 jours dans « Supprimés récemment », puis disparaît de l’App. Une pesée que l’App a écrite dans Apple Santé y est supprimée au même moment (et réécrite si vous la restaurez) ; vous pouvez aussi supprimer toute donnée de santé dans l’app Santé. Vous pouvez supprimer tout ce que l’App conserve en supprimant l’App, et ses réglages dans iCloud dans Réglages iOS > [votre nom] > iCloud > Gérer le stockage du compte > Calcul d’IMC. Comme nous ne détenons aucune copie, il n’y a rien d’autre à supprimer de notre côté. Les signaux d’utilisation sont anonymes et ne peuvent pas vous être associés, et notre serveur relais ne conserve rien sur vous une fois l’Activité en direct du matin désactivée ; il n’existe donc, ni d’un côté ni de l’autre, aucun dossier personnel à consulter ou à supprimer.

## 13. Vos droits

Selon l’endroit où vous vivez (par exemple en vertu du RGPD dans l’UE, du UK GDPR, du CCPA/CPRA en Californie, de l’APPI au Japon, de la PIPA en Corée ou de la LGPD au Brésil), vous pouvez avoir le droit d’accéder à vos données personnelles, de les rectifier, de les supprimer ou d’en obtenir la portabilité, ainsi que de vous opposer à leur traitement ou de le limiter. Comme nous ne détenons pas vos données, vous pouvez exercer ces droits directement sur votre appareil, dans Apple Santé et dans iCloud comme décrit ci-dessus ; le rapport PDF et l’export propre d’Apple Santé vous donnent vos pesées. Vous pouvez aussi nous contacter pour toute demande ou question, et vous pouvez déposer une plainte auprès de votre autorité locale de protection des données.

Nous ne vendons ni ne partageons d’informations personnelles au sens du CCPA/CPRA.

## 14. Modifications

Si cette politique change, nous mettrons à jour la date d’entrée en vigueur ci-dessus et, pour les changements importants, nous vous en informerons dans l’App.

## 15. Contact

Stanislau Malchanau, Biélorussie
E-mail : 7tam.official@gmail.com
