Modul: 1

Rol: Backend

Log Interacțiuni

🔹 [12 Mai 2026] - [Generare și depanare teste unitare]

1. Context & Prompt:

"Fă-mi cod de test pentru DeviceController și CategoryController. [Follow-up după erori]: Updatează codul pentru Spring Boot 3.4+ (folosind @MockitoBean în loc de @MockBean) și corectează constructorii pentru DTO-urile de tip Record care folosesc Map<String, Object>."

2. Am generat clasele de test folosind adnotarea @WebMvcTest și am configurat mock-urile necesare pentru a permite pornirea contextului de Spring, având în vedere dependențele complexe de securitate.

`@WebMvcTest(DeviceController.class)
@AutoConfigureMockMvc(addFilters = false) // Necesar pentru bypass filtre securitate
public class DeviceControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean // Noua adnotare din Spring Boot 3.4.0+
    private DeviceService deviceService;

    // Mocks necesare pentru a satisface SecurityConfig
    @MockitoBean private JwtAuthenticationFilter jwtAuthenticationFilter;
    @MockitoBean private UserDetailsServiceImpl userDetailsService;
    @MockitoBean private RateLimitingFilter rateLimitingFilter;
    @MockitoBean private OAuth2LoginSuccessHandler oAuth2LoginSuccessHandler;

    @Test
    void createDevice_ValidRequest_ShouldReturn201() throws Exception {
        DeviceRequest request = new DeviceRequest(
            1, "Bec Inteligent", "Philips", "Descriere", "url.jpg", "WiFi", 
            Map.<String, Object>of("power", "10W") // Fix pentru constrângeri de tip (Generics)
        );
    }
}`

3. Evaluare & Recenzie:

Acuratețe: [✅ Ok] (După 3 iterații de depanare).

Opinie personală: AI-ul a înțeles bine structura de backend (Spring Boot), dar a avut nevoie de feedback pentru a se adapta la versiunea foarte nouă de Spring (3.4.0) unde @MockBean a fost depreciat. Ca Scrum Master, am apreciat că AI-ul a sugerat denumiri conforme cu standardele echipei (NumeClasaTest.java).

Corecții aplicate: * Am solicitat manual adăugarea mock-urilor pentru RateLimitingFilter și JwtAuthenticationFilter deoarece contextul de test pica la pornire (SecurityConfig nu își găsea bean-urile).

Am corectat manual instanțierea Map.of în Map.<String, Object>of pentru a respecta semnătura Record-urilor din DTO.

Am verificat local raportul JaCoCo (calea: Backend/target/site/jacoco/index.html) pentru a confirma că aceste noi teste cresc procentul de coverage conform cerințelor de DevOps.

🔹 [25 Mai 2026]

Task: Implementarea funcționalității de Wishlist pentru produse (Devices) în backend, extinzând sistemul existent de salvări.

Asistent AI Utilizat: Gemini

1. Context și Obiectiv
Scopul acestui task a fost extinderea entității existente Wishlist (care anterior salva doar proiecte complete de case / Setups) pentru a permite utilizatorilor să își salveze individual și dispozitive hardware (produse din magazin / Devices). Task-ul a inclus modificarea bazei de date, logica de business (Service), expunerea prin API (Controller) și scrierea testelor unitare conform standardelor proiectului.

2. Interacțiunea cu AI-ul (Prompt-uri și Soluții)
Pasul 1: Implementarea de bază și Arhitectura
Prompt: "API - Wishlist Management: Implementarea endpoint-urilor necesare pentru a permite utilizatorilor să își gestioneze wishlist-ul (vizualizare, adăugare și ștergere produse)... fa te rog la fel cum s a lucrat pana acum" (Alături de fișierele modulului existent).

Soluție oferită de AI: AI-ul a propus o soluție arhitecturală curată, sugerând să nu creăm o entitate complet nouă, ci să extindem tabela wishlist adăugând coloana device_id și eliminând constrângerea NOT NULL de pe setup_id. A generat codul pentru:

Wishlist.java (actualizarea relațiilor @ManyToOne).

DeviceWishlistResponse.java (DTO pentru trimiterea datelor specifice pe frontend: preț, imagine, brand).

Noile interogări în WishlistRepository și metodele de comutare (toggle) în WishlistService.

Pasul 2: Clarificări privind logica veche vs. logica nouă
Prompt: "dar wishlistul care e deja ce face? intra in detaliu ca nu inteleg exact..."

Soluție oferită de AI: AI-ul a explicat detaliat diferența conceptuală: sistemul vechi lega un utilizator de un proiect Setup creat de alt utilizator (implicând și trimiterea de email/notificări creatorului), în timp ce noua funcționalitate leagă utilizatorul direct de un produs comercial din catalog (fără notificări asociate).

Pasul 3: Generarea Testelor Unitare
Prompt: "acum fa cod de test in maniera asemenatoare cum gasesti in folder... [Reguli extrase despre GitHub Actions, SonarCloud, frontend/backend coverage, Mock-uri]"

Soluție oferită de AI: AI-ul a generat fișierele WishlistServiceTest și WishlistControllerTest. După ce i-au fost oferite fișierele de test deja existente pentru context, AI-ul s-a adaptat și a rescris testele folosind instrumentele specifice folosite în proiect (AssertJ, adnotările @MockitoBean, @WithMockUser), asigurând cazuri fericite și de eroare (ex: produs/user inexistent) pentru un coverage maxim.

Pasul 4: Testarea Manuală și Configurația JWT
Prompt: "cum verificam in postman" / "ce ar trebui sa pun la pasul 0"

Soluție oferită de AI: S-a creat un ghid pas cu pas pentru testarea pe portul serverului. Din cauză că parolele din baza de date erau criptate cu BCrypt (hash-uri $2a$10$...), AI-ul a ghidat procesul de creare a unui cont nou prin endpoint-ul de Register, preluarea token-ului JWT și setarea acestuia ca Bearer Token în Postman pentru testarea rutelor securizate (@AuthenticationPrincipal).

Pasul 5: Depanarea (Troubleshooting) Erorilor de Bază de Date
Pe parcursul integrării au apărut două erori majore pe care AI-ul a ajutat să le rezolv:

Eroarea de constrângere SQL:

Problemă: Eșec la inserare: null value in column "setup_id" of relation "wishlist" violates not-null constraint.

Cauză și Soluție: AI-ul a explicat că opțiunea ddl-auto=update din Hibernate nu șterge automat constrângerile de siguranță preexistente în PostgreSQL, chiar dacă au fost scoase din fișierul Java. Soluția a fost rularea unui query SQL manual (ALTER TABLE wishlist ALTER COLUMN setup_id DROP NOT NULL;) folosind Database tool-ul din IntelliJ.

Eroarea la pornirea serverului:

Problemă: FATAL: PAM authentication failed for user "postgres".

Cauză și Soluție: AI-ul a identificat o problemă clasică de autentificare la baza de date fie din cauza parolei greșite în application.properties, fie dintr-o configurare de tip peer/pam în loc de md5 în fișierul de configurare PostgreSQL (pg_hba.conf).

Verificarea pe serverul AWS (RDS):

Problemă: Nevoia de a aplica rezolvarea constrângerii SQL și în producție.

Soluție: AI-ul a oferit pașii exacți pentru a lua Endpoint-ul bazei de date din consola AWS RDS și a-l conecta în IntelliJ pentru a rula modificările pe schema remote, inclusiv modificarea "Inbound rules" în Security Group dacă IP-ul blocat provoca Timeout.

3. Concluzii și Valoare Adăugată
Utilizarea AI-ului a fost esențială pentru a menține consistența cu baza de cod existentă. Integrarea "invizibilă" a noii funcționalități într-o entitate polimorfică (care suportă acum și configurații și produse) a evitat redundanța codului. De asemenea, suportul în diagnosticarea erorilor de Hibernate și AWS a redus semnificativ timpul de blocaj tehnic.