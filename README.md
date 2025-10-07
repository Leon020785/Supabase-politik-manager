# Supabase Politik Manager

En simpel web-applikation til at administrere politikker (GDPR, Cookie Policy, etc.) med Supabase som backend.

## 🚀 Features
- ✅ Vis politikker fra Supabase database
- ✅ Opret nye politikker med fuldt indhold
- ✅ Slet politikker
- ✅ Responsive design
- ✅ Real-time data sync

## 🛠️ Teknologier
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Supabase
- **Database:** PostgreSQL (via Supabase)

## 📋 Setup Guide

### 1. Supabase Setup
1. Opret konto på [supabase.com](https://supabase.com)
2. Opret nyt projekt
3. Opret `policies` tabel med kolonner:
   - `id` (int8, primary key)
   - `created_at` (timestamptz)
   - `user_id` (uuid, required)
   - `title` (text, required)
   - `status` (text, required)
   - `version` (int4, required)
   - `content` (text)
4. Deaktiver Row Level Security på `policies` tabel
5. Kopier Project URL og anon key

### 2. Lokal Setup
1. Klon dette repository
2. Kopier `.env.example` til `.env`
3. Udfyld `.env` med dine Supabase credentials
4. Åbn `index.html` i browser eller brug Live Server

### 3. Kør Applikationen
- **Live Server:** Højreklik på `index.html` → "Open with Live Server"
- **Browser:** Dobbeltklik på `index.html`

## 📸 Screenshots
![Politik Manager](screenshot.png)

## 🔧 Configuration
Rediger følgende variabler i `index.html`:
```javascript
const supabaseClient = supabase.createClient(
  'DIN_SUPABASE_URL',
  'DIN_ANON_KEY'
)
const userId = 'DIT_USER_ID'
```

## 🎯 Brug
1. **Se politikker:** Alle politikker vises på forsiden
2. **Klik for detaljer:** Klik på en politik for at se fuldt indhold
3. **Tilføj ny:** Klik "➕ Tilføj ny politik" knappen
4. **Slet:** Klik på politik → "🗑️ Slet" knap

## 📄 Eksempel Politikker
- GDPR Privatlivspolitik
- Cookie Policy
- Handelsbetingelser
- Returpolitik

## 🚀 Deployment
Kan deployes på:
- GitHub Pages
- Netlify
- Vercel
- Surge.sh

## 📝 Licens
MIT License

## 👨‍💻 Forfatter
Lavet med ❤️ og Supabase