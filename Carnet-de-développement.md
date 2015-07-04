## Structuration

Un des objectifs d'**analyse-R** est d'essayer d'adopter une approche cohérence de chapitres en chapitres, notamment autour de certains packages privilégiés.

Dès lors, on essaierai tant que faire se peut de prioriser l'utilisation de certains packages sur d'autres :

* graphiques : ggplot2 > lattice > base
* import / export : haven, readr, readxl > foreign > autres
* données : data.table/data_frame > data.frame > matrix > autres

Plus généralement, il s'agit de faire tout ce qu'on peut avec les packages du *Hadleyverse*, qui sont rapides et cohérents entre eux :

* dplyr (et donc la classe tbl_df dès que possible, plus d'emmerdes avec stringsAsFactors)
* data.table (certes n'appartenant pas au *Hadleyverse* mais très puissant et compatible)
* reshape2 (installé avec ggplot2) 
* ggplot2, of course
* haven, readr, readxl
* broom 
* rvest et httr pour le scraping
* stringr et lubridate pour les chaînes de texte / dates

## Notes sur l'utilisation conjointe de dplyr et data.table

Dans les versions récentes de `dplyr`, les fonctionnalités de `dplyr` peuvent s'appliquer à un objet `data.table`.

Dans le cas de fichiers de données d'exemple, on les fournira sous format `data_frame` et, si on utilise `data.table`, on aura un appel explicite à `as.data.table`