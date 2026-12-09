---
title: "Kaip pakeisti IP adresą kompiuteryje ir telefone"
description: "Kaip pakeisti IP adresą Windows 10, Windows 11, Android ir iPhone įrenginiuose, kuo skiriasi vidinis ir išorinis adresas ir kada padeda VPN ar perkrovimas."
author: "Tommy P"
publishedAt: 2026-12-09T08:00:00.000Z
tags: ["IP adresas", "Windows", "Android", "iPhone", "tinklai"]
localAngle: "Lietuvoje dauguma namų interneto ir mobiliojo ryšio klientų gauna dinaminius IP adresus, o mobilieji operatoriai dažnai naudoja bendrus adresus daugeliui klientų. Todėl išorinį IP adresą dažnai galima pakeisti vos perkrovus maršrutizatorių ar įjungus lėktuvo režimą, o vidinį adresą tenka keisti tik tvarkant spausdintuvus, kameras ar žaidimų konsoles."
draft: false
---

Prašymas „pakeiskite IP adresą“ gali reikšti du visiškai skirtingus dalykus. Kartais to prašo IT specialistas, kuris tvarko tinklo spausdintuvą. Kartais žmogus tiesiog nori, kad svetainė jį matytų kitaip.

Prieš spaudžiant bet kokius mygtukus, verta suprasti, kurį adresą norite keisti. Nuo to priklauso, ar užteks dviejų paspaudimų telefone, ar reikės maršrutizatoriaus nustatymų, VPN ar skambučio operatoriui.

Šiame gide aprašome visus įprastus būdus: Windows 10 ir Windows 11 kompiuteriuose, Android ir iPhone telefonuose bei namų tinkle.

## Vidinis ar išorinis: ką iš tikrųjų keičiate

Kiekvienas įrenginys namų tinkle turi vidinį IP adresą, dažniausiai panašų į 192.168.1.15. Jį išdalija jūsų maršrutizatorius, ir jis matomas tik namų tinkle.

Išorinį, arba viešąjį, adresą jūsų tinklui suteikia interneto tiekėjas. Būtent jį mato svetainės, bankai ir žaidimų serveriai. Visi namų įrenginiai paprastai naudoja tą patį išorinį adresą.

Plačiau apie šį skirtumą rašėme straipsnyje [IP adresas: kas tai ir kuo skiriasi vidinis nuo išorinio](/it-naujienos/ip-adresas-kas-tai-vidinis-ir-isorinis). Trumpai: pakeitus vidinį adresą kompiuteryje, internetas jūsų kitaip nepamatys.

Prieš ir po pakeitimo pravartu pasitikrinti rezultatą. Išorinį adresą iškart parodo [mip.lt pagrindinis puslapis](/), o vidinį rasite pačiame įrenginyje, kaip aprašyta toliau.

## Kaip sužinoti dabartinį IP adresą kompiuteryje ir telefone

Prieš keičiant adresą, užsirašykite dabartinį. Jei kas nors nepavyks, žinosite, į kokius nustatymus grįžti.

„Windows“ kompiuteryje atidarykite komandinę eilutę ir įveskite `ipconfig`. Eilutėje „IPv4 Address“ matysite vidinį adresą, o „Default Gateway“ – maršrutizatoriaus adresą. Abu jų prireiks rankiniams nustatymams.

„macOS“ adresą rasite sistemos nustatymų skiltyje „Tinklas“, pasirinkę aktyvų ryšį. „Linux“ terminale tą pačią informaciją parodo komanda `ip addr`.

Telefone IP adresas matomas prijungto „Wi-Fi“ tinklo detalėse: „Android“ jį rodo tinklo informacijoje, o „iPhone“ – paspaudus „i“ ženkliuką šalia tinklo pavadinimo.

Pastebėsite, kad šalia įprasto IPv4 adreso kartais rodomas ir ilgas IPv6 adresas su dvitaškiais. Tai normalu: daugelis tinklų šiandien veikia abiem protokolais, o šiame gide kalbame apie IPv4 nustatymus, kurių namuose prireikia dažniausiai.

## Kada IP adresą verta keisti

Vidinį adresą dažniausiai keičia tie, kurie nori, kad tam tikras įrenginys visada turėtų tą patį numerį. Tai patogu tinklo spausdintuvui, NAS saugyklai, vaizdo kamerai ar žaidimų konsolei, kuriai atidaromi prievadai.

Kartais vidinį adresą tenka keisti dėl konflikto. Jei du įrenginiai gauna tą patį adresą, vienas jų praranda ryšį, o Windows praneša apie IP adresų konfliktą.

Išorinį adresą žmonės dažniausiai nori pakeisti, kai svetainė laikinai užblokavo prisijungimą po kelių nesėkmingų bandymų, kai rodomas ne tos šalies turinys ar kai paprasčiausiai nenori, kad lankomos svetainės matytų tikrąjį adresą.

Svarbu žinoti ir ribas. Naujas IP adresas neištrina slapukų, neatjungia jūsų nuo „Google“ ar „Facebook“ paskyros ir nepadaro jūsų anonimišku. Svetainės jus atpažįsta ir kitais būdais.

Taip pat verta prisiminti, kad vieta pagal IP adresą visada apytikslė. Ji dažnai rodo tiekėjo įrangos miestą, o ne jūsų namus, todėl dėl „neteisingo miesto“ adreso keisti dažniausiai nereikia.

## Kaip pakeisti IP adresą Windows 10 ir Windows 11

Paprasčiausias būdas gauti naują vidinį adresą yra paprašyti maršrutizatoriaus jį išduoti iš naujo. Atidarykite komandinę eilutę ir įveskite dvi komandas paeiliui: `ipconfig /release` ir `ipconfig /renew`.

Pirmoji komanda atsisako dabartinio adreso, antroji paprašo naujo. Dažnai maršrutizatorius grąžina tą patį adresą, nes jį prisimena, bet konflikto atveju šis žingsnis paprastai išsprendžia problemą.

Jei norite nustatyti konkretų adresą rankiniu būdu, „Windows 10“ eikite į Parametrus (Settings), tada „Tinklas ir internetas“ (Network & Internet). Pasirinkite „Wi-Fi“ arba „Ethernet“, atsidarykite savo ryšio ypatybes ir prie „IP priskyrimas“ (IP assignment) spauskite „Redaguoti“ (Edit).

Ten vietoj automatinio režimo (DHCP) pasirinkite rankinį (Manual), įjunkite IPv4 ir įrašykite adresą, potinklio kaukę, numatytąjį šliuzą ir DNS serverį. Meniu pavadinimai lietuviškoje sistemoje gali šiek tiek skirtis.

„Windows 11“ kelias beveik toks pat: Parametrai, „Tinklas ir internetas“, tada jūsų „Wi-Fi“ ar „Ethernet“ ryšys. Prie „IP priskyrimas“ spauskite „Redaguoti“ ir pasirinkite rankinį režimą.

Primename, kad „Microsoft“ „Windows 10“ palaikymą oficialiai nutraukė 2025 m. spalio 14 d. Kompiuteris veiks toliau, tačiau įprasti saugumo atnaujinimai nebeateina, todėl tinklo nustatymus keisti verta atsargiai.

## Kokius skaičius įrašyti rankiniu būdu

Rankinis adresas turi būti iš to paties intervalo kaip ir jūsų tinklas. Jei maršrutizatorius turi adresą 192.168.1.1, kompiuteriui galite parinkti, pavyzdžiui, 192.168.1.50.

Potinklio kaukė namų tinkluose beveik visada yra 255.255.255.0, o numatytasis šliuzas yra paties maršrutizatoriaus adresas. DNS laukelyje galite įrašyti maršrutizatoriaus adresą arba viešąjį DNS serverį.

Didžiausia klaida yra parinkti adresą, kurį maršrutizatorius jau dalija kitiems įrenginiams. Tada konfliktas tik pasikartos. Todėl rinkitės adresą už DHCP intervalo ribų, jį rasite maršrutizatoriaus nustatymuose.

Dar patogiau tą patį rezultatą pasiekti pačiame maršrutizatoriuje. Daugelis jų leidžia „rezervuoti“ adresą konkrečiam įrenginiui pagal jo MAC adresą. Tada įrenginys lieka automatiniame režime, bet visada gauna tą patį numerį.

## IP adresas telefone: Android ir iPhone

Telefono IP adresas „Wi-Fi“ tinkle keičiamas panašiai kaip kompiuterio. Mobiliuoju internetu vidinio adreso rankiniu būdu nustatyti negalima, jį visada skiria operatorius.

„Android“ telefone atidarykite Nustatymus, tada „Wi-Fi“ ir paspauskite ant prijungto tinklo ar krumpliaračio piktogramos. Išplėstiniuose nustatymuose rasite „IP nustatymai“: vietoj DHCP pasirinkite „Statinis“ ir įveskite adresą, šliuzą bei DNS.

Meniu išdėstymas priklauso nuo gamintojo. „Samsung“, „Xiaomi“ ir „Google Pixel“ telefonuose ta pati parinktis gali būti vis kitoje vietoje, bet beveik visada ji slepiasi konkretaus „Wi-Fi“ tinklo nustatymuose.

„iPhone“ eikite į Nustatymus, tada „Wi-Fi“ ir paspauskite „i“ ženkliuką šalia tinklo pavadinimo. Skiltyje „Konfigūruoti IP“ (Configure IP) pasirinkite „Rankiniu būdu“ (Manual) ir užpildykite laukus.

Ten pat rasite ir dvi naudingas privatumo parinktis. „Ribot IP adreso sekimą“ (Limit IP Address Tracking) paslepia jūsų IP adresą nuo žinomų sekiklių „Mail“ ir „Safari“ programose, o mokamą „iCloud+“ turintiems „Private Relay“ slepia adresą naršant per „Safari“.

## Kaip pakeisti išorinį IP adresą

Paprasčiausias būdas namuose yra kelioms minutėms išjungti maršrutizatorių ir vėl jį įjungti. Daugelis tiekėjų namų klientams skiria dinaminius adresus, todėl po perkrovimo dažnai gausite naują. Garantijos tačiau nėra: kai kurie tiekėjai tą patį adresą išlaiko ilgai.

Jei po trumpo perkrovimo adresas nepasikeitė, pabandykite maršrutizatorių palikti išjungtą ilgiau, pavyzdžiui, valandai ar per naktį. Kai kurie tiekėjai adresą susieja su įrenginiu tam tikram laikui ir naują išduoda tik tam laikui pasibaigus.

Telefone išorinį adresą pakeisti dar lengviau. Įjunkite lėktuvo režimą, palaukite kelias sekundes ir išjunkite. Mobilusis operatorius dažnai suteikia naują adresą, o kadangi juo vienu metu gali naudotis daug klientų, jis nedaug ką pasako apie jus asmeniškai.

Jei norite pasirinkti, kurios šalies adresu naršote, reikės VPN. Jis nukreipia srautą per tolimą serverį, todėl svetainės mato serverio, o ne jūsų adresą. Kaip VPN susitvarkyti telefone, aprašėme gide apie [VPN telefone: Android ir iPhone nustatymai](/it-naujienos/vpn-telefone-android-ir-iphone-nustatymai).

Tor naršyklė veikia panašiai, tik srautas keliauja per kelis atsitiktinius mazgus. Ji gerokai lėtesnė, o dalis svetainių Tor lankytojams rodo papildomus patikrinimus arba visai jų neįleidžia.

Atvirkštinis atvejis: jei jums reikia, kad išorinis adresas niekada nesikeistų, pavyzdžiui, namų serveriui ar darbo prieigai, kreipkitės į interneto tiekėją. Fiksuotas viešas IP adresas paprastai užsakomas kaip papildoma, dažnai mokama paslauga.

## Dažniausios klaidos ir kaip jų išvengti

Įrašėte rankinį adresą, o internetas dingo? Dažniausiai kaltas neteisingas šliuzas ar tuščias DNS laukelis. Grąžinkite automatinį režimą ir patikrinkite, ar ryšys atsistato.

Kita dažna klaida yra rankinio adreso palikimas nešiojamame kompiuteryje. Namų tinkle viskas veikia, bet kavinėje ar biure, kur tinklo intervalas kitas, prisijungti nebepavyksta. Todėl rankinius nustatymus geriau taikyti tik tam įrenginiui, kuris niekur nekeliauja.

Pakeitę adresą, visada pasitikrinkite rezultatą. Atidarykite pagrindinį mip.lt puslapį ir palyginkite rodomą adresą su ankstesniu. Jei jis nepasikeitė, vadinasi, pakeitėte tik vidinį adresą arba tiekėjas jums išlaikė tą patį.

## Ar keisti IP adresą legalu

Keisti savo įrenginio IP adresą ar naudotis VPN Lietuvoje yra teisėta. Tai įprastas tinklo administravimo ir privatumo apsaugos veiksmas.

Tačiau naujas adresas nekeičia atsakomybės. Jei svetainė draudžia apeiti blokavimą ar regioninius apribojimus, tai yra jos taisyklių klausimas, o neteisėtiems veiksmams IP pakeitimas nesuteikia jokios apsaugos.

Dažniausiai pakanka paprastų žingsnių: vidiniam adresui užtenka rezervacijos maršrutizatoriuje, išoriniam – perkrovimo, lėktuvo režimo arba patikimo VPN. Svarbiausia žinoti, kurį adresą keičiate, ir po pakeitimo pasitikrinti, ar pavyko.
