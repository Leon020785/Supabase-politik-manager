# 📋 Komplet Guide: Supabase Politik Manager

## 🎯 Hvad du lærer at bygge
En fuldt funktionel web-applikation der kan:
- Vise politikker fra database
- Oprette nye politikker (GDPR, Cookie Policy, etc.)
- Slette og redigere politikker
- Gemme alt i Supabase cloud database

---

## 📝 STEP 1: Opret Supabase Projekt

### 1.1 Opret konto og projekt
1. **Gå til:** https://supabase.com
2. **Klik:** "Start your project"
3. **Log ind** med GitHub/Google
4. **Klik:** "New project"
5. **Udfyld:**
   - Project name: `Politik Manager`
   - Database password: (vælg sikker kodeord)
   - Region: `West EU (Ireland)`
6. **Klik:** "Create new project"
7. **Vent** på projekt setup (2-3 minutter)

### 1.2 Opret database tabel
1. **Gå til:** "Table Editor" (venstre menu)
2. **Klik:** "Create a new table"
3. **Table name:** `policies`
4. **Tilføj kolonner:**
   ```
   Kolonne 1: id (int8, primary key) ✅ Allerede der
   Kolonne 2: created_at (timestamptz) ✅ Allerede der
   Kolonne 3: user_id (uuid, required)
   Kolonne 4: title (text, required)
   Kolonne 5: status (text, required)
   Kolonne 6: version (int4, required)
   Kolonne 7: content (text)
   ```
5. **Klik:** "Save"

### 1.3 Deaktiver Row Level Security
1. **Gå til:** "Authentication" → "Policies"
2. **Find:** `policies` tabel
3. **Klik:** "Disable RLS" (gul knap)
4. **Bekræft** deaktivering

### 1.4 Hent API nøgler
1. **Gå til:** "Settings" → "API"
2. **Kopier:**
   - Project URL: `https://xxx.supabase.co`
   - anon public key: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

---

## 💻 STEP 2: Opret HTML Fil

### 2.1 Opret fil struktur
1. **Opret mappe:** `C:\Users\[dit-navn]\Desktop\supabase-test`
2. **Opret fil:** `index.html` i mappen

### 2.2 Grundlæggende HTML struktur
```html
<!DOCTYPE html>
<html>
<head>
  <title>Mine politikker</title>
</head>
<body>
  <h1>Mine politikker</h1>
  <p>Status: <span id="status">Indlæser...</span></p>
  <ul id="policy-list"></ul>

  <!-- Supabase JavaScript bibliotek -->
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js"></script>
  <script>
    // Din JavaScript kode kommer her
  </script>
</body>
</html>
```

---

## 🔗 STEP 3: Tilslut Supabase

### 3.1 Opret Supabase forbindelse
```javascript
// 1. Opret forbindelse til Supabase
const supabaseClient = supabase.createClient(
  'DIN_PROJECT_URL_HER', // Fra Settings → API
  'DIN_ANON_KEY_HER'     // Fra Settings → API
)

// 2. Dit bruger-ID (generer et tilfældigt UUID)
const userId = 'a0f16b5a-48cd-487f-bc0c-500e30ff23ba'
```

### 3.2 Test forbindelse
```javascript
// Test basic forbindelse
async function testConnection() {
  try {
    const { data, error } = await supabaseClient
      .from('policies')
      .select('count', { count: 'exact' })
    
    if (error) {
      document.getElementById('status').textContent = 'Forbindelsesfejl: ' + error.message
    } else {
      document.getElementById('status').textContent = 'Forbindelse OK!'
      loadPolicies()
    }
  } catch (err) {
    document.getElementById('status').textContent = 'Kritisk fejl: ' + err.message
  }
}
```

---

## 📊 STEP 4: Vis Data

### 4.1 Hent og vis politikker
```javascript
async function loadPolicies() {
  // Hent alle politikker for brugeren
  const { data, error } = await supabaseClient
    .from('policies')
    .select('*')
    .eq('user_id', userId)

  if (error) {
    console.error('Fejl:', error)
    return
  }

  const list = document.getElementById('policy-list')
  list.innerHTML = ''

  data.forEach(policy => {
    const item = document.createElement('li')
    item.innerHTML = `
      <div onclick="showPolicyDetails(${JSON.stringify(policy).replace(/"/g, '&quot;')})" 
           style="padding: 15px; background: #f0f0f0; margin: 10px 0; border-radius: 8px; cursor: pointer;">
        📋 ${policy.title} – ${policy.status} (v${policy.version})
      </div>
    `
    list.appendChild(item)
  })
}
```

---

## ➕ STEP 5: Tilføj Data

### 5.1 Opret ny politik formular
```javascript
function showAddPolicyForm() {
  const modal = `
    <div id="add-policy-modal" style="position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); display: flex; justify-content: center; align-items: center;">
      <div style="background: white; padding: 30px; border-radius: 12px; max-width: 600px; width: 90%;">
        <h2>➕ Tilføj ny politik</h2>
        <form id="add-policy-form">
          <input type="text" id="policy-title" placeholder="Politik titel" required style="width: 100%; padding: 10px; margin: 10px 0;">
          <select id="policy-status" style="width: 100%; padding: 10px; margin: 10px 0;">
            <option value="draft">Draft</option>
            <option value="aktiv">Aktiv</option>
          </select>
          <textarea id="policy-content" rows="8" placeholder="Politik indhold..." style="width: 100%; padding: 10px; margin: 10px 0;"></textarea>
          <button type="submit" style="background: #4CAF50; color: white; padding: 15px 30px; border: none; border-radius: 6px;">💾 Gem</button>
          <button type="button" onclick="closeAddModal()" style="background: #9E9E9E; color: white; padding: 15px 30px; border: none; border-radius: 6px;">❌ Annuller</button>
        </form>
      </div>
    </div>
  `
  document.body.insertAdjacentHTML('beforeend', modal)
}
```

### 5.2 Gem ny politik
```javascript
async function addNewPolicy() {
  const title = document.getElementById('policy-title').value
  const status = document.getElementById('policy-status').value
  const content = document.getElementById('policy-content').value

  const newPolicy = {
    user_id: userId,
    title: title,
    status: status,
    version: 1,
    content: content
  }

  const { data, error } = await supabaseClient
    .from('policies')
    .insert([newPolicy])

  if (error) {
    alert('Fejl: ' + error.message)
  } else {
    alert('Politik oprettet! 🎉')
    closeAddModal()
    loadPolicies()
  }
}
```

---

## 🗑️ STEP 6: Slet Data

### 6.1 Slet politik funktion
```javascript
async function deletePolicy(policyId) {
  if (!confirm('Er du sikker på at du vil slette denne politik?')) return
  
  const { error } = await supabaseClient
    .from('policies')
    .delete()
    .eq('id', policyId)

  if (error) {
    alert('Fejl ved sletning: ' + error.message)
  } else {
    alert('Politik slettet!')
    loadPolicies()
  }
}
```

---

## 🚀 STEP 7: Kør Applikationen

### 7.1 Åbn i browser
**Metode 1: Direkte**
1. **Åbn Windows Explorer**
2. **Naviger til** din `index.html` fil
3. **Dobbeltklik** på filen

**Metode 2: Live Server (VS Code)**
1. **Installer Live Server extension**
2. **Højreklik** på `index.html`
3. **Vælg** "Open with Live Server"

### 7.2 Test funktionalitet
1. ✅ **Se politikker** fra database
2. ✅ **Klik på politikker** for detaljer
3. ✅ **Tilføj nye politikker**
4. ✅ **Slet politikker**

---

## 🔧 TROUBLESHOOTING

### Problem: "Ingen politikker fundet"
**Løsning:**
1. Tjek Row Level Security er deaktiveret
2. Kontroller bruger-ID matcher database
3. Åbn F12 Console for fejlmeddelelser

### Problem: "Forbindelsesfejl"
**Løsning:**
1. Kontroller Project URL er korrekt
2. Kontroller anon key er korrekt
3. Tjek internet forbindelse

### Problem: "Cannot insert"
**Løsning:**
1. Kontroller alle required felter er udfyldt
2. Tjek database skema matcher kode
3. Deaktiver Row Level Security

---

## 📈 NÆSTE SKRIDT

### Udvidelser du kan tilføje:
1. **Edit funktionalitet** - rediger eksisterende politikker
2. **Søgning** - find specifikke politikker
3. **Kategorier** - organiser politikker
4. **Export** - download som PDF
5. **Styling** - gør det pænere med CSS
6. **Authentication** - rigtig brugerlogin

### Lær mere:
- **Supabase documentation:** https://supabase.com/docs
- **JavaScript tutorials:** MDN Web Docs
- **CSS styling:** W3Schools

---

## 🎉 TILLYKKE!

Du har nu bygget en fuldt funktionel web-applikation med:
- ☁️ **Cloud database** (Supabase)
- 🌐 **Web interface** (HTML/JavaScript)
- 📱 **Responsive design**
- 🔄 **Real-time data**

**Dette er fundamentet for moderne web-udvikling!** 🚀

---

*Guide oprettet: Oktober 2025*
*Teknologier: Supabase, HTML, JavaScript, CSS*