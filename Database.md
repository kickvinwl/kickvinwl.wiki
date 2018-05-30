# Server: 

do-rh-studizub2.doms.kvwl.de

# DB-Tabellen erstellen

Damit hibernate angesprochen wird (und somit die DB Tabellen angelegt werden) muss irgendein PersistenceService aufgerufen werden. Ist in der Run-Methode nichts definiert, muss man folgendes ergänzen:

```
import javax.persistence.Persistence;
import javax.persistence.EntityManagerFactory;

EntityManagerFactory emf = Persistence.createEntityManagerFactory("kickvinwl");
emf.createEntityManager();

```
