⚡ Timer Discord - Développeur Actif
=====================================

Un site web qui affiche un compteur d'heures actives en temps réel, idéal pour afficher ton statut Discord.

## 🌟 Fonctionnalités

- ✅ Timer en temps réel (HH:MM:SS)
- ✅ Design moderne et animé
- ✅ Responsive (mobile, tablette, desktop)
- ✅ API JSON pour intégration
- ✅ Boutons interactifs
- ✅ Statut Discord intégré
- ✅ Déployé sur Vercel

## 🚀 Démarrage rapide

### Développement local

\`\`\`bash
npm install
npm run dev
\`\`\`

Puis ouvre http://localhost:3000

### Déploiement sur Vercel

1. Push le code sur GitHub
2. Va sur https://vercel.com
3. Importe ce repo
4. Déploie ! 🎉

## 📊 API

### Endpoint Timer
\`GET /api/timer\`

**Réponse:**
\`\`\`json
{
  "formatted": "58028:15:42",
  "hours": 58028,
  "minutes": 15,
  "seconds": 42,
  "totalSeconds": 208610502
}
\`\`\`

## 🎨 Personnalisation

Dans \`api/index.js\`, modifie ces variables:

\`\`\`javascript
const START_DATE = new Date('2020-01-01T00:00:00Z').getTime(); // Date de départ
const OFFSET_HOURS = 58028; // Heures supplémentaires
\`\`\`

## 📝 Structure

\`\`\`
.
├── api/
│   └── index.js          # Serveur Node.js + Page HTML
├── package.json
├── vercel.json           # Config Vercel
└── README.md
\`\`\`

## 🛠️ Technologies

- Node.js
- HTML5 + CSS3 + JavaScript
- Vercel (Hosting)

## 👤 Auteur

**vu740** - Développeur Passionné ⚡

---

Made with 💚 by Copilot
