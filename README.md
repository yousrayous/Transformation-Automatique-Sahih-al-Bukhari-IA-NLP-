
# 📖 Transformation automatique de Sahih al-Bukhari par IA & NLP

> **Transformation d'œuvres arabes en ressources structurées et exploitables par Traitement Automatique du Langage (NLP)**

Ce projet transforme le texte brut de **Sahih al-Bukhari** en un **dataset structuré** (JSON). Chaque hadith est découpé en **isnad** (chaîne de narrateurs) et **matn** (contenu), puis enrichi : narrateurs, thème, livre et chapitre.
Une **interface de recherche** permet ensuite de retrouver les hadiths par narrateur, par thème ou par livre. Elle reconnaît automatiquement les différentes façons d'écrire le nom d'un narrateur.

---

## 📊 Chiffres clés

| Hadiths traités | Narrateurs uniques | Thèmes |
|:---:|:---:|:---:|
| **570** | **837** | **8** |

---

## 🎯 Problématique

Comment transformer automatiquement un texte arabe classique, volumineux et non structuré en un dataset propre, organisé et analysable ?

Le texte arabe pose des défis particuliers au NLP :

- **Morphologie complexe** : préfixes, suffixes et racines.
- **Variantes orthographiques** : avec ou sans diacritiques (tashkeel), formes différentes d'un même nom.
- **Segmentation difficile** : il faut séparer l'isnad du matn dans chaque hadith.
- **Peu de ressources annotées** pour les textes classiques et religieux.

## ✅ Objectifs

1. Identifier les défis linguistiques propres aux textes arabes.
2. Prétraiter et nettoyer un livre arabe numérisé.
3. Extraire automatiquement les entités clés : narrateurs, lieux, thèmes.
4. Structurer le texte en un dataset exploitable (JSON, base de données).
5. Développer un prototype de recherche et de visualisation.
6. Adapter les traitements aux textes religieux composés d'un isnad et d'un matn.

---

## ⚙️ Méthodologie

```
1. Collecte ──► 2. Prétraitement ──► 3. Extraction ──► 4. Structuration ──► 5. Prototype ──► 6. Évaluation
```

| Étape | Description |
|---|---|
| **1. Collecte** | Obtenir une version numérique fiable du livre de hadiths. |
| **2. Prétraitement** | Nettoyer et normaliser le texte (diacritiques, variantes d'alif, ponctuation), le découper en tokens et séparer l'isnad du matn. |
| **3. Extraction d'information** | Identifier automatiquement les narrateurs, les lieux et les thèmes. |
| **4. Structuration** | Construire un dataset où chaque hadith a un ID, un livre, un chapitre, un isnad, un matn, des narrateurs et des thèmes. |
| **5. Prototype** | Développer un outil de recherche par thème, par narrateur et par livre. |
| **6. Évaluation** | Mesurer la qualité de l'extraction (par exemple le F1-score) sur un échantillon validé à la main. |

---

## 🗂️ Format du dataset

Exemple d'entrée JSON :

```json
{
  "id": "1_6",
  "livre": "كتاب بدء الوحي",
  "chapitre": "1",
  "isnad": "حَدَّثَنَا عَبْدُ اللَّهِ بْنُ يُوسُفَ، قَالَ أَخْبَرَنَا مَالِكٌ، عَنْ هِشَامِ بْنِ عُرْوَةَ، عَنْ أَبِيهِ، عَنْ عَائِشَةَ أُمِّ الْمُؤْمِنِينَ ...",
  "matn": "...",
  "narrateurs": ["عبد الله بن يوسف", "مالك", "هشام بن عروة", "عروة", "عائشة"],
  "themes": ["الوحي"]
}
```

---

## ✨ Fonctionnalités

- 🔎 **Recherche multicritère** par narrateur, thème et livre.
- 🔗 **Fusion des variantes** : chercher « عائشة أم المؤمنين » renvoie aussi « عائشة », « عائشة بنت أبي بكر », « عَائِشَةَ »… (5 variantes regroupées sous une forme canonique).
- 📈 **Statistiques** : par exemple, **63 hadiths** rapportés par عائشة sur les 570 de la base.
- 💾 **Export JSON** des résultats.

---

## 🚀 Utilisation

```bash
# 1. Cloner le dépôt
git clone https://github.com/yousrayous/Transformation-Automatique-Sahih-al-Bukhari-IA-NLP-.git
cd Transformation-Automatique-Sahih-al-Bukhari-IA-NLP-

# 2. Ouvrir le notebook
jupyter notebook realisation-checkpoint.ipynb
```

Exécutez ensuite les cellules dans l'ordre : chargement du texte, prétraitement, extraction, puis création du dataset.

---

## 📁 Structure du projet

```
├── realisation-checkpoint.ipynb   # notebook principal : prétraitement, extraction, structuration
└── README.md
```

---

## 🧾 Conclusion

Ce projet montre que l'IA et le NLP peuvent structurer automatiquement un livre arabe complexe. Avec Sahih al-Bukhari, on extrait les informations clés : isnad, thèmes et narrateurs. Le travail rend les textes arabes plus accessibles, valorise le patrimoine scientifique, et l'outil peut être réutilisé pour d'autres ouvrages.

### Pistes d'amélioration
- Étendre le traitement à l'ensemble du recueil et à d'autres livres de hadiths.
- Construire le graphe des chaînes de transmission (qui rapporte de qui).
- Ajouter une recherche sémantique fondée sur des embeddings arabes (AraBERT, CAMeLBERT).

---

## 👩‍💻 Auteure

**Yousra Najjat** · Master Data Science & Big Data (DSBD)
Faculté des Sciences Ben M'Sick, Université Hassan II de Casablanca

Encadrement : **Pr. Youssef Sekhara**
