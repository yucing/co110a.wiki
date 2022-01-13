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