C언어의 주요 문법을 간략하게 정리해 드리겠습니다.

### 1. **기본 구조**
C언어 프로그램은 기본적으로 `main()` 함수에서 시작합니다.

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");  // 출력문
    return 0;  // 프로그램 종료
}
```

### 2. **변수와 데이터 타입**
C언어에서 변수는 반드시 선언 후 사용해야 하며, 변수에 사용할 수 있는 기본적인 데이터 타입은 다음과 같습니다:

- `int`: 정수형
- `float`: 실수형 (단정도)
- `double`: 실수형 (배정도)
- `char`: 문자형

예시:
```c
int a = 10;        // 정수형 변수 선언 및 초기화
float b = 3.14;    // 실수형 변수 선언
char c = 'A';      // 문자형 변수 선언
```

### 3. **입출력**
- **출력**: `printf()` 함수 사용
- **입력**: `scanf()` 함수 사용

```c
#include <stdio.h>

int main() {
    int age;
    printf("Enter your age: ");
    scanf("%d", &age);   // 사용자로부터 정수 입력 받기
    printf("You are %d years old.\n", age);  // 출력
    return 0;
}
```

### 4. **연산자**
C언어에서 사용할 수 있는 기본적인 연산자는 다음과 같습니다:

- 산술 연산자: `+`, `-`, `*`, `/`, `%`
- 관계 연산자: `==`, `!=`, `<`, `>`, `<=`, `>=`
- 논리 연산자: `&&`, `||`, `!`
- 대입 연산자: `=`, `+=`, `-=`, `*=`, `/=`

### 5. **제어문**

#### 조건문
- `if`, `else`, `else if`를 사용하여 조건에 따라 분기

```c
int a = 10;
if (a > 5) {
    printf("a is greater than 5\n");
} else {
    printf("a is less than or equal to 5\n");
}
```

#### 반복문
- `for`, `while`, `do while`을 사용하여 반복 처리

```c
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("i = %d\n", i);
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("i = %d\n", i);
    i++;
}

// do-while문 예시
int i = 0;
do {
    printf("i = %d\n", i);
    i++;
} while (i < 5);
```

### 6. **배열**
배열은 동일한 데이터 타입의 여러 값을 저장할 수 있는 자료형입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 배열 선언 및 초기화
printf("%d\n", arr[0]);        // 배열의 첫 번째 요소 출력
```

### 7. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력
```

### 8. **함수**
함수는 특정 작업을 수행하는 코드 블록입니다.

```c
#include <stdio.h>

int add(int x, int y) {
    return x + y;
}

int main() {
    int result = add(3, 4);  // add 함수 호출
    printf("Sum: %d\n", result);
    return 0;
}
```

### 9. **구조체 (struct)**
구조체는 여러 다른 데이터 타입을 하나로 묶을 수 있는 자료형입니다.

```c
struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p1 = {"John", 25};  // 구조체 변수 선언
    printf("Name: %s, Age: %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **메모리 할당**
동적으로 메모리를 할당하는 함수들:
- `malloc()`, `calloc()`, `realloc()`, `free()`

```c
int *ptr = (int *)malloc(sizeof(int) * 5);  // 메모리 동적 할당
if (ptr != NULL) {
    ptr[0] = 10;
    free(ptr);  // 동적 메모리 해제
}
```

### 11. **주석**
- 한 줄 주석: `//` 뒤에 주석 작성
- 여러 줄 주석: `/*`로 시작하고 `*/`로 끝남

```c
// 이것은 한 줄 주석입니다.

/*
   이것은
   여러 줄 주석입니다.
*/
```

### 12. **파일 입출력**
파일을 읽고 쓸 수 있는 함수들:
- `fopen()`, `fclose()`, `fprintf()`, `fscanf()`, `fread()`, `fwrite()`

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("test.txt", "w");  // 파일 열기
    if (file != NULL) {
        fprintf(file, "Hello, File!\n");  // 파일에 쓰기
        fclose(file);  // 파일 닫기
    }
    return 0;
}
```

### 결론
C언어는 구조가 단순하고 강력한 언어로, 위에서 언급한 기본적인 문법들을 익히면 다양한 프로그램을 작성할 수 있습니다. 실습을 통해 문법을 익히고 활용하는 것이 중요합니다!