# Foglalási Rendszer API Referencia

## Áttekintés


**Alap URL:** `127.0.0.1/reservationKisuj/public/api`


## Publikus endpoint-ok

### Kapcsolat tesztelése

Egyszerű health check endpoint, amely az API működőképességét és elérhetőségét validálja.

**Endpoint:** `GET /hello`

#### Headers
Külön header megadása nem szükséges.

#### Request Body
Üres kérés törzs.

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** Köszöntő szöveg a válasz törzsében

---

### Új felhasználó létrehozása

Új felhasználói fiók létrehozása a platformon keresztül.

**Endpoint:** `POST /register`

#### Headers
```
Accept: application/json
Content-Type: application/json
```

#### Request Body
```json
{
  "name": "Pelda Janos",
  "email": "peldajanos@example.com",
  "password": "Super_Secure_Password2025",
  "password_confirmation": "Super_Secure_Password2025"
}
```

**Paraméter specifikáció:**
- `name` (szöveg, szükséges): Regisztráló személy teljes neve
- `email` (szöveg, szükséges): Unikális e-mail azonosító
- `password` (szöveg, szükséges): Titkos jelszó (minimum 8 karakteres ajánlás)
- `password_confirmation` (szöveg, szükséges): Jelszó konfirmáció (azonosnak kell lennie)

#### Válasz
- **HTTP státusz:** `201 Created` vagy `200 OK`
- **Tartalom:** Újonnan regisztrált felhasználó információi és hozzáférési token

---

### Authentikáció

Már meglévő felhasználói profillal történő beléptetés végrehajtása.

**Endpoint:** `POST /login`

#### Headers
```
Accept: application/json
Content-Type: application/json
```

#### Request Body
```json
{
  "email": "peldajanos@example.com",
  "password": "Super_Secure_Password2025"
}
```

**Paraméter specifikáció:**
- `email` (szöveg, szükséges): Regisztrált e-mail cím
- `password` (szöveg, szükséges): Hozzáférési jelszó

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** 
```json
{
  "token": "2|GQKKHAdOHkS1x7OOHULgdUQEzWbupd8pSsBCT5im5fdc7412",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "John.Doe@example.com"
  }
}
```

**Megjegyzés:** A kapott `token` értéket kötelező használni a hitelesítést igénylő műveleteknél.

---

## Védett endpoint-ok

Az alább felsorolt műveletek Bearer token alapú hitelesítést igényelnek. A token-t az `Authorization` fejléc részeként kell továbbítani.

**Authorization fejléc formátum:**
```
Authorization: Bearer 2|dvoJA10sB2ABXjmaqF4YHAKXkpVgXJLlJaPdOWhUce01a0e3
```

---

### Session megszüntetése

Az aktív felhasználói session lezárása és a hozzáférési token érvénytelenítése.

**Endpoint:** `POST /logout`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
```json
{
  "email": "peldajanos@example.com",
  "password": "Super_Secure_Password2025"
}
```

**Fontos:** A kérés törzse opcionális, a Bearer token önmagában elegendő a művelet végrehajtásához.

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** Megerősítő üzenet a sikeres kijelentkezésről

---

### Foglalások listázása

A rendszerben tárolt valamennyi asztalfoglalás lekérdezése.

**Endpoint:** `GET /reservations`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
Üres kérés törzs.

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** 
```json
[
  {
    "id": 1,
    "reservation_time": "2025-10-02T18:43:30",
    "guests": 4,
    "note": "Lorem ipsum dolor sit amet",
    "user_id": 1,
    "created_at": "2025-11-20T10:30:00",
    "updated_at": "2025-11-20T10:30:00"
  },
  {
    "id": 2,
    "reservation_time": "2025-10-03T19:00:00",
    "guests": 2,
    "note": "Ablak melletti asztal kérése",
    "user_id": 1,
    "created_at": "2025-11-21T14:20:00",
    "updated_at": "2025-11-21T14:20:00"
  }
]
```

---

### Egyedi foglalás megtekintése

Specifikus foglalás részletes információinak lekérdezése azonosító alapján.

**Endpoint:** `GET /reservations/{id}`

**Példa:** `GET /reservations/2`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
Üres kérés törzs.

#### Válasz
- **HTTP státusz:** `200 OK` vagy `201 Created`
- **Tartalom:** 
```json
{
  "id": 2,
  "reservation_time": "2025-10-03T19:00:00",
  "guests": 2,
  "note": "Ablak melletti asztal kérése",
  "user_id": 1,
  "created_at": "2025-11-21T14:20:00",
  "updated_at": "2025-11-21T14:20:00"
}
```

---

### Foglalás rögzítése

Új asztalfoglalás felvitele az adatbázisba.

**Endpoint:** `POST /reservations`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
```json
{
  "reservation_time": "2025-10-02 18:43:30",
  "guests": "4",
  "note": "Lorem Ipsum dolor sit amet"
}
```

**Paraméter specifikáció:**
- `reservation_time` (szöveg/dátum-idő, szükséges): Foglalás időpontjának meghatározása (formátum: `YYYY-MM-DD HH:MM:SS`)
- `guests` (szöveg/szám, szükséges): Vendégek létszáma
- `note` (szöveg, opcionális): Kiegészítő megjegyzés vagy kérés

#### Válasz
- **HTTP státusz:** `200 OK`, `201 Created`, vagy `204 No Content`
- **Tartalom:** 
```json
{
  "id": 11,
  "reservation_time": "2025-10-02T18:43:30",
  "guests": 4,
  "note": "Lorem ipsum dolor sit amet",
  "user_id": 1,
  "created_at": "2025-11-26T10:30:00",
  "updated_at": "2025-11-26T10:30:00"
}
```

---

### Foglalás módosítása (PUT)

Létező foglalás teljes körű cseréje új adatokkal (PUT művelet).

**Endpoint:** `PUT /reservations/{id}`

**Példa:** `PUT /reservations/11`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
```json
{
  "reservation_time": "2025-10-02 18:43:30",
  "guests": "4",
  "note": "Lorem ipsum dolor sit amet"
}
```

**Paraméter specifikáció:**
- `reservation_time` (szöveg/dátum-idő, szükséges): Módosított időpont
- `guests` (szöveg/szám, szükséges): Frissített vendégszám
- `note` (szöveg, szükséges): Új megjegyzés

**Lényeges:** PUT igénybevételénél az összes mezőt kötelező specifikálni, mivel a teljes entitást felülírja.

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** 
```json
{
  "id": 11,
  "reservation_time": "2025-10-02T18:43:30",
  "guests": 4,
  "note": "Lorem ipsum dolor sit amit",
  "user_id": 1,
  "created_at": "2025-11-26T10:30:00",
  "updated_at": "2025-11-26T12:45:00"
}
```

---

### Foglalás módosítása (PATCH)

Meglévő foglalás egyes attribútumainak parciális módosítása (PATCH művelet).

**Endpoint:** `PATCH /reservations/{id}`

**Példa:** `PATCH /reservations/11`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
```json
{
  "note": "Something smart."
}
```

**Lényeges:** PATCH alkalmazásakor kizárólag a változtatni kívánt mezőket szükséges megadni. A nem említett attribútumok megőrzik eredeti értéküket.

**Módosítható attribútumok:**
- `reservation_time` (szöveg/dátum-idő, opcionális)
- `guests` (szöveg/szám, opcionális)
- `note` (szöveg, opcionális)

#### Válasz
- **HTTP státusz:** `200 OK`
- **Tartalom:** 
```json
{
  "id": 11,
  "reservation_time": "2025-10-02T18:43:30",
  "guests": 4,
  "note": "Lorem ipsum dolor sit amet",
  "user_id": 1,
  "created_at": "2025-11-26T10:30:00",
  "updated_at": "2025-11-26T13:20:00"
}
```

---

### Foglalás eltávolítása

Asztalfoglalás végleges törlése az adatbázisból.

**Endpoint:** `DELETE /reservations/{id}`

**Példa:** `DELETE /reservations/11`

#### Headers
```
Accept: application/json
Content-Type: application/json
Authorization: Bearer {your_token}
```

#### Request Body
Üres kérés törzs.

#### Válasz
- **HTTP státusz:** `200 OK` vagy `204 No Content`
- **Tartalom:** 
```json
{
  "message": "Reservation deleted successfully"
}
```

---

## Hibaválaszok

Az interfész szabványos HTTP státuszkódokkal jelzi a fellépő problémákat:

- **400 Bad Request:** Helytelen kérési formátum (például kötelező mező hiánya)
- **401 Unauthorized:** Token hiányzik vagy érvénytelen
- **403 Forbidden:** Hozzáférés megtagadva a kért erőforráshoz
- **404 Not Found:** A célzott elem nem létezik az adatbázisban
- **422 Unprocessable Entity:** Az adatok validálása sikertelen
- **500 Internal Server Error:** Belső szerver probléma

### Hibaüzenet példa:
```json
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email field is required."
    ],
    "password": [
      "The password must be at least 8 characters."
    ]
  }
}
```

---

## Gyakorlati példák

### 1. Komplett folyamat: Fiók létrehozás és foglalás rögzítése

```bash
# 1. Új felhasználó regisztrálása
curl -X POST {{base_url}}/register \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Teszt Felhasználó",
    "email": "teszt@example.com",
    "password": "JelszoTest123",
    "password_confirmation": "JelszoTest123"
  }'

# 2. Hitelesítés és token megszerzése
curl -X POST {{base_url}}/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "teszt@example.com",
    "password": "JelszoTest123"
  }'

# Szerver válasza: { "token": "YOUR_TOKEN_HERE", ... }

# 3. Foglalás létrehozása a megszerzett token segítségével
curl -X POST {{base_url}}/reservations \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "reservation_time": "2025-12-01 19:00:00",
    "guests": "6",
    "note": "Születésnapi vacsora"
  }'
```

### 2. Foglalás adatainak módosítása

```bash
# Parciális módosítás PATCH művelettel
curl -X PATCH {{base_url}}/reservations/1 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "guests": "8"
  }'
```

---

## Technikai megjegyzések

1. **Token biztonság:** A login művelet során kapott hozzáférési token-t biztonságos helyen kell tárolni. Minden védett endpoint híváshoz az `Authorization` fejlécben továbbítandó.

2. **Időpont formázás:** A `reservation_time` attribútumnál szigorúan a `YYYY-MM-DD HH:MM:SS` formátumot alkalmazzuk.

3. **PUT és PATCH közötti különbség:** 
   - **PUT:** Teljes entitás helyettesítése, valamennyi attribútum megadása kötelező
   - **PATCH:** Szelektív módosítás, csak a változtatandó mezőket kell elküldeni

4. **Vendégszám típusa:** Habár a kérési példákban string formátumban szerepel, célszerű egész szám (integer) típusként továbbítani.

