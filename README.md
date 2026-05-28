# DidactAI Matematica - Platformă Adaptivă de Tutorat Inteligent 🚀

DidactAI este o platformă web educațională adaptivă bazată pe Inteligență Artificială și Machine Learning, special concepută pentru a asista elevii din clasa a VII-a și a VIII-a în pregătirea pentru examenele naționale de matematică.

---

## 🔬 1. Arhitectura Soluției Machine Learning (Local Edge AI)

DidactAI se diferențiază prin utilizarea unui motor hibrid de Machine Learning, rulând **complet local în sandbox-ul de client** din browser. Aceasta oferă latență zero, independență absolută în utilizare offline și costuri nule pe cloud.

### A. Serviciul ML 1: Date Structurate (Regresie Logistică și K-Means)
-   **Preprocessing riguros:** Fișierul de intrare prelucrează cele 405 exerciții matematice în timp real. Normalizăm dificultatea (Min-Max Scaling pe scala `[0.33, 1.0]`), calculăm factorul de complexitate a enunțului în funcție de numărul de simboluri și realizăm **One-Hot Encoding** pe 19 categorii curriculare.
-   **Model Supervizat (Regresie Logistică):** Antrenată nativ prin algoritmul Gradient Descent. Modelul învață matematic coeficienții de performanță (weights $W_1$ pentru dificultate, $W_2$ pentru familiaritatea cu tema respectivă și bias-ul $b$) pentru a estima probabilitatea de succes $P(\text{succes})$ a elevului.
-   **Recomandare adaptivă (Zone of Proximal Development - ZPD):** Modelul respinge abordările statice (ex: crește dificultatea după un răspuns corect). Algoritmul caută în permanență acele exerciții unde rata predictibilă de succes a elevului este de $\approx 72\%$, menținând elevul angajat într-o zonă stimulativă, fără frustrări.
-   **Model Nesupervizat (K-Means Clustering):** Un algoritm K-Means realizează clusterizarea automată a exercițiilor în $K=4$ grupuri structurale pe baza dificultății și volumului textual, analizând echilibrul întregii baze de date.

### B. Serviciul ML 2: Date Nestructurate (NLP & Căutare Semantică)
-   **Pipeline Semantic Corpora:** Textele și întrebările elevilor trec printr-un pipeline semantic de tipare: Tokenizare, Normalizare caz, Înlăturare Stop-Words dedicate limbii române și Stemming bazat pe reguli specifice sufixelor structurale matematice din limba română (ex: eliminarea singular-plural sau articulări precum `-ul`, `-lor`).
-   **Vectorizare TF-IDF:** Construim un spațiu vectorial n-dimensional dinamic în funcție de vocabularul unic generat de cele 405 exerciții din programă.
-   **Similitudine Cosinus (Cosine Similarity):** Match-ul dintre întrebarea introdusă de elev și capitolele matematice indicate se execută prin calcularea produsului unghiular al vectorilor. DidactAI returnează automat exercițiile conexe celei mai mari corelații spațiale.

---

## ⚖️ 2. Etică, Siguranță, GDPR și Analiză de Risc

DidactAI este construit sub principiul **Privacy and Safety by Design**, respectând canoanele eticii educaționale contemporane.

### A. Conformitate GDPR și Securitatea Datelor
-   **Zero Tracking personal:** Platforma nu stochează sau profilează date de identificare nominală a minorilor. Autentificarea Firebase Auth rulează pe identificatori anonimizați sau tokeni federati securizați.
-   **Securitate la nivel de Date:** Baza de date Firebase Firestore este protejată prin reguli stricte de securitate (`firestore.rules`), care împiedică utilizatorii să citească sau să modifice progresul altor elevi, respectând principiul privilegiului minim.
-   **Local Storage Sandbox:** Modelele ML locale folosesc exclusiv cookie-uri sigure de sesiune și LocalStorage client-only pentru depozitarea parametrilor de adaptare, lăsând datele intime exclusiv sub controlul fizic al utilizatorului.

### B. Minimizarea Bias-ului curricular (Echitate)
-   **Curriculum Egalitar:** Setul de 405 exerciții este extras exclusiv din metodologiile oficiale ale examenelor naționale din Republica Moldova și România. Toate textele problemelor sunt formulate neutru din punct de vedere etnic, de gen sau socio-economic, prevenind bias-ul de discriminare întâlnit în LLM-urile cu un set generalist de antrenare.

### C. Gestionarea Dependențelor de Cloud și Limitări AI
-   **Aplicație Rezistentă offline:** În timp ce asistența complexă pentru rezolvări de imagini utilizează API-ul Google Gemini (procesat în cloud securizat, fără stocarea imaginii), platforma este concepută cu mod hibrid: dacă conexiunea la internet sau cheia API eșuează, DidactAI recurge nativ la asistentul NLP local și la ghidajele deterministe de rezolvare pas cu pas.
-   **Risc de Halucinație și Prevenire:** Inteligența Artificială generativă poate să determine uneori pași matematici incorecți. DidactAI atenuează acest risc prin încorporarea de șabloane stricte de validare a răspunsului numeric și prin afișarea de mesaje de avertizare cu privire la corectitudinea calculului generat automat (elevul este încurajat să folosească gândirea critică și să verifice procesul).

---

## 💻 3. Ghid de Configurare (Pentru Profesori și Dezvoltatori)

### A. Pregătirea calculatorului (Local)
1.  **Descarcă proiectul**: Salvează toate fișierele într-un folder pe calculatorul tău.
2.  **Fișierul .env**: Creează un fișier nou numit `.env` în folderul principal (lângă `package.json`).
3.  **Cheia API Gemini**:
    *   Mergi pe [Google AI Studio](https://aistudio.google.com/app/apikey).
    *   Creează o cheie API gratuită.
    *   În fișierul `.env`, scrie: `VITE_GEMINI_API_KEY=cheia_ta_aici`

### B. Cum pui site-ul pe Internet (Vercel)
Vercel este platforma ideală pentru rularea DidactAI cu asistență continuă datorită integrării CD/CI direct cu GitHub:
1.  Creează un cont pe [Vercel.com](https://vercel.com/) folosind contul de GitHub.
2.  Apasă pe **Add New -> Project**.
3.  Selectează depozitul GitHub unde ai salvat codul.
4.  **Environment Variables**: Adaugă variabila `VITE_GEMINI_API_KEY` cu valoarea cheii tale obținute de la Google AI Studio.
5.  Apasă **Deploy**. Totul se construiește pe ramura principală automat la fiecare actualizare!

---
Creat cu responsabilitate pentru viitorul educației din România și Republica Moldova.
**Autor: Sergiu Căruceru**
