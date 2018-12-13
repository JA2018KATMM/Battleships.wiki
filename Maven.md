# Zależności (_ang. dependencies_)

### javafx-fxml
Niezbędna w przypadku, gdy aplikacja tworzy graficzny interfejs użytkownika (GUI) korzystając z JavaFX. Bez tej zależności przy budowaniu projektu Maven nie potrafi odnaleźć i odczytać plików powiązanych z JavaFX.

### testng
Framework do pisania testów kodu napisanego w Javie. Dołączenie tej zależności do poma umożliwia korzystanie z TestNG bez konieczności pobierania pliku jar z tym frameworkiem.

### test-data-supplier
Owijka na obiekt pakietu TestNG - Data Provider. Ułatwia dostarczenie danych testowych do testów kodu. Umożliwia korzystanie ze strumienii i zaawansowanych kolekcji jak mapy do manipulowania danymi.

# Wtyczki (_ang. plugins_)

### maven-checkstyle-plugin

### jacoco-maven-plugin

### maven-enforcer-plugin

### maven-compiler-plugin
Wtyczka odpowiadająca za kompilację kodu. Urachamiana jest przez Maven w trakcie budowania projektu niezależnie od tego, czy zostanie dodana do poma, czy nie. Dodanie tej wtyczki do poma ma sens, gdy potrzebna jest zmiana:
* kompilatora kodu - domyślnie używany jest javax.tools.JavaCompiler
* wersji JDK (_Java Development Kit_) źródła (_ang. source_) lub celu (_ang. target_) - domyślna wersja to JDK 1.6

### maven-shade-plugin
Pozwala na wygenerowanie über-jara. Jest to archiwum języka Java specjalnego typu - zawiera pakiety projektu i zależności, dzięki czemu można go samodzielnie odpalić na każdym komputerze z wirtualną maszyną Javy. Wygenerowany plik wykonywalny ma rozszerzenie .jar, a uruchomienie następuje poprzez komendę java -jar nazwaPliku.jar lub poprzez dwukrotne kliknięcie myszką na ikonę pliku. 


# Moduły (_ang. modules_)

Scalenie dużego projektu składającego się z kilku odrębnych części możliwe jest przy użyciu modułów Mavenowych. W przypadku Statków strona serwerowa i kliencka to dwie części aplikacji, które wymagają połączenia. Moduł określa miejsce w hierarchii projektu. Hierarchię można podzielić na następujące poziomy:
* **rodzic**

definiuje swoje podmoduły w sekcji \<modules>\</modules> rozróżniając je za pomocą artifactID.      
Konieczne jest zdefiniowanie opakowania (_ang. packaging_) rodzica jako \<packaging>pom\</packaging>.    
Wycinek poma (_project object model_) rodzica z projektu Statki:        

    <groupId>academy.konrad.group</groupId>
    <artifactId>battleships</artifactId>
    <version>0.1</version>
    <packaging>pom</packaging>
    <modules>
        <module>server</module>
        <module>client</module>
    </modules>

* **podmoduł**

nie musi posiadać swoich koordynatów mavenowych(_groupID, artifactID, version_), lecz rodzica w sekcji \<parent>\</parent>. Wyjątkiem jest tutaj artifactID, które musi być dla podmodułu zdefiniowane niezależnie. Wersja pomodułu może się różnić od wersji rodzica.      
Wycinek poma podmodułu z projektu Statki:     

    <parent>
       <groupId>academy.konrad.group</groupId>
       <artifactId>battleships</artifactId>
       <version>0.1</version>
    </parent>
    <artifactId>client</artifactId>
</project>
