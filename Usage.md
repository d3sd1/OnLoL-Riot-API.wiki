# API Requests
Api requests are slightly complicated to predict since every patch it sometimes gives an error 500 for free.
But that's why I made this API.
If Riot gives an error 429, the API waits untill requests can be send again, and then send it.
It also have methods to know if a summoner doesn't exists etc.