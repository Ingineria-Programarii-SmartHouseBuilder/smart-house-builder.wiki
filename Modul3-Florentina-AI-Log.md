# Ghid Tehnic: AWS & Terraform (Q&A)

Acest document centralizează întrebările esențiale pentru configurarea infrastructurii AWS și integrarea imaginilor în S3.

---

### 1. Administrare AWS

**Întrebare: Cum văd dacă am permisiuni de administrator în AWS?**

**Răspuns:** Cea mai simplă metodă este prin consola **IAM (Identity and Access Management)**:
1. Navighează la secțiunea **Users**.
2. Selectează utilizatorul tău și verifică tab-ul **Permissions**.
3. Caută politica numită `AdministratorAccess`. Dacă este prezentă, ai drepturi depline pe cont.
4. Alternativ, în terminal poți rula `aws sts get-caller-identity` pentru a vedea ce identitate folosești.

---

### 2. Configurare Terraform
**Întrebare: Cum configurez Terraform?**
**Răspuns:**
1. **Instalare:** Descarcă binarul de pe site-ul oficial și adaugă-l în `PATH`-ul sistemului.
2. **Autentificare:** Rulează `aws configure` în terminal pentru a introduce `Access Key ID` și `Secret Access Key`.
3. **Inițializare:** Într-un folder cu un fișier `.tf`, rulează comanda `terraform init`.
4. **Execuție:** Folosește `terraform plan` pentru a vedea modificările și `terraform apply` pentru a le aplica în cloud.

---

### 3. Infrastructură Minimală
**Întrebare: Scrie-mi un cod Terraform foarte scurt care doar creează un bucket S3 (fără alte setări).**
**Răspuns:**
Creează un fișier `main.tf` cu următorul conținut:

```hcl
provider "aws" {
  region = "eu-central-1" 
}

resource "aws_s3_bucket" "simple_bucket" {
  bucket = "nume-unic-ales-de-tine-2026" 
}
```

### 4. Securitate și Acces
**Întrebare: Cum fac ca o poză din S3 să poată fi văzută în browser printr-un link, fără să fac tot bucket-ul public?**
**Răspuns:**
Se folosește conceptul de Presigned URL (URL Semnat):

Bucket-ul rămâne privat (Block Public Access activat).

Serverul tău generează un link temporar folosind SDK-ul AWS.

Link-ul conține un token de autentificare și o dată de expirare (ex: 15 minute). Doar cine are link-ul poate vedea poza în acel interval de timp.

### 5. Optimizare și Validare
**Întrebare: Dacă imaginea e prea mare, cum pot să o limitez din cod înainte să ajungă în S3?**
**Răspuns:**
Limitarea trebuie făcută în Backend (serverul tău), folosind un middleware precum Multer (pentru Node.js):

Setezi o limită de mărime (ex: 5MB).

Dacă fișierul depășește limita, serverul oprește procesul și trimite o eroare (413 Payload Too Large) către utilizator, înainte ca datele să fie trimise inutil către AWS S3.