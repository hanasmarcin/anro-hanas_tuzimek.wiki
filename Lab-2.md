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
### dis.launch
### Henio-robot.urdf
### display.launch
### dh.json
