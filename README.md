Nous avons commencé par récupérer le projet depuis GitHub en utilisant :
git clone https://github.com/wiem-kb/MyAppReact.git
Ensuite, nous avons accédé au répertoire du projet en utilisant : cd MyAppReact
Nous avons vérifié la structure du projet avec la cmd ls et La structure contient deux dossiers principaux : Client et Server 3. Création du Dockerfile Backend :
ous avons créé un fichier Dockerfile dans le dossier Server contenant le code suivant :
FROM node:lts-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 9000
CMD ["npm", "start"]
Ensuite on a crée l’image avec la cmd : docker build -t mern-server ./Server 4. Création du Dockerfile Frontend
Nous avons créé un deuxième Dockerfile dans le dossier Client contenant
FROM node:lts-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY .
RUN npm run build
RUN npm install -g serve
EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
puis on a contruire l’image avec la cmd : docker build -t mern-client ./Client 5. Création du réseau Docker :
Nous avons créé un réseau personnalisé pour permettre la communication entre les conteneurs : docker network create mern-network réseau mern-network utilise le driver bridge 6. Création du conteneur MongoDB
Nous avons lancé MongoDB avec l'image officielle mongo avec :
docker run -d --name mongodb --network mern-network mongo 7. Configuration de Docker Compose
Nous avons créé le fichier docker-compose.yml à la racine du projet Ce fichier définit trois services mongodb : base de données , server : Backend and client : Frontend 8. Vérification et lancement :
Pour vérifier les conteneurs on a utilise la cmd docker ps -a
Enfin on a lancer docker compose avec docker compose up --build

10. Liens

### Projet GitHub
https://github.com/yomna5282/MyAppReact

### Images Docker Hub

- Backend : https://hub.docker.com/r/yomnaaah/mern-server
- Frontend : https://hub.docker.com/r/yomnaaah/mern-client