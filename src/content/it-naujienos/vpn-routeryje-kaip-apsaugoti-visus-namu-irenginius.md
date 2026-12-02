---
title: "VPN routeryje: kaip apsaugoti visus namų įrenginius vienu metu"
description: "Kada verta VPN įjungti pačiame routeryje, kurie maršrutizatoriai tai palaiko, kuo skiriasi WireGuard, OpenVPN ir IPsec ir kiek nukenčia greitis."
author: "Tommy P"
publishedAt: 2026-12-02T08:20:00.000Z
tags: ["VPN", "maršrutizatoriai", "tinklo saugumas", "WireGuard", "namų tinklas"]
localAngle: "Lietuvos interneto tiekėjų išnuomojami routeriai dažniausiai skirti paprastam ryšiui ir VPN kliento funkcijos dažnai neturi. Jei norite VPN visiems namų įrenginiams, paprastai tenka už tiekėjo įrangos prijungti savo maršrutizatorių arba perjungti tiekėjo įrenginį į tilto režimą, todėl prieš perkant verta pasiteirauti tiekėjo, ar tai leidžiama."
draft: false
---

Dauguma žmonių VPN įsijungia telefone ar kompiuteryje per programėlę. Tai patogu, kol įrenginių nedaug ir kiekvienas palaiko VPN programas.

Tačiau namuose dažnai yra išmanusis televizorius, žaidimų konsolė, TV priedėlis ar kameros. Daugumoje jų VPN programėlės įdiegti neįmanoma.

Tokiu atveju logiška VPN perkelti vienu lygiu aukščiau, į patį maršrutizatorių. Jei dar nesate tikri, ką VPN apskritai daro, pirmiausia perskaitykite, [kas yra VPN ir kada jo tikrai reikia](/it-naujienos/kas-yra-vpn-ir-kada-jo-tikrai-reikia).

## Kaip veikia VPN routeryje

Įprastai kiekvienas įrenginys pats užmezga šifruotą ryšį su VPN serveriu. Kai VPN įjungtas routeryje, tunelį sukuria tik maršrutizatorius.

Visi prie jo prijungti įrenginiai, tiek per Wi-Fi, tiek laidu, į internetą išeina per tą patį tunelį. Jiems nieko diegti nereikia, jie net nežino, kad VPN veikia.

Išorės svetainės mato ne jūsų tiekėjo suteiktą IP adresą, o VPN serverio adresą. Jūsų interneto tiekėjas mato tik tai, kad routeris siunčia šifruotus duomenis į vieną serverį.

Svarbu nepainioti dviejų funkcijų. VPN klientas routeryje jungiasi prie išorinės VPN paslaugos, o VPN serveris leidžia jums iš kelionės saugiai prisijungti atgal į namų tinklą.

## Kada tai tikrai verta daryti

Pirmas atvejis: įrenginiai be VPN palaikymo. Išmanusis televizorius ar konsolė gali naudotis VPN tik tada, kai jį suteikia routeris.

Antras: daug įrenginių vienu metu. Komercinės VPN paslaugos dažnai riboja, kiek įrenginių galima jungti vienai paskyrai. Routeris paslaugai atrodo kaip vienas įrenginys.

Trečias: norite, kad apsauga veiktų visada. Programėlę telefone lengva pamiršti įjungti, o routeryje VPN veikia nuolat.

Ketvirtas: darbas iš namų ar nedidelis biuras, kur reikia saugaus ryšio su įmonės tinklu. Čia dažnai naudojamas IPsec, apie kurį plačiau žemiau.

## Kada geriau to nedaryti

VPN routeryje nėra universalus sprendimas. Kai visas namų srautas eina per tunelį, kai kurios paslaugos gali elgtis keistai.

Bankų programėlės, vietinės televizijos ar sporto transliacijos kartais blokuoja užsienio IP adresus. Tada jas tenka naudoti išjungus VPN arba leisti joms jungtis aplenkiant tunelį.

Kita problema yra greitis. Jei turite šviesolaidį su gigabito planu, silpnas routeris gali tapti siaurąja vieta, apie tai kalbėsime atskirame skyriuje.

Jei VPN jums reikia tik kartais, pavyzdžiui, viešbučio Wi-Fi tinkle, programėlė telefone ar kompiuteryje bus paprastesnis pasirinkimas.

## Kurie maršrutizatoriai palaiko VPN

Ne kiekvienas interneto routeris turi VPN kliento funkciją. Interneto tiekėjų išnuomota įranga dažniausiai skirta paprastam ryšiui ir tokių nustatymų neturi.

ASUS maršrutizatoriai su naujesne programine įranga turi funkciją VPN Fusion. Joje galima įkelti WireGuard arba OpenVPN konfigūracijos failą ir pasirinkti, kurie įrenginiai jungsis per tunelį, o kurie tiesiogiai.

TP-Link Deco tinklelio sistemose VPN klientas palaikomas daugelyje modelių, pavyzdžiui, X50, X55, XE75 ir naujesnėse BE serijose. WireGuard kai kuriems modeliams atsirado tik su programinės įrangos atnaujinimu, todėl verta pasitikrinti oficialų suderinamumo sąrašą.

Deco atveju VPN nustatomas pagrindiniame mazge, o šis turi veikti belaidžio maršrutizatoriaus režimu. Jei tinklelį naudojate tik kaip prieigos taškus, VPN funkcija neveiks.

Pažengusiems naudotojams tinka atviroji OpenWrt programinė įranga ir MikroTik įrenginiai su RouterOS 7, kurie palaiko WireGuard. Dar vienas variantas yra kompaktiški GL.iNet kelioniniai routeriai, kuriuose VPN klientas įjungiamas keliais paspaudimais.

Jei namuose jau stovi tiekėjo įrenginys, VPN routerį dažniausiai galima prijungti už jo. Tiesa, tada susidaro dvigubas adresų vertimas, kuris kartais trukdo žaidimams ar vaizdo skambučiams.

Švaresnis sprendimas yra tiekėjo įrenginį perjungti į tilto režimą, kad visą maršrutizavimą perimtų jūsų routeris. Ne visi tiekėjai tai leidžia savarankiškai, todėl verta paskambinti į klientų aptarnavimą.

Jei routerį dar tik renkatės, naudingas bus mūsų gidas, [kaip išsirinkti namų maršrutizatorių](/it-naujienos/marsrutizatorius-kaip-issirinkti-namu-routeri).

## WireGuard, OpenVPN ir IPsec: ką rinktis routeriui

Routeryje protokolo pasirinkimas svarbesnis nei kompiuteryje, nes maršrutizatoriaus procesorius kur kas silpnesnis.

WireGuard yra naujausias ir paprasčiausias iš trijų. Jo kodas kompaktiškas, ryšys užmezgamas greitai, o apkrova procesoriui mažesnė. Jei routeris ir VPN paslauga jį palaiko, dažniausiai tai geriausias pasirinkimas.

OpenVPN yra senesnis, bet labai plačiai palaikomas. Jis lankstus ir patikimas, tačiau routeriuose dažnai veikia gerokai lėčiau nei WireGuard.

IPsec yra protokolų rinkinys, kurį dažnai sutiksite įmonių tinkluose. Jis naudojamas sujungti du biurus tarpusavyje arba namų tinklą su darbo tinklu.

Populiariausias jo variantas IKEv2/IPsec integruotas daugelyje operacinių sistemų, todėl kartais nereikia jokios papildomos programėlės. Jei darbdavys duoda IPsec prisijungimo duomenis, pirmiausia pasitikrinkite, ar jūsų routeris palaiko būtent šį protokolą.

## Kiek nukenčia interneto greitis

Šifravimas reikalauja skaičiavimų. Kompiuteryje tai beveik nejaučiama, bet pigaus routerio procesorius gali nespėti apdoroti viso srauto.

Todėl gigabito planas per VPN routerį neretai virsta keliais šimtais megabitų ar dar mažiau. Rezultatas priklauso nuo routerio, protokolo ir pasirinkto serverio atstumo.

Prieš ir po VPN įjungimo verta pasimatuoti greitį. Tai padaryti galite mūsų [interneto greičio teste](/interneto-greicio-testas), o skirtumas iškart parodys, ar routeris susitvarko su apkrova.

Jei greitis krinta per daug, pabandykite WireGuard vietoj OpenVPN, rinkitės artimesnį serverį arba per tunelį leiskite tik tuos įrenginius, kuriems to tikrai reikia.

## Kaip nustatyti VPN routeryje žingsnis po žingsnio

Pirmiausia įsitikinkite, kad jūsų VPN paslauga leidžia naudoti routerį ir suteikia konfigūracijos failus. Daugelis žinomų paslaugų turi atskirus WireGuard ar OpenVPN failų generatorius.

Antra, atnaujinkite routerio programinę įrangą. VPN funkcijos ir naujesni protokolai dažnai atsiranda tik su atnaujinimais.

Trečia, routerio administravimo skydelyje ar programėlėje raskite VPN kliento skiltį. Įkelkite failą, jei reikia, įveskite naudotojo vardą ir slaptažodį, tada įjunkite profilį.

Ketvirta, pasirinkite, kurie įrenginiai jungsis per VPN. Daugelis routerių leidžia tai padaryti pagal įrenginį, todėl banko programėlė telefone gali likti be tunelio.

Galiausiai patikrinkite rezultatą. Atidarykite IP adreso patikrinimo puslapį ir įsitikinkite, kad rodomas VPN serverio, o ne jūsų tiekėjo adresas.

## Kaip patikrinti, ar niekas nenuteka

Pakeistas IP adresas dar nereiškia, kad viskas veikia teisingai. Dažna problema yra DNS užklausos, kurios vis tiek keliauja tiesiai interneto tiekėjui.

Paleiskite DNS nutekėjimo testą iš kelių skirtingų įrenginių. Jei rezultatuose matote savo tiekėjo pavadinimą, routerio VPN nustatymuose ieškokite parinkties naudoti VPN DNS serverius.

Taip pat verta įjungti apsaugą nuo ryšio nutrūkimo, jei routeris ją turi. Tada, VPN serveriui atsijungus, srautas nebus tyliai nukreiptas aplenkiant tunelį.

## VPN serveris namuose: prieiga prie savo tinklo iš kelionės

Kitas naudingas scenarijus yra ne paslėpti savo IP adresą, o saugiai pasiekti namų tinklą būnant kitur. Tam routeryje įjungiamas VPN serveris.

Tada iš kelionės telefonas ar nešiojamas kompiuteris jungiasi tiesiai į jūsų namus. Galite pasiekti tinklo diską, kamerų įrašus ar namų automatikos skydelį neatverdami jų visam internetui.

Papildoma nauda: viešame Wi-Fi tinkle oro uoste ar kavinėje visas srautas iki namų keliauja šifruotas, o į internetą išeina per jūsų namų ryšį.

Tačiau tam reikia, kad namų ryšys turėtų pasiekiamą išorinį IP adresą. Kai kurie tiekėjai, ypač mobiliojo interneto, naudoja bendrą adresą keliems klientams, todėl iš išorės prisijungti neišeis. Kuo skiriasi vidinis ir išorinis adresas, rasite atskirame tekste apie IP adresus mūsų skiltyje.

## Dažniausios klaidos

Pirmoji klaida yra VPN įjungti dviejuose lygiuose vienu metu. Jei routeris jau naudoja tunelį, o kompiuteryje dar veikia VPN programėlė, ryšys gali gerokai sulėtėti ar visai strigti.

Antroji yra pamiršti Wi-Fi tinklelio režimą. Jei pagrindinis mazgas veikia kaip prieigos taškas už tiekėjo routerio, VPN nustatymai jame dažnai tiesiog nepasiekiami.

Trečioji yra senas protokolas. PPTP vis dar kartais siūlomas senesnių routerių nustatymuose, bet jis laikomas nesaugiu ir šiandien jo verta vengti.

Ketvirtoji yra niekada neatnaujinama programinė įranga. Routeris yra įrenginys, per kurį keliauja visas namų srautas, todėl saugumo pataisos jam svarbios ne mažiau nei telefonui.

## Trumpai

VPN routeryje tinka tada, kai norite apsaugoti įrenginius, kurie patys VPN nepalaiko, arba nenorite kiekviename įrenginyje tvarkyti atskirų programėlių.

Prieš pirkdami patikrinkite, ar maršrutizatorius turi VPN klientą ir palaiko WireGuard. Pirmenybę teikite modeliams su stipresniu procesoriumi, jei turite greitą ryšį.

Nustatę viską, pasimatuokite greitį ir paleiskite DNS testą, kad žinotumėte, jog apsauga veikia taip, kaip tikitės.

O jei VPN reikia tik retkarčiais, programėlė telefone ar kompiuteryje vis dar yra paprasčiausias sprendimas.
