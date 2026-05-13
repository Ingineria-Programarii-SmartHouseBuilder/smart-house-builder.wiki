1. Rulare locală — backend, frontend, Docker
Prompt: „Cum rulez aplicația acasă: backend, frontend și Docker?”
Răspuns:

Tot stack-ul în Docker: în rădăcina repo-ului creează un .env (nu e în Git) cu DB_USER, DB_PASS, DB_NAME, DB_PORT, BACKEND_PORT. Apoi:
docker compose up --build
Pornește: Postgres pe localhost:${DB_PORT}, backend pe localhost:${BACKEND_PORT}, frontend pe http://localhost:3000 (mapare 3000:80).

Backend în IntelliJ + DB în Docker: docker compose up db și în Spring JDBC se conectează la localhost:${DB_PORT} (nu db — acela e doar din interiorul rețelei Docker).
Frontend local: cd Frontend → npm install → npm run dev (URL apare în consolă, de obicei http://localhost:5173). API-ul implicit țintește http://localhost:20025 (sau VITE_API_BASE_URL).

2. Probleme la pornirea backend-ului
Prompt: „APPLICATION FAILED TO START — Failed to configure a DataSource: 'url' attribute is not specified. Ce înseamnă?”
Răspuns: În application.properties profilul dev e activ. Spring încearcă să încarce application-dev.properties, dar fișierul nu există local (e în .gitignore).

Rezolvare: creezi Backend/src/main/resources/application-dev.properties plecând de la application-dev.properties.example. Pentru Postgres local prin Docker:

spring.datasource.url=jdbc:postgresql://localhost:5433/smarthouse
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
Adaptează port/nume/user/parolă la valorile din .env.

Prompt: „Eroare la pornire: Could not resolve placeholder 'AWS_ACCESS_KEY' în S3Config. Ce înseamnă?”
Răspuns: Spring încearcă să creeze bean-ul s3Config care cere variabila de mediu AWS_ACCESS_KEY (și prietenele ei). Nu sunt setate local → pornirea pică.

Rezolvare: în IntelliJ, Run → Edit Configurations… → Modify options → Environment variables. Adaugă variabilele cerute de S3Config (de obicei AWS_ACCESS_KEY, AWS_SECRET_ACCESS_KEY, AWS_REGION, nume bucket). Alternativ, valorile pot fi puse în application-dev.properties dacă proprietățile sunt mapate direct pe aws.s3.*.

Atenție: chei reale → niciodată comise în Git.

3. Cheia Google AI Studio (API_KEY)
Prompt: „Cum generez cheia pentru Spring AI și unde o pun?”
Răspuns:

Deschide [Google AI Studio – API keys](https://aistudio.google.com/api-keys).
Create API key (cu un proiect existent sau unul nou).
Copiezi cheia (AIzaSy...).
În IntelliJ, la Environment variables: adaugi API_KEY=AIzaSy... (forma nume=valoare).
application.properties folosește deja spring.ai.openai.api-key=${API_KEY}, deci o ia automat din environment.
Cheia nu se comită niciodată. Dacă a apărut într-un screenshot sau în chat public, o regenerezi.

4. Testing & SonarCloud — ghid de echipă
Prompt: „Care e ghidul de teste/coverage al echipei?”
Răspuns:

CI = GitHub Actions + SonarCloud, rulează la orice push și PR.
Push-ul nu e blocat de teste roșii, dar merge-ul PR-ului poate fi blocat dacă echipa cere check-uri verzi.
Coverage local: Backend/target/site/jacoco/index.html, Frontend/coverage/index.html. Pe Sonar = sursa principală de adevăr.
Convenție: testele oglindesc structura din src/main/java. NumeClasa.java → NumeClasaTest.java.
Prioritate backend: service, controller, engine, security și orice clasă cu logică / if-else / excepții / statusuri HTTP. Nu începem cu DTO-uri triviale sau config greu.
Frontend: *.test.js lângă cod, cale mereu Frontend/... cu F mare.
Profilul test + H2 pentru backend → fără DB real, fără AWS. Mock la repository-uri.
Pentru fiecare metodă importantă: minim happy / eroare / limită.
Nu se comit fișiere terraform.tfstate*.

Prompt: „Cum scriu teste pentru clasele mele din pachetul team2 și unde le pun?”
Răspuns: Pui testele în Backend/src/test/java/gr/A4/SmartHouseBuilder/team2/..., oglindă a src/main/java/.../team2/.... Pe main folderul team2 nu există încă sub test/ — îl creezi tu (alături de controller/, service/, engine/ etc.).

Structură:

src/test/java/gr/A4/SmartHouseBuilder/team2/
 ├── controller/   LayoutControllerTest.java
 ├── service/      LayoutServiceTest.java, LayoutPersistenceServiceTest.java
 └── util/         ModelMapperTest.java
Folosești JUnit 5 + Mockito (nu @SpringBootTest), exact stilul din LayoutValidationControllerTest: @ExtendWith(MockitoExtension.class), @Mock, @InjectMocks, when(...).thenReturn(...), verify(...).

Prompt: „Cum acopăr happy / eroare / limită concret?”
Răspuns:

Happy — input valid, dependențe mock-uite să returneze valori plauzibile, asertezi rezultatul așteptat și că s-au făcut interacțiunile corecte.
Eroare — mock care aruncă excepție (when(...).thenThrow(...)), input invalid (null, string corupt, ID inexistent), sau cale de cod care duce la 4xx/5xx.
Limită — input la marginea valabilului: liste goale, string blank, Optional.empty(), valori de graniță.
Exemple concrete sunt în testele din team2/.

Prompt: „Cum rulez testele dacă nu am mvn în PATH pe Windows?”
Răspuns:

IntelliJ → panoul Maven: dublu-click pe verify sau test din Lifecycle.
Maven Wrapper (dacă există Backend/mvnw.cmd):
.\mvnw.cmd verify
Sau adaugi Maven în PATH permanent: descarci Maven, setezi MAVEN_HOME și adaugi %MAVEN_HOME%\bin în Path.
Prompt: „Trebuie să pornesc Postgres/Docker pentru a rula testele?”
Răspuns: Nu. Testele folosesc H2 in-memory prin application-test.properties (@ActiveProfiles("test")). Toate dependențele externe (AI, OAuth, mail) au valori dummy. Testele unitare cu Mockito nici măcar nu pornesc Spring. Lansezi direct mvn test / Run în IntelliJ.

Prompt: „Ce face SmartHouseBuilderApplicationTests.contextLoads()?”
Răspuns: E un smoke test care pornește tot contextul Spring cu profilul test. Verifică doar că aplicația „nu pică la pornire”. Lasă-l așa cum e — nu adaugi nimic în el.

. Git & PR
Prompt: „Ce nu trebuie să fie pe stage înainte de push?”
Răspuns:

application-dev.properties (gitignored, dar verifică)
terraform.tfstate, terraform.tfstate.backup, *.tfstate.*.backup
Backend/target/
.idea/, *.iml
.env și orice fișier cu chei reale
node_modules/
git status înainte de git add; nu folosi git add . la marele.

Prompt: „Ce verific după push pe GitHub?”
Răspuns:

Actions (badge pe commit / la Checks în PR) → verde = ok; roșu → deschizi log-ul și te uiți la primul step care a picat (nu la întreaga listă).
SonarCloud → coverage și issues; verifici că coverage-ul pe codul tău nu a scăzut.
Push-ul nu e blocat dacă e roșu, dar PR-ul poate fi blocat la merge.

6. Frontend & casing
Prompt: „De ce trebuie să folosesc Frontend/... cu F mare?”
Răspuns: Windows nu face diferență între Frontend și frontend, dar GitHub/Linux (CI) da. Dacă cineva adaugă din greșeală fișiere sub frontend/, pe Linux ele apar ca un alt director, iar build-ul din CI nu le găsește. Convenție: mereu Frontend/... cu F mare, mai ales la git add Frontend/....

7. Două frontend-uri în repo
Prompt: „De ce am două foldere frontend? Frontend/ și Frontend/smart-house-catalog/?”
Răspuns:

Frontend/ = aplicația activă de dezvoltare (Vite + React), folosită zi de zi cu npm run dev.
Frontend/smart-house-catalog/ = ce e construit în imaginea Docker (docker-compose.yml are build: { context: Frontend/smart-house-catalog }).
Dacă subfolderul smart-house-catalog lipsește local, docker compose up frontend pică la build. Soluții: fie sincronizezi cu repo-ul complet al echipei, fie ajustezi compose să folosească Frontend/.

Acuratete prompturi:
------------------------
1. Rulare locală (backend / frontend / Docker) — 90% Bazat pe docker-compose.yml și folderul Frontend/. Există o ambiguitate între Frontend/ (dev local) și Frontend/smart-house-catalog/ (build Docker), neclarificată în repo.

2. „Failed to configure a DataSource” (profil dev) — 98% Confirmat direct: application.properties are spring.profiles.active=dev, iar application-dev.properties e gitignored și lipsește.

3. AWS_ACCESS_KEY lipsă în S3Config — 80% S3Config.java nu există în workspace-ul deschis în Cursor (e doar în checkout-ul tău local). Diagnosticul Spring + AWS e generic și foarte probabil corect, dar nu verificat pe codul tău exact.

4. Generare cheie Google AI Studio — 95% Pași standard din UI-ul AI Studio + corelare cu spring.ai.openai.api-key=${API_KEY} (citit din application.properties).

5. Ghidul echipei pentru teste/coverage — 100% Parafrază directă a textului trimis de tine.

6. Cum scrii / unde pui testele team2 — 98% Verificat: pachetele din main, structura test, fișierele scrise compilează și rulează la tine (315 verzi).

7. Happy / eroare / limită — explicații + mapare pe testele scrise — 95% Mapările sunt făcute pe testele reale din workspace, recitite înainte de a fi clasificate.

8. mvn lipsă pe PATH în Windows — 95% Sfaturi standard Windows + IntelliJ. Singura incertitudine: dacă există mvnw.cmd în repo (nu am verificat explicit).

9. Fără DB pentru teste (H2 in-memory) — 98% Verificat direct în application-test.properties (jdbc:h2:mem:testdb...).

10. SmartHouseBuilderApplicationTests.contextLoads() — 98% Citit direct fișierul; explicație standard pentru smoke test Spring Boot.

11. Ce nu se stage-uiește (Terraform, target, idea, .env etc.) — 95% Confirmat parțial din .gitignore; restul sunt bune practici universale.

12. Verificări după push (Actions + SonarCloud) — 98% Preluat direct din textul ghidului echipei.

13. Frontend/... cu F mare (casing) — 98% Punct repetat în ghidul echipei + comportament cunoscut Git pe Windows vs. Linux/GitHub.

14. De ce sunt două foldere frontend — 85% Confirmat în docker-compose.yml că imaginea Docker folosește Frontend/smart-house-catalog. Interpretarea „dev = Frontend, Docker = smart-house-catalog” e o deducție logică din indicii, nu o afirmație citată dintr-un README al echipei.