
# Haushaltsroboter — Backend API (FR/EN/DE)

Backend minimal pour l'**enregistrement client** de votre application Android, avec **réponses localisées** en **français**, **anglais** et **allemand** via l'en-tête `Accept-Language`.

## Endpoints
- `GET /api/health` → ping du service (message localisé)
- `GET /api/customers` → liste des inscriptions (stockées en JSON local)
- `POST /api/customers` → créer une inscription

### Exemple de corps JSON (POST /api/customers)
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "+33 6 12 34 56 78",
  "address": "10 rue des Fleurs, Paris",
  "languagePreference": "Français",
  "consent": true
}
```

### Localisation
Envoyez l'en-tête `Accept-Language` (par ex. `fr`, `en`, `de`). Le serveur renvoie les **messages** et **erreurs** dans cette langue.

---

## FR — Installation & démarrage
```bash
npm install
cp .env.example .env
npm start
```
Par défaut, le backend écoute sur `http://localhost:3000`.

**Données**: stockées dans `data/customers.json` (créé automatiquement).

### Appel depuis Android (Retrofit — Kotlin)
```kotlin
data class Customer(
    val name: String,
    val email: String,
    val phone: String,
    val address: String,
    val languagePreference: String,
    val consent: Boolean
)

interface Api {
    @POST("api/customers")
    fun register(@Body customer: Customer): Call<ResponseBody>
}

val client = OkHttpClient.Builder()
    .addInterceptor { chain ->
        val req = chain.request().newBuilder()
            .header("Accept-Language", Locale.getDefault().language)
            .build()
        chain.proceed(req)
    }
    .build()
```

---

## EN — Installation & run
```bash
npm install
cp .env.example .env
npm start
```
Default port: `http://localhost:3000`. Data are stored in `data/customers.json`.

### From Android (Retrofit)
See Kotlin example above; send `Accept-Language` header (`en`, `fr`, `de`).

---

## DE — Installation & Start
```bash
npm install
cp .env.example .env
npm start
```
Standard-Port: `http://localhost:3000`. Daten werden in `data/customers.json` gespeichert.

### Aus Android (Retrofit)
Senden Sie den Header `Accept-Language` (`de`, `fr`, `en`).

---

## Docker (optional)
```Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json .
RUN npm install --only=production
COPY . .
ENV PORT=3000
EXPOSE 3000
CMD ["npm", "start"]
```

## Sécurité / Hinweise
- Ce backend est **minimal** (sans base de données ni auth). Pour la production, ajoutez:
  - Base SQL/NoSQL, validation stricte, journaux, auth (JWT/OAuth), HTTPS.
  - Politique CORS plus restrictive (domaines autorisés).
