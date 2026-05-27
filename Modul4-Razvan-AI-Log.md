# Sprint 1

## Model
JetBrains AI Assistant

## Prompt 
Ajuta-ma sa implementez aceste clase 
(screenshot din diagrama C4 cu clasele de implementat)

## Asteptari
Din moment ce ValidationResult avea deja  o implementare, ma asteptam ca AI assistantul sa inteleaga din context ca este nevoie de celelalte 4 clase. Am vrut sa testez capacitatea Assistantului de a intelege din context (restul proiectului) nevoile la care ma refer prin promptul dat, deoarece a fost prima data cand am folosit JetBrains AI, asa ca am fost cat mai sec in mod intentionat. Ma asteptam sa nu intelaga exact care sunt nevoile mele, doar din diagrama UML, adica sa nu isi  dea seama exact ce ar trebui sa faca metodele si fie sa halucineze, fie sa imi puna intrebari aditionale pentru a stii la ce implementare ma asteptam.

## Raspuns

Sigur — ai deja , ValidationResult, SetupBuild și un mock al engine-ului, deci îți lipsește în principal logica reală a regulilor. IValidationRule

Din diagramă reiese că ai nevoie de:
* IValidationRule
* EcosystemMatchRule
* HubRequirementRule
* CompatibilityEngine

Mai jos îți las o implementare simplă și curată, compatibilă cu ce ai deja.

1. IValidationRule
Dacă fișierul tău e exact ca mai jos, e ok:

```
package gr.A4.SmartHouseBuilder.engine;


import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public interface IValidationRule {
   ValidationResult validate(SetupBuild build);
}

```

2. EcosystemMatchRule

Această regulă verifică dacă toate device-urile au același ecosistem ca cel țintă din SetupBuild.
package gr.A4.SmartHouseBuilder.engine;

```
import gr.A4.SmartHouseBuilder.model.PlacedDevice;
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public class EcosystemMatchRule implements IValidationRule {


   @Override
   public ValidationResult validate(SetupBuild build) {
       if (build == null) {
           return new ValidationResult(false, "ERROR", "SetupBuild este null.");
       }


       if (build.getTargetEcosystem() == null || build.getTargetEcosystem().isBlank()) {
           return new ValidationResult(false, "ERROR", "Ecosistemul țintă lipsește.");
       }


       if (build.getDevices() == null || build.getDevices().isEmpty()) {
           return new ValidationResult(true, "INFO", "Nu există device-uri de verificat.");
       }


       String target = build.getTargetEcosystem().trim();


       for (PlacedDevice placedDevice : build.getDevices()) {
           if (placedDevice == null || placedDevice.getDevice() == null) {
               return new ValidationResult(false, "ERROR", "Există un device invalid în listă.");
           }


           String ecosystem = placedDevice.getDevice().getEcosystem();
           if (ecosystem == null || !target.equalsIgnoreCase(ecosystem.trim())) {
               String deviceName = placedDevice.getDevice().getName() != null
                       ? placedDevice.getDevice().getName()
                       : "necunoscut";


               return new ValidationResult(
                       false,
                       "ERROR",
                       "Device-ul '" + deviceName + "' nu este compatibil cu ecosistemul țintă '" + target + "'."
               );
           }
       }


       return new ValidationResult(true, "INFO", "Toate device-urile sunt compatibile cu ecosistemul țintă.");
   }
}

```

3. HubRequirementRule

Această regulă verifică dacă, atunci când ai device-uri care cer hub / bridge / gateway, există și un hub în setup.
Cum în model nu ai un câmp explicit pentru „hub”, o variantă practică este să consideri că un device de tip SMART_HUB sau cu nume care conține „hub” este hub-ul.

```
package gr.A4.SmartHouseBuilder.engine;


import gr.A4.SmartHouseBuilder.model.PlacedDevice;
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public class HubRequirementRule implements IValidationRule {


   @Override
   public ValidationResult validate(SetupBuild build) {
       if (build == null) {
           return new ValidationResult(false, "ERROR", "SetupBuild este null.");
       }


       if (build.getDevices() == null || build.getDevices().isEmpty()) {
           return new ValidationResult(true, "INFO", "Nu există device-uri de verificat.");
       }


       boolean hasHub = false;
       boolean requiresHub = false;


       for (PlacedDevice placedDevice : build.getDevices()) {
           if (placedDevice == null || placedDevice.getDevice() == null) {
               continue;
           }


           String name = placedDevice.getDevice().getName();
           String deviceType = placedDevice.getDevice().getDeviceType();


           if ((name != null && name.toLowerCase().contains("hub")) ||
               (deviceType != null && deviceType.toLowerCase().contains("hub"))) {
               hasHub = true;
           }


           // Heuristică simplă: anumite device-uri pot avea nevoie de hub
           String protocol = placedDevice.getDevice().getProtocol();
           if (protocol != null) {
               String normalized = protocol.toLowerCase();
               if (normalized.contains("zigbee") || normalized.contains("zwave") || normalized.contains("z-wave")) {
                   requiresHub = true;
               }
           }
       }


       if (requiresHub && !hasHub) {
           return new ValidationResult(false, "ERROR", "Există device-uri care necesită hub, dar nu a fost găsit niciun hub în setup.");
       }


       return new ValidationResult(true, "INFO", "Cerința de hub este îndeplinită.");
   }
}
```

4) CompatibilityEngine

Aici engine-ul rulează toate regulile și returnează lista de rezultate.
package gr.A4.SmartHouseBuilder.engine;

```
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;
import org.springframework.stereotype.Component;


import java.util.ArrayList;
import java.util.List;


@Component
public class CompatibilityEngine {


   private final List<IValidationRule> rules = List.of(
           new EcosystemMatchRule(),
           new HubRequirementRule()
   );


   public List<ValidationResult> runAllChecks(SetupBuild build) {
       List<ValidationResult> results = new ArrayList<>();


       for (IValidationRule rule : rules) {
           results.add(rule.validate(build));
       }


       return results;
   }
}
```

# Sprint 2

## Model
Claude Code (in IntelliJ)

## Prompt
In partea de frontend, unde si cum pot integra serviciile din bakcend?

## Asteptari
Am vrut sa aflu cum pot integra serviciile realizate in backend in partea de frontend (nu stiam cum sa apelez API endpoint-urile potrivite in ReactRouter)

## Raspuns

Pentru a integra serviciile din backend în frontend, ai mai multe opțiuni:

1. **Axios sau Fetch API** (Recomandat)
Creează un folder pentru servicii în frontend:
``` 
src/
  services/
    api.js           # configurare axios
    layoutService.js # apeluri pentru layout
    deviceService.js # apeluri pentru device
```

Exemplu cu Axios:
``` javascript
// src/services/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

export default api;

// src/services/layoutService.js
import api from './api';

export const layoutService = {
  getAllLayouts: () => api.get('/layouts'),
  getLayoutById: (id) => api.get(`/layouts/${id}`),
  saveLayout: (layout) => api.post('/layouts', layout),
  updateLayout: (id, layout) => api.put(`/layouts/${id}`, layout),
  deleteLayout: (id) => api.delete(`/layouts/${id}`)
};
```

2. Folosire în componente:
``` javascript
import { layoutService } from './services/layoutService';
import { useState, useEffect } from 'react';

function LayoutComponent() {
  const [layouts, setLayouts] = useState([]);

  useEffect(() => {
    layoutService.getAllLayouts()
      .then(response => setLayouts(response.data))
      .catch(error => console.error(error));
  }, []);

  return (/* JSX */);
}
```

Vrei să văd structura exactă a frontend-ului tău ca să-ți arăt unde anume să integrezi serviciile?


## Prompt (continuare de la cel anterior)
Da, te rog.

## Asteptari
Sa implementeze complet integrare partii de Backend cu cea de Frontend

## Raspuns

Perfect! Văd structura frontend-ului. Iată cum să integrezi serviciile din backend:
Structura recomandată:
``` 
echipa2/src/
  ├── services/
  │   ├── api.ts              # configurare axios
  │   ├── layoutService.ts    # endpoints pentru layout
  │   └── deviceService.ts    # endpoints pentru device (dacă există)
  ├── types/
  │   └── index.ts            # TypeScript types
  └── (restul structurii tale)
```

Implementare:

1. Instalează axios:
``` bash
npm install axios
```

2. Creează fișierele de servicii:
echipa2/src/services/api.ts:
``` typescript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

export default api;
```

echipa2/src/services/layoutService.ts:
``` typescript
import api from './api';

export interface Layout {
  id?: number;
  name: string;
  gridData: string; // JSON stringified
  devices: any[];
  walls: any[];
}

export const layoutService = {
  getAllLayouts: () => api.get<Layout[]>('/layouts'),
  
  getLayoutById: (id: number) => api.get<Layout>(`/layouts/${id}`),
  
  saveLayout: (layout: Omit<Layout, 'id'>) => api.post<Layout>('/layouts', layout),
  
  updateLayout: (id: number, layout: Layout) => api.put<Layout>(`/layouts/${id}`, layout),
  
  deleteLayout: (id: number) => api.delete(`/layouts/${id}`)
};
```

3. În App.tsx, integrezi astfel:
``` typescript
import { layoutService, Layout } from './services/layoutService';

// În componenta App, adaugă state pentru layouts:
const [layouts, setLayouts] = useState<Layout[]>([]);
const [currentLayoutId, setCurrentLayoutId] = useState<number | null>(null);

// Funcție pentru salvare:
const handleSave = async () => {
  try {
    const layoutData = {
      name: 'My Layout',
      gridData: JSON.stringify({ lines, placedIcons }),
      devices: placedIcons,
      walls: lines
    };
    
    const response = await layoutService.saveLayout(layoutData);
    console.log('Layout saved:', response.data);
    alert('Layout saved successfully!');
  } catch (error) {
    console.error('Error saving layout:', error);
    alert('Failed to save layout');
  }
};

// Conectează butonul Save:
<button 
  onClick={handleSave}
  className={`...`}
>
  <span className="opacity-60"></span> Save
</button>
```

Vrei să implementez aceste fișiere complet pentru tine?

## Prompt
Da te rog

## Asteptari
Sa implementeze complet integrarea partii de Backend cu cea de Frontend

## Raspuns

Perfect! Am integrat serviciile din backend în frontend. Iată ce am implementat:
Structura creată:
``` 
echipa2/src/
  ├── services/
  │   ├── api.ts              ✅ Configurare axios cu baseURL
  │   └── layoutService.ts    ✅ Toate endpoint-urile pentru layouts
  └── types/
      └── index.ts            ✅ TypeScript types pentru Layout, Device, Line
```

Funcționalități adăugate în App.tsx:
* handleSaveLayout() - Salvează layout-ul curent sau îl actualizează dacă există deja
* handleLoadLayout(layoutId) - Încarcă un layout salvat din backend
* handleDeleteLayout(layoutId) - Șterge un layout
* loadAllLayouts() - Încarcă toate layouts-urile salvate

Cum să folosești:
Salvare layout:
Click pe butonul "Save" (devine "Update" după prima salvare)
Layout-ul se trimite la http://localhost:8080/api/layouts
Încărcare layout:
Poți apela handleLoadLayout(layoutId) dintr-o listă de layouts salvate
⚠️ Important:
Asigură-te că backend-ul rulează pe http://localhost:8080 înainte să salvezi!
Dacă vrei să adaug și o interfață pentru a vedea și încărca layouts-urile salvate (o listă cu butoane Load/Delete), spune-mi!

# Sprint 3
Nu am folosit AI pe parcursul acestui sprint

# Sprint 4

## Model
Claude (prin intermediul AI Assistant din IntelliJ)

## Prompt
Vreau sa imi creezi clasa PhysiscalDiscrepancyEngine, care verifica urmatoarele discrepante fizice: sa fie in camera deviceurile, sa nu fie pe usi/geamuri doar daca sunt efectiv window sau door locks, sa vezi daca lumenii acopera camera(aici alegi tu matematica pe care o faci), sa schimbi rangeu hubul in ceva mai mare, distanta dintre 2 pcte e 0.5 metrii si sa verifici sa nu se suprapuna chestii care nu au sens, dar de exemplu un bec se poate suprapune cu un pat, etc

Am adaugat deja implementarea care foloseste PhysicalDiscrepancyEngine in LayoutService. Ar trebui sa returneze acelasi lucru ca si CompatiilityEngine, adica o lista de ValidationResults care spun daca exista erori explicite.

## Asteptari
Generarea clasei PhysicalDiscrepancyEngine dupa specificatiile date

## Raspuns
Îți voi crea clasa . Mai întâi las-mă să văd fișierele existente pentru a înțelege structura și cum este deja folosită clasa. `PhysicalDiscrepancyEngine`
Văd că lipsește o paranteză în LayoutService.java la linia 33. Las-mă să caut mai multe detalii despre structura proiectului pentru a înțelege modelele folosite.
Acum am toate informațiile necesare. Voi crea clasa PhysicalDiscrepancyEngine și voi corecta eroarea de sintaxă din LayoutService.java.
Am creat clasa PhysicalDiscrepancyEngine cu toate verificările solicitate:
Dispozitive în cameră - verifică că toate dispozitivele sunt în interiorul camerelor (folosind bounding box)
Lock-uri pe uși/geamuri - doar door/window locks pot fi pe uși/ferestre (toleranță 30cm)
Acoperire lumină - verifică dacă becurile acoperă camera (1 bec = ~50mp cu rază de 4m)
Rază hub - setată la 15 metri, verifică dacă toate dispozitivele sunt în rază
Suprapuneri - distanța minimă 0.5m, dar permite suprapuneri logice (ex: bec peste pat, dar nu 2 becuri în același loc)
Am corectat și eroarea de sintaxă din LayoutService.java:33 (lipsea paranteza).

## Model
Claude (din AI Assistant IntelliJ)

## Prompt
Te rog sa scrii cod de test care acopera PhysicalDiscrepancyEngine si orice ai adaugat in LayoutService, daca este cazul

## Asteptari
Sa fie generat codul de test mentionat

## Raspuns
Am creat testele complete pentru și am actualizat testele pentru : `PhysicalDiscrepancyEngine``LayoutService`
## PhysicalDiscrepancyEngineTest
Creat `Backend/src/test/java/gr/A4/SmartHouseBuilder/engine/PhysicalDiscrepancyEngineTest.java` cu 19 teste care acoperă:
1. **Null safety**: build null, rooms null, devices null
2. **Dispozitive în cameră**: dispozitive în afara/înăuntrul camerei
3. **Lock-uri pe uși/ferestre**: verifică că doar lock-urile pot fi pe uși/ferestre
4. **Acoperire lumină**: verifică suficiența becurilor pentru suprafața camerei
5. **Rază hub**: dispozitive în/peste raza hub-ului (15m)
6. **Suprapuneri**: dispozitive prea aproape (<0.5m), cu excepții logice (bec peste masă)

LayoutServiceTest
Am adăugat un test nou:
- verifică că rezultatele de la ambele engine-uri (CompatibilityEngine și PhysicalDiscrepancyEngine) sunt combinate `validateLayout_combinesCompatibilityAndPhysicalErrors`

Build-ul a trecut cu succes, testele compilează corect.

## Model
ChatGPT Codex

## Prompt
In Backend, am observat ca ModelMapper nu exporta camerele si astfel rooms ajunge sa fie null mereu. Crezi ca ai putea rezolva asta?

## Asteptari
Sa imi fie reparata problema mentionata

## Raspuns
Am rezolvat mapping-ul pentru camere în backend.
În ModelMapper.java (line 22), toEngineModel copiază acum și id, scale, plus rooms. Am adăugat conversii explicite pentru:
walls -> Segment2D
doors -> segment punctiform
windows -> segment orizontal pe baza x, y, width
plugs -> Point2D
Am adăugat și test în ModelMapperTest.java (line 108) ca să verifice că rooms nu mai ajunge null și că toate sub-câmpurile sunt mapate.
Nu am putut rula testele local: mvnw.cmd pică înainte să pornească Maven cu Cannot index into a null array, iar mvn nu este disponibil în PATH. Modificarea e totuși izolată și acoperită cu testul nou.

## Model
ChatGPT Codex

## Prompt
De ce imi apar erorile in frontend cu o operatie in urma? De exemplu, daca pun un televizor samsung inafara unei camere. Nu imi spune nimic dialogul de erori, dar daca il sterg, de abia atunci imi apare eroarea cum ca acesta ar fi pozitionat in exteriorul oricarei camere

## Asteptari
Sa aflu si eventual sa imi fie rezolvata problema mentionata

## Raspuns
Da, era un bug de „o stare în urmă”.
În LayoutCanvas.tsx (line 81), exportData era ținut în state și era recalculat într-un useEffect. Dar validarea era apelată imediat după setPlacedIcons / setLines, înainte ca React să apuce să refacă exportData. De asta backend-ul primea mereu layout-ul precedent: pui TV-ul afară -> trimite versiunea fără TV afară; îl ștergi -> trimite versiunea anterioară cu TV-ul afară.
Am schimbat asta astfel:
exportData este derivat direct cu useMemo, nu actualizat întârziat prin setExportData.
validarea pornește automat după ce exportData curent s-a recalculat.
răspunsurile vechi de la backend sunt ignorate dacă între timp a pornit o validare mai nouă.
Am verificat frontend-ul cu npm run build, iar build-ul trece. Au rămas doar două avertismente CSS existente, din Bootstrap/font import, fără legătură cu modificarea.

## Model
ChatGPT Codex

## Prompt
In physicaldiscrepancyengine, distanta dintre 2 pcte este 0.5m di cred ca nu este calculata asa. De asemenea, fa  verificarea la lightcoverage sa verifice daca in numele dispozitivelor exista "bec" sau "light" sau"bulb" (ignore case)

## Asteptari
Sa faca modificarile mentionate

## Raspuns
Am făcut modificările:
În PhysicalDiscrepancyEngine.java (line 263), distanțele pentru hub și overlap se calculează acum în metri, ținând cont de scale (cm, mm, grid, etc.).
În LayoutCanvas.tsx (line 37), exportul trimite acum un punct de grid ca 50cm, adică 0.5m.
lightCoverage verifică acum și numele dispozitivului pentru bec, light, bulb, case-insensitive, în PhysicalDiscrepancyEngine.java (line 285).
Am adăugat teste pentru cazul Bec dormitor și pentru distanțe de 50cm / sub 50cm în PhysicalDiscrepancyEngineTest.java (line 212).
Verificare: CanvasUtils.test.ts trece cu 36/36. Testele backend nu au putut porni deoarece wrapper-ul Maven din repo cade cu Cannot start maven from wrapper, iar mvn nu este instalat global. Suite-ul LayoutCanvas.test.tsx are un test existent care pică și rulat singur pe mesajul Eroare la salvare; restul din rularea relevantă au trecut.

## Model
 ChatGPT Codex

## Prompt
Imi poti genera cod de test pentru layoutcanvas.tsx, physicaldiscrepancyengine si modelmapper?

## Asteptari
Sa imi genereze codul de test mentionat

## Raspuns
Am adăugat testele cerute în:
LayoutCanvas.test.tsx: încărcare setup existent din canvasState, salvare cu PUT, creare + publicare setup nou.
PhysicalDiscrepancyEngineTest.java: verificare scală grid pentru raza hub-ului și ușă cu segment de lungime zero.
ModelMapperTest.java: camere null, elemente nested null, ferestre fără width sau fără x.
Verificare: npm test -- LayoutCanvas.test.tsx trece, 16/16 teste.
Nu am putut rula testele backend local pentru că Maven wrapper-ul eșuează cu Cannot start maven from wrapper, iar mvn nu este instalat în PATH. Codul de test backend este însă adăugat și aliniat cu stilul existent.

