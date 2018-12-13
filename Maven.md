# Maven

## Moduły Mavenowe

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

nie posiada swoich koordynatów mavenowych(_groupID, artifactID, version_), lecz rodzica w sekcji \<parent>\</parent>. Wyjątkiem jest tutaj artifactID, które musi być dla podmodułu zdefiniowane niezależnie.     
Wycinek poma podmodułu z projektu Statki:     

    <parent>
       <groupId>academy.konrad.group</groupId>
       <artifactId>battleships</artifactId>
       <version>0.1</version>
    </parent>
    <artifactId>client</artifactId>
</project>
