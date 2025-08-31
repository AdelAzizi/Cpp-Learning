# TODOِ کامل برای پروژهٔ "درسنامهٔ تعاملی C++"

> **توضیح:** این فایل تودو تمام گام‌های لازم برای پیاده‌سازی کامل پروژه (MVP) را به‌صورت مرحله‌به‌مرحله، دقیق و مرتبط با ساختار فعلی پروژه‌ات مشخص می‌کند.
> طبق گفتهٔ تو، در ریشهٔ پروژه دو پوشه وجود دارد:
>
> * `docs/` → شامل فایل‌هایی که تا الان ساختیم (PRD.md, SRS.md, ...)
> * `Textbook/` → شامل فایل‌های Markdown هر فصل (مثلاً `f01.md`, `f02.md`, ...)

> هدف: تولید یک فایل تودو که **بداند** هر فایل کجاست و چه کاری باید انجام شود و به چه ترتیبی. هر آیتم یک checklist دارد و معیار پذیرش (Acceptance Criteria) مشخص شده.

---

## راهنمای استفاده

1. این فایل را در ریشهٔ پروژه با نام `TODO.md` قرار بده.
2. هر مرحله را به ترتیب انجام بده؛ مواردی که اجرا شد را تیک بزن (✔).
3. اگر می‌خواهی این TODO را به AI داخلی VSCode بدهی، همهٔ بلوک‌های `cmd` و `paths` را به AI بفرست.

---

# بخش A — آماده‌سازی محیط و scaffold اولیه

* [ ] A1. **ایجاد مخزن گیت و شاخهٔ کاری**

  * فایل/محل: ریشه پروژه
  * دستورها:

    ```bash
    git init
    git checkout -b feature/spa-implementation
    ```
  * Acceptance Criteria: مخزن گیت ساخته شده و branch فعال است.

* [ ] A2. **Scaffold پروژه React+Vite+TS**

  * فایل/محل: ریشه پروژه (در صورتیکه هنوز پروژه ایجاد نشده)
  * دستورها:

    ```bash
    npm create vite@latest cpp-spa -- --template react-ts
    cd cpp-spa
    npm install
    ```
  * Notes: اگر پروژه از قبل scaffold شده (فایل‌هایی که من ساختم موجود است) این مرحله رو رد کن.
  * Acceptance Criteria: پوشهٔ `cpp-spa/` با `package.json` و `src/` ایجاد شده و `npm run dev` اجرا می‌شود.

* [ ] A3. **نصب Tailwind, PostCSS, Autoprefixer و دیگر وابستگی‌ها**

  * دستورها:

    ```bash
    npm install -D tailwindcss postcss autoprefixer
    npx tailwindcss init -p
    npm install prismjs marked react-markdown clsx
    ```
  * Acceptance Criteria: `tailwind.config.cjs` و `postcss.config.cjs` در پروژه وجود دارد.

* [ ] A4. **ایجاد ساختار پوشهٔ پروژه مطابق SRS/manifest**

  * مسیرها/فایل‌ها (ایجاد کن اگر نیست):

    * `cpp-spa/` (یا در ریشه اگر قرار دادی)
    * `cpp-spa/src/components/Sidebar.tsx`
    * `cpp-spa/src/components/ChapterView.tsx`
    * `cpp-spa/src/components/CodeBlock.tsx`
    * `cpp-spa/src/components/Quiz.tsx`
    * `cpp-spa/src/data/chapters.json` (موقت یک فصل نمونه)
    * `cpp-spa/src/utils/storage.ts`
    * `cpp-spa/src/styles/index.css`
  * Acceptance Criteria: این فایل‌ها/پوشه‌ها در مسیر مشخص وجود دارند (حتی اگر محتوا اولیه و ساده داشته باشند).

---

# بخش B — آماده‌سازی محتوای درسی (ادغام Textbook)

> هدف: فایل‌های Markdown در پوشهٔ `Textbook/` را به قالب `chapters.json` یا فایل‌های `src/data/chapters/*.json` تبدیل کنیم.

* [ ] B1. **بررسی و نام‌گذاری فایل‌های Markdown در `Textbook/`**

  * ورودی: `Textbook/` شامل فایل‌های `f01.md`, `f02.md`, ... یا نام‌های مشابه.
  * کار: هر فایل را بررسی کن و مطمئن شو هر فصل شامل: عنوان، هایلایت‌ها (بخش خاص یا لیست)، محتوای Markdown و بخش سوالات (اگر در فایل هستند) است.
  * Acceptance Criteria: لیستِ فایل‌های Markdown با شناسهٔ منظم (`f01`, `f02`, ...) تهیه شده و یک فایل `Textbook/index.json` با متادیتای اولیه ساخته شده باشد.

* [ ] B2. **نوشتن اسکریپت تبدیل Markdown -> JSON**

  * فایل/محل: `scripts/convert-md-to-json.ts` (یا JS)
  * هدف: برای هر `Textbook/fXX.md` یک شی JSON مطابق schema SRS تولید کند و در `cpp-spa/src/data/chapters.json` یا `cpp-spa/src/data/chapters/fXX.json` ذخیره کند.
  * پیشنهادِ پیاده‌سازی (نمونهٔ کد Node):

    ```ts
    // scripts/convert-md-to-json.ts (Node + remark or simple parsing)
    import fs from 'fs';
    import path from 'path';

    const textDir = path.resolve(__dirname, '../Textbook');
    const outDir = path.resolve(__dirname, '../cpp-spa/src/data/chapters');

    const files = fs.readdirSync(textDir).filter(f => f.endsWith('.md'));
    const chapters = [];
    files.sort();
    for (const file of files) {
      const md = fs.readFileSync(path.join(textDir, file), 'utf8');
      // ساده‌ترین روش: فرض کن فایل قالب مشخصی دارد:
      // عنوان در خط اول '# ...' ، هایلایت‌ها در بخشی با '## Highlights' و quiz در '## Quiz'
      const id = path.basename(file, '.md');
      // پیاده‌سازی parsing با regex یا remark
      const content_md = md;
      const highlights = [];
      const quiz = [];
      chapters.push({ id, title: id, content_md, highlights, quiz });
    }
    fs.writeFileSync(path.join(outDir, 'chapters.json'), JSON.stringify({ chapters }, null, 2));
    ```
  * Acceptance Criteria: پس از اجرا، فایل `cpp-spa/src/data/chapters.json` حاوی تمامی فصل‌ها به‌صورت JSON مطابق schema باشد.

* [ ] B3. **تست تبدیل و صحت محتوا**

  * کار: اجرای اسکریپت و بازکردن چند فصل در مرورگر (یا با React) برای بررسی رندر صحیح Markdown و نمایش هایلایت‌ها.
  * Acceptance Criteria: محتوای چند فصل به‌درستی رندر شده و کدها در بلوک‌های \`\`\`cpp نمایش داده می‌شوند.

---

# بخش C — پیاده‌سازی رابط کاربری (کامپوننت‌ها)

> هر آیتم شامل path فایل، خلاصهٔ عملکرد، و معیار پذیرش است.

* [ ] C1. **App shell و روتینگ ساده**

  * فایل: `cpp-spa/src/App.tsx`
  * کار: بارگذاری `chapters.json`, نگهداری state مرکزی (`activeId`, `progress`, `sidebarOpen`), و رندر `Sidebar` و `ChapterView`.
  * Acceptance Criteria: App اجرا شود و فصل پیش‌فرض نمایش داده شود.

* [ ] C2. **Sidebar**

  * فایل: `cpp-spa/src/components/Sidebar.tsx`
  * نیازها:

    * لیست فصل‌ها (title + short progress)
    * دکمهٔ باز/بسته کردن
    * پشتیبانی کلیک برای انتخاب فصل
    * keyboard shortcut `Ctrl+B` (اختیاری)
  * Acceptance Criteria: کلیک روی فصل مقدار `activeId` را تغییر می‌دهد و سایدبار قابل باز/بسته است.

* [ ] C3. **ChapterView**

  * فایل: `cpp-spa/src/components/ChapterView.tsx`
  * نیازها:

    * نمایش `title`, `highlights` (بلوک برجسته)، محتوای Markdown (rendered), code samples
    * رندر `Quiz` انتهای صفحه
  * Acceptance Criteria: محتوا و هایلایت‌ها به شکل زیبا نمایش داده شوند.

* [ ] C4. **CodeBlock**

  * فایل: `cpp-spa/src/components/CodeBlock.tsx`
  * نیازها:

    * syntax highlighting (PrismJS)
    * دکمهٔ "کپی"
    * (اختیاری) لینک به کامپایلر آنلاین در دکمهٔ "اجرا"
  * Acceptance Criteria: کد قابل کپی است و هایلایت سینتکس کار می‌کند.

* [ ] C5. **Quiz**

  * فایل: `cpp-spa/src/components/Quiz.tsx`
  * نیازها:

    * نمایش سوالات MCQ (5 سوال)، انتخاب گزینه، submit
    * نمایش نتیجه‌ی درصدی و ذخیره در localStorage
  * Acceptance Criteria: امتیاز محاسبه و در localStorage ذخیره می‌شود و callback `onComplete` فراخوانی می‌شود.

* [ ] C6. **ProgressBar & Header**

  * فایل: `cpp-spa/src/components/ProgressBar.tsx` و `src/components/Header.tsx`
  * نیازها: نمایش درصد کل فصول کامل شده و دسترسی به حالت شب/روز
  * Acceptance Criteria: Progress نمایش در header به‌روز می‌شود.

* [ ] C7. **Mobile / Responsive UI**

  * کار: اطمینان از اینکه سایدبار در موبایل off-canvas شده (دکمهٔ منو)
  * Acceptance Criteria: در عرض < 768px، سایدبار بصورت overlay باز می‌شود و بدنۀ صفحه اسکرول می‌پذیرد.

---

# بخش D — منطق و ذخیره‌سازی

* [ ] D1. **پیاده‌سازی storage utility**

  * فایل: `cpp-spa/src/utils/storage.ts`
  * توابع: `loadState<T>(key): T | null`, `saveState(key, value)`
  * Acceptance Criteria: utility تست شده و بدون خطا localStorage را می‌خواند/می‌نویسد.

* [ ] D2. **قرارداد progress**

  * فرمت: `progress = { [chapterId]: { score:number, ts:string } }`
  * فایل‌های درگیر: App.tsx, Quiz.tsx
  * Acceptance Criteria: پس از submit، کلید `progress` در localStorage مقدار مناسب دارد.

* [ ] D3. **Auto-save پاسخ‌ها (اختیاری)**

  * فایل: `cpp-spa/src/utils/quizAutosave.ts` (یا داخل Quiz)
  * Behavior: بعد از هر انتخاب گزینه، پاسخ در `localStorage` ذخیره شود.
  * Acceptance Criteria: refresh صفحه پاسخ‌های انتخاب‌شده بازخوانی می‌شوند.

---

# بخش E — استایل، فونت و دسترسی RTL

* [ ] E1. **پیکربندی Tailwind و index.css**

  * فایل: `cpp-spa/tailwind.config.cjs`, `cpp-spa/src/styles/index.css`
  * کار: اضافه کردن plugin typography در صورت نیاز و بارگذاری فونت فارسی (Vazirmatn یا IranSans)
  * Acceptance Criteria: فونت فارسی لود شده و متن‌ها خوانا است.

* [ ] E2. **کلاس‌های هایلایت (highlight)**

  * فایل: `src/styles/index.css` یا tailwind config
  * مثال کلاس: `.highlight { background: linear-gradient(...); border-left: 3px solid var(--accent); }`
  * Acceptance Criteria: بلوک‌های هایلایت مشابه SRS/PRD نمایش داده شوند.

* [ ] E3. **ARIA & a11y**

  * موارد: aria-label روی دکمه‌ها، role="navigation" روی سایدبار، fieldset/legend در Quiz
  * Acceptance Criteria: basic-a11y test (tab navigation) درست کار کند.

---

# بخش F — تست، QA و مستندسازی

* [ ] F1. **Unit tests (Optional)**

  * فریمورک پیشنهادی: vitest یا jest
  * تست‌ها: storage util, quiz scoring
  * Acceptance Criteria: حداقل 3 تست unit اجرا شده و پاس شوند.

* [ ] F2. **Integration / Manual tests**

  * موارد تست: render chapter, quiz submit, localStorage persistence, mobile layout
  * Acceptance Criteria: همهٔ ATها در SRS پاس شوند.

* [ ] F3. **مستند README**

  * فایل: `cpp-spa/README.md`
  * شامل: دستورالعمل نصب، اجرا (`npm install`, `npm run dev`)، ساخت، و notes درباره اجرای کد C++ (غیر فعال در MVP)
  * Acceptance Criteria: README شامل همهٔ دستورات لازم است.

* [ ] F4. **تولید فایل ZIP برای تحویل (Optional)**

  * دستور: `npm run build` سپس فشرده‌سازی `dist/` همراه با `README` و `docs/`

---

# بخش G — deploy (اختیاری، پس از MVP)

* [ ] G1. **پیکربندی GitHub Pages / Netlify / Vercel**

  * فایل: تنظیمات deploy در repo
  * Acceptance Criteria: سایت در URL منتشر شده و SPA routing درست کار کند.

---

# بخش H — tasks مخصوص AI inside VSCode (پیشنهادی برای اجرا توسط هوش مصنوعی)

> اگر می‌خواهی این تودو را به AI داخل VSCode بدی، این دسته‌بندی و کامندها را مستقیم اجرا کن.

1. `task-setup`: Scaffold + install

   ```bash
   npm create vite@latest cpp-spa -- --template react-ts
   cd cpp-spa
   npm install
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   npm i prismjs react-markdown clsx
   ```

2. `task-data`: تبدیل Markdown -> JSON

   ```bash
   node scripts/convert-md-to-json.js   # اسکریپت را در scripts/ نوشته و اجرا کن
   ```

3. `task-ui`: ایجاد فایل‌های component از template‌های موجود (Sidebar, ChapterView, CodeBlock, Quiz)

4. `task-style`: اضافه کردن Tailwind و index.css و فونت‌ها

5. `task-test`: اجرای `npm run dev` و تست دستی

---

# بخش I — چک‌لیست پذیرش نهایی (Release checklist)

* [ ] همهٔ فایل‌های فصل در `cpp-spa/src/data/chapters.json` قرار دارند.
* [ ] همهٔ کامپوننت‌ها implement شده و بدون خطا build می‌شوند.
* [ ] SRS/PRD در پوشهٔ `docs/` آپدیت و commit شده‌اند.
* [ ] README کامل و دستورالعمل‌ها آزمایش شده‌اند.
* [ ] تست‌های پذیرش SRS پاس شده‌اند.

---

## پی‌نوشت

* اگر می‌خواهی من برایت `scripts/convert-md-to-json.ts` را کامل بنویسم و یا `todo.md` را به `tasks.json` برای AI تبدیل کنم، بگو تا همان‌جا انجام دهم.
* هر مرحله را که اجرا کردی نتیجه را اینجا گزارش بده تا من بر اساس خروجی راهنمایی تکمیلی بدهم.

---

**پایان TODO کامل**
