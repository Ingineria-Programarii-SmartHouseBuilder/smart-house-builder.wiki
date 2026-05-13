Ailutoaei Calin Modul 3 Frontend + Devops(integrare + implementare Sonarqube) + testare
AI Folosit: Codex cu model GPT 5.4 Extra High


# 1. Login Page

Fișier: LoginPage.jsx (line 25)

Prompt dat de mine:

„Am pagina de login în React și vreau să tratez mai bine erorile de rețea, răspunsurile 401/403, MFA și salvarea token-urilor. Cum aș putea organiza handleSubmit mai clar?”

Ce mi-a răspuns:

AI mi-a sugerat să separ cazul în care backend-ul nu răspunde, să tratez diferit erorile HTTP și să am ramură separată pentru MFA înainte de login complet.

Fragment de cod rezultat:

```jsx

async function handleSubmit(event) {
  event.preventDefault();
  setMessage("");
  setError("");

  try {
    setLoading(true);

    let response;
    try {
      response = await fetch("http://localhost:20025/api/v1/auth/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          identifier: formData.usernameOrEmail,
          password: formData.password,
        }),
      });
    } catch {
      throw new Error(
        "Couldn't reach the server. Make sure the backend is running on http://localhost:20025."
      );
    }

    const data = await response.json().catch(() => null);

```

Feedback-ul meu:

Răspuns util. M-a ajutat să structurez mai bine tratarea erorilor și să fac fluxul de login mai clar pentru utilizator.




# 2. Login cu MFA și token-uri

Fișier: LoginPage.jsx 

Prompt dat de mine:

„După login, vreau să separ cazul în care utilizatorul are MFA activat de cazul normal în care primesc direct token-urile. Cum ar trebui să fac?”

Ce mi-a răspuns AI:

AI mi-a sugerat să verific explicit mfaRequired, să stochez temporar token-ul de MFA și să redirecționez separat.

Fragment de cod rezultat:



```jsx
if (!response.ok) {
  const fallback = response.status === 401
    ? "Invalid username or password."
    : response.status === 403
      ? "Account is locked or not verified."
      : `Login failed (HTTP ${response.status}).`;
  throw new Error(data?.message || data?.error || fallback);
}

if (data.mfaRequired) {
  sessionStorage.setItem("mfaToken", data.mfaToken);
  navigate("/mfa/verify");
} else {
  localStorage.setItem("accessToken", data.accessToken);
  localStorage.setItem("refreshToken", data.refreshToken);
  window.dispatchEvent(new Event("auth-change"));
  navigate("/profile", { replace: true });
}
```


Feedback-ul meu:

Foarte bun pentru clarificarea fluxului de autentificare. A trebuit doar să-l adaptez la structura concretă a backend-ului meu.


# 3. Register Page

Fișier: RegisterPage.jsx 

Prompt dat de mine:

„Am pagina de register și vreau validare pentru parole, acceptarea termenilor și afișarea erorilor pe câmpuri. Cum aș organiza mai bine handleSubmit?”

Ce mi-a răspuns AI:

AI mi-a sugerat să fac validarea minimă înainte de request și să separ erorile generale de erorile pe câmpuri.

Fragment de cod rezultat:

```jsx


async function handleSubmit(event) {
  event.preventDefault();
  setMessage("");
  setError("");
  setFieldErrors({});

  if (formData.password !== formData.verifyPassword) {
    setError("Passwords do not match.");
    return;
  }

  if (!formData.acceptedTerms) {
    setError("You must accept the Terms of Service.");
    return;
  }

```

Feedback-ul meu:

Util și practic. M-a ajutat să organizez mai bine validarea înainte de apelul către backend.


# 4. Register cu erori pe câmpuri

Fișier: RegisterPage.jsx 

Prompt dat de mine:

„Backend-ul poate întoarce erori pe câmpuri individuale. Cum le afișez mai ok în frontend??”

Ce mi-a răspuns AI:

AI mi-a sugerat să folosesc un obiect separat pentru fieldErrors și să-l actualizez doar când backend-ul întoarce erori de validare.

Fragment de cod rezultat:
```jsx
const response = await fetch("http://localhost:20025/api/v1/auth/register", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    username: formData.username,
    email: formData.email,
    password: formData.password,
  }),
});

const data = await response.json().catch(() => null);

if (!response.ok) {
  if (data?.fields) {
    setFieldErrors(data.fields);
  } else {
    setError(data?.error || "Register failed.");
  }
  return;
}
```


Feedback-ul meu:

Bun pentru UX. Ideea a fost corectă, dar implementarea finală a trebuit să o adaptez manual la răspunsul backend-ului meu.


# 5. Community - search și filtrare

Fișier: CommunityPage.jsx 

Prompt dat de mine:

„Am o componentă mare pentru Community, cu setup-uri, articole, search și filtre. Cum pot evita recalculări inutile la fiecare re-render?”

Ce mi-a răspuns AI:

AI mi-a recomandat să folosesc useMemo pentru listele filtrate și să separ filtrarea setup-urilor de filtrarea articolelor.

Fragment de cod rezultat:
```jsx
const filteredSetups = useMemo(
  () => fuzzyFilter(setups, searchQuery, (s) => [
    s.name, s.description, s.user?.username,
  ]),
  [setups, searchQuery]
);

const filteredArticles = useMemo(() => {
  const byTag = activeTagFilter
    ? articles.filter((a) =>
        (a.tags || []).some((t) => t.toLowerCase() === activeTagFilter.toLowerCase())
      )
    : articles;

  return fuzzyFilter(byTag, searchQuery, (a) => [
    a.title, a.content, a.authorUsername,
  ]);
}, [articles, searchQuery, activeTagFilter]);


```
Feedback-ul meu:

Foarte util pe partea de organizare și performanță. Nu a fost soluția finală completă, dar mi-a dat o direcție foarte bună.


# 6. Community - wishlist și sesiune expirată

Fișier: CommunityPage.jsx 
Prompt dat de mine:

„Cum tratez corect cazul în care utilizatorul nu este logat sau token-ul a expirat când apasă wishlist?”

Ce mi-a răspuns AI:

AI mi-a sugerat validare înainte de request, mesaj pentru sesiune expirată și redirect la login în cazul unui 401.

Fragment de cod rezultat:

```jsx
const toggleWishlist = async (setupId, isWishlisted) => {
  if (!user) {
    showError('Please login to save setups');
    return;
  }

  const token = localStorage.getItem('accessToken');
  if (!token) {
    showError('Session expired. Please login again.');
    return;
  }

  const response = await fetch(`${API_BASE}/setups/${setupId}/wishlist`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
  });

```

Feedback-ul meu:

Util mai ales pentru edge cases. A trebuit adaptat, dar m-a ajutat să fac fluxul mai robust.


# 7. SonarQube config

Fișier: sonar-project.properties 

Prompt dat de mine:

„Am proiect cu Spring Boot și React. Cum configurez SonarQube ca să analizeze corect sursele, testele și rapoartele de coverage?”

Ce mi-a răspuns AI:

AI mi-a sugerat să separ sursele și testele pentru backend și frontend, să exclud folderele generate și să configurez explicit rapoartele JaCoCo și lcov.

Fragment de cod rezultat:

```yml
sonar.sources=Backend/src/main,Frontend/src
sonar.tests=Backend/src/test,Frontend/src

sonar.exclusions=**/node_modules/**,**/dist/**,**/target/**,**/coverage/**,**/Terraform/**,**/*.d.ts
sonar.test.inclusions=Backend/src/test/**/*.java,Frontend/src/**/*.test.js,Frontend/src/**/*.test.jsx,Frontend/src/**/*.test.ts,Frontend/src/**/*.test.tsx

sonar.java.binaries=Backend/target/classes
sonar.coverage.jacoco.xmlReportPaths=Backend/target/site/jacoco/jacoco.xml
sonar.javascript.lcov.reportPaths=Frontend/coverage/lcov.info
```

Feedback-ul meu:

Aici AI m-a ajutat concret și destul de mult. Am păstrat structura generală și am ajustat doar căile și naming-ul proiectului.


# 8. GitHub Actions + SonarQube

Fișier: sonarqube.yml 

Prompt dat de mine:

„Cum ar trebui să arate workflow-ul astfel încât să ruleze testele, coverage-ul și analiza SonarQube pentru frontend și backend?”

Ce mi-a răspuns AI:

AI mi-a sugerat să rulez separat partea de frontend și backend înainte de scanarea SonarQube.

Fragment de cod rezultat:


```yml
- name: Install frontend dependencies
  working-directory: Frontend
  run: npm ci

- name: Run frontend coverage
  working-directory: Frontend
  run: npm run coverage

- name: Run backend tests and JaCoCo report
  working-directory: Backend
  run: ./mvnw -B verify

- name: SonarQube scan
  uses: SonarSource/sonarqube-scan-action@v4
```


Feedback-ul meu:

Foarte util pentru integrarea DevOps. M-a ajutat să verific ordinea pașilor și să mă asigur că analiza rulează DUPĂ generarea rapoartelor.

Overall, Codex cu modelul GPT 5.4 a lucrat foarte ok, la unele prompturi a trebuit să intervin cu follow-up questions pentru ca el analiza cazuri pe care eu nu le anticipasem si nu le intelegeam. Nu a generat cod care sa imi bubuie tot proiectul.