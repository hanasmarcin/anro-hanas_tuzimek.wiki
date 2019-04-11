# Laboratorium 2
## Cel zadania:
Tworzymy program (może korzystać z ROS), w którym przeliczymy parametry DH na reprezentacje rotacji adekwatną dla URDF (RPY lub kwaternion).
Tworzymy plik URDF robota o zadanych parametrach w notacji Denavita-Hartenberga.
Parametry takie jak długość członów powinny być wczytywane z serwera parametrów.
W pierwszym podejściu traktujemy stawy jako zablokowane.
Tworzymy plik roslaunch i wizualizujemy robota w RVIZ, z użyciem robot_state_publisher.
Tworzymy drugi plik URDF z ruchomymi stawami.
Tworzymy drugi plik roslauch, który uruchomi joint_state_publisher do poruszania stawami.
Oba pliki roslaunch uruchamiamy w oddzielnych konsolach. Pierwszy uruchamia RVIZ i jest stale uruchomiony, o ile nie zmienia się plik URDF. Drugi uruchamia pozostałe części systemu.
## Opis plików źródłowych
### jsonToUrdf.py
Ten skrypt napisany w pythonie służy do zamiany notacji D-H na reprezentacje, która będzie wykorzystywana w URDF - dla translacji jest to xyz, a dla rotacji - rpy. Najpierw z pliku parametrów w formacie json wczytywane są wartości notacji D-H, następnie, na podstawie wczytanych parametrów, dla każdego z trzech przekształceń, tworzone są odpowiednie macierze - dwie rotacji (dla kątów theta i alfa) oraz dwie translacji (przesunięcia wzdłuż osi x i z). Następnie są one przez siebie mnożone - otrzymujemy w ten sposób macierz przekształcenia jednorodnego. Następnie z niej, za pomocą odpowiednich komend, otrzymywane są parametry xyz i rpy, które następnie są zapisywane do pliku w formacie yaml.
### Henio-robot-still.urdf
W tym pliku opisana jest budowa robota który nie porusza się, lecz położenie, rotacja i długość jego członów pobierana jest z pliku yaml. Opisany robot posiada 3 stopnie swobody oraz składa się z elementu bazowego, 2 członów i 2 złącz. Są one ze sobą połączone za pomocą 4 stawów.
### dis.launch
Jest to plik launch, który uruchamia robota z pliku Henio-robot-still.urdf poprzez uruchomienie programu RVIZ oraz robot_state_publisher.
### dh.json
W tym pliku definiujemy tablicę D-H dla robota opisanego programem Henio-robot-still.urdf
### Henio-robot.urdf
W tym pliku opisana jest budowa robota którego człony mogą zmieniać położenie oraz rotację. Ustawianie członów odbywa się za pomocą joint_state_publisher dzięki czemu użytkownik może zadawać określoną pozycję końcówki. Opisany robot posiada 3 stopnie swobody oraz składa się z elementu bazowego, 2 członów i 2 złącz. Są one ze sobą połączone za pomocą 4 stawów.
### display.launch
Jest to plik launch, który uruchamia robota z pliku Henio-robot.urdf poprzez uruchomienie programu RVIZ, robot_state_publisher oraz joint_state_publisher.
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