leg je tekening over http en hoe de browser in jouw project met directus uit in je learning journal?
<img width="908" height="2016" alt="image" src="https://github.com/user-attachments/assets/cf21be0d-4585-4ef6-975d-406f8050812d" />

je pc stuurt een get request naar een server, de server stuurt een get request naar directus voor data die in de html moeten staan, directus stuurt een json naar de server. en de server stuurt html naar de computer.

vergelijk jouw uitleg met die van julia evans (bronnen staan in de workshop van vandaag)
<img width="1896" height="1012" alt="image" src="https://github.com/user-attachments/assets/1e357836-5231-4c85-9e31-6d025b092cc4" />
die van julia evans is iets simpeler want we hebben een extra stap

neem een voorbeeld van een get request en response uit je server.js over in je learning journal en leg het uit.

`app.get('/berichten', async function (request, response) {
  // Render meteen de messages view, en geef de messages array mee
  response.render('messages.liquid', {
    messages: messagesArray
  })
})`

je voegt een nieuwe view toe aan je server.js je render de messages.liguid pagina en geeft de messagesArray mee als messages

neem een voorbeeld van een post request en response uit je server.js over in je learning journal en leg het uit.

`// 3. Luister naar POST requests, ook op /berichten`
`app.post('/berichten', async function (request, response) {`
  `// Voeg de inhoud van het tekstveld toe aan de array`
  `messagesArray.push(request.body.message)`
  `// En stuur de browser terug naar /berichten, waar die een GET request uitvoert`
  `// De browser komt hierdoor dus weer “terug” bij 2, waardoor de view opnieuw gerenderd wordt`
  `response.redirect(303, '/berichten')`
`})`