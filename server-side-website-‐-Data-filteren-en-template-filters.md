https://fdnd.directus.app/items/person/?sort=name

de sort = name is sorteerd alles op alfabetische volgorde


https://fdnd.directus.app/items/person?filter[name][_istarts_with]=d

filtert alle namen met een d niet de i vergeten want het is case sensitive zonder


https://fdnd.directus.app/items/person?filter[_or][0][name][_istarts_with]=d&filter[_or][1][name][_istarts_with]=k

je moet de 2 arrays specifiek aan geven anders word het niet goed op gehaald


https://fdnd.directus.app/items/person?fields=name,birthdate&filter[birthdate][_neq]=null

je moet de velden vragen en dan zeggen dat birthdate niet niks heeft


https://fdnd.directus.app/items/person?fields=name,birthdate&filter[birthdate][_gte]=2002-01-01&filter[birthdate][_lte]=2002-12-31

gte = greater then

lte = less then

https://fdnd.directus.app/items/person?groupBy[]=fav_tag&aggregate[count]=*

group by geeft niks mee en maak het gelijk aan fav_tag en dan voeg je een nieuwe count toe


veel credit aan tjeerd