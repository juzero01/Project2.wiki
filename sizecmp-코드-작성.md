## 👤 담당자  
- 이름: 박도현  

---

## 📘 sizecmp 코드 작성  
`text1`과 `text2` 파일의 크기(`st_size`)를 비교하여 어느 쪽이 더 큰지 출력하는 함수입니다.

---

## 📌 함수 상세  

```c
void sizecmp() {
    if (stat1.st_size > stat2.st_size)
        printf("size compare\ntext1 is bigger\n\n");
    else if (stat1.st_size < stat2.st_size)
        printf("size compare\ntext2 is bigger\n\n");
    else
        printf("size compare\nsizes are equal\n\n");
}
