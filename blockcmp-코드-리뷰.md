## 🧑‍💻 담당자
- 이름: 박도현  

---

## 📄 Wiki 3: `blockcmp 코드 리뷰`

```markdown
### 🔍 blockcmp 코드 리뷰

> 구현된 `blockcmp()` 함수의 구조와 출력 결과를 검토하는 단계

---

### ✅ 리뷰 포인트

- [x] `stat()` 호출 위치와 변수 저장 확인
- [x] 비교 대상이 `st_blocks`가 맞는지 확인
- [x] 출력 메시지가 과제 요구 사항과 일치하는가
- [x] 예외 상황 (동일한 블록 수 등) 고려 여부
- [x] 결과 화면 캡처 포함 여부

---

### 📷 결과 캡처 예시

```bash
$ ls -s
8 text1
4 text2

$ ./main
block compare
text1 is bigger
