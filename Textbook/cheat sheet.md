# مرور سریع شب امتحان — C++

این نسخه خلاصه‌ای فشرده از درسنامهٔ کامل است تا در شب امتحان به‌سرعت مرور کنید.

---

## 📌 مفاهیم پایه

* **C++ زبان کامپایلری و statically typed** → خطاها در زمان کامپایل.
* هر برنامه باید **تابع main** داشته باشد.
* `#include` برای استفاده از کتابخانه‌ها.
* کامنت‌ها: `//` و `/* ... */`.

## 📌 ورودی/خروجی

* `cin` برای ورودی، `cout` برای خروجی، `cerr` برای خطا.
* `endl` یا `\n` برای خط جدید.

## 📌 داده‌ها و عملگرها

* انواع پایه: `int`, `double`, `char`, `bool`.
* عملگرها: ریاضی `+ - * / %`، مقایسه `== != < >`، منطقی `&& || !`.
* `auto` و castها (`static_cast`).

## 📌 متغیرها و Scope

* **Declaration vs Definition**: اعلان فقط معرفی؛ تعریف حافظه رزرو می‌کند.
* Scope: محلی، سراسری، `static`, `thread_local`.
* قانون ODR (One Definition Rule).

## 📌 ثوابت و رفرنس‌ها

* `const`: مقدار ثابت در زمان اجرا.
* `constexpr`: ثابت در زمان کامپایل.
* Reference (`&`) برای ارجاع به متغیر موجود.

## 📌 شرط‌ها و حلقه‌ها

* شرط‌ها: `if`, `switch`.
* حلقه‌ها: `for`, `while`, `do-while`.
* `break`, `continue` برای کنترل جریان.

## 📌 توابع

* تعریف/فراخوانی تابع، پارامتر و بازگشت.
* بازگشتی (recursive).
* Overloading توابع.
* `inline` برای کاهش هزینه فراخوانی.

## 📌 فایل و خطا

* فایل‌ها: `ifstream`, `ofstream`, `fstream`.
* مدیریت خطا: `try`, `catch`, `throw`.
* RAII → بستن خودکار فایل.

## 📌 شیءگرایی (OOP)

* کلاس و شیء، سازنده و مخرب.
* Encapsulation, Inheritance, Polymorphism.
* `friend` برای دسترسی ویژه.
* تفاوت `struct` (public) و `class` (private).

## 📌 اشاره‌گرها و حافظه

* Pointer (`*` و `&`)، تفاوت با reference.
* Stack vs Heap.
* `new` و `delete`.
* Smart pointers: `unique_ptr`, `shared_ptr`.

## 📌 Namespace

* `namespace` برای سازمان‌دهی.
* استاندارد: `std::`.
* unnamed namespace برای scope محدود.

## 📌 Templates

* توابع و کلاس‌های generic.
* Specialization.
* STL مبتنی بر template.

## 📌 Operator Overloading

* بازتعریف عملگرها (`+`, `-`, `*`, `<<`, `>>`).
* محدودیت‌ها: `.` `::` `.*` `sizeof` `typeid`.

---

## ❓ نکات کلیدی امتحانی

* فرق declaration/definition را بلد باش.
* تفاوت reference و pointer.
* `const` vs `constexpr`.
* مفهوم object slicing در وراثت.
* نحوهٔ overload کردن `<<`.

---

## ✅ تمرین سریع

1. کلاسی Fraction با عملگرهای `+ - * /` بساز.
2. برنامه‌ای بازگشتی برای عدد فیبوناچی بنویس.
3. یک فایل متنی بخوان و تعداد خطوطش را چاپ کن.
4. کلاس Point با overload `==` و `<<` پیاده‌سازی کن.

---

## 📝 تست‌های نمونه

1. کدام عملگر overload نمی‌شود؟ → `.`
2. تفاوت اصلی `const` و `constexpr`؟ → const در زمان اجرا ثابت، constexpr در زمان کامپایل.
3. حافظهٔ محلی در کجا ذخیره می‌شود؟ → Stack.
4. برای جلوگیری از memory leak؟ → `delete` یا smart pointers.
5. برای نمایش شیء با `cout` چه عملگری overload می‌شود؟ → `<<`.
