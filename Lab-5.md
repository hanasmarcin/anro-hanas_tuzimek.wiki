# Laboratorium 5
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła IKIN, który rozwiązuje kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Dodatkowo należało zwizualizować działanie systemu w RVIZ, nanosząc na scenę przykładową trajektorię, po której poruszał się robot. Trajektoria miała pozostawiać ślad w postaci smugi. 

## Opis systemu
### IKIN
Węzeł został stworzony w języku Python, rozwiązuje on kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Algorytm rozwiązujący kinematykę odwrotną jest algorytmem analitycznym bez użycia numerycznych algorytmów KDL. Węzeł nie uwzględnia orientacji końcówki przy wyznaczaniu położenia stawów. Interesuje nas tylko osiąganie zadanego położenia (translacji). Węzeł korzysta z parametrów zdefiniowanych w rosparam. Rozkazy dla węzła pochodzą z węzła interpolacji trajektorii w przestrzeni operacyjnej. Wyznaczone położenie stawów przesyłane jest do robot_state_publisher, w przypadku gdy położenia nie jest możliwe, węzeł IKIN nie publikuje nowej pozycji zadanej tylko sygnalizuje błąd.


 interpoluje trajektorie w przestrzeni konfiguracyjnej. Węzeł jint obsługuje zdalnie wywoływaną procedurę, dla której został utworzony dedykowany service jint_control_srv określający struktury wykorzystywane do komunikacji. Węzeł przyjmuje położenia zadane stawów oraz czas ruchu. W odpowiedzi na rozkaz węzeł określa status interpolacji, który może być odesłany po jej poprawnym zakończeniu, albo zaraz po otrzymaniu rozkazu w przypadku, w którym interpolacja nie była możliwa. Po otrzymaniu poprawnego rozkazu węzeł jint publikuje kolejne położenie uzyskane z interpolacji ruchu na topicu i przesyła je do węzła robot_state_publisher. Następnie działanie systemu wizualizowane jest w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/jint.1.png)
Rozkazy dla węzła IKIN mają pochodzić z węzła interpolacji trajektorii w przestrzeni operacyjnej, a wyznaczone położenie stawów przesyłane są do robot_state_publisher.

## Instrukcja uruchomienia systemu
Aby uruchomić systemy opisujące roboty należy w oknie terminala wprowadzić następujące polecenia. Kolejne polecenia należy wywołać z osobnych terminali.
### IKIN
    roslaunch lab2 displayikin.launch
    rosrun lab2 oint.py
    rosrun l2 ikin.py
    rosrun lab2 ikin_client.py 0
Uwaga: W ostatnim poleceniu parametr określa trajektorię ruchu końcówki, 0 - trajektoria jest prostokątem, 1 - trajektoria jest elipsą.
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/jint2.png)
### oint
    roslaunch lab2 displayoint.launch
    rosrun lab2 oint.py
    rosservice call /oint_control_srv 2 2 0.7 30
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/oint2.png)

## Testy

W celu sprawdzenia poprawności osiągania zadanej pozycji, w obydwu przypadkch, sprawdzaliśmy czy pozycja zadawana z obu węzłów jest poprawna, dzięki poleceniu rqt_plot. W szczególności sprawdzona została ciągłość przebiegów wyjść interpolatorów trajektorii. Mogliśmy zaobserwować, że system działał poprawnie. Dla różnych parametrów wejściowych, różnych pozycji końcowych i czasu, robot lub układ odpowiednio zajmował swoje położenie oraz ruch trwał zadaną ilość czasu. Ciągłość przebiegów wyjść interpolatorów trajektorii była zachowana. Poprawne wyniki działania systemu mogliśmy zaobserwować w programie RVIZ oraz rqt_plot.
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/jint3.png)
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/oint3.png)
