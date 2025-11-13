#include <iostream>
#include <windows.h>
using namespace std;

int main() {
    setlocale(LC_ALL, "ru");

    int n;
    cout << "Введите число: ";
    cin >> n;

    cout << "Таблица умножения для " << n << ":\n";
    for (int i = 1; i <= 10; i++) {
        cout << n << " x " << i << " = " << n * i << endl;
    }

    return 0;
}
