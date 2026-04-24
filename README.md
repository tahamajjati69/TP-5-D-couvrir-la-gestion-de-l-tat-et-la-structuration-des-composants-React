# React – TP5

## 📖 Description
Ce projet est une **application React** intégrant plusieurs concepts avancés :  
- Gestion de formulaires contrôlés et non contrôlés.  
- Utilisation du **Context API** pour partager l’état utilisateur.  
- Exemple de **lifting state up** avec un convertisseur de température.  
- Affichage d’un **profil utilisateur** avec état de connexion.  
- Stylisation moderne avec **CSS responsive**.

---

## 📂 Structure du projet
```
tp-react-debutant/
├── src/
│   ├── App.js
│   ├── App.css
│   ├── UtilisateurContext.js
│   ├── FormulaireControle.js
│   ├── FormulaireNonControle.js
│   ├── TemperatureConvertor.js
│   ├── TemperatureInput.js
│   └── Profil.js
└── public/
└── index.html
```


---

## ⚙️ Fonctionnalités

### 📝 Formulaires
- **Formulaire contrôlé** (`FormulaireControle`) :  
  - Champs liés à l’état via `useState`.  
  - Mise à jour en temps réel des valeurs.  
- **Formulaire non contrôlé** (`FormulaireNonControle`) :  
  - Utilisation de `useRef` pour accéder directement aux valeurs des inputs.  
  - Soumission affichant les données via `alert`.  
- **Bouton toggle** pour basculer entre les deux modes.

### 🌡️ Convertisseur de température
- Composant `TemperatureConvertor` :  
  - Saisie en Celsius via `TemperatureInput`.  
  - Conversion automatique en Fahrenheit.  
  - Affichage conditionnel si aucune valeur n’est saisie.

### 👤 Profil utilisateur
- Contexte `UtilisateurContext` :  
  - Stocke les informations de l’utilisateur (`nom`, `connecte`).  
  - Permet de partager ces données entre composants.  
- Composant `Profil` affichant l’état de connexion et le nom.

### 🎨 Interface
- Conteneur central avec **App.css**.  
- Styles modernes : ombres, arrondis, responsive.  
- Boutons interactifs avec hover.  
- Sections bien séparées avec titres stylisés.

---

## 🖥️ Exemple d’exécution

### Interface



https://github.com/user-attachments/assets/e3abb960-86af-4922-9d25-d035ee4515c7


---

## 💡 Concepts pratiqués
- Formulaires contrôlés et non contrôlés.  
- Utilisation de **useState**, **useRef**, et **useContext**.  
- Lifting state up pour partager des données entre composants.  
- Stylisation responsive avec CSS.  
- Architecture modulaire et claire.  

---

## 🧑‍💻 Auteur
👤 **MAJJATI MOHAMED TAHA**  
⚛️ Développement React  
🎓 Instructor : **Mr. LACHGAR**  
📅 24 Avril 2026
