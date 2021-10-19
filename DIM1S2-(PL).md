<!-- toc -->

## DIM1S2 - ściemniacz 230V
DIM1S2 to ściemniacz oświetlenia zasilanego napięciem 230 V. Współpracuje zarówno z klasycznymi, jak i ledowymi źródłami światła. Wyjątkową cechą ściemniacza DIMMER FOX jest możliwość konfiguracji minimalnego i maksymalnego poziomu świecenia, co pozwala na pozbycie się efektu migania żarówek LED przy niskich poziomach natężenia światła. Zapewnia płynne przejście pomiędzy zadanymi poziomami jasności. Czas rozjaśniania i ściemniania jest konfigurowalny. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1282-dimmer-sciemniacz-230-v.html).

#### Wspierane metody RestAPI

*Urządzenie DIM1S2 może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).
##### Włączenie / wyłączenie urządzenia:

Włączenie urządzenia realizujemy poprzez poniższe wywołanie mtody, parametr **state** przyjmuje wartość **on** lub **off**.

Włączenie **state** = **on**.
```
/set_state/?state=on&blocking_time=0
```
Wyłącznie **state** = **off**.
```
/set_state/?state=off&blocking_time=0
```

Urządzenie po wywołaniu metody powinno zwrócić poniższą odpowiedź:

```json
{
	"status":"ok"
}
```
Jeśli status jest różny od "ok" należy sprawdzić czy wartości przekazane do metody są poprawne. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().


##### Pobieranie stanu urządzenia:

Pobranie stanu urządzenia tj. sprawdzenie czy urządzenie jest włączone czy nie realizujemy za pomocą poniżej metody.

```
/get_state/
```
Urządzenie powino zwrócić poniższą odpowiedź. Jeśli odpowiedź jest inna należy sprawdzić czy poprawnie wywołaliśmy metodę. Więcej informacji o możliwych odpowiedziach znajdziesz [tutaj]().

```json
{
	"state":"off",
	"status":"ok"
}
```

##### Ustawienie jasności:

Urządzenie pozwala ustawiać jasność kanału w zakresie 0 - 255 poprzez przekazanie jej w parametrze **value**. Przykład:

```
/set_brightness/?value=128/
```

##### Pobranie jasności:

Pobieranie aktualnie ustawionej jasnosci na urządzeniu realizujemy poprzez poniższą metodę:

```
/get_brightness/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"value": "128",
	"status":"ok"
}
```
##### Ustawienie czasu przejścia:
Urządzenie DIM1S2 pozwala zdefiniować czas przejścia pomiędzy zadanymi wartościami jasności. Dzięki metodzie **set_transition_time** możemy zdefiniować czas w milisekundach poprzez parametr **time** oznaczający długość przejścia pomiędzy aktualną a zadaną wartością janości uzykując płynny efekt rozjaśniania lub ściemniania. Poniżej przykład użycia:

```
/set_transition_time/?time=1000/
```
##### Pobieranie czasu przejścia:

Pobranie aktualnego czasu przejścia:
```
/get_transition_time/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"channel_1_time": "1000",
	"status":"ok"
}
```