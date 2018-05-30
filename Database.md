# Server: 

do-rh-studizub2.doms.kvwl.de

# DB-Tabellen erstellen

Damit hibernate angesprochen wird (und somit die DB Tabellen angelegt werden) müssen folgende Bedingungen erfüllt sein:

1. Eine MySQL Datenbank-Instanz muss laufen.

2. Eine Datenbank mit dem Namen kickvinwl muss erstellt werden.

3. Ein PersistenceService muss aufgerufen werden. Ist in der Run-Methode nichts definiert, muss man folgendes ergänzen:

```
import javax.persistence.Persistence;
import javax.persistence.EntityManagerFactory;

EntityManagerFactory emf = Persistence.createEntityManagerFactory("kickvinwl");
emf.createEntityManager();

```

Dann wird die persistence.xml gelesen, wo ein "create" definiert ist für das Schema.
