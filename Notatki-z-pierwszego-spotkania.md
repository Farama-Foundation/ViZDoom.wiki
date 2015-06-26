![Notki z pierwszego spotkania](https://github.com/Marqt/Vizia/blob/master/wiki/vizia-wiki-1.jpg)

## Proponowane gry/silniki
* Unreal Tournament 2004 (Unreal Engine 2)
* Quake 3 (idTech 3)

## Poszukiwane cechy silnika
* Możliwość zmodyfikowania głównej pętli gry, by była ona konfigurowalna i mogła się ona przetwarzać w swoim tępię.
* Dostępny na Win, Linuxa i MacOS, najlepiej z rendererem w OpenGL dostępnym na wszystkich tych systemach. 
* Łatwa komunikacja z zewnętrz z silnikiem, np. gdyby można mu było wysyłać komendy – mogłoby to oszczędzić trochę pracy.

## Pomysły dotyczące środowiska
* Środowisko dostępne na Win, Linuxa i MacOS.
* Możliwość pisania algorytmów w różnych językach - wystawione API mająca bindy do wielu języków – na start padły Python, Java, Lua.
* Możliwość definiowania scenariuszy
    * Definicja dostępnych akcji w danym scenariusz (dostępnego inputu)
    * Funkcjia definiującej postęp/feedback
    * Podanie powiązanej ze scenariuszem mapy
    * Jakaś konfiguracja początkowa dla silnika
* Dla algorytmu oprócz obrazu dostępne podstawowe informacje o postaci w grze – liczba życia, amunicji
* Gra tocząca się tak szybko jak to możliwe.
* Gra renderowana do bufora i tworzenie filmu rozgrywanej przez algorytm gry.
* Możliwość rozegrania danego scenariusza przez człowieka w celu prezentacji rozwiązanie algorytmowi uczącemu się.
* Przesyłanie do algorytmu odpowiednio downsamplowanego obrazu z gry
* Jeśli możliwe to przesyłanie obrazu do algorytmu bez kopiowania

## Do obadania
* Liby/frameworki do deep learning
* Alternatywne gry/silniki 
* Środowisko RLglue
