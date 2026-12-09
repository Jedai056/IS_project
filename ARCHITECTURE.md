# สถาปัตยกรรมระบบ (System Architecture)

เอกสารนี้อธิบายโครงสร้างสถาปัตยกรรม การไหลของข้อมูล (Data Flow) การจัดการสถานะ (State Management) และแนวทางการแยกโมดูลสำหรับการพัฒนาต่อยอดของโปรเจกต์ **เว็บไซต์เพื่อการเรียนรู้ รายวิชาคณิตศาสตร์เพิ่มเติม ม.5 เทอม 2 (สสวท.)**

---

## 1. ภาพรวมสถาปัตยกรรม (Architecture Overview)

ในเวอร์ชันตั้งต้น ([index.html](file:///e:/IS/index.html)) ระบบถูกออกแบบในรูปแบบ **Client-Side Single-Page Application (SPA)** ที่ทำงานบนเบราว์เซอร์ทั้งหมดโดยไม่ต้องพึ่งพา Backend Server (Static Web Application) ทำให้เปิดใช้งานได้ทันทีและนำไปโฮสต์บน GitHub Pages หรือ Netlify ได้โดยตรง

ระบบแบ่งการทำงานเชิงตรรกะออกเป็น **4 ชั้น (Layers)** ดังนี้:

```mermaid
flowchart TD
    subgraph ViewLayer["1. Presentation & View Layer (HTML + Tailwind CSS)"]
        Shell["App Shell (Sticky Navbar + Mobile Menu + Footer)"]
        Views["7 SPA Views (.view-section)"]
    end

    subgraph ControllerLayer["2. Application Logic & Controller Layer (Vanilla JS)"]
        Router["View Router (navigateTo / toggleMobileMenu)"]
        LearnCtrl["Learn & Checkpoint Engine (switchChapter / checkCheckpointAnswer)"]
        ExCtrl["Exercise Filter & Solution Toggle (filterExercises / toggleSolution)"]
        QuizCtrl["Final Quiz Engine (selectAnswer / submitQuiz / resetQuiz)"]
        MediaCtrl["Media List Renderer (renderMediaList)"]
    end

    subgraph RenderEngine["3. Math & UI Rendering Engine"]
        KaTeX["KaTeX Auto-Render (renderMathInPage)"]
        ProgressSync["Progress UI Synchronizer (updateProgressUI)"]
    end

    subgraph DataStateLayer["4. Data & Persistence Layer"]
        Datasets["Static Datasets (learningModulesData, exercisesData, quizData, project14Data)"]
        SessionState["In-Memory State (currentChapter, userAnswers, quizSubmitted)"]
        LocalStore["Browser localStorage ('math_m5_checkpoints_v2')"]
    end

    Shell --> Router
    Views <--> ControllerLayer
    Router --> Views
    Router --> KaTeX

    LearnCtrl <--> Datasets
    LearnCtrl <--> LocalStore
    LearnCtrl --> ProgressSync
    LearnCtrl --> KaTeX

    ExCtrl <--> Datasets
    ExCtrl --> KaTeX

    QuizCtrl <--> Datasets
    QuizCtrl <--> SessionState
    QuizCtrl --> KaTeX

    MediaCtrl <--> Datasets
```

---

## 2. เทคโนโลยีและไลบรารีที่ใช้ (Tech Stack & Dependencies)

| ส่วนประกอบ | เทคโนโลยี / ไลบรารี | แหล่งที่มา | หน้าที่ในระบบ |
| :--- | :--- | :--- | :--- |
| **โครงสร้างหลัก** | HTML5 (`lang="th"`) | Local ([index.html](file:///e:/IS/index.html)) | โครงสร้าง Semantic HTML และ Container ของทั้ง 7 หน้าย่อย |
| **ระบบตกแต่ง UI** | Tailwind CSS (Play CDN) | `cdn.tailwindcss.com` | จัดวาง Layout แบบ Responsive, สี, การ์ด และเอฟเฟกต์ Hover |
| **ฟอนต์ภาษาไทย** | Google Fonts (`Kanit`, `Sarabun`) | `fonts.googleapis.com` | `Kanit` สำหรับหัวข้อ/ปุ่ม (`font-heading`) และ `Sarabun` สำหรับเนื้อหาอ่านยาว (`font-sans`) |
| **สมการคณิตศาสตร์** | KaTeX `v0.16.11` + `auto-render` | `cdn.jsdelivr.net` | แปลงโค้ด LaTeX (`$...$` และ `$$...$$`) เป็นสมการคณิตศาสตร์บนหน้าเว็บ |
| **ระบบตรรกะ** | Vanilla JavaScript (ES6+) | `<script>` ในไฟล์หลัก | ควบคุมการเปลี่ยนหน้า การตรวจคำตอบ การกรองโจทย์ และการสร้าง DOM แบบไดนามิก |
| **บันทึกความคืบหน้า** | Web Storage API (`localStorage`) | Browser Built-in | เก็บสถานะการผ่าน Checkpoint Quiz ทั้ง 15 หัวข้อข้ามเซสชันโดยไม่ต้องล็อกอิน |
| **ภาพประกอบ** | Inline SVG + CSS Keyframes | Local CSS / SVG | กราฟพาราโบลา สามเหลี่ยมมุมฉาก และแอนิเมชันลอยตัว (`animate-float`) ในหน้าแรก |

---

## 3. โครงสร้างหน้าจอและการนำทาง (View Layer & SPA Routing)

### 3.1 กลไกการสลับหน้า (Client-Side View Switching)
ระบบไม่ใช้การโหลดไฟล์ HTML ใหม่ แต่ใช้คลาส `.view-section` ซ่อนทุกหน้าไว้ (`display: none`) และแสดงเฉพาะหน้าที่เปิดอยู่ด้วยคลาส `.view-section.active` (`display: block` พร้อมแอนิเมชัน `fadeIn`)

เมื่อผู้ใช้กดเมนู ฟังก์ชัน `navigateTo(viewId)` จะทำงานตามลำดับ:
1. ลบคลาส `active` ออกจาก `.view-section` ทั้งหมด แล้วเติม `active` ให้ `#view-${viewId}`
2. อัปเดตสีปุ่มเมนูที่กำลังเลือกทั้งบน Desktop (`.nav-link`) และ Mobile (`.mobile-nav-link`)
3. ปิดเมนู Hamburger บนมือถืออัตโนมัติ (หากเปิดค้างอยู่)
4. เลื่อนหน้าจอกลับขึ้นด้านบนสุดแบบนุ่มนวล (`window.scrollTo`) และสั่ง `renderMathInPage()` หลังหน่วงเวลา `50ms` เพื่อให้สมการในหน้าที่เพิ่งแสดงผลถูกเรนเดอร์อย่างสมบูรณ์

### 3.2 รายละเอียดทั้ง 7 หน้าจอ (Views)

| View ID | ชื่อหน้า | รูปแบบการแสดงผล | องค์ประกอบและหน้าที่หลัก |
| :--- | :--- | :--- | :--- |
| `view-home` | **หน้าแรก (Learning Hub)** | Static HTML + Dynamic Progress | Hero Banner, ภาพ SVG คณิตศาสตร์, แถบความคืบหน้ารวม (`#home-progress-bar`) และการ์ดเมนูหลัก 6 หมวด (3×2 Grid) |
| `view-content` | **เนื้อหา & ทดสอบระหว่างเรียน** | Dynamic JS (`renderLearningChapter`) | แถบความคืบหน้า + ปุ่มรีเซ็ต, แท็บเลือก 3 บทเรียนพร้อมป้าย `0/5`, ปุ่มลัดข้ามหัวข้อ (Quick-Jump Pills) และการ์ดเรียนคู่ขนาน 2 คอลัมน์ (ซ้าย: เนื้อหา/สูตร/ตัวอย่าง, ขวา: Checkpoint Quiz) |
| `view-exercises` | **แบบฝึกหัด (15 ข้อ)** | Dynamic JS (`filterExercises`) | ปุ่มกรองโจทย์ตามบท (`ทั้งหมด`, `บทที่ 1`, `บทที่ 2`, `บทที่ 3`), ป้ายระดับความยาก (`พื้นฐาน`, `ปานกลาง`, `ท้าทาย`) และกล่องเปิด-ปิดวิธีทำทีละขั้นตอน (`toggleSolution`) |
| `view-quiz` | **แบบทดสอบรวม (15 ข้อ)** | Dynamic JS (`renderQuiz`) | ข้อสอบปรนัย 4 ตัวเลือกคละทั้ง 3 บท, ตัวนับจำนวนข้อที่ตอบแล้ว, ระบบป้องกันการส่งข้อสอบไม่ครบ, แบนเนอร์สรุปคะแนนพร้อมข้อความประเมินผล และเฉลยรายข้อหลังส่ง |
| `view-media` | **สื่อการสอน & แหล่งอ้างอิง** | Hybrid (Static Links + Dynamic List) | การ์ดแนะนำ 6 เว็บไซต์อ้างอิงภายนอก และรายการคลิปวิดีโอ สสวท. Project 14 ครบ 32 ตอน แบ่งเป็น 3 คอลัมน์ตามบทเรียน |
| `view-tips` | **เทคนิค & เคล็ดลับ (Cheat Sheet)** | Static HTML + KaTeX | กล่องสรุปสูตรสำคัญ 3 บท (Cheat Sheet) และการ์ดเทคนิคทำโจทย์ไว 4 หัวข้อ |
| `view-about` | **เกี่ยวกับเรา** | Static HTML | วัตถุประสงค์ของโครงงาน ข้อมูลผู้จัดทำ/สถานศึกษา และข้อมูลอ้างอิงหลักสูตร สสวท. (ฉบับปรับปรุง พ.ศ. 2560) |

> **ข้อสังเกตด้านเมนูนำทางในไฟล์ตั้งต้น:** แถบเมนูด้านบนสำหรับหน้าจอ Desktop (`.nav-link`) แสดงเมนูหลัก 6 รายการ (ไม่ได้แสดงปุ่ม `tips` บนแถบด้านบนเพื่อประหยัดพื้นที่) โดยผู้ใช้บน Desktop สามารถเข้าหน้า **เทคนิค & เคล็ดลับ (`view-tips`)** ได้จากการ์ดใบที่ 5 ในหน้าแรก ในขณะที่เมนูบนมือถือ (`#mobile-menu`) มีครบทั้ง 7 รายการ

---

## 4. โครงสร้างข้อมูล (Data Layer & Schemas)

ข้อมูลเนื้อหาทั้งหมดถูกแยกเก็บในตัวแปรคงที่ (Constants) 4 ชุดภายใน `<script>` ทำให้ง่ายต่อการแก้ไขหรือแยกออกเป็นไฟล์ JSON / JS Module ในอนาคต:

### 4.1 `learningModulesData` (เนื้อหา 3 บท × 5 หัวข้อย่อย = 15 หัวข้อ)
เก็บในรูปแบบ `Object` ที่มี Key เป็นหมายเลขบท (`1`, `2`, `3`) และ Value เป็น `Array` ของหัวข้อย่อยบทละ 5 หัวข้อ:
```javascript
{
  id: '1-1',                 // รหัสอ้างอิงหัวข้อ (ใช้ผูกกับ DOM ID และ localStorage)
  shortLabel: '1.1 นิยาม & iⁿ', // ป้ายชื่อสั้นบนปุ่ม Quick-Jump
  title: '...',              // ชื่อหัวข้อเต็ม (รองรับ LaTeX)
  summary: '...',            // เนื้อหาสรุป (รองรับ HTML + LaTeX)
  formula: '$$...$$',        // สมการหลักในกล่องเน้นสูตร (Display Math)
  tableHtml: '...',          // ตารางช่วยจำ HTML (หรือ '' หากไม่มี)
  example: '...',            // ตัวอย่างโจทย์พร้อมวิธีทำ
  caution: '...',            // ข้อควรระวัง / เทคนิคจำง่าย
  refs: [                    // ลิงก์อ้างอิงภายนอกประจำหัวข้อ
    { name: 'สสวท. Project 14', url: 'https://...' }
  ],
  quiz: {                    // แบบทดสอบเช็กพอยต์ประจำหัวข้อ (ปรนัย 4 ตัวเลือก)
    question: '...',
    options: ['...', '...', '...', '...'],
    correct: 2,              // Index คำตอบที่ถูก (0 = ก., 1 = ข., 2 = ค., 3 = ง.)
    explanation: '...'       // เฉลยละเอียดเมื่อกดตรวจคำตอบ
  }
}
```

### 4.2 `exercisesData` (แบบฝึกหัดพร้อมวิธีทำ 15 ข้อ)
`Array` จำนวน 15 ข้อ (บทละ 5 ข้อ ไล่ระดับความยาก):
```javascript
{
  id: 1,
  chapter: 1,                // หมายเลขบท (1, 2, 3) ใช้สำหรับตัวกรอง
  badge: 'บทที่ 1 จำนวนเชิงซ้อน',
  level: 'พื้นฐาน',           // 'พื้นฐาน' (สีเขียว) | 'ปานกลาง' (สีเหลือง) | 'ท้าทาย' (สีแดง)
  question: '...',
  steps: ['ขั้นที่ 1...', 'ขั้นที่ 2...'], // แสดงเป็นลำดับ <ol> เมื่อกดดูวิธีทำ
  answer: '...'              // คำตอบสุดท้าย
}
```

### 4.3 `quizData` (แบบทดสอบรวม 15 ข้อ)
`Array` จำนวน 15 ข้อ (ข้อ 1–5 บทที่ 1, ข้อ 6–10 บทที่ 2, ข้อ 11–15 บทที่ 3):
```javascript
{
  q: '...',                  // โจทย์คำถาม
  options: ['...', '...', '...', '...'],
  correct: 3,                // Index คำตอบที่ถูก (0–3)
  explanation: '...'         // คำอธิบายเฉลยหลังกดส่งกระดาษคำตอบ
}
```

### 4.4 `project14Data` (รายการวิดีโอ Project 14 รวม 32 ตอน)
`Array` 3 บทเรียน (บทที่ 1: 15 ตอน, บทที่ 2: 11 ตอน, บทที่ 3: 6 ตอน):
```javascript
{
  chapter: 'บทที่ 1 จำนวนเชิงซ้อน',
  count: '15 ตอน',
  episodes: [
    ['ตอนที่ 1', 'จำนวนเชิงซ้อนและการเท่ากัน', '24:15'] // [ลำดับตอน, ชื่อตอน, ความยาวคลิป]
  ]
}
```

---

## 5. การจัดการสถานะและการไหลของข้อมูล (State Management & Data Flow)

### 5.1 สถานะที่บันทึกถาวร (Persistent State ใน `localStorage`)
- **Storage Key:** `'math_m5_checkpoints_v2'`
- **ตัวแปรในหน่วยความจำ:** `checkpointState`
- **โครงสร้างข้อมูลที่จัดเก็บ:**
  ```json
  {
    "1-1": { "selected": 2, "checked": true, "passed": true },
    "1-2": { "selected": 1, "checked": true, "passed": false }
  }
  ```
- **การทำงานเชื่อมโยง (State Synchronization):**

```mermaid
sequenceDiagram
    participant U as ผู้เรียน (User)
    participant UI as Learn & Checkpoint UI
    participant State as checkpointState
    participant LS as localStorage
    participant Sync as updateProgressUI()

    U->>UI: เลือกตัวเลือก ก./ข./ค./ง.
    UI->>State: selectCheckpointOption(topicId, optIdx)
    State->>UI: ไฮไลต์ตัวเลือกที่เลือก (ยังไม่บันทึกผ่าน)
    U->>UI: กดปุ่ม "ตรวจคำตอบ"
    UI->>State: checkCheckpointAnswer(topicId)
    State->>State: ตรวจกับ quiz.correct (ตั้งค่า checked=true, passed=true/false)
    State->>LS: saveCheckpointState()
    State->>UI: แสดงกล่องเฉลย (เขียว=ผ่าน / แดง=ให้ปุ่มลองทำใหม่)
    State->>Sync: คำนวณจำนวนข้อที่ passed จาก 15 หัวข้อ
    Sync->>UI: อัปเดต Progress Bar หน้าแรก + หน้าเนื้อหา + ป้าย 0/5 บนแท็บบทเรียน
```

### 5.2 สถานะชั่วคราวระหว่างใช้งาน (In-Memory Session State)
- `currentChapter` (`1 | 2 | 3`): บทเรียนที่กำลังเปิดดูในหน้า `view-content` (ค่าเริ่มต้น `1`)
- `userAnswers` (`Object<qIdx, optIdx>`): เก็บคำตอบที่ผู้เรียนเลือกในหน้าแบบทดสอบรวม 15 ข้อ
- `quizSubmitted` (`boolean`): สถานะว่ากดส่งแบบทดสอบรวมหรือยัง (หากเป็น `true` จะล็อกปุ่มตัวเลือก คำนวณคะแนน แบ่งเกณฑ์ข้อความประเมินผล 3 ระดับ `<8`, `8–11`, `12–15` และแสดงเฉลยทุกข้อ)

---

## 6. กระบวนการเรนเดอร์สมการคณิตศาสตร์ (Math Rendering Pipeline)

เนื่องจากเนื้อหาส่วนใหญ่ถูกสร้างขึ้นแบบไดนามิกด้วย JavaScript (`innerHTML`) ระบบจึงมีฟังก์ชันกลาง `renderMathInPage()` ที่เรียกใช้ `renderMathInElement(document.body, ...)` ของ KaTeX เพื่อสแกนและแปลงสัญลักษณ์:
- `$$ ... $$` แปลงเป็นสมการบรรทัดเดี่ยวจัดกึ่งกลาง (`display: true`) พร้อมรองรับการเลื่อนซ้าย-ขวาอัตโนมัติบนจอมือถือ (`.katex-display { overflow-x: auto; }`)
- `$ ... $` แปลงเป็นสมการแทรกในประโยค (`display: false`)

**จุดที่ระบบสั่ง Re-render สมการอัตโนมัติ:**
1. เมื่อโหลดหน้าเว็บเสร็จครั้งแรก (`window.addEventListener('load', ...)`)
2. ทุกครั้งที่สลับหน้าผ่าน `navigateTo()`
3. เมื่อเปลี่ยนบทเรียนหรือตรวจคำตอบใน `renderLearningChapter()`
4. เมื่อกรองหมวดแบบฝึกหัด `filterExercises()` หรือกดเปิดดูเฉลย `toggleSolution()`
5. เมื่อเลือกคำตอบหรือกดส่งข้อสอบใน `renderQuiz()`

---

## 7. แนวทางโครงสร้างโปรเจกต์สำหรับการพัฒนาต่อยอด (Target Modular Architecture)

ปัจจุบันโค้ดทั้งหมดรวมอยู่ใน [index.html](file:///e:/IS/index.html) เพียงไฟล์เดียว (~1,020 บรรทัด) ซึ่งสะดวกต่อการส่งต่อและทดสอบต้นแบบ เมื่อต้องการพัฒนาฟีเจอร์เพิ่มเติมในลำดับถัดไป สามารถแยกโครงสร้างไฟล์ตามหลัก **Separation of Concerns (แยกโครงสร้าง / สไตล์ / ข้อมูล / ตรรกะ)** ได้ดังนี้:

```text
IS_project/
├── index.html                  # โครงสร้าง HTML หลัก (Navbar, View Sections, Footer)
├── ARCHITECTURE.md             # เอกสารสถาปัตยกรรมระบบ
├── README.md                   # คู่มือแนะนำโปรเจกต์และการใช้งาน
└── assets/
    ├── css/
    │   └── styles.css          # Custom animations, View transitions และ KaTeX overrides
    └── js/
        ├── data/               # ชั้นข้อมูลเนื้อหา (แก้ไข/เพิ่มโจทย์ได้ง่ายโดยไม่กระทบโค้ดระบบ)
        │   ├── modulesData.js  # เนื้อหา 3 บท 15 หัวข้อย่อย & Checkpoint Quiz
        │   ├── exercisesData.js# แบบฝึกหัด 15 ข้อ พร้อมวิธีทำ
        │   ├── quizData.js     # แบบทดสอบรวม 15 ข้อ
        │   └── mediaData.js    # รายการคลิป Project 14 ทั้ง 32 ตอน
        ├── core/               # โมดูลพื้นฐานของระบบ
        │   ├── router.js       # ระบบสลับหน้า SPA และเมนูมือถือ
        │   ├── storage.js      # ระบบอ่าน/บันทึกความคืบหน้าลง localStorage
        │   └── mathRender.js   # ตัวจัดการ KaTeX Auto-Render
        ├── views/              # ตัวเรนเดอร์และจัดการ Event ของแต่ละหน้า
        │   ├── learnView.js    # หน้าเนื้อหา, แท็บบทเรียน และตรวจคำตอบ Checkpoint
        │   ├── exerciseView.js # หน้าแบบฝึกหัดและตัวกรองบทเรียน
        │   ├── quizView.js     # หน้าแบบทดสอบรวมและการประมวลผลคะแนน
        │   └── mediaView.js    # หน้าสื่อการสอน Project 14
        └── main.js             # จุดเริ่มต้นแอปพลิเคชัน (App Bootstrapper)
```

### โอกาสในการต่อยอดระบบในอนาคต (Future Enhancement Ideas)
1. **การแยกไฟล์โมดูล (Modularization):** แยก CSS และ JS Data ออกเป็นไฟล์ย่อยตามโครงสร้างด้านบนเพื่อให้ดูแลรักษาและทำงานร่วมกันผ่าน Git ได้ง่ายขึ้น
2. **URL Hash Routing (`#content`, `#quiz`):** รองรับการกดปุ่ม Back/Forward ของเบราว์เซอร์ และการแชร์ลิงก์เข้าสู่หน้านั้นๆ โดยตรง
3. **การต่อยอดระบบแบบทดสอบ:** สุ่มลำดับข้อสอบ/ตัวเลือก บันทึกสถิติคะแนนสูงสุด (High Score) ลง `localStorage` หรือเพิ่มโหมดจับเวลาทำข้อสอบ
4. **การเชื่อมลิงก์คลิป Project 14 รายตอน:** ปัจจุบันทุกรายการใน 32 ตอนชี้ไปที่หน้าสารบัญรวมของ สสวท. สามารถอัปเดตให้ชี้ไปยังหน้าคลิปหรือ YouTube ของแต่ละตอนโดยตรงได้
5. **การปรับแต่งเมนูและข้อมูลผู้จัดทำ:** เพิ่มปุ่มลัดหน้า `เทคนิค & เคล็ดลับ` บนแถบเมนู Desktop และอัปเดตรายชื่อผู้จัดทำ/โรงเรียนจริงในหน้า `เกี่ยวกับเรา`
