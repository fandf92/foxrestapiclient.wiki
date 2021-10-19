<!-- toc -->
## GATE - sterownik do bram i furtek
GATE - to dwukanałowy sterownik  do bram lub bramy i furtki. Pozwala określić statusy urządzeń “brama zamknięta”, “brama otwarta”. Z uwagi na charakter pracy modułu został on wyposażony w zewnętrzną antenę. Hermetyczna obudowa gwarantuje niezakłóconą pracę sterownika na zewnątrz. GATE obsługuje wszystkie rodzaje bram, z wyjątkiem bram rolowanych. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1281-gate-sterownik-bramy.html).

#### Wspierane metody RestAPI

*Urządzenie GATE może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).
