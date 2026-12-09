## EXP-3 : HILL CIPHER

## Name : Yogesh D
## Register NO : 212224040371

 
## AIM :
To write a C program to implement the hill cipher substitution techniques.


## ALGORITHM:

### STEP-1: Read the plain text and key from the user. 
### STEP-2: Split the plain text into groups of length three. 
### STEP-3: Arrange the keyword in a 3*3 matrix.
### STEP-4: Multiply the two matrices to obtain the cipher text of length three.
### STEP-5: Combine all these groups to get the complete cipher text.

## PROGRAM :
```c
#include <stdio.h>
#include <string.h>

int main()
{
    char key[30], text[100], a[5][5];
    int used[26] = {0}, i, j, k = 0;

    printf("Enter Key: ");
    scanf("%s", key);

    printf("Enter Plain Text: ");
    scanf(" %[^\n]", text);

    // Convert to lowercase
    for(i = 0; key[i]; i++)
        if(key[i] >= 'A' && key[i] <= 'Z')
            key[i] += 32;

    for(i = 0; text[i]; i++)
    {
        if(text[i] >= 'A' && text[i] <= 'Z')
            text[i] += 32;
    }

    // Create 5x5 key matrix
    for(i = 0; i < strlen(key) + 26; i++)
    {
        char ch = (i < strlen(key)) ? key[i] : 'a' + i - strlen(key);

        if(ch == 'j') ch = 'i';

        if(ch >= 'a' && ch <= 'z' && !used[ch-'a'])
        {
            a[k/5][k%5] = ch;
            used[ch-'a'] = 1;
            k++;
        }
    }

    // Remove spaces
    j = 0;
    for(i = 0; text[i]; i++)
        if(text[i] != ' ')
            text[j++] = text[i];

    text[j] = '\0';

    // Replace j with i
    for(i = 0; i < j; i++)
        if(text[i] == 'j')
            text[i] = 'i';

    // Add z if odd length
    if(j % 2 != 0)
        text[j++] = 'z';

    text[j] = '\0';

    // Encryption
    for(i = 0; i < j; i += 2)
    {
        int r1, c1, r2, c2;

        for(k = 0; k < 25; k++)
        {
            if(a[k/5][k%5] == text[i])
                r1 = k/5, c1 = k%5;

            if(a[k/5][k%5] == text[i+1])
                r2 = k/5, c2 = k%5;
        }

        if(r1 == r2)
        {
            text[i] = a[r1][(c1+1)%5];
            text[i+1] = a[r2][(c2+1)%5];
        }
        else if(c1 == c2)
        {
            text[i] = a[(r1+1)%5][c1];
            text[i+1] = a[(r2+1)%5][c2];
        }
        else
        {
            text[i] = a[r1][c2];
            text[i+1] = a[r2][c1];
        }
    }

    printf("Cipher Text: %s\n", text);

    return 0;
}
```

## OUTPUT : 

<img width="725" height="363" alt="Screenshot 2026-10-28 114819" src="https://github.com/user-attachments/assets/a7feb141-2dda-4e62-b3e8-e24698a94338" />


## RESULT :
Thus the implementation of ceasar cipher had been executed successfully.

