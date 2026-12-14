# MediCheck India: A Pharmaceutical Intelligence and Medicine Safety Platform

**MediCheck India** is an up-to-date, evidence-driven pharmaceutical technology application that checks commercially sold Indian medicines against the official Gazette notifications of the **Central Drugs Standard Control Organisation (CDSCO)** and the Fixed-Dose Combinations (FDCs) prohibited under **Section 26A**.

---

## 1. How the System Is Built

- **Frontend**: Developed with React 18, TypeScript, Vite, and a design system written in Vanilla CSS.
  - **Light Theme Only**: Uses warm white (`#F8FAF9`), pure white for surfaces (`#FFFFFF`), medical teal (`#168C78`), pale mint (`#E5F5EF`), and deep navy for text (`#17352F`).
  - **Lifelike 4D and 3D Interactive Visuals**: Multi-axis rotation physics on HTML5 Canvas, 3D two-tone capsules with specular highlights and ambient occlusion shading, spinning molecular lattices, and a tilt effect that follows the mouse with parallax.
  - **PWA Support**: The web app can be installed, backed by a manifest and a service worker.
- **Backend**: Runs on Python 3, FastAPI, Uvicorn, and SQLite with **FTS5 full-text indexing**.
- **Regulatory Matching Engine**: Assesses each active ingredient separately, computes exact FDC matches against the CDSCO Gazette orders of August 2024 (S.O. 3285(E) to 3471(E)), and pulls out the relevant Section 26A notifications.
- **Optical Recognition (OCR and Barcode)**: Images are preprocessed through multiple filters for Tesseract OCR, while OpenCV handles detection of QR codes and 1D barcodes.
- **Reporting**: Clinical verification reports are produced as PDFs using ReportLab.
- **Pharmacy Locator**: Relies on the OpenStreetMap Overpass spatial API to list genuine Indian pharmacies, with no fabricated or synthetic data.

---

## 2. How the Datasets Are Integrated

The five original datasets are indexed by the platform into `backend/medicheck.db`, leaving the source files unchanged:

1. `India_Medicine_Master_253973_FULL.csv`: **253,968 commercial pharmaceuticals**, indexed for FTS5 search within milliseconds.
2. `India_Prohibited_FDC_Combinations_CDSCO.csv`: **187 officially prohibited FDCs** notified in the Gazette under Section 26A.
3. `India_Banned_Drugs_Final.csv`: **681 banned drug ingredients and combinations**.
4. `Ban.ipynb`: Workflows for preprocessing and inspecting the data.
5. `medicine_safety_data.pkl`: A bundled reference dataset.

---

## 3. User Journey Through the Application

1. **Landing Page**:
   - Shows lifelike 4D two-tone capsules in mid-air, rotating benzene bonds, and tiny floating particles.
   - The **Get Started** button is the **only interactive control visible**.
   - Navigation bars, sidebars, and the dashboard stay hidden until the user is authenticated.
2. **Authentication Page**:
   - A neat, centred card containing Email, Password, a toggle to show or hide the password, and the Sign In and Create Account options.
   - Includes a button to go back to the landing page.
3. **Dashboard with a Vertical Sidebar on the Left**:
   - A sidebar that stays in place, holding the brand, the main routes, My Medicines, and an **interactive profile widget at the bottom left** with the user’s name, avatar, **Settings**, **Help & About**, and **Logout**.
   - A personalised greeting, a large Scan Medicine hero card, live search of the catalogue, recent scan history, and saved medicines.
4. **Scan Medicine**:
   - Users can upload an image, capture one live with the camera, scan a barcode or QR code, or type the details in manually.
   - A structured confirmation screen lets them check and correct the extracted ingredients before verification begins.
5. **Detailed Result Page**:
   - A clearly visible verdict banner showing one of the following:
     - 🔴 **Prohibited FDC Match** (prohibited under Section 26A)
     - 🔴 **Banned in Matching Records**
     - 🟡 **Restricted** / **Unable to Determine**
     - 🟢 **No Ban Found in Our Data** *(clearly notes that not finding a ban does not guarantee the medicine is safe)*
   - A table breaking down each ingredient with its strength and individual finding.
   - An analysis of the Fixed-Dose Combination against CDSCO records.
   - Official Gazette evidence, including the S.O. number, date, authority, reason, and source URL.
   - Eight working actions: Ask AI, Read Aloud, Save Medicine, Download PDF Report, Share Result, View Official Notification, Scan Another, and Search Manually.

---

## 4. Getting Started

### Requirements
- Python 3.10+
- Node.js v18+ and npm
- Tesseract OCR (optional, needed for local image OCR; default path `C:\Program Files\Tesseract-OCR\tesseract.exe`)

### 1. Set Up the Database
```bash
python backend/indexer.py
```
*This builds `backend/medicheck.db`, with SQLite FTS5 indexes covering all 253,968 medicines and the regulatory records, in about 30 seconds.*

### 2. Run the Automated Core Tests
```bash
python backend/tests/test_core.py
```

### 3. Launch the Backend Server
```bash
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 4. Launch the Frontend Development Server
```bash
cd frontend
npm run dev
```
Then visit **`http://localhost:5173`** in your browser.

*(As an alternative, FastAPI also serves the production build in `frontend/dist` directly at **`http://127.0.0.1:8000`**.)*
