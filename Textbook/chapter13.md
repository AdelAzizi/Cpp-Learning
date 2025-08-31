# فصل ۱۳ — قالب‌ها (Templates) در C++

**هدف فصل:**

* آشنایی با مفهوم قالب‌ها برای نوشتن کدهای عمومی‌تر.
* یادگیری تعریف و استفاده از templateهای تابع و کلاس.
* شناخت مزایا و کاربردها در برنامه‌نویسی عمومی (Generic Programming).

---

## ۱. مقدمه

قالب‌ها (Templates) در C++ ابزاری برای نوشتن کد عمومی هستند که می‌توانند با انواع مختلف داده کار کنند.

مزایا:

* حذف تکرار کد.
* افزایش انعطاف‌پذیری.
* استفاده در کتابخانه‌های استاندارد مانند STL.

---

## ۲. قالب تابع (Function Template)

**تعریف:**

```cpp
#include <iostream>
using namespace std;

template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add<int>(3, 4) << endl;     // خروجی: 7
    cout << add<double>(2.5, 3.1) << endl; // خروجی: 5.6
}
```

* `template <typename T>` مشخص می‌کند که T یک نوع دادهٔ عمومی است.
* در هنگام فراخوانی، نوع داده مشخص می‌شود.

---

## ۳. قالب کلاس (Class Template)

**تعریف:**

```cpp
#include <iostream>
using namespace std;

template <class T>
class Box {
private:
    T value;
public:
    Box(T v) : value(v) {}
    void show() { cout << value << endl; }
};

int main() {
    Box<int> b1(10);
    Box<string> b2("سلام");
    b1.show();
    b2.show();
}
```

* کلاس `Box` می‌تواند با انواع مختلف داده ساخته شود.

---

## ۴. پارامترهای غیرنوعی در قالب‌ها

قالب‌ها می‌توانند پارامترهایی غیر از نوع (مثل مقدار ثابت) هم بگیرند.

**مثال:**

```cpp
template <class T, int size>
class Array {
private:
    T data[size];
public:
    void set(int index, T value) { data[index] = value; }
    T get(int index) { return data[index]; }
};

int main() {
    Array<int, 5> arr;
    arr.set(0, 42);
    cout << arr.get(0);
}
```

---

## ۵. قالب‌های چندگانه (Multiple Templates)

**مثال:**

```cpp
template <class T1, class T2>
class Pair {
public:
    T1 first;
    T2 second;
    Pair(T1 f, T2 s) : first(f), second(s) {}
};

int main() {
    Pair<string, int> p("Ali", 20);
    cout << p.first << ", " << p.second;
}
```

---

## ۶. تخصصی‌سازی قالب‌ها (Template Specialization)

گاهی لازم است نسخهٔ خاصی از یک template برای نوع خاصی نوشته شود.

**مثال:**

```cpp
template <class T>
class Printer {
public:
    void print(T data) { cout << data << endl; }
};

// تخصصی‌سازی برای char*
template <>
class Printer<char*> {
public:
    void print(char* data) { cout << "رشته: " << data << endl; }
};

int main() {
    Printer<int> p1;
    p1.print(100);

    Printer<char*> p2;
    p2.print("سلام");
}
```

---

## ۷. کاربرد قالب‌ها

* پیاده‌سازی ساختارهای دادهٔ عمومی (مثل لیست، پشته، صف).
* پیاده‌سازی الگوریتم‌های عمومی (مثل sort).
* استفاده در **STL (Standard Template Library)**.

---

## ۸. نکات مهم

* در فایل‌های جداگانه معمولاً تعریف templateها در header قرار می‌گیرد (به دلیل نیاز به دیدن کد توسط کامپایلر).
* استفادهٔ نادرست می‌تواند منجر به خطاهای پیچیدهٔ زمان کامپایل شود.
* تخصصی‌سازی ابزار قدرتمندی برای کنترل رفتار خاص است.

---

## ۹. تمرین‌ها

1. یک تابع template بنویس که مقدار بزرگ‌تر بین دو ورودی را برگرداند.
2. کلاس template بنویس که یک آرایهٔ ساده را مدیریت کند (set, get).
3. یک Pair از نوع‌های مختلف بساز و مقدار آن‌ها را چاپ کن.
4. یک template خاص‌سازی‌شده برای نوع `double` بنویس که مقدار را با دقت ۲ رقم اعشار چاپ کند.
5. برنامه‌ای بنویس که از قالب برای پیاده‌سازی stack ساده استفاده کند.

---

## ۱۰. سوالات تستی (۵ سؤال)

**سؤال ۱:** مزیت اصلی استفاده از template چیست؟

A) افزایش سرعت برنامه.

B) جلوگیری از تکرار کد.

C) کاهش حجم حافظه.

D) کاهش خطاهای زمان اجرا.

**سؤال ۲:** کدام نحو برای تعریف template صحیح است؟

A) `template <typename T>`

B) `template <class T>`

C) هر دو A و B

D) هیچکدام

**سؤال ۳:** در کدام بخش معمولاً کد template قرار می‌گیرد؟

A) فایل cpp

B) فایل header

C) فایل object

D) هیچکدام

**سؤال ۴:** چه چیزی specialization (تخصصی‌سازی) را توصیف می‌کند؟

A) نوشتن نسخهٔ خاصی از یک template برای نوع خاص.

B) افزایش سرعت اجرای template.

C) جلوگیری از استفادهٔ نادرست.

D) هیچکدام.

**سؤال ۵:** خروجی کد زیر چیست؟

```cpp
template <class T>
T square(T x) { return x * x; }
int main() { cout << square(3.0); }
```

A) 6

B) 9

C) 3

D) خطا

---

## پاسخ‌ها

1 — B
2 — C
3 — B
4 — A
5 — B

---

**پایان فصل ۱۳ — نسخهٔ Markdown آماده و ذخیره شد.**
