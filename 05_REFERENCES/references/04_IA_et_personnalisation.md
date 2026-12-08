# Dossier technique 04 — IA, personnalisation et station VR-box

## 1. Rôle raisonnable de l'IA
Dans PACTE, l'IA ne doit pas diagnostiquer ni décider d'un soin. Elle peut faciliter la découverte de contenus de confort en fonction de préférences explicitement choisies par l'utilisateur.

Exemple : le patient sélectionne « je veux me détendre », « je veux penser à autre chose » ou « je veux une activité calme ». Le système propose trois contenus de la bibliothèque validée. Le patient choisit, refuse ou arrête.

## 2. Comparaison des approches
| Approche | Fonction | Avantage | Limite |
|---|---|---|---|
| Menu fixe | Le patient choisit directement | Très fiable, facile à expliquer | Personnalisation limitée |
| Règles simples | Associe préférence à catégories | Pas besoin d'entraînement IA | Règles à concevoir |
| Recommandation IA | Classe les contenus selon préférences | Peut améliorer la découverte | Complexité, biais, données et maintenance |
| IA générative | Produit textes / voix / scénarios | Variété potentielle | Erreurs, contenu inadapté, modération |

**Choix recommandé :** menu fixe + règles simples pour le MVP. Ajouter une IA seulement si les tests démontrent un besoin réel.

## 3. Architecture de la VR-box
- Écran d'accueil avec gros boutons.
- Bibliothèque locale de contenus autorisés.
- Profils temporaires non identifiants (pas de compte patient).
- Sélection manuelle de l'âge ou du niveau de lecture seulement si nécessaire.
- Moteur de règles : préférences → contenus compatibles.
- Module de lecture VR / tablette / audio.
- Tableau de bord technique local : nombre de sessions, contenus choisis, incidents anonymisés.
- Mode hors ligne.
- Bouton arrêt / retour à l'accueil.

## 4. Exemple de logique de recommandation
- « Calme » → paysages fixes, musique douce, audio de respiration.
- « Distraction » → mini-jeux simples, exploration sous-marine.
- « Créativité » → dessin, coloriage, narration.
- « Lien » → écouter un message d'un proche, si le fichier a été fourni avec consentement.
- « Sans écran » → audio seul ou aucune activité.

La recommandation ne doit jamais être basée sur le diagnostic, le pronostic, les médicaments ou les constantes vitales.

## 5. Données et confidentialité
Par défaut, ne stocker aucune donnée personnelle. Les préférences peuvent rester en mémoire volatile pendant la session. Pour l'évaluation, utiliser des données agrégées : nombre de sessions, type de contenu, interruptions, note de confort anonyme. Toute collecte de données personnelles ou de santé exige une analyse juridique et éthique et des autorisations appropriées dans le contexte tunisien et dans l'établissement partenaire.

Ne pas envoyer de données patient à une API d'IA externe. Ne pas activer micro/caméra en arrière-plan. Ne pas faire de reconnaissance faciale, détection d'émotions ou analyse de voix.

## 6. Composants logiciels possibles
- Interface : application web locale ou application tablette.
- Bibliothèque : fichiers vidéo/audio hébergés localement.
- Règles : table de correspondance lisible et testable.
- VR : lecteur compatible avec le casque choisi.
- Administration : écran protégé pour importer/supprimer des contenus et vérifier le statut de nettoyage.
- Journal : événements techniques non identifiants uniquement.

## 7. Risques
- Contenu généré inadapté à l'âge ou au contexte.
- Biais de recommandation.
- Dépendance réseau ou fournisseur.
- Fuite de données sensibles.
- Difficulté de maintenance et mise à jour.
- Illusion de personnalisation médicale.
Mesures : bibliothèque prévalidée, mode hors ligne, pas de données sensibles, contrôle humain, journal minimal, tests d'accessibilité et option de choix manuel.

## 8. MVP recommandé
Ne pas coder un modèle d'IA au début. Construire une interface prototype avec 4 intentions, 3 contenus chacune, mode sans écran et bouton d'arrêt. Évaluer si les patients comprennent et apprécient le choix. Si la valeur de l'IA n'est pas démontrée, ne pas l'ajouter.
