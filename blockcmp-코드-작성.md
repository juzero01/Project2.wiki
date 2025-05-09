## 🧑‍💻 담당자
- 이름: 박도현  
- GitHub ID: `0206pdh`

---

## 📘 Wiki 2: `blockcmp 코드 작성`

### 🛠️ 기능 개요
`text1`과 `text2` 파일의 블록 수(`st_blocks`)를 비교하여 어느 쪽이 더 많은 디스크 블록을 사용하는지 출력하는 함수입니다.

---

### 🧪 함수 상세

```c
void blockcmp() {
    if (stat1.st_blocks > stat2.st_blocks)
        printf("block compare\ntext1 is bigger\n\n");
    else if (stat1.st_blocks < stat2.st_blocks)
        printf("block compare\ntext2 is bigger\n\n");
    else
        printf("block compare\nsizes are equal\n\n");
}
