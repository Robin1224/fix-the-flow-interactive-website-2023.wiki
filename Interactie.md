Tijdens het maken van deze site, heb ik mij grotendeels gefocust op 1 interactie op mijn pagina. De donatie sectie heeft een call to action, waarbij de gebruiker gestimuleerd wordt om te doneren, en een korte uitleg over waar de donatie naartoe gaat. Er staat 1 knop in deze sectie, en wanneer de gebruiker hier op klikt dan transitioneert de sectie naar een nieuwe pagina waarin de volgende stap voor de volgende stap van het donatieproces.

# Hoe werkt de interactie

De interactie is in principe vrij simpel. De donatie sectie heeft eigenlijk een inhoud waarbij alle stappen van het donatieproces naast elkaar staan. Door middel van een overflow-hidden attribuut zorg ik ervoor dat alle content die niet binnen de sectie past niet gerenderd wordt, wat uiteindelijk betekent dat alleen de eerste stap van het proces zichtbaar is. 

De donatie sectie container heeft een data-attribuut genaamd `data-page` waarin wordt bijgehouden welke stap van het donatieproces nu getoond wordt. Wanneer de gebruiker dan op de `Donate Now` knop drukt, wordt het data attribuut via javascript aangepast. In de CSS van de pagina staan selectors die ervoor zorgen dat de content in de donatie sectie uiteindelijk verschoven wordt om de verschillende stappen te tonen op basis van het data attribuut.

```css
.page-container[data-page="1"] {
  margin-left: 0;
}

.page-container[data-page="2"] {
  margin-left: -27rem;
}
```

# Feedback & feedforward

Er zijn twee vormen van feedback en feedforward in mijn interactie. Namelijk een hover animatie op de knoppen, en een transitie animatie wanneer er op de knoppen gedrukt wordt.

Wanneer de gebruiker op een knop hovert, verandert de kleur een beetje om te tonen dat de knop interactief is. Wanneer er vervolgens op de knop gedrukt wordt, is er een transitie animatie waarbij de paginas naar links schuiven om zo aan te tonen dat de gebruiker nu op de volgende stap van het proces is. 

# De zero-state

De zero state van mijn interactie is vrij simpel. Er is alleen een korte beschrijving waarbij de gebruiker ook gestimuleerd wordt om de CTA te ondergaan, en daaronder 1 knop (wat dus ook de CTA is) voor als de gebruiker verder het proces wil ondergaan. Dit is de enige knop op de pagina, omdat het ook de enige actie is die voor de gebruiker op de pagina relevant is.

# Progressive disclosure

Omdat er in het donatieproces een aantal stappen zijn, waarbij sommigen van deze stappen ook een heel aantal inputs hebben, zou het overweldigend zijn voor de gebruiker om dit allemaal meteen te tonen. Ik heb er dus voor gekozen om maar 1 stap van het donatieproces tegelijk te tonen, zodat de gebruiker alleen de informatie ziet die voor hen in deze stap relevant is. 

Zo ziet de gebruiker eerst alleen een korte beschrijving over de donaties, en pas als zij klikken om door te gaan, zien zij een form waarbij ze hun informatie kunnen invullen voor het doneren.