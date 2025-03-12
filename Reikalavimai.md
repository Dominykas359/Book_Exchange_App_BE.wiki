# Reikalavimų inžinerijos proceso reikalavimai
## Reikalavimai iš vartotojo perspektyvos
### 1.      Aš, kaip naudotojas, noriu įvesti tekstą į dirbtinio asistento pokalbį.
### 1.1.	Įvestas bent vienas simbolis.
### 1.2.	Užklausų kiekis neviršija DI asistento leidžiamų užklausų kiekio.
### 1.3.	Tikrinama įvesta užklausa, ar joje nėra įvesta uždraustų žodžių ar frazių.
Užduotys:
1.	Integruoti Perspective API, kuris patikrins ar užklausoje nėra uždraustų žodžių ir frazių.
2.	Nustatyti maksimalų užklausos ilgį.

### 2.	Aš, kaip naudotojas, noriu matyti DI pasiūlytų knygų sąrašą.
### 2.1.	Grafinėje sąsajoje turi būti pateikta knygų informacija.
### 2.2.	Turi būti pateikta 10 knygų.
### 2.3.	Prie kiekvienos knygos galima atlikti nuomos, pirkimo veiksmus.
Užduotys:
1.	DI asistento atsakymo lauke pateikti knygų sąrašą.
2.	Prie kiekvienos knygos padaryti nuomos/pirkimo mygtuką.
3.	Prie kiekvienos knygos padaryti įdėjimo į norimų knygų sąrašą mygtuką.

### 3.	Aš, kaip naudotojas, noriu išsinuomoti DI asistento siūlomą knygą.
### 3.1.	Išsinuomojus, duomenų bazėje pasikeičia knygos statusas iš „RENTING“ į „RENTED“.
### 3.2.	Statuso pasikeitimo greitis iki 1 sekundės.
### 3.3.	Veiksmas yra įrašomas į pirkėjo istoriją.
### 3.4.	Veiksmas yra įrašomas į pardavėjo istoriją.
### 3.5.	Yra galimybė atlikti kitus veiksmus: atšaukti nuomą.
Užduotys:
1.	Paspaudus nuomos mygtuką, išsiųsti užklausą į serverio pusę, kad būtų pakeistas knygos statusas.
2.	Paspaudus nuomos mygtuką, išsiųsti užklausą į serverio pusę, kad nuomos veiksmas būtų įrašytas į pirkėjo istoriją.
3.	Paspaudus nuomos mygtuką, išsiųsti užklausą į serverio pusę, kad nuomos veiksmas būtų įrašytas į pardavėjo istoriją.
4.	Išsinuomojus mygtuko „Rent“ pakeisti į „Cancel rent“.

### 4.	Aš, kaip naudotojas, noriu atšaukti nuomą.
### 4.1.	Atšaukus nuomą, duomenų bazėje pasikeičia knygos statusas iš „RENTED“ į „RENTING“.
### 4.2.	Statuso pasikeitimas greitis iki 1 sekundės.
### 4.3.	Yra galimybė atlikti kitus veiksmus: išsinuomoti knygą.
Užduotys:
1.	Sukurti mygtuką, kurio paspaudimu būtų atšaukta knygos nuoma.
2.	Po mygtuko paspaudimo išsiųsti užklausą į serverio pusę, kad būtų pakeistas knygos.
3.	Pakeisti mygtuką ir „Cancel rent“ į „Rent“.

### 5.	 Aš, kaip naudotojas, noriu nusipirkti DI asistento siūlomą knygą.
### 5.1.	Nusipirkus, duomenų bazėje pasikeičia knygos statusas iš „SELLING“ į „SOLD“.
### 5.2.	Statuso pasikeitimo greitis iki 1 sekundės.
### 5.3.	Veiksmas yra įrašomas į pirkėjo istoriją.
### 5.4.	Veiksmas yra įrašomas į pardavėjo istoriją.
Užduotys:
1.	Paspaudus pirkimo mygtuką, išsiųsti užklausą į serverio pusę, kad būtų pakeistas knygos statusas.
2.	Paspaudus pirkimo mygtuką, išsiųsti užklausą į serverio pusę, kad pirkimo veiksmas būtų įrašytas į pirkėjo istoriją.
3.	Paspaudus pirkimo mygtuką, išsiųsti užklausą į serverio pusę, kad pirkimo veiksmas būtų įrašytas į pardavėjo istoriją.
4.	Nusipirkus knygą, mygtukas turi būti pašalintas.

### 6.	Aš, kaip naudotojas, noriu matyti DI siūlomų knygų informaciją.
### 6.1.	Grafinėje sąsajoje matomas knygos pavadinimas.
### 6.2.	Grafinėje sąsajoje matomas knygos autorius.
### 6.3.	Grafinėje sąsajoje matoma išleidimo data.
### 6.4.	Grafinėje sąsajoje matoma kaina.
### 6.5.	Grafinėje sąsajoje matoma kalba.
### 6.6.	Grafinėje sąsajoje matomas statusas.
### 6.7.	Grafinėje sąsajoje matomas skelbimo autorius.
Užduotys:
1.	Sukurti pernaudojamą komponentą, kuriame būtų matoma knygos informacija.
2.	Į komponentą sudėti pačią svarbiausią knygos informaciją.

## Funkciniai reikalavimai
### 1.	Sistema leidžia aktyvuoti DI asistentą.
### 1.1.	Paspaudus mygtuką aktyvuojamas DI asistentas.
### 1.2.	Sistema atidaro naują langą.
### 1.3.	Lange matoma DI asistento grafinė sąsaja.
Užduotys:
1.	Sukuriamas mygtukas, kurį paspaudus bus aktyvuotas DI asistentas.
2.	Paspaudus mygtuką pakeičiamas DI asistento aktyvavimo statusas, kad perkrovus puslapį jis neišsijungtų.
3.	DI asistento lange sukuriamas teksto įrašymo laukas.
4.	Sukuriamas mygtukas, kurį paspaudus bus nusiųsta užklausa DI.
5.	Sukuriamas laukas, kuriame bus matomas DI asistento atsakymas.

### 2.	Sistema turi patikrinti GPT-3.5 surastas knygas su knygomis turimomis duomenų bazėje.
### 2.1.	Sistema pateikia sutapusias knygas naudotojams.
### 2.2.	Jeigu nėra sutampančių knygų, sistema parodo atitinkamą pranešimą.
Užduotys:
1.	Parašyti užklausą, kuri atrenką sutampančias knygas pagal bet kokį parametrą.
2.	Nusiųsti knygų sąrašą į kliento pusę.
3.	Atvaizduoti knygas.
4.	Jeigu knygų sąrašas tuščias, DI asistentas turi parodyti atitinkamą pranešimą.

### 3.	Sistema atrenka tik neparduotas ir neišnuomotas knygas.
### 3.1.	Sistema išfiltruoja knygas, kurių statusas yra „RENTING“.
### 3.2.	Sistema išfiltruoja knygas, kurių statusas yra „SELLING“.
Užduotys:
1.	Parašyti užklausą, kuri atrenka knygas tik su statusu „RENTING“.
2.	Parašyti užklausą, kuri atrenka knygas tik su statusu „SELLING“.
3.	Sudėti atrinktas knygas į vieną duomenų struktūrą ir nusiųsti į kliento pusę.

### 4.	Sistema leidžia de aktyvuoti DI asistentą.
### 4.1.	Yra DI asistento de aktyvavimo mygtukas.
### 4.2.	Paspaudus mygtuką langas yra uždaromas.
Užduotys:
1.	Sukurti mygtuką, kurį paspaudus bus uždarytas DI asistento langas.
2.	Pakeičiamas DI asistento aktyvumo statusas, kad perkrovus puslapį jis vėl ne aktyvuotųsi.

### 5.	Sistema leidžia pridėti siūlomas knygas į pageidaujamų knygų sąrašą.
### 5.1.	Pridėjus knygą į norimų knygų sąrašą, padaromas naujas įrašas duomenų bazėje.
### 5.2.	Įrašo įrašymo greitis iki 1 sekundės.
### 5.3.	Yra galimybė atlikti kitus veiksmus: išimti knygą iš pageidaujamų knygų sąrašo.
Užduotys:
1.	Sukurti naują lentelę duomenų bazėje su ryšiais tarp jau egzistuojančių lentelių.
2.	Kliento pusėje sukurti mygtuką, kuris nusiunčia užklausą į serverio pusę.
3.	Serverio pusėje sukurti API taškus vadovaujantis RESTful principais.

### 6.	Sistema leidžia peržiūrėti pageidaujamų knygų sąrašą.
### 6.1.	Atėjus į pageidaujamų knygų sąrašą, rodomos visos pažymėtos knygos.
### 6.2.	Yra galimybė išsinuomoti/nusipirkti pažymėtą knygą.
### 6.3.	Yra galimybė pašalinti knygą iš pageidaujamų knygų sąrašo.
Užduotys:
1.	Sukurti naują langą.
2.	Pridėti navigaciją į naują langą.
3.	Parsitraukti duomenis iš duomenų bazės ir juos atvaizduoti.

## Nefunkciniai reikalavimai
### 1.	GPT-3.5 turi surasti ir pasiūlyti ne daugiau 10 knygų, kad paieška būtų greita.
### 1.1.	Jeigu surandama daugiau nei 10 knygų atitinkančių aprašymą, tuomet paimamos pirmos 10.
### 1.2.	Jeigu randama mažiau nei 10 knygų atitinkančių aprašymą, tuomet grąžinamos visos rastos knygos.

### 2.	Nuo pateikto teksto DI asistentui iki knygų pasiūlymo turi praeiti ne daugiau 10 sekundžių.
### 2.1.	Užklausos analizė turi užtrukti ne daugiau 3 sekundžių.
### 2.2.	Knygų informacijos gavimas iš Google Books API ir GPT-3.5 turi užtrukti ne daugiau 4 sekundžių.
### 2.3.	Knygų filtravimas ir pateikimas turi užtrukti ne daugiau 3 sekundžių.
### 2.4.	Jeigu užtrunkama daugiau nei 10 sekundžių, sistema turi parodyti, kad ji veikia, bet užtrunka per ilgai. 

### 3.	Sistema turi naudoti Google Books API, kad būtų gauta naujausia informacija.
### 3.1.	Sistema turi sėkmingai prisijungi prie Google Books API.
### 3.2.	Sistema turi gauti duomenis iš API su knygų informacija.
### 3.3.	Sistema turi kreiptis į API su kiekviena užklausa į DI asistentą.

### 4.	Sistema naudoja Perspective API, kad būtų užtikrinta, kad užklausose nenaudojami uždrausti žodžiai ir frazės.
### 4.1.	Sistema turi sėkmingai prisijungti prie Perspective API.
### 4.2.	API išanalizuoja užklausą ir jeigu nėra draudžiamos kalbos sistema nieko nedaro.
### 4.3.	API išanalizuoja užklausą ir jeigu draudžiama kalba randama sistema praneša, kad tokia kalba nėra galima.

# PS architektūros projektavimo proceso reikalavimai
## Nefunkciniai reikalavimai
1.	Naudotojo autentifikacijai turi būti naudojami JWT žetonai, kad būtų užtikrinta, jog neautentifikuoti naudotojai negalėtų pasiektų esančių duomenų ir jų keisti.
2.	Naudotojo slaptažodis duomenų bazėje turi būti užšifruotas naudojant Bcrypt algoritmą.
3.	Sistemos architektūra turi palaikyti horizontalų duomenų bazės ir funkcionalumo plėtimą.
4.	Vartotojų prieigos kontrolė turi būti vykdoma per vaidmenų ir teisių sistemą, kad būtų ribojama prieiga prie kitų naudotojų informacijos ir veiklos sistemoje, bet būtų užtikrintas informacijos sistemoje valdymas.

Kuriant sistemą yra naudojami: paslaugų sluoksnio (Service layer), kad verslo logika būtų atskirta nuo kitų programos komponentų ir duomenų prieigos sluoksnio, tai taip pat skatinamas pakartotinis naudojimas; repositorijos šablonas (Repository patter), naudojamas, tam, kad būtų suteikta abstrakcija duomenų prieigai, duomenų valdymo sluoksnis būtų atskirtas nuo kitų programos komponentų, skatinamas pakartotinis naudojimas ir lengvesnis testavimas, nes galima lengvai imituoti (Mock) duomenų bazės sąveiką; MVC architektūra, kuri padeda palaikyti švarų ir gerai organizuotą kodą.
Sistemos duomenys yra organizuojami pagal reliacines duomenų bazes, nes turi būti užtikrintas duomenų vientisumas, yra naudojami pirminiai ir išoriniai raktai, kurie yra naudojami su JOIN operacijomis. Labai dažnai yra filtruojami ir ieškomi specifiniai duomenys, todėl SQL indeksai padeda efektyviai rasti norimus duomenis. NoSQL duomenų bazes būtų galima naudoti, jei būtų naudojami pusiau struktūrizuoti duomenys, tačiau sistemoje naudojami gerai struktūrizuoti ir aiškias sąsajas tarp lentelių turintys duomenys, todėl reliacinės duomenų bazės yra geresnis pasirinkimas.

