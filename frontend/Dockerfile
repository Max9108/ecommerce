# frontend/Dockerfile
FROM node:18-alpine as builder

WORKDIR /app

# Copier les fichiers de dépendances
COPY package*.json ./
RUN npm install

# Copier le code source
COPY . .

# Builder l'application
RUN npm run build

# Stage de production
FROM node:18-alpine as production

WORKDIR /app

# Copier package.json pour les dépendances de production
COPY package*.json ./
RUN npm install --only=production

# Copier les fichiers built depuis le stage builder
COPY --from=builder /app/dist ./dist
COPY server.cjs ./

# Exposer le port
EXPOSE 8080

# Variables d'environnement par défaut
ENV VITE_AUTH_SERVICE_URL=http://auth-service:3001
ENV VITE_PRODUCT_SERVICE_URL=http://product-service:3000  
ENV VITE_ORDER_SERVICE_URL=http://order-service:3002
ENV PORT=8080

# Démarrer le serveur
CMD ["node", "server.cjs"]
