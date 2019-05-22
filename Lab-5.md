# Laboratorium 5
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła IKIN, który rozwiązuje kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Dodatkowo należało zwizualizować działanie systemu w RVIZ, nanosząc na scenę przykładową trajektorię, po której poruszał się robot. Trajektoria miała pozostawiać ślad w postaci smugi. 

## Opis systemu
### IKIN
Węzeł został stworzony w języku Python, rozwiązuje on kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy. Algorytm rozwiązujący kinematykę odwrotną jest algorytmem analitycznym bez użycia numerycznych algorytmów KDL. Węzeł nie uwzględnia orientacji końcówki przy wyznaczaniu położenia stawów. Interesuje nas tylko osiąganie zadanego położenia (translacji). Węzeł korzysta z parametrów zdefiniowanych w rosparam. Rozkazy dla węzła pochodzą z węzła interpolacji trajektorii w przestrzeni operacyjnej. Wyznaczone położenie stawów przesyłane jest do robot_state_publisher, w przypadku gdy położenia nie jest możliwe, węzeł IKIN nie publikuje nowej pozycji zadanej tylko sygnalizuje błąd.

#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/pol.png)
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
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kwadrat.png)

## Testy

W celu sprawdzenia poprawności osiągania zadanej pozycji porównaliśmy w RVIZ, dwie pozycje, wyznaczoną przez węzeł interpolacji trajektorii w przestrzeni operacyjnej oraz pochodzącą z robot_state_publisher. W tym celu wysyłaliśmy szereg rozkazów dla węzła interpolacji trajektorii w przestrzeni operacyjnej sprawdzając poprawność wykonania zadania. Przetestowaliśmy również uch końcówki po prostokącie i elipsie. Trajektoria zostawiała po sobie ślad, co możemy zobaczyć na poniższych rysunkach. Mogliśmy zaobserwować, że system działał poprawnie. Końcówka zajmowała odpowiednie położenia, a po śladzie trajektorji widzieliśmy, że ruch po prostokącie i elipsie odbywał się prawidłowo. Poprawne wyniki działania systemu mogliśmy zaobserwować w programie RVIZ oraz rqt_plot.
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kwadrat.png)
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/elipsa.png)
