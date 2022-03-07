# Jak działa aplikacja?
Aby zacząć tworzyć różne bramki logiczne, musimy stworzyć nowy projekt. Nadajemy nazwę i klikamy 'Stwórz'.

![image](https://user-images.githubusercontent.com/77996376/156935553-00003321-aba0-41fd-8649-7315cb3fff48.png)

## Obszary

### Bramki

W dolnej części naszej aplikacji znajdują się wszystkie dostępne bramki, domyślne oraz te które sami utworzymy

![image](https://user-images.githubusercontent.com/53522135/156900991-af8c9f73-0ab2-4ff2-af86-71f1c08a9b95.png)

### Wejścia/Wyjścia

Jak klikniemy na lewy pasek to pojawia nam się wejście. Domyślnie wyłączony, jeśli chcemy włączyć to naciskamy na niego scroll'em, a jak przesunąć to przytrzymać lewym przyciskiem myszki na szary trójkąt obok. 

![image](https://user-images.githubusercontent.com/53522135/156901514-2311c190-83cd-463d-90f9-685f114462e7.png)

Podobnie jest z paskiem po prawej części aplikacji, naciskając pojawiają nam się wyjścia. Je również możemy przesuwać przytrzymując za szary trójkąt. 

![image](https://user-images.githubusercontent.com/53522135/156901857-7709e552-ed73-4371-a8ec-0cc6272e6a75.png)

Chcąc skasować lub nadać nazwę wystarczy nacisnąć prawym przyciskiem myszki na uchwyt danego wejścia/wyjścia.

![image](https://user-images.githubusercontent.com/53522135/156901635-ad090cfb-0d9f-42dd-91ff-5583f8de6c22.png)

### Menu

Na górnym pasku są przyciski od konfiguracji aplikacji

![image](https://user-images.githubusercontent.com/53522135/156901065-c4b8ecb9-f133-4c07-bee7-bcf8ed1450c4.png)

#### Zapisz bramkę

Jak klikniemy Zapisz bramkę, to wyskakuje nam okno z możliwością nadania nazwy i koloru dla nowej bramki.
Zostanie utworzona nowa bramka na podstawie obecnego stanu obszaru roboczego.

![image](https://user-images.githubusercontent.com/53522135/156902135-582bd395-19d6-48e2-9294-aaaffe60c5ee.png)

![image](https://user-images.githubusercontent.com/77996376/157032752-4b269eae-47eb-4f09-b876-628e4a86d135.png)

Nowa bramka pojawi nam się na dolnym pasku.

![image](https://user-images.githubusercontent.com/77996376/157032801-bcd32fc6-2a92-4c5b-b0ab-f41157b5e8d0.png)

#### Wyczyść

Jeśli chcemy wyczyścić obszar roboczy, wystarczy kliknąć na przycisk Wyczyść na górnym pasku.

![image](https://user-images.githubusercontent.com/53522135/156902270-a2dd7f4e-6113-4cfe-8cf1-78b157de0ac5.png)

![image](https://user-images.githubusercontent.com/53522135/156902275-1790f848-4f70-4536-ae22-eaa89640bb77.png)

#### Projekt

Klikając Projekt, możemy zmieniać, dodawać lub kasować nasze projekty. 

![image](https://user-images.githubusercontent.com/53522135/156902313-32e637ab-6433-48c0-ae09-4573f5e4faa3.png)

![image](https://user-images.githubusercontent.com/77996376/156936291-627641bc-3a88-4f63-af26-5fc70b1e6894.png)

#### Ustawienia

Klikając 'ustawienia', pojawia nam się okno do personalizacji.

![image](https://user-images.githubusercontent.com/53522135/156901096-e65684fe-863e-46b9-b59f-bf8b9f67e2b3.png)

Możemy zmienić długość interwał czasowy z jakim odświeżany jest sygnał bramek, rozmiar siatki lub całkowicie ją wyłączyć, oraz ustawienie czy pokazywać nazwy wejść/wyjść. 

![image](https://user-images.githubusercontent.com/77996376/156936222-903bb3e8-aec1-4378-9ed1-6f161da69aae.png)

## Bramki i połączenia

Jeśli chcemy zastosować jakąś bramkę, to wystarczy ją przeciągnąć na obszar roboczy, a jak skasować z obszaru to ją z powrotem przeciągnąć na dolny pasek.

![image](https://user-images.githubusercontent.com/53522135/156901459-10adc465-1bc8-46e5-957a-e228ded8b50d.png)

Chcąc połączyć bramkę z wejściem/wyjściem, naciskamy najpierw na wejście, a następnie na któreś z wejść bramki. Tak samo jest w przypadku wyjścia. Jeśli chcemy skasować połączenie wystarczy w nie kliknąć.

![image](https://user-images.githubusercontent.com/53522135/156901933-188ddb5d-f4c6-47cc-8b16-2f5e756a7823.png)

## Grupy

Jeśli mamy dwa lub więcej wejść możemy je zgrupować, przenosząc jedno na drugie. 

![image](https://user-images.githubusercontent.com/53522135/156923631-85ce5153-65ab-4d90-83aa-13da968d2e0e.png)

Poszczególne piny grupy możemy usunąć klikając w nie prawym przyciskiem myszy

![image](https://user-images.githubusercontent.com/77996376/157032934-a729e22c-f0eb-4f20-bca5-1d939ecea640.png)

Wartości poszczególnych bitów takiego elementu będą tworzyły liczbę wyświetlaną wyżej.

![image](https://user-images.githubusercontent.com/77996376/156936038-b3663904-d7d5-4e3c-bed9-de2be7cdf428.png)

Klikając prawym przyciskiem myszki na grupę, możemy nadać jej nazwę, skasować ją lub zmienić najstarszy bit na bit znaku,

![image](https://user-images.githubusercontent.com/77996376/157033112-0e06c4d7-64f9-4891-808e-b60e535ac8ac.png)

Gdy klikniemy 'Bit Znaku', ostatni bit będzie traktowany jako bit znaku, czyli, że wartość będzie ujemna, gdy przyjmie wartość 1. Wyświetlacz zmieni kolor na bordowy.

![image](https://user-images.githubusercontent.com/77996376/157033163-8c98ab3a-a9db-49c4-b78c-54a10570e448.png)

Małym przyciskiem pod wyświetlaczem, możemy zwinąć cały wielobitowy element, zostawiając sam wyświetlacz z liczbą

![image](https://user-images.githubusercontent.com/77996376/156936140-e9d483ad-543d-4e9c-8dce-fcab16aee1c5.png)
![image](https://user-images.githubusercontent.com/77996376/156936155-15091ca5-46ac-4eb3-b35b-212c8b2b598a.png)
