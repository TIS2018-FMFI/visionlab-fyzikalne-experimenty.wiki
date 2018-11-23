# Zápisnica zo stretnutia 23.11.2018
## Prítomní: Soňa Senkovičová, Erik Szalay, Jozef Kubík, Juraj Vetrák


Agenda bola nasledovná:

**1. Zhodnotenie vykonanej práce a splnených úloh od predchádzajúceho stretnutia tímu**

* _(Erik) Našiel spôsob hľadania farby na kamere a jej detekciu, plus detekciu stredu._ :heavy_check_mark: 
* _(Erik) Detekoval stred._ :heavy_check_mark: 
* _(Jožko) Dokončil stavový diagram._ :heavy_check_mark:
* _(Jožko) Vyskúšal otvorenie obrázku v OpenCV_ :heavy_check_mark:
* _(Jožko) Vyskúšal dodanú triedu od p. Solčániho._ :heavy_check_mark:
* _(Juro) Upravoval návrh, doplňoval formáty súborov._ :heavy_check_mark:
* _(Juro) Upravil triedny diagram._ :heavy_check_mark:
* _(Juro) Knižnica na generovanie PDF._ :heavy_check_mark:
* _(Soňka) Vyhľadala komplet vzorce fyzikálne, ktoré budeme používať._ :heavy_check_mark:

**Konštatovanie:** _Ešte podokončovať niektoré časti návrhu, inak pomaly presun do ďalšej fázy a hlavne každý získať programátorske skúsenosti s OpenCV, MFC._


**2. Prezentácia Erikovho výskumu**

_Vytvoril malú aplikáciu, ktorá detekuje kyvadlo, vyskúšali sme na bielom pozadí, fungovalo to viacmenej super. Bez bieleho pozadia to fungovalo vzhľadom na pozadie, ak prešlo kyvadlo do "stabilnejšieho" pozadia, tak ho našlo, ak nie, tak malo problémy._

Screenshoty:

![](https://cdn.discordapp.com/attachments/496303075154460672/515461441801682954/image0.png)
![](https://cdn.discordapp.com/attachments/496303075154460672/515462061946306560/detekciaKyvadla.png)

**3. Prezentácia Soňkinho výskumu**

_Našla teda všetky veličiny, keď počítame rýchlosť -> tak aj potenciálnu, kinetickú energiu. Máme vzorce ku všetkému, maximálna výchylka sa bude počítať cez napr. potenciálnu energiu._

**4. Diskusia ohľadom návrhu**

_Chýbajú ešte rozdelenie na moduly/komponenty, z čoho vyplýva aj chýbajúci Component diagram. Vykreslovanie grafu je veľkou neznámou, nie je jasné ako to budeme robiť._

**5. Diskusia ohľadom ďalšej práce**

_Keďže ešte chýba niekoľko vecí z Návrhu, úlohy máme rozdelené._

**6. Naplánovanie práce do ďalšieho stretnutia**

* _(Všetci) pošlú Jurovi svoju predstavu o moduloch/komponentoch_
* _(Juro) v náväznosti na to dokreslí Component diagram._
* _(Juro) pokúsi sa už uzavrieť Návrh t.j. uploadnúť poslednú verziu na review s p. Petrovičom._
* _(Jožko) bude pokračovať v úmornej snahe rozchodiť poskytnutú triedu od zadávateľa._
* _(Soňka) zocelí dokumentáciu ohľadom fyzikálnych veličín, postne do docs, ostatní naštudujú._
* _(Erik) poskytne dokumentáciu (aj kód), ako rozchodil rozoznávanie farby/objektu a detekoval stred, ostatní naštudujú._


**spísal:** Juro