# 1.	Reikalavimai, kurie nebuvo išpildyti 100% procentų.
1.1.	Aš, kaip naudotojas, noriu matyti DI pasiūlytų knygų sąrašą – nebuvo išpildytas priimtinumo kriterijus, kurie nurodo, kad sąraše turi būti pateikti iki 10 aprašymą atitinkančių knygų.

1.2.	Sistema turi patikrinti GPT-3.5 surastas knygas su knygomis turimomis duomenų bazėje – nebuvo išpildytas priimtinumo kriterijus, kuris teikia, kad neradus knygų turi būti grąžintas atitinkamas pranešimas. Šis kriterijus nebuvo išpildytas, nes jeigu duomenų bazėje ir nėra knygų, atitinkančių aprašymą, DI asistentas vis tiek grąžiną kokią nors knygą.
# 2.	Procesų stiprybės ir silpnybės
Reikalavimų specifikavimas: Reikalavimai padengdavo planuojamą funkcionalumą, tačiau rašant reikalavimus jie nebuvo aiškiai atskirti tarp kliento ir serverio pusės. Dėl šios priežasties testavimo metu kildavo tam tikrų problemų.

Kokybės reikalavimų specifikavimas: Kokybės reikalavimai padengė tik mažą dalį sistemos, be to, ne visi jie buvo išpildyti, kas turėjo neigiamą įtaką galutinei kokybei.

Realizavimas: Visas planuotas funkcionalumas buvo sėkmingai realizuotas. Tačiau ne visi priimtinumo kriterijai buvo įgyvendinti. Taip pat kai kuriems komandos nariams kilo sunkumų pasileidžiant projektą dėl skirtingų naudojamų technologijų versijų.

Darbas su GIT: Kodas buvo saugomas nuotolinėje saugykloje, todėl visi komandos nariai turėjo prieigą prie naujausio kodo bei funkcionalumo. Vis dėlto, kai kuriems komandos nariams kilo sunkumų naudojantis GIT, nes jie nebuvo susipažinę su „Git Flow“ darbo sistema.

Testavimas: Naudojant integracinį, reikalavimais pagrįstą ir E2E testavimą, buvo padengtas didelis procentas kodo bei funkcionalumo. Visgi, nebuvo parašytas nei vienas vienetinis (unit) testas, kas apribojo testavimo pilnumą.

Tęstinis integravimas: Į tęstinio integravimo procesą buvo įtrauktas sistemos testavimas bei „build‘as“. Tačiau kadangi testavimas ir „build‘as“ buvo sujungti į vieną darbą (job), nesėkmės atveju nebūdavo aišku, kur tiksliai reikia ieškoti klaidos.
# 3.	Vykdytų procesų gebėjimų lygis
Reikalavimų specifikavimas: Gebėjimo lygis šiame procese liko nepakitęs – tiek anksčiau, tiek dabar jis buvo vertinamas 2 balais. Komanda pasikliovė anksčiau sukauptomis žiniomis iš praeitų kartų, vykdant šį procesą.

Kokybės reikalavimų specifikavimas: Šio proceso gebėjimo lygis taip pat išliko toks pats – 2 balai. Kaip ir reikalavimų specifikavimo atveju, buvo pasitelktos anksčiau įgytos žinios, tačiau reikšmingo patobulėjimo neįvyko.

Realizavimas: Pradinio gebėjimo lygis buvo 2, tačiau vėliau jis pakilo iki 3. Šis pagerėjimas įvyko dėl to, kad komanda pradėjo taikyti gerąsias kodavimo praktikas, kas prisidėjo prie sklandesnės ir kokybiškesnės realizacijos.

Darbas su GIT: Pradinis gebėjimo lygis buvo vos 1, bet vėliau pasiekė 3. Šis augimas įvyko dėl to, kad komanda pradėjo naudoti „Git Flow“ sistemą. Kiekvienam funkcionalumui buvo kuriama atskira šaka, kuri vėliau būdavo sujungiama su „develop“ šaka, o galiausiai – su „main“.

Testavimas: Iš pradžių testavimo gebėjimo lygis svyravo tarp 1 ir 2, kadangi testavimas dažniausiai būdavo rankinis ir nebuvo dokumentuojamas. Vėliau šis lygis pakilo iki 2–3, nes buvo pradėtas naudoti integracinis, E2E ir reikalavimais grįstas testavimas, kuris buvo dokumentuojamas „Zephyr“ įrankyje.

Tęstinis integravimas: Anksčiau tęstinis integravimas iš viso nebuvo taikomas (gebėjimo lygis 1), tačiau vėliau jis buvo įdiegtas testavimui ir sistemos „build‘inimui“, todėl gebėjimo lygis pakilo iki 2.
