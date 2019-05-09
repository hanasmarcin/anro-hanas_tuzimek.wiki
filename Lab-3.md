# Laboratorium 3
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła NONKDL_DKIN, który będzie rozwiązywał prostą kinematykę manipulatora metodą analityczną bez użycia KDL oraz analogicznego węzła KDL_DKIN z użyciem KDL. Następnie należało przetestować rozbudowany system.
## Opis systemu
### NONKDL_DKIN
Węzeł został stworzony w języku Python. Otrzymuje on położenie zadane stawów z węzła joint_state_publisher. Następnie rozwiązuje prostą kinematykę manipulatora metodą analityczną bez użycia KDL. Rezultat, czyli pozycje końcówki, publikuje na temacie n_k_axes, a następnie jest on wizualizowany w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/nonkdlpol.png)

Węzeł otrzymuje z tematu joint_state_publisher wiadomości typu sensor_msgs, a publikuje na temacie n_k_axes wiadomości typu geometry_msgs.
### KDL_DKIN
Węzeł został stworzony w języku Python. Jest on analogicznym do węzła NONKDL_DKIN, różnica polega na tym, że w tym wypadku kożystamy z KDL. Otrzymuje on położenie zadane stawów z węzła joint_state_publisher. Następnie rozwiązuje prostą kinematykę manipulatora z użyciem KDL. Rezultat, czyli pozycje końcówki, publikuje na temacie k_axes, a następnie jest on wizualizowany w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kdlpol.png)

Węzeł otrzymuje z tematu joint_state_publisher wiadomości typu sensor_msgs, a publikuje na temacie k_axes wiadomości typu geometry_msgs.

## Instrukcja uruchomienia systemu
Aby uruchomić systemy opisujące roboty należy w oknie terminala wprowadzić następujące polecenia:
### NONKDL_DKIN.py
    roslaunch lab2 display.launch
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/nkdl.png)
### KDL_DKIN.py
    roslaunch lab2 displaykdl.launch
    python KDL_DKIN.py

Polecenia należy wywołać z osobnych terminali.

![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kdl.png)

## Testy
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/calosc.png)

W celu sprawdzenia poprawności systemu przetestowaliśmy rozwiązanie w programie RVIZ, zestawiając działanie dwóch węzłów NONKDL_DKIN i KDL_DKIN z manipulatorem wizualizowanym na podstawie danych dostarczanych z robot_state_publisher. Sprawdziliśmy zgodność pozycji końcówki manipulatora z poszczególnymi węzłami, odczytując pozycje w programie RVIZ. System poprawnie odczytywał wartości z tableli D-H oraz robot poprawnie zajmował pozycję z określonych przez nas zakresów ruchu w poszczególnych węzłach. Zmiany ich wartości odbywały się poprzez zadawanie różnych wartości odpowiednimi suwakami. Podczas testów mogliśmy zaobserwować, że układy współrzędnych związane z końcówką były zgodne co do położenia i orientacji. Świadczy to o poprawnym działaniu tego systemu.

![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/test.png)

Testy uzupełniamy wydrukami położenia w przestrzenie konfiguracyjnej i operacyjnej. Testy te tradycyjnie należy zamieścić w dokumentacji. ????????????????????????????????????????

W celu sprawdzenia poprawności osiągania zadanej pozycji sprawdzaliśmy pozycję poszczczególnych węzłach zapisywaną na wykresie poniżej, dzięki poleceniu rqt_plot.

![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/polozenie1.png)
