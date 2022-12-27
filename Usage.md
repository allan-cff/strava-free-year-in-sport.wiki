## Installation
* Install [Node JS](https://nodejs.org/)
* Create [your own Strava APP](https://www.strava.com/settings/api) & make sure to [read strava api terms & conditions](https://www.strava.com/legal/api)
* rename hidden.env to .env and replace YOUR_CLIENT_ID and YOUR_CLIENT_SECRET by your own Strava APP values
* Download project dependances by running `npm i` in your terminal

## Running
* Run with `npm start` in your terminal
* Open `localhost:8080` on your web browser

## Operation
The main part of this project is the website in the public directory.

The index.js file in root directory is runned by Node JS and provides the API for user authentication using Express JS

Users data including activities, year totals and any images are not saved on the server. The only data cached by the server is user ID and associated refresh_token

Users data including activities, profile and year totals are saved in user browser localStorage. User token is saved in browser sessionStorage.