# Documentație Interacțiune AI - Lupascu Maria
### **Modul:** 4
### **Rol:** Backend
### **Model AI** Google Gemini Pro 3.1

## Log Interacțiuni

### 🔹 April 29 at 8:30 PM - Integrare agent AI
**Model agent: Gemini Apps**

**1. Context & Prompt:**
> Prompted care ar fi pasi pe care trebuie sa ii fac ca sa integrez un agent AI care sa ma ajute la recomandat produse?


**2. Răspuns AI:**
Integrarea unui agent AI pentru recomandări este o idee fantastică! Va transforma aplicația ta dintr-un simplu "validator" de reguli într-un adevărat asistent inteligent ("Smart Builder").

Deoarece folosești deja Spring Boot, ecosistemul este extrem de bine pregătit pentru așa ceva (mai ales prin noile module precum Spring AI sau LangChain4j).

Iată pașii clari, de la concept la cod, pe care trebuie să îi parcurgi pentru a integra un AI care să citească din baza ta de date (HardwareDevice) și să recomande produse:
Pasul 1: Definește cum va interacționa AI-ul cu utilizatorul

Înainte să scrii cod, trebuie să stabilești cu echipa de Frontend (Cavaleru) ce va face acest AI. Ai două variante mari:

    Butonul "Magic / Auto-Fill": Utilizatorul desenează o cameră de 30mp, pune un pat, dă click pe "Recomandă device-uri", iar AI-ul alege automat un Smart TV, un senzor de geam și o lustră care se încadrează în buget.
    Chatbot-ul Asistent: O mică fereastră de chat unde utilizatorul scrie: "Vreau un termostat bun pentru living, am deja un Apple TV ca hub", iar AI-ul răspunde cu recomandări compatibile.

Pasul 2: Alege API-ul și adaugă dependențele în Spring Boot

Cel mai simplu este să folosești un LLM (Large Language Model) consacrat, cum ar fi OpenAI (GPT-4o / GPT-3.5) sau Google Gemini.

Pentru a face asta super ușor în Spring Boot, poți adăuga biblioteca Spring AI. Ea ascunde toată complexitatea apelurilor HTTP. În pom.xml, ai adăuga:

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    <version>1.0.0-M1</version> </dependency>

Pasul 3: Pregătirea datelor (Cum știe AI-ul ce vinzi tu?)

Modelele AI nu știu ce produse ai tu în tabelul devices. Trebuie să i le dai.

    Dacă ai puține produse (ex: sub 100): Când apelezi AI-ul, tragi toate produsele din HardwareDevice, le faci un format JSON mic și le lipești direct în "Prompt" (mesajul pe care i-l trimiți).
    Dacă ai mii de produse: Trebuie să folosești RAG (Retrieval-Augmented Generation). Asta înseamnă că folosești o bază de date vectorială (ex: pgvector, ChromaDB). Când utilizatorul cere "un bec ieftin", tu cauți în baza de date vectorială cele mai apropiate 5 becuri și îi trimiți AI-ului doar acele 5 becuri din care să aleagă.

Pasul 4: Crearea Serviciului de Recomandare (Logica)

Vei crea un serviciu nou, de exemplu AiRecommendationService.java. Aici vei construi "Prompt-ul" (instrucțiunea) care combină logica ta cu inteligența AI-ului.

Un exemplu conceptual de cum ar arăta logica ta:

@Service
public class AiRecommendationService {

    private final ChatClient chatClient; // Injectat de Spring AI
    private final HardwareDeviceRepository deviceRepository;

    public String getRecommendation(SetupBuild currentLayout, String userMessage) {
        // 1. Extragem produsele disponibile din DB
        List<HardwareDevice> allDevices = deviceRepository.findAll();
        
        // 2. Construim "System Prompt-ul" (Cum trebuie să se comporte AI-ul)
        String systemPrompt = "Ești un asistent expert în Smart Homes. " +
                "Utilizatorul are un buget de " + currentLayout.getMaxBudget() + " lei. " +
                "Alege și recomandă produse strict din următoarea listă JSON: " + allDevices.toString();

        // 3. Trimitem cererea la AI
        return chatClient.prompt()
                .system(systemPrompt)
                .user(userMessage) // ex: "Am nevoie de un router bun pentru 50mp"
                .call()
                .content();
    }
}

Pasul 5: Crearea unui Endpoint REST pentru Frontend

În final, expui această metodă printr-un Controller, ca să poată fi apelată din Postman sau de către echipa de web.

@RestController
@RequestMapping("/api/ai")
public class AiController {

    private final AiRecommendationService aiService;

    @PostMapping("/recommend")
    public ResponseEntity<String> getRecommendations(@RequestBody AiRequest request) {
        String aiResponse = aiService.getRecommendation(request.getLayout(), request.getMessage());
        return ResponseEntity.ok(aiResponse);
    }
}

Pasul 6: Parsarea răspunsului

Ideal, nu vrei ca AI-ul să returneze doar un text liber pe care Frontend-ul nu-l poate afișa frumos. Îi vei spune în prompt: "Returnează răspunsul STRICT ca un array JSON de ID-uri de produse, de exemplu [49, 110, 44]". Astfel, Backend-ul tău poate citi acele ID-uri, poate trage obiectele din baza de date și le trimite mai departe structurat!

Sunt mai mulți pași, dar infrastructura pe care ai construit-o deja (având clase bine definite pentru HardwareDevice și SetupBuild) te ajută imens să faci această integrare destul de rapid.

Ce abordare ți se pare mai potrivită pentru proiectul tău: varianta unui buton de "Auto-completare a camerei cu device-uri" sau varianta unui "Chatbot" cu care utilizatorul să discute?

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Răspunsul a fost exact ghidul de la care am pornit implementarea funcționalității de AI. Mi-a explicat extrem de clar arhitectura de bază din Spring AI și mi-a dat ideea esențială de la pasul 6: să cer de la LLM direct un array JSON de ID-uri ca să le pot parsa și returna ca entități reale către Frontend.
* **Corecții aplicate:** În loc de starter-ul pentru OpenAI dat ca exemplu, am configurat proiectul nativ pe Google Gemini folosind ChatClient.Builder din Spring AI.

### 🔹 May 3 at 10:56 AM - Integrare agent AI
**Model agent: Gemini Apps**

**1. Context & Prompt:**
> Prompted cum pot sa fac sa mai adaug un agent ai care sa imi creeze query-uri catre baza de date pt a filtra device-urile

**2. Răspuns AI:**

>Aceasta este o trecere oficială către o arhitectură de nivel Enterprise (Agentic AI Workflow)! Practic, vei avea doi agenți care colaborează:

    Agentul 1 (Data Engineer): Traduce cerințele omului în cod SQL și extrage din baza de date doar produsele relevante (ex: doar cele sub 1000€, care merg pe Apple).
    Agentul 2 (Consultantul / Recommender-ul - cel pe care îl ai deja): Se uită la lista scurtă obținută de primul agent, se uită la ce are deja omul în cameră (excluderile noastre) și alege configurația perfectă.

Pentru a face asta în Spring Boot, vom folosi EntityManager (care îți permite să rulezi SQL brut generat dinamic) și vom crea o metodă nouă pentru primul agent.

Iată cum arată implementarea pas cu pas:
Pasul 1: Injectarea EntityManager-ului

În clasa ta SimpleAiService (sau unde ai logica actuală), trebuie să injectezi EntityManager. Acesta ne va ajuta să rulăm codul SQL returnat de Gemini.

import jakarta.persistence.EntityManager;
import org.springframework.beans.factory.annotation.Autowired;

// ...
    @Autowired
    private EntityManager entityManager;

Pasul 2: Crearea Agentului SQL (Agentul 1)

Vom face o funcție separată care discută cu Gemini, dar de data asta îi cerem doar cod SQL, prezentându-i structura tabelului tău (schema).

Notă: Trebuie să adaptezi numele coloanelor din string-ul schemaDomeniu de mai jos la cum se numesc ele real în baza ta de date.

    public String genereazaQuerySql(String criteria) {
        // 1. Îi explicăm AI-ului cum arată baza noastră de date
        String schemaDomeniu = "Tabelul se numește 'hardware_device'. " +
                "Are următoarele coloane: id (număr), name (text), price (număr, prețul în euro), " +
                "category_id (număr, unde 1=Lumină, 2=Priză, etc.), ecosystem (text, ex: 'Apple HomeKit', 'Google Home'), " +
                "tech_level (text, ex: 'Plug & Play', 'Intermediar'), protocol (text, ex: 'Zigbee', 'WiFi').";

        // 2. Prompt strict pentru generare SQL
        String promptSql = "Ești un expert în baze de date MySQL/PostgreSQL. \n" +
                "Iată schema tabelului meu:\n" + schemaDomeniu + "\n\n" +
                "Criteriile utilizatorului sunt: " + criteria + "\n\n" +
                "REGULI STRICTE:\n" +
                "- Scrie o interogare SQL (SELECT * FROM hardware_device WHERE...) care să filtreze produsele conform criteriilor.\n" +
                "- Dacă utilizatorul vrea ecosistem 'Oricare', ignoră filtrarea pe ecosistem.\n" +
                "- Returnează STRICT codul SQL. Fără explicații, fără formatare Markdown (fără ```sql). Doar textul interogării.";

        // 3. Apelezi Gemini (folosești aceeași metodă de apel HTTP pe care o ai deja)
        String url = "[https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=](https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=)" + apiKey;
        
        // ... (Faci cererea POST cu RestTemplate la fel cum o faci pentru celălalt agent) ...
        
        // Să presupunem că ai extras răspunsul text în variabila "rawSql"
        String rawSql = ""; // Aici pui rezultatul de la Gemini
        
        // Curățăm răspunsul în caz că AI-ul mai bagă formatare din greșeală
        return rawSql.replace("```sql", "").replace("```", "").trim();
    }

Pasul 3: Rularea SQL-ului în Java

După ce AI-ul ne dă string-ul cu comanda (ex: SELECT * FROM hardware_device WHERE price <= 1000), noi trebuie să o rulăm și să obținem lista de produse pre-filtrate:

    @SuppressWarnings("unchecked")
    public List<HardwareDevice> extrageProduseFiltrateDinDb(String sqlQuery) {
        try {
            // Rulăm SQL-ul brut și mapăm rezultatul înapoi pe entitatea noastră Java
            return entityManager.createNativeQuery(sqlQuery, HardwareDevice.class).getResultList();
        } catch (Exception e) {
            System.err.println("Eroare la executarea SQL-ului generat de AI: " + e.getMessage());
            // Fallback: dacă AI-ul a greșit SQL-ul, aducem tot ca să nu crăpăm aplicația
            return deviceRepository.findAll(); 
        }
    }

Pasul 4: Coregrafia finală (Unirea celor doi agenți)

Acum modificăm metoda ta principală getSmartSuggestions ca să nu mai folosească findAll(), ci să se folosească de primul agent!

    public List<HardwareDevice> getSmartSuggestions(String criteria, String layoutJsonFromDb) {
        try {
            // ==========================================
            // FAZA 1: Agentul SQL filtrează baza de date
            // ==========================================
            String sqlGenerat = genereazaQuerySql(criteria);
            System.out.println("AI-ul SQL a generat: " + sqlGenerat);
            
            List<HardwareDevice> allDevices = extrageProduseFiltrateDinDb(sqlGenerat);
            
            // Dacă AI-ul a filtrat prea mult și n-a găsit nimic, nu mai are rost să mergem mai departe
            if (allDevices.isEmpty()) {
                return new ArrayList<>(); 
            }

            String devicesJson = mapper.writeValueAsString(allDevices); // Acum JSON-ul e mult mai mic!

            // ==========================================
            // FAZA 2: Agentul Consultant alege ce e mai bun
            // ==========================================
            List<Long> existingIds = extractExistingDeviceIds(layoutJsonFromDb);
            List<HardwareDevice> existingDevices = new ArrayList<>();
            if (!existingIds.isEmpty()) {
                existingDevices = deviceRepository.findAllById(existingIds); 
            }
            String existingDevicesJson = mapper.writeValueAsString(existingDevices);

            String strictPrompt = "Ești un asistent backend pentru un magazin Smart Home. \n" +
                    "Aici este catalogul produselor PRE-FILTRATE pentru nevoile clientului:\n" + devicesJson + "\n\n" +
                    "Aici sunt produsele pe care utilizatorul LE ARE DEJA instalate:\n" + existingDevicesJson + "\n\n" +
                    "Criteriile clientului sunt: " + criteria + "\n\n" +
                    "REGULI STRICTE:\n" +
                    "- EVITĂ DUPLICATELE: NU recomanda niciun produs pe care utilizatorul îl are deja.\n" +
                    "- EVITĂ CATEGORIILE DEJA ACOPERITE.\n" +
                    "- Returnează STRICT un array JSON cu ID-urile recomandate.";

            // ... (Faci apelul către Gemini pentru a obține lista finală de ID-uri) ...
            // ... (Returnezi deviceRepository.findAllById(id-urile_recomandate)) ...

⚠️ O notă importantă de securitate (SQL Injection)

Această metodă oferă o putere imensă aplicației tale, dar vine cu un risc în producție: AI-ul poate "halucina" o comandă de tipul DROP TABLE hardware_device;. Pentru acest proiect/prototip este în regulă, dar când aplicația ta va ajunge live, recomandarea este ca aplicația Java să se conecteze la baza de date folosind un cont de MySQL (un user) care are doar drepturi de READ (SELECT), fără drepturi de ștergere sau modificare pe acel tabel.

Cum se numesc exact coloanele din tabelul tău hardware_device în baza de date, ca să ne asigurăm că promptul din schemaDomeniu le va nimeri la fix?

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Răspunsul a fost un punct de start foarte bun pentru că mi-a dat ideea clară de a împărți logica în doi agenți: unul care filtrează direct din baza de date prin SQL și celălalt care alege produsele finale. AI-ul a înțeles bine contextul, dar codul dat ca exemplu era destul de brut și amestecat în serviciu.
* **Corecții aplicate:** În loc să fac apeluri HTTP manuale cum sugera exemplul, am folosit direct integrarea curată din Spring AI cu ChatClient.

---

### 🔹 April 10 at 6:24 PM - Preluarea, validarea și integrarea layoutului de la Frontend
**Model agent: Gemini Apps**

**1. Context & Prompt:**
>Drawing inspiration from https://pcpartpicker.com/, this application is desired to help a person discover and configure devices for a smart home setup. The app should help users to find devices, IoT or otherwise, that fulfill their needs based on a given budget, home layout, and other criteria.
The application should make it easy to find devices for a particular functionality. For example, I want to look for devices used for window sensors so I click on the appropriate category and I see a list of devices that satisfy the requirements as well as present other specifications and prices from popular online shops;
The application should have a “Create setup” wizard:
The user can configure his apartment/house/room’s layout, where doors, windows, plans, power plugs, and other relevant elements are situated;
 After this step the user can start adding devices from various categories and describe where he wishes to place them;
The user can see a price estimation for individual items as well as the whole build which is calculated using the real price of the items if they were bought from popular stores such as Amazon, Newegg, or others;
As the user adds devices to his setup/build, the application should inform him if the various components he has selected have compatibility issues;
The application should make suggestions or issue warnings for various scenarios. For example, I should receive a suggestion that I have windows which I did not place sensors for. Or I should receive a warning that a smart lightbulb I selected doesn’t have enough power for the room size I placed it in, etc.
The application should make it possible to share, view, and discuss other people’s setups that were created on the site;
The application can facilitate users to post, view, and discuss various guides and reviews regarding various topics, such as: “How to set up Alexa to open the garage door when you are close to home”, “Samsung SmartLed review, is it worth it?”, “How to automatically adjust the color of your lights based on the daily local weather” etc.
The application can suggest entire builds. After the user describes the layout of his home, sets a budget, and selects/deselects certain features he desires (for example a user might not be interested in smart locks for his doors), the application will try and compose a setup that is within budget and can fill out as much of the desired functionality as possible;
Links:
https://pcpartpicker.com/
https://affiliate-program.amazon.com/
Already existing domain name: http://smartbuildup.com/
and this is my task:
BACKEND 2) Preluarea si parsarea layoutului de la Echipa Cavaleru
2.1 Cineva trebuie sa discute cu echipa lor de cum au de gand sa salveze datele, coordonatele obiectelor, etc, pentru a incepe un parser provizoriu
2.2 Crearea endpointului POST /api/validate-layout care primește JSON si ii face validarea de baza (sa nu fie corupt)
2.3 Extragerea informatiilor IMPORTANTE din JSON si integrarea lor in sistemul de verificare (locatie coordonate lucruri smart, coordonate de etaje)


**2. Răspuns AI:**This looks like a fantastic and well-architected project! Bridging the gap between a visual layout tool (handled by "Echipa Cavaleru") and a complex backend rules engine is one of the most critical parts of an application like this.
Based on your UML diagram, your DB schema, and the requirements, here is a step-by-step game plan for tackling your specific tasks in Spring Boot.
Task 2.1: The Data Contract (Talking to Echipa Cavaleru)
Before writing any complex parsing logic, you need to agree on a JSON Contract with the frontend/layout team. If they just send you a massive dump of raw canvas pixels or highly nested React components, your backend will choke.
Looking at your UML diagram (specifically the Data Models block), you need them to send you data that maps cleanly to RoomDTO and PlacedDevice.
What to tell them:
"Hey team, for the layout parser, I don't need the visual properties (like wall colors or line thickness). I strictly need the logical bounding boxes of the rooms, the square footage, and the (X, Y) coordinates of structural elements (plugs, windows) and placed devices."
Proposed JSON Structure (Your Provisional Parser Target): You can use this JSON block as your standard agreement. If they send it like this, your job becomes much easier:
JSON
{
  "setupId": "12345",
  "maxBudget": 1500.00,
  "targetEcosystem": "Google Home",
  "rooms": [
    {
      "id": "room_1",
      "squareMeters": 25.5,
      "plugs": [ {"x": 10.5, "y": 2.0}, {"x": 15.0, "y": 8.5} ],
      "windows": [ {"x": 0.0, "y": 5.0} ]
    }
  ],
  "devices": [
    {
      "deviceId": "dev_992",
      "coordinates": {"x": 10.0, "y": 2.0}
    }
  ]
}


Task 2.2: The Validation Endpoint (POST /api/validate-layout)
For this step, you'll create a Spring Boot Controller to catch that JSON and validate that it isn't corrupted or missing vital information. We do this using standard Spring Validation (@Valid, @NotNull, etc.).
1. The DTOs (Data Transfer Objects): Create classes that match the JSON structure exactly. (Note: I'm using standard Java records here for brevity, but standard classes with Getters/Setters work perfectly too).
Java
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.NotEmpty;
import java.util.List;

public record Point2DDTO(@NotNull Double x, @NotNull Double y) {}

public record RoomPayloadDTO(
    @NotNull String id,
    @NotNull Double squareMeters,
    List<Point2DDTO> plugs,
    List<Point2DDTO> windows
) {}

public record PlacedDevicePayloadDTO(
    @NotNull String deviceId,
    @NotNull Point2DDTO coordinates
) {}

public record LayoutValidationRequest(
    @NotNull Double maxBudget,
    @NotEmpty List<RoomPayloadDTO> rooms,
    List<PlacedDevicePayloadDTO> devices
) {}

2. The Controller: Here is the endpoint that receives the JSON. The @Valid annotation automatically checks that the required fields aren't null. If the JSON is completely malformed, Spring Boot will automatically throw a 400 Bad Request.
Java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import jakarta.validation.Valid;

@RestController
@RequestMapping("/api")
public class LayoutController {

    private final LayoutService layoutService;

    public LayoutController(LayoutService layoutService) {
        this.layoutService = layoutService;
    }

    @PostMapping("/validate-layout")
    public ResponseEntity<?> validateLayout(@Valid @RequestBody LayoutValidationRequest request) {
        // If the code reaches here, the JSON is valid and not corrupted!
        
        // Next step: Send it to the service layer for the business logic validation
        List<ValidationResult> results = layoutService.processAndValidateLayout(request);
        
        return ResponseEntity.ok(results);
    }
}


Task 2.3: Extraction & Integration into the Rules Engine
Now that you have the raw data parsed safely, you need to turn it into your domain models (SetupBuild, RoomDTO, PlacedDevice from your UML) and feed them to the SpatialAnalyzer and CompatibilityEngine.
Java
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class LayoutService {

    private final SpatialAnalyzer spatialAnalyzer;
    private final CompatibilityEngine compatibilityEngine;

    public LayoutService(SpatialAnalyzer spatialAnalyzer, CompatibilityEngine compatibilityEngine) {
        this.spatialAnalyzer = spatialAnalyzer;
        this.compatibilityEngine = compatibilityEngine;
    }

    public List<ValidationResult> processAndValidateLayout(LayoutValidationRequest request) {
        
        // 1. EXTRACTION: Convert the incoming request DTO into your core UML models
        SetupBuild currentBuild = extractAndBuildSetup(request);

        // 2. INTEGRATION (Spatial Checks from your UML):
        for (RoomDTO room : currentBuild.getRooms()) {
            // Check if devices placed in this room are close enough to the plugs
            for (PlacedDevice device : currentBuild.getDevices()) {
                 ValidationResult plugCheck = spatialAnalyzer.checkPlugDistance(device, room);
                 // ... handle result (add to a list of warnings if invalid)
            }
            
            // Check if the smart bulbs placed have enough lumens for the room's square meters
            ValidationResult lumenCheck = spatialAnalyzer.checkLumenCoverage(room, currentBuild.getDevices());
        }

        // 3. INTEGRATION (Rule Engine from your UML):
        // Run global compatibility checks (Ecosystem mismatch, missing hubs, etc.)
        List<ValidationResult> globalResults = compatibilityEngine.runAllChecks(currentBuild);

        return globalResults;
    }

    private SetupBuild extractAndBuildSetup(LayoutValidationRequest request) {
        // Logic to map the LayoutValidationRequest into your actual SetupBuild object
        // This will likely involve doing a DB lookup to convert "deviceId" into a full "DeviceDTO"
        return new SetupBuild(); 
    }
}


This structure directly fulfills your task list while perfectly respecting the architecture laid out in your UML diagram.


**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok 
* **Opinie personală:** Răspunsul a fost extrem de util și a înțeles foarte bine contextul de business și necesitatea decuplării reprezentării vizuale de modelul logic de backend. Ghidajul a clarificat fluxul de intrare a datelor din JSON prin controller și delegarea logicii de validare de business către motoarele de compatibilitate și analiză spațială.
* **Corecții aplicate:** Am mapat implementarea pe pachetul dedicat din proiectul nostru (gr.A4.SmartHouseBuilder.team2), implementând endpoint-ul real în LayoutController.java.

### 🔹 April 21 at 9:30 PM - Conectarea Frontend-ului cu API-ul real pentru sugestii de dispozitive
**Model agent: Gemini Apps**

**1. Context & Prompt:**
> acum as vrea sa imi conectez backendul cu frontendul, vreau ca tunci cand am fetch suggestions sa apelez metoda GET http://localhost:20025/api/devices/suggestions care imi returneaza un json ca mai jos cu mai multe detalii despre device si sa le afiseze pe alea:
{
"id": "layout-power-test",
"scale": "cm",
"maxBudget": 5000.00,
"targetEcosystem": "Apple HomeKit",
"rooms": [
{
"id": "room-power-01",
"squareMeters": 20.0,
"plugs": [
{ "x": 100.0, "y": 0.0 },
{ "x": 400.0, "y": 0.0 }
]
}
],
"devices": [
{
"coordinates": { "x": 100.0, "y": 10.0 },
"device": {
"id": "dev-ac",
"name": "Smart AC",
"price": 1000.0,
"requiresPlug": true,
"deviceType": "AC",
"powerConsumption": 2500.0
}
},
{
"coordinates": { "x": 100.0, "y": 20.0 },
"device": {
"id": "dev-heater",
"name": "Smart Heater",
"price": 500.0,
"requiresPlug": true,
"deviceType": "HEATER",
"powerConsumption": 2000.0
}
},
{
"coordinates": { "x": 400.0, "y": 10.0 },
"device": {
"id": "dev-tv",
"name": "Smart TV",
"price": 800.0,
"requiresPlug": true,
"deviceType": "TV",
"powerConsumption": 200.0
}
}
]
}


**2. Răspuns AI:**
Excelent! Acesta este momentul în care aplicația prinde viață. Trecerea de la date simulate (mock data) la un API real este un pas important.
Din JSON-ul pe care mi l-ai arătat, observăm un detaliu cheie: backend-ul tău returnează o listă numită devices, iar informațiile despre produs se află "îngropate" cu un nivel mai jos, în obiectul device (ex: item.device.name, nu direct item.name).
Pentru a face asta să funcționeze, trebuie să modificăm doar componenta SuggestedProductsView din fișierul tău SetupWizard.jsx. Vom folosi fetch pentru a apela metoda GET și vom "mapa" (transforma) datele primite în formatul pe care îl așteaptă interfața ta.
Iată cum arată codul actualizat pentru acea componentă:
Codul Actualizat
Înlocuiește componenta ta veche SuggestedProductsView cu aceasta:
JavaScript
// ── COMPONENTA ACTUALIZATĂ: Vizualizare Sugestii Produse ──────────────────────────
const SuggestedProductsView = ({ onConfirm, onBack }) => {
    const s = useWizardStore();
    const [products, setProducts] = useState([]);
    const [loading, setLoading] = useState(true);
    const [selectedIds, setSelectedIds] = useState([]);
    const [error, setError] = useState(null); // Adăugăm state pentru erori

    // O funcție mică pentru a da iconițe în funcție de deviceType-ul de la backend
    const getDeviceIcon = (type) => {
        const typeUpper = type?.toUpperCase();
        if (typeUpper === 'AC') return '❄️';
        if (typeUpper === 'HEATER') return '🔥';
        if (typeUpper === 'TV') return '📺';
        return '🔌'; // Default icon
    };

    useEffect(() => {
        const fetchSuggestions = async () => {
            setLoading(true);
            setError(null);
            
            try {
                // 1. Apelăm metoda GET către backend-ul tău
                const response = await fetch('http://localhost:20025/api/devices/suggestions');
                
                if (!response.ok) {
                    throw new Error(`Eroare de la server: ${response.status}`);
                }

                // 2. Extragem JSON-ul
                const data = await response.json();

                // 3. Transformăm datele din backend în formatul așteptat de UI
                const mappedProducts = data.devices.map(item => ({
                    id: item.device.id,
                    name: item.device.name,
                    price: item.device.price,
                    category: item.device.deviceType,
                    icon: getDeviceIcon(item.device.deviceType),
                    power: item.device.powerConsumption,
                    // Backend-ul nu trimite brand/protocol în JSON-ul dat, le setăm default
                    brand: 'SmartDevice', 
                    protocol: item.device.requiresPlug ? 'Plug-in' : 'Wireless'
                }));

                // 4. Filtrăm produsele în funcție de bugetul setat în Wizard (dacă e nevoie)
                const filtered = mappedProducts.filter(p => p.price <= s.priceRange[1]);
                
                setProducts(filtered);
            } catch (err) {
                console.error("Eroare la preluarea datelor:", err);
                setError(err.message);
            } finally {
                setLoading(false);
            }
        };

        fetchSuggestions();
    }, [s.priceRange]);

    const toggleProduct = (id) => {
        setSelectedIds(prev => prev.includes(id) ? prev.filter(x => x !== id) : [...prev, id]);
    };

    const totalPrice = products
        .filter(p => selectedIds.includes(p.id))
        .reduce((sum, p) => sum + p.price, 0);

    return (
        <div className="step-content">
            <h2>Dispozitive recomandate</h2>
            {error ? (
                <p style={{ color: '#FF4D4D' }}>Nu am putut încărca datele: {error}</p>
            ) : (
                <p>Am găsit {products.length} produse care se potrivesc bugetului tău de {s.priceRange[1]}€</p>
            )}

            <div className="custom-scrollbar" style={{ maxHeight: '380px', overflowY: 'auto', padding: '10px' }}>
                {loading ? (
                    <div style={{ padding: '40px', textAlign: 'center' }}>Se caută cele mai bune oferte... ⏳</div>
                ) : (
                    <div className="suggestions-list">
                        {products.map(p => (
                            <div
                                key={p.id}
                                className={`option-card ${selectedIds.includes(p.id) ? 'selected' : ''}`}
                                onClick={() => toggleProduct(p.id)}
                                style={{ marginBottom: '12px' }}
                            >
                                <div className="option-icon">{p.icon}</div>
                                <div style={{ flex: 1 }}>
                                    <div style={{ fontWeight: 700, fontSize: '0.9rem' }}>{p.name}</div>
                                    {/* Am afișat și consumul de putere (W) primit din backend */}
                                    <div style={{ fontSize: '0.75rem', opacity: 0.7 }}>
                                        {p.category} · {p.power}W · {p.protocol}
                                    </div>
                                </div>
                                <div style={{ fontWeight: 800, color: 'var(--wz-accent)' }}>{p.price}€</div>
                            </div>
                        ))}
                    </div>
                )}
            </div>

            <div className="nav-footer">
                <div style={{ fontSize: '0.9rem', fontWeight: 700 }}>
                    Total selectat: <span style={{ color: 'var(--wz-accent)' }}>{totalPrice}€</span>
                </div>
                <div style={{ display: 'flex', gap: '12px' }}>
                    <button className="btn-wizard btn-prev" onClick={onBack}>Înapoi</button>
                    <button
                        className="btn-wizard btn-next"
                        onClick={() => onConfirm(products.filter(p => selectedIds.includes(p.id)))}
                    >
                        Începe proiectul 〉
                    </button>
                </div>
            </div>
        </div>
    );
};

Ce s-a schimbat?
fetch(): Acum apelăm direct http://localhost:20025/api/devices/suggestions. Fiind metoda GET, nu mai avem nevoie de method: 'POST' sau body.
Maparea Structurii (data.devices.map(...)): Codul preia item.device.name în loc de item.name, aliniindu-se perfect cu JSON-ul backend-ului tău.
Consumul de Energie: Deoarece backend-ul îți dă powerConsumption, l-am adăugat în interfață ({p.power}W) ca să arate mai tehnic și mai "smart".

⚠️ Un "Gotcha" foarte important: Eroarea CORS
Când rulezi codul, s-ar putea să vezi că nu apar produsele, iar în consola din browser (F12) să ai o eroare roșie legată de CORS (Cross-Origin Resource Sharing).
De ce? Frontend-ul tău rulează pe portul 5173, iar backend-ul pe 20025. Browser-ul blochează din motive de securitate cererile între porturi diferite, dacă backend-ul nu permite asta explicit.
Cum rezolvi dacă apare? Trebuie să îi spui backend-ului (bănuiesc că e Java Spring Boot după port) să accepte cereri. Dacă folosești Spring, adaugă asta deasupra controller-ului tău:
Java
@CrossOrigin(origins = "http://localhost:5173")
@RestController
// ...


**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Răspunsul a fost extrem de util, clar și direct la obiect. AI-ul a sesizat din prima secundă ierarhia JSON-ului (faptul că datele despre produs erau imbricate sub nodul device) și a rezolvat eficient maparea.
* **Corecții aplicate:** Am integrat codul în fișierul SetupWizard.jsx din subpachetul de frontend, asigurându-mă că importul hook-ului de stare globală (useWizardStore) este corect rezolvat.


### 🔹 May 22 at 5:54 PM - Improvement la agent-ul AI
**Model agent: Gemini Apps**

**1. Context & Prompt:**
> Prompted cum as putea sa fac cautarea in baza de date mai randomizata, stiu ca profu a zis ca vrea sa pun agentul ai sa apeleze tool-urile de cautare de mai multe ori (aprox. 10)


**2. Răspuns AI:**
Ideea profesorului este foarte bună și se numește în domeniu "Exploratory Search". Scopul este ca agentul să nu se blocheze într-o singură interpretare a dorinței tale, ci să "exploreze" mai multe unghiuri (de exemplu: un unghi axat pe buget, unul pe confort, altul pe securitate etc.).

Ca să faci asta să funcționeze fără să încarci serverul inutil, trebuie să transformi systemPrompt-ul tău dintr-unul "pasiv" (doar răspunde) într-unul "explorator" (investighează).

Iată cum poți implementa asta:
1. Actualizează Prompt-ul de Sistem (Core Strategy)

Trebuie să îi spui explicit AI-ului că misiunea lui este să adune o diversitate mare de opțiuni, nu doar să găsească prima potrivire.

În SimpleAiService.java, actualizează systemPrompt-ul astfel:

String systemPrompt = """
    You are an AI Smart Home Store Explorer. 
    Your goal is to provide the user with the most diverse and high-quality product recommendations.
    
    EXPLORATION STRATEGY:
    1. To ensure high quality, perform 5-10 distinct search operations using your tools.
    2. Vary your search angles: 
       - Search for budget-friendly options.
       - Search for premium/high-end options.
       - Search for different categories (Security, Energy, Comfort, Entertainment).
       - Search using different keywords related to the user's request.
    3. Aggregate all results from these multiple searches.
    4. Eliminate duplicates.
    5. Return the final unique list of IDs as a JSON array.
    
    CRITICAL: Do not just search once! Call the search tools multiple times with 
    different parameters to broaden the discovery.
    """;

2. Asigură-te că DeviceTools suportă "Multi-Angle"

Pentru ca AI-ul să poată face acele căutări diverse, DeviceTools trebuie să îi ofere suficiente opțiuni. Dacă ai doar o funcție de search, AI-ul va fi limitat.

Asigură-te că în DeviceTools.java ai metode care permit unghiuri diferite:

@Tool(description = "Search devices by category")
public List<HardwareDevice> searchByCategory(Integer categoryId) { ... }

@Tool(description = "Search devices by price range")
public List<HardwareDevice> searchByPriceRange(Double min, Double max) { ... }

@Tool(description = "Search devices by keyword")
public List<HardwareDevice> searchByKeyword(String keyword) { ... }

3. De ce AI-ul va face asta?

Când AI-ul vede în systemPrompt instrucțiunea "Perform 5-10 distinct search operations", mecanismul de Tool Calling din Spring AI va înțelege că trebuie să "înșiruiască" apelurile.

    Cum va arăta execuția: 1. AI-ul va apela searchByKeyword("camera"). 2. Primește rezultatele. 3. AI-ul va apela searchByCategory(1) (Security). 4. Primește rezultatele. 5. AI-ul va apela searchByPriceRange(0, 100). 6. ... și tot așa.

4. Sfat pentru a evita "spam-ul" (Limitarea)

Dacă profesorul insistă pe numărul "10", AI-ul s-ar putea să consume multe token-uri. Poți adăuga în codul tău o mică limitare în searchWithAgent pentru a fi sigură că nu rulează la infinit:

// În SimpleAiService.java, înainte de call()
// Spring AI permite configurarea numărului maxim de tool-calls într-o singură iterație
var response = chatClient.prompt()
        .system(systemPrompt)
        .user(userMessage)
        .tools(deviceTools)
        .options(OpenAiChatOptions.builder().withMaxToolCalls(10).build()) // <--- Aici forțezi limita
        .call()
        .content();

5. Verificarea cu SonarLint

Acum că ai instalat SonarLint, fii atentă la un lucru: când vei avea multe apeluri de tip tools și variabile stocate, s-ar putea să primești avertismente de tip "Cognitive Complexity" (metoda e prea lungă/complexă).

    Dacă SonarLint îți dă "Code Smell": Înseamnă că metoda searchWithAgent a devenit prea complicată.
    Rezolvarea: Extrage logica de "agregare a rezultatelor" într-o metodă privată separată (de exemplu private List<Long> mergeResults(...)). Asta va face codul să fie perfect curat pentru profesor și pentru SonarLint!

Vrei să încercăm să implementăm și o metodă de mergeResults ca să arate codul tău foarte profesionist în fața profesorului?



**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Răspunsul a oferit o fundație excelentă pentru înțelegerea conceptului de "Exploratory Search". Discuțiile ulterioare au fost decisive si au rezolvat problema transferului de date între module fără a compromite integritatea bazei de date. Explicațiile tehnice despre cum să evit "diluarea contextului" în prompturi au fost esențiale pentru calitatea rezultatelor.
* **Corecții aplicate:** Am rafinat systemPrompt-ul pentru a echilibra autonomia AI-ului cu instrucțiunile stricte ale utilizatorului, păstrând în același timp "legenda" categoriilor pentru precizie maximă.



### 🔹 May 23 at 6:43 PM - Creare clase de test
**Model agent: Gemini Apps**

**1. Context & Prompt:**
> Prompted bun acum fa o clasa de test pentru: Backend/src/main/java/gr/A4/SmartHouseBuilder/tools/DeviceTools.java


**2. Răspuns AI:**
Pentru a testa clasa DeviceTools.java, vom folosi o abordare mult mai simplă și mai rapidă decât la Controller.

Deoarece DeviceTools este un serviciu care comunică doar cu baza de date (HardwareDeviceRepository), nu avem nevoie să pornim contextul de Spring sau filtrele de securitate. Vom scrie un test unitar pur folosind Mockito. Astfel, testele vor rula instantaneu, iar SonarLint va fi foarte mulțumit.

Creează fișierul DeviceToolsTest.java în src/test/java/gr/A4/SmartHouseBuilder/tools/ și adaugă următorul cod:

package gr.A4.SmartHouseBuilder.tools;

import gr.A4.SmartHouseBuilder.model.HardwareDevice;
import gr.A4.SmartHouseBuilder.repository.HardwareDeviceRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class) // Folosim Mockito simplu, fără a încărca tot Spring-ul
class DeviceToolsTest {

    @Mock
    private HardwareDeviceRepository deviceRepository;

    @InjectMocks
    private DeviceTools deviceTools;

    private List<HardwareDevice> mockDevices;

    @BeforeEach
    void setUp() {
        // Creăm o listă de 15 dispozitive false pentru a testa dacă funcționează limitarea de 10
        mockDevices = new ArrayList<>();
        for (long i = 1; i <= 15; i++) {
            HardwareDevice device = new HardwareDevice();
            device.setId(i);
            device.setName("Smart Device " + i);
            mockDevices.add(device);
        }
    }

    @Test
    void searchByCategory_ReturnsMax10Devices() {
        // Arrange
        Integer categoryId = 10; // TV
        // Când se apelează baza de date, returnăm lista de 15
        when(deviceRepository.findTop50ByCategoryId(categoryId)).thenReturn(mockDevices);

        // Act
        List<HardwareDevice> result = deviceTools.searchByCategory(categoryId);

        // Assert
        assertEquals(10, result.size(), "Trebuie să returneze maxim 10 elemente, datorită limitei din tool.");
        verify(deviceRepository, times(1)).findTop50ByCategoryId(categoryId);
    }

    @Test
    void searchByCategory_ReturnsEmptyList_WhenNoDevicesFound() {
        // Arrange
        Integer categoryId = 99; // Categorie inexistentă
        when(deviceRepository.findTop50ByCategoryId(categoryId)).thenReturn(new ArrayList<>());

        // Act
        List<HardwareDevice> result = deviceTools.searchByCategory(categoryId);

        // Assert
        assertTrue(result.isEmpty(), "Lista trebuie să fie goală dacă nu s-au găsit produse în baza de date.");
    }

    @Test
    void searchByBudget_ReturnsAvailableDevices_WhenLessThan10() {
        // Arrange
        Double budget = 150.0;
        // Simulăm cazul în care găsim doar 5 produse în buget (mai puțin de 10)
        List<HardwareDevice> smallList = mockDevices.subList(0, 5); 
        when(deviceRepository.findTop50ByPriceLessThanEqual(budget)).thenReturn(smallList);

        // Act
        List<HardwareDevice> result = deviceTools.searchByBudget(budget);

        // Assert
        assertEquals(5, result.size(), "Trebuie să returneze toate cele 5 elemente găsite.");
        verify(deviceRepository, times(1)).findTop50ByPriceLessThanEqual(budget);
    }

    @Test
    void searchByBrand_ReturnsMax10Devices() {
        // Arrange
        String brand = "Samsung";
        when(deviceRepository.findTop50ByBrandIgnoreCase(brand)).thenReturn(mockDevices);

        // Act
        List<HardwareDevice> result = deviceTools.searchByBrand(brand);

        // Assert
        assertEquals(10, result.size());
        verify(deviceRepository, times(1)).findTop50ByBrandIgnoreCase(brand);
    }
}

De ce este acest test perfect organizat:

    Fără bătăi de cap cu Securitatea: Observi că lipsește @WebMvcTest și addFilters = false. Deoarece testăm o clasă cu logică simplă de afaceri, @ExtendWith(MockitoExtension.class) este suficient. Asta face ca testul să se execute în câteva milisecunde.
    Acoperă limitarea (Limit 10): Logica ta specială (.limit(10)) din fișierul original este testată riguros. Injectăm 15 obiecte de mock și verificăm dacă codul returnează exact 10 (assertEquals(10, result.size())).
    Acoperă listele mici: La testul searchByBudget, verificăm dacă logica nu crapă în situația în care baza de date întoarce mai puțin de 10 rezultate (ex: 5).
    Verifică repository-ul: Folosind verify(...) ne asigurăm că metoda ta apelează exact funcția de care are nevoie din HardwareDeviceRepository, prevenind astfel orice cod șters sau comentat din greșeală în viitor.

Această clasă ar trebui să îți aducă "Coverage-ul" pentru DeviceTools.java aproape de 100%! Spune-mi dacă mai ai nevoie și de alte teste.

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Răspunsul a fost foarte eficient, propunând o abordare de testare unitară "pură" (folosind MockitoExtension), care este mult mai rapidă și mai robustă decât testarea de integrare. Explicația privind diferența dintre un test care încarcă tot contextul Spring și unul care folosește mock-uri a fost esențială pentru menținerea unei viteze mari de build și execuție în CI/CD (SonarQube).
* **Corecții aplicate:** Testele au acoperit atât situațiile de succes (listă plină), cât și cazurile de eroare (listă goală sau listă sub limita de 10 elemente), asigurând un procent de Branch Coverage ridicat, conform standardelor cerute de SonarLint.