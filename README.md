# Lab_20_dz
Домашняя работа к лабораторной работе №20

# Условия задачи
Все гласные (i, o, a, e, y, u) заменить цифрами

# Блоксхема
<img width="792" height="1910" alt="flowchart_1768196517134" src="https://github.com/user-attachments/assets/0d2259c1-14c4-47db-9334-8a0f13a7a203" />

# Реализация программы
```
#include <stdio.h>
#include <locale.h>

int is_vowel(char c) {
    return c == 'a' || c == 'e' || c == 'i' ||
           c == 'o' || c == 'u' || c == 'y' ||
           c == 'A' || c == 'E' || c == 'I' ||
           c == 'O' || c == 'U' || c == 'Y';
}

int main() {
    setlocale(LC_ALL, "RUS");

    FILE *f = fopen("winter.txt", "r");
    if (f == NULL) {
        printf("Не удалось открыть файл\n");
        return 1;
    }

    char line[256];

    while (fgets(line, sizeof(line), f)) {
        for (int i = 0; line[i] != '\0'; i++) {
            if (is_vowel(line[i])) {
                line[i] = '1';
            }
        }
        printf("%s", line);
    }

    fclose(f);
    return 0;
}
```
<img width="150" height="184" alt="image" src="https://github.com/user-attachments/assets/524c6655-f615-41ec-a680-4101f6741998" />

