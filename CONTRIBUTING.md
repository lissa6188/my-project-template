# 기여 가이드

이 프로젝트에 기여해주시는 것을 환영합니다! 다음 가이드를 따라주세요.

## 시작하기

1. 저장소를 포크합니다
2. 기능 브랜치를 만듭니다 (`git checkout -b feature/AmazingFeature`)
3. 변경사항을 커밋합니다 (`git commit -m 'Add some AmazingFeature'`)
4. 브랜치에 푸시합니다 (`git push origin feature/AmazingFeature`)
5. Pull Request를 생성합니다

## 커밋 메시지 컨벤션

다음 형식을 따라주세요:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type
- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 스타일 변경 (포맷, 세미콜론 등)
- `refactor`: 리팩토링
- `test`: 테스트 추가 또는 수정
- `chore`: 빌드 시스템, 의존성 등의 변경

### Example
```
feat(auth): add login functionality

Implement user authentication with JWT tokens

Closes #123
```

## 코드 스타일

- 들여쓰기는 2칸 또는 4칸을 일관되게 사용하세요
- 변수명은 명확하고 의미있게 작성하세요
- 함수는 단일 책임 원칙을 따르세요
- 주석은 '왜'를 설명하세요, '무엇'이 아니라

## 테스트

- 새로운 기능에는 반드시 테스트를 작성해주세요
- 기존 테스트를 통과해야 합니다
- 테스트 커버리지를 최소 80% 유지하세요

## Pull Request 프로세스

1. README를 업데이트합니다 (필요한 경우)
2. 버전 번호를 업데이트합니다 (CHANGELOG.md에 반영)
3. 최소 1명의 리뷰어의 승인을 받습니다
4. 모든 CI/CD 테스트를 통과해야 합니다

## 문제 보고

버그를 발견했나요? [GitHub Issues](../../issues)에서 버그를 보고해주세요.

문제를 보고할 때 다음을 포함해주세요:
- 버그의 명확한 설명
- 재현 단계
- 예상 동작
- 실제 동작
- 환경 정보 (OS, 브라우저, 버전 등)

## 질문이 있으신가요?

질문이 있으시면 [GitHub Discussions](../../discussions)를 통해 문의해주세요.

---

**감사합니다! 🎉**
