# 🎛️ Mise à jour de l’IHM **GIRA Config**

Cette page explique simplement comment mettre à jour :

- **l'application GIRA Config (IHM)**

L'application GIRA Config possède :  
✔ Détection automatique de nouvelle version  
✔ Vérification manuelle possible  
✔ Téléchargement automatique  
✔ Possibilité de retarder la mise à jour  
✔ Indication dans les menus lorsqu'une mise à jour est disponible  

---

# 🧠 Détection automatique des mises à jour

## 💻 Mise à jour de l'IHM (l'application)

L'application réalise également sa propre vérification de version en ligne via un fichier `latest_app.json`.

Si une version plus récente est trouvée :  
- un popup propose de télécharger la mise à jour,  
- et l’entrée du menu devient rouge.

L'utilisateur peut choisir :  
- Installer maintenant  
- Ignorer cette version  
- Réessayer plus tard

---

# 🔁 Processus détaillé de mise à jour

## 1️⃣ Mise à jour de l’IHM (application)

### Étapes :

1. Vérification de la dernière version en ligne  
2. Téléchargement de l’installeur (Windows ou macOS)  
3. Vérification de l’intégrité (SHA256)  
4. Lancement automatique de l’installeur  
5. Fermeture de l’IHM pour permettre la mise à jour

Sur Windows, l’installation se fait généralement en mode silencieux.

---

# ⏳ Retarder une mise à jour

Lorsqu’une nouvelle version est disponible, l'IHM propose :

- **Mettre à jour**
- **Ignorer cette version (ne plus afficher)**

Ignorer la version :

- désactive le popup automatique,  
- **mais laisse l’icône du menu en rouge** tant qu’une version plus récente existe.

L’utilisateur peut toujours effectuer la mise à jour ultérieurement via le menu.

---

# 📂 Menus disponibles

## 💻 Menu « Mise à jour de l'IHM »

Permet de :

- Vérifier la dernière version du logiciel GIRA Config  
- Télécharger et installer la dernière version  
- Marquer une version comme « ignorée »  
- Voir la version actuellement utilisée

Quand une mise à jour existe → **l’icône devient rouge**
