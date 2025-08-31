# فصل ۰۳ — ورودی/خروجی و Streams (`cout`, `cin`, `cerr`)

**هدف فصل:**

* آشنایی کامل با جریان‌های ورودی و خروجی در C++ (`std::cout`, `std::cin`, `std::cerr` و `std::clog`).
* یادگیری روش‌های خواندن ورودی‌های مختلف (اعداد، کلمات، خط کامل، کاراکتر) و نکات پیرامون مصرف فضای سفید (whitespace).
* آشنایی با انواع manipulators برای فرمت‌دهی خروجی (`std::setw`, `std::setprecision`, `std::fixed`) و تنظیمات performance (`sync_with_stdio`, `tie`).
* مدیریت خطاها و وضعیت stream (مثل `fail()`, `eof()`, `clear()`) و استفاده از `std::stringstream` برای پارس کردن متن.

---

## ۱. مقدمه: جریان‌ها (Streams) چیستند؟

* در C++ ورودی و خروجی از طریق مفهومِ stream انجام می‌شود؛ یک stream کانالی است که داده‌ها را از یک منبع به مقصد منتقل می‌کند (مثلاً از کیبورد -> برنامه یا برنامه -> صفحه‌نمایش). کتابخانهٔ استاندارد iostream انواع جریان‌های استاندارد را فراهم می‌کند: `std::cin` (ورودی استاندارد)، `std::cout` (خروجی استاندارد)، `std::cerr` (خطاهای فوری) و `std::clog` (لاگ‌ها).

---

## ۲. خروجی با `std::cout`

### ۲.۱ — اپراتور خروجی `<<`

* `std::cout` با اپراتور `<<` مقدارها را به خروجی می‌فرستد. می‌توان چندین مقدار را پشت سر هم با `<<` به خروجی متصل کرد.

**مثال ساده:**

```cpp
#include <iostream>
using namespace std;

int main() {
    int num = 42;
    string name = "Ali";
    cout << "Name: " << name << ", number: " << num << "\n";
}
```

### ۲.۲ — manipulators و فرمت‌دهی

* برای کنترل عرض، دقت اعشار و قالب‌بندی از هدر `<iomanip>` استفاده می‌کنیم.

مثال:

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    double x = 3.14159265;
    cout << fixed << setprecision(3) << x << '\n'; // خروج: 3.142
    cout << setw(10) << right << 123 << '\n';      // عرض فیلد
}
```

* `endl` علاوه بر ایجاد newline، خروجی را flush می‌کند. `\n` تنها newline تولید می‌کند و سریع‌تر است وقتی لازم نیست flush شود.

---

## ۳. ورودی با `std::cin`

### ۳.۱ — اپراتور ورودی `>>` (خواندن تا اولین whitespace)

* `std::cin >> var;` تا اولین whitespace (فاصله، تب یا newline) را می‌خواند و بقیه را برای خواندن بعدی نگه می‌دارد. برای خواندن کلمات یا اعداد مناسب است.

**مثال:**

```cpp
string word;
cin >> word; // اگر ورودی: "hello world"، فقط "hello" خوانده می‌شود
```

### ۳.۲ — خواندنِ خط کامل: `std::getline`

* برای خواندن یک خط کامل (شامل فاصله‌ها) از `std::getline(cin, line)` استفاده کنید.
* توجه: وقتی قبل از `getline` از `cin >>` استفاده کرده‌اید، کاراکتر newline در بافر باقی می‌ماند و اولین getline مقدار خالی برمی‌گرداند؛ برای رفع آن از `cin.ignore()` یا `std::ws` استفاده کنید.

مثال رایج:

```cpp
int n; string line;
cin >> n;
cin.ignore(numeric_limits<streamsize>::max(), '\n'); // پاک کردن تا پایان خط
getline(cin, line); // خواندن خط بعدی
```

### ۳.۳ — خواندن کاراکترها و whitespaceها

* `cin.get()` برای خواندن یک کاراکتر مفید است. `cin >> std::noskipws` باعث می‌شود whitespaceها نیز خوانده شوند.

مثال:

```cpp
char c;
cin >> noskipws >> c; // یک کاراکتر از جمله فاصله یا newline هم می‌گیرد
```

---

## ۴. مدیریت وضعیت stream و خطاها

* هر stream دارای متدهایی مانند `good()`, `eof()`, `fail()`, `bad()` است.
* اگر ورودی ناهمگون (مثلاً وارد کردن یک رشته وقتی انتظار عدد است) رخ دهد، `cin.fail()` true می‌شود و جریان در حالت خطا می‌ماند. برای ادامه باید `cin.clear()` را صدا زده و با `cin.ignore()` بافر را پاک کنید.

مثال خطای ورودی:

```cpp
int x;
if (!(cin >> x)) {
    cerr << "Invalid input\n";
    cin.clear();
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
}
```

---

## ۵. `std::cerr` و `std::clog`

* `std::cerr` برای چاپ پیام‌های خطا به کار می‌رود و معمولاً بدون buffer است (flush فوری) تا پیام خطا سریعاً نمایش داده شود.
* `std::clog` برای پیام‌های لاگ buffered استفاده می‌شود.

مثال:

```cpp
if (!file_opened) {
    cerr << "Could not open file\n"; // پیام خطا
    clog << "Tried opening file at path: " << path << '\n'; // لاگ
}
```

---

## ۶. C-style I/O (`printf` / `scanf`) و تفاوت با iostream

* توابع C (`printf`, `scanf`) سریع‌تر و در بعضی موارد مختصرترند، اما مستعد خطاهای نوع و امنتی هستند. `cout` و `cin` نوع‌محورتر و امن‌ترند.
* می‌توان از هر دو در یک برنامه استفاده کرد اما باید `std::ios::sync_with_stdio(false);` را در نظر گرفت (اگر با `printf` هم‌زمان استفاده می‌شود باید `sync_with_stdio(true)` یا مراقبت‌های دیگر بکار رود).

---

## ۷. بهینه‌سازی I/O برای مسابقات یا داده‌سنگین

* برای بالا بردن سرعت I/O در برنامه‌هایی که حجم زیادی داده می‌خوانند/می‌نویسند:

```cpp
ios::sync_with_stdio(false);
cin.tie(nullptr);
```

* `sync_with_stdio(false)` ارتباط بین iostream و C stdio را قطع می‌کند و باعث سریع‌تر شدن `cin`/`cout` می‌شود؛ `cin.tie(nullptr)` مانع از flush خودکار `cout` قبل از عملیات `cin` می‌شود که سرعت را بیشتر می‌کند.

---

## ۸. `std::stringstream` برای پارس کردن رشته‌ها

* `#include <sstream>` و استفاده از `std::istringstream` یا `std::stringstream` برای تبدیل/پارس کردن رشته‌ها مفید است؛ مخصوصاً وقتی یک خط را با `getline` گرفتید و می‌خواهید فیلدها را جدا کنید.

مثال:

```cpp
#include <sstream>
string line = "10 20 30";
stringstream ss(line);
int a, b, c;
ss >> a >> b >> c; // حالا a=10, b=20, c=30
```

---

## ۹. مثال‌های عملی (مرکب)

### مثال ۱ — برنامه‌ای که یک عدد n می‌گیرد و n خط متن می‌خواند:

```cpp
#include <iostream>
#include <string>
#include <limits>
using namespace std;

int main() {
    int n;
    cout << "How many lines? ";
    if (!(cin >> n)) {
        cerr << "Invalid number\n";
        return 1;
    }
    cin.ignore(numeric_limits<streamsize>::max(), '\n');

    for (int i = 0; i < n; ++i) {
        string line;
        getline(cin, line);
        cout << "Line " << i+1 << ": " << line << '\n';
    }
}
```

### مثال ۲ — خواندن اعداد از یک خط با stringstream

```cpp
#include <iostream>
#include <sstream>
#include <string>
using namespace std;

int main() {
    string line;
    getline(cin, line);
    stringstream ss(line);
    int x;
    while (ss >> x) {
        cout << x << " ";
    }
    cout << '\n';
}
```

---

## ۱۰. نکات ریز و هشدارها (جمع‌بندی)

* پس از استفاده از `cin >>` و قبل از `getline` مراقب newline باقیمانده باشید (`cin.ignore()` یا `ws`).
* برای خواندن شامل فضاها از `getline` استفاده کنید.
* وضعیت stream را بررسی کنید (`fail()`، `eof()`)، و در صورت رخداد خطا آن را با `clear()` بازگردانید.
* در برنامه‌هایی با ورودی/خروجی زیاد از `sync_with_stdio(false)` و `cin.tie(nullptr)` استفاده کنید.

---

## ۱۱. تمرین‌های پیشنهادی

1. برنامه‌ای بنویس که یک خط حاوی اعداد جداشده با فاصله را بگیرد و مجموع آن‌ها را چاپ کند (از `stringstream` استفاده کن).
2. برنامه‌ای بنویس که نام کامل کاربر (شامل فاصله) را بگیرد و آن را چاپ کند. مراقب `getline` بعد از `cin >>` باش.
3. برنامه‌ای بنویس که بافر ورودی را عمداً خراب کند (مثلاً وارد کردن متن به‌جای عدد) و سپس با استفاده از `cin.clear()` و `cin.ignore()` آن را بازیابی کند.

---

## ۱۲. سوالات تستی (۵ سؤال)

**سؤال ۱:** وقتی از `cin >> x;` استفاده می‌کنیم و کاربر متنی غیرعددی وارد کند، چه اتفاقی می‌افتد؟

A) مقدار پیش‌فرض صفر در x قرار می‌گیرد و برنامه ادامه می‌دهد.

B) `cin.fail()` true می‌شود و stream در حالت خطا می‌ماند تا زمانی که `clear()` صدا زده شود.

C) برنامه بلافاصله کرش می‌کند.

D) `cin` به‌صورت خودکار خطا را نادیده می‌گیرد و به خواندن بعدی می‌پردازد.

**سؤال ۲:** کدام روش برای خواندن یک خط کامل که شامل فاصله‌هاست صحیح است؟

A) `cin >> line;`

B) `getline(cin, line);`

C) `cin.getline(line);` (بدون پارامترهای مناسب)

D) هیچ‌کدام.

**سؤال ۳:** چه چیزی `ios::sync_with_stdio(false);` انجام می‌دهد؟

A) iostream را با C stdio هماهنگ می‌کند.

B) همگام‌سازی بین iostream و C stdio را قطع می‌کند تا سرعت I/O افزایش یابد.

C) باعث می‌شود printf و cout یکسان رفتار کنند.

D) سطح خطاها را افزایش می‌دهد.

**سؤال ۴:** `std::cerr` چه تفاوتی با `std::cout` دارد؟

A) `cerr` باعث می‌شود متن رنگی چاپ شود.

B) `cerr` معمولاً unbuffered است و پیام‌ها را سریع‌تر flush می‌کند (برای پیام‌های خطا مناسب است).

C) `cerr` برای ورودی استفاده می‌شود.

D) هیچ تفاوتی وجود ندارد.

**سؤال ۵:** چه زمانی باید از `cin.ignore(numeric_limits<streamsize>::max(), '\n');` استفاده کرد؟

A) برای پاک کردن بافر تا پایان خط وقتی می‌خواهیم سپس از `getline` استفاده کنیم.

B) برای متوقف کردن برنامه.

C) برای تبدیل متن به عدد.

D) هیچ‌وقت.

---

## پاسخ‌ها

1 — B
2 — B
3 — B
4 — B
5 — A

---

**پایان فصل ۰۳ — نسخهٔ Markdown آماده و ذخیره شد.**
