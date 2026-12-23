# 5. Išvados

1. Realizuota prieglaudos, gyvūno ir globos paraiškos grandinė su dviem 1:N ryšiais. Ji leidžia kiekvieną paraišką susieti su konkrečiu gyvūnu ir prieglauda, hierarchinis API kelias atmeta tarpusavyje nesusijusius ID.

2. Trims objektams sukurti CRUD ir sąrašo metodai, o React sąsaja leidžia juos panaudoti pagal rolę. Filtrai ir puslapiavimas apriboja grąžinamą sąrašą, o gyvūno atsakyme esanti prieglaudos santrauka pateikia susijusią informaciją vienu kreipiniu.

3. Prieiga ribojama ne tik trimis rolėmis, bet ir savininko bei prieglaudos ID. Todėl du tą pačią globėjo rolę turintys naudotojai negali redaguoti vienas kito paraiškų, o darbuotojo veiksmai apriboti jo prieglauda.

4. DB ryšiai, būsenų taisyklės, transakcijos ir dalinis unikalus indeksas saugo nuo prieštaringų duomenų. Priklausomas įrašas nepašalinamas kartu su visais vaikais be atskiro veiksmo, o vienam gyvūnui negali galioti dvi patvirtintos globos.

5. Sąsaja ir API patalpinti viename Azure App Service, PostgreSQL - atskirame valdomame serveryje. Sistema pasiekiama internetu, todėl demonstracijai nereikia paleisti vietinio backend ir frontend. API galima tikrinti atskirai per Swagger ar Postman.

6. Trumpas access galiojimas, refresh rotacija ir sesijos atšaukimas leidžia valdyti prisijungimą serveryje. Vis dėlto React atmintyje laikomi žetonai neišlieka po puslapio perkrovimo. Toliau reikėtų įgyvendinti saugų sesijos atkūrimą, išlaikant serverio atšaukimą ir atnaujinimo žetonų kontrolę.
