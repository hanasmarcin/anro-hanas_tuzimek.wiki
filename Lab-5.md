# Laboratorium 5
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła IKIN, który rozwiązuje kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Dodatkowo należało zwizualizować działanie systemu w RVIZ, nanosząc na scenę przykładową trajektorię, po której poruszał się robot. Trajektoria miała pozostawiać ślad w postaci smugi. 

## Opis systemu
### IKIN
Węzeł został stworzony w języku Python, rozwiązuje on kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Algorytm rozwiązujący kinematykę odwrotną jest algorytmem analitycznym bez użycia numerycznych algorytmów KDL. Węzeł nie uwzględnia orientacji końcówki przy wyznaczaniu położenia stawów. Interesuje nas tylko osiąganie zadanego położenia (translacji).


 interpoluje trajektorie w przestrzeni konfiguracyjnej. Węzeł jint obsługuje zdalnie wywoływaną procedurę, dla której został utworzony dedykowany service jint_control_srv określający struktury wykorzystywane do komunikacji. Węzeł przyjmuje położenia zadane stawów oraz czas ruchu. W odpowiedzi na rozkaz węzeł określa status interpolacji, który może być odesłany po jej poprawnym zakończeniu, albo zaraz po otrzymaniu rozkazu w przypadku, w którym interpolacja nie była możliwa. Po otrzymaniu poprawnego rozkazu węzeł jint publikuje kolejne położenie uzyskane z interpolacji ruchu na topicu i przesyła je do węzła robot_state_publisher. Następnie działanie systemu wizualizowane jest w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/jint.1.png)
Węzeł /int_srv wywołuje usługę (zdalną procedurę). Po otrzymaniu poprawnego rozkazu węzeł jint publikuje kolejne położenie uzyskane z interpolacji ruchu na topicu i przesyła je do węzła robot_state_publisher.

### oint
Węzeł został stworzony w języku Python. Jest on analogicznym do węzła jint. Generuje, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej), jednak w tym przypadku przemieszczany układ nie jest w żaden sposób związany z robotem, nie jest w szczególności jego końcówką. Rozkaz dla węzła oint jest przesyłany w service oint_control_srv z konsoli. Następnie działanie systemu wizualizowane jest w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/oint1.png)

Rozkaz dla węzła oint jest przesyłany w service oint_control_srv z konsoli. Po otrzymaniu poprawnego rozkazu węzeł oint publikuje kolejne położenie uzyskane z interpolacji ruchu na topic
u i przesyła je do węzła robot_state_publisher. Wiadomość wysyłana do RVIZ jest typu PoseStamped z pakietu geometry_msgs.

## Instrukcja uruchomienia systemu
Aby uruchomić systemy opisujące roboty należy w oknie terminala wprowadzić następujące polecenia. Kolejne polecenia należy wywołać z osobnych terminali.
### jint
    roslaunch lab2 displayjint.launch
    rosrun lab2 jint_control_srv.py
    rosservice call /jint_control_srv 2 2 0.7 30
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
