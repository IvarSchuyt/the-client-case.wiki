# Analyseren
Dit project begon voor mij bij de briefing. Tijdens de briefing kreeg ik meer te weten over de opdrachtgever en user stories. Nadat ik mijn user story gekozen had maakte ik de debriefing ([[https://github.com/IvarSchuyt/the-client-case/wiki/Debriefing|Debriefing]]). Na de debriefing was ik van plan om te beginnen met schetsen, maar voordat ik daar aan kon beginnen bestudeerde ik de styleguide en het prototype van de VTHBO-site.

# Ontwerpen
In de ontwerpfase maakte ik eerst acht (lofi) schetsen, waarin ik vooral aandacht besteedde aan visuele hiërarchie en witruimte.
<br>
![schetsen 1-4](https://user-images.githubusercontent.com/112855849/195578452-97966bed-930d-4adc-933a-47ad059f0176.png)
![schetsen 5-8](https://user-images.githubusercontent.com/112855849/195578476-ee1a2649-a68b-4042-ad7e-4b8a1692d863.png)
<br>
Toen ik tevreden was met de indeling van mijn schets maakte ik twee breakdownschetsen en meteen daarna twee (hifi) schetsen in Figma, een voor desktop en een voor mobile. Dit was de eerste keer dat ik in Figma werkte, dus verder dan een 2d afbeelding van een site kwam ik niet. Tijdens het werken in Figma merkte ik dat het een vrij overzichtelijke manier is om prototypes te bouwen dus ik ga hier in de toekomst zeker vaker mee werken.
<br>
<br>
(Verschillende filters waar ik bij de navigatie rekening mee moet houden)
<br>
![IMG_9295](https://user-images.githubusercontent.com/112855849/192998801-ab9158f9-029c-4503-867d-d243316eddc9.jpg)
<br>
(De twee breakdownschetsen)
<br>
![IMG_9300](https://user-images.githubusercontent.com/112855849/192998700-9dae9f5d-5bbe-4679-ba7b-de4c25b76f03.jpg)
![IMG_9299](https://user-images.githubusercontent.com/112855849/192998690-044e003f-cecd-48cf-8274-a2394533cadc.jpg)
<br>
(Desktop hifi)
<br>
![Visual Thinking HIFI - Desktop](https://user-images.githubusercontent.com/112855849/195578824-a7a3bf2a-1ac0-4c11-ae52-6ea8cdfa8a25.png)
<br>
(Mobile hifi)
<br>
![Visual Thinking HIFI - Phone](https://user-images.githubusercontent.com/112855849/195578797-162b7ce2-f29c-40ae-8888-5b8468cdefb2.png)
<br>

# Bouwen
Voordat ik begon met coderen dacht ik na over wat het makkelijkste was om mee te beginnen. Ik had namelijk nog niet eerder van een leeg html bestand een site gemaakt. Als eerste besloot ik om mobile first te beginnen, zoals aangeraden was tijdens de presentaties. Vervolgens begon ik vanaf bovenaan de pagina lijnen en blokken te plaatsen zodat ik een schematisch overzicht van de site kreeg. Toen ik hier klaar mee was voegde ik details toe zoals: de iconen in de header, plaatjes in het grid en hover-effecten. Ten slotte maakte ik een apart css-bestand aan voor de desktopversie en liet deze activeren door middel van een media-query.
<br>
<br>
(De twee css-bestanden in mijn html)
<br>
![styles](https://user-images.githubusercontent.com/112855849/197749151-76deabb6-75d4-4c16-98f0-2ae8029a6e88.png)

# Testen
Deze fase was erg belangrijk bij het maken van de site. Tijdens het valideren van mijn code bleek er een hoop fout te zijn. Gelukkig was het grootste deel door een foutje in prettier, wat met een paar keer klikken opgelost was. De rest van de fouten waren als issues ingeschoten door klasgenoten, deze waren vooral dingen die ik over het hoofd had gezien en gevolgen van slordig werken. Toen dit allemaal opgelost was besloot ik de site te testen op mijn IPhone. Ik realiseerde dat niet alles er hetzelfde uitzag en kwam er achter dat ik iets moest veranderen in mijn code zodat mijn site ook op safari werkte. Na lang zoeken op internet vond ik een gelukkig een oplossing.
<br>
<br>
(Button werd op safari blauw in plaats van zwart)
<br>
![IMG_9346](https://user-images.githubusercontent.com/112855849/197748355-b5a0bec2-e4b6-4d62-a49a-95c23e4cae24.jpeg)


# Integreren
De site is online gezet met github pages.