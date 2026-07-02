# Alessio Mortillaro — Portfolio

Portfolio ufficiale di Alessio Mortillaro (musicista, copywriter, lyric curator).
Sito single-page con sezioni: About, Musica, Press, Newsletter (link Substack), Metadata Curation (link Genius), Contatti.

## Tech stack
- **Frontend**: React 19, Tailwind CSS 3, lucide-react, sonner (toast), axios
- **Backend**: FastAPI + Motor (MongoDB async driver)
- **Database**: MongoDB

## Struttura
```
/
├── backend/
│   ├── server.py           # FastAPI app con endpoint /api/contact
│   ├── requirements.txt
│   └── .env.example        # Copia in .env e riempi
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── components/     # Nav, Hero, About, Music, Press, Newsletter, Metadata, Contact, Footer
│   │   ├── constants/testIds.js
│   │   ├── index.css       # Palette pergamena + grana + font
│   │   └── App.css
│   ├── public/
│   │   ├── index.html      # SEO tags, OG, JSON-LD
│   │   ├── sitemap.xml
│   │   ├── robots.txt
│   │   └── assets/         # Foto profilo + cover single
│   ├── package.json
│   ├── tailwind.config.js
│   └── .env.example
└── README.md
```

## Come avviare in locale

### Backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows
pip install -r requirements.txt
cp .env.example .env             # poi modifica .env con la tua MongoDB URL
uvicorn server:app --reload --port 8001
```

### Frontend
```bash
cd frontend
yarn install                     # o: npm install
cp .env.example .env             # poi setta REACT_APP_BACKEND_URL
yarn start                       # apre su http://localhost:3000
```

### Database (MongoDB)
Opzione più semplice: crea un cluster gratuito su [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) e copia la connection string nel `backend/.env`.

## Endpoint API
- `GET  /api/` — health check
- `POST /api/contact` — salva un messaggio dal form contatti (body: `{name, email, subject?, message}`)
- `GET  /api/contact` — lista messaggi salvati (per admin/backend)

## Deploy: opzioni consigliate
- **Emergent** (attuale): tutto integrato, deploy 1-click
- **Vercel** (frontend) + **Render/Railway** (backend) + **MongoDB Atlas** (db)
- **Netlify** (frontend) + **Fly.io** (backend) + **MongoDB Atlas** (db)

## Dominio
`https://alessiomortillaro.com`

## Contatti
- Email: alessio.mortillaro12@gmail.com
- Substack: https://alessiomortillaro.substack.com/
- Genius: https://genius.com/Alm12
