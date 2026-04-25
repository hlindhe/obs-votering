Så här använder du den:
# Öppna kontrollpanelen: Dubbelklicka på filen i din vanliga webbläsare (Chrome/Edge/Firefox). 
# Här klickar du på knapparna under mötet.

Lägg till i OBS: 
  * Lägg till en ny källa: Browser (Webbläsare).
  * Välj Local file och peka på samma fil.
  * Sätt bredden till t.ex. 400 och höjden till 250.

Eftersom OBS-fönstret är smalt kommer koden automatiskt dölja "Kontrollpanelen" och bara visa den snygga grafiken.

Tack vare BroadcastChannel i koden kommer OBS-källan att uppdateras direkt när du klickar i din webbläsare, trots att det är två olika "fönster".


Hur du tar emot röster från en annan dator (WebSocket)

Eftersom en HTML-fil på en hårddisk inte är en server i sig, behöver du en liten "brygga" som skickar data mellan datorerna.

Alternativ 1: Enkel Node.js-server (Rekommenderas)

Om du har Node.js installerat kan du köra ett skript med ws-biblioteket som bara studsar meddelanden. 
En annan dator skickar då ett JSON-meddelande till din IP-adress:{"action": "vote", "choice": "ja"}.


Alternativ 2: Stream Deck / Companion (Proffsigt)

Om du använder Bitfocus Companion (standard för live-produktion) kan du skicka kommandon direkt till din webbläsare via HTTP eller WebSocket för att trigga rösterna från en iPad eller fysiska knappar.

Viktiga tillägg:

Hotkey-säkerhet: Jag la till R för reset. Var försiktig så du inte kommer åt den av misstag mitt i en viktig omröstning!

Visuell feedback: Staplarna har nu en "mjuk" animering när de växer, vilket ser snyggare ut i sändning.

Kvalificerad majoritet: Formeln är nu exakt $V_{ja} \ge V_{total} \times \frac{2}{3}$.
