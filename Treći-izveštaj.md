## Urađeno:
* Promenjena je klasa DataTable tako da se podaci iz .csv fajlova sad čuvaju u armadilo matrici
* U klasu DataTable je dodat atribut koji čuva ciljnu promenljivu klasifikacije i indikator da li postoje klase u podacima
* Iz metoda run u klasi SourceNode izdvojen je privatan metod read

## Plan za dalje:
* Implementirati klasu za klasifikaciju, SVM i drvo odlučivanja
* Promeniti klasu DataTable tako da ciljna promenljiva može da bude i numeričkog tipa (nakon toga popraviti klasu za linearnu regresiju)
* Implementirati GUI
* Smanjiti zavisnost ako je moguće između klasa DataTable i SourceNode

Skica GUI-a:
![](https://github.com/MATF-RS20/RS012-data-mining-toolbox/blob/master/screenshots/gui_predpremijera.png)