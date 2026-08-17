#include <stdio.h>
#include <string.h>
#include <ctype.h>

int isKeyword(char word[])
{
    char keywords[][20] = {
        "int", "return", "if", "else", "for", "while",
        "do", "break", "continue", "char", "float",
        "double", "void", "switch", "case", "default"
    };

    int n = sizeof(keywords) / sizeof(keywords[0]);

    for (int i = 0; i < n; i++)
    {
        if (strcmp(word, keywords[i]) == 0)
            return 1;
    }

    return 0;
}

int isOperator(char ch)
{
    return ch == '+' || ch == '-' || ch == '*' ||
           ch == '/' || ch == '%' || ch == '=' ||
           ch == '<' || ch == '>' || ch == '!';
}

int isSeparator(char ch)
{
    return ch == '(' || ch == ')' || ch == '{' ||
           ch == '}' || ch == '[' || ch == ']' ||
           ch == ';' || ch == ',';
}

int main()
{
    FILE *fp;
    char filename[100];
    char ch, next;
    char word[100];

    int keywords = 0;
    int identifiers = 0;
    int operators = 0;
    int constants = 0;
    int separators = 0;
    int comments = 0;
    int literals = 0;

    printf("Enter source code file name: ");
    scanf("%s", filename);

    fp = fopen(filename, "r");

    if (fp == NULL)
    {
        printf("File cannot be opened.\n");
        return 1;
    }

    printf("\n%-20s %s\n", "TOKEN", "TOKEN TYPE");
    printf("----------------------------------------\n");

    while ((ch = fgetc(fp)) != EOF)
    {
        /* Ignore spaces */
        if (isspace(ch))
            continue;

        /* Comments */
        if (ch == '/')
        {
            next = fgetc(fp);

            if (next == '/')
            {
                char comment[200];
                int i = 0;

                comment[i++] = '/';
                comment[i++] = '/';

                while ((ch = fgetc(fp)) != EOF && ch != '\n')
                    comment[i++] = ch;

                comment[i] = '\0';

                comments++;

                printf("%-20s Comment\n", comment);
            }
            else
            {
                operators++;
                printf("%-20s Operator\n", "/");

                if (next != EOF)
                    ungetc(next, fp);
            }

            continue;
        }

        /* Identifier or Keyword */
        if (isalpha(ch) || ch == '_')
        {
            int i = 0;

            word[i++] = ch;

            while ((ch = fgetc(fp)) != EOF &&
                   (isalnum(ch) || ch == '_'))
            {
                word[i++] = ch;
            }

            word[i] = '\0';

            if (isKeyword(word))
            {
                keywords++;
                printf("%-20s Keyword\n", word);
            }
            else
            {
                identifiers++;
                printf("%-20s Identifier\n", word);
            }

            if (ch != EOF)
                ungetc(ch, fp);

            continue;
        }

        /* Constants */
        if (isdigit(ch))
        {
            int i = 0;

            word[i++] = ch;

            while ((ch = fgetc(fp)) != EOF && isdigit(ch))
                word[i++] = ch;

            word[i] = '\0';

            constants++;

            printf("%-20s Constant\n", word);

            if (ch != EOF)
                ungetc(ch, fp);

            continue;
        }

        /* String literal */
        if (ch == '"')
        {
            int i = 0;

            word[i++] = ch;

            while ((ch = fgetc(fp)) != EOF)
            {
                word[i++] = ch;

                if (ch == '"')
                    break;
            }

            word[i] = '\0';

            literals++;

            printf("%-20s String Literal\n", word);

            continue;
        }

        /* Operator */
        if (isOperator(ch))
        {
            next = fgetc(fp);

            if ((ch == '=' && next == '=') ||
                (ch == '!' && next == '=') ||
                (ch == '<' && next == '=') ||
                (ch == '>' && next == '=') ||
                (ch == '+' && next == '+') ||
                (ch == '-' && next == '-'))
            {
                printf("%c%c                  Operator\n", ch, next);
            }
            else
            {
                printf("%-20c Operator\n", ch);

                if (next != EOF)
                    ungetc(next, fp);
            }

            operators++;
            continue;
        }

        /* Separator */
        if (isSeparator(ch))
        {
            separators++;

            printf("%-20c Separator\n", ch);

            continue;
        }

        /* Other symbols */
        printf("%-20c Special Symbol\n", ch);
    }

    fclose(fp);

    printf("\n========== TOKEN COUNT ==========\n");
    printf("Keywords        : %d\n", keywords);
    printf("Identifiers     : %d\n", identifiers);
    printf("Operators       : %d\n", operators);
    printf("Constants       : %d\n", constants);
    printf("String Literals : %d\n", literals);
    printf("Separators      : %d\n", separators);
    printf("Comments        : %d\n", comments);

    return 0;
}
