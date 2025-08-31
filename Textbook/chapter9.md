# فصل ۰۹ — مدیریت فایل و خطا در C++

**هدف فصل:**

* یادگیری کار با فایل‌ها برای خواندن و نوشتن داده‌ها.
* شناخت کلاس‌های اصلی فایل‌ (`ifstream`, `ofstream`, `fstream`).
* مدیریت خطاها در فایل و برنامه با استفاده از exceptions (`try`, `catch`, `throw`).

---

## ۱. کتابخانهٔ فایل‌ها

برای کار با فایل‌ها باید کتابخانهٔ `<fstream>` را ضمیمه کنیم. سه کلاس اصلی وجود دارد:

* `ifstream` → برای خواندن (input file stream)
* `ofstream` → برای نوشتن (output file stream)
* `fstream` → برای هر دو حالت (خواندن و نوشتن)

---

## ۲. نوشتن در فایل

**مثال:**

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    ofstream outFile("output.txt");
    if (!outFile) {
        cerr << "خطا در باز کردن فایل برای نوشتن" << endl;
        return 1;
    }
    outFile << "سلام دنیا!" << endl;
    outFile << 123 << endl;
    outFile.close();
}
```

* اگر فایل وجود نداشته باشد ساخته می‌شود.
* همیشه بعد از پایان کار، فایل را با `.close()` ببند.

---

## ۳. خواندن از فایل

**مثال:**

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    ifstream inFile("output.txt");
    if (!inFile) {
        cerr << "خطا در باز کردن فایل برای خواندن" << endl;
        return 1;
    }
    string line;
    while (getline(inFile, line)) {
        cout << line << endl;
    }
    inFile.close();
}
```

* `getline` برای خواندن یک خط کامل از فایل استفاده می‌شود.
* می‌توان از `>>` برای خواندن داده‌های جداشده با فاصله نیز استفاده کرد.

---

## ۴. خواندن و نوشتن هم‌زمان با fstream

**مثال:**

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    fstream file("data.txt", ios::in | ios::out | ios::app);
    if (!file) {
        cerr << "خطا در باز کردن فایل" << endl;
        return 1;
    }
    file << "یک خط جدید" << endl;
    file.seekg(0); // حرکت به ابتدای فایل برای خواندن
    string line;
    while (getline(file, line)) {
        cout << line << endl;
    }
    file.close();
}
```

* با `ios::app` اطلاعات جدید به انتهای فایل اضافه می‌شود.
* با `seekg` مکان خواندن تغییر داده می‌شود.

---

## ۵. مدیریت خطا (Exception Handling)

C++ از سازوکار `try`, `catch`, `throw` برای مدیریت خطا استفاده می‌کند.

**مثال ساده:**

```cpp
#include <iostream>
using namespace std;

int divide(int a, int b) {
    if (b == 0) {
        throw runtime_error("تقسیم بر صفر مجاز نیست");
    }
    return a / b;
}

int main() {
    try {
        cout << divide(10, 0) << endl;
    } catch (const runtime_error& e) {
        cerr << "خطا: " << e.what() << endl;
    }
}
```

* `throw` خطا را پرتاب می‌کند.
* `catch` خطا را گرفته و مدیریت می‌کند.
* `what()` پیام خطا را برمی‌گرداند.

---

## ۶. چند catch و finally

* می‌توان چند نوع خطا را با چند `catch` مدیریت کرد.
* در C++ معادل مستقیم finally وجود ندارد؛ برای پاک‌سازی می‌توان از **RAII** و destructors استفاده کرد.

**مثال:**

```cpp
try {
    // کدی که ممکن است خطا دهد
} catch (const invalid_argument& e) {
    cerr << "خطای آرگومان نامعتبر: " << e.what() << endl;
} catch (const exception& e) {
    cerr << "خطای عمومی: " << e.what() << endl;
}
```

---

## ۷. نکات مهم

* همیشه پس از اتمام کار فایل را ببند (`.close()`).
* هنگام کار با فایل مسیر و مجوز دسترسی سیستم عامل مهم است.
* بهتر است برای کار با منابع از الگوی RAII استفاده شود.
* استفاده از استثناها (`exceptions`) کد را خواناتر و مدیریت خطاها را ساده‌تر می‌کند.

---

## ۸. تمرین‌ها

1. برنامه‌ای بنویس که نام و سن چند دانشجو را از ورودی گرفته و در فایلی ذخیره کند.
2. برنامه‌ای بنویس که فایل متنی ذخیره‌شده در تمرین ۱ را خوانده و داده‌ها را چاپ کند.
3. برنامه‌ای بنویس که یک عدد از کاربر گرفته و آن را در فایلی ذخیره کند؛ سپس دوباره از فایل بخواند و چاپ کند.
4. برنامه‌ای بنویس که تقسیم دو عدد را انجام دهد و اگر مخرج صفر بود exception پرتاب کند.
5. برنامه‌ای بنویس که چند catch مختلف برای خطاهای متفاوت پیاده‌سازی کند.

---

## ۹. سوالات تستی (۵ سؤال)

**سؤال ۱:** برای نوشتن در فایل از کدام کلاس استفاده می‌کنیم؟

A) ifstream

B) ofstream

C) fstream

D) iostream

**سؤال ۲:** کدام حالت باعث می‌شود داده‌های جدید به انتهای فایل اضافه شوند؟

A) ios::in

B) ios::out

C) ios::app

D) ios::binary

**سؤال ۳:** در مثال تقسیم بر صفر، چه چیزی پرتاب می‌شود؟

A) int

B) string

C) runtime\_error

D) هیچکدام

**سؤال ۴:** در C++ چه چیزی جایگزین finally در مدیریت منابع است؟

A) goto

B) RAII و destructors

C) macros

D) inline functions

**سؤال ۵:** خروجی کد زیر چیست؟

```cpp
ofstream f("t.txt");
f << "Hello";
f.close();
ifstream g("t.txt");
string s; g >> s;
cout << s;
```

A) Hello

B) خطا

C) رشتهٔ خالی

D) garbage

---

## پاسخ‌ها

1 — B
2 — C
3 — C
4 — B
5 — A

---

**پایان فصل ۰۹ — نسخهٔ Markdown آماده و ذخیره شد.**
