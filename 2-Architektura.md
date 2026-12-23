# 2. Sistemos architektūra

## 2.1. Diegimas

![deployment](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/deployment.png)

1 pav. Realizuoto diegimo UML diagrama.

| **Diegimo dalis** | **Realizacija** |
| --- | --- |
| Naudotojo įrenginys | Interneto naršyklė, vykdanti React klientą |
| Sąsaja ir API | Azure App Service `laikina-letena-api-svn45`, F1 planas |
| Duomenų bazė | Azure Database for PostgreSQL Flexible Server, PostgreSQL 18 |
| Regionas | Denmark East |
| DB ir schema | Duomenų bazė `laikina_letena`, schema `lab1` |
| Viešas adresas | [https://laikina-letena-api-svn45.azurewebsites.net](https://laikina-letena-api-svn45.azurewebsites.net) |

## 2.2. Programos sandara

| **Technologija** | **Paskirtis projekte** |
| --- | --- |
| C# ir ASP.NET Core 10 | REST API, validavimas, autentifikavimas ir autorizacija |
| Entity Framework Core 10, Npgsql | DB modelis, migracijos ir prieiga prie PostgreSQL |
| PostgreSQL 18 | Susiję įrašai, FK, apribojimai ir transakcijos |
| React 19, TypeScript, React Router | Puslapiai, komponentai, navigacija ir DTO tipai |
| Vite | Kliento kūrimo aplinka ir produkcinio rinkinio sudarymas |
| CSS, Manrope, SVG | Išdėstymas, šriftas, animacijos ir ikonos |
| OpenAPI, Swagger, Postman | API aprašymas ir užklausų tikrinimas |
