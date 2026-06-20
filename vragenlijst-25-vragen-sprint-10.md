evaluatie sprint 9:
ik heb veel voorbeelden alleen bij de laatste vragen niet op niet toegepast op mijn project.


25 vragen:
1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten 🤓
voorbeeld van client side script dat ik heb aangepast voor mij formulier https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59

2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 🤓
voorbeeld hoe ik het in de server.js doe

``` 
app.post("/nieuws-toevoegen", async function (request, response) {
  console.log("werkt 1");
  await fetch(newsURL, {
    method: "POST",
    body: JSON.stringify({
      description: request.body.description,
      body: request.body.body,
      status: request.body.status,
      titel: request.body.title,
      author: request.body.author,
      date: request.body.date,
    }),

    headers: {
      "Content-Type": "application/json;charset=UTF-8",
    },
  });
  console.log("werkt 2");
  response.redirect(303, "/nieuws-toevoegen-succes");
}); 

```

en bij de client side is het kijken in de console voor fout meldingen en kijken via console log wat er in de variabelen

3. Ik kan GET en POST routes aanmaken en request parameters gebruiken 🤓
voorbeeld van mijn get en post routes ik denk niet dat ik het helemaal uit mijn hoofd kan doen.
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L22-L60


4. Ik kan server-side JSON data fetchen uit een REST API 🥞
voorbeeld waar ik het nieuws fetch
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L22-L37

5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters 🥞
weer het zelfde voorbeeld als 4
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L22-L37

6. Ik snap wat de async en await keywords doen in JavaScript code 🥞
voorbeeld waar ik async en await gebruik
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L43-L53

7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 😅
nog niet gebruikt

8. Ik kan met een client-side fetch een werkend formulier verrijken 🤓
voorbeeld waar ik client-side form 
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59 

9. Ik kan multi-page en single-page view transitions inzetten en aanpassen 🤓
ik heb het nog niet toegepast op mijn werk alleen in de css challenge gebruikt
https://github.com/scar055/vt

10. Ik kan verschillende manieren van responsive images uitleggen en toepassen 🤓
voorbeeld uit mijn learning journal 
https://github.com/scar055/i-love-web/tree/main/performant-images

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen 😅
alleen nog de deeltaak van de performance audit gedaan.
https://github.com/scar055/performance-audit

12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 🤓
link naar form javascript
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59

13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 🤓
perfomance enhancement deeltaak voor de css:
https://github.com/scar055/performance-audit

de javascript is: https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59

14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 🤓
niet alles van deze lijst gebruikt maar wel wat
https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59


15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop 😅
ik denk dat ik deze nog niet heb gebruikt

16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🥞
niet gebruikt in huidig project maar een samenwerk project wel:
https://github.com/scar055/look-and-feel-styleguide

17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 😅

18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf 🥞
1e regel van aria dont use aria

19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🥞
zorg er voor dat je pagina langzaam reload zodat je kan zien welke images van heel groot naar klein gaan of andere die langzaam laden.

20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 🤓
https://github.com/scar055/performance-audit

21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen 😅
https://github.com/scar055/performance-audit
ik weet hoe perceived performance invloed heeft maar niet welke code vaardigheden ik precies moet inzetten

22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 🤓
ik heb een loading state en een success state
https://user-experience-enhanced-website-eher.onrender.com/nieuws-toevoegen

23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 😅
animaties in de css gebruiken. nog niet zeker

24. Ik kan scroll-driven animations inzetten om de UI beter te maken 😅
1 keer een css challenge gedaan maar nog niet helemaal werkent gekregen

25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS 😅
bij css gebruik je @support html probeer je baseline elements te gebruiken en javascript weet ik het nog niet.
