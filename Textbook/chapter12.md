# فصل ۱۲ — namespaceها و کتابخانه‌های استاندارد

**هدف فصل:**

* آشنایی با مفهوم namespace و دلیل استفاده از آن.
* یادگیری نحوهٔ تعریف و استفاده از namespaceها.
* شناخت namespace استاندارد `std` و کتابخانه‌های پرکاربرد.
* استفاده از unnamed namespace برای محدودسازی حوزهٔ دید.

---

## ۱. چرا namespace؟

* در برنامه‌های بزرگ احتمال برخورد نام‌ها (name collision) وجود دارد.
* برای جلوگیری از تداخل نام‌ها، C++ مفهوم namespace را معرفی می‌کند.

---

## ۲. تعریف و استفاده از namespace

**تعریف:**

```cpp
namespace MySpace {
    int x = 10;
    void show() { cout << "x = " << x << endl; }
}
```

**استفاده:**

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << MySpace::x << endl;
    MySpace::show();
}
```

* می‌توان از `using namespace` برای کوتاه‌کردن نوشتار استفاده کرد، اما در پروژه‌های بزرگ بهتر است به صورت کامل (`MySpace::x`) استفاده شود.

---

## ۳. namespace استاندارد `std`

* بیشتر توابع و کلاس‌های استاندارد C++ در فضای نام `std` تعریف شده‌اند.
* مثال‌ها: `std::cout`, `std::cin`, `std::string`, `std::vector`.

**مثال:**

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string name = "Ali";
    cout << "سلام " << name << endl;
}
```

---

## ۴. باز بودن namespaceها

* یک namespace می‌تواند در چندین فایل گسترش یابد.
* می‌توان به یک namespace موجود اعضای جدید اضافه کرد.

**مثال:**

```cpp
namespace A { int a = 1; }
namespace A { int b = 2; }

int main() {
    cout << A::a + A::b;
}
```

---

## ۵. unnamed namespace

* اگر می‌خواهی اعضا فقط در همان فایل قابل‌دسترس باشند، از unnamed namespace استفاده کن.

**مثال:**

```cpp
namespace {
    int hidden = 100;
}

int main() {
    cout << hidden;
}
```

---

## ۶. کتابخانه‌های استاندارد پرکاربرد

* `<iostream>` → ورودی/خروجی استاندارد.
* `<string>` → رشته‌ها.
* `<vector>` → آرایهٔ پویا.
* `<map>` → نگاشت کلید-مقدار.
* `<cmath>` → توابع ریاضی.
* `<algorithm>` → الگوریتم‌هایی مانند sort، find.

**مثال:**

```cpp
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main() {
    vector<int> v = {3, 1, 4};
    sort(v.begin(), v.end());
    for (int x : v) cout << x << " ";
}
```

---

## ۷. نکات مهم

* استفادهٔ بیش از حد از `using namespace std;` در پروژه‌های بزرگ ممکن است باعث تداخل نام‌ها شود.
* برای جلوگیری از خطاهای linkage بهتر است متغیرهای global در unnamed namespace یا static تعریف شوند.
* کتابخانه‌های استاندارد C++ بسیار گسترده‌اند و بهتر است فقط headerهای لازم را ضمیمه کنی.

---

## ۸. تمرین‌ها

1. یک namespace شخصی بساز که شامل متغیر و تابع خاص خود باشد و از آن در main استفاده کن.
2. برنامه‌ای بنویس که از `std::vector` برای ذخیرهٔ نمرات استفاده کند و میانگین حساب کند.
3. برنامه‌ای بنویس که با استفاده از `std::map` نام دانشجو و نمره‌اش را ذخیره و چاپ کند.
4. با استفاده از unnamed namespace متغیری تعریف کن و آن را چاپ کن.
5. مثالی از افزودن عضو جدید به namespace موجود بنویس.

---

## ۹. سوالات تستی (۵ سؤال)

**سؤال ۱:** چرا از namespace استفاده می‌کنیم؟

A) برای افزایش سرعت برنامه.

B) برای جلوگیری از تداخل نام‌ها.

C) برای کاهش حجم فایل اجرایی.

D) برای تعریف کلاس‌ها.

**سؤال ۲:** پیش‌فرض اعضای struct چه سطح دسترسی دارند؟

A) private

B) public

C) protected

D) هیچکدام

**سؤال ۳:** کدام عبارت درست است؟

A) همهٔ توابع استاندارد در global namespace تعریف شده‌اند.

B) بیشتر توابع استاندارد در namespace std قرار دارند.

C) namespace فقط در C++17 معرفی شده است.

D) unnamed namespace همان global است.

**سؤال ۴:** کدام کتابخانه برای کار با بردار (vector) استفاده می‌شود؟

A) <map>

B) <vector>

C) <array>

D) <algorithm>

**سؤال ۵:** خروجی کد زیر چیست؟

```cpp
namespace A { int x = 1; }
namespace A { int y = 2; }
int main() { cout << A::x + A::y; }
```

A) 1

B) 2

C) 3

D) خطا

---

## پاسخ‌ها

1 — B
2 — B
3 — B
4 — B
5 — C

---

**پایان فصل ۱۲ — نسخهٔ Markdown آماده و ذخیره شد.**
