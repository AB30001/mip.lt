---
title: "FortiClient VPN ir Cisco AnyConnect: kaip jungtis prie darbo"
description: "Kuo skiriasi FortiClient VPN ir Cisco AnyConnect (Cisco Secure Client), kaip juos įdiegti ir ką daryti, kai darbo VPN neprisijungia."
author: "Tommy P"
publishedAt: 2026-12-08T08:00:00.000Z
tags: ["VPN", "FortiClient", "Cisco AnyConnect", "nuotolinis darbas", "kibernetinis saugumas"]
localAngle: "Lietuvoje daug įmonių, bankų, savivaldybių ir universitetų darbuotojams iš namų leidžia jungtis tik per įmonės VPN. Dažniausiai IT skyrius duoda vieną iš dviejų programų: FortiClient VPN arba Cisco AnyConnect, todėl verta žinoti, kaip jos veikia ir kur dažniausiai užstringama."
draft: false
---

Pirmą darbo dieną iš namų IT skyrius dažnai atsiunčia trumpą laišką: įdiekite FortiClient VPN arba Cisco AnyConnect, įveskite serverio adresą ir prisijunkite. Daugeliui tai tampa pirma pažintimi su darbo VPN.

Programos atrodo paprastos, bet už jų slypi kitokia logika nei už vartotojiškų VPN, kuriuos matote reklamose. Šiame gide paaiškiname, kam skirti šie klientai, kuo jie skiriasi ir ką daryti, kai prisijungti nepavyksta.

## Kuo darbo VPN skiriasi nuo įprasto VPN

VPN yra trumpinys iš angliško virtual private network, liet. virtualus privatus tinklas. Jis sukuria šifruotą tunelį tarp jūsų įrenginio ir kito tinklo, o pakeliui esantys tinklai mato tik užšifruotą srautą.

Vartotojiškas VPN, apie kurį plačiau rašėme straipsnyje [kas yra VPN ir kada jo tikrai reikia](/it-naujienos/kas-yra-vpn-ir-kada-jo-tikrai-reikia), dažniausiai slepia jūsų naršymą ir keičia matomą šalį. Darbo VPN tikslas kitas: įleisti jus į įmonės vidinį tinklą taip, lyg sėdėtumėte biure.

Per jį pasiekiami vidiniai serveriai, bendri diskai, buhalterinė programa ar intranetas, kurie iš viešo interneto nematomi. Todėl jungiamasi ne prie bet kurio serverio pasaulyje, o prie konkretaus jūsų organizacijos įrenginio.

Tas įrenginys dažniausiai yra užkarda. FortiClient jungiasi prie Fortinet FortiGate užkardų, o Cisco klientas prie Cisco užkardų ir maršrutizatorių. Programą renkatės ne jūs: ją nulemia, kokią įrangą įmonė pasirinko savo tinklui.

## FortiClient VPN: kas tai ir kur jį gauti

FortiClient yra Fortinet programa, kuri turi kelias versijas. Pilna versija yra licencijuojama ir valdoma centralizuotai, joje būna ir papildomų apsaugos funkcijų. Darbuotojams dažnai pakanka nemokamos versijos, kuri vadinasi FortiClient VPN.

Pagal Fortinet dokumentaciją, nemokamas VPN klientas palaiko pagrindinį IPsec ir SSL VPN ryšį, taip pat SAML prisijungimą per įmonės vieningą paskyrą. Jis neturi centralizuoto valdymo ir oficialios techninės pagalbos, o kai kurių pažangesnių funkcijų jame nėra.

Diegimo programos yra Windows, macOS ir Linux sistemoms, o telefonams FortiClient VPN programėlę rasite Google Play ir App Store parduotuvėse. Atsisiųskite ją tik iš oficialios Fortinet svetainės ar parduotuvės, ne iš atsitiktinių failų dalijimosi puslapių.

Svarbi smulkmena Linux naudotojams: Fortinet nurodo, kad nemokamas Linux klientas nepalaiko IPsec VPN. Jei jūsų įmonė naudoja būtent IPsec, Linux kompiuteryje gali tekti ieškoti kito sprendimo kartu su IT skyriumi.

## Kodėl FortiClient nustatymai pastaruoju metu keitėsi

Ilgą laiką daugelis įmonių naudojo FortiClient SSL VPN tunelio režimą. Nuo FortiOS 7.6.3 versijos Fortinet šį režimą pakeitė IPsec VPN, kurį galima sukonfigūruoti per TCP 443 prievadą, tą patį, kurį naudoja įprastos HTTPS svetainės.

Praktiškai tai reiškia, kad atnaujinus užkardą senas SSL VPN profilis jūsų programoje gali nustoti veikti. IT skyrius tuomet atsiunčia naujus IPsec nustatymus arba paprašo atnaujinti FortiClient programą.

Pokytis susijęs ir su saugumu. SSL VPN sąsajos ne kartą buvo atakų taikiniu: pavyzdžiui, 2024 m. vasarį JAV kibernetinio saugumo agentūra CISA įtraukė FortiOS SSL VPN spragą CVE-2024-21762 į aktyviai išnaudojamų pažeidžiamumų sąrašą.

Todėl jei IT skyrius prašo atnaujinti klientą ar pakeisti ryšio tipą, tai nėra biurokratija. Taip uždaromos spragos, per kurias į įmonės tinklą bandoma patekti iš išorės.

## Cisco AnyConnect, dabar Cisco Secure Client

Cisco AnyConnect daugelis žino iš universitetų ir didelių įmonių. Nuo 5 versijos programa vadinasi Cisco Secure Client, nors ryšio modulis vis dar vadinamas AnyConnect VPN, todėl žmonės dažnai ieško senuoju pavadinimu.

Cisco paskelbė, kad AnyConnect 4.x versijų programinės įrangos priežiūra baigėsi 2024 m. kovo 31 d., tad naujų pataisų jos nebegauna. Jei kompiuteryje vis dar matote seną AnyConnect 4.10 langą, verta paklausti IT skyriaus apie atnaujinimą.

Cisco Secure Client veikia Windows, macOS ir Linux kompiuteriuose, o telefonams yra programėlė Android ir iOS sistemoms. Kompiuterio versiją dažniausiai išplatina pats IT skyrius arba ji atsisiunčiama iš įmonės VPN portalo, nes viešai Cisco ją teikia tik licenciją turintiems klientams.

Ryšiui Cisco klientas naudoja TLS ir DTLS protokolus, o kai kur ir IKEv2. Naudotojui tai nesvarbu, kol viskas veikia, bet pravers, jei IT skyrius paklaus, koks ryšio tipas nustatytas.

## FortiClient VPN ar Cisco AnyConnect: kuo jie skiriasi

Esminis skirtumas paprastas: abu klientai tarnauja tam pačiam tikslui, bet jungiasi prie skirtingų gamintojų įrangos. FortiClient su Cisco užkarda nesusikalbės, ir atvirkščiai, todėl rinktis tarp jų dažniausiai nereikia.

Kasdieniame naudojime jie panašūs. Abu turi lauką serverio adresui, prisijungimo vardo ir slaptažodžio langelius, o daugelyje įmonių dar prašoma patvirtinimo telefone ar vienkartinio kodo.

Skiriasi detalės. FortiClient VPN nemokamą versiją lengva atsisiųsti pačiam, o Cisco klientą dažniau gausite iš įmonės. Cisco klientas taip pat dažnai tikrina įrenginio būklę, pavyzdžiui, ar įjungta antivirusinė programa ir atnaujinta sistema.

Egzistuoja ir atvirojo kodo alternatyva OpenConnect, suderinama su AnyConnect ir kai kuriais Fortinet serveriais. Ją ypač mėgsta Linux naudotojai, bet prieš naudodami pasitikrinkite, ar jūsų organizacija tokį klientą leidžia.

## Kaip prisijungti: žingsniai, kurie tinka abiem

Pirmiausia gaukite iš IT skyriaus tikslų serverio adresą. Jis gali atrodyti kaip vpn.imone.lt arba kaip skaitinis IP adresas, o kartais prie jo nurodomas ir prievado numeris.

Antra, įdiekite programą iš oficialaus šaltinio ir sukurkite naują ryšį. FortiClient atveju pasirinkite ryšio tipą, kurį nurodė IT skyrius, ir įveskite adresą. Cisco klientas dažnai turi tik vieną lauką, į kurį įrašomas serverio adresas.

Trečia, prisijunkite savo darbo paskyra. Jei įmonė naudoja SAML, atsidarys pažįstamas įmonės prisijungimo langas, kuriame patvirtinsite tapatybę telefonu.

Darbo paskyrai reikia stipraus ir unikalaus slaptažodžio, nes ji atveria duris į visą tinklą. Kaip tokį susikurti ir nepamiršti, aprašėme gide apie [stiprų slaptažodį](/it-naujienos/slaptazodis-kaip-susikurti-stipru-ir-nepamirsti).

## Kai VPN neprisijungia: dažniausios priežastys

Dažniausia klaida būna banali: neteisingai įvestas serverio adresas ar pasibaigęs slaptažodis. Prieš rašydami IT skyriui, patikrinkite, ar galite prisijungti prie darbo el. pašto naršyklėje.

Antra dažna priežastis yra tinklas, prie kurio jungiatės. Viešbučių, kavinių ar kai kurių biurų Wi-Fi blokuoja VPN naudojamus prievadus. Pabandykite prisijungti per telefono mobilųjį internetą: jei tada viskas veikia, kaltas tinklas, o ne programa.

Trečia, pasenusi programos versija. Po užkardos atnaujinimo senas klientas gali tiesiog nebesusikalbėti su serveriu, todėl atnaujinimas dažnai išsprendžia problemą be jokių kitų veiksmų.

Ketvirta, du VPN vienu metu. Jei kompiuteryje įjungtas asmeninis VPN, jis gali konfliktuoti su darbo klientu. Išjunkite jį ir bandykite iš naujo.

Jei vis tiek nepavyksta, pravartu žinoti savo išorinį IP adresą, nes IT skyrius gali jo paklausti, kad patikrintų užkardos žurnalus. Kuo jis skiriasi nuo vidinio, paaiškinome straipsnyje apie [IP adresą](/it-naujienos/ip-adresas-kas-tai-vidinis-ir-isorinis).

## Ką darbo VPN mato ir ko nemato

Prisijungus prie darbo VPN, dalis arba visas jūsų srautas keliauja per įmonės tinklą. Tai priklauso nuo nustatymo, kuris vadinamas split tunneling, liet. padalytas tunelis.

Jei jis įjungtas, per įmonę eina tik darbo srautas, o asmeninis naršymas keliauja tiesiogiai. Jei išjungtas, per įmonės užkardą eina viskas, net ir „YouTube“ ar asmeninis el. paštas.

Todėl paprasta taisyklė: kol prijungtas darbo VPN, laikykite kompiuterį darbo įrankiu. Asmeniniams reikalams geriau atsijungti arba naudoti kitą įrenginį.

Taip pat nenaudokite darbo prisijungimo kitiems tikslams ir nesidalykite juo su kolegomis. Kiekvienas ryšys registruojamas, o paskyros dalijimasis daugelyje įmonių laikomas saugumo pažeidimu.

## Darbo VPN telefone

Abu gamintojai turi programėles telefonams, todėl darbo tinklą galima pasiekti ir kelionėje. Vis dėlto daug įmonių telefonu leidžia tik el. paštą ir pokalbius, o VPN palieka kompiuteriams.

Jei telefonu jungiatės prie darbo VPN, nustatymus gaukite iš IT skyriaus, o ne kurkite patys. Kai kur telefonas pirma turi būti užregistruotas įmonės įrenginių valdymo sistemoje, ir tik tada VPN profilis atsiranda automatiškai.

Mobiliajame ryšyje darbo VPN paprastai veikia stabiliau nei viešame Wi-Fi, nes operatorių tinklai rečiau blokuoja reikalingus prievadus. Tačiau užšifruotas tunelis šiek tiek padidina duomenų kiekį ir baterijos sąnaudas.

Baigę darbą atsijunkite. Taip telefonas nesiunčia asmeninio srauto per įmonę, o baterija išsilaiko ilgiau.

## Trumpai

FortiClient VPN ir Cisco AnyConnect, dabar Cisco Secure Client, yra darbo VPN klientai, kurie jungia jus prie įmonės tinklo. Kurią programą naudoti, nusprendžia įmonės įranga, o ne jūs.

Atsisiųskite klientą tik iš oficialaus šaltinio, laikykite jį atnaujintą ir naudokite stiprų slaptažodį su patvirtinimu telefone. Taip nuotolinis darbas bus ir patogus, ir saugus.
