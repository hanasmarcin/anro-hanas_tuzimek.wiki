# Laboratorium 3
## Cel zadania:
Celem zadania było rozwinięcie systemu z poprzedniego laboratorium, rozszerzając istniejący już pakiet. Modyfikacja polegała na stworzeniu węzła NONKDL_DKIN, który będzie rozwiązywał prostą kinematykę manipulatora metodą analityczną bez użycia KDL oraz analogicznego węzła KDL_DKIN z użyciem KDL. Następnie należało przetestować rozbudowany system.
## Opis systemu
### NONKDL_DKIN
Węzeł został stworzony w języku Python. Otrzymuje on położenie zadane stawów z węzła joint_state_publisher. Następnie rozwiązuje prostą kinematykę manipulatora metodą analityczną bez użycia KDL. Rezultat, czyli pozycje końcówki, publikuje na temacie n_k_axes, a następnie jest on wizualizowany w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/nonkdlpol.png)
### KDL_DKIN
Węzeł został stworzony w języku Python. Jest on analogicznym do węzła NONKDL_DKIN, różnica polega na tym, że w tym wypadku kożystamy z KDL. Otrzymuje on położenie zadane stawów z węzła joint_state_publisher. Następnie rozwiązuje prostą kinematykę manipulatora z użycia KDL. Rezultat, czyli pozycje końcówki, publikuje na temacie k_axes, a następnie jest on wizualizowany w programie RVIZ.
#### SCHEMAT POŁĄCZEŃ
![](https://github.com/pw-eiti-anro-19l/anro-hanas_tuzimek/blob/master/kdlpol.png)
## Instrukcja uruchomienia systemu
Aby uruchomić systemy opisujące roboty należy w oknie terminala wprowadzić następujące polecenia:
### Henio-robot.urdf
    roslaunch lab2 display.urdf
![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/56618773_313088462694756_5007455035571830784_n(1).png)
### Henio-robot-still.urdf
    roslaunch lab2 dis.urdf
![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/56795643_2163847703697100_2645894845851238400_n.png)

## Schematy połączeń węzłów
![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/56456150_851510965192544_5667668191313133568_n.png)
W przypadku robota z nieruchomymi stawami, węzeł robot_state_publisher wysyła wiadomości typu tf (z informacjami o położeniach) do węzła rviz.

![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/56588529_2099631373486375_8026989088164806656_n.png)

W przypadku robota z ruchomymi stawami, węzeł robot_state_publisher wysyła wiadomości typu tf_static (z informacjami o położeniach) do węzła rviz. Dodatkowo, występuje węzeł joint_state_publisher, odpowiedzialny za sterowanie węzłami. Wysyła on wiadomości typu joint_states (z informacją o węzłach) do robot_state_publisher.

## Testy
W celu sprawdzenia poprawności działania systemu Henio-robot po włączeniu go w programie RVIZ zadawaliśmy różne wartości odpowiednimi suwakami. Robot poprawnie zajmował pozycję z określonych przez nas zakresów ruchu w poszczególnych węzłach. W celu sprawdzenia poprawności osiągania zadanej pozycji sprawdzaliśmy pozycję poszczczególnych węzłach zapisywaną na wykresie poniżej, dzięki poleceniu rqt_plot.

![](https://raw.githubusercontent.com/pw-eiti-anro-19l/anro-hanas_tuzimek/master/polozenie1.png)

Natomiast celu sprawdzenia poprawności działania systemu Henio-robot-still zmienialiśmy wartości w macierzy D-H, po włączeniu go w programie RVIZ mogliśmy zaobserwować, że robot w zależności od zadanych parametrów zmieniał poprawnie długości swoich członów oraz kąty w poszczególnych węzłach.