---
title: "Mano IP adresas: kaip sužinoti savo IPv4 ir IPv6 adresą"
description: "Kaip greitai patikrinti, koks mano IP adresas naršyklėje, Windows, macOS, Android ir iPhone įrenginiuose, kuo skiriasi IPv4 nuo IPv6 ir ką daryti dėl CGNAT."
author: "Tommy P"
publishedAt: 2026-12-21T08:00:00.000Z
tags: ["IP adresas", "IPv4", "IPv6", "tinklo nustatymai"]
localAngle: "Lietuvoje fiksuotojo ryšio tiekėjai, tokie kaip Telia, Cgates ar Init, namų klientams dažniausiai skiria dinaminį IPv4 adresą, o mobiliojo ryšio tinkluose Tele2, Bitė ir Telia dažnai naudoja CGNAT, todėl naršyklėje matomas išorinis adresas skiriasi nuo to, kurį rodo pats telefonas ar maršrutizatorius."
draft: false
---

Klausimas „koks mano IP“ dažniausiai iškyla ne iš smalsumo, o tada, kai reikia išspręsti konkrečią problemą. Galbūt konfigūruojate namų maršrutizatorių, jungiatės prie nuotolinio darbo serverio, prašote IT skyriaus įtraukti jus į leidžiamų adresų sąrašą arba bandote suprasti, kodėl svetainė staiga prašo papildomo patvirtinimo.

Nors pats patikrinimas trunka kelias sekundes, daugelį žmonių suklaidina viena paprasta detalė: kiekvienas prie namų Wi-Fi prijungtas įrenginys vienu metu turi bent du skirtingus adresus. Vieną mato visas išorinis internetas, o kitą – tik jūsų namų maršrutizatorius ir kiti tame pačiame tinkle esantys įrenginiai.

Šiame gide žingsnis po žingsnio paaiškiname, kaip greičiausiai patikrinti išorinį ir vidinį IP adresą kompiuteryje, telefone bei maršrutizatoriuje, kuo skiriasi IPv4 adresas nuo IPv6 ir kodėl skaičiai kartais nesutampa. Jei norite gilesnio teorinio paaiškinimo apie pačią tinklo architektūrą, pradėkite nuo mūsų [išsamaus gido apie vidinį ir išorinį IP adresą](/it-naujienos/ip-adresas-kas-tai-vidinis-ir-isorinis).

## Greičiausias būdas: kaip sužinoti išorinį IP naršyklėje

Jei jums reikia viešojo adreso, kurį mato svetainės, žaidimų serveriai ar įmonės užkarda, jokių komandų ar nustatymų atidaryti nereikia. Pakanka atsidaryti patikrinimo puslapį naršyklėje, pavyzdžiui, [pagrindiniame mip.lt puslapyje](/), ir rezultatas pasirodys akimirksniu.

Toks patikrinimas veikia paprastu principu: jūsų naršyklė išsiunčia užklausą serveriui, o serveris grąžina tą adresą, iš kurio užklausa atėjo. Tai yra jūsų išorinis interneto IP adresas, kurį tuo metu jums priskyrė interneto tiekėjas arba įjungtas VPN serveris.

Svarbu prisiminti vieną niuansą: jei naršyklėje ar kompiuteryje veikia VPN, tarpinis serveris (proxy) arba „iCloud Private Relay“, puslapis parodys ne jūsų tikrąjį tiekėjo adresą, o VPN mazgo adresą. Norėdami sužinoti tikrąjį namų ar mobiliojo ryšio adresą, prieš tikrindami laikinai išjunkite VPN.

## Koks mano IP adresas Windows kompiuteryje

Windows sistemoje matysite vidinį (lokalų) kompiuterio adresą namų tinkle. Jis praverčia prijungiant tinklinį spausdintuvą, dalinantis failais tarp dviejų kompiuterių ar nukreipiant prievadus (port forwarding) maršrutizatoriuje.

Paprasčiausias būdas Windows 10 ir Windows 11 sistemose – per grafinius nustatymus. Atidarykite „Settings“ (Nustatymai), eikite į „Network & internet“ (Tinklas ir internetas), tada pasirinkite aktyvų ryšį („Wi-Fi“ arba „Ethernet“) ir spustelėkite „Properties“ (Ypatybės).

Slinkite žemyn iki eilutės „IPv4 address“ – tai ir bus jūsų kompiuterio vidinis adresas, dažniausiai prasidedantis skaičiais 192.168.x.x arba 10.0.x.x. Šalia rasite ir IPv6 adresą, jei jūsų tinklas jį palaiko.

Jei dirbate greičiau klaviatūra, paspauskite Win + R, įrašykite `cmd` ir paspauskite Enter. Atsidariusiame juodame lange įveskite komandą `ipconfig` ir pažiūrėkite į skiltį „Wireless LAN adapter Wi-Fi“ arba „Ethernet adapter“. Ten eilutė „IPv4 Address“ parodys kompiuterio adresą, o „Default Gateway“ – jūsų maršrutizatoriaus adresą.

## Kaip patikrinti IP adresą macOS ir Linux įrenginiuose

Mac kompiuteryje vidinį adresą rasite per kelis paspaudimus. Atidarykite „System Settings“ (Sistemos nustatymai), kairėje pasirinkite „Network“ (Tinklas), spustelėkite aktyvų Wi-Fi arba laidinį ryšį ir paspauskite mygtuką „Details“ (Išsamiau).

Skiltyje „TCP/IP“ iškart pamatysite laukelį „IP address“ bei maršrutizatoriaus adresą („Router“). Jei mėgstate terminalą, atsidarykite „Terminal“ ir įveskite `ipconfig getifaddr en0` (Wi-Fi ryšiui) arba `ipconfig getifaddr en1`.

Linux sistemose (Ubuntu, Fedora, Mint ir kt.) greičiausia komanda terminale yra `ip -br addr`, kuri vienoje tvarkingoje lentelėje parodo visas tinklo sąsajas ir jų IPv4 bei IPv6 adresus. Grafiniuose nustatymuose adresą rasite spustelėję tinklo piktogramą viršutiniame kampe ir atidarę aktyvaus ryšio informaciją.

## Kaip sužinoti IP adresą Android telefone ir iPhone

Telefone principas toks pat: sistemos nustatymuose rasite vidinį tinklo adresą, o išorinį – atsidarę naršyklę.

iPhone įrenginyje eikite į „Settings“ (Nustatymai), pasirinkite „Wi-Fi“ ir spustelėkite mėlyną „i“ piktogramą šalia prijungto tinklo pavadinimo. Skiltyje „IPV4 ADDRESS“ eilutė „IP Address“ rodys jūsų telefono vidinį adresą, o „Router“ – namų maršrutizatoriaus adresą.

Android telefonuose kelias gali šiek tiek skirtis priklausomai nuo gamintojo (Samsung, Xiaomi, Google Pixel), tačiau logika ta pati. Atidarykite „Nustatymai“ -> „Tinklas ir internetas“ (arba „Ryšiai“) -> „Wi-Fi“, spustelėkite aktyvaus tinklo krumpliaratį ir išskleiskite skiltį „Išplėstiniai“ arba „Peržiūrėti daugiau“.

Jei tuo metu naudojate tik mobilųjį 4G ar 5G ryšį be Wi-Fi, telefono skiltyje „Apie telefoną“ -> „Būsena“ matomas IP adresas dažniausiai bus operatoriaus vidinio tinklo adresas, o ne viešasis. Tikrąjį viešąjį adresą, kurį mato svetainės, visada tikrinkite per naršyklę.

## IPv4 adresas ir IPv6: kodėl kartais matote du skirtingus užrašus

Tikrindami savo duomenis galite pastebėti, kad viena priemonė rodo trumpą keturių skaičių seką, o kita – ilgą raidžių ir skaičių grandinę su dvitaškiais. Tai dvi skirtingos interneto protokolo kartos: IPv4 ir IPv6.

Tradicinis IPv4 adresas sudarytas iš keturių skaičių nuo 0 iki 255, atskirtų taškais, pavyzdžiui, `85.206.14.22`. Ši sistema leidžia sukurti apie 4,3 milijardo unikalių adresų, todėl pasauliui jų seniai nebeužtenka, ir tiekėjai priversti tą patį viešąjį adresą dalinti keliems klientams arba naudoti adresų vertimą (NAT).

IPv6 adresas atrodo maždaug taip: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`. Jis naudoja šešioliktainę sistemą ir suteikia praktiškai neišsemiamą adresų kiekį, todėl kiekvienas įrenginys gali turėti savo unikalų pasaulinį adresą be tarpinio dalinimosi.

Šiandien dauguma Lietuvos fiksuotojo ryšio ir mobiliojo ryšio tinklų veikia dvigubu režimu (dual-stack) arba palaipsniui diegia IPv6. Jei viena svetainė palaiko IPv6, ji matys ilgąjį adresą, o kita, dirbanti tik su IPv4, parodys trumpąjį. Tai visiškai normalu ir nereiškia jokio gedimo.

## Kodėl naršyklėje ir maršrutizatoriuje rodomi IP adresai nesutampa

Tai vienas dažniausių nesusipratimų, su kuriuo susiduria namų serverių, vaizdo stebėjimo kamerų ar žaidimų serverių savininkai. Prisijungiate prie maršrutizatoriaus valdymo skydelio, matote vieną WAN adresą, o naršyklėje – visai kitą.

Dažniausia priežastis – tiekėjo pusėje veikiantis CGNAT (Carrier-Grade NAT). Kad sutaupytų brangių IPv4 adresų, interneto tiekėjas sujungia keliasdešimt ar kelis šimtus vartotojų už vieno bendro išorinio adreso. Tada jūsų maršrutizatorius gauna tarpinį adresą iš specialaus `100.64.0.0/10` ruožo (pavyzdžiui, `100.72.x.x`), o išorinis pasaulis mato bendrą tiekėjo šliuzo adresą.

Antra dažna priežastis – dvigubas NAT namuose. Taip nutinka, kai interneto tiekėjo optinis modemas (ONT) jau veikia kaip maršrutizatorius, o už jo prijungiate dar vieną savo Wi-Fi maršrutizatorių. Tuomet antrasis įrenginys kaip savo WAN adresą mato pirmojo maršrutizatoriaus vidinį adresą (pavyzdžiui, `192.168.1.2`).

Jei dėl CGNAT negalite nuotoliniu būdu pasiekti namų kamerų ar NAS saugyklos, prievadų nukreipimas maršrutizatoriuje nepadės. Tokiu atveju reikia kreiptis į tiekėją dėl atskiro išorinio (dažnai statinio) IPv4 adreso arba naudoti šiuolaikinius sprendimus, tokius kaip Tailscale, WireGuard per tarpinį serverį arba IPv6.

## Dinaminis ir statinis interneto IP adresas: kas keičiasi

Dauguma namų interneto planų Lietuvoje suteikia dinaminį adresą. Tai reiškia, kad jūsų interneto IP adresas nėra pririštas prie jūsų visam laikui – jis gali pasikeisti perkrovus maršrutizatorių, po ilgesnio elektros dingimo arba pasibaigus tiekėjo nustatytam nuomos laikui.

Kasdieniam naršymui, darbui ar vaizdo skambučiams dinaminis adresas yra netgi patogesnis ir šiek tiek privatesnis, nes ilgainiui kinta. Tiesa, šviesolaidžio tinkluose tas pats dinaminis adresas neretai išlieka nepakitęs savaites ar net mėnesius, jei įranga veikia be pertrūkių.

Statinis IP adresas nesikeičia niekada ir dažniausiai užsakomas kaip papildoma mokama paslauga (paprastai kainuojanti kelis eurus per mėnesį). Jo realiai prireikia tik tada, kai namuose laikote viešai pasiekiamą serverį, jungiatės prie griežtai pagal IP ribojamo darbdavio tinklo arba administruojate vaizdo stebėjimo sistemas be debesijos tarpininkų.

Jei norite, kad jūsų matomas adresas pasikeistų sąmoningai, pavyzdžiui, dėl privatumo ar testavimo, praktiškus būdus aprašėme [straipsnyje apie IP adreso keitimą kompiuteryje ir telefone](/it-naujienos/kaip-pakeisti-ip-adresa-kompiuteryje-ir-telefone).

## Ką galima sužinoti pagal jūsų IP adresą ir ko bijoti nereikia

Pamačius savo IP adresą naršyklėje, dažnai kyla nerimas dėl saugumo: ar kas nors gali pagal šiuos skaičius sužinoti mano tikslų namų adresą arba įsilaužti į kompiuterį?

Trumpas atsakymas – vien tik IP adresas neatskleidžia jūsų vardo, pavardės, gatvės ar buto numerio. Viešos geolokacijos duomenų bazės paprastai parodo tik šalį, apytikslį miestą (dažnai didesnį regiono centrą, pavyzdžiui, Vilnių ar Kauną, net jei gyvenate rajone) ir interneto tiekėjo pavadinimą.

Tiesa, išorinis IP adresas gali būti naudingas piktavaliams, jei jūsų maršrutizatoriuje atverti nesaugūs prievadai, neįdiegti programinės įrangos atnaujinimai arba naudojate gamyklinius administratoriaus slaptažodžius. Pats adresas nėra paslaptis – kiekviena jūsų aplankyta svetainė jį mato automatiškai – tačiau tinklo higieną palaikyti būtina.

Pakanka laikytis trijų pagrindinių taisyklių: reguliariai atnaujinti maršrutizatoriaus programinę įrangą, išjungti nuotolinį valdymą iš išorinio tinklo (WAN management) ir neatverti prievadų, kurių iš tikrųjų nenaudojate.

## Trumpa atmintinė: kokį būdą pasirinkti

Jei reikia pasakyti savo adresą IT administratoriui, kad jus įleistų į įmonės sistemą, arba patikrinti, ar tikrai veikia VPN – atsidarykite naršyklėje išorinio IP patikrinimo puslapį.

Jei jungiate spausdintuvą, konfigūruojate namų maršrutizatorių arba norite sužinoti konkretaus kompiuterio adresą vietiniame tinkle – naudokite Windows `ipconfig`, macOS tinklo nustatymus arba Android/iPhone Wi-Fi informaciją.

O jei pastebite, kad maršrutizatoriaus rodomas WAN adresas prasideda `100.64–100.127` ir nesutampa su naršyklės rodomu adresu, žinokite, kad esate už tiekėjo CGNAT ir viešai prieigai iš išorės prireiks atskiro adreso arba tuneliavimo sprendimo.
