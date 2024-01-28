## Analyseren
We zijn met het project begonnen door onze website te verdelen uit componenten. Vervolgens koos iedereen zijn eigen component om die vervolgens te gaan analyseren. Ik analyseerde mijn component doormiddel van een morfologische kaart. Hierin laat ik de opties zien de mijn component beschikt en kies ik uiteindelijk de beste per element uit.

![schets chart 2](https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/60fefef0-44a7-4759-a90f-9cc7c78af9db)

## Ontwerpen

### Breakdown schets

Nu dat ik wist wat mijn component is kon ik verder met het ontwerpen van mijn idee. Bij het ontwerp laat ik zien wat de elementen allemaal zijn en hoe ik ervoor zorg dat ik het responsief maak.

![schets chart](https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/d001893e-84e9-43a1-9587-8650684e22f6)

Ik heb ook de buttons van de rollen component geschets in 3 lagen: html, css en js. Voor het geval mensen geen javascript hebben moet ik hiervoor met een oplossing komen. Omdat dit component erg afhankelijk is van javascript heb ik een manier gevonden om mensen te helpen die hun javascript hebben uitstaan. Namelijk een <noscript> toevoegen die je linkt naar een site die uileg hoe je je javascript weer werkend kan maken.

<img width="865" alt="image" src="https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/3f34722d-cbf5-4550-ba4a-737558c6a36a">

## Bouwen

### 3 Rollen
Om ervoor te zorgen dat als je op een rol klikt je jou rol toegevoegd word onder in de schema moest ik gebruik maken van ++. Dit zorgt er namelijk voor dat als je op een html element klikt er 1 waarde bijkomt:

``` js
count2++;
output2.innerHTML = count2;
```

Om ervoor te zorgen dat de bevestiging melding te voor schijn komt moet ik het eerst een display none geven. Pas als je op een van de rollen klikt geef ik het een display block mee zodat het in je browser te voorschijn komt.

``` js
document.getElementById('text2').style.display = 'flex';
```

Om er dan vervolgens ervoor zorgen dat de bevestiging melding weg gaat moet ik van de functie timout gebruik maken. Dit zorgt er namelijk voor dat het na 4 seconde verdwijnt. Het zou namelijk erg afleidend zijn als de bevestiging melding op de pagina blijft hangen.

``` js
setTimeout(() => {
   text2.remove();
}, 4000);
```


## Integreren 

## Testen

### progressive enhancement

Semantische HTML is belangrijk voor de progressieve verbetering. Dit geeft namelijk structuur voor de webpagina. Daarom gebruik ik bijvoorbeeld sections en article om een beschrijving te geven voor het doel en de rol van de inhoud. Semantische HTML helpt zoekmachines, schermlezers en andere ondersteunende technologieën ook bij het begrijpen en navigeren door de webpagina.

<img width="459" alt="image" src="https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/7c01d427-1b24-4625-b9eb-b1846388d30a">

1. De cijfers voor de aantal rollen die er zijn had niet de juiste contrast, wat wel jammer is aangezien dit de huisstijl kleur is. Door dit op te lossen heb ik de kleur veranderd naar zwart.

2. Ook was ik vergeten om een titel toe toevoegen aan mijn website. Ik heb in de <head> mijn titel "detail page" benoemt. 

### performance 

<img width="457" alt="image" src="https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/79635c88-d2e5-4a2d-af51-8b923c7b8d5e">

1. Een manier om de performance sneller te maken is door de beeldformaten PNG of JPEG te veranderen naar WebP en AVIF voor een betere compressie. Dit zorgt namelijk ervoor wat sneller download en minder data verbruikt.

Ook heb ik mijn website getest op meerdere browers zoals chrome, firefox en edge. De resultaat was gelukkig het zelfde en ik zag ook geen verschil in contrast.

<img width="1277" alt="image" src="https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/993e2cd9-7a37-47d4-b6ba-999538a5e524">

### W3 Validatie test

Naast het testen op prestaties en teogankelijkheid heb ik ook een validatie test gedaan of mijn html semantisch in orde is. ik kwam erachter dat ik wat aardig aandachtspunten heb.

<img width="1256" alt="image" src="https://github.com/Davidvboxt/dont-repeat-yourself-component-building-block/assets/112856021/d6edaf2b-43aa-469b-82ff-977ed3424bda">

