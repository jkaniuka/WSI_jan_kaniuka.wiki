# Sprawozdanie Lab 1 i 2

# Zadanie 1 - budowa mapy  

Zgodnie z instrukcją uruchomiłem symulator robota **turtlebot3** w wersji **waffle_pi** w środowisku domowym. Następnie uruchomiłem dwa węzły ROS:  
* węzeł **SLAM** (jednoczesna lokalizacja i budowa mapy)  
* węzeł zdalnego sterowania z klawiatury  
Po zmniejszeniu prędkości robota zacząłem poruszać się nim po całym środowisku domowym w celu zbudowania mapy. Kolejne etapy tworzenia mapy przedstawiono na poniższych zdjęciach ekranu: 

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600012-5e5d258b-b882-41e4-9502-53069103809a.png" width="500" height="400"/> 
</div>  

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600073-6f01b11e-bc12-4672-92da-4c040c295b5b.png"/> 
</div>




Po skończonej eksploracji środowiska zapisałem utworzoną mapę - otrzymałem dwa pliki wynikowe:
* house.pgm (właściwa mapa)
* house.yaml (plik z danymi dotyczącymi rozdzielczości, położenia środka mapy itd.)

Następnym krokiem było sprawdzenie, czy mapa została zapisana poprawnie i czy można ją wczytać. Uruchomiłem w tym celu system nawigacji z podaną ścieżką do zapisanej wcześniej mapy. Mapa została załadowana poprawnie (rys. poniżej). Uruchomiony został kakże **_planer lokalny, planer globalny, mapa kosztów oraz filtr cząsteczkowy AMCL_**

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600150-40a805dd-42f6-462d-a29f-aae7d8f0fc64.png"/> 
</div>




# Uruchmanianie programów zaimplementowanych w ramach zadań 2,3,4:  
:warning: Konieczne jest ustawienie zmiennej środowiskowej **export TURTLEBOT3_MODEL=waffle_pi**   
:arrow_right: w pierwszej konsoli `roslaunch turtlebot3_gazebo turtlebot3_house.launch`    
:arrow_right: w drugiej konsoli `roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=<bezwzględna-ścieżka-do-mapy-z rozszerzeniem-yaml>`   
:arrow_right: w trzeciej konsoli wpisujemy komendę uruchamiającą węzeł/kilka węzłów (_roslaunch_), która jest podana w opisie każdego z zadań poniżej   

# Zadanie 2 - ruch do zadanego pokoju  

Zadanie polega na napisaniu węzła, który wyznaczy odpowiedni cel ruchu (konkretny pokój) dla systemu nawigacji oraz zleci ruch do tego celu w środowisku domowym.
Cel ruchu zostanie podany węzłowi jako argument przy uruchomieniu
węzła. Polecenie ruchu należy wydawać przy wykorzystaniu interfejsu akcji ROS.  

* Implementacja węzła wyznaczającego cel ruchu dla systemu nawigacji znajduje się w pliku **src/go_to_room.cpp**.
* Cel ruchu jest przekazywany do węzła jako argument (**arg**) z linii komend, który jest następnie pobierany przez węzeł jako parametr (**param**).
* Na podstawie wartości argumentu (tzn. nazwy pokoju) zadawany jest odpowiedni cel nawigacji.
* Do uruchomienia węzła utworzono dedykowany plik **launch**. Komenda uruchamiająca węzeł:  
`roslaunch package_303762 navigate_to_room.launch room:=<target_room>`  
, gdzie `<target_room>` przyjmuje wartości: _office, cafeteria, dumpster, kitchen, dressing_room, bathroom_.  
Poniżej widoczne jest zdjęcie ekranu z zaplanowaną trasą dojazdu do przebieralni (_dressing_room_):  

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600234-415b82a9-8bf8-42c3-a58c-da27ea93ff2b.png"/> 
</div>


### Widok okna terminala z którego zadano polecenie: 

1. Uruchomienie węzła z poziomu konsoli wraz z przekazaniem argumentu:  

![image](https://user-images.githubusercontent.com/80155305/163600292-31ace736-f627-4b5b-979e-cdaf832f2c78.png)  

2. Argument zostaje wczytany jako parametr.  
![image](https://user-images.githubusercontent.com/80155305/163600310-0acca4fa-9af7-431d-aaf1-0e8f839da2ff.png)

3. W konsoli mamy potwierdzenie rozpoczęcia oraz zakończenia wykonywania zleconej akcji.    
![image](https://user-images.githubusercontent.com/80155305/163600330-a0ddfce7-8e14-4b96-8bd3-be72642ec3ac.png)




# Zadanie 3 - analiza danych ze skanera laserowego  

Wynikiem tego zadania jest publikowanie przetworzonych danych ze skanera laserowego. Dane
ze skanera laserowego są publikowane na temacie `/scan`. Węzeł utworzony w tym zadaniu na subskrybować temat `/scan` i publikować `/vacuum_sensors`. Na tym temacie mają byc publikowane wiadomości składające się z **_n_** wartości typu _float_. Każda z wartości powinna być równa najniższej odległości pewnego wycinka obszaru badanego przez skaner. W ten sposób ze skanera powinniśmy otrzymać **_n_** czujników sektorowych.  

Na wstępie sprawdzono strukturę wiadomości przesyłanej na temacie `/scan`. Okazało się, że jest to wiadomość typu **_sensor_msgs/LaserScan_**

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600384-c097884c-0de6-4b9a-a707-12c04c36ce3d.png"/> 
</div>




Następnie sprawdzono, jakie pola zawiera ten typ wiadomości:  
    
<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600438-b63bed0a-db3c-4a4d-8678-47d3941c7d69.png"/> 
</div>



* Implementacja węzła przetwarzającego wiadomości z tematu `/scan` znajduje się w pliku **src/process_scan_data.cpp**. 
* Utworzono dedykowaną strukturę wiadomości (**scan_min_array.msg**) zawiarającą listę odczytów z czujników sektorowych. Struktura zawiera jedno pole - listę liczb w formacie _float32_. 
* Węzeł uruchamiany jest przez plik w formacie **_.launch_**, a liczba _"czujników sektorowych"_ przekazywana jest jako argument. Przykładowe wywołanie z linii poleceń:  
`roslaunch package_303762 read_scan.launch num_of_sectors:=<number of sectors (int type)>` 
* Obszar wokół robota dzielony jest na sektory o jednakowym rozmiarze. Położenie sektorów omówiono w dalszej części raportu.   
* Częstotliwość nadawania wiadomości na teamcie `/vacuum_sensors` dobrano tak, aby była równa częstotliwości z jaką publikowane są wiadomości na temacie `/scan` tzn. 5 Hz - poniżej widoczny jest zrzut ekranu z odczytania wartości częstotliwości.

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600478-7231b551-496d-40d3-96bb-d90650a8c8db.png"/> 
</div>



Testy systemu dla różnych pozycji robota w środowisku przebiegły pomyślnie:   
* podział na 2 sektory (pierwszy czujnik sektorowy obejmuje całą lewą stronę robota, a drugi czujnik obejmuje całą prawą stronę)

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600522-25d9b8a3-d923-4229-b6c3-c00d341fe8c2.png"/> 
</div>



* podział na 4 sektory (każdy z czujników obejmuję ćwiartkę obszaru wokół robota - wykryto przeszkodę w obszarze 1 oraz 3)

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600571-126bd1e2-a081-4c07-9794-c190a3b67994.png"/> 
</div>




# Zadanie 4 - Odkurzanie zadanego pokoju  

Należy napisać węzeł ROS, który zada cel ruchu do pokoju wskazanego w argumencie węzła oraz
będzie zadawał kolejne cele, które poprowadzą robota przez zadany pokój tak, aby odkurzyć
możliwie dokładnie i szybko ten pokój. System powinien reagować na odpowiedzi systemu nawigacji:  
* subskrybować wiadomości na temacie `/move_base/status`  
* wysyłać kolejny cel w razie gdyby serwer zwrócił status PREEMPTED(2), ABORTED(4), REJECTED(5)  

- Rozwiązanie zadania zacząłem od implementacji algorytmu, który wygeneruje listę kolejnych pozycji robota, których sukcesywne osiąganie powinno pozwolić na odkurzenie pokoju. Algorytm utworzono w osobnym pliku **_.cpp_** (jest on niezależny od ROS) i utworzono plik nagłówkowy **_.hpp_**, który jest dołączany w głównym pliku (`src/clean_room.cpp`), gdzie znajduje się węzeł ROS.
- Algorytm jest uniwersalny. Aby wyznaczyć listę kolejnych, pośrednich pozycji robota należy podać jedynie punkt startowy oraz punkt końcowy, które znajduje się po przekątnej.
- Algorytm wyznacza kolejne punkty (wraz z optymalną orientacją robota) bazując na wymiarach pokoju oraz na średnicy robota (zakładam, że pod robotem jest odkurzacz, który pokrywa obszar o promieniu robota).

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600767-9244c47e-6bc9-4152-bac9-d37f16755bf9.png"/> 
</div>




- Działanie głównego węzła ROS (`src/clean_room.cpp`) najprościej opisać poniższym diagramem.

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600655-8b561575-c548-4451-b3be-9229ef237708.png"/> 
</div>


**Komentarz:**
* Czasami obserwowałem zachowanie polegające na tym, że zamiast dojechać do celu, który jest 0.5 metra obok robota, robot cofał się, aż napotkał za sobą przeszkodę. Wyświetlał się komunikat mówiący o tym, że _DWAPlanner_ nie mógł znaleźć ścieżki i po tym komunikacie robot od nowa planował ścieżkę do punktu i osiągał cel.  
* Po upłynięciu czasu, który ma robot na dojechanie do kolejnego celu, pierwotnie generowałem nowy cel (anulując poprzedni). Niestety, kiedy _DWAPlanner_ miał problem ze znalezieniem drogi do punktu, to w tym czasie pominięte zostało wiele celów (ponieważ były generowane z okresem równym limitowi czasu na dojazd do punktu). Kiedy na skutek opisanego zachowania robot pominie dwa cele, nowy cel nie jest generowany. Czekam aż robot dojedzie do ostatniego, zadanego celu lub do momentu gry na temacie `move_base/status` pojawi się status **ABORTED(4)**.

* Utworzono również drugi węzeł, który pobiera pozycję układu `/base_scan` (jest on idealnie w środku robota) względem układu `/map` i publikuje markery o promieniu równym promieniowi robota. Pozwala to na śledzenie postępów w zadaniu odkurzania. Aby markery były widoczne, należy je dodać w RViZ przed uruchomieniem docelowego węzła. 

* Działanie systemu można by poprawić poprzez dostrojenie parametrów plannera DWA.

* Do uruchomiania obu węzłów utworzono plik _**.launch**_. W konsoli należy wpisać:  
`roslaunch package_303762 start_cleaning.launch room_to_clean:=<target_room>`  
, gdzie `<target_room>` przyjmuje wartości: _office, cafeteria, dumpster, kitchen, dressing_room, bathroom_.  

* Poniżej widoczny jest zrzut ekranu po wykonaniu zadania odkurzania w pokoju ze śmietnikiem (**room_to_clean:=dumpster**).

<div align="center">
 <img src="https://user-images.githubusercontent.com/80155305/163600817-2a853451-e9a8-4cac-9bfb-8a6cad30e18b.png" width="500" height="400"/> 
</div>



