## **Sessions**
Um die Sitzung zu starten muss man den Command `/tutor session start` nutzen.
Ohne eine Session kann man die Warteschlange nicht abarbeiten.
Zum Beenden der Session muss der Command `/tutor session end` benutzt werden.

## **Warteschlange**
Mit dem Command `/tutor queue summary` kann man sich eine Übersicht über die aktuelle Warteschlange anzeigen lassen und mit `/tutor queue list` eine Liste aller Teilnehmer in der Warteschlange.

### **Warteschlange abarbeiten**
Um den am längsten wartenden Studi aus der Warteschlange in einen privaten Sprechstundenkanal zu verschieben gibt es den Befehl `/tutor queue next`.
Dieser Private Raum bleibt so lange offen, bis der letzte Teilnehmer ihn verlässt.
Alternativ kann der Command `/tutor queue pick <user>` verwendet werden um einen bestimmten Teilnehmer aus der Warteschlange auszuwählen.

### **Voice Channel Management**
Sollte der Teilnehmer aus Versehen drin bleiben kann man mit `/tutor voice close` den Kanal schließen.
Möchte eine weitere Person dem Raum beitreten ("Mein Freund hat das Gleiche Problem, kann der auch hier rein?") kann `/tutor voice permit <user>` benutzt werden um jemandem das Beitreten zu erlauben.
Um einen Teilnehmer aus dem Raum zu entfernen kann der Befehl `/tutor voice kick <user>` verwendet werden.