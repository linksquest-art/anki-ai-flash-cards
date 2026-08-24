# 🚀 Anki AI Assistant

Transformez votre application Anki en une machine d'apprentissage surpuissante grâce à l'intelligence artificielle (GPT-4o). Cet add-on vous permet de générer des flashcards parfaites à partir de vos cours en un clic, et d'interagir directement avec un assistant IA pour clarifier vos doutes.

## ✨ Fonctionnalités Phares

- **⚡ Génération Dynamique** : L'IA analyse votre modèle de carte (Note Type) et remplit les bons champs intelligemment, même si vous avez un format très personnalisé.
- **✂️ Magie du Texte à Trous (Cloze)** : Choisissez le type de carte *Cloze* et l'IA masquera elle-même les concepts cruciaux avec la bonne syntaxe Anki (`{{c1::...}}`).
- **🧠 Difficulté Ajustable** : Demandez des cartes du niveau *Collège* jusqu'aux *Études Supérieures* pour adapter le vocabulaire et la profondeur à votre niveau réel.
- **💬 Assistant Privé Intégré** : Posez directement vos questions à l'IA ("Ask AI") pour comprendre un concept flou sans quitter Anki.
- **🪶 Ultra-Léger et Rapide** : Moins de 20 Ko ! Ne nécessite aucune dépendance externe lourde. Compatible instantanément sur Windows, Mac et Linux.

## 📥 Comment l'installer ?

1. Téléchargez le fichier officiel **`AnkiAIAssistant.ankiaddon`**.
2. **Double-cliquez** sur ce fichier.
3. Le logiciel Anki s'ouvrira et l'installera automatiquement.
4. Relancez Anki, puis cliquez sur le nouveau bouton **Anki AI** dans la barre de menu en haut pour ouvrir le panneau.

## 🔑 Prérequis

L'extension utilise l'API officielle d'OpenAI pour fonctionner de manière autonome.
1. Créez un compte sur la plateforme développeur d'OpenAI.
2. Générez une clé API.
3. Collez cette clé dans le champ prévu tout en haut du panneau "Anki AI". 

*Note : Vos données restent privées, et le modèle utilisé par défaut (GPT-4o-mini) est extrêmement économique (à peine quelques centimes pour générer des centaines de cartes).*

## 🛠️ Développement & Code Source

- **Dossier `/addon`** : Contient le code source brut Python (`gui.py`, `openai_client.py`...) ainsi que la version packagée prête à l'emploi.
- **Dossier `/website`** : Contient le code source (HTML/CSS/JS) de la page web vitrine (Landing Page) du projet.

---
*Développé par Jules pour révolutionner les révisions de la communauté étudiante.*
