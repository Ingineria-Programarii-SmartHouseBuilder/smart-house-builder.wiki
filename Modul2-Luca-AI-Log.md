# Documentație Interacțiune AI - Covalciuc Luca Mihnea

**Modul:** 2

**Rol:** UX + Frontend

---

## Log Interacțiuni

🔹 **[8 MAI 2026] - Bugfix: Eroare Undo/Redo la ștergerea elementelor**

**1. Context & Prompt:**

> "Functionalitatea de undo/redo este gresita undeva am omis probabil sa salvez in undoStack atunci cand sterg un element din lines sau placedFurniture"

**2. Răspuns AI:** 

```javascript
const handleDelete = (id: string) => {
  // 1. SALVĂM STAREA (Snapshot) - Fără asta, Undo nu știe ce a fost înainte
  saveHistory(); 
  
  // 2. ȘTERGEM EFECTIV
  setLines(prev => prev.filter(line => line.id !== id));
  setPlacedFurniture(prev => prev.filter(f => f.id !== id));
};
```
**3. Evaluare & Recenzie:**

- **Acuratețe:** [ ✅ Ok ]
- **Opinie personală:** A fost super ok a rezolvat bugul si a stiut exact unde sa ma ghideze.
- **Corecții aplicate:** A trebuit sa salvez starea si inainte de a da delete.




🔹 **[8 MAI 2026] - Bugfix: se stergeau elemente random de pe grid cand se apasa pe X**

**1. Context & Prompt:**

> "Cand incerc sa sterg un element  din setLines sau din setPlacedFurniture se sterg elemente aiurea unde e posibil sa gresesc?"

**2. Răspuns AI:**
> "Eroarea  vine din setPlacedFurniture(prev => prev.filter(item => item.id !== f.id)) folosit  în interiorul map-ului de Lines. Rezultatul? Apăsai pe X la un perete și se ștergea o piesă de mobilă (sau nimic)." 

```javascript

// În GridCanvas, la map-ul de LINES:
setLines(prev => prev.filter(l => l.id !== line.id)); // Corect
  
// În GridCanvas, la map-ul de FURNITURE:
setPlacedFurniture(prev => prev.filter(f => f.id !== furniture.id)); // Corect

```
**3. Evaluare & Recenzie:**

- **Acuratețe:** [ ✅ Ok ]
- **Opinie personală:** Initial mi-a furnizat un cod care nu avea treaba cu problema dar in final a fost ok.
- **Corecții aplicate:** A trebuit sa modific setLines si in in lines si in furniture la mapari.



🔹 **[8 MAI 2026] - Bugfix: zoom in / zoom out iar buttonul x se randa gresit pe grid**

**1. Context & Prompt:**

> "daca dau zoom in zoom out in canvas butonul de stergere isi schimba pozitia si nu se randeaza cum trebuie ce trebuie sa verific incat sa functioneze corect"

**2. Răspuns AI:**


```javascript

 {/* Containerul care se scalează (Zoom) */}
 <div style={{ transform: `scale(${canvasZoom})` }}>
     <GridCanvas />
     {/* Overlay-urile TREBUIE să fie aici, în interiorul scalării */}
     {lines.map(line => (
       <div key={line.id} style={{ position: 'absolute', left: line.x, top: line.y }}>
          <button>✕</button>
       </div>
     ))}
 </div>

```
**3. Evaluare & Recenzie:**

- **Acuratețe:** [ ✅ Ok ]
- **Opinie personală:** Totul a fost ok a furnizat solutia buna.
- **Corecții aplicate:** Am modificat ca toate overlay-urile sa fie in intoriorul div-ului ce tine de scalare .