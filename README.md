# Évaluer un système de support client : routage de tickets et réponses d'un LLM 🎫

Une équipe support veut **router automatiquement les tickets** vers la bonne équipe et **faire rédiger des réponses par un LLM** à partir d'une politique interne. Ce projet montre **quelles mesures utiliser pour prendre cette décision**, et comment un score peut tromper.

## Lab A : un score parfait… qui ne mesure presque rien
- Archive de 400 avis : après normalisation, il ne reste que **131 textes distincts**.
- Avec un découpage aléatoire, **77 avis de test sur 100 sont déjà présents dans l'entraînement** : l'accuracy de 1,0 mesure surtout de la mémorisation.
- **Correction** : découpage par groupes de textes normalisés (`GroupShuffleSplit`), ce qui donne un chevauchement nul.

## Lab B : router 384 tickets vers 4 équipes
- Partitions **indépendantes par scénario** (40 / 12 / 12 scénarios), vérifiées par le code.
- Référence TF-IDF sur les mots + régression logistique : macro F1 de validation de **0,40**.
- Hypothèse testée : des **n-grammes de caractères** généralisent mieux aux reformulations, et le macro F1 de validation monte à **0,66**.
- **Test final** (choix figé sur la validation) : accuracy **0,68**, macro F1 **0,70**.
- Analyse d'erreurs : tous les tickets mal routés **citent un autre domaine pour le nier** (« my password works, but… »). Le modèle ne gère pas le contraste.

## Lab C : une réponse au JSON parfait peut promettre ce qui n'existe pas
- Comparaison de deux prompts (P0 simple, P1 qui vérifie chaque condition de la politique) sur 5 tickets.
- Les 10 réponses respectent le schéma JSON, mais **P0 invente des actions** (*« Your refund has been approved and paid »*) : **2/5 contre 5/5** pour P1 sur le critère « pas d'action inventée ».
- Conclusion : automatiser le routage comme suggestion et l'extraction de faits, mais **faire relire toute réponse qui engage l'entreprise**.

*Les réponses du Lab C sont des réponses simulées fournies par le cours. Le notebook permet de les remplacer par celles d'un vrai modèle.*

## ▶️ Reproduire
```bash
pip install -r requirements.txt
jupyter notebook Session1_Lab_complete.ipynb
```

## 👤 Auteur
**Islahoudine Ahamada** — Master Mathématiques appliquées, Université Côte d'Azur
[LinkedIn](https://www.linkedin.com/in/ahamada-islahoudine-979ab328a/)

*TP du cours AI & Language (M2 Ingénierie Mathématique, Université Côte d'Azur, 2026-2027).*
