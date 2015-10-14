# Produktion

* Mittels des /prod-Befehls kann der Bewohner Ressourcen produzieren. Zur Auswahl stehen Holz, Stein und Eisen (eventuell noch Nahrung?).
* Die Ressourcen werden je Tick produziert und gelangen direkt ins Lager, das gefüllt wird, bis es voll ist.
* Die Effizienz der Produktionsstätte bestimmt, wie viele Ressourcen ein Bewohner maximal pro Tick produzieren kann.
* Durch das Produzieren von Ressourcen erhöht der Bewohner seinen Skill in dem entsprechenden Ressourcen-Talent, natürlich nur, wenn auch tatsächlich Ressourcen produziert wurden (also nicht, wenn das Lager bereits voll ist).
* Der Skill erhöht die Effektivität des Bewohners: Je Tick produziert ein Bewohner Ressourcen in Höhe seines Levels (sofern der die Effizienz der Produktionsstätte ausreicht).

## Kommando

/prod \<holz|stein|eisen\>

## Beispiel

/char  
-> WOODCUTTING (Level=3, XP=5)  
/burg  
-> WOOD  
--> Aktuell: 0 (Fundstätten: 2, Effizienz: 2)  
--> Kapazität: 5 (max. Kapazität: 15)  
/prod holz  
-> Der Bewohner wird der Teil der Holzfäller-Mannschaft.  
-> Er könnte je Tick bis zu 3 Einheiten Holz produzieren.  
-> Die Effizienz lässt jedoch nur 2 Einheiten zu.  
-> Der Bewohner produziert automatisch 3x Holz und füllt damit das Lager vollständig, das dringend ausgebaut werden sollte.  

# Bau

* Mittels des /bau-Befehls kann der Bewohner den Bau eines Gebäudes starten oder sich am Bau beteiligen (wenn bereits ein Bauprojekt läuft).
* Bauen verbraucht Ressourcen.
* Sind nicht genügend Ressourcen da, stoppt der Bau.
* Der Bau wird fortgesetzt, sobald wieder Ressourcen im Lager verfügbar sind.
* Jeder Bewohner verbaut Ressourcen in Höhe seines Bauen-Talents.
* Durch die Beteiligung am Bauprojekt erhöht der Bewohner seinen Skill im Bauen-Talent, natürlich nur, wenn auch tatsächlich gebaut wurde (also nicht, wenn keine Ressourcen vorhanden sind).
* Nach Abschluss des Bauprojekts werden alle Beteiligten Bewohner für andere Aufgaben freigesetzt.
