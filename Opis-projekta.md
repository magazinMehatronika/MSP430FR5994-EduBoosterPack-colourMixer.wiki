Korišćenjem PlatformIO plug-in-a, MS VisualStudioCode postaje veomo sofisticiran IDE za pisanje i razvoj aplikacija na mnogim razvojnim sistemima. Za razliku od Arduina, koji ne podržava TI mikroprocesore i gde je potrebno koristiti Energiju, jedan broj TI ploča je podržan u PlatformIO okruženju. Takav je i slučaj sa kombinacijom MSP430FR5994 i BOOSTXL-EDUMKII.

Iskoristili smo snagu mikrokontrolera sa prva i kolor LCD ekran, višebojnu diodu, tastere i džojstik na drugom i napisali veoma jednostavnu, ali ilustrativnu aplikaciju kojom se mogu menjanem R/G/B parametara na ekranu i na diodi dobiti svetlosti boje u skladu sa zadatim vrednostima svake od osnovnih boja.

Standard pri kodiranju boja za prikaz na ekranu je RGB, pri čemu se svaka od vrednosti ove tri boje kreće u rasponu od 0-255. Na ekranu je normalizovan prikaz na 100% kako bi intuitivnije mogli da posmatramo efekte mešanja.

Lepo napisane biblioteke za ove dve pločice (sa jednom napomenom!!!!) omogućavaju lako programiranje u Arduino stilu.

![](https://www.magazinmehatronika.com/wp-content/uploads/2022/04/colourMixer2.jpg)