# ANRO_laboratorium_5

## Zadanie

Zadanie laboratoryjne polegało na stworzeniu węzła `IKIN` mającego na celu rozwiązywanie zadania kinematyki odwrotnej dla rozwijanego na laboratorium systemu manipulatora.

## Instrukcja użytkownika

W komputerze z systemem Linux i zainstalowanymi pakietami ROS należy:
1. Pobrać pakiet lab5 z repozytorium git do folderu roboczego programu catkin.
2. Otworzyć 3 terminale; w każdym z nich przejść do danego folderu roboczego catkin i  wykonać polecenie `source ./devel/setup.bash`.
3. W pierwszym terminalu wykonać polecenie `roslaunch lab5 rviz.launch`.
4. W drugim terminalu wykonać polecenie `catkin_make install` a następnie `roslaunch lab5 rest.launch` by uruchomić węzeł umożliwiający rozwiązywanie kinematyki odwrotnej manipulatora.
5. Trzeci terminal umożliwia zdalne wywołanie procedury poleceniem:
* `rosservice call /oint_control_srv -- <x> <y> <z> <qx> <qy> <qz> <qw> <czas> <funkcja>` gdzie:
	* `x`, `y`, `z` - kolejne współrzędne w przestrzeni operacyjnej robota.
	* `qx`, `qy`, `qz`, `qw` - kolejne zadane końcowe kwaterniony. Zaleca się zadanie ich wartości kolejno `0 0 0 1`.
	* `czas` - czas, jaki ma zająć przemieszczenie do zadanej pozycji.
	* `funkcja` - rodzaj interpolacji - dostępne opcje to `linear` dla interpolacji liniowej i `quadratic`do interpolacji ruchu funkcją kwadratową.
Możliwe jest też testowanie za pomocą predefiniowanych kształtów - prostokąta i elipsy - następującym poleceniem:
* `rosrun lab5 ocmd.py <kształt> <liczba iteracji>`, gdzie:
	* `kształt` - określa rysowanie przez manipulator jeden z dostępnych kształtów: `rectangle` oraz `elipse` odpowiednio dla prostokąta i elipsy.
	* `liczba iteracji` - określa, ile razy robot ma narysować zadany kształt (ile razy końcówka przebędzie zadany tor).

## Dokumentacja

Jako język programowania wybrany został Python.

### Folder scripts

Zawiera pliki:

* `ikin.py` - program realizujący węzeł `IKIN`. Składa się z następujących funkcji:
	* `getParams()` - funkcja wczytuje do pamięci programu zawartość pliku `lab5/param_files/dh_file.json` zawierającego parametry robota w notacji DH.
	* `getRestrictions()` - funkcja wczytująca ograniczenia obrotu stawów manipulatora z pliku `lab5/restrictions.json`.
	* `checkRestrictions(theta, rest)` - funkcja sprawdzająca, czy obliczone przez program rozwiązanie odwrotnej kinematyki spełnia ograniczenia obrotu stawów manipulatora zawarte w pliku `restrictions.json`.
	* `fill_jointState(theta)` - funkcja tworząca obiekt klasy `JointState`, inicjalizująca jego najważniejsze pola i przekazująca do niego przekazany jej parametr `theta`.
	* `inverse_kinematics(data)` - funkcja zawierająca główny algorytm programu. Oblicza kąty, które powinny być zadane stawom manipulatora w zadaniu odwrotnej kinematyki. Wynik swojej pracy publikuje jako obiekt `JointState` na temacie `joint_state`.
	* `ikin()` - inicjalizuje węzeł `ikin` ustawiając go jako subskrybenta tematu `/oint_pose` (funkcją `inverse_kinematics`) i wprawia system w ruch poleceniem `rospy.spin()`.
	* oraz funkcji `__main__` umożliwiającej rozpoczęcie pracy.
* `nonkdl_dkin.py` - program realizujący węzeł `NONKDL_DKIN` opisany bardziej szczegółowo podczas jednego z poprzednich zadań. Na potrzeby tego zadania został zmodyfikowany tak, że uwzględnia końcówkę robota. Wyniki węzła można zwizualizować w programie `rviz` zaznaczając w nim opcję "Pose".
* `oint.py` - program realizujący węzeł `oint` dokładniej opisany podczas laboratorium 4. Poprzez wizualizację w programie `rviz` umożliwia porównanie wyników kinematyki odwrotnej oraz bezpośredniej interpolacji ruchu.

* `ocmd.py` - program umożliwiający rysowanie jednego spośród dwóch dostępnych kształtów za pomocą końcówki manipulatora. Zawiera funkcje:
	* `move_within_start_points(how)` - umożliwia ruch ramienia pomiędzy pozycją po pojawieniu się w programie `rviz` a pozycją startową do rysowania figur. Możliwy jest ruch w obie strony pomiędzy tymi pozycja, o czym decyduje parametr `how`.
	* `draw_rectangle(times)` - funkcja rysująca testowy prostokąt `times` razy.
	* `draw_elipse(times)` - funkcja rysująca testową elipsę `times` razy.
	* `__main__` - główna funkcja. Należy pamiętać o dwóch argumentach wywołania programu - rectangle/elipse oraz liczbę naturalną oznaczającą, ile razy końcówka robota przemieści się po zadanym torze.
	
### Folder launch 
* `rviz.launch` - powoduje uruchomienie programu `rviz` w konfiguracji zapisanej w pliku `lab5/rviz/config.rviz` powodującej skonfigurowanie i domyślne wyświetlenie wszystkich potrzebnych w zadaniu elementów.

* `rest.launch` - uruchamia węzły:
	* `joint_state_publisher` 
	* `robot_state_publisher`
	* `oint`
	* `IKIN`
	* `NONKDL_DKIN`

### Folder srv

Zawiera pliki:

* `OintServiceStruct.srv` - plik definiujący strukturę usługi wykorzystywanej do komunikacji z węzłem `oint`.

### Folder urdf

Zawiera pliki:

* `robot.xacro` - plik xacro używany do wygenerowania modelu manipulatora w formacie urdf. Identyczny jak użyty w zadaniu lab2 przy niestatycznym robocie.

* `robot_generated.urdf` - plik urdf wygenerowany z pliku `robot.xacro`.

### Folder param_files

* `dh_file.json` - plik json parametrów w notacji DH.
* `urdf_params.yaml` - plik yaml parametrów w formacie obsługiwanym przez xacro dla pliku urdf.

## Struktura systemu

Poniższy schemat zawiera strukturę systemu:

![Communication scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/Screenshot%20from%202020-05-20%2022-25-17.png)

Przepływ informacji na diagramie można opisać następująco:
1. Na początku następuje wywołanie usługi zdalnej (którego nie widać na diagramie wygenerowanym za pomocą rqt_graph) z konsoli lub za pomocą węzła `/shape_drawer`. Za obsłużenie usługi odpowiada węzęł `/oint` tak jak to miało miejsce w przypadku laboratorium 4.
2. Węzeł `/oint` wyznacza odpowiednią interpolację ruchu i publikuje kolejne pozycje na temacie `/oint_pose`. 
3. Temat `/oint_pose` jest subskrybowany zarówno przez węzeł `/IKIN` i przez program `rviz` (czego nie widać na diagramie, gdyż ta subskrypcja odbywa się przez dodatkowy element tego programu zdefiniowany w pliku konfiguracyjnym programu `rviz`). 
* Węzeł `/IKIN` wyznacza kinematyką odwrotną dla zadanych położeń końcówki i publikuje jej rozwiązanie na temacie `/joint_state`
* `/oint_pose` subskrybowane przez program `rviz` jest wizualizowane w postaci małego układu współrzędnych i umożliwia sprawdzenie poprawności obliczonej kinematyki odwrotnej. Jednocześnie `rviz` generuje ścieżkę pozycji podawanych przez `/oint` przy pomocy topicu `/oint_path`.
4. Robot jest wizualizowany przy pomocy węzła `/robot_state_publisher`.
* Równolegle można włączyć wizualizację końcówki otrzymaną przez `/NONKDL_DKIN`. Węzeł przydaje się przy porównywaniu położeń otrzymanymi metodami przez `rqt_plot`.

Poniżej przedstawiono wynik działania programu zlecającego manipulatorowi rysowanie określonych kształtów:

![visualize1](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/Screenshot%20from%202020-05-20%2022-21-50.png)

![visualize2](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/Screenshot%20from%202020-05-20%2022-22-09.png)
Manipulator poprawnie "rysuje" zadane mu kształty.
### Testy

Poniższe wykresy pokazują przebiegi położenia końcówki robota dla kinematyki bezpośredniej i odwrotnej:

![x](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/x.png)

![y](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/y.png)

![z](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab5/images/z.png)

Pozycja końcówki manipulatora, którego ruch otrzymywany jest przy pomocy rozwiązywania kinematyki odwrotnej, reprezentowana jest na wykresach przez tematy `/nonkdl_dkin_msgs/pose/position`. `/oint_pose/pose/position` reprezentuje zadawaną pozycję. Pozycje zgadzają się z dużą dokładnością dla trzech współrzędnych x, y, z. Występuje niewielkie opóźnienie spowodowane prawdopodobnie dodatkowymi obliczeniami przeprowadzanymi przez komputer rozwiązujący kinematykę odwrotną oraz dłuższą drogę pokonywaną przez wiadomości na grafie (przechodzą one przez większą ilość węzłów).