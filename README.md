# Users API - Middleware 

Detta är ett enkelt REST API byggt med **Node.js** och **Express**. 
Syftet med projektet är att demonstrera hur man använder middleware för säkerhet (API-nycklar) och hanterar CRUD-operationer för användare.

## 🚀 Funktioner
- **CRUD:** Skapa, läsa, uppdatera och radera användare.
- **Middleware:** Skyddade endpoints under /api som kräver en giltig API-nyckel.
- **Miljövariabler:** Använder dotenv för att dölja känslig information.

## 🛠 Installation

1. Klona repot:
   bash
   git clone <din-url-här>


2. Installera dependencies:
bash
npm install

3. Skapa en .env-fil i rotmappen och lägg till följande:
env
PORT=3000
API_KEY=din_hemliga_nyckel_här


## 🚦 Starta applikationen

För utveckling (med nodemon):

bash
npm run dev

Servern startar på http://localhost:3000.

## 🔒 API Dokumentation

### Autentisering

Alla anrop till /api/* kräver följande header:

* x-api-key: [Din API-nyckel]

### Endpoints

| Metod | Endpoint | Beskrivning | Kräver Nyckel |
| --- | --- | --- | --- |
| GET | / | Välkomstmeddelande | Nej |
| GET | /api/users | Hämta alla användare | Ja |
| GET | /api/users/:id | Hämta en specifik användare | Ja |
| POST | /api/users | Skapa en ny användare | Ja |
| PUT | /api/users/:id | Uppdatera en användare | Ja |
| DELETE | /api/users/:id | Ta bort en användare | Ja |

## 🧪 Exempelanrop (cURL)

bash
curl -H "x-api-key: din_hemliga_nyckel_här" http://localhost:3000/api/users

### ⚠️ Felhantering
API:et använder standard HTTP-statuskoder:
- `200 OK`: Förfrågan lyckades.
- `201 Created`: Resursen skapades (vid POST).
- `400 Bad Request`: Obligatoriska fält saknas (t.ex. namn/email).
- `401 Unauthorized`: API-nyckel saknas eller är felaktig.
- `404 Not Found`: Resursen hittades inte.

- ### 📝 Exempel på Request Body (POST/PUT)
Skicka med följande JSON för att skapa eller uppdatera en användare:

json
{
  "name": "Tommy",
  "email": "tommy@example.com"
}


### 📦 Dependencies
- [Express](https://expressjs.com/) - Web ramverk för Node.js.
- [dotenv](https://www.npmjs.com/package/dotenv) - För hantering av miljövariabler.
- [nodemon](https://nodemon.io/) - För automatisk omstart under utveckling.


## How to test

### Testa det i Postman

Öppna Postman.

Välj metod (t.ex. GET).

Ange URL: http://localhost:3000/api/users.

Gå till fliken Headers.

Lägg till x-api-key med värdet från din .env.

