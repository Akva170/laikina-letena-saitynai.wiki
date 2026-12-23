# 1. Sprendžiamo uždavinio aprašymas

## 1.1. Sistemos paskirtis

„Laikina letena“ skirta gyvūnų prieglaudoms ir žmonėms, galintiems laikinai priglausti gyvūną. Prieglauda pateikia gyvūno informaciją, o žmogus nurodo pageidaujamą globos laikotarpį ir sąlygas. Darbuotojas mato gautas paraiškas ir nurodo sprendimą.

Sistemoje gyvūno įrašas susietas su prieglauda, o globos paraiška - su konkrečiu gyvūnu ir pareiškėju.

## 1.2. Dalykinės srities objektai

| **Objektas** | **Saugomi duomenys** | **Ryšys** |
| --- | --- | --- |
| Prieglauda (`Shelter`) | Pavadinimas, aprašymas, miestas, adresas, el. paštas, telefonas | Viena prieglauda turi daug gyvūnų |
| Gyvūnas (`Animal`) | Prieglaudos ID, vardas, rūšis, lytis, gimimo data, aprašymas, nuotraukos adresas, paraiškų priėmimo požymis | Vienas gyvūnas priklauso vienai prieglaudai ir gali turėti daug paraiškų |
| Globos paraiška (`FosterApplication`) | Gyvūno ir pareiškėjo ID, globos datos, telefonas, sąlygos, būsena, sprendimo pastaba | Viena paraiška susijusi su vienu gyvūnu ir vienu pareiškėju |

Visi trys objektai turi identifikatorių, sukūrimo ir atnaujinimo laiką.

Hierarchija: **Prieglauda → Gyvūnas → Globos paraiška**, abu ryšiai vienas su daugeliu.

## 1.3. Naudotojai ir teisės

| **Naudotojas** | **Leidžiami veiksmai** |
| --- | --- |
| Svečias | Peržiūrėti ir filtruoti viešus prieglaudų bei gyvūnų sąrašus, atverti detales, registruotis ir prisijungti |
| Globėjas (`caregiver`) | Pateikti paraišką, matyti savo paraiškas, redaguoti ir šalinti tik savo laukiančias paraiškas |
| Darbuotojas (`shelterStaff`) | Redaguoti savo prieglaudą, kurti ir valdyti jos gyvūnus, matyti jos paraiškas ir priimti sprendimus dėl globos |
| Administratorius (`administrator`) | Kurti ir šalinti prieglaudas, valdyti visų prieglaudų gyvūnus, peržiūrėti visas paraiškas, redaguoti laukiančias, priimti sprendimus ir leidžiamomis sąlygomis šalinti; keisti kitų naudotojų roles ir darbuotojų priskyrimą |

## 1.4. Funkciniai reikalavimai

1. Pateikti prieglaudų ir gyvūnų sąrašus bei atskirų įrašų duomenis. Sąrašus filtruoti ir puslapiuoti.

2. Leisti registruotis, prisijungti, atnaujinti žetonus ir atsijungti. Registracija suteikia globėjo rolę.

3. Realizuoti visų trijų dalykinės srities objektų kūrimą, skaitymą, redagavimą, šalinimą ir sąrašo gavimą. Veiksmus riboti pagal naudotojo teises.

4. Leisti pateikti globos paraišką tik gyvūnui, kuriam tuo metu priimamos paraiškos. Pareiškėją nustatyti serveryje pagal prisijungimą.

5. Globos pabaigą nustatyti vėliau už pradžią. Globėjui leisti keisti tik savo laukiančios paraiškos datas, telefoną ir sąlygas.

6. Laukiančią paraišką leisti patvirtinti arba atmesti. Patvirtintą - atšaukti arba užbaigti. Atmetant ir atšaukiant reikalauti priežasties.

7. Vienam gyvūnui leisti tik vieną galiojančią patvirtintą globą. Patvirtinus uždaryti naujų paraiškų priėmimą; kitų laukiančių paraiškų automatiškai neatmesti. Užbaigus ar atšaukus globą, darbuotojas gali priėmimą vėl atverti.

8. Neleisti šalinti prieglaudos, turinčios gyvūnų ar darbuotojų, ir gyvūno, turinčio paraiškų. Patvirtintą paraišką administratoriui leisti šalinti tik atšaukus ar užbaigus globą.

9. Hierarchiniame API kelyje tikrinti visą prieglaudos, gyvūno ir paraiškos priklausomybę. Atskirai egzistuojantys, bet nesusiję ID neturi sudaryti galiojančio kelio.

10. Grąžinti DTO JSON formatu, prasmingus HTTP kodus ir nuorodas į susijusius išteklius. Gyvūno atsakyme kartu pateikti prieglaudos santrauką.

11. Pateikti grafinę sąsają su formomis, modaliniais langais, veiksmų pranešimais ir mobiliam ekranui pritaikytu meniu.

12. Leisti administratoriui keisti kitų naudotojų roles. Pakeitus rolę ar priskirtą prieglaudą, atšaukti to naudotojo esamas sesijas.
