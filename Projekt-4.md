# ANRO_laboratorium_4

## Zadanie

Zadanie laboratoryjne polegało na stworzeniu węzłów `jint` oraz `oint`. Pierwszy z nich miał interpolować trajektorię robota poprzez obsługę zdalnie wywoływanej procedury (np. z konsoli) z zadanymi położeniami stawów, natomiast drugi miał umożliwić interpolację położenia i orientacji dowolnego układu u przestrzeni operacyjnej również poprzez obsługę zdalnie wywoływanej procedury (np. z konsoli) z zadanymi parametrami.

## Instrukcja użytkownika

W komputerze z systemem Linux i zainstalowanymi pakietami ROS należy:
1. Pobrać pakiet lab4 z repozytorium git do folderu roboczego programu catkin.
2. Otworzyć 3 terminale; w każdym z nich przejść do danego folderu roboczego catkin i  wykonać polecenie `source ./devel/setup.bash`.
3. W pierwszym terminalu wykonać polecenie `roslaunch lab4 rviz.launch`.
4. W drugim terminalu wykonać polecenie `catkin_make install` a następnie `rosrun lab4 jint.py` by uruchomić węzeł `jint` lub `rosrun lab4 oint.py` by uruchomić węzeł `oint`.
5. Trzeci terminal umożliwia zdalne wywołanie procedury poleceniem:
* `rosservice call /jint_control_srv -- <joint1> <joint2> <joint3> <czas> <funkcja>` dla węzła `jint`, gdzie w pierwszych 3 miejscach należy wstawić zadane położenia stawów w zakresie od -1.57 do 1.57; potem czas, w którym mają zostać one osiągnięte oraz rodzaj funkcji interpolującej - linear/quadratic
* `rosservice call /oint_control_srv -- <x> <y> <z> <qx> <qy> <qz> <qw> <czas> <funkcja>` dla węzła `oint`, gdzie w pierwszych 3 miejscach należy wstawić zadane położenie układu; w kolejnych 4 zadaną orietację w postaci kwaternionu; potem czas, w którym mają zostać osiągnięte zadane parametry oraz rodzaj funkcji interpolującej - linear/quadratic

## Dokumentacja

Jako język programowania wybrany został Python.

### Folder scripts

Znajdują się w nim następujące pliki:

* `dh2urdf.py` - skrypt napisany w języku Python przeliczający wartości notacji DH na używaną w plikach urdf potrzebnych do wizualizacji manipulatora. Został omówiony we wcześniejszym zadaniu laboratoryjnym (wiki -> projekt2).
* `jint.py` - program realizujący węzeł `jint`. Składa się z następujących funkcji:
	* `getParams()` - wczytuje parametry DH z pliku json
	* `is_allowed_interpolation_request(req)` - sprawdza czy podane argumenty procedury są poprawne:
	1. czy zadane położenia stawów mieszczą się w granicach <-1.57; 1.57>
	2. czy zadany czas ruchu jest dodatni
	3. czy wybrana została dozwolona funkcja interpolacji (linear lub quadratic);
w przypadku niespełnienia któregoś z ww. warunków funkcja zwraca false, w przeciwnym wypadku true 
	* `linear_int` - służy do interpolacji położenia stawów funkcją liniową
	* `quadratic_int` - służy do interpolacji położenia stawów funkcją kwadratową
	* `create_empty_joint_state` - tworzy prototyp wiadomości typu `JointState` do wysłania na temat `/interpolation`
	* `compute_coefs` - oblicza współczynniki do interpolacji funkcją kwadratową
	* `publish_path(data)` - oblicza aktualną pozycję końcówki robota (przy użyciu KDL) i publikuje wiadomości na temat `/jint_path`, aby umożliwić wizualizację trajektorii w programie RVIZ
	* `handle_interpolation_request(req)` - funkcja wywoływana dla każdej procedury:
	1. sprawdza czy podane argumenty procedury są poprawne
	2. dokonuje interpolacji trajektorii przy pomocy zadanej funkcji
	3. wysyła wiadomości na temat `/interpolation` z aktualnym stanem robota z częstotliwością 50Hz
	4. po zakończeniu zmienia status interpolacji na true (jeśli warunek i. nie jest spełniony to interpolacja nie jest możliwa i status interpolacji zmienia się na false)

* `oint.py` - program realizujący węzeł `oint`. Składa się z następujących funkcji:
	* `is_interpolation_allowed(req)` - sprawdza czy podane argumenty procedury są poprawne:
	1. czy zadany czas ruchu jest dodatni
	2. czy wybrana została dozwolona funkcja interpolacji (linear lub quadratic);
w przypadku niespełnienia któregoś z ww. warunków funkcja zwraca false, w przeciwnym wypadku true
	* `linear_int` - służy do interpolacji położenia lub orientacji funkcją liniową
	* `quadratic_int` - służy do interpolacji położenia lub orientacji funkcją kwadratową
	* `fill_poseStamped(position)` - tworzy wiadomość typu `PoseStamped` na podstawie przekazanych parametrów
	* `compute_coefs` - oblicza współczynniki do interpolacji funkcją kwadratową
	* `publish_path(pose)` - publikuje wiadomości na temat `/oint_path` o aktualnej pozycji układu, aby umożliwić wizualizację trajektorii w programie RVIZ
	* `handle_interpolation(req)` - funkcja wywoływana dla każdej procedury:
	1. sprawdza czy podane argumenty procedury są poprawne
	2. dokonuje interpolacji przy pomocy zadanej funkcji
	3. wysyła wiadomości na temat `/oint_pose` z aktualnym stanem układu z częstotliwością 50Hz
	4. po zakończeniu zmienia status interpolacji na true (jeśli warunek i. nie jest spełniony to interpolacja nie jest możliwa i status interpolacji zmienia się na false)
	
### Folder launch - `rviz.launch`:

1. Wczytuje do serwera parametrów plik urdf generując go przy pomocy programu xacro z pliku lab4/urdf/robot.xacro:
`<param name="robot_description" command="xacro '$(find lab4)/urdf/robot.xacro'"/>`
2. Uruchamia:
* węzeł `joint_state_publisher`
* węzeł `robot_state_publisher`
* program rviz jako węzeł ROS z argumentem, którym jest plik konfiguracyjny lab4/rviz/config.rviz.

### Folder srv

Zawiera pliki:

* `JintServiceStruct.srv` - plik definiujący strukturę usługi wykorzystywanej do komunikacji z węzłem `jint`
* `OintServiceStruct.srv` - plik definiujący strukturę usługi wykorzystywanej do komunikacji z węzłem `oint`.

### Folder urdf

Zawiera pliki:

* `robot.xacro` - plik xacro używany do wygenerowania modelu manipulatora w formacie urdf. Identyczny jak użyty w zadaniu lab2 przy niestatycznym robocie.

* `robot_generated.urdf` - plik urdf wygenerowany z pliku `robot.xacro`.

### Folder param_files

Jak w zadaniu lab2. 

* `dh_file.json` - plik json parametrów w notacji DH.
* `urdf_params.yaml` - plik yaml parametrów w formacie obsługiwanym przez xacro dla pliku urdf.

## Struktura systemu

Poniższy schemat zawiera dwie struktury:

![Communication scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/struktura.png)

1. Pierwsza przedstawia system interpolacji położenia i orientacji dowolnego układu w przestrzeni operacyjnej:
* z konsoli wywoływana jest usługa `/oint_control_srv` dla węzła `oint` (niewidoczna na rysunku)
* węzeł `oint` dokonuję interpolacji położenia i orientacji oraz wysyła wiadomości na temat `/oint_pose` z aktualnym stanem układu
* węzeł `n_rviz` subskrybuje temat `/oint_pose` wizualizując stan układu (niewidoczne na rysunku)

2. Druga przedstawia system interpolacji trajektorii robota:
* z konsoli wywoływana jest usługa `/jint_control_srv` dla węzła `jint` (niewidoczna na rysunku)
* węzeł `jint` dokonuję interpolacji trajektorii oraz wysyła wiadomości na temat `/interpolation` z aktualnym stanem robota
* węzeł `joint_state_publisher` pełni funkcję pośrednika (subskrybując temat `/interpolation` i wysyłając wiadomości na temat `/joint_states`) między węzłem `jint` a `robot_state_publisher` powodując utrzymanie ostatniej pozycji interpolowanego ruchu
* `robot_state_publisher` - subskrybuje temat `/joint_states`, aktualizuje stan robota i wysyła wiadomości na temat `/tf` komunikujac się z węzłem `n_rviz`, aby ten mógł zwizualizować robota

Poniżej przedstawiono wizualizację obu systemów z naniesionymi (przykładowymi) trajektoriami ruchu:

![visualize1](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wizualizacja1.png)

![visualize2](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wizualizacja2.png)

## Testy

W ramach sprawdzenia poprawności działania systemów przeprowadzone zostały testy z różnymi parametrami wywołania usług:
1. `/jint_control_srv` z zadanym położeniem stawów [1.5 0.7 -0.7] (stan początkowy [0 0 0]) w czasie 1 i przy interpolacji funkcją liniową

![jint_linear](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres1.png)

Otrzymane przebiegi wyjściowe interpolatora są liniowe (ciągłe) zgodnie z oczekiwaniami.

2. `/jint_control_srv` z tymi samymi parametrami jak wyżej, ale przy interpolacji funkcją kwadratową

![jint_quadratic](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres2.png)

Otrzymane przebiegi wyjściowe interpolatora są nieliniowe (ciągłe) zgodnie z oczekiwaniami.

3. `/oint_control_srv` z zadanym położeniem układu [3 2 1] i orientacją [0 0 0 0] (stan początkowy [0 0 0 0 0 0 0]) w czasie 1 i przy interpolacji funkcją linową

![oint_linear](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres3.png)

Otrzymane przebiegi wyjściowe interpolatora są liniowe (ciągłe) zgodnie z oczekiwaniami.

4. `/oint_control_srv` z tymi samymi parametrami jak wyżej, ale przy interpolacji funkcją kwadratową

![oint_quadratic](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres4.png)

Otrzymane przebiegi wyjściowe interpolatora są nieliniowe (ciągłe) zgodnie z oczekiwaniami.

5. `/oint_control_srv` z zadanym położeniem układu [0 0 0] i orientacją [4 3 2 1] (stan początkowy [0 0 0 0 0 0 0]) w czasie 1 i przy interpolacji funkcją linową

![oint_linear](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres5.png)

Otrzymane przebiegi wyjściowe interpolatora są liniowe (ciągłe) zgodnie z oczekiwaniami.

6. `/oint_control_srv` z tymi samymi parametrami jak wyżej, ale przy interpolacji funkcją kwadratową

![oint_quadratic](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab4/images/wykres6.png)

Otrzymane przebiegi wyjściowe interpolatora są nieliniowe (ciągłe) zgodnie z oczekiwaniami.
