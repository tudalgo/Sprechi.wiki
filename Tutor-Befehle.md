## **Session Starten**
Um die Sitzung zu starten muss man den Command `/tutor session start` nutzen. Ohne eine Session kann man die Warteschlange nicht abarbeiten.
## **Warteschlange**
### **Anzahl Teilnehmer**
`/tutor queue info`
oder zum Auflisten
`/tutor queue list`
### **Warteschlange Abarbeiten**
Um nun den am längsten wartenden studi aus der Warteschlange in einen Privaten Sprechstundenkanal zu verschieben gibt es den Befehl `/tutor queue next`.
Dieser Private Raum bleibt so lange offen, bis der letzte Teilnehmer ihn verlässt. Sollte der Teilnehmer ausversehen drin bleiben kann man mit `/voice close` den Kanal schließen.
Möchte eine weitere Person dem Raum beitreten ("mein Freund hat das Gleiche Problem, kann der auch hier rein?") kann `/voice permit <user>` benutzt werden um jemandem das Beitreten zu erlauben.
## **Session Beenden**
`/tutor session quit`
Wenn die Sprechstunde zuende ist muss die Session beendet werden.