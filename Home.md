#include <stdio.h>
#include <iostream>
#include <string>
#include <cmath>
#include <conio.h>

using namespace std;

enum COLOR { BLACK = 0, RED, GREEN, YELLOW, BLUE, MAGENTA, CYAN, WHITE };
enum STYLE_FONT { RESET = 0, BRIGHT, DIM, UNDERLINE, BLINK, REVERSE = 7, HIDDEN = 8 };

void textcolor(int attr, int fg, int bg);

int main() {
    for (int i = 0; i <= 8; i++)
    {
        textcolor(i, GREEN, YELLOW);
        cout << "yyyyyyyyyy" << endl;
    }
    textcolor(HIDDEN, GREEN, YELLOW);
    cout << "yyyyyyyyyy" << endl;
    textcolor(RESET, BLACK, BLACK);
    return 0;
}

void textcolor(int attr, int fg, int bg) {
    char command[13];
    sprintf_s(command, "%c[%d;%d;%dm", 0x1B, attr, fg + 30, bg + 40);
    printf_s("%s", command);
}