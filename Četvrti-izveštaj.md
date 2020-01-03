## Urađeno:
* Dodato učitavanja i implicitna binarizacija kategoričkih atributa u SourceNode
* Dodata ciljna promenljiva u klasu LinearRegression
* Implementirana klasa DecisionTree
* Implementiran grafički interfejs: klasa MainWindow, callback funkcije za dugmiće, QgraphicsScene za glavni tok itd.
* Implemetirane funkcije za detekciju odabrane kategorije algoritama u okviru GUI-ja, funkcija za iscrtavanje čvorova na sceni sa mogućnošću pomeranja i selektovanja istih, funkcija za dodavanje čvorova u glavni tok na osnovu odabranih algoritama putem GUI-ja
* Implementirani StatisticsNode, NormalizationNode i PartitionNode (nije testiran)

## Plan za dalje:
* Implementirati bar jedan čvor za klasterovanje
* Implementirati vizuelizaciju podataka
* Refaktorisati kod
* Omogućiti promenu parametara algoritama u čvorovima
* Omogućiti korisniku da bira kolone koje hoće da izbaci (filter)
* Dalji razvoj GUI-a: povezivanje čvorova na sceni, interakcija sa iscrtanim čvorovima, dodatne opcije u okviru interfejsa


![](https://github.com/MATF-RS20/RS012-data-mining-toolbox/blob/master/screenshots/gui01.png)