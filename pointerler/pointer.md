# C++ Pointerlar (İşaretçiler)

## Nerede karşılaştım?
C++ ile bellek adresleri ve fonksiyonlara referansla değer gönderme konularını çalışırken karşılaştım.

## Ne öğrendim?
Pointerların bir değişkenin değerini değil, bellekteki adresini tuttuğunu; `&` operatörünün adres aldığını, `*` operatörünün ise o adresteki değere ulaştığını öğrendim.

## Örnek
```cpp
#include <iostream>

int main() {
    int sayi = 42;
    int* ptr = &sayi;
    std::cout << "Adres: " << ptr << ", Deger: " << *ptr << std::endl;
    return 0;
}
```

## Kaynak
[cppreference - Pointer declaration](https://en.cppreference.com/w/cpp/language/pointer)
