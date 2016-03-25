## Ogólne
1. System ma działać na Linuksie w formie serwera.
2. System umożliwiał będzie blokowanie dostępu do stron na podstawie domeny.
    * Tak, ale to przecież nie jedyna funkcjonalność. Warto by jeszcze np. analizować frazy i słowa kluczowe w przepływającym ruchu (np. HTTP)
3. Próba zastosowania Web of Trust - pobieranie informacji na bieżąco z serwera o bezpieczeństwie strony.
4. Brak wsparcia dla połączeń szyfrowanych.
    * Dlaczego? Nie pamiętam takich ustaleń? Rozmumiem że nie da się wtedy analizować treści - ale część funkcjonalności, np. blokowanie po domenach jak najbardziej.
5. Aplikacja działa na zasadzie jawnego proxy

## Konfiguracja
1. Program nie będzie posiadał graficznego interfejsu użytkownika ani strony webowej.
2. Konfiguracja będzie odbywała się poprzez plik tekstowy, np. w formacie XML.
3. Możliwość skonfigurowania godzin, w których blokowane będą strony.
    * OK,  choć to oczywiście nie jedyna opcja konfiguracyjna :)

## Komunikatory
1. Możliwość blokowania komunikacji na kilku wybranych komunikatorach, na podstawie portu.
2. Brak wsparcia dla chatów na stronach internetowych, operujących na HTTP lub websocketach.
3. Treści rozmów nie będą zbierane.
4. Monitorowanie polega na logowaniu użycia / próby użycia komunikatora.

## Dodatkowe
1. Dokumentacja użytkownika jest równoważna z dokumentacją administratora.
2. Program powinien być przetestowany, w formie unit testów albo przeprowadzonych testów funkcjonalnych.
3. Rozszerzenie ochrony na dodatkowe obszary jest opcjonalne.