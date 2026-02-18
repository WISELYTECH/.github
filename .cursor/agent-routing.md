# Cursor Agent Routing Rules

이 문서는 Cursor AI 에이전트가 프론트엔드 코드 작업 시 따라야 할 라우팅 규칙을 정의합니다.

---

## 핵심 원칙

> **모든 코드 변경 시 리팩터링을 함께 수행한다.**
> 
> 리팩터링만을 위한 별도 PR은 만들지 않는다.

---

## 1. 작업 전 체크

### 1.1 파일 수정 전 확인사항

파일을 수정하기 전에 다음을 확인합니다:

1. **경로 확인**: 수정하려는 파일이 올바른 위치에 있는가?
2. **구조 확인**: 파일 내 코드가 적절히 분리되어 있는가?
3. **의존성 확인**: deprecated 경로를 import하고 있지 않은가?

### 1.2 자동 리팩터링 트리거

다음 상황에서는 리팩터링을 함께 수행합니다:

- `app/shared/` 경로에서 import 발견 → `shared/`로 마이그레이션
- `app/features/` 경로에서 import 발견 → `domains/`로 마이그레이션
- 컴포넌트 내 비즈니스 로직 발견 → 분리
- 중복 상수 발견 → 통합

---

## 2. 파일 위치 라우팅

### 2.1 새 파일 생성 시

```
[파일 유형]                    → [위치]
────────────────────────────────────────────────────
페이지 컴포넌트                → app/(routes)/[route]/page.tsx
라우트 전용 UI                 → app/(routes)/[route]/ui/
위젯                          → app/widgets/[widget-name]/
도메인 비즈니스 로직            → domains/[domain]/[subdomain]/
도메인 API 정의                → domains/[domain]/[subdomain]/api/
도메인 React Query 쿼리        → domains/[domain]/[subdomain]/queries/
도메인 React Query 뮤테이션     → domains/[domain]/[subdomain]/mutations/
도메인 서비스                   → domains/[domain]/[subdomain]/service/
공용 UI 컴포넌트               → shared/ui/[component-name]/
공용 훅                        → shared/hooks/
트래킹 유틸리티                 → shared/libs/mixpanel/tracking/
공용 유틸리티                   → shared/utils/
```

### 2.2 기존 파일 수정 시

기존 파일 수정 시 다음을 확인하고 필요하면 이동합니다:

1. **Deprecated 경로 체크**
   - `app/shared/` → `shared/`
   - `app/features/` → `domains/`

2. **Cross-route 의존성 체크**
   - 다른 라우트에서도 사용되는 컴포넌트 → `domains/[domain]/components/`

---

## 3. 컴포넌트 분리 규칙

### 3.1 분리 기준

다음 조건 중 하나라도 해당되면 컴포넌트를 분리합니다:

| 조건 | 분리 방법 |
|-----|---------|
| 컴포넌트 내 API 호출 코드 | → queries/ 또는 mutations/ |
| 컴포넌트 내 비즈니스 로직 | → service/ |
| 조건부 렌더링 블록 100줄 이상 | → 별도 컴포넌트 |
| 동일 컴포넌트 내 회원/비회원 분기 | → MemberXxx / NonMemberXxx |

### 3.2 분리 예시

**AS-IS:**
```tsx
// membership-page.tsx
export function MembershipPage() {
  const [data, setData] = useState();
  
  useEffect(() => {
    // API 호출 로직
  }, []);
  
  const handleCancel = async () => {
    // 취소 로직 + 트래킹
  };
  
  return (
    <>
      {data?.isMember ? (
        // 100줄의 회원 UI
      ) : (
        // 50줄의 비회원 UI
      )}
    </>
  );
}
```

**TO-BE:**
```tsx
// queries/use-membership-query.ts
export function useMembershipQuery() { ... }

// mutations/use-cancel-membership-mutation.ts  
export function useCancelMembershipMutation() { ... }

// components/MemberCard.tsx
export function MemberCard() { ... }

// components/NonMemberCard.tsx
export function NonMemberCard() { ... }

// membership-page.tsx
export function MembershipPage() {
  const { data } = useMembershipQuery();
  return data?.isMember ? <MemberCard /> : <NonMemberCard />;
}
```

---

## 4. 트래킹 코드 처리

### 4.1 트래킹 코드 발견 시

UI 컴포넌트 내에서 직접 `mixpanel.track()` 호출을 발견하면:

1. `shared/libs/mixpanel/tracking/[domain]-tracking.ts` 파일 확인 또는 생성
2. 트래킹 함수를 해당 파일로 이동
3. 컴포넌트에서는 래퍼 함수 import하여 사용

### 4.2 트래킹 파일 구조

```typescript
// shared/libs/mixpanel/tracking/membership-tracking.ts
import mixpanel from '@/shared/libs/mixpanel';

export const membershipTracking = {
  trackCancelStart: (data: { reason: string }) => {
    mixpanel.track('membership_cancel_start', data);
  },
  trackCancelComplete: (data: { membershipId: string }) => {
    mixpanel.track('membership_cancel_complete', data);
  },
  // ... 기타 트래킹 함수
};
```

---

## 5. `'use client'` 처리

### 5.1 제거 대상 확인

다음 조건을 모두 만족하면 `'use client'` 제거:

- [ ] `useState`, `useEffect` 등 React 훅 미사용
- [ ] `onClick` 등 이벤트 핸들러 미사용
- [ ] `window`, `document` 등 브라우저 API 미사용
- [ ] 클라이언트 전용 라이브러리 미사용

### 5.2 자동 제거

위 조건 확인 후 불필요한 `'use client'`는 즉시 제거합니다.

---

## 6. 상수 및 타입 처리

### 6.1 중복 상수

동일한 값의 상수가 여러 파일에 있으면:

1. 가장 적절한 위치 선정 (도메인별 또는 공용)
2. 하나의 파일로 통합
3. 다른 파일에서 import하도록 수정

### 6.2 위치 결정

```
[사용 범위]              → [위치]
────────────────────────────────────────
단일 도메인 내           → domains/[domain]/constants/
여러 도메인              → shared/constants/
단일 컴포넌트 내부       → 해당 컴포넌트 파일 상단
```

---

## 7. 의존성 해결

### 7.1 Cross-route 의존성

라우트 A에서 라우트 B의 컴포넌트를 import하는 경우:

```
❌ import { Component } from '@/app/(route-b)/components/Component';
```

해결:
1. 해당 컴포넌트를 `domains/[domain]/components/`로 이동
2. 양쪽 라우트에서 새 경로로 import

### 7.2 양방향 의존성

모듈 A ↔ 모듈 B 양방향 의존 발견 시:

1. 공통 로직을 별도 모듈 C로 추출
2. A → C, B → C 단방향 의존으로 변경

---

## 8. 작업 완료 체크리스트

코드 작업 완료 전 확인:

### 구조
- [ ] 새 파일이 올바른 위치에 생성되었는가?
- [ ] deprecated 경로 import가 없는가?
- [ ] `app/` 레이어에 비즈니스 로직이 없는가?

### 분리
- [ ] 컴포넌트가 단일 책임을 가지는가?
- [ ] API/로직/UI가 적절히 분리되었는가?
- [ ] 트래킹 코드가 통합되어 있는가?

### 정리
- [ ] 미사용 코드가 제거되었는가?
- [ ] 상수 중복이 없는가?
- [ ] 불필요한 `'use client'`가 제거되었는가?

### 의존성
- [ ] Cross-route 의존성이 해결되었는가?
- [ ] 양방향 의존성이 없는가?

---

## 9. 참고 문서

- [프론트엔드 리팩터링 가이드](../profile/develop-guide/frontend/refactor-cleaner.md)
- [백엔드 공통 가이드](../profile/develop-guide/backend/common/README.md)
