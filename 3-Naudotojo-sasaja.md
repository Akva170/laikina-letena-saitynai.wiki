# 3. Naudotojo sąsajos projektas ir realizacija

Sąsaja projektuota pagal penkis maketus: gyvūnų katalogą, prieglaudos puslapį, gyvūno puslapį su paraiškos forma, paraiškų sąrašą ir mobilų prisijungimo langą.

## 3.1. Gyvūnų katalogas

![01 wireframe](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/01-wireframe.png)

2 pav. Gyvūnų katalogo maketas.

![01 animals live](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/01-animals-live.png)

3 pav. Gyvūnų katalogas Azure sistemoje.

## 3.2. Prieglaudos puslapis

![02 wireframe](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/02-wireframe.png)

4 pav. Prieglaudos puslapio maketas.

![02 shelter live](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/02-shelter-live.png)

5 pav. Prieglaudos puslapis Azure sistemoje.

## 3.3. Globos paraiškos forma

![03 wireframe](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/03-wireframe.png)

6 pav. Gyvūno puslapio ir paraiškos formos maketas.

![03 application modal](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/03-application-modal.png)

7 pav. Paraiškos modalas vietinės patikros metu.

## 3.4. Paraiškų sąrašas ir informacija

![04 wireframe](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/04-wireframe.png)

8 pav. Paraiškų puslapio maketas.

![04 applications](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/04-applications.png)

9 pav. Paraiškų puslapis vietinės patikros metu. Globėjas gauna savo įrašus, darbuotojas - savo prieglaudos, administratorius - visus. Detalių puslapyje pateikiami leidžiami redagavimo, šalinimo ir sprendimo veiksmai.

## 3.5. Mobilus prisijungimo langas

![05 wireframe](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/05-wireframe.png)

10 pav. Mobilios versijos prisijungimo maketas.

![05 mobile login live](https://raw.githubusercontent.com/wiki/Akva170/laikina-letena-saitynai/assets/05-mobile-login-live.png)

11 pav. Prisijungimas Azure sistemoje, 390 px pločio vaizdas.

## 3.6. Bendri sąsajos sprendimai

| **Reikalavimas** | **Realizacija** |
| --- | --- |
| Bent keturi įvedimo elementai | Teksto input, textarea, select, date ir checkbox; papildomai email, tel, password ir skaitiniai filtrai |
| Visi trijų objektų CRUD | Prieglaudų, gyvūnų ir paraiškų sąrašai, detalės, kūrimo, redagavimo ir šalinimo modalai |
| Registracija ir sesija | Registracijos bei prisijungimo puslapiai; paskyroje - refresh, logout ir 2FA veiksmai |
| Header ir footer | Bendri App komponento elementai visuose puslapiuose |
| Nuotraukos ir SVG | Vietinės gyvūnų nuotraukos, atsarginės SVG iliustracijos ir inline SVG meniu ikonos |
| Prisitaikantys vaizdai | max-width: 100%; gyvūnų vaizdams width: 100% ir object-fit: cover |
| Animacijos | Kortelių ir mygtukų transitions, modalo ir pranešimo appear animacija, krovimo indikatorius |
| Šriftas | Manrope per vietiniame rinkinyje pateikiamą Fontsource paketą |
| Spalvos ir išdėstymas | Žalia navigacija, šviesus fonas, terakotos akcentai, CSS Grid ir Flexbox |
| Responsive | 1100 px ir 760 px media queries; iki 760 px - hamburgeris ir vieno stulpelio išdėstymas |
| Duomenų formatas | Fetch užklausomis gaunami JSON DTO; pagrindinis HTML tik pateikia React programą |
