totaal aantal punten 49

25 vragen:

Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten 🍦 voorbeeld van client side script dat ik heb aangepast voor mij formulier https://github.com/scar055/proof-of-concept/blob/main/public/js/form.js

Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 🤓 voorbeeld hoe ik het in de server.js doe 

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

Ik kan GET en POST routes aanmaken en request parameters gebruiken 🍦 

een voorbeeld hoe ik een post route maak in sprint 12: https://github.com/scar055/proof-of-concept/blob/b768eeb9914a1a413da89ba84657426004c0f6ca/server.js#L59-L96


Ik kan server-side JSON data fetchen uit een REST API 🍦 voorbeeld waar ik het nieuws fetch https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L22-L37

Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters 🍦 weer het zelfde voorbeeld als 4 https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L22-L37

Ik snap wat de async en await keywords doen in JavaScript code 🍦 voorbeeld waar ik async en await gebruik https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/server.js#L43-L53

Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 😅 sprint 12 nog steeds niet aan aanbod gekomen

Ik kan met een client-side fetch een werkend formulier verrijken 🍦 voorbeeld waar ik client-side form https://github.com/scar055/proof-of-concept/blob/main/public/js/form.js

Ik kan multi-page en single-page view transitions inzetten en aanpassen 🤓 ik heb het nog niet toegepast op mijn werk alleen in de css challenge gebruikt https://github.com/scar055/vt

Ik kan verschillende manieren van responsive images uitleggen en toepassen 🤓 voorbeeld uit mijn learning journal https://github.com/scar055/i-love-web/tree/main/performant-images

Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen 🤓 https://github.com/Tjeerd-JW/pleasurable-ui/issues/84

Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 🤓 link naar form javascript https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59

Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 🤓 nog niet toegepast in werk voor support maar wel media queries: https://github.com/scar055/proof-of-concept/blob/b768eeb9914a1a413da89ba84657426004c0f6ca/public/css/style.css#L124-L128

Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 🤓 niet alles van deze lijst gebruikt maar wel wat https://github.com/scar055/user-experience-enhanced-website/blob/c6ddf7677f379e128628a52a91b9e759e2d76789/views/add-news.liquid#L10-L59

Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop 😅 ik heb er 1 gebruikt:
https://github.com/scar055/user-experience-enhanced-website/blob/6ee3e340d74afdd2dfacd21d1cc016fdef45dada/views/add-news.liquid#L51-L57

Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🍦 niet gebruikt in huidig project maar een samenwerk project wel: https://github.com/scar055/look-and-feel-styleguide

Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 😅 ik denk dat ik het in dit voorbeeld heb:
https://github.com/scar055/user-experience-enhanced-website/blob/6ee3e340d74afdd2dfacd21d1cc016fdef45dada/views/add-news.liquid#L51-L57

Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf 🍦 1e regel van aria dont use aria if you can use a native html element

Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🍦 zorg er voor dat je pagina langzaam reload zodat je kan zien welke images van heel groot naar klein gaan of andere die langzaam laden.

Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 🤓 https://github.com/scar055/performance-audit

Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen 😅 https://github.com/scar055/performance-audit ik weet hoe perceived performance invloed heeft en je kan het best voor images lazy loading en fetch priority gebruiken en verschillende formats

Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 🤓 ik heb een loading state en een success state https://user-experience-enhanced-website-eher.onrender.com/nieuws-toevoegen

Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 🤓 een link naar een formulier animatie. https://github.com/scar055/proof-of-concept/blob/b768eeb9914a1a413da89ba84657426004c0f6ca/public/css/style.css#L144-L148

Ik kan scroll-driven animations inzetten om de UI beter te maken 😅 1 keer een css challenge gedaan maar nog niet helemaal werkent gekregen

Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS 🤓 bij css gebruik je @support html probeer je baseline elements te gebruiken en javascript: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Testing/Feature_detection.