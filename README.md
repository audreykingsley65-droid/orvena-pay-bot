# OrvenaPayBot 🤖💳

Bot Telegram de paiement Mobile Money multi-pays via MoneyFusion.

## 🚀 Installation rapide

### 1. Cloner et installer
```bash
git clone <votre-repo>
cd orvena-pay-bot
npm install
```

### 2. Configurer l'environnement
```bash
cp .env.example .env
nano .env  # Remplir les valeurs
```

Variables à configurer :
| Variable | Description |
|---|---|
| `BOT_TOKEN` | Nouveau token @BotFather (régénérez-le !) |
| `ADMIN_CHAT_ID` | Votre Chat ID (obtenez-le via @userinfobot) |
| `MONEYFUSION_API_URL` | Votre URL API MoneyFusion |
| `BASE_URL` | URL publique de votre serveur |

### 3. Enregistrer l'IP du serveur
⚠️ **Obligatoire MoneyFusion** : Allez sur votre dashboard MoneyFusion et enregistrez l'adresse IP de votre serveur.

### 4. Lancer
```bash
# Production
npm start

# Développement (avec rechargement auto)
npm run dev
```

## 📡 Test local avec ngrok

Pour tester les webhooks en local :
```bash
# Installer ngrok
npm install -g ngrok

# Dans un terminal
npm start

# Dans un autre terminal  
ngrok http 3000

# Copiez l'URL https://xxx.ngrok.io dans votre .env comme BASE_URL
```

## 🔄 Flux de paiement

```
Client /depot → Admin voit la demande
→ Admin clique ✅ → API MoneyFusion appelée
→ Client reçoit push sur téléphone
→ Client approuve → Webhook MoneyFusion reçu
→ Bot confirme à l'admin ET au client
```

## 📂 Structure
```
orvena-pay-bot/
├── src/
│   ├── index.js         # Point d'entrée
│   ├── bot.js           # Logique bot Telegram
│   ├── server.js        # Serveur Express + Webhooks
│   ├── paymentService.js # Intégration MoneyFusion
│   └── database.js      # Base de données SQLite
├── data/
│   └── transactions.db  # Créé automatiquement
├── .env.example
└── package.json
```

## 🌍 Pays supportés
Cameroun 🇨🇲 | Sénégal 🇸🇳 | Côte d'Ivoire 🇨🇮 | Bénin 🇧🇯 | Togo 🇹🇬 | Ghana 🇬🇭 | Mali 🇲🇱 | RDC 🇨🇩

## ☁️ Déploiement recommandé
- **Railway.app** (gratuit, HTTPS automatique) — Recommandé
- **Render.com** (gratuit avec limitations)
- **VPS OVH/DigitalOcean** (plus de contrôle)
