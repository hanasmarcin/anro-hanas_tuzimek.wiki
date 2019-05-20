# Laboratorium 4
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła jint, który interpoluje trajektorię w przestrzeni konfiguracyjnej oraz analogiczny węzeł oint, który generuje, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej). Dodatkowo należało zwizualizować działanie systemu w RVIZ, nanosząc na scenę przykładową trajektorię, po której poruszał się robot.
## Opis systemu
### jint
Węzeł został stworzony w języku Python, interpoluje trajektorie w przestrzeni konfiguracyjnej. Węzeł jint obsługuje zdalnie wywoływaną procedurę, dla której został utworzony dedykowany service jint_control_srv określający struktury wykorzystywane do komunikacji. Węzeł przyjmuje położenia zadane stawów oraz czas ruchu. W odpowiedzi na rozkaz węzeł określa status interpolacji, który może być odesłany po jej poprawnym zakończeniu, albo zaraz po otrzymaniu rozkazu w przypadku, w którym interpolacja nie była możliwa. Po otrzymaniu poprawnego rozkazu węzeł jint publikuje kolejne położenie uzyskane z interpolacji ruchu na topiku i przesyła je do węzła robot_state_publiher. Następnie działanie systemu wizualizowane jest w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/nonkdlpol.png)

!!!!!!!!tu jakieś głupoty o tych połączniach!!!!!!!!
Węzeł otrzymuje z tematu joint_state_publisher wiadomości typu sensor_msgs, a publikuje na temacie n_k_axes wiadomości typu geometry_msgs.
### oint
Węzeł został stworzony w języku Python. Jest on analogicznym do węzła jint. Generuje, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej (Kartezjańskiej), jednak w tym przypadku przemieszczany układ nie jest w żaden sposób związany z robotem, nie jest w szczególności jego końcówką. Rozkaz dla węzła oint jest przesyłany w service oint_control_srv z konsoli. Następnie działanie systemu wizualizowane jest w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kdlpol.png)

!!!!!!!!tu jakieś głupoty o tych połączniach!!!!!!!!
Węzeł otrzymuje z tematu joint_state_publisher wiadomości typu sensor_msgs, a publikuje na temacie k_axes wiadomości typu geometry_msgs.

## Instrukcja uruchomienia systemu
Aby uruchomić systemy opisujące roboty należy w oknie terminala wprowadzić następujące polecenia:
### NONKDL_DKIN.py
    roslaunch lab2 displaynkdl.launch
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/nkdl.png)
### KDL_DKIN.py
    roslaunch lab2 displaykdl.launch
    python KDL_DKIN.py

Polecenia należy wywołać z osobnych terminali.

![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kdl.png)

## Testy

W celu sprawdzenia poprawności systemu przetestowaliśmy rozwiązanie w programie RVIZ.  Sprawdziliśmy zgodność pozycji końcówki manipulatora z poszczególnymi węzłami, odczytując pozycje w programie RVIZ. System poprawnie odczytywał wartości z tableli D-H oraz robot poprawnie zajmował pozycję z określonych przez nas zakresów ruchu w poszczególnych węzłach. Zmiany ich wartości odbywały się poprzez zadawanie różnych wartości odpowiednimi suwakami. Podczas testów mogliśmy zaobserwować, że układy współrzędnych związane z końcówką były zgodne co do położenia i orientacji. Świadczy to o poprawnym działaniu tego systemu.

![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/test.png)

W celu sprawdzenia poprawności osiągania zadanej pozycji, w obydwu przypadkch, sprawdzaliśmy czy pozycja zadawana z obu węzłów jest poprawna, dzięki poleceniu rqt_plot. W szczególności sprawdzona została ciągłość przebiegów wyjść interpolatorów trajektorii. Mogliśmy zaobserwować, że system działał poprawnie. Dla różnych parametrów wejściowych, różnych pozycji końcowych i czasu, robot lub układ odpowiednio zajmował swoje położenie oraz ruch trwał zadaną ilość czasu. Ciągłość przebiegów wyjść interpolatorów trajektorii była zachowana. Poprawne wyniki działania systemu mogliśmy zaobserwować w programie RVIZ oraz rqt_plot.

![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/wykres.png)
