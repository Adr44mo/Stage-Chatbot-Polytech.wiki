# 📦 Guide d'Installation

## Prérequis

- Python 3.12+
- Node.js 18+
- Git

## Installation Rapide

```bash
# Cloner le projet
git clone https://github.com/Adr44mo/Stage-Chatbot-Polytech.git
cd Stage-Chatbot-Polytech

# Configuration
cp .env.example .env
# Éditer .env avec vos valeurs

# Installation
pip install -r Fastapi/backend/requirements.txt
cd Fastapi/frontend && npm install

# Démarrage
chmod +x start.sh
./start.sh