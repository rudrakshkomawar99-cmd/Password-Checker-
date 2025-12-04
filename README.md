# Password-Checker-
#include <stdio.h>

// Compare two passwords
int compare(char a[], char b[]) {
    int i = 0;
    while(a[i] != '\0' || b[i] != '\0') {
        if(a[i] != b[i]) return 0;
        i++;
    }
    return 1;
}

// Copy password
void copy(char src[], char dest[]) {
    int i = 0;
    while(src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';
}

// Length of password
int length(char str[]) {
    int i = 0;
    while(str[i] != '\0') i++;
    return i;
}

// Concatenate passwords
void concat(char a[], char b[], char res[]) {
    int i = 0, j = 0;
    while(a[i] != '\0') { res[i] = a[i]; i++; }
    while(b[j] != '\0') { res[i++] = b[j++]; }
    res[i] = '\0';
}

int main() {
    char pass1[50], pass2[50], copied[50], combined[100];

    printf("Enter Password : "); scanf("%s", pass1);
    printf("Confirm Password : "); scanf("%s", pass2);

    printf(compare(pass1, pass2) ? "Passwords match!\n" : "Passwords do not match.\n");

    copy(pass1, copied);
    printf("Copied Password: %s\n", copied);

    printf("Length of Password : %d\n", length(pass1));

    concat(pass1, pass2, combined);
    printf("Combined Password: %s\n", combined);

    return 0;
}
