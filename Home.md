Ik heb de website van het Mediacollege Amsterdam getest.

# Lighthouse test :flashlight::house:
Ik heb eerst de Lighthouse test gedaan. Hierbij heb ik eerst de Devtools geopend. Daarna heb ik op Lighthouse geklikt (bovenin). Daarna heb ik de volgende instellingen gebruikt:
<img width="1438" alt="Schermafbeelding 2022-10-24 om 09 56 12" src="https://user-images.githubusercontent.com/112861144/197476544-684655b3-ff77-406a-a020-937dc5269328.png">

Hier is de volgende score uitgekomen:
<img width="1439" alt="Schermafbeelding 2022-10-24 om 09 56 53" src="https://user-images.githubusercontent.com/112861144/197477094-307e49fe-1740-4074-a29e-1159b3c70e8e.png">

De website op de desktop heeft dus een accessibility van 77. Dit kan zeker nog beter.

Bij de test worden de volgende bevindingen gedaan:

### Best practices:
> [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.
<img width="538" alt="Schermafbeelding 2022-10-24 om 10 34 44" src="https://user-images.githubusercontent.com/112861144/197483653-af192e30-0c99-47dc-b7b7-263f3b194f47.png">

_Het document mag de user-scalable="no" in het <meta name="viewport"> -element niet gebruiken omdat het tekstschalen en zoomen uitschakelt, wat essentieel is voor gebruikers met een slecht gezichtsvermogen._
_Om dit op te lossen kun je de parameter user-scalable="no" uit het content-attribuut van het element <meta name="viewport"> verwijderen om zoomen mogelijk te maken. Dit zorgt ervoor dat de variabele voor de maximale schaal niet kleiner is dan 2._

### Contrast:
> Background and foreground colors do not have a sufficient contrast ratio.
<img width="209" alt="Schermafbeelding 2022-10-24 om 10 35 27" src="https://user-images.githubusercontent.com/112861144/197483841-61dd80d3-adcb-44a5-9180-cb6222b5784f.png">
<img width="194" alt="Schermafbeelding 2022-10-24 om 10 35 37" src="https://user-images.githubusercontent.com/112861144/197483847-dc01faa8-7027-4751-938f-c4833bfed08a.png">

_Deze issue betekend dat het contrast tussen de voor-en achtergrond te laag is. Je moet dus de kleuren aanpassen en voor meer contrast zorgen._

### Names and labels:
> Links do not have a discernible name
<img width="496" alt="Schermafbeelding 2022-10-24 om 10 37 28" src="https://user-images.githubusercontent.com/112861144/197484272-6247c94e-146a-4aa6-b930-227530e95bf9.png">
<img width="486" alt="Schermafbeelding 2022-10-24 om 10 37 38" src="https://user-images.githubusercontent.com/112861144/197484275-a34a34e1-b4bc-4044-9d36-84df9cd449c3.png">

_De links hebben geen goede naam die de link omschrijft. Om toegankelijkheidsredenen (vereist voor screenreaders) moeten links een tekst bevatten of een beschrijving hebben in het alt-label attribuut._

### Navigation:
> Heading elements are not in a sequentially-descending order
<img width="537" alt="Schermafbeelding 2022-10-24 om 10 38 20" src="https://user-images.githubusercontent.com/112861144/197484423-60c6f1ca-b5c8-4e40-8960-ea384fc2afb0.png">

_Op de manier hoe de headings nu zijn neergezet wordt navigeren op een webpagina verwarrender gemaakt voor gebruikers. Koppen moeten in een geldige logische volgorde staan, wat betekent dat h1 tot en met h6 element-tags in een opeenvolgend aflopende volgorde moeten staan. Hierdoor kun je makkelijker navigeren. Om dit probleem op te lossen moeten de headings dus op een geldige logische volgorde staan. _

## Samenvatting
De website mag de user-scalable="no" in het <meta name="viewport"> -element niet gebruiken omdat het tekstschalen en zoomen uitschakelt, wat essentieel is voor gebruikers met een slecht gezichtsvermogen. Dit is op te lossen door de parameter user-scalable="no" uit het content-attribuut van het element <meta name="viewport"> te verwijderen. Zo maak je zoomen mogelijk. Dit zorgt ervoor dat de variabele voor de maximale schaal niet kleiner is dan 2. Het contrast tussen de voor-en achtergrond is te laag. De kleuren moeten dus worden aangepast om meer contrast te krijgen. De links hebben geen goede naam die de link omschrijft. Links moeten een tekst of beschrijving bevatten in het alt-label attribuut. Dit moet vanwege toegankelijkheidsredenen (vereist voor screenreaders). Er moet dus een alt-label komen met een duidelijke beschrijving van waar de link naartoe verwijst.

Op de manier hoe de headings nu zijn neergezet wordt navigeren op een webpagina verwarrender gemaakt voor gebruikers. Koppen moeten in een geldige logische volgorde staan, wat betekent dat h1 tot en met h6 element-tags in een opeenvolgend aflopende volgorde moeten staan. Hierdoor kun je makkelijker navigeren. Om dit probleem op te lossen moeten de headings dus op een geldige logische volgorde staan. 

# **Handmatige test :raised_hand:**
## Lighthouse documentation:
### Make your site keyboard accessible-
* Keyboard access fundamentals
* Use semantic HTML for easy keyboard wins
* Control focus with tabindex
* Style focus

### Understand semantics and basic screen reader support
* Semantics and screen readers
* Headings and landmarks
* Labels and text alternatives
* Media accessibility

### Create a design and CSS that supports users with different needs
* Accessible tap targets
* Color and contrast accessibility
* Accessible responsive design
* Content reordering

## A11y documentation:
### Content
### Global code
### Keyboard
### Images
### Headings
### Lists
### Controls
### Tables
### Appearance
### Color contrast
### Mobile and touch

## Keyboard test :musical_keyboard:
Wat mij opvalt is dat je goed door het menu kan gaan met ja tab.  
<img width="375" alt="Schermafbeelding 2022-10-26 om 13 38 42" src="https://user-images.githubusercontent.com/112861144/198016891-dd106b14-a5b1-4bde-af4d-e2216c16ae30.png">

Nadat ik het menu door ben geklikt met mijn tab, zie ik links onderin dat hij door de submenu's heen tabt. Dit is alleen niet in beeld, dus visueel niet zichtbaar.
<br><img width="321" alt="Schermafbeelding 2022-10-26 om 13 40 40" src="https://user-images.githubusercontent.com/112861144/198017270-5105d9a7-16f9-495b-9dee-fc75cbd7d4ea.png">

Nadat hij door alle submenu's is gegaan komt hij wel zichtbaar bij de eerst volgende link waar je op kunt klikken. Het scherm verspringt dan ook naar het punt waar jij je bevind.
<img width="608" alt="Schermafbeelding 2022-10-26 om 13 44 01" src="https://user-images.githubusercontent.com/112861144/198017715-3c1da46e-94b6-490d-a48b-d11a895f7c68.png">
<br>Ook gaat hij daarna netjes door in de footer en de up-button.
Naast de werking is er ook een duidelijke rand zichtbaar die duidelijk maakt waar je je bevind op de website.

# Screenreader test 🔉
De screenreader leest alles op de pagina wel als chronologische volgorde. Echter zijn sommige dingen niet helemaal juist.

Ik ben een aantal ❌**problemen**❌ tegengekomen:

Ongelabelde afbeelding - De screenreader geeft aan dat dit een ongelabelde afbeelding is. Waarsschijnlijk is dit, omdat het niet veel toegevoegde waarde heeft, maar het schept onduidelijkheid als je het plaatje niet kunt zien.
<br><img width="821" alt="Schermafbeelding 2022-10-26 om 14 00 48" src="https://user-images.githubusercontent.com/112861144/198023644-2317d0d0-677a-4759-bcdc-41e3a60a6a19.png">

Hier staat het woordje "link" dit geeft wel aan dat je erop kunt klikken, maar waar ga je dan naartoe?
<br><img width="1221" alt="Schermafbeelding 2022-10-26 om 14 02 21" src="https://user-images.githubusercontent.com/112861144/198024048-30b89a4a-91ac-43ae-8d45-441ce9778228.png">

Hier nog een voorbeeld waarin het woordje link staat, maar wat kun je doen met deze link? Dit is niet duidelijk
<br><img width="678" alt="Schermafbeelding 2022-10-26 om 14 03 08" src="https://user-images.githubusercontent.com/112861144/198024278-5fe9b01e-d608-45fb-af20-ed837ad4470c.png">

Vervolgens heb ik een video bekeken, maar kwam ik niet terug naar de andere pagina. Als ik het kruisje visueel niet kan zien, moet ik op een andere manier de video weg kunnen klikken. Helaas heb ik alles geprobeerd, maar lukte het mij niet om van die pagina af te komen.
<br><img width="1392" alt="Schermafbeelding 2022-10-26 om 14 05 27" src="https://user-images.githubusercontent.com/112861144/198024409-faf09230-6cc0-4fff-81b4-6e4f488cebf4.png">

Ook hier heeft de afbeelding een rare naam. Voor degene die dit luistert  is het totaal niet duidelijk wat er op het plaatje staat.
<br><img width="663" alt="Schermafbeelding 2022-10-26 om 14 10 51" src="https://user-images.githubusercontent.com/112861144/198024671-3a0cf89b-6352-402e-a4e6-f473e0dbd14a.png">

Dezelfde afbeelding is (net zoals de anderen) niet gelabeld.
<br><img width="675" alt="Schermafbeelding 2022-10-26 om 14 11 17" src="https://user-images.githubusercontent.com/112861144/198024851-7e297a1e-773e-4a4e-80be-6134925df330.png">

Ook kwam ik deze verdwaalde rechthoek tegen. Ik vraag me af waarom dit hier is geplaatst?
<br><img width="647" alt="Schermafbeelding 2022-10-26 om 14 11 42" src="https://user-images.githubusercontent.com/112861144/198024952-40d1f1ce-5851-4f1d-9ba9-84b13beabeed.png">

Als je in de footer komt, staan er icoontjes naar hun social media. Ook hier geeft hij alleen het woordje "link" aan en weet je dus niet waar hij naartoe linkt. 
<br><img width="1171" alt="Schermafbeelding 2022-10-26 om 14 33 32" src="https://user-images.githubusercontent.com/112861144/198027149-27fd32eb-54a0-456b-8433-a1228cba74f7.png">

Maar er zijn ook een paar ✨**positieve**✨ punten:
In het menu zijn er ook links naar de verschillende pagina's. Hier staat wel bij naar welke pagina je kan. Dit is erg duidelijk
<br><img width="244" alt="Schermafbeelding 2022-10-26 om 13 59 13" src="https://user-images.githubusercontent.com/112861144/198028991-7b5662bf-dc26-478c-9139-60251072dc01.png">

Ook hier is het _wel_ duidelijk waar de link naartoe gaat.
<br><img width="716" alt="Schermafbeelding 2022-10-26 om 14 12 24" src="https://user-images.githubusercontent.com/112861144/198029356-f5d78a90-7e76-4735-a550-607cb043aa96.png">


# Interactive elements test 🏇🏼 
<img width="785" alt="Schermafbeelding 2022-10-28 om 10 49 48" src="https://user-images.githubusercontent.com/112861144/198546910-1ede724c-5430-4b72-9ee9-875f2d5fcc63.png">
<br> In het menu heb je hover elementen. De woorden worden roze als je eroverheen gaat met je muis.Verder maakt alleen de muis duidelijk dat je erop kunt klikken. Die veranderd namelijk van een pijltje naar een handje.

<img width="420" alt="Schermafbeelding 2022-10-28 om 10 49 57" src="https://user-images.githubusercontent.com/112861144/198547313-c544ac7a-0cc9-4c18-a5fb-66eafe827f76.png">
<br> Ook bij deze afbeelding staat er een tekst die roze word als je eroverheen hovert. Dit maakt ook duidelijk dat je erop kunt klikken.

<img width="365" alt="Schermafbeelding 2022-10-28 om 10 50 03" src="https://user-images.githubusercontent.com/112861144/198547517-50af2bce-c33e-4628-b7f2-caaad46d64f3.png"> <img width="371" alt="Schermafbeelding 2022-10-28 om 10 50 17" src="https://user-images.githubusercontent.com/112861144/198547521-0fd9af5a-1e14-40df-9327-9a1c3a2c5532.png">
<br>Bij dit soort blokjes tekst met een pijltje rechtsonderin verandert het pijltje met het blokje waar het in staat van kleur. Dit geeft ook aan dat je erop kunt klikken. Het is goed dat je dit effect ook krijgt als je op bijvoorbeeld de tekst gaat staan met je muis. Het hele witte vlak is dus klikbaar en niet alleen dat kleine vakje met het pijltje erin.


<img width="387" alt="Schermafbeelding 2022-10-28 om 10 50 25" src="https://user-images.githubusercontent.com/112861144/198547904-dff3aa17-76fe-49f5-8b9f-5af319a390a0.png"> <img width="397" alt="Schermafbeelding 2022-10-28 om 10 50 30" src="https://user-images.githubusercontent.com/112861144/198547911-1e3fac02-ffab-432e-8d35-76b2fe97b98c.png">
<br>Bij de videos die zo zijn vormgegeven met een play-button erin, krijg je ook een andere kleur als je eroverheen gaat met je muis. Nu is het kleurverschil van het vierkantje waar het play-icoon in staat wel heel minimaal, maar doordat de witte tekst ook van kleur verandert maakt dat het wel wat meer duidelijk dat je erop kunt klikken.

<img width="246" alt="Schermafbeelding 2022-10-28 om 10 50 48" src="https://user-images.githubusercontent.com/112861144/198548309-4cbbf6af-0f2f-496b-a7ca-ca1a1157822a.png">
<br> In de footer staan ook icoontjes die roze worden als je eroverheen gaat met je muis. Het is dus wel duidelijk zo dat je erop kunt klikken. Je ziet dit effect alleen pas als je eroverheen gaat. Als je er niet overheen zou gaan zou je alleen kunnen denken dat het klikbaar is omdat het een icoon is. Misschien ook omdat het wat meer transparant is, maar het is niet super duidelijk.

<img width="189" alt="Schermafbeelding 2022-10-28 om 10 51 52" src="https://user-images.githubusercontent.com/112861144/198549004-0ee96551-9474-4c70-85ca-678b28bce3e0.png"> <img width="184" alt="Schermafbeelding 2022-10-28 om 10 51 57" src="https://user-images.githubusercontent.com/112861144/198549005-90c3bf0b-15c2-44e0-9fb6-4f02c041d029.png">
<br> De andere buttons veranderen wel goed van kleur als je met je muis eroverheen gaat. Ook met voldoende contrast.

<img width="235" alt="Schermafbeelding 2022-10-28 om 10 52 14" src="https://user-images.githubusercontent.com/112861144/198549169-e02bcbed-bcfe-4ae9-bc52-e0616bd0488d.png">
<br> De linkjes in de tekst maken duidelijk door middel van een roze kleur en een lijntje onder de tekst dat je erop kunt klikken. Hiervoor hoef je dus niet eerst met je muis eroverheen om te weten dat je erop kunt klikken. 

<img width="347" alt="Schermafbeelding 2022-10-28 om 10 52 21" src="https://user-images.githubusercontent.com/112861144/198549434-6c291250-efbd-4832-ad71-82b199446e82.png">
<br>De kleur veranderd goed, en er is een duidelijk kleurcontrast bij het hoveren. Het is alleen duidelijk dat je erop kunt klikken doordat je ziet dat het een icoon is en er een call to action woordje bij staat. Verder is het niet super goed zichtbaar.

_**<br>Dingen die ❌niet❌ goed werken:**_
<br><img width="340" alt="Schermafbeelding 2022-10-28 om 10 51 04" src="https://user-images.githubusercontent.com/112861144/198548785-1fa8f56c-4b9c-4632-9392-f25dd8af4e9a.png">
<br> In deze filter sectie verandert er niks als je eroverheen gaat met je muis. Alleen de vorm van je muis veranderd van een pijl naar een handje. Wat mij betreft te weinig verschil.

<img width="525" alt="Schermafbeelding 2022-10-28 om 10 53 00" src="https://user-images.githubusercontent.com/112861144/198549751-19e6ec8b-61e9-4ab6-9719-03ec5a16f3d5.png">
<br>Het is wel heel goed dat ze de tekst roze hebben gemaakt om duidelijk te maken dat je erop kunt klikken, maar waarom hier geen lijntje eronder? Dit is inconsistent.

# Headings and landmarks test 🗣️ 
Hoofdmenu wordt niet gezien als hoofdmenu, maar gewoon als menu.

<img width="634" alt="Schermafbeelding 2022-10-29 om 12 29 37" src="https://user-images.githubusercontent.com/112861144/198826735-80119ae3-1e6c-418e-a188-6577a4c440e4.png">
<br> Dit is een H1. goed voorgelezen door de screenreader

<img width="1440" alt="Schermafbeelding 2022-10-29 om 12 30 13" src="https://user-images.githubusercontent.com/112861144/198826866-bfa36e4f-7b94-4152-a842-58204d124ca5.png"> <img width="1200" alt="Schermafbeelding 2022-10-29 om 12 35 47" src="https://user-images.githubusercontent.com/112861144/198826870-0365076a-affb-417f-883a-522e96bda3b4.png">
<img width="605" alt="Schermafbeelding 2022-10-29 om 12 30 25" src="https://user-images.githubusercontent.com/112861144/198826868-9e94353a-4981-4390-ae63-4737d30b08e1.png"> <img width="1206" alt="Schermafbeelding 2022-10-29 om 12 32 33" src="https://user-images.githubusercontent.com/112861144/198826869-9933cd2d-a3c3-45ae-926f-7fbf79db3a21.png">
<br> eigenlijk zijn alle andere headings een H3




