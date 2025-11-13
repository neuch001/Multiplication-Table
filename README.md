#include <iostream>
#include <Windows.h>
#include <string>
using namespace std;

int main() {
    setlocale(LC_ALL, "ru");
    string text;

    cout << "Введите строку: ";
    getline(cin, text);

    cout << "Количество символов: " << text.length() << endl;
    return 0;
}
