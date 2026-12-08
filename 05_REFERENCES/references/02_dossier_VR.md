# Dossier technique 02 — VR de confort et de distraction en oncologie

## 1. Résumé
La réalité virtuelle immersive (VR) peut proposer une distraction ou une expérience apaisante pendant certaines situations de soins. Des revues systématiques en oncologie rapportent des résultats encourageants sur l'anxiété et la douleur, notamment chez des enfants pendant des gestes avec aiguille et chez des patients recevant une chimiothérapie. Les études restent hétérogènes et souvent de taille limitée : le projet PACTE doit donc viser d'abord la faisabilité et l'acceptabilité, pas promettre un effet médical garanti.

## 2. Cas d'usage prioritaires
**MVP conseillé :** distraction courte pendant une attente ou un geste anxiogène non urgent, uniquement si l'équipe soignante confirme que le casque est compatible avec la situation.
- Enfants : exploration sous-marine, animaux, mini-jeu de bulles, dessin spatial.
- Adultes : plage, forêt, voyage contemplatif, respiration guidée, musique.
- Seniors : paysages stables, visite de lieux familiers, narration audio, interface à gros boutons.

Ne pas utiliser pendant une situation nécessitant communication continue, surveillance rapprochée ou accès immédiat au visage/aux yeux, sauf validation explicite du personnel.

## 3. Architecture fonctionnelle
`Patient choisit un mode → soignant vérifie l'adéquation → lancement contenu → pause/arrêt à tout moment → nettoyage et rangement`

Composants :
1. Casque VR autonome ou smartphone compatible avec un visualiseur simple.
2. Bibliothèque de contenus 360° ou application VR légère.
3. Interface de sélection simple (3 à 6 choix maximum).
4. Bouton pause / sortie immédiatement accessible.
5. Casque audio optionnel, réglage de volume et sous-titres.
6. Interface faciale lavable ou consommable à usage individuel.
7. Station de rangement propre et identifiée.
8. Procédure de nettoyage validée par le fabricant et l'équipe d'hygiène.

## 4. Contenus à produire
Commencer par des vidéos 360° courtes et stables, idéalement 2 à 5 minutes pour les premiers tests d'utilisabilité (durée de test, pas prescription médicale).
- Jardin méditerranéen, mer calme, ciel étoilé, aquarium.
- Visite virtuelle d'un lieu choisi par les patients.
- Mini-jeu sans déplacement rapide : attraper des bulles, observer des poissons, peindre dans l'espace.
- Audio guidé facultatif : relaxation ou respiration, sans injonction à respirer d'une certaine manière.
- Mode « présence » : paysage fixe avec sons doux.

Éviter : caméra qui tourne vite, chutes simulées, flashs, scènes anxiogènes, compétition, sons soudains et contenu qui infantilise les adultes.

## 5. Choix technique
### Option A — prototype ultra-frugal
Tablette + vidéo immersive non interactive + casque audio individuel. Le prototype valide les contenus et le parcours utilisateur sans développer une application VR.

### Option B — VR autonome
Casque autonome compatible avec les exigences de nettoyage de l'établissement. Bibliothèque locale de contenus, lancement hors ligne et interface simplifiée. Les références commerciales doivent être évaluées selon disponibilité locale, support, politique de mise à jour et compatibilité des produits de nettoyage.

### Option C — application personnalisée
Développement Unity ou moteur équivalent, avec scènes courtes, menu simple, mode hors ligne et analytics minimaux non identifiants. À envisager seulement après validation du besoin.

## 6. Sécurité, hygiène et limites
- **Cinétose / inconfort** : vertiges, nausées, fatigue visuelle, maux de tête ou désorientation possibles. Utiliser des scènes statiques, arrêter dès le premier inconfort et ne jamais forcer.
- **État clinique** : demander au personnel si la VR est appropriée ce jour-là. Fatigue importante, troubles visuels, migraines, confusion, agitation, nausées ou contraintes liées au soin peuvent rendre l'usage inadapté.
- **Communication** : le patient doit pouvoir entendre les consignes nécessaires ; volume modéré, supervision et arrêt immédiat.
- **Hygiène** : les surfaces en contact avec le visage et les mains sont à risque de contamination croisée si elles sont partagées sans protocole. Choisir un facial lavable/remplaçable et des matériaux compatibles avec la désinfection. Suivre les instructions du fabricant et la procédure de l'hôpital. Une lingette au hasard peut endommager l'optique ou le revêtement.
- **Immunodépression** : l'équipe d'hygiène doit déterminer si l'appareil partagé est acceptable ; préférer un appareil individuel ou une option sans contact si nécessaire.
- **Vie privée** : désactiver caméra/micro si non nécessaires ; pas de capture du visage, de la voix ou de données cliniques.
- **Accessibilité** : proposer une solution sans casque, réglage lunettes, sous-titres, contrôle simple et aide humaine.

## 7. Évaluation de la preuve
Les revues disponibles suggèrent un potentiel de réduction de l'anxiété et de la douleur dans certains contextes. Elles ne prouvent pas que toute expérience VR fonctionne pour chaque patient, ni qu'elle remplace analgésie, anxiolyse, accompagnement psychologique ou soins standards.
- Revue et méta-analyse d'essais randomisés chez des patients recevant une chimiothérapie : 15 essais, 607 adultes et 257 enfants ; résultats favorables sur plusieurs mesures, mais auteurs demandent des essais plus robustes.
- Revue systématique 2025 : 15 essais randomisés (7 pédiatriques, 8 adultes), résultats positifs rapportés, qualité méthodologique allant de forte à modérée pour la plupart des études.
- Chez les enfants pendant les gestes d'accès vasculaire, une revue de 7 études rapporte des résultats encourageants, surtout pour la détresse physique et la douleur.

## 8. Protocole MVP hors patient
1. Créer 3 scènes 360° de 2 à 5 minutes.
2. Tester sur des membres de l'équipe non patients, volontaires.
3. Mesurer compréhension du menu, confort, facilité d'arrêt, vertiges et préférence de contenu.
4. Faire valider matériel et désinfection par un référent hygiène.
5. Présenter le protocole au responsable du service et au comité compétent.
6. Seulement après autorisation, conduire un petit pilote de faisabilité supervisé.

## 9. Indicateurs
- Taux de personnes qui choisissent volontairement la VR parmi les options.
- Taux de sessions terminées / interrompues et raisons.
- Confort auto-déclaré avant/après sur échelle simple.
- Facilité d'utilisation et satisfaction.
- Temps de préparation, nettoyage et remise en service.
- Incidents, inconforts et interruptions.
Ne pas conclure à une efficacité clinique avec un petit test de satisfaction.

## 10. Critères d'arrêt
Arrêter immédiatement si le patient le demande, ressent vertige/nausée/douleur oculaire/anxiété, doit communiquer avec le personnel, ou si le soignant juge que le contexte n'est plus adapté. Arrêter le pilote si protocole d'hygiène non respecté ou incident de confidentialité/sécurité.

## 11. Sources
Voir `06_sources_et_bibliographie.md` : PubMed 37804753, 40632238, 39504924 ; Clinical Excellence Commission NSW (2023) ; CDC.
