# **Planeringsdokument**

## **Sitebeskrivning**

En site om en gammal cikus där man kan se deras kommande turnéer runt om i världen, man kan läsa läskiga historier, kontakta dem och en se kort beskrivning om dem.

## **Utvalda enheter och orientering**

iphone 6 - 375x667 pixlar

Nexus 5x - 412x732 pixlar

desktop - 1359x794 pixlar

## **Designskisser**

![](https://github.com/itggot-samuel-rodriguez/Slutprojekt-Webbutveckling-1/blob/master/original%20files/versioner.JPG)

# **Utvecklingsdagbok**

(Eftersom min hemsida var färdigställd i desktopversionen innan vi blev tilldelade slutprojektet i webbutveckling så återstår det endast i min utvecklingsdagbok att beskriva vilka ändringar som gjordes för att anpassa hemsidan till mobilversionerna)

2017-04-25

1. Lade till media query i min css och började ändra storleken på navigationen och overlayen så den passade iphone-versionen.

2. Stötte på problemet att overlayen var för stor även när jag ändrade storlek så jag var tvungen att göra om bilden i photoshop så den blev mindre till bredden.

3. Eftersom att min sida i iphone-versionen är placerad för långt till vänster så är nästa delmål att centrera divarna.

2017-04-29

1. Centrerade divarna i iphone versionen och gjorde sidan längre så att man kan scrolla på sidan och trigga igång scrollfunktionerna i javascriptet.

2. Problemet som jag stötte på var att när jag gjorde sidan för lång, så triggades scrollfunktionen igång och sidan kunde scrollar båda vågrätt och lodrätt, när jag bara vill att man ska kunna scrolla lodrätt. Jag fick då göra sidan tillräckligt kort för att man endast ska kunna scrolla neråt och uppåt.

3. Nu är jag klar med mainsidan på min hemsidai iphoneversionen och nästa delmål blir att göra de andra sidarna på min hemsida se bra ut i iphone versionen.

2017-05-08

1. Har nu anpassat alla html sidor till iphone versionen. Eftersom ala sidor har samma overlay och navigering så användes ungefär samma kod för att anpassa alla sidorna. Informationen i sidorna var dock olika, men sidorna är som en container för varje sida och jag behövde endast centrera sidorna i varje html för att alla sidor skulle anpassas som önskat. 
Koden som anpassas för anpassas för iphone versionen anpassas även automatiskt till Nexus 5 versionen så inga ändringar i koden behövdes där för att anpassa till versionen Nexus 5x.

2. Stötte på ett problem där när man ändrade hemsidan från desktop versionen till mobilversionen så blev elementen fel placerade av någon anledning men det löstes när efter att sidan "refreshades" så såg det bra ut igen.

3. Nästa delmål är att använda spritesheet för min bilder och att validera min html och css.

2017-05-15

1. Har nu lagt till sprite sheet i min kod så att mina slides istället för att vara flera bilder har gjorts om till att bli en bild och minskar därför antalet överföringar på min hemsida och gör det därför så att det går snabbare att komma in på hemsidan.

2. stötte på ett problem där bilderna istället för att "slajda" in efter varandra låg under varandara och fungerade inte som en slide. Jag fick därför lägga in den nya sprite-classen i min javascript och därefter fungerade det. Fick även göra sidan lite längre eftersom den nya koden tog mer plats än den gamla.

3. Nästa steg är att validera min html och css

2017-05-16

1. Laddade ner valideringsgenerator till min kod och koden är nu fullt validerad.

2. Kom på att mitt program (Visual Studio Code) redan har ett automatiskt valideringsprogram och behövde egentligen int eladda ner "cssTree-Validator" men det fungerade ändå.

3. Nästa steg är att göra en video med sharex som visar min hemsida på alla tre versioner (Desktop, iphone 6 och Nexus 5x).

2017-05-29

1. Jag är nu använt sharex för att visa hur min hemsida fungerar.

2. Inga problem stöttes på.

3. Är nu klar med slutprojektet och har även lämnat in det. Inget återstår. 

