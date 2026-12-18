# 🌍 Agateka

**Pour les réfugiés en Ouganda. Trouvez une opportunité et postulez via son lien.**

Projet créé initialement sur Glide, puis migré vers une solution gratuite avec GitHub + FlutterFlow.

---

## 🔗 Lien Glide (Preuve du travail initial)

**Dashboard Glide du projet :**
https://os.glideapps.dev/o/c2b10c35-1366-49f3-9ce7-c795c4706a52/dashboard

> Ce lien est privé. Seules les personnes ayant accès au projet Glide peuvent l'ouvrir.

---

## 🎯 Objectif

Permettre aux réfugiés en Ouganda de :
- Trouver une opportunité (emploi, bourse, stage)
- Voir l'organisation et l'échéance
- Postuler via le lien officiel

---

## 📊 Structure sur Glide

- **Nom du projet :** Agateka Test / Agateka
- **Nombre d'apps :** 2 - Agateka et Agateka · Deadlines
- **Base de données :** Table `opportunities`
- **Nombre d'opportunités :** 8

### Exemples d'opportunités
- Agent de terrain - Medical Teams International - J-6
- Bourse de formation - Windle Trust Uganda - J-10
- Bourse de master - Makerere University - J-13
- Assistant administratif - Danish Refugee Council - J-18
- Stage en logistique - Norwegian Refugee Council - J-21

### Fonctionnalités
- Recherche par mot-clé
- Section "Échéances proches"
- Cartes d'opportunités
- Bouton "Postuler" vers le lien externe

---

## 🎨 Étape 1 - Design

Quand on tape "Design" dans la recherche, l'app affiche "Aucune opportunité trouvée".
Ce n'est pas une erreur. La recherche filtre les opportunités, aucune ne contient le mot "Design".

---

## ⚙️ Étape 2 - Workflows - ✅ RÉUSSI

**Workflow créé :** Notification de nouvelle opportunité
- Déclencheur : Quand une ligne change dans la base
- Table : `opportunities`
- Condition : Une nouvelle opportunité ajoutée
- Action : Me prévenir dans GlideOS

**Résultat :** Workflow actif.

**Problème :** Le plan gratuit Glide n'autorise qu'un seul workflow actif.
Il y avait déjà un workflow "Rappel hebdo du lundi".

**Solution :** Désactiver le rappel hebdo pour garder le workflow "Nouvelle opportunité".

---

## 🚀 Étape 3 - Publication - ❌ BLOQUÉE PAR GLIDE

Étapes : Publier > Publier une seule app > Choisir Agateka

Résultat : Glide a indiqué que le lien d'aperçu sert seulement à construire, pas à partager.
L'app est restée en aperçu, non publiée. Pour publier, il faut un plan payant.

---

## 💡 Décision Finale

**Option B : Solution 100% gratuite**
- GitHub : Pour héberger le site et le document
- FlutterFlow : Pour reconstruire la vraie app
- Netlify / GitHub Pages : Pour publier le site public

---

## 📁 Prochaines Étapes

- [ ] Récupérer les liens officiels des 8 opportunités
- [ ] Finaliser le site web gratuit Agateka (HTML)
- [ ] Publier le site sur GitHub Pages / Netlify
- [ ] Reconstruire l'app dans FlutterFlow
- [ ] Partager le lien public sur WhatsApp / Facebook

**Projet Agateka - Ouganda - Décembre 2026**
