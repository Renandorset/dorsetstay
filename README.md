# DorsetStay

A web app for finding and booking places to stay. Guests browse and book listings, hosts publish and manage them, and a chatbot answers questions. Built as a college project.

## What it does

- **Guests** sign up, browse listings, open the details of a property and book it.
- **Hosts** create listings, pick the location on a map and review booking requests.
- **Payments** use Stripe payment intents in test mode.
- **Chatbot** sends questions to the Gemini API.

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python, Django, Django REST Framework, SQLite |
| Frontend | React, Vite, Redux Toolkit, React Router, Leaflet |
| Services | Stripe, Gemini API |

## Project structure

```
Backend/
  app1/        models, serializers and API views
  backend1/    Django settings and URLs
FrontEnd/
  src/Pages/         listing, booking and profile pages
  src/Components/    sign-up, login, map and chatbot
  src/components1/   Stripe payment pages
```

## Run it locally

You need Python 3.10 or newer and Node.js.

**Backend**

```bash
cd Backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

To test payments, set `STRIPE_SECRET_KEY` to your own Stripe test key before starting the server.

**Frontend**, in a second terminal

```bash
cd FrontEnd
npm install
cp .env.example .env            # add your own Stripe and Gemini keys
npm run dev
```

Open http://localhost:5173. The app expects the backend at http://127.0.0.1:8000.

## Limits

This is a learning project and is not ready for production. Accounts use a simple custom login without password hashing, so use made-up details when you try it.
