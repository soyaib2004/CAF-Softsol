# CAF-Softsol

#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>

char* standardize(const char* name) {
    if (!name || !*name) return strdup("");

    char* result = strdup(name);
    for (char* p = result; *p; p++) *p = tolower(*p);

    char* repl[][2] = {{"softsol", "SoftSol"}, {"solution", "SoftSol"}, {"india pvt limited", "India Pvt Ltd."}};
    for (int i = 0; i < 3; i++) {
        char* pos = strstr(result, repl[i][0]);
        if (pos) strcpy(pos, repl[i][1]);
    }

    int cap = 1;
    for (char* p = result; *p; p++) {
        if (cap) *p = toupper(*p);
        cap = (*p == ' ');
    }

    return result;
}

int main() {
    const char* tests[] = {"CAF softsol", "CAF solution", "CAF softSolution India Pvt Limited", "", NULL};
    for (int i = 0; tests[i]; i++) {
        char* r = standardize(tests[i]);
        printf("%s -> %s\n", tests[i], r);
        free(r);
    }
    return 0;
}
