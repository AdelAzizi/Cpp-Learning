# فصل ۱۰ — مفاهیم شیءگرایی (OOP)

**هدف فصل:**

* آشنایی با شی‌ءگرایی در C++ و اهمیت آن.
* یادگیری تعریف کلاس و ایجاد شیء.
* درک سازنده‌ها (constructors) و مخرب‌ها (destructors).
* آشنایی با ویژگی‌های اصلی OOP: کپسوله‌سازی، انتزاع، وراثت، چندریختی.
* شناخت friend functions و تفاوت struct و class.

---

## ۱. مقدمه

برنامه‌نویسی شی‌ءگرا (OOP) روشی است که در آن کد به صورت اشیاء (objects) مدل‌سازی می‌شود. هر شیء شامل داده (خصوصیات) و توابع (رفتارها) است.

مزایای OOP:

* سازمان‌دهی بهتر کد.
* قابلیت استفادهٔ مجدد.
* توسعه و نگهداری آسان‌تر.

---

## ۲. تعریف کلاس و ایجاد شیء

ساختار پایهٔ کلاس:

```cpp
class ClassName {
public:
    // خصوصیات (attributes)
    int value;

    // متدها (methods)
    void show() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    ClassName obj;   // ایجاد شیء
    obj.value = 10;
    obj.show();
}
```

---

## ۳. سازنده‌ها (Constructors) و مخرب‌ها (Destructors)

* **Constructor:** تابع خاصی که هنگام ایجاد شیء صدا زده می‌شود.
* **Destructor:** تابعی که هنگام از بین رفتن شیء فراخوانی می‌شود.

**مثال:**

```cpp
class Person {
public:
    string name;

    Person(string n) { // constructor
        name = n;
        cout << "ساخته شد: " << name << endl;
    }

    ~Person() { // destructor
        cout << "از بین رفت: " << name << endl;
    }
};

int main() {
    Person p("علی");
}
```

---

## ۴. کپسوله‌سازی (Encapsulation)

* مخفی کردن داده‌ها و فقط ارائهٔ دسترسی از طریق متدهای کنترل‌شده.
* استفاده از `private` برای محافظت از داده‌ها.

**مثال:**

```cpp
class BankAccount {
private:
    double balance;

public:
    BankAccount(double b) : balance(b) {}

    void deposit(double amount) { balance += amount; }
    double getBalance() const { return balance; }
};
```

---

## ۵. انتزاع (Abstraction)

* تمرکز بر روی «چه کاری انجام می‌شود» و نه «چگونه انجام می‌شود».
* با استفاده از کلاس‌ها و متدهای public پیاده‌سازی داخلی پنهان می‌ماند.

---

## ۶. وراثت (Inheritance)

* کلاسی می‌تواند خصوصیات و متدهای کلاس دیگر را به ارث ببرد.

**مثال:**

```cpp
class Animal {
public:
    void eat() { cout << "خوردن..." << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "هاپ!" << endl; }
};

int main() {
    Dog d;
    d.eat();
    d.bark();
}
```

---

## ۷. چندریختی (Polymorphism)

* توانایی استفاده از یک رابط برای انواع مختلف.
* در C++ با توابع مجازی (virtual) پیاده‌سازی می‌شود.

**مثال:**

```cpp
class Animal {
public:
    virtual void sound() { cout << "صدا..." << endl; }
};

class Cat : public Animal {
public:
    void sound() override { cout << "میو" << endl; }
};

int main() {
    Animal* a = new Cat();
    a->sound(); // خروجی: میو
    delete a;
}
```

---

## ۸. friend functions

* توابعی که می‌توانند به اعضای private یک کلاس دسترسی داشته باشند.

**مثال:**

```cpp
class Box {
private:
    int width;

public:
    Box(int w) : width(w) {}
    friend void printWidth(Box b);
};

void printWidth(Box b) {
    cout << "عرض: " << b.width << endl;
}
```

---

## ۹. تفاوت struct و class

* در `struct` اعضا به طور پیش‌فرض **public** هستند.
* در `class` اعضا به طور پیش‌فرض **private** هستند.

**مثال:**

```cpp
struct S {
    int x; // پیش‌فرض public
};

class C {
    int x; // پیش‌فرض private
};
```

---

## ۱۰. نکات مهم

* همیشه destructor مجازی در کلاس‌های پایه‌ای با وراثت توصیه می‌شود.
* استفاده از encapsulation و abstraction باعث کدی امن‌تر و تمیزتر می‌شود.
* polymorphism به انعطاف کد کمک می‌کند.

---

## ۱۱. تمرین‌ها

1. کلاسی برای «دانشجو» تعریف کن با خصوصیات نام و سن و متدی برای نمایش آن‌ها.
2. کلاسی «کارمند» با متدی برای محاسبهٔ حقوق طراحی کن و یک کلاس فرزند «مدیر» بساز که حقوق بیشتری داشته باشد.
3. کلاس حیوان بساز و متد sound را virtual کن؛ سپس برای حیوانات مختلف override کن.
4. کلاس حساب بانکی بساز که فقط از طریق متد deposit و getBalance بتوان به موجودی دسترسی داشت.
5. یک کلاس Box بساز و با استفاده از friend function مقدار private آن را چاپ کن.

---

## ۱۲. سوالات تستی (۵ سؤال)

**سؤال ۱:** تفاوت پیش‌فرض struct و class چیست؟

A) struct پیش‌فرض public است، class پیش‌فرض private.

B) struct پیش‌فرض private است، class پیش‌فرض public.

C) struct و class هیچ تفاوتی ندارند.

D) struct فقط در C وجود دارد.

**سؤال ۲:** کدام مورد دربارهٔ constructor درست است؟

A) فقط یک بار در طول برنامه فراخوانی می‌شود.

B) هنگام ساخت شیء به طور خودکار اجرا می‌شود.

C) باید حتماً مقدار بازگشتی داشته باشد.

D) نمی‌تواند پارامتر بگیرد.

**سؤال ۳:** برای پیاده‌سازی چندریختی از چه چیزی استفاده می‌کنیم؟

A) متغیرهای global

B) virtual functions

C) inline functions

D) friend functions

**سؤال ۴:** چرا destructor مجازی در کلاس پایه توصیه می‌شود؟

A) برای جلوگیری از خطا هنگام حذف اشیاء از طریق pointer به کلاس پایه.

B) برای سریع‌تر شدن کد.

C) چون کامپایلر نیاز دارد.

D) هیچکدام.

**سؤال ۵:** خروجی کد زیر چیست؟

```cpp
class A {
public:
    virtual void f() { cout << "A"; }
};
class B : public A {
public:
    void f() override { cout << "B"; }
};
int main() {
    A* obj = new B();
    obj->f();
    delete obj;
}
```

A) A

B) B

C) خطای کامپایل

D) هیچ خروجی ندارد

---

## پاسخ‌ها

1 — A
2 — B
3 — B
4 — A
5 — B

---

**پایان فصل ۱۰ — نسخهٔ Markdown آماده و ذخیره شد.**
