<!-- toc -->
## STR1S2 - sterownik rolet 230V
STR1S2 to sterownik rolet lub żaluzji z możliwością płynnego sterowania lamelami. Dzięki funkcji aktywnego pomiaru mocy nie jest konieczna ręczna kalibracja czasów ruchu rolety. Aplikacja pozwala na realizację  "szybkich kroków" tj. podnieś – opuść, oraz ustawianie kąta lameli żaluzji na -90➱0➱ 90. W przypadku żaluzji, po ich opuszczeniu lub uniesieniu, sterownik ustawia lamele do kąta, w jakim lamele znajdowały się chwilę wcześniej. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1280-shutter-sterownik-rolet-wi-fi-230-v.html).

#### Wspierane metody RestAPI

*Urządzenie DIM1S2 może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).

##### Ustawienie poziomu rolety:

Urządzenie umożliwia płynną regulację poziomu rolety w zakresie 0 - 100, gdzie 0 oznacza zamknięcię rolety, 100 pełne otwarcie. Poniżej przykład ustawienia rolety na poziomie 50%:

```
/set_open_level/?level=50&blocking_time=0
```

Urządzenie po wywołaniu metody powinno zwrócić poniższą odpowiedź:

```json
{
	"status":"ok"
}
```
Jeśli status jest różny od "ok" należy sprawdzić czy wartości przekazane do metody są poprawne. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().


##### Pobieranie poziomu położenia rolety:

Pobranie poziomu położenia rolety realizujemy poprzez poniższą metodę:

```
/get_open_level/
```
Urządzenie powino zwrócić poniższą odpowiedź. Jeśli odpowiedź jest inna należy sprawdzić czy poprawnie wywołaliśmy metodę. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().

```json
{
	"level": "50",
	"status": "ok"
}
```

##### Ustawienie poziomu lameli:

Urządzenie umożliwia płynną regulację poziomu lameli w zakresie 0 - 100, gdzie 0 oznacza zamknięcię lameli, 100 pełne otwarcie. Poniżej przykład ustawienia lameli na poziomie 50%:

```
/set_open_louvers_level/?level=50&blocking_time=0
```

##### Pobieranie poziomu położenia lameli:

Pobranie poziomu położenia lameli realizujemy poprzez poniższą metodę:
```
/get_open_louvers_level/
```

Przykładowa odpowiedź:
```json
{
	"level": "50",
	"status": "ok"
}
```