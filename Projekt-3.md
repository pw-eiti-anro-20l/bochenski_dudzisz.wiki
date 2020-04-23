# ANRO_laboratorium_3

## Zadanie

Zadanie laboratoryjne polegało stworzeniu węzłów NONKDL_DKIN oraz KDL_DKIN rozwiązujących prostą kinematykę manipulatora z poprzedniego zadania. Węzeł NONKDL_DKIN posługuje się metodami analitycznymi bez użycia pakietów KDL, podczas gdy KDL_DKIN już z nich korzysta. Należało porównać działanie obydwu sposobów ze sobą oraz z wizualizacją manipulatora przy pomocy robot_state_publisher.

## Instrukcja użytkownika

W komputerze z systemem Linux i zainstalowanymi pakietami ROS należy:
1. Pobrać pakiet lab3 z repozytorium git do folderu roboczego programu catkin.
2. Przejść do danego folderu roboczego catkin.
3. W jednym terminalu wykonać polecenie `source ./devel/setup.bash` a następnie `roslaunch lab3 rviz.launch`.
4. Otworzyć nowy terminal, przejść do folderu roboczego programu catkin i w nim wykonać `source ./devel/setup.bash` a następnie `roslaunch lab3 robot_state.launch`.
5. Pojawią się okna programów rviz - wziualizujące robota oraz joint_state_publisher pozwalające na zmianę parametrów wizualizacji (kątów stawów manipulatora).

## Dokumentacja

Jako język programowania wybrany został Python.

### Folder scripts

Znajdują się w nim następujące pliki:

* `dh2urdf.py` - skrypt napisany w języku Python przeliczający wartości notacji DH na używaną w plikach urdf potrzebnych do wizualizacji manipulatora. Został omówiony w poprzednim zadaniu laboratoryjnym (wiki -> projekt2).
* `nonkdl_dkin` - program realizujący węzeł NONKDL_DKIN. Składa się z następujących funkcji:
	* `getParams()` - wczytuje parametry DH z pliku json. Wykorzystana w głównym bloku programu przed główną pętlą.
	* `callback(data)` - przelicza parametry DH na macierz transformacji dla narzedzia manipulatora. Następnie wydziela z niej odpowiednio translację, orientację i zapisuje je w odpowiednie pola obiektu klasy `PoseStamped`, który następnie jest publikowany. Wykorzystana w funkcji `nonkdl_dkin()`.
	* `nonkdl_dkin()` - funkcja kolejno:
	1. Inicjuje nowy węzeł o nazwie NONKDL_DKIN.
	2. Subskrybuje temat "joint_states", a w przypadku odebrania wiadomości wywołuje funkcję `callback(data)`.
	3. Utrzymuje nasz węzeł przy życiu funkcją `rospy.spin()`.

W głównym ciele programu wywoływane są następująco `getParams()` oraz `nonkdl_dkin()`.

* `kdl_dkin` - program realizujący węzeł KDL_DKIN przy użyciu pakietu PyKDL. Skłąda sie z funkcji:
	* `getParams()` - wczytuje parametry DH z pliku json. Wykorzystana w głównym bloku programu przed główną pętlą.
	* `callback(data)` - przy pomocy pakietu PyKDL tworzy łańcuch stawów robota z podanych do funkcji parametrów. Następnie rozwiązuje łańcuch obliczając pozycję końcówki manipulatora. Pozycja ta i orientacja są zapisywane do obiektu klasy `PoseStamped`, a następnie obiekt jest publikowany.
	* `kdl_dkin()` - funkcja kolejno:
	1. Inicjuje węzęł o nazwie KDL_DKIN.
	2. Subskrybuje temat "joint_states", a w przypadku odebrania wiadomości wywołuje funkcję `callback(data)`.
	3. Utrzymuje nasz węzeł przy życiu funkcją `rospy.spin()`.

W głównym ciele programu wywoływane są następująco `getParams()` oraz `kdl_dkin()`.

### Folder launch

* `robot_state.launch`:

1. Wczytuje do serwera parametrów plik urdf generując go przy pomocy programu xacro z pliku lab3/urdf/robot.xacro:
`<param name="robot_description" command="xacro '$(find lab3)/urdf/robot.xacro'"/>`
2. Uruchamia węzły:
* `joint_state_publisher`
* `robot_state_publisher`
* `NONKDL_DKIN` - jako skrypt `nonkdl_dkin.py`
* `KDL_DKIN` - jako skrypt `kdl_dkin.py`

* `rviz.launch` - uruchamia program rviz jako węzeł ROS z argumentem, którym jest plik konfiguracyjny lab3/rviz/config.rviz.

### Folder urdf

Zawiera pliki:

* `robot.xacro` - plik xacro używany do wygenerowania modelu manipulatora w formacie urdf. Identyczny jak użyty w zadaniu lab2 przy niestatycznym robocie.

* `robot_generated.urdf` - plik urdf wygenerowany z pliku `robot.xacro`.

### Folder param_files

Jak w zadaniu lab2. 

* `dh_file.json` - plik json parametrów w notacji DH.
* `urdf_params.yaml` - plik yaml parametrów w formacie obsługiwanym przez xacro dla pliku urdf.

## Struktura systemu

System manipulatora przedstawia schemat:

![Communication scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab3/images/struktura.png)

Graf nie ukazuje subskrybentów tematów `nonkdl_dkin_msgs` i `/kdl_dkin_msgs`. Widoczne są na nim węzły:

* `joint_state_publisher` - umożliwia zmiany kątów robota. Pełni funkcję nadawcy (publisher) wysyłając wiadomości na temat `/joint_states`, które są odbierane przez kolejne węzły.
* `robot_state_publisher` - subskrybuje temat `/joint_states` (subscriber), aktualizuje stan robota i wysyła wiadomość na temat `/tf` komunikujac się z węzłem `n_rviz`, aby ten mógł zwizualizować manipulator.
* `NONKDL_DKIN` - subskrybuje temat `joint_states`. W przypadku odebrania wiadomości aktualizuje stan narzędzia manipulatora (przy użyciu algorytmów zawartych w skrypcie `nonkdl_dkin.py`), a następnie wysyła wiadomość pod temat `/nonkdl_dkin_msgs`. Na podstawie tych wiadomości wizualizowana będzie wskazówka `Pose1` w programie rviz.
* `KDL_DKIN` - subskrybuje temat `joint_states`. W przypadku odebrania wiadomości aktualizuje stan narzędzia manipulatora (przy użyciu algorytmów zawartych w skrypcie `kdl_dkin.py`), a następnie wysyła wiadomość pod temat `/kdl_dkin_msgs`. Na podstawie tych wiadomości wizaualizowana będzie wskazówka `Pose2` w programie rviz.
* `n___rviz` - wizalizuje manipulator w zależności od zadanych katów. Program rviz wyświetla również wskazówki `Pose1` i `Pose2` odpowiadające ustawieniom narzędzia manipulatora obliczanym odpowiednio przez węzły `NONKDL_DKIN` i `KDL_DKIN`.

## Rezultat

Zmieniając w programie joint_state_publisher wartości kątów widać, że położenie manipulatora zmienia się. Zmieniają się również pozycje wskazówek `Pose1` (kolor biały) i `Pose2` (kolor żółty) obrazujące położenie wyznaczone przez węzły `NONKDL_DKIN` i `KDL_DKIN`. Widać, że `Pose1` i `Pose2` nadążają za manipulatorem oraz pokrywają się świadcząc, że wszystkie trzy metody obliczania pozycji manipulatora dają ten sam wynik.

![Robot](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab3/images/dzialanie_rviz.png)

Dokładne porównanie współrzędnych x, y i z obliczanych przez węzły `NONKDL_DKIN` oraz `KDL_DKIN` znajduje się na wykresach poniżej:

![x](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab3/images/wykres1.png)

![y](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab3/images/wykres2.png)

![z](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab3/images/wykres3.png)

Wyrysowane współrzędne pokrywają się, co świadczy o takim samym działaniu obydwu węzłów.