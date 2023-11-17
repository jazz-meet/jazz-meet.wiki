## 브랜치 전략

feat/#1-login (`feat/[#이슈번호]-[기능]`)

- `dev`
- `dev-fe`
- `dev-be`
- `release`
- `be/feat/[#이슈번호]-[기능]`

<aside>
💡 PR은 브랜치를 넘어갈 때 마다 합니다.
   - be/feat/[#이슈번호]-[기능] → dev → release → main

</aside>

## Commit Convention

```
feat: 로그인

세션을 통한 로그인 기능을 개발
```

- `feat` : 새로운 기능
- `design`: CSS 와 같은 사용자 UI 변경
- `fix` : 버그 수정
- `docs` : 문서 수정 (README, .gitignore 등)
- `test` : 테스트 코드 추가
- `refactor` : 리팩토링
- `style` : 코드 의미에 영향을 주지 않는 변경사항
- `chore` : 빌드 부분 수정사항
- `infra` : 환경 구축