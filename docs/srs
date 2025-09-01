# SRS — مشخصات فنی سیستم (System Requirements Specification)

**محصول:** وب‌سایت تک‌صفحه‌ای تعاملی درس C++ (SPA)
**نسخه:** 0.1 (MVP)
**نویسنده:** دستیار (ChatGPT)
**تاریخ:** 2025-09-01

---

## خلاصه

این سند مشخصات فنی و پیاده‌سازی را برای محصول «درسنامهٔ تعاملی C++» (نسخهٔ MVP) تعریف می‌کند. هدف ارائهٔ تعریف دقیق از داده‌ها، API داخلی کامپوننت‌ها، جریان‌های حالت (state flows)، الزامات دسترسی (a11y)، تست‌های پذیرش و نیازهای build/deploy است.

---

## جدول محتوا

1. دامنه و هدف
2. تعاریف و اختصارات
3. معماری کلی
4. schema داده‌ها (`chapters.json`)
5. کامپوننت‌ها (Props / State / Events)
6. مدیریت وضعیت (State Management)
7. ذخیره‌سازی محلی (LocalStorage contract)
8. رفتار کوییز و معیارهای نمره‌دهی
9. UI/UX، RTL و دسترسی (a11y)
10. تست‌ها و معیارهای پذیرش
11. Build / Deploy / Scripts
12. لیست فایل‌ها (manifest)
13. نکات عملکردی و مقیاس‌پذیری
14. چک‌لیست امنیت و حریم خصوصی
15. پیوست: نمونهٔ کامل یک فصل (JSON)

---

## 1. دامنه و هدف

SRS جزئیات مورد نیاز برای توسعه‌دهنده/AI را مشخص می‌کند تا بدون ابهام، SPA را پیاده‌سازی کند. شامل API داخلی کامپوننت‌ها، قالب داده‌ها، قراردادهای ذخیره‌سازی و سناریوهای تست است.

---

## 2. تعاریف و اختصارات

* **MVP:** Minimum Viable Product
* **a11y:** Accessibility
* **UI:** User Interface
* **API (درون-برنامه‌ای):** توابع/props ای که بین کامپوننت‌ها ردوبدل می‌شود.

---

## 3. معماری کلی

* **فرانت‌اند**: React + TypeScript + Vite
* **استایل**: Tailwind CSS
* **رندر Markdown**: react-markdown یا marked
* **سینتکس هایلایت**: prismjs یا react-syntax-highlighter
* **حالت ذخیره‌سازی**: localStorage
* **کامپوننت سیستم**: کامپوننت‌های تفکیک‌شده (Sidebar, ChapterView, CodeBlock, Quiz, ProgressBar)

معماری به صورت component-based و unidirectional data flow خواهد بود (props به پایین، callbacks به بالا).

---

## 4. schema داده‌ها (`chapters.json`)

فایل `src/data/chapters.json` باید آرایه‌ای از اشیاء فصل باشد. **قالب (JSON Schema)** زیر اجباری است:

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "required": ["id", "title", "content_md", "highlights", "quiz"],
    "properties": {
      "id": { "type": "string" },
      "title": { "type": "string" },
      "summary": { "type": "string" },
      "content_md": { "type": "string" },
      "highlights": { "type": "array", "items": { "type": "string" } },
      "code_samples": {
        "type": "array",
        "items": {
          "type": "object",
          "required": ["id","lang","code"],
          "properties": {
            "id": { "type":"string" },
            "title": { "type":"string" },
            "lang": { "type":"string" },
            "code": { "type":"string" }
          }
        }
      },
      "quiz": {
        "type": "array",
        "items": {
          "type": "object",
          "required": ["id","question","options","answer"],
          "properties": {
            "id": { "type":"string" },
            "question": { "type":"string" },
            "options": { "type":"array", "items": { "type":"string" }, "minItems": 2 },
            "answer": { "type":"integer", "minimum": 0 }
          }
        }
      },
      "exercises": { "type": "array", "items": { "type": "object" } }
    }
  }
}
```

**قواعد/ملاحظات:**

* `id` هر فصل باید یکتا و بدون فاصله باشد (مثلاً `f01`).
* `content_md` از Markdown پشتیبانی می‌کند؛ کدها در بلوک‌های \`\`\`cpp قرار گیرند.
* `answer` در `quiz` ایندکسِ گزینهٔ صحیح است (از 0 شروع می‌شود).

---

## 5. کامپوننت‌ها (Props / State / Events)

هر کامپوننت با interface مشخص پیاده‌سازی می‌شود.

### 5.1 Sidebar

**مسئولیت:** نمایش فهرست فصل‌ها، وضعیت پیشرفت، و کنترل باز/بسته کردن سایدبار.

**Props:**

* `chapters: Chapter[]` — آرایهٔ فصل‌ها از chapters.json
* `activeId: string` — id فصل فعال
* `onSelect: (id: string) => void` — callback هنگام انتخاب فصل
* `open: boolean` — آیا سایدبار باز است
* `setOpen: (v: boolean) => void` — تغییر حالت
* `progress: Record<string, number>` — نتایج کوییزها/پیشرفت

**State داخلی:**

* ندارد یا minimal (مثلاً فیلتر محلی)

**رویدادها:**

* کلیک روی آیتم -> `onSelect(id)`
* کلید میانبر Ctrl+B یا آیکون -> `setOpen(!open)`

### 5.2 ChapterView

**مسئولیت:** رندر عنوان، هایلایت‌ها، متن Markdown، CodeBlocks و Quiz.

**Props:**

* `chapter: Chapter` — شی فصل
* `onQuizComplete?: (chapterId: string, score: number) => void`

**State داخلی:**

* ندارد (Quiz کامپوننت جداگانه state خود را مدیریت می‌کند)

**رویدادها:**

* هنگام پایان کوییز `onQuizComplete(chapter.id, score)` فراخوانی شود.

### 5.3 CodeBlock

**مسئولیت:** نمایش کد با syntax highlight و دکمه‌های کپی و (آینده) اجرا.

**Props:**

* `code: string`
* `lang?: string` (مثل `cpp`)
* `title?: string`

**State داخلی:**

* `copied: boolean` — برای اعلان موفقیت کپی

**رویدادها:**

* `onCopy()` داخلی (clipboard API)

### 5.4 Quiz

**مسئولیت:** نمایش سوالات، گرفتن پاسخ کاربر، محاسبهٔ نمره، ذخیرهٔ نتیجه در localStorage.

**Props:**

* `quiz: QuizItem[]` — آرایهٔ سوالات
* `chapterId: string`
* `onComplete?: (chapterId: string, score: number) => void`

**State داخلی:**

* `answers: Record<string, number | null>`
* `submitted: boolean`
* `score: number | null`

**رویدادها:**

* `submit()` -> محاسبهٔ score، ذخیره در localStorage و فراخوانی `onComplete`.

### 5.5 ProgressBar / Header

**Props:**

* `progressSummary: { completed: number, total: number }`

**State:** ندارد

---

## 6. مدیریت وضعیت (State Management)

* استفاده از React Context برای اشتراک‌گذاری `chapters`, `progress`, `activeId` در اجزای بالادست (App).
* ساده‌ترین روش: در `App.tsx` state نگهداری شود و `Context` فقط برای خواندن/نوشتن استفاده شود.

**State مرکزی (App):**

```ts
const [chapters, setChapters] = useState<Chapter[]>([]) // از chapters.json
const [activeId, setActiveId] = useState<string>(chapters[0]?.id || '')
const [progress, setProgress] = useState<Record<string, number>>({})
const [sidebarOpen, setSidebarOpen] = useState<boolean>(false)
```

**الگوی به‌روزرسانی progress:**  هنگام تکمیل کوییز فراخوانی `setProgress(p => ({ ...p, [chapterId]: score }))` و سپس `saveState('progress', p)`.

---

## 7. ذخیره‌سازی محلی (LocalStorage contract)

کلیدهای مورد استفاده در localStorage:

* `chapters` (اختیاری) — اگر بخواهیم فصل‌ها را سفارشی‌سازی کنیم
* `progress` — JSON object: `{ [chapterId]: { score: number, timestamp: string } }`
* `quiz:chapterId` — برای ذخیرهٔ پاسخ‌های در حال انجام (optional auto-save)

**فرمت `progress` مثال:**

```json
{
  "f01": { "score": 80, "timestamp": "2025-09-01T12:34:56Z" },
  "f02": { "score": 100, "timestamp": "2025-09-01T12:40:00Z" }
}
```

**قوانین:**

* هنگام بارگذاری App، مقدار `progress` خوانده شود و به State مرکزی منتقل شود.
* هنگام submit کوییز، مقدار جدید در `progress` ذخیره گردد.

---

## 8. رفتار کوییز و معیارهای نمره‌دهی

* هر کوییز شامل 5 سوال تستی (MCQ). هر سوال یک نمره دارد.
* نمره کلی فصل = `Math.round((correct / total) * 100)` (درصد).
* پس از ارسال، نتایج نمایش داده و ذخیره می‌شود.
* امکان مشاهده پاسخ‌های صحیح و توضیح (اگر `explanation` در JSON وجود دارد) وجود دارد.

---

## 9. UI/UX، RTL و دسترسی (a11y)

### RTL

* مشخصهٔ پایه: `<html dir="rtl" lang="fa">` یا `dir="rtl"` در root.
* کلاس‌های Tailwind باید طبق RTL تست شوند (margin/padding). در صورت نیاز از plugin‌های RTL استفاده شود.

### دسترسی (a11y)

* دکمه‌ها: `aria-label` مناسب
* سایدبار: نقش `navigation` و aria-expanded روی آیکون باز/بسته
* فرم کوییز: هر گروه گزینه با `fieldset` و `legend` بسته‌بندی شود
* کلیدهای میانبر: `Ctrl+B` برای باز/بسته کردن سایدبار و `?` برای نمایش کمک

---

## 10. تست‌ها و معیارهای پذیرش (Acceptance tests)

### AT-01: بارگذاری فصل‌ها

* شرط: `chapters.json` موجود است.
* عمل: باز کردن اپ.
* انتظار: سایدبار لیستِ فصل‌ها را نمایش دهد. (PASS)

### AT-02: انتخاب فصل

* عمل: کلیک روی آیتم فصل در سایدبار.
* انتظار: ChapterView محتوای فصل را نمایش دهد؛ هایلایت‌ها دیده شوند. (PASS)

### AT-03: کوییز

* عمل: کاربر به سوالات پاسخ دهد و ارسال کند.
* انتظار: امتیاز نمایش داده و در localStorage ذخیره شود. (PASS)

### AT-04: ذخیرهٔ پیشرفت

* عمل: بعد از submit و ریفرش صفحه
* انتظار: وضعیت progress از localStorage خوانده شده و نمایش داده شود. (PASS)

### AT-05: دسترسی (Basic)

* عمل: پیمایش با Tab
* انتظار: عناصر تعاملی در ترتیب منطقی قابل فوکوس باشند. (PASS)

---

## 11. Build / Deploy / Scripts

**scripts (package.json)**

* `dev`: `vite`
* `build`: `vite build`
* `preview`: `vite preview`

**تولید نهایی:** خروجی `dist/` با `vite build` ساخته می‌شود و می‌توان آن را روی GitHub Pages، Netlify یا Vercel مستقر کرد.

**نکته:** برای پشتیبانی از مسیرهای SPA در بعضی ارائه‌دهندگان (Netlify)، فایل `redirects` یا تنظیمات rewrite لازم است.

---

## 12. لیست فایل‌ها (manifest)

```
cpp-spa/
├─ package.json
├─ vite.config.ts
├─ tailwind.config.cjs
├─ postcss.config.cjs
├─ tsconfig.json
├─ index.html
├─ src/
│  ├─ main.tsx
│  ├─ App.tsx
│  ├─ components/
│  │  ├─ Sidebar.tsx
│  │  ├─ ChapterView.tsx
│  │  ├─ CodeBlock.tsx
│  │  ├─ Quiz.tsx
│  │  └─ ProgressBar.tsx
│  ├─ data/
│  │  └─ chapters.json
│  ├─ styles/
│  │  └─ index.css
│  └─ utils/
│     ├─ storage.ts
│     └─ markdown.ts
└─ README.md
```

---

## 13. نکات عملکردی و مقیاس‌پذیری

* در صورت اضافه‌شدن محتوای زیاد (> 15 فصل یا هر فصل خیلی سنگین) از lazy-loading یا split کردن JSON به فایل‌های فصل جدا استفاده شود.
* برای سرعت بارگذاری اولیه می‌توان تنها metadata فصل‌ها (id, title, highlights) را در `chapters-index.json` قرار داد و `content_md` را در فایل‌های جداگانه `chapters/f01.md` lazy-load کرد.

---

## 14. چک‌لیست امنیت و حریم خصوصی

* از اجرای کد کاربر در کلاینت خودداری شود مگر با سرویس امن.
* داده‌های ذخیره‌شده در localStorage حساس نیستند؛ از ذخیرهٔ اطلاعات شخصی خودداری شود.

---

## 15. پیوست: نمونهٔ کامل یک فصل (JSON)

````json
{
  "id": "f01",
  "title": "فصل 01 - مقدمه و نصب",
  "summary": "معرفی C++، Hello World و نصب محیط",
  "content_md": "# مقدمه\nC++ یک زبان کامپایلری است...\n\n## Hello World\n```cpp\n#include <iostream>\nusing namespace std;\nint main(){ cout << \"Hello World!\"; return 0; }\n```",
  "highlights": [
    "C++ کامپایل‌شده است و خطاها در زمان کامپایل ظاهر می‌شوند.",
    "برای اجرای محلی از g++ استفاده کنید."
  ],
  "code_samples": [
    {"id":"cs1","lang":"cpp","title":"Hello World","code":"#include <iostream>\nusing namespace std;\nint main(){ cout << \"Hello World!\"; return 0; }"}
  ],
  "quiz": [
    {"id":"q1","question":"کدام‌یک زبان کامپایلری است؟","options":["Python","C++","JavaScript","Ruby"],"answer":1}
  ]
}
````

---

