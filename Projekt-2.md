# ANRO_laboratorium_2


## Zadanie
Zadanie laboratoryjne polegało na przeliczeniu parametrów w notacji Denavita Hartenberga na reprezentację rotacji adekwatną dla URDF. Następnie należało stworzyć dwa pliki URDF robota o zadanych parametrach ze stawami zablokowanymi oraz ruchomymi, a potem zwizualizować w RVIZ.


## Instrukcja użytkownika
W komputerze z systemem Linux i zainstalowanymi pakietami ROS ([oficjalny poradnik konfiguracji](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)) należy:
1. Pobrać pakiet lab2 z repozytorium git do folderu roboczego programu catkin.
2. W jednym terminalu uruchomić roscore poleceniem `roscore`.
3. W osobnym terminalu, w lokalizacji folderu roboczego programu catkin, wpisać  `source ./devel/setup.bash`, a następnie `roslaunch lab2 static.launch` dla robota ze stawami zablokowanymi lub `roslaunch lab2 moving.launch` dla robota ze stawami ruchomymi.
4. W przypadku robota ze stawami ruchomymi, oprócz okna programu RVIZ, pojawi się okno joint_state_publisher umożliwiające zmiany kątów poszczególnych stawów.
5. Program należy wyłączyć kombinacją klawiszy w `ctrl + C` będąc w terminalu, z którego został uruchomiony lub poprzez zamknięcie okna programu RVIZ.

## Dokumentacja
Jako język programowania wybrany został Python. 

### Folder scripts
Znajduje się w nim plik `dh2urdf.py` umożliwiający przeliczenie zadanych parametrów w notacji Denavita Hartenberga na reprezentację rotacji adekwatną dla URDF(xyz, rpy). Na początku otwiera plik `param_files/dh_file.json`, w którym znajdują się wartości DH

```
with open('../param_files/dh_file.json') as input_file
```

oraz plik `param_files/urdf_params.yaml` do zapisu wyników końcowych

```
with open('../param_files/urdf_params.yaml', 'w') as output_file
```

Program wczytuje po kolei wszystkie wiersze z parametrami i po odpowiednich przekształceniach macierzowych zapisuję je w formacie YAML.

### Folder param_files
Znajduje się w nim plik `dh_file.json`, w którym zapisane są parametry w notacji Denavita Hartenberga (a, d, alpha, theta) w formacie JSON, np.

```
"i1":[1,0,-3.14,0]
```

oraz plik `urdf_params.yaml` zawierający parametry, które można bezpośrednio wykorzystać w URDF (złącze - orientacja: xyz, rpy oraz człon - orientacja: xyz, rpy i długość); zapisane w formacie YAML, np.

```
nr1:
  xyz: 0.0 0.0 0.0
  rpy: 0 -0.0 0.0
  link_xyz: 0.5 0 0
  link_rpy: 0 0 0
  link_length: 1
```

### Folder urdf
Znajdują się w nim dwa pliki XACRO: `static_robot.xacro` i `moving_robot.xacro`, zawierające odpowiednio modele nieruchomego oraz ruchomego manipulatora. W obu plikach zostały wykorzystane parametry rotacji adekwatne dla URDF z pliku `urdf_params.yaml`

```
<xacro:property name="params_file" value="$(find lab2)/param_files/urdf_params.yaml"/>
```

które następnie zostały pogrupowane i nazwane, aby móc w dalszej części z nich korzystać

```
<xacro:property name="robot_params" value="${load_yaml(params_file)}"/>
<xacro:property name="joint1_params" value="${robot_params['nr1']}"/>
<xacro:property name="joint2_params" value="${robot_params['nr2']}"/>
<xacro:property name="joint3_params" value="${robot_params['nr3']}"/>
```

W przypadku ruchomego robota wszystkie stawy są typu revolute, obracające się w pewnym zakresie. W omawianym folderze znajdują się dodatkowo dwa pliki URDF wygenerowane na podstawie plików z dopiskiem `.xacro`. 

Zamiast tworzenia od początku plików URDF został wykorzystany pakiet `xacro`, aby ułatwić i przyspieszyć ich pisanie.

### Folder rviz
Znajduje się w nim plik `urdf.rviz` zawierający parametry konfiguracyjne programu RVIZ.

### Folder launch
Znajdują się w nim dwa pliki startowe z dopiskiem `.launch`: `static.launch` i `moving.launch` odpowiednio dla manipulatora nieruchomego i ruchomego. Oba pliki są do siebie bardzo podobne: wczytują plik konfiguracyjny `urdf_params.yaml` do serwera parametrów, uruchamiają węzeł `robot_state_publisher` przekazujący stan robota z URDF do RVIZ oraz uruchamiają węzeł `rviz` wizualizujący robota z wczytanymi parametrami konfiguracyjnymi

```
<rosparam command="load" file="$(find lab2)/param_files/urdf_params.yaml"/>

<node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>

<arg name="rvizconfig" default="$(find lab2)/rviz/urdf.rviz" />
<node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" required="true"/>
```

Różnią się natomiast wczytywanym plikiem z dopiskiem `.xacro` do serwera parametrów wykorzystywanym przez węzeł `robot_state_publisher` - dla robota nieruchomego:

```
<param name="robot_description" command="xacro '$(find lab2)/urdf/static_robot.xacro'"/>
```

i dla robota z ruchomymi stawami:

```
<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
```

Dodatkowo dla tego drugiego niezbędne jest uruchomienie węzła `joint_state_publisher` umożliwiającego zmianę kątów poszczególnych stawów

```
<param name="robot_description" command="xacro '$(find lab2)/urdf/moving_robot.xacro'"/>
```

### Struktura manipulatora
Manipulator składa się z 4 członów i 3 złącz. Pierwsze złącze (kolor zielony) pełni funkcję podstawki. Drugi człon jest niewidoczny, ponieważ osie obrotu pierwszego i drugiego złącza się przecinają. Trzeci człon (kolor niebieski) ma zadaną długość wynikającą z parametrów DH oraz czwarty człon (kolor żółty) pełni funkcję narzędzia, umożliwiającego zobaczenie obrotu trzeciego złącza. Opisany manipulator wygląda następująco:

![Robot scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab2/images/robot.png)

### Struktura systemu
System robota z zablokowanymi stawami składa się z dwóch węzłów: `n__rviz` pełniący funkcję subskrybenta (subscriber) oraz `robot_state_publisher` pełniący funkcję nadawcy (publisher). Schemat komunikacji wygenerowany programem rqt_graph wygląda następująco:

![Communication#1 scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab2/images/static.png)

Węzeł `robot_state_publisher` interpretuje stan robota z pliku URDF i komunikuje się z węzłem `n__rviz` przez wiadomości wysyłane na temat `/tf`, aby ten mógł zwizualizować manipulator.

System robota z ruchomymi stawami składa się z tych samych węzłów co manipulator powyżej, ale dodatkowo występuje węzeł `joint_state_publisher` pełniący funkcję nadawcy (publisher). Tym razem węzeł `robot_state_publisher` pełni funkcję nadawcy (publisher) jak i subskrybenta (subscriber). Schemat komunikacji wygenerowany programem rqt_graph wygląda następująco:

![Communication#2 scheme](https://raw.githubusercontent.com/pw-eiti-anro-20l/bochenski_dudzisz/master/lab2/images/moving.png)

Węzeł `joint_state_publisher` umożliwia zmiany kątów poszczególnych stawów robota, które wysyłane są do węzła `robot_state_publisher` przez wiadomości na temat `/joint_states`. Następnie węzeł `robot_state_publisher` aktualizuje stan robota i komunikuje się z węzłem `n__rviz` przez wiadomości wysyłane na temat `/tf`, aby ten mógł zwizualizować manipulator.

## Testowanie
Testowanie dotyczyło manipulatora z ruchomymi stawami. Pierwszym krokiem było ustawienia dla wszystkich złącz typu `continuous` i sprawdzenie czy osie obrotu znajdują się w oczekiwanych położeniach. Następnie można było sprawdzić dla jakich zakresów obrót dla danego połączenia ma sens. Na koniec można było zmienić typ złącz `continuous` na `revolute` z wyznaczonymi wartościami granicznymi.