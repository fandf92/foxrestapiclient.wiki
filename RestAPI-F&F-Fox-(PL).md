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
## GATE - sterownik do bram i furtek
GATE - to dwukanałowy sterownik  do bram lub bramy i furtki. Pozwala określić statusy urządzeń “brama zamknięta”, “brama otwarta”. Z uwagi na charakter pracy modułu został on wyposażony w zewnętrzną antenę. Hermetyczna obudowa gwarantuje niezakłóconą pracę sterownika na zewnątrz. GATE obsługuje wszystkie rodzaje bram, z wyjątkiem bram rolowanych. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1281-gate-sterownik-bramy.html).

#### Wspierane metody RestAPI

*Urządzenie GATE może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).

## LED2S2 - dwukanałowy sterownik oświetlenia LED
LED2S2 to dwukanałowy sterownik oświetlenia LED. Moduł możemy zasilić napięciem 9-30V DC, natomiast wyjścia mogą sterować taśmami led 12/24 V o obciążalności do **4A** na kanał. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1283-double-led-dwukanalowy-sterownik-led-12-v.html).

#### Wspierane metody RestAPI

*Urządzenie LED2S2 może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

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

##### Ustawienie jasności:

Urządzenie pozwala ustawiać jasność kanału (parametr **channel**) w zakresie 0 - 255 poprzez przekazanie jej w parametrze **value**. Przykład:

```
/set_brightness/?channel=1&value=128/
```

##### Pobranie jasności:

Pobieranie aktualnie ustawionej jasnosci kanału na urządzeniu realizujemy poprzez poniższą metodę. Przekazując parametr **channel** pobieramy wartość na konkretnym kanale. Jeśli wywołamy metodę bez parametru, urządzenie zwróci jasność dla obu kanałów.

```
/get_brightness/?channel=1
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"value": "128",
	"status":"ok"
}
```
Wywołanie bez parametru:
```
/get_brightness/
```
Przykładowe wartości zwrócone z urządzenia:
```json
{
	"channel_1_value": "128",
	"channel_2_value": "255",
	"status":"ok"
}
```
##### Ustawienie czasu przejścia:
Urządzenie DIM1S2 pozwala zdefiniować czas przejścia (na każdym kanale) pomiędzy zadanymi wartościami jasności. Dzięki metodzie **set_transition_time** możemy zdefiniować czas w milisekundach poprzez parametr **time** oznaczający długość przejścia pomiędzy aktualną a zadaną wartością janości uzykując płynny efekt rozjaśniania lub ściemniania. Parametr **channel** określa kanał, którego dotyczy ustawienie. Poniżej przykład użycia:

```
/set_transition_time/?channel=1&time=1000/
```
##### Pobieranie czasu przejścia:

Pobranie aktualnego czasu przejścia dla obu kanałów:
```
/get_transition_time/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"channel_1_time": "1000",
	"channel_2_time": "500",
	"status":"ok"
}
```

## R1S1 - Switch and energy
Przekaźnik jedno-kanałowy z pomiarem energii elektrycznej. Urządzenie umożliwia sterowanie jednym wyjściem przekaźnikowym o nomianlnym obciążeniu **10A** oraz pomiar parametrów sieci takich jak, napięcie, natężenie, częstotliwość, energia czynna, bierna. Więcej informacji o urządzeniu można znaleźć [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1278-switch-energy-przekaznik-wi-fi-230-v.html).

#### Wspierane metody RestAPI

*Urządzenie R1S1 może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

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

##### Pobieranie parametrów sieci elektrycznej:

Urządzenie pozwala monitorować parametry sieci oraz ilość naliczonej energii od jego pierwszego uruchomienia. Funkcjonalności realizowane są poprzez dwie metody:

Pobranie aktualnych parametrów sieci:

```
/get_current_energy/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"voltage": "230",
	"current": "10",
	"power_active": "0",
	"power_reactive": "0",
	"frequency": "50",
	"power_factor": "1",
	"status":"ok"
}
```

Pobranie naliczonego zużycia energii:

```
/get_total_energy/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"active_energy": "100",
	"reactive_energy": "100",
	"active_energy_import": "19",
	"reactive_energy_import": "10"
}
```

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

## RGBW - sterownik kolorowego oświetlenia LED
RGBW to sterownik oświetlenia RGBW LED. Moduł możemy zasilić napięciem 9-30V DC, natomiast wyjścia mogą sterować taśmami led 12/24 V o obciążalności do **4A** na kanał. Więcej informacji znajdziesz [tutaj](https://www.fif.com.pl/pl/fox-system-sterowania-wi-fi/1284-color-led-sterownik-rgbw-12-v.html).

#### Wspierane metody RestAPI

*Urządzenie RGBW może pracować w oparciu o zdarzenia zdefiniowane w kalendarzu iCal. Więcej informacji o konfiguracji kalendarzy w urządzeniach **F&F Fox** można znaleźć [tutaj]().*

Poniżej opisano metody wspierane przez urządzenie. Należy zwrócić uwagę na parametr **blocking_time**, pozwala on zawiesić działanie operacji zdefiniowanych w kalendarzu na czas jaki ustawimy (w milisekundach). Wywołanie metod obsługujących parametr **blocking_time** z wartością równą 0 lub pominięcie tego parametru spowoduje ustawienie stanu urządzenia i jego utrzymanie do najlbliżej zmiany wynikającej z harmonogramu (kalendarza).

##### Włączenie / wyłączenie urządzenia:

Włączenie urządzenia realizujemy poprzez poniższe wywołanie mtody, parametr **state** przyjmuje wartość **on** lub **off**.

Włączenie urządzenia **state** = **on**
```
/set_state/?state=on&blocking_time=0
```
Wyłącznie wyłączenie **state** = **off**.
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
	"state": "off",
	"status": "ok"
}
```
##### Ustawienie kolorów paleta RGB

Urządzenie pozwala ustawiać kolor taśmy LED w palecie kolorów RGB. Realizujemy to poprzez poniższą metodę z wykorzystaniem parametrów: kolor czerwony **r**=[0-255], kolor zielony **g**=[0-255], kolor niebieski **b**=[0-255]
```
/set_color_rgb/?r=0&g=255&b=0
```

##### Pobranie aktualnie ustawionego koloru paleta RGB

Pobieranie aktualnie ustawionego koloru w palecie RGB realizujemy poprzez poniższą metodę:

```
/set_color_rgb/?r=0&g=255&b=0
```

Przykładowa odpowiedź

```json
{
	"r": "128",
	"g": "0",
	"b": "100",
	"status":"ok"
}
```
##### Ustawienie kolorów paleta HSV

Urządzenie pozwala ustawiać kolor taśmy LED w palecie kolorów HSV. Realizujemy to poprzez poniższą metodę z wykorzystaniem parametrów: hue **h**=[0-359], saturation **s**=[0-100], value **v**=[0-100]

```
/set_color_hsv/?h=120&s=100&v=100
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"h":"120",
	"s":"100",
	"v":"100",
	"status":"ok"
}
```

##### Ustawienie czasu przejścia:
Urządzenie RGBW pozwala zdefiniować czas przejścia pomiędzy zadanymi wartościami jasności, kolorów. Dzięki metodzie **set_transition_time** możemy zdefiniować czas w milisekundach poprzez parametr **time** oznaczający długość przejścia pomiędzy aktualną a zadaną wartością janości, koloru uzykując płynny efekt rozjaśniania, przejścia lub ściemniania. Poniżej przykład użycia:

```
/set_transition_time/?time=300/
```
##### Pobieranie czasu przejścia:

Pobranie aktualnego czasu przejścia:
```
/get_transition_time/
```

Przykładowe wartości zwrócone z urządzenia:
```json
{
	"transition_time": "300",
	"status":"ok"
}
```

##### Ustawienie temperatury barwowej

Urządzenie pozwala ustawiać temperaturę barwową oraz jasność dla kanału białego. Poniżej przykład ustawienia temperatury (parametr **balance**) oraz jasności (parametr **brightness**):

```
set_color_temperature/?balance=50&brightness=50
```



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
