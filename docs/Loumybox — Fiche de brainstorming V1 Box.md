# Loumybox — Fiche de brainstorming V1 Box

### Vision et positionnement

Loumybox est la plateforme qui fait gagner du temps aux propriétaires de box, et qui donne aux locataires une vue claire sur ce qu'ils louent et ce qu'ils paient. Le produit démarre sur le box, puis s'étend aux logements (appartements, maisons).

- **Promesse propriétaire :** louer, encaisser et ranger ses documents sans se déplacer ni courir après les loyers.
- **Promesse locataire :** réserver un box en ligne, puis retrouver au même endroit son bail, ses paiements, ses quittances et son code d'accès.
- **Différenciateur :** la gestion multi-sociétés. Un propriétaire pilote toutes ses SCI, chacune avec ses sites, ses biens et ses associés.
- **Pourquoi le box d'abord :** l'offre logicielle pour petits propriétaires de box est mince, alors que la gestion d'appartements est déjà très concurrencée et plus lourde réglementairement.

Aujourd'hui, le prototype existant (MyLocation / BoxSaintMichel) couvre sites, dossiers, locataires, baux, documents et partage. Il lui manque la couche Société, l'argent (paiements, quittances, relances) et toute la partie publique.

## Cibles et douleurs

La cible V1 est le propriétaire de box qui gère seul, à travers une ou plusieurs SCI, sans gestionnaire ni logiciel dédié.

| Profil | Ce qu'il fait aujourd'hui | Ce qui lui coûte du temps | Ce qu'il attend |
| --- | --- | --- | --- |
| Propriétaire (gérant de SCI) | Excel, dossiers papier, emails éparpillés | Visites, suivi des loyers payés en chèque ou virement, relances, quittances | Louer sans se déplacer, voir qui a payé, tout ranger par société |
| Associé d'une SCI | Demande des nouvelles au gérant | Aucune visibilité directe sur les revenus et l'occupation | Un accès en lecture à sa société |
| Locataire actuel | Appelle ou écrit au propriétaire | Retrouver son bail, une quittance, un code d'accès | Un espace avec paiements, documents et code |
| Futur locataire | Cherche sur Leboncoin, appelle, visite | Savoir si un box est libre, à quel prix, quelle taille | Voir les box libres, réserver ou louer en ligne |

Question ouverte : la cible prioritaire est-elle le particulier avec 10 à 20 box, ou le semi-pro avec plusieurs sites et plus de 100 box ?

## Modèle de données

La couche Société s'insère entre le propriétaire et ses sites : c'est elle qui porte les baux, les quittances, le compte bancaire et les associés. Elle doit être posée avant d'avoir des données réelles.

&#91;embedded content: modèle de données · propriétaire, sociétés, sites, biens\]

Sous chaque bien : un bail, un locataire, ses paiements et ses documents. Rôles prévus : propriétaire (tout), gestionnaire (opérations courantes), associé (lecture seule sur sa société), locataire (son portail uniquement).

## Périmètre V1 et hors V1

La V1 couvre le box de bout en bout : un propriétaire s'inscrit seul, ajoute ses sociétés et ses box, et loue en ligne, depuis une application mobile Expo testée en bêta fermée. Les logements arrivent ensuite.

| Dans la V1 | Plus tard |
| --- | --- |
| Application mobile Expo (iOS et Android), en bêta fermée | Publication sur l'App Store et Google Play |
| Sociétés → Sites → Box, avec import Excel des box | Appartements, maisons, locaux |
| Prise en main sans aide : parcours guidé en quelques étapes, modèles de bail de box | Charges et régularisations annuelles |
| Coffre-fort de documents par société, site, box et bail | Synchronisation Gmail / Outlook |
| Page publique du site : plan, box libres, tailles, prix (web) | Comptabilité et export expert-comptable |
| Demande de réservation ou location directe, au choix du propriétaire | Indexation automatique des loyers |
| Préférence de paiement du locataire : chèque, espèces, virement, prélèvement |  |
| Suivi des paiements, quittances automatiques, relances |  |
| Portail locataire : paiements, documents, code d'accès |  |
| Adresse email dédiée par société, emails rangés par box |  |
| Accès associés en lecture seule |  |

L'email intégré passe par une adresse dédiée par société (ex. `abcsci@loumybox.fr`) plutôt que par une synchronisation de la boîte du propriétaire : même bénéfice (rien ne se perd), pour une fraction de l'effort.

## Application mobile V1

La V1 est une application mobile Expo (React Native), distribuée à un petit groupe de propriétaires bêta-testeurs, sans passer par les stores.

| Sujet | Décision |
| --- | --- |
| Technologie | Expo et React Native, dans le monorepo (`apps/mobile`), appelant la même API Fastify que le web |
| Tests personnels | Expo Go, en scannant le QR code de `npx expo start` |
| Distribution aux bêta-testeurs | Distribution interne EAS Build : fichier APK sur Android, build ad hoc sur iPhone (compte Apple Developer, environ 99 € par an, appareils enregistrés) |
| Mises à jour pendant la bêta | EAS Update, sans réinstaller l'application |
| Interface | NativeWind avec les mêmes tokens que le web, composants au style shadcn adaptés au mobile |
| Page publique et réservation | Restent sur le web : un futur locataire venu d'une annonce n'installera pas d'application |

Expo Go ne sert pas pour les bêta-testeurs : depuis mai 2026, il n'ouvre plus les projets d'un autre compte Expo.

## Parcours de location

Pour chaque site, le propriétaire choisit le mode : demande de réservation à valider, ou location directe quand il a de la place et veut aller vite. Dans les deux cas, le locataire crée un compte et indique sa préférence de paiement.

&#91;embedded content: parcours de location · 2 modes, 1 validation\]

En location directe, le premier paiement se fait en ligne. Après une demande validée, il suit la préférence du locataire : chèque, espèces ou virement sont marqués « reçu » par le propriétaire, le prélèvement est suivi automatiquement.

| Préférence du locataire | Qui confirme le paiement | Quittance |
| --- | --- | --- |
| Prélèvement SEPA | Automatique | Envoyée automatiquement |
| Virement | Le propriétaire, en un clic | Envoyée après confirmation |
| Chèque | Le propriétaire, en un clic | Envoyée après confirmation |
| Espèces | Le propriétaire, en un clic | Envoyée après confirmation |

## Direction visuelle

Style épuré et classe : palette, typographie, composants et règles détaillés dans Doc.

## Écrans à maquetter dans Figma

Dix écrans suffisent pour faire valider les deux parcours clés : le propriétaire qui met ses box en ligne, et le futur locataire qui en réserve un. Les écrans marqués « clé » sont à montrer en priorité aux clients potentiels.

Tous les écrans sont maquettés en format téléphone (390 × 844 px), selon la section Mobile de la charte graphique. Les écrans 8 et 9 (page publique et réservation) ont aussi une version web.

| # | Écran | Côté | Ce qu'il doit montrer | Priorité |
| --- | --- | --- | --- | --- |
| 1 | Inscription et prise en main | Propriétaire | Création du compte, première société, premier site, import Excel des box, en 3 à 4 étapes | Clé |
| 2 | Tableau de bord multi-sociétés | Propriétaire | Sélecteur de société, box libres / occupés / en attente, loyers reçus et en retard du mois | Clé |
| 3 | Plan d'un site | Propriétaire | Box en grille colorée par statut, clic sur un box pour voir locataire et paiements | Clé |
| 4 | Fiche box | Propriétaire | Taille, prix, statut, bail en cours, documents, historique des locataires | Normale |
| 5 | Demandes de réservation | Propriétaire | File des demandes à accepter ou refuser, pièces fournies par le candidat | Clé |
| 6 | Suivi des paiements | Propriétaire | Mois par mois : payé, en attente, en retard, mode de paiement, relance en un clic | Clé |
| 7 | Documents et emails | Propriétaire | Coffre-fort par société / site / box, emails reçus rangés par box | Normale |
| 8 | Page publique du site | Futur locataire | Photos, plan des box libres, tailles, prix, bouton « Réserver » ou « Louer maintenant » | Clé |
| 9 | Tunnel de réservation | Futur locataire | Création du compte, pièce d'identité, RIB, préférence de paiement, premier paiement si location directe | Clé |
| 10 | Portail locataire | Locataire | Prochain loyer, historique, quittances, bail, code d'accès, contact du propriétaire | Clé |

## Hypothèses risquées et questions aux clients potentiels

L'hypothèse la plus risquée : un petit propriétaire de box paiera un abonnement pour un outil qui remplace son Excel. La maquette sert d'abord à tester ça.

| Hypothèse | Risque si elle est fausse | Question à poser pendant la démo |
| --- | --- | --- |
| Le propriétaire paiera un abonnement | Pas de modèle économique | « Combien de temps passez-vous par mois sur vos box ? Combien paieriez-vous pour le diviser par deux ? » |
| Le gérant a plusieurs sociétés ou associés | Le différenciateur multi-sociétés ne compte pas | « Combien de SCI gérez-vous ? Vos associés vous demandent-ils des comptes ? » |
| Le propriétaire acceptera la location directe sans visite | La location directe reste inutilisée | « Laisseriez-vous quelqu'un louer un box sans l'avoir rencontré ? À quelles conditions ? » |
| Les locataires utiliseront un portail | Le portail reste vide, le proprio continue à tout faire | « Que vous demandent vos locataires le plus souvent ? » |
| Le paiement par chèque ou espèces reste minoritaire | Le suivi automatique ne marche pas, saisie manuelle partout | « Comment vos locataires paient-ils aujourd'hui, en proportion ? » |
| Le propriétaire s'inscrit seul, sans aide | Coût d'accompagnement trop élevé | Lui faire faire l'écran 1 sans explication, et observer où il bloque |

Pour chaque démo, noter : nombre de box, nombre de sociétés, modes de paiement actuels, outil actuel, et les 3 écrans qui ont fait réagir.

## Idées parquées et prochaines étapes

La prochaine étape est de maquetter les 7 écrans clés dans Figma, puis de les montrer à 5 propriétaires de box.

**Idées parquées** (intéressantes, pas pour la V1) :

- Liste d'attente automatique : quand un box se libère, le premier candidat est prévenu.
- Génération automatique du code de portail ou de cadenas à la signature.
- Annonce Leboncoin générée depuis la page publique du site.
- Assurance box proposée au locataire pendant la réservation.
- Modèle économique à trancher : abonnement par box, par société, ou pourcentage sur les loyers encaissés.

**Prochaines étapes :**

- [ ] Maquetter les 7 écrans clés dans Figma, en format téléphone
- [ ] Préparer les données d'exemple (deux sociétés, sites, box, locataires dont un en retard)
- [ ] Ajouter la couche Société au modèle de données du prototype
- [ ] Créer l'application Expo dans `apps/mobile`, connectée à l'API existante
- [ ] Ouvrir un compte Apple Developer et configurer la distribution interne EAS
- [ ] Lister 5 propriétaires de box à rencontrer et recruter comme bêta-testeurs
- [ ] Préparer le script de démo avec les questions ci-dessus
- [ ] Trancher la cible prioritaire : particulier (10 à 20 box) ou semi-pro (plus de 100 box)
