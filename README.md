# Meteo App

Application web **React** qui affiche la météo actuelle d'une ville à partir de l'API **OpenWeatherMap**.

## Fonctionnalités
- Recherche d'une ville
- Température en degrés Celsius et description des conditions du moment
- Message d'erreur clair si la ville est introuvable

## Technologies
React (hooks) · Axios · OpenWeatherMap API · CSS

## Lancer le projet
Les fichiers de ce dépôt sont le dossier `src` d'une application Create React App.
```bash
npx create-react-app meteo-app
# remplacer le contenu de meteo-app/src par les fichiers de ce dépôt
cd meteo-app && npm install axios
cp src/.env.example .env   # puis renseigner votre clé OpenWeatherMap
npm start
```
La clé d'API est lue depuis la variable `REACT_APP_OPENWEATHER_KEY`, jamais écrite dans le code.
