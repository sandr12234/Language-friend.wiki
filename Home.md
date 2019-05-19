## Welcome to the Language-friend wiki!

## **"Grupa Nr.6" sastāvs**
Sandris Ružāns - Programmētājs

Inga Mukāne - Prezentācijas un Github

Agnese Gūtmane - Prezentēšana

Druvis Tulišs - Github

Mārtiņš Rozītis - Programmētājs

Rinalds Štauers - Programmētājs

## **Aplikācijas nosaukums**
Language-friend

## **Projekta mērķis**
Izraisīt cilvēkiem interesi mācīties svešvalodu, komunicējot ar cilvēkiem, kuriem tā valoda ir dzimtā.

## **Kā tas tiks īstenots**
Language Friend ir aplikācija, kas ļauj lietotājiem apvienoties grupas čatos, lai uzlabotu savas iemaņas izvēlētajā valodā. Language Friend darbojās uz Telegram API&TDLib un BOT API, kas ir bezmaksas open source API (Application Programming Interface), ko izstrādāja Telegram FZ LLC.

## **Video prezentācija**
https://failiem.lv/u/k683ftn8

## **Telegram API & TDLib**

Telegram API & TDLib (Telegram Database Library), tika izmantots lai izveidot klientu aplikācijai, kura ir izvietota Telegramm serveros. Telegram API atbalsta JSON (JavaScrip Object Notation) datu apmaiņas formāts kurš nodrošina komunnikāciju starp applikāciju un Telegram serveri.

Ziņas, komandas un pieprasijumi tiek nodoti uz Telegram serveriem, kuri  apstrādā šifrēšanu un saziņu ar Telegram API, un tie tiek atgriezti vienkāršākā Bot API interfeisa veidā. Administrātora kommunikācija tiek veikta caur HTTPS-interfeicu, kas tiek atveidots JSON formātā.

JSON formātāta priekšrocība pār citiem formātiem ,kas nodrošina komunikāciju starp web-applikāciju un serveri.ir tas ka JSON ir uzskatāms un cilvēkam saprotams formāts.

## **Bot API**

Bots ir speciāls lietotājs kurš kalpo kā lietotāja interfeis Lai izveidotu botu, kas uzsāks komunikāciju ar lietotāju un novirzīs viņu uz grupu, sākumā tika uzģenerēts unikāls identifikātors, jeb Token, caur kuru var piekļūt pie konkrēta bota interfeisiem vai nosūtīt nepredefinētu ziņu konkrētam cilvēkam. Piekļuve interfeisam notiek caur HTTPS vaicājumu:

https://api.telegram.org/bot<token>/<metode>

Lai , piemēram, nosūtītu ziņu čata grupā vai personīgā ziņa var izmantot vaicājumu

https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat id>&text=<text>

Pēc būtības Bots ir automatizēta sistēma, kas apstrāda un atbild uz JSON vaicājumiem. Aprakstāmais bots strādā pēc loģiskā koka principa t.i. visi pieļautie vaicājumi ir iestatiti. Turpmāk ir plānots pieslēgt NLP (Natural Language Processing) moduli, lai pārveidotu botu par pilnvērtīgu čatbotu. 

## **Kāpēc mūsu aplikācija ir distributīvā sistēma?**