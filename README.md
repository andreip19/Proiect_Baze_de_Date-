# 📚 Sistem de Management Bibliotecă - Proiect Baze de Date 2

Acest repository conține proiectul pentru disciplina **Baze de Date 2**. Aplicația este un sistem complet de gestiune a unei biblioteci (autori, cărți, utilizatori), având o interfață grafică interactivă și o bază de date relațională în cloud.

**Autor:** Petrea Andrei (Grupa 22C32B)  
🔗 **Link Live App (Retool):** [Biblioteca Administrare](https://ctiugal.retool.com/apps/a39dd53c-aea2-11f0-8499-93e367c48777/Biblioteca_administrare/page1) *(Necesită cont cu permisiuni)*

---

## 🛠️ Tehnologii Utilizate
* **SGBD:** PostgreSQL găzduit în **Supabase**.
* **Frontend / UI:** **Retool** (pentru dashboard-uri, tabele, formulare și grafice).
* **Automatizări:** Retool Workflows (pentru trimiterea recurentă a rapoartelor pe email).

---

## 📂 Conținutul Repository-ului

* **`Biblioteca_administrare.json`**: Acesta este fișierul exportat al aplicației frontend. Poate fi importat în orice cont de Retool pentru a recrea instantaneu interfața grafică, butoanele, tabelele și query-urile SQL scrise de mine.
* **`images/`**: Folder ce conține capturi de ecran care demonstrează funcționalitățile aplicației, arhitectura bazei de date și workflow-urile automate.

---

## 🗄️ Structura Bazei de Date (Supabase)
Baza de date este relațională și optimizată, conținând tabelele `autori`, `carti` și `utilizatori`. Tabelele sunt legate prin chei primare și străine pentru a asigura integritatea datelor.

![Schema Bazei de Date](images/supabase-schema-pyuvstyxvxfiqiiurvhi.png)

---

## 🖥️ Prezentarea Interfeței Grafice

Aplicația este protejată de un sistem de autentificare bazat pe roluri (Admin, Editor, Cititor). 

### 1. Pagina de Autentificare
Accesul se face pe baza credențialelor din tabelul `utilizatori`.

![Autentificare](images/autentificare.png)

### 2. Dashboard-ul Principal (Gestiune Date)
Aici, administratorii și editorii pot efectua operații de tip CRUD (Create, Read, Update, Delete) folosind query-uri SQL parametrizate din spate. Interfața permite adăugarea, modificarea și ștergerea autorilor și a cărților.

![Dashboard Principal](images/pagina2.PNG)

### 3. Modulul de Rapoarte și Statistici
O pagină dedicată generării de rapoarte vizuale. Include grafice interactive (Chart-uri) care afișează numărul de exemplare pe autor și evoluția titlurilor publicate pe ani. Datele pot fi exportate direct în formatele CSV și XLSX.

![Rapoarte și Grafice](images/pagina2.PNG)

### 4. Modulul de Căutare și Detalii
Această secțiune permite utilizatorilor să caute rapid volume folosind titlul, autorul sau codul ISBN. Rezultatele pot fi filtrate cu ușurință în funcție de genul literar și disponibilitatea fizică în bibliotecă. Cărțile sunt afișate sub formă de carduri interactive, cu butoane rapide pentru vizualizarea detaliilor și copierea instantă a titlului sau a codului ISBN.

![Cautare](images/cautare.png)

---

## ⚙️ Automatizări (Retool Workflows)

Pentru a simplifica administrarea, am creat un workflow automat (Cron Job) care rulează în fundal.

![Workflow Logic](images/workflow.PNG)

Acest flux extrage datele actualizate din baza de date PostgreSQL, le formatează sub formă de tabel HTML și trimite automat un **Raport Zilnic** către adresa de email a administratorului.

![Exemplu Email Primit](images/Raport-email.PNG)

---

## 🚀 Cum să imporți acest proiect în Retool
1. Creează un cont gratuit pe [Retool](https://retool.com/).
2. Din panoul principal (Apps), apasă pe butonul **Create -> Import app**.
3. Încarcă fișierul `Biblioteca_administrare.json` din acest repository.
4. Conectează o resursă PostgreSQL (ex: Supabase) pentru a lega interfața de baza ta de date.
