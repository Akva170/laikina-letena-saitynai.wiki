# 4. API specifikacija ir naudojimo pavyzdžiai

## 4.1. Specifikacija ir bendros taisyklės

API aprašyta OpenAPI **3.1.1** formatu. Atskiras failas - [api-spec.yaml](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/api-spec.yaml). Vykdomos programos specifikacija pasiekiama adresu [https://laikina-letena-api-svn45.azurewebsites.net/openapi/v1.json](https://laikina-letena-api-svn45.azurewebsites.net/openapi/v1.json), o jos grafinė peržiūra - [Swagger](https://laikina-letena-api-svn45.azurewebsites.net/swagger).

Specifikacija paimta iš Azure veikiančios programos. Joje yra 22 keliai ir 31 operacija: 15 pagrindinių trijų objektų CRUD / LIST, 4 papildomos hierarchijos ir paraiškos sprendimo operacijos, 8 autentifikavimo bei 2FA, 2 naudotojų ir 2 diagnostikos operacijos.

## 4.2. Atsako kodai

| **Kodas** | **Reikšmė šioje sistemoje** |
| --- | --- |
| 200 | Sėkmingas skaitymas, redagavimas, login, refresh ar 2FA parengimas |
| 201 | Sukurtas resursas arba paskyra; pateikiamas Location |
| 204 | Sėkmingas šalinimas, logout ar 2FA išjungimas, be kūno |
| 400 | Netinkami laukai, datos, parametrai ar JSON |
| 401 | Nėra galiojančio prisijungimo, sesija atšaukta arba refresh netinkamas |
| 403 | Prisijungta, bet trūksta rolės arba resurso savininko teisių |
| 404 | Resursas nerastas arba neatitinka hierarchinio kelio |
| 409 | Esamos būsenos, priklausomų įrašų, vienos patvirtintos globos ar kitas konfliktas |
| 415 | Užklausos kūno turinio tipas nepalaikomas |
| 429 | 2FA bandymų ribojimas; atsakyme gali būti Retry-After |
| 500 | Nenumatyta serverio klaida; detalės registruojamos serveryje |
| 503 | Readiness patikra nustatė neparengtą DB arba migracijas |

## 4.3. Metodų sąrašas

| **Metodas ir kelias** | **Prieiga** | **Galimi kodai** |
| --- | --- | --- |
| `GET /api/shelters` | Vieša | 200, 400, 500 |
| `POST /api/shelters` | Administratorius | 201, 400, 401, 403, 404, 415, 500 |
| `GET /api/shelters/{id}` | Vieša | 200, 400, 404, 500 |
| `PATCH /api/shelters/{id}` | Savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 415, 500 |
| `DELETE /api/shelters/{id}` | Administratorius | 204, 400, 401, 403, 404, 409, 500 |
| `GET /api/animals` | Vieša | 200, 400, 500 |
| `POST /api/animals` | Savos prieglaudos darbuotojas arba administratorius | 201, 400, 401, 403, 404, 409, 415, 500 |
| `GET /api/animals/{id}` | Vieša | 200, 400, 404, 500 |
| `PATCH /api/animals/{id}` | Savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 409, 415, 500 |
| `DELETE /api/animals/{id}` | Savos prieglaudos darbuotojas arba administratorius | 204, 400, 401, 403, 404, 409, 500 |
| `GET /api/shelters/{shelterId}/animals` | Vieša | 200, 400, 404, 500 |
| `GET /api/foster-applications` | Savininkas globėjas, savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 500 |
| `POST /api/foster-applications` | Globėjas | 201, 400, 401, 403, 404, 409, 415, 500 |
| `GET /api/foster-applications/{id}` | Savininkas globėjas, savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 500 |
| `PATCH /api/foster-applications/{id}` | Savininkas globėjas arba administratorius; taikomi būsenos ribojimai | 200, 400, 401, 403, 404, 409, 415, 500 |
| `DELETE /api/foster-applications/{id}` | Savininkas globėjas arba administratorius; taikomi būsenos ribojimai | 204, 400, 401, 403, 404, 409, 500 |
| `PATCH /api/foster-applications/{id}/status` | Savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 409, 415, 500 |
| `GET /api/shelters/{shelterId}/animals/{animalId}/foster-applications` | Savininkas globėjas, savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 500 |
| `GET /api/shelters/{shelterId}/animals/{animalId}/foster-applications/{id}` | Savininkas globėjas, savos prieglaudos darbuotojas arba administratorius | 200, 400, 401, 403, 404, 500 |
| `POST /api/auth/login` | Vieša | 200, 400, 401, 415, 429, 500 |
| `POST /api/auth/logout` | Prisijungęs naudotojas | 204, 401, 500 |
| `GET /api/auth/me` | Prisijungęs naudotojas | 200, 401, 500 |
| `POST /api/auth/refresh` | Galiojantis refresh žetonas | 200, 400, 401, 415, 500 |
| `POST /api/auth/register` | Vieša | 201, 400, 409, 415, 500 |
| `POST /api/auth/two-factor/disable` | Prisijungęs naudotojas | 204, 400, 401, 409, 415, 429, 500 |
| `POST /api/auth/two-factor/enable` | Prisijungęs naudotojas | 200, 400, 401, 409, 415, 500 |
| `POST /api/auth/two-factor/setup` | Prisijungęs naudotojas | 200, 401, 409, 500 |
| `GET /api/users` | Administratorius | 200, 400, 401, 403, 500 |
| `PATCH /api/users/{id}/role` | Administratorius | 200, 400, 401, 403, 404, 409, 415, 500 |
| `GET /health` | Vieša diagnostika | 200 |
| `GET /health/ready` | Vieša diagnostika | 200, 503 |

## 4.4. Naudojimo pavyzdžiai

### 4.4.1. GET /api/shelters

Gauti sąrašą: Shelter. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 500**.

Parametrai: `Search` (užklausa), `City` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/shelters HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "name": "Alytaus globos namai",
      "description": "Laikinos globos koordinavimas Alytuje.",
      "city": "Alytus",
      "address": "Miško g. 5",
      "email": "alytus@example.test",
      "phone": "+37060012345",
      "id": 1,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "links": {
        "self": "/api/shelters/1",
        "animals": "/api/shelters/1/animals"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/shelters?page=1&pageSize=20",
    "first": "/api/shelters?page=1&pageSize=20",
    "last": "/api/shelters?page=1&pageSize=20"
  }
}
```

### 4.4.2. POST /api/shelters

Sukurti įrašą: Shelter. Prieiga: administratorius.

Galimi atsako kodai: **201, 400, 401, 403, 404, 415, 500**.

Užklausa:

```http
POST /api/shelters HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "name": "Alytaus globos namai",
  "description": "Laikinos globos koordinavimas Alytuje.",
  "city": "Alytus",
  "address": "Miško g. 5",
  "email": "alytus@example.test",
  "phone": "+37060012345"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/shelters/1

{
  "name": "Alytaus globos namai",
  "description": "Laikinos globos koordinavimas Alytuje.",
  "city": "Alytus",
  "address": "Miško g. 5",
  "email": "alytus@example.test",
  "phone": "+37060012345",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "self": "/api/shelters/1",
    "animals": "/api/shelters/1/animals"
  }
}
```

### 4.4.3. GET /api/shelters/{id}

Gauti įrašą: Shelter. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 404, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
GET /api/shelters/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "name": "Alytaus globos namai",
  "description": "Laikinos globos koordinavimas Alytuje.",
  "city": "Alytus",
  "address": "Miško g. 5",
  "email": "alytus@example.test",
  "phone": "+37060012345",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "self": "/api/shelters/1",
    "animals": "/api/shelters/1/animals"
  }
}
```

### 4.4.4. PATCH /api/shelters/{id}

Dalinis keitimas: Shelter. Prieiga: savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 415, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
PATCH /api/shelters/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "city": "Marijampolė"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "name": "Alytaus globos namai",
  "description": "Laikinos globos koordinavimas Alytuje.",
  "city": "Marijampolė",
  "address": "Miško g. 5",
  "email": "alytus@example.test",
  "phone": "+37060012345",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "self": "/api/shelters/1",
    "animals": "/api/shelters/1/animals"
  }
}
```

### 4.4.5. DELETE /api/shelters/{id}

Pašalinti įrašą: Shelter. Prieiga: administratorius.

Galimi atsako kodai: **204, 400, 401, 403, 404, 409, 500**.

Parametrai: `id` (kelias).

Sėkmingas pavyzdys galioja tik kai nėra šalinimą draudžiančių ryšių ar būsenų.

Užklausa:

```http
DELETE /api/shelters/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 204 No Content
```

Atsakymo kūnas tuščias.

### 4.4.6. GET /api/animals

Gauti sąrašą: Animal. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 500**.

Parametrai: `Search` (užklausa), `ShelterId` (užklausa), `Species` (užklausa), `Sex` (užklausa), `AcceptingApplications` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/animals HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "shelterId": 1,
      "name": "Amsis",
      "species": "dog",
      "sex": "male",
      "birthDate": "2022-03-01",
      "description": "Ramus šuo, laukiantis globos.",
      "photoUrl": null,
      "acceptingApplications": true,
      "id": 1,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "shelter": {
        "id": 1,
        "name": "Kauno globos namai",
        "city": "Kaunas"
      },
      "links": {
        "self": "/api/animals/1",
        "shelter": "/api/shelters/1",
        "applications": "/api/shelters/1/animals/1/foster-applications"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/animals?page=1&pageSize=20",
    "first": "/api/animals?page=1&pageSize=20",
    "last": "/api/animals?page=1&pageSize=20"
  }
}
```

### 4.4.7. POST /api/animals

Sukurti įrašą: Animal. Prieiga: savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **201, 400, 401, 403, 404, 409, 415, 500**.

Užklausa:

```http
POST /api/animals HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "shelterId": 1,
  "name": "Amsis",
  "species": "dog",
  "sex": "male",
  "birthDate": "2022-03-01",
  "description": "Ramus šuo, laukiantis globos.",
  "photoUrl": null,
  "acceptingApplications": true
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/animals/1

{
  "shelterId": 1,
  "name": "Amsis",
  "species": "dog",
  "sex": "male",
  "birthDate": "2022-03-01",
  "description": "Ramus šuo, laukiantis globos.",
  "photoUrl": null,
  "acceptingApplications": true,
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "shelter": {
    "id": 1,
    "name": "Kauno globos namai",
    "city": "Kaunas"
  },
  "links": {
    "self": "/api/animals/1",
    "shelter": "/api/shelters/1",
    "applications": "/api/shelters/1/animals/1/foster-applications"
  }
}
```

### 4.4.8. GET /api/animals/{id}

Gauti įrašą: Animal. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 404, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
GET /api/animals/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "shelterId": 1,
  "name": "Amsis",
  "species": "dog",
  "sex": "male",
  "birthDate": "2022-03-01",
  "description": "Ramus šuo, laukiantis globos.",
  "photoUrl": null,
  "acceptingApplications": true,
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "shelter": {
    "id": 1,
    "name": "Kauno globos namai",
    "city": "Kaunas"
  },
  "links": {
    "self": "/api/animals/1",
    "shelter": "/api/shelters/1",
    "applications": "/api/shelters/1/animals/1/foster-applications"
  }
}
```

### 4.4.9. PATCH /api/animals/{id}

Dalinis keitimas: Animal. Prieiga: savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 409, 415, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
PATCH /api/animals/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "name": "Amsiukas",
  "birthDate": null
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "shelterId": 1,
  "name": "Amsiukas",
  "species": "dog",
  "sex": "male",
  "birthDate": null,
  "description": "Ramus šuo, laukiantis globos.",
  "photoUrl": null,
  "acceptingApplications": true,
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "shelter": {
    "id": 1,
    "name": "Kauno globos namai",
    "city": "Kaunas"
  },
  "links": {
    "self": "/api/animals/1",
    "shelter": "/api/shelters/1",
    "applications": "/api/shelters/1/animals/1/foster-applications"
  }
}
```

### 4.4.10. DELETE /api/animals/{id}

Pašalinti įrašą: Animal. Prieiga: savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **204, 400, 401, 403, 404, 409, 500**.

Parametrai: `id` (kelias).

Sėkmingas pavyzdys galioja tik kai nėra šalinimą draudžiančių ryšių ar būsenų.

Užklausa:

```http
DELETE /api/animals/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 204 No Content
```

Atsakymo kūnas tuščias.

### 4.4.11. GET /api/shelters/{shelterId}/animals

Gauti sąrašą: Animal. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 404, 500**.

Parametrai: `shelterId` (kelias), `Search` (užklausa), `ShelterId` (užklausa), `Species` (užklausa), `Sex` (užklausa), `AcceptingApplications` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/shelters/1/animals HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "shelterId": 1,
      "name": "Amsis",
      "species": "dog",
      "sex": "male",
      "birthDate": "2022-03-01",
      "description": "Ramus šuo, laukiantis globos.",
      "photoUrl": null,
      "acceptingApplications": true,
      "id": 1,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "shelter": {
        "id": 1,
        "name": "Kauno globos namai",
        "city": "Kaunas"
      },
      "links": {
        "self": "/api/animals/1",
        "shelter": "/api/shelters/1",
        "applications": "/api/shelters/1/animals/1/foster-applications"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/shelters/1/animals?page=1&pageSize=20",
    "first": "/api/shelters/1/animals?page=1&pageSize=20",
    "last": "/api/shelters/1/animals?page=1&pageSize=20"
  }
}
```

### 4.4.12. GET /api/foster-applications

Gauti sąrašą: Application. Prieiga: savininkas globėjas, savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 500**.

Parametrai: `AnimalId` (užklausa), `ShelterId` (užklausa), `Status` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/foster-applications HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "animalId": 1,
      "startDate": "2027-01-10",
      "endDate": "2027-01-24",
      "phone": "+37060012345",
      "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
      "id": 1,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "applicantId": 4,
      "status": "pending",
      "decisionNote": null,
      "links": {
        "self": "/api/foster-applications/1",
        "animal": "/api/animals/1",
        "status": "/api/foster-applications/1/status"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/foster-applications?page=1&pageSize=20",
    "first": "/api/foster-applications?page=1&pageSize=20",
    "last": "/api/foster-applications?page=1&pageSize=20"
  }
}
```

### 4.4.13. POST /api/foster-applications

Sukurti įrašą: Application. Prieiga: globėjas.

Galimi atsako kodai: **201, 400, 401, 403, 404, 409, 415, 500**.

Užklausa:

```http
POST /api/foster-applications HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Atskiras kambarys ir kasdienė priežiūra."
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/foster-applications/1

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "applicantId": 4,
  "status": "pending",
  "decisionNote": null,
  "links": {
    "self": "/api/foster-applications/1",
    "animal": "/api/animals/1",
    "status": "/api/foster-applications/1/status"
  }
}
```

### 4.4.14. GET /api/foster-applications/{id}

Gauti įrašą: Application. Prieiga: savininkas globėjas, savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
GET /api/foster-applications/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "applicantId": 4,
  "status": "pending",
  "decisionNote": null,
  "links": {
    "self": "/api/foster-applications/1",
    "animal": "/api/animals/1",
    "status": "/api/foster-applications/1/status"
  }
}
```

### 4.4.15. PATCH /api/foster-applications/{id}

Dalinis keitimas: Application. Prieiga: savininkas globėjas arba administratorius; taikomi būsenos ribojimai.

Galimi atsako kodai: **200, 400, 401, 403, 404, 409, 415, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
PATCH /api/foster-applications/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "conditions": "Saugi namų aplinka ir kasdienė priežiūra."
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Saugi namų aplinka ir kasdienė priežiūra.",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "applicantId": 4,
  "status": "pending",
  "decisionNote": null,
  "links": {
    "self": "/api/foster-applications/1",
    "animal": "/api/animals/1",
    "status": "/api/foster-applications/1/status"
  }
}
```

### 4.4.16. DELETE /api/foster-applications/{id}

Pašalinti įrašą: Application. Prieiga: savininkas globėjas arba administratorius; taikomi būsenos ribojimai.

Galimi atsako kodai: **204, 400, 401, 403, 404, 409, 500**.

Parametrai: `id` (kelias).

Sėkmingas pavyzdys galioja tik kai nėra šalinimą draudžiančių ryšių ar būsenų.

Užklausa:

```http
DELETE /api/foster-applications/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 204 No Content
```

Atsakymo kūnas tuščias.

### 4.4.17. PATCH /api/foster-applications/{id}/status

Priimti sprendimą: Application. Prieiga: savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 409, 415, 500**.

Parametrai: `id` (kelias).

Leidžiama pending → approved / rejected ir approved → cancelled / completed. Atmetant bei atšaukiant būtina priežastis.

Užklausa:

```http
PATCH /api/foster-applications/1/status HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "status": "rejected",
  "reason": "Šiuo metu nėra tinkamų globos sąlygų."
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "applicantId": 4,
  "status": "rejected",
  "decisionNote": "Šiuo metu nėra tinkamų globos sąlygų.",
  "links": {
    "self": "/api/foster-applications/1",
    "animal": "/api/animals/1",
    "status": "/api/foster-applications/1/status"
  }
}
```

### 4.4.18. GET /api/shelters/{shelterId}/animals/{animalId}/foster-applications

Gauti sąrašą: Application. Prieiga: savininkas globėjas, savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 500**.

Parametrai: `shelterId` (kelias), `animalId` (kelias), `AnimalId` (užklausa), `ShelterId` (užklausa), `Status` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/shelters/1/animals/1/foster-applications HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "animalId": 1,
      "startDate": "2027-01-10",
      "endDate": "2027-01-24",
      "phone": "+37060012345",
      "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
      "id": 1,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "applicantId": 4,
      "status": "pending",
      "decisionNote": null,
      "links": {
        "self": "/api/foster-applications/1",
        "animal": "/api/animals/1",
        "status": "/api/foster-applications/1/status"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/shelters/1/animals/1/foster-applications?page=1&pageSize=20",
    "first": "/api/shelters/1/animals/1/foster-applications?page=1&pageSize=20",
    "last": "/api/shelters/1/animals/1/foster-applications?page=1&pageSize=20"
  }
}
```

### 4.4.19. GET /api/shelters/{shelterId}/animals/{animalId}/foster-applications/{id}

Gauti įrašą: Application. Prieiga: savininkas globėjas, savos prieglaudos darbuotojas arba administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 500**.

Parametrai: `shelterId` (kelias), `animalId` (kelias), `id` (kelias).

Užklausa:

```http
GET /api/shelters/1/animals/1/foster-applications/1 HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "animalId": 1,
  "startDate": "2027-01-10",
  "endDate": "2027-01-24",
  "phone": "+37060012345",
  "conditions": "Atskiras kambarys ir kasdienė priežiūra.",
  "id": 1,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "applicantId": 4,
  "status": "pending",
  "decisionNote": null,
  "links": {
    "self": "/api/foster-applications/1",
    "animal": "/api/animals/1",
    "status": "/api/foster-applications/1/status"
  }
}
```

### 4.4.20. POST /api/auth/login

Prisijungimas. Prieiga: vieša.

Galimi atsako kodai: **200, 400, 401, 415, 429, 500**.

Užklausa:

```http
POST /api/auth/login HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Content-Type: application/json

{
  "email": "admin@example.test",
  "password": "synthetic-example-only"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "accessToken": "synthetic.jwt.example",
  "tokenType": "Bearer",
  "expiresAt": "2026-12-17T12:15:00Z",
  "refreshToken": "synthetic-refresh-token-example",
  "refreshTokenExpiresAt": "2026-12-24T12:00:00Z"
}
```

### 4.4.21. POST /api/auth/logout

Atsijungimas. Prieiga: prisijungęs naudotojas.

Galimi atsako kodai: **204, 401, 500**.

Atšaukiama tik dabartinė sesija; jos access ir refresh žetonai nebepriimami.

Užklausa:

```http
POST /api/auth/logout HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 204 No Content
```

Atsakymo kūnas tuščias.

### 4.4.22. GET /api/auth/me

Prisijungusio naudotojo profilis. Prieiga: prisijungęs naudotojas.

Galimi atsako kodai: **200, 401, 500**.

Užklausa:

```http
GET /api/auth/me HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 6,
  "name": "Rasa Globėja",
  "email": "rasa@example.test",
  "role": "caregiver",
  "shelterId": null,
  "twoFactorEnabled": false,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "self": "/api/auth/me"
  }
}
```

### 4.4.23. POST /api/auth/refresh

Žetonų atnaujinimas. Prieiga: galiojantis refresh žetonas.

Galimi atsako kodai: **200, 400, 401, 415, 500**.

Kiekvienas sėkmingas refresh rotuoja žetoną. Pakartotinai panaudotas senasis atšaukia visą sesiją.

Užklausa:

```http
POST /api/auth/refresh HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Content-Type: application/json

{
  "refreshToken": "synthetic-refresh-token-example"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "accessToken": "synthetic.jwt.example",
  "tokenType": "Bearer",
  "expiresAt": "2026-12-17T12:15:00Z",
  "refreshToken": "synthetic-refresh-token-example",
  "refreshTokenExpiresAt": "2026-12-24T12:00:00Z"
}
```

### 4.4.24. POST /api/auth/register

Registracija. Prieiga: vieša.

Galimi atsako kodai: **201, 400, 409, 415, 500**.

Užklausa:

```http
POST /api/auth/register HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Content-Type: application/json

{
  "name": "Rasa Globėja",
  "email": "rasa@example.test",
  "password": "synthetic-example-only"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/auth/me

{
  "id": 6,
  "name": "Rasa Globėja",
  "email": "rasa@example.test",
  "role": "caregiver",
  "shelterId": null,
  "twoFactorEnabled": false,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "self": "/api/auth/me"
  }
}
```

### 4.4.25. POST /api/auth/two-factor/disable

2FA išjungimas. Prieiga: prisijungęs naudotojas.

Galimi atsako kodai: **204, 400, 401, 409, 415, 429, 500**.

Užklausa:

```http
POST /api/auth/two-factor/disable HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "password": "synthetic-example-only",
  "twoFactorCode": "123456"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 204 No Content
```

Atsakymo kūnas tuščias.

### 4.4.26. POST /api/auth/two-factor/enable

2FA įjungimas. Prieiga: prisijungęs naudotojas.

Galimi atsako kodai: **200, 400, 401, 409, 415, 500**.

Užklausa:

```http
POST /api/auth/two-factor/enable HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "code": "123456"
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "recoveryCodes": [
    "ABCDE-FGH23",
    "JKLMN-PQR45",
    "STUVW-XYZ67",
    "AB2CD-EF3GH",
    "JK4LM-NP5QR",
    "ST6UV-WX7YZ",
    "A2B3C-D4E5F",
    "G6H7J-K2L3M",
    "N4P5Q-R6S7T",
    "U2V3W-X4Y5Z"
  ]
}
```

### 4.4.27. POST /api/auth/two-factor/setup

2FA nustatymas. Prieiga: prisijungęs naudotojas.

Galimi atsako kodai: **200, 401, 409, 500**.

Užklausa:

```http
POST /api/auth/two-factor/setup HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "secret": "JBSWY3DPEHPK3PXPJBSWY3DPEHPK3PXP",
  "otpauthUri": "otpauth://totp/Laikina%20letena:rasa%40example.test?secret=JBSWY3DPEHPK3PXPJBSWY3DPEHPK3PXP&issuer=Laikina%20letena&algorithm=SHA1&digits=6&period=30",
  "algorithm": "SHA1",
  "digits": 6,
  "period": 30
}
```

### 4.4.28. GET /api/users

Gauti sąrašą: User. Prieiga: administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 500**.

Parametrai: `Role` (užklausa), `ShelterId` (užklausa), `Page` (užklausa), `PageSize` (užklausa).

Užklausa:

```http
GET /api/users HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "items": [
    {
      "id": 2,
      "name": "Kauno darbuotojas",
      "email": "kaunas@example.test",
      "role": "shelterStaff",
      "shelterId": 1,
      "twoFactorEnabled": false,
      "createdAt": "2026-12-17T12:00:00Z",
      "updatedAt": "2026-12-17T12:00:00Z",
      "links": {
        "role": "/api/users/2/role",
        "shelter": "/api/shelters/1"
      }
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1,
  "totalPages": 1,
  "links": {
    "self": "/api/users?role=shelterStaff&page=1&pageSize=20",
    "first": "/api/users?role=shelterStaff&page=1&pageSize=20",
    "last": "/api/users?role=shelterStaff&page=1&pageSize=20"
  }
}
```

### 4.4.29. PATCH /api/users/{id}/role

Priskirti rolę: User. Prieiga: administratorius.

Galimi atsako kodai: **200, 400, 401, 403, 404, 409, 415, 500**.

Parametrai: `id` (kelias).

Užklausa:

```http
PATCH /api/users/2/role HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "role": "shelterStaff",
  "shelterId": 1
}
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 2,
  "name": "Kauno darbuotojas",
  "email": "kaunas@example.test",
  "role": "shelterStaff",
  "shelterId": 1,
  "twoFactorEnabled": false,
  "createdAt": "2026-12-17T12:00:00Z",
  "updatedAt": "2026-12-17T12:00:00Z",
  "links": {
    "role": "/api/users/2/role",
    "shelter": "/api/shelters/1"
  }
}
```

### 4.4.30. GET /health

Proceso gyvybingumas. Prieiga: vieša diagnostika.

Galimi atsako kodai: **200**.

Užklausa:

```http
GET /health HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "ok"
}
```

### 4.4.31. GET /health/ready

DB ir migracijų parengtis. Prieiga: vieša diagnostika.

Galimi atsako kodai: **200, 503**.

Užklausa:

```http
GET /health/ready HTTP/1.1
Host: laikina-letena-api-svn45.azurewebsites.net
```

Sėkmingo atsakymo pavyzdys:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "ready"
}
```

## 4.5. API tikrinimas

Postman rinkinys yra `tests/api/lab1.postman_collection.json`. Jame parengti prisijungimo, CRUD, hierarchijos, teisių, refresh, logout ir 2FA scenarijai.

Backend integracinės patikros naudoja tikrą PostgreSQL su atskiromis testinėmis schemomis. Visi atlikti testavimai sėkmingai praeiti.
