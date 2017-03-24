<p>In diesem Workshop möchte ich Euch die Basics des Frameworks <strong>Doctrine</strong> näherbringen.<ac:image ac:align="right" ac:thumbnail="true" ac:width="300">
    <ri:attachment ri:filename="doctrine.png"/>
  </ac:image>
</p>
<h2>Was ist Doctrine?</h2>
<p>Bei Doctrine handelt es sich um ein Framework für PHP, welches sowohl die Möglichkeit einer objektrelationalen Abbildung (object-relational mapping, ORM) als auch eine Datenbankabstraktionsschicht (database abstraction layer, DBAL) bereitstellt. Somit ermöglicht das Framework einen vereinfachten Zugriff auf verschiedene Datenbanktypen, wie z.B. MySQL, Microsoft SQL Server, PostgreSQL und Oracle.</p>
<h2>1. Codebasis</h2>
<p>Der gesamte Projektcode befindet sich unter<br/>
  <a href="https://github.com/christopherstock/Doctrine2_Primer">https://github.com/christopherstock/Doctrine2_Primer</a>
</p>
<h2>2. Anforderungen an das Testprojekt</h2>
<p>In unserer Beispielanwendung soll ein Bugtracker-System erstellt werden.<br/>Hierbei sind die folgenden Anforderungen zu berücksichtigen:</p>
<ul>
  <li>Gegeben sind die Entitäten "User", "Produkt" und "Bug".</li>
  <li>Alle User und Produkte verfügen über eine eindeutige id sowie über einen Namen.</li>
  <li>Jeder Bug kann ebenso über eine eindeutige id identifiziert werden und verfügt über eine Beschreibung sowie einem Erstellungsdatum.</li>
  <li>Jeder Bug wurde von genau einem User gemeldet und ist genau einem User zugewiesen.</li>
  <li>Jeder Bug kann einem oder mehreren Produkten zugewiesen sein.</li>
</ul>
<h2>3. Erstellen des ERDs</h2>
<p>Das Entity Relationshop Diagram für die beschriebenen Anforderungen ist in der folgenden Grafik erschichtlich:</p>
<p>
  <ac:image ac:border="true" ac:height="400">
    <ri:attachment ri:filename="erd1.png"/>
  </ac:image>
</p>
<h2>4. Setup Doctrine via Composer</h2>
<p>Zum Setup von Doctrine benötigen wir den <strong>Dependency Manager</strong> <strong>Composer</strong>. In unserer Projektdatei <strong>/composer.json</strong> sind alle Pakete definiert, die wir zum Betreiben von Doctrine benötigen. Diese werden von Composer automatisch unterhalb des Verzeichnisses <strong>vendor</strong> installiert mittels eines CLI-Aufrufs von <strong>composer install</strong>
</p>
<h2>5. Erstellen der Doctrine-Models</h2>
<p>Die Entitäten werden als PHP-Klassen erstellt. Anhand spezieller <strong>Annotations</strong> in der Klasse weiß Doctrine, auf welche Tabellen, Datentypen und Beziehungen sich diese Entität bezieht.</p>
<h3>5.1. Erstellen des Models "Product"</h3>
<p>Die Klasse <strong>src/model/Product.php</strong> bezieht sich auf die Tabelle <strong>product</strong>, definiert die beiden Felder <strong>id</strong> und <strong>name</strong> mit den entsprechenden Datentypen <strong>int</strong> und <strong>string</strong>. Die Visibility der Felder ím PHP-Code ist beliebig. Auch die Definition der Setter und Getter ist nicht obligatorisch.</p>
<p>Die Namen sowie Reihenfolge der Felder werden exakt wie in der Klasse definiert in die Datenbank übernommen.</p>
<h3>5.2. Erstellen des Models "User"</h3>
<p>Die Klasse <strong>src/model/User.php</strong> bezieht sich auf die Tabelle <strong>user</strong> und definiert außer den Tabellennamen keine Unterschiede zur Model-Klasse für die Entität <strong>Product</strong>.</p>
<h3>5.3. Erstellen des Models "Bug"</h3>
<p>Die Klasse <strong>src/model/Bug.php</strong> bezieht sich auf die Tabelle <strong>bug</strong> und definiert alle erforderlichen Felder. Für die beiden Felder <strong>reporter</strong> und <strong>engineer</strong> wird jeweils eine <strong>n:1</strong> Beziehung zu der Entität <strong>User</strong> festgelegt. Das Feld <strong>products</strong> existiert nicht als physikalisches Feld, wird aber definiert, da es eine <strong>n:m</strong>-Beziehung ausdrückt. Dieses Feld muss im Konstruktor mit einer neuen Instanz der Doctrine-eigenen Klasse ArrayCollection vorbelegt werden.</p>
<h2>6. Setup des Doctrine CLI Clients</h2>
<p>Die Skripte unterhalb <strong>/bin</strong> beinhalten alle Aufrufe des Doctrine CLI-Clients. Damit dieser eine Verbindung zur Datenbank herstellen kann, benötigt er im ausführenden Verzeichnis eine Datei <strong>cli-config.php</strong> in der die Datenbank- und Doctrine-Konfigurationen über eine Helper-Funktion zurückgegeben werden. Somit kennt Doctrine zum einen den Zugang zur Datenbank und zum anderen, wo sich die PHP-Klassen, die als die Doctrine-Models fungieren, befinden.</p>
<h2>7. Generierung des Datenbankschemas</h2>
<p>Ein Aufruf der Skript-Datei <strong>bin/create_db_schema</strong> legt das Datenbankschema neu an. Vorraussetzung hierfür ist allerdings, dass die in der Konfiguration definierte Datenbank bereits existiert.</p>
<p>Alternativ kann mit einem Aufruf der Skript-Datei <strong>bin/update_db_schema</strong> das Datenbankschema aktualisiert werden, sofern Änderungen an den Models durchgeführt werden. Wurde noch kein Schema erstellt, so hat ein Aufruf dieser Skriptdatei die identische Funktion wie ein Aufruf des zuvor genannten Skriptes.</p>
<p>Nach dem initialen Durchlauf eines der beiden Skripte sind alle Tabellen in der Datenbank mit allen Indizes, Primary Keys und Foreign Keys erstellt. Die Tabelle <strong>model_bug_model_product</strong> wurde durch die definierte <strong>n:m</strong>-Beziehung implizit erstellt und die beiden Felder <strong>reporter</strong> und <strong>engineer</strong> durch deren definierte <strong>n:1</strong>-Beziehung um das Postfix <strong>'_id'</strong> erweitert. Somit liegt nun das folgende Schema in der Datenbank vor:</p>
<p>
  <ac:image ac:border="true" ac:width="912">
    <ri:attachment ri:filename="erd2.png"/>
  </ac:image>
</p>
<h2>8. Aufbau der Workshop-Applikation</h2>
<p>Der Einstiegspunkt für alle Beispiele, die mit der Doctrine API arbeiten, befindet sich in der Datei <strong>/index.php</strong>. Hier wird lediglich der Wert des Get-Parameters <strong>action</strong> ausgelesen und anhand dessen die entsprechende Beispielaktion in der Funktion <strong>Service_Action::perform</strong> aufgerufen.</p>
<h2>9. Verwenden der Doctrine 2 PHP API</h2>
<p>Über das Hauptmenü können alle 15 Beispielaktionen aufgerufen werden.<br/>Alle Beispiele müssen, genau wie die CLI-Skripte, zunächst eine Instanz des Doctrine2 Entity Managers erzeugen, um mit dem Doctrine-Framework arbeiten zu können.</p>
<h3>9.1. ACTION_1_CREATE_USER</h3>
<p>Es wird ein neues User-Model erstellt, mit einem Namen angereichert und anschließend gespeichert.</p>
<h3>9.2. ACTION_2_CREATE_PRODUCT</h3>
<p>Analog zu <strong>9.1.</strong> wird hier ein Product-Model erstellt und gespeichert.</p>
<h3>9.3. ACTION_3_CREATE_BUG</h3>
<p>Das Beispiel demonstriert das Erstellen eines neuen Bug-Models, bei dem alle erforderlichen Felder gesetzt werden. Außerdem werden mehrere Produkte zugewiesen, sodass nach dem Speichern Einträge in der Tabelle <strong>model_bug_model_product</strong> vorzufinden sind.</p>
<h3>9.4. ACTION_4_FIND_PRODUCT_BY_ID</h3>
<p>Da in Doctrine jede Tabelle über eine Id verfügen muss, kann jedes Model über eine Id gefunden werden. Hierfür stellt Doctrine eine eigene Funktion bereit. Im Beispiel wird ein Produkt anhand dessen Id aus der Datenbank ausgelesen und dessen Name angezeigt.</p>
<h3>9.5. ACTION_5_FIND_BUG_BY_ID</h3>
<p>Analog zu <strong>9.4.</strong> wird hier ein Bug anhand dessen Id aus der Datenbank ausgelesen. Beim Zugriff auf die Model-Felder <strong>reporter</strong>, <strong>engineer</strong> und <strong>products</strong> werden diese verknüpften User- und Product-Models vom Doctrine-Framework dynamisch nachgeladen ('Lazy Loading').</p>
<h3>9.6. ACTION_6_UPDATE_PRODUCT_NAME</h3>
<p>Dieses Beispiel demonstriert, wie einfach es ist, den Wert eines Models unter Doctrine zu ändern. Ein Produkt wird anhand dessen Id aus der Datenbank geladen. Anschließend wird das Feld <strong>name</strong> geändert und das Model anschließend persistiert.</p>
<h3>9.7. ACTION_7_UPDATE_BUG_STATUS</h3>
<p>In diesem Beispiel wird, analog zu <strong>9.6.</strong>, der Status eines Bugs geändert. Das Beispiel demonstriert, dass sprechende Setter-Methoden, in diesem Falle die Methode <strong>close()</strong>, auch direkt in der Model-Klasse definiert werden können.</p>
<h3>9.8. ACTION_8_FIND_PRODUCT_BY_NAME</h3>
<p>Hier wird zum ersten mal die Funktion <strong>getRepository()</strong> des Entity Managers aufgerufen. Hiermit wird das zuständige EntityRepository der Entität aufgerufen, mit dem erweiterte Suchen möglich sind. In diesem Fall wird nach einem bestimmten Wert in der Spalte <strong>name</strong> gesucht und das erste Ergebnis zurückgeliefert.</p>
<h3>9.9. ACTION_9_FIND_BUGS_BY_STATUS</h3>
<p>Dieses Beispiel ist analog zur <strong>9.8.</strong>, allerdings werden hier alle Bugs zurückgegeben, die den Status <strong>OPEN</strong> haben.</p>
<h3>9.10. ACTION_10_FIND_ALL_PRODUCTS</h3>
<p>Auch in diesem Beispiel wird das Repository der Entität <strong>Produkt</strong> für die Rückgabe von Models verwendet. Diesmal werden <strong>alle</strong> Ergebnisse angefordert.</p>
<h3>9.11. ACTION_11_SHOW_ALL_BUGS_MODELS</h3>
<p>In diesem Beispiel wird zum ersten mal eine Abfrage mittels der Doctrine-eigenen Zwischensprache Doctrine Query Language (DQL) durchgeführt. Deren objektorientierter Ansatz ermöglicht ein abstraktes Arbeiten unabhängig von der verwendeten Datenbank.</p>
<p>In diesem Fall werden alle Bugs mit deren zugehörigen Reportern, Engineers und Produkten mittels einer Query ausgelesen und als Models zurückgegeben, sodass Doctrine beim Zugriff auf die einzelnen Werte kein Lazy Loading mehr durchführen muss (s. Beispiel <strong>9.5.</strong>).</p>
<h3>9.12. ACTION_12_SHOW_ALL_BUGS_ARRAYS</h3>
<p>Das Beispiel ist identisch zu dem Beispiel <strong>9.11.</strong>, allerdings werden hier alle Daten direkt in ein mehrdimensionales Array geladen. Hierbei wird nochmals verdeutlicht, dass nach dem Ausführen der DQL alle von der Entität <strong>Bug</strong> abhängigen Daten bereits vorhanden sind.</p>
<h3>9.13. ACTION_13_SHOW_USER_DASHBOARD</h3>
<p>Hier werden alle offenen Bugs für einen bestimmten User gezeigt. Das Beispiel demonstriert die Spezifizierung von Optionen für die definierte DQL (<strong>setMaxResults</strong>) sowie das Binding von Parametern, welches analog zu dem Parameter Binding in PDO Statements funktioniert.</p>
<h3>9.14. ACTION_14_SHOW_ALL_BUGS_REPOSITORY</h3>
<p>Dieses Beispiel demonstriert die Verwendung einer eigenen Repository-Klasse. Diese muss in der @Entity-Annotation des Models definiert werden und wird beim Zugriff auf das Repository der Entität automatisch zurückgegeben. Der Vorteil ist, dass z.B. DQL-Statements auf diese Art und Weise direkt in der Repository-Klasse der zugehörigen Entität definiert werden können und somit innerhalb einer sprechenden Funktion an der passenden Stelle gekapselt werden können.</p>
<h3>9.15. ACTION_15_SHOW_OPEN_BUG_COUNT_FOR_PRODUCTS</h3>
<p>Dieses letzte Beispiel zeigt den Einsatz von skalaren Funktionen innerhalb eines DQL Statements. Es werden alle Produkte ausgelesen und für jedes Produkt die Anzahl an offenen Bugs angezeigt.</p>
<h2>Key Learnings</h2>
<p>Doctrine stellt ein sehr gut strukturiertes und durchdachtes Framework zur objektrelationalen Abbildung von Datenbanken dar und bietet mit dessen Datenbankabstraktionsschicht auch viel Flexibilität bei der Wahl des darunterliegenden Datenbanksystems. Allerdings verfügt es auch über einige strikte Einschränkungen bezüglich des Aufbaus der Datenbanken. So muss z.B. jede Tabelle zwingend einen Primärschlüssel aufweisen. Insbesondere bei großen oder stark verschachtelten Bestandsdatenbanken, die vorher mit regulärem SQL gepflegt wurden, kann es daher schnell zu Problemen bzgl. der Struktur und auch der Performance kommen. Zudem umfasst die Doctrine-eigene Zwischensprache DQL nur die Menge an SQL-Funktionalität, die in allen von Doctrine unterstützten SQL-Systemen verfügbar sind. Daher sind beispielsweise komplexere Joins nicht immer möglich.</p>
<p>
  <br/>
</p>
