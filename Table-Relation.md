![All of CS](https://user-images.githubusercontent.com/21158729/162244701-4dea8b5c-665b-409a-a399-985f8849946f.png)

### 테이블 목록

- users: 사용자
- tags: 태그
- departments: 부서
- companies: 회사
- cs_numbers: 부서 전화번호
- guides: 부서별 자동응답 가이드
- services: 부서별 제공 서비스

### 관계

#### Many to Many

- users - tags: 사용자가 작성한 태그를 추가하고 삭제할 수 있습니다.
- users - departments: 사용자가 즐겨찾는 부서를 저장하고 삭제할 수 있습니다.
- tags - companies: 태그 별 회사가 매칭됩니다.

#### One to Many

- companies - departments: 회사는 여러 부서를 가집니다.
- departments - cs_numbers: 부서는 여러 서비스 별 번호를 가집니다.
- cs_numbers - guides: 전화번호는 여러 가이드를 자동 응답합니다.
- departments - services: 부서는 여러 서비스를 제공합니다.