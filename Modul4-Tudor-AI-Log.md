# Documentație Interacțiune AI - Panainte Tudor-Emanuel
### **Modul:** 4
### **Rol:** UX + Backend

---

# First Sprint
### 🔹 [TITLU TASK: Generare structură JSON]
**1. Context & Prompt:**
>“Uite acest exemplu de clasa record pentru specificatiile unor produse smart.
(exemplu)
Mai este vreun parametru pe care ar trebui sa-l adaug sau este vreo greseala in codul scris de mine?”

**2. Răspuns AI:**
Diverse propuneri de ajustari/imbunatatiri

**Exemplu raspuns:**

Iata review-ul:
energy_class: Excelenta ideea cu Enum-ul! Este cea mai buna abordare. Creeaza un Enum cu noile clase energetice europene (A, B, C, D, E, F, G) si eventual adauga (A_PLUS, A_PLUS_PLUS, A_PLUS_PLUS_PLUS) pentru produsele mai vechi. Adauga obligatoriu si @NotNull.
power_consumption_w: Schimba din String in Integer. Puterea in wati este o valoare pur matematica si o vei folosi pentru filtre (ex: sub 2000W). Adauga @NotNull si @Min(value = 1).

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok 
* **Opinie personală:** Foarte util, intelegea bine structura si imi atragea atentia asupra lucrurilor pe care le uitasem/gresisem
* **Corecții aplicate:** Mai dadea propuneri in plus, care nu imi conveneau si doar nu le implementam

***

# Second Sprint

### 🔹 [TITLU TASK: Populare baza de date pentru testing]
**1. Context & Prompt:**
>populeaza baza de date cu cate 3 deviceuri pentru fiecare categorie, preferabil deviceurile sa fie cat mai unice.

**2. Răspuns AI:**

```SQL
INSERT INTO devices (category_id, name, brand, description, image_url, communication_protocol, specifications) 
VALUES 
-- 1. CAMERE SMART (category_id: 1) 
(1, 'Tapo C200', 'TP-Link', 'Camera inteligenta de interior cu rotire 360.', 'url_tapo_c200.jpg', 'WIFI', '{"resolution": "FHD_1080P", "field_of_view_degrees": 114, "has_night_vision": true, "optical_zoom_x": 0, "digital_zoom_x": 4, "storage_type": "MICRO_SD", "power_source": "WIRED", "communication_protocol": "WIFI"}'), 
(1, 'Argus 3 Pro', 'Reolink', 'Camera exterior 100% fara fir cu panou solar.', 'url_argus3.jpg', 'WIFI', '{"resolution": "QHD_2K", "field_of_view_degrees": 122, "has_night_vision": true, "optical_zoom_x": 1, "digital_zoom_x": 16, "storage_type": "LOCAL_AND_CLOUD", "power_source": "SOLAR", "communication_protocol": "WIFI"}'), 
(1, 'UniFi Protect G4', 'Ubiquiti', 'Camera profesionala 4K cu alimentare prin cablu de net.', 'url_unifi_g4.jpg', 'WIFI', '{"resolution": "UHD_4K", "field_of_view_degrees": 110, "has_night_vision": true, "optical_zoom_x": 3, "digital_zoom_x": 0, "storage_type": "NVR", "power_source": "POE", "communication_protocol": "WIFI"}'), 
-- 2. PRELUNGITOARE SMART (category_id: 2) 
(2, 'P130 Smart Strip', 'Tapo', 'Prelungitor smart cu 3 prize si 3 porturi USB.', 'url_tapo_p130.jpg', 'WIFI', '{"number_of_sockets": 3, "number_of_usb_ports": 3, "max_power_w": 3680, "max_current_a": 16, "has_energy_monitoring": true, "cable_length_m": 1.5, "communication_protocol": "WIFI"}'), 
(2, 'Gosund CP5', 'Gosund', 'Prelungitor compact ideal pentru birou.', 'url_gosund_cp5.jpg', 'WIFI', '{"number_of_sockets": 4, "number_of_usb_ports": 0, "max_power_w": 2500, "max_current_a": 10, "has_energy_monitoring": false, "cable_length_m": 2.0, "communication_protocol": "WIFI"}'), 
(2, 'Eve Energy Strip', 'Eve', 'Prelungitor premium compatibil cu Apple HomeKit.', 'url_eve_strip.jpg', 'THREAD', '{"number_of_sockets": 3, "number_of_usb_ports": 0, "max_power_w": 3680, "max_current_a": 16, "has_energy_monitoring": true, "cable_length_m": 1.9, "communication_protocol": "THREAD"}'), 
. . .
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ❌ Incomplet
* **Opinie personală:** A fost util insa cu mici greseli in special cu denumirile enumurilor de la specificatii
* **Corecții aplicate:** A trebuit sa modific lucruri in jsonul specificatii deoarece gresea enumurile si alte lucruri, desi erau discutate in acelasi chat cu nu mult timp in urma

***

# Third Sprint
### 🔹 [TITLU TASK: Algoritm de sugestii device-uri]

## Algoritmul de sugestii
> [!NOTE]
> **Avand deja un algoritm functional dar care putea fi imbunatatit. Discutie pentru a stabili cea mai buna abordare asupra bugetului**

**Context & Prompt 1:**


>cred ca mi s ar parea mai logic asa:
ia cel mai ieftina camera, cel mai ieftin senzor si cel mai ieftin hub, verifica <=bugetul, daca da, trece la urmatoarea grupa,
a doua cea mai ieftina camera, al doilea cel mai ieftin senzor si al doilea cel mai ieftin hub, verifica din nou cu bugetul
si tot asa pana ori nu mai sunt bani ori nu mai are deviceuri. 
In acelasi timp, ma gandesc ca poate el nu vrea sa puna doar o camera sa zicem, deci nu stiu daca e chiar bine, tu ce parere ai de ideea mea?

**Răspuns AI:**

Salut! Ideea ta este foarte logica din punct de vedere matematic si algoritmic. Fix in stilul asta de "runde" (Round-Robin) functioneaza codul pe care l-am scris mai devreme.

Dar ai pus punctul pe "i" la final: comportamentul uman la cumparaturi schimba datele problemei. Daca aplicam logica "a doua cea mai ieftina camera in runda 2", ne lovim de niste capcane majore de UX (User Experience) din viata reala:

1. Sindromul "Ghiveciului de branduri"
Daca un client vrea 3 camere de securitate pentru casa, el va cumpara 3 camere IDENTICE (de exemplu, 3 bucati de Tapo C200). Nimeni nu va cumpara un Tapo la usa, un Reolink pe terasa si un Ubiquiti in garaj, pentru ca ar insemna sa instaleze 3 aplicatii diferite pe telefon. Algoritmul, daca ia "modele diferite pe rand", ii va oferi exact un astfel de ghiveci.

2. Elementele unice obligatorii
Pentru Hub-uri (creierul casei), Routere si Aspiratoare Robot, omul are nevoie de o singura bucata pentru tot apartamentul/casa. Daca in runda 2 algoritmul ii mai adauga pe lista "al doilea cel mai ieftin hub", pur si simplu ii irosim bugetul pe chestii pe care nu le va folosi niciodata in paralel.

Ce iti recomand eu (Sinergia perfecta intre backend si frontend):
Avand in vedere ca tu deja ai o interfata de React foarte faina, unde utilizatorul poate selecta si deselecta optiuni, cel mai sanatos este sa privim rezultatul acestui algoritm ca pe un "Meniu de Optiuni Compatibile si Recomandate", nu ca pe un cos final de cumparaturi.

Varianta ideala de functionare ar fi asa:

Pastram frana pentru infrastructura: Hub-urile, Routerele si Aspiratoarele sunt limitate la 1. Algoritmul cauta cea mai buna optiune in buget si atat.

Meniu deschis la senzori si camere: Algoritmul va rula si va pune pe ecran mai multe MODELE de camere, prize si senzori (in functie de cati bani are omul).

Puterea e la client: El va vedea in acel meniu generat de React: "Uite, ai buget atat pentru modelul Tapo la 50 eur, cat si pentru modelul Reolink la 100 eur". Clientul se uita, alege modelul care ii face cu ochiul (da click pe el sa se faca albastru cum ai facut in CSS), si mai tarziu (cand da Start Project), il poti intreba "Ok, cate bucati vrei din modelul Tapo pe care l-ai ales?".

In felul acesta, algoritmul tau isi face treaba perfect (ii ofera doar lucruri compatibile cu Alexa/Apple si care intra in suma de 1500 EUR), dar clientul nu se simte fortat sa cumpere ceva exact cum i-a dictat un robot, ci simte ca are libertate de alegere.

**Context & Prompt 2:**
>da dar uite sa zicem ca din cauza modului in care e facut algoritmul acum, asta recomanda o camera de 100 de lei, dar apoi pe cea de 110 nu o mai recomanda ca nu mai are bani, ceea ce e putin absurd mi se pare ca na sunt 10 lei, o diferenta foarte mica

**Răspuns AI:**

Ai extrem de mare dreptate și ai pus degetul pe o problemă clasică de arhitectură a aplicațiilor de e-commerce! Ceea ce ai observat tu se numește "problema selecției absolute".

Dacă noi scădem din buget prețul întreg pentru fiecare produs pe care i-l arătăm pe ecran, algoritmul presupune că utilizatorul le va cumpăra pe toate (și pe cea de 100 lei, și pe cea de 110 lei). În realitate, așa cum ai spus, el vrea să vadă opțiunile pe ecran ca să aleagă una dintre ele.

Pentru a repara asta elegant și a-i oferi "meniuri de opțiuni" logice (cum e camera de 100 și cea de 110 lei), trebuie să transformăm algoritmul într-unul bazat pe Costul de Upgrade (Diferența de preț).

Cum funcționează logica nouă:
Algoritmul ia cel mai ieftin produs din fiecare categorie (ex: Camera la 100 RON). Scade 100 RON din buget. Acesta este "Setup-ul de bază".

În runda a doua, când se uită la camera de 110 RON, NU mai scade 110 RON din buget. Scade doar diferența: 10 RON. De ce? Pentru că dacă clientul bifează camera de 110, o va debifa pe cea de 100. El plătește doar un "upgrade" de 10 lei!

Oprim algoritmul la maxim 3 opțiuni pe fiecare categorie. Dacă are 10 camere în baza de date, îi dăm doar top 3 cele mai bune care îi încap în buget, ca să nu aibă un ecran kilometric (un om are nevoie de opțiuni, nu de confuzie).

>### APPROVE 👍 

**Răspuns AI:**

Iată metoda buildBalancedSetupWithinBudget rescrisă pentru a implementa această "Magie a Upgrade-urilor":

```JAVA
private List<HardwareDevice> buildBalancedSetupWithinBudget(List<HardwareDevice> availableDevices, double maxBudget) {
        Map<Integer, Queue<HardwareDevice>> groupedDevices = new HashMap<>();

        for (HardwareDevice d : availableDevices) {
            groupedDevices.computeIfAbsent(d.getCategoryId(), k -> new LinkedList<>()).add(d);
        }

        for (Queue<HardwareDevice> q : groupedDevices.values()) {
            ((LinkedList<HardwareDevice>) q).sort(Comparator.comparing(d -> d.getPrice() != null ? d.getPrice() : Double.MAX_VALUE));
        }

        List<HardwareDevice> recommendedSetup = new ArrayList<>();
        double currentTotal = 0.0;
        
        // Memoram cat a costat primul produs (cel mai ieftin) din fiecare categorie
        Map<Integer, Double> basePricePerCategory = new HashMap<>();
        Map<Integer, Integer> categoryCount = new HashMap<>();

        boolean addedInRound;
        do {
            addedInRound = false;
            for (Integer catId : new ArrayList<>(groupedDevices.keySet())) {
                Queue<HardwareDevice> queue = groupedDevices.get(catId);

                if (queue != null && !queue.isEmpty()) {
                    
                    // LIMITĂM la maxim 3 opțiuni per categorie pe ecran
                    if (categoryCount.getOrDefault(catId, 0) >= 3) {
                        groupedDevices.remove(catId);
                        continue;
                    }

                    HardwareDevice candidate = queue.peek();
                    double price = candidate.getPrice() != null ? candidate.getPrice() : 0.0;

                    if (price <= 0) {
                        queue.poll();
                        addedInRound = true;
                        continue;
                    }

                    // AICI E LOGICA TA DE BUN SIMT: Calculam cat il "costa" de fapt pe client sa vada aceasta optiune
                    double costToCompute;
                    if (!basePricePerCategory.containsKey(catId)) {
                        // E primul produs din categorie (Setup-ul de baza), deci retinem pretul intreg
                        costToCompute = price; 
                    } else {
                        // E o varianta alternativa! Consuma din buget DOAR diferenta (upgrade-ul) fata de cel mai ieftin
                        costToCompute = price - basePricePerCategory.get(catId); 
                    }

                    // Am pus si o marja de toleranta de 5% (ex: daca depaseste cu cativa euro, tot il aratam pe ecran)
                    if (currentTotal + costToCompute <= maxBudget + (maxBudget * 0.05)) {
                        recommendedSetup.add(queue.poll());
                        currentTotal += costToCompute;
                        
                        // Daca e primul produs, il salvam ca pret de baza
                        if (!basePricePerCategory.containsKey(catId)) {
                            basePricePerCategory.put(catId, price);
                        }
                        
                        categoryCount.put(catId, categoryCount.getOrDefault(catId, 0) + 1);
                        addedInRound = true;
                    } else {
                        // E prea scump chiar si ca upgrade, eliminam complet categoria
                        queue.clear();
                    }
                }
            }
        } while (addedInRound);

        System.out.println("Lista de sugestii generata cu succes (Capacitate maxima simulata: " + currentTotal + " EUR)");
        return recommendedSetup;
    }
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** A fost util, avea sugestii bune de imbunatatire a codului pe care deja il facusem
* **Corecții aplicate:** Inainte de a imi da cod, discutam destul de mult, deci era pus in tema si nu facea greseli

## Clasa de test pentru algoritmul de sugestii

**Context & Prompt:**
>ok deci asta e codul:

``` JAVA
package gr.A4.SmartHouseBuilder.service;

import ...


@Service

public class DeviceSuggestionAlgorithmService {

private final HardwareDeviceRepository deviceRepository;

public DeviceSuggestionAlgorithmService(HardwareDeviceRepository deviceRepository) {
this.deviceRepository = deviceRepository;

}

public List<HardwareDevice> getSmartSuggestions(String criteriaString) {
Map<String, String> criteria = parseCriteriaString(criteriaString);


double budget = extractBudget(criteria.getOrDefault("Buget", "0"));
String desiredCategoriesStr = criteria.getOrDefault("Categorii dorite", "Toate");
String ecosystem = criteria.getOrDefault("Ecosistem", "Oricare");
String level = criteria.getOrDefault("Nivel", "Oricare");


List<HardwareDevice> allDevices = deviceRepository.findAll();
List<HardwareDevice> filteredByEcosystem = filterByEcosystem(allDevices, ecosystem);
List<HardwareDevice> filteredByLevel = filterByLevel(filteredByEcosystem, level);
List<HardwareDevice> filteredByCategory = filterByTargetCategories(filteredByLevel, desiredCategoriesStr, ecosystem);

return buildBalancedSetupWithinBudget(filteredByCategory, budget);

}

private Map<String, String> parseCriteriaString(String text) {
.....
```

>poti sa mi faci o clasa de test pentru el?

**Răspuns AI:**

Salut! Am pregatit clasa de test pentru algoritmul tau. Am folosit standardul din industrie pentru aplicatiile Spring Boot: JUnit 5 impreuna cu Mockito pentru a simula baza de date (repository-ul), astfel incat testele sa ruleze rapid si independent.

Am creat teste care verifica cele mai importante functionalitati introduse:
1. Logica de upgrade (unde platesti doar diferenta).
2. Sortarea corecta la final dupa categoryId.
3. Filtrarea corecta pe ecosistem (exemplu cu Apple).

Codul pentru DeviceSuggestionAlgorithmServiceTest.java
Poti crea acest fisier in folderul src/test/java/gr/A4/SmartHouseBuilder/service/.

>[!NOTE]
>Codul trimis de gemini continea cateva erori pe care le-am rezolvat, iar apoi i l-am retrimis si i-am spus ce zone ale codului de testat nu erau acoperite pentru a avea coverage cat mai mare

```Java
package gr.A4.SmartHouseBuilder.service;

import gr.A4.SmartHouseBuilder.model.HardwareDevice;
import gr.A4.SmartHouseBuilder.repository.HardwareDeviceRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class DeviceSuggestionAlgorithmServiceTest {

    @Mock
    private HardwareDeviceRepository deviceRepository;

    @InjectMocks
    private DeviceSuggestionAlgorithmService algorithmService;

    private List<HardwareDevice> mockDevices;

    @BeforeEach
    void setUp() {
        // Generam un set de date de test (Mock-uri) inainte de fiecare test
        HardwareDevice cam1 = createDevice(1, 1, "Tapo Camera", "TP-Link", 100.0, "WIFI", "motion");
        HardwareDevice cam2 = createDevice(2, 1, "Reolink Camera", "Reolink", 110.0, "WIFI", "motion");
        HardwareDevice cam3 = createDevice(3, 1, "Scumpa Camera", "Sony", 500.0, "WIFI", "motion");
        
        HardwareDevice hub1 = createDevice(4, 5, "Apple TV", "Apple", 150.0, "THREAD", "homekit");
        HardwareDevice hub2 = createDevice(5, 5, "Echo Dot", "Amazon", 50.0, "WIFI", "alexa");
        
        HardwareDevice sensor1 = createDevice(6, 8, "Senzor Usa", "Aqara", 20.0, "ZIGBEE", "contact");

        mockDevices = Arrays.asList(cam1, cam2, cam3, hub1, hub2, sensor1);
    }

    @Test
    void testUpgradeCostLogic_ShouldIncludeAlternativeIfWithinBudget() {
        when(deviceRepository.findAll()).thenReturn(mockDevices);

        // Buget: 115 EUR.
        // Cam 1 costa 100 -> Rame 15 EUR in buget.
        // Cam 2 costa 110 -> Upgrade-ul costa 10 EUR (110 - 100) -> Intra in buget! (100 + 10 = 110 <= 115)
        // Cam 3 costa 500 -> Prea scump.
        String criteria = "Buget: 115 EUR. Categorii dorite: Security";
        
        List<HardwareDevice> result = algorithmService.getSmartSuggestions(criteria);

        // Ne asteptam sa primim atat varianta ieftina, cat si prima varianta de upgrade, plus senzorul
        assertEquals(3, result.size(), "Ar trebui sa returneze 3 device-uri (2 camere si 1 senzor)");
        assertTrue(result.stream().anyMatch(d -> d.getName().equals("Tapo Camera")));
        assertTrue(result.stream().anyMatch(d -> d.getName().equals("Reolink Camera")));
        assertTrue(result.stream().anyMatch(d -> d.getName().equals("Senzor Usa")));
    }

    @Test
    void testSortingByCategoryId() {
        when(deviceRepository.findAll()).thenReturn(mockDevices);

        String criteria = "Buget: 1000 EUR. Categorii dorite: Toate";
        List<HardwareDevice> result = algorithmService.getSmartSuggestions(criteria);

        assertFalse(result.isEmpty());

        // Verificam daca id-urile categoriilor sunt in ordine strict crescatoare
        int previousCatId = -1;
        for (HardwareDevice device : result) {
            assertTrue(device.getCategoryId() >= previousCatId, "Lista nu este sortata crescator dupa Category ID!");
            previousCatId = device.getCategoryId();
        }
    }

    @Test
    void testEcosystemFiltering_Apple() {
        when(deviceRepository.findAll()).thenReturn(mockDevices);

        // Cerem ecosistem Apple
        String criteria = "Buget: 500 EUR. Ecosistem: Apple. Categorii dorite: Toate";
        List<HardwareDevice> result = algorithmService.getSmartSuggestions(criteria);

        // Nu ar trebui sa gasim Echo Dot in lista, pentru ca e Amazon si nu e Matter/Thread
        boolean containsAmazon = result.stream().anyMatch(d -> d.getBrand().equals("Amazon"));
        boolean containsApple = result.stream().anyMatch(d -> d.getBrand().equals("Apple"));

        assertFalse(containsAmazon, "Algoritmul a inclus un device Amazon desi s-a cerut ecosistem Apple exclusiv!");
        assertTrue(containsApple, "Algoritmul ar fi trebuit sa includa hub-ul Apple!");
    }

    @Test
    void testExtractBudgetWithInvalidInput() {
        // Verificam ca metoda de extragere a bugetului nu da crash la input gresit
        when(deviceRepository.findAll()).thenReturn(mockDevices);

        String criteria = "Buget: Salutari. Categorii dorite: Comfort";
        List<HardwareDevice> result = algorithmService.getSmartSuggestions(criteria);

        // Daca bugetul e 0, algoritmul ar trebui sa adauge doar device-urile cu pret 0 (care nu exista in mock)
        // deci lista va fi goala, dar mai important e ca nu a aruncat NumberFormatException
        assertTrue(result.isEmpty());
    }

    // Metoda utilitara pentru a crea obiecte de tip HardwareDevice rapid pentru teste
    private HardwareDevice createDevice(int id, int categoryId, String name, String brand, double price, String protocol, String specs) {
        HardwareDevice device = new HardwareDevice();
        device.setId(id);
        device.setCategoryId(categoryId);
        device.setName(name);
        device.setBrand(brand);
        device.setPrice(price);
        device.setCommunicationProtocol(protocol);
        device.setSpecifications(specs);
        return device;
    }
}
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ⚠️ Greșit & ❌ Incomplet
* **Opinie personală:** Desi a fost util, mai facea greseli, iar primele versiuni aveau coverage cam mic
* **Corecții aplicate:** Am rezolvat multiple erori de comiplare/runtime

***

# Fourth Sprint
### 🔹 [TITLU TASK: Modificari algoritm]
**1. Context & Prompt:**
In noul string de criterii primeam si lista deviceurilor deja existente in layout, deviceuri pe care trebuia sa ma asigur ca nu pot fi alese de algoritm.

>“Stringul cu criterii pe care il primesc acum are in el si un json ce contine deviceurie, am nevoie sa mi faci o metoda care sa extraga idurile deviceurilor din criteria.
(exemplu string criteria)
”

**2. Răspuns AI:**
```JAVA
private List<Long> extractDeviceIdsFromCameraData(String json) {
        List<Long> ids = new ArrayList<>();
        if (json == null || json.isBlank()) {
            return ids;
        }

        try {
            ObjectMapper mapper = new ObjectMapper();
            JsonNode root = mapper.readTree(json);
            JsonNode devicesNode = root.path("devices");

            if (devicesNode.isArray()) {
                for (JsonNode node : devicesNode) {
                    if (node.has("id")) {
                        try {
                            ids.add(Long.parseLong(node.get("id").asText()));
                        } catch (NumberFormatException e) {
                        }
                    }
                }
            }
        } catch (Exception e) {
        }
        return ids;
    }
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok 
* **Opinie personală:** Foarte ok, mi a trimis fix ce imi trebuia.
* **Corecții aplicate:** Niciuna

***

