<!-- toc -->
## R2S2 - przekaźnik dwukanałowy
Przekaźnik dwukanałowy. Urządzenie umożliwia sterowanie dwoma wyjściami przekaźnikowymi o nomianlnym obciążeniu **5A**. Więcej informacji o urządzeniu można znaleźć [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1279-double-switch-dwukanalowy-przekaznik-wi-fi-230-v.html?search_query=r2s2&results=3).

#### Wspierane metody RestAPI

*Urządzenie R2S2 może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).
##### Włączenie / wyłączenie urządzenia:

Włączenie urządzenia realizujemy poprzez poniższe wywołanie mtody, parametr **state** przyjmuje wartość **on** lub **off**, prametr **channel** przyjmuje wartość **1** lub **2** co jest równoznaczne z wyjściem pierwszym lub drugim.

Włączenie kanału pierwszego **channel** = **1** i **state** = **on**
```
/set_state/?channel=1&state=on&blocking_time=0
```
Wyłącznie kanału pierwszego **channel** = **1** i **state** = **off**.
```
/set_state/?channel=1&state=off&blocking_time=0
```

Urządzenie po wywołaniu metody powinno zwrócić poniższą odpowiedź:

```json
{
	"status":"ok"
}
```
Jeśli status jest różny od "ok" należy sprawdzić czy wartości przekazane do metody są poprawne. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().


##### Pobieranie stanu urządzenia:

Pobranie stanu urządzenia tj. sprawdzenie czy urządzenie jest włączone czy nie realizujemy za pomocą poniżej metody. Wywołanie bez parametrów pozwala pobrać stan dla obu kanałów jednocześnie. Jeśli chcemy pobrać stan konkretnego wyjścia należy wywoałać metodę z parametrem **channel**=[numer kanału]

```
/get_state/
```
Urządzenie powino zwrócić poniższą odpowiedź. Jeśli odpowiedź jest inna należy sprawdzić czy poprawnie wywołaliśmy metodę. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().

```json
{
	"channel_1_state": "off",
	"channel_2_state": "off",
	"status": "ok"
}
```
Pobranie stanu pierwszego kanału:
```
/get_state/?channel=1
```
Odpowiedź:
```json
{
	"state": "off",
	"status": "ok"
}
```
