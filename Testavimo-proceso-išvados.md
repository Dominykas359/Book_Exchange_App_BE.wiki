# 1 užduotis
Yra sukurti reikalavimai „Jira“ aplinkoje ir prie kiekvieno reikalavimo yra priskirtas tam tikras skaičius testavimo atvejų. Prie kiekvieno testinio atvejo prie prisegtų failų yra nuotrauka, kuri įrodo, kad testas praėjo sėkmingai.

# 2 užduotis
Pipeline‘ai nuo #1 iki #9 visi yra nepavykę, nes programa negali prisijungti prie duomenų bazės, buvo bandoma naudoti į „In memory“ duomenų bazę, bet tai problemos neišsprendė, todėl buvo nuspręsta duomenų bazę įdėti į debesį, buvo pakeisti prisijungimo prie duomenų bazės duomenys ir sekantys pipeline‘ai sėkmingai suveikė.

# 3 užduotis
Kadangi reikalavimais grįstas testavimas buvo atliekamas naudojant „JUnit“, tai testavimo metu buvo patikrinti veikimas tarp 4 sistemos lygių. Atliekant testavimą buvo kreipiamasi į „Controller“, jis kreipėsi į „Service“, tuomet iš „Service“ buvo kreipiamasi kreipiamasi į „Repository“, kuri dirbo su duomenimis iš duomenų bazės.

# 4 užduotis
1.	Kiekvienas komandos narys tūrėtų testavimo šaką kurti iš „develop“ šakos ir atlikęs testavimą daryti „pull request“ į „develop“ šaką. „Pull request“ tūrėtų buvo suliejamas į „develop“ šaką tik tada, kai bent 2 kiti žmonės peržiūrėjo ir patvirtino kodą. Testavimo šakos turi būti pavadintos „test/kas-yra-testuojama“.
2.	„./gradlew build“ jau paleidžia testavimą, todėl „- name: Run tests with Gradle
      run: cd app && ./gradlew test“ yra perteklinis ir tik prailgina „pipeline“ veikimo laiką. Reiktų naudoti darbo padalinimus, šiuo metu yra naudojamas tik „build“ darbas, kuriame atliekamas ir „build“ ir „test“ juos reiktų išskirti.
3.	Galima būtų padaryti, kad po kiekvieno testų praleidimo būtų sugeneruojamos testų ataskaitos ir jos būtų automatiškai siunčiamos į „Jira zephyr“ aplinką, kurioje jau yra aprašyti reikalavimai ir testavimo atvejai, kad būtų automatiškai atvaizduotas reikalavimo priimtinumo kriterijų ištestavimas.
