# ALU 一條等式
![](https://github.com/yucing/co110a/blob/master/picture/AB.png)

# memcpy()
```c
// 將source傳到dest
// strcopy 宣告，參考 C語言教學手冊

#include<stdio.h>
#include<string.h>

void strcopy(char *dest, const char *source, size_t size)
{
    char *s = (char*)source; // 取得 source 的位址，將 指標s 指向 source
    char *d = (char*)dest; // 取得 dest 的位址，將 指標d 指向 dest
    for(int i = 0; i<size;i++)
    {
        d[i] = s[i];
    }
}

int main(void)
{
    char source[] = "TestTest!!!";
    char dest[200];
    strcopy(dest, source, strlen(source)+1);
    printf("%s\n",dest);

    return 0;
}
```

# snprintf()
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
void sp(int n)
{
    char str[10];
    int i = 0;
    while(n>0)
    {
        int t = n % 10;
        char ch = t+12592;
        str[0] = ch;
        i++;
        n/=10;
    }
    for(int j=0 ;j<i/2; j++)
    {
        char temp = str[j];
        str[j]=str[strlen(str)-1];
        str[strlen(str)-1]=temp;
    }
    str[i] ='\0';
    printf("%s",str);
}

void p(const char *s, int a, int b)
{
    char ch;
    for(int i = 0 ; i < strlen(s); i++)
    {
        ch = s[i];
        if(ch == '%')
        {
            i++;
            char t = s[i];
            if(t == 'd')
                printf("%d",a/b);
            else if(t == 'c')
                printf("%c",a/b+12592);
            else if(t =='s')
                sp(a/b);
            continue;
        }
        printf("%c",ch);
    }
    putchar('\n');
}

int main(void)
{
    int money = 500;
    printf("\n%-15s %-4d %-10s","Chocolate:", 90,"NT dollars\n");
    printf("%-15s %-4d %-10s","Cake:", 120,"NT dollars\n");
    printf("%-15s %-4d %-10s","Strawberrys:", 250, "NT dollars\n");
    printf("\nI have 500 NT dollars\n");
    p("I can buy %c chocolate", 500, 90);
    p("I can buy %d cakes", 500, 120);
    p("I can buy %s boxes of strawberry", 500, 250);

    return 0;
}
```