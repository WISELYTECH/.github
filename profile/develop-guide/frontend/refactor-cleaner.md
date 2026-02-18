# 프론트엔드 리팩터링 가이드 (Refactor Cleaner)

> **핵심 원칙**: 리팩터링은 별도 PR이 아닌, 기능 개발 중에 함께 진행한다.

이 문서는 프론트엔드 코드베이스의 일관성과 유지보수성을 높이기 위한 리팩터링 가이드라인을 정의합니다. 모든 개발자(인간 및 AI)는 기능 개발 시 이 규칙을 준수해야 합니다.

---

## 1. 파일/폴더 구조 규칙

### 1.1 라우팅 레이어 (`app/`)

`app/` 디렉토리는 **순수한 라우팅 레이어**로만 사용합니다.

```
app/
├── (routes)/
│   └── [route-name]/
│       ├── page.tsx        # 페이지 컴포넌트 (최소한의 로직)
│       ├── layout.tsx      # 레이아웃 (있는 경우)
│       └── ui/             # 해당 라우트 전용 UI 컴포넌트만
```

**금지 사항:**
- ❌ `app/` 내에 비즈니스 로직 배치
- ❌ `app/` 내에 API 호출 로직 배치
- ❌ `app/shared/`, `app/features/` 사용 (deprecated)

**허용 사항:**
- ✅ 라우트 전용 UI 컴포넌트는 `app/[route]/ui/`에 배치 가능
- ✅ 페이지 컴포넌트에서 domain 레이어 import

### 1.2 도메인 레이어 (`domains/`)

비즈니스 로직은 `domains/` 디렉토리에 구조화합니다.

```
domains/
└── [domain-name]/
    └── [sub-domain]/
        ├── api/              # API 엔드포인트 정의
        ├── service/          # 비즈니스 로직 서비스
        ├── queries/          # React Query 쿼리 훅
        ├── mutations/        # React Query 뮤테이션 훅
        ├── components/       # 도메인 전용 재사용 컴포넌트
        ├── hooks/            # 도메인 전용 훅
        ├── types/            # 타입 정의
        ├── constants/        # 도메인 상수
        └── utils/            # 도메인 유틸리티
```

**예시:**
```
domains/
└── membership/
    └── manage/
        ├── api/
        │   └── membership-api.ts
        ├── service/
        │   └── membership-cancel-service.ts
        ├── queries/
        │   └── use-membership-query.ts
        ├── mutations/
        │   └── use-membership-cancel-mutation.ts
        └── constants/
            └── cancel-reasons.ts
```

### 1.3 공용 레이어 (`shared/`)

여러 도메인에서 재사용되는 코드는 `shared/`에 배치합니다.

```
shared/
├── ui/                # 공용 UI 컴포넌트
│   └── [component-name]/
│       ├── [ComponentName].tsx
│       └── index.ts
├── hooks/             # 공용 훅
├── libs/              # 외부 라이브러리 래퍼
│   └── mixpanel/
│       └── tracking/  # 트래킹 유틸리티
├── utils/             # 유틸리티 함수
└── types/             # 공용 타입
```

### 1.4 위젯 레이어 (`app/widgets/`)

위젯은 여러 컴포넌트와 로직을 조합한 독립적인 UI 블록입니다.

```
app/widgets/
└── [widget-name]/
    ├── ui/           # 위젯 UI 컴포넌트들
    ├── model/        # 위젯 상태/로직
    └── index.ts      # public API
```

---

## 2. 컴포넌트 분리 원칙

### 2.1 단일 책임 원칙

각 컴포넌트는 하나의 명확한 책임만 가집니다.

**안좋은 예:**
```tsx
// MembershipCard.tsx - 너무 많은 책임
export function MembershipCard() {
  const [data, setData] = useState();
  
  useEffect(() => {
    fetch('/api/membership')  // API 호출
      .then(res => res.json())
      .then(setData);
  }, []);
  
  const handleCancel = async () => {
    await fetch('/api/membership/cancel');  // 또 다른 API 호출
    mixpanel.track('cancel');  // 트래킹
    router.push('/');  // 라우팅
  };
  
  if (!data) return <Loading />;
  
  return (
    <div>
      {data.isMember ? (
        // 회원 UI...
      ) : (
        // 비회원 UI...
      )}
      <button onClick={handleCancel}>해지</button>
    </div>
  );
}
```

**좋은 예:**
```tsx
// components/MemberCard.tsx
export function MemberCard({ membership }: { membership: Membership }) {
  return <div>{/* 회원 UI만 */}</div>;
}

// components/NonMemberCard.tsx
export function NonMemberCard() {
  return <div>{/* 비회원 UI만 */}</div>;
}

// MembershipCard.tsx
export function MembershipCard() {
  const { data, isLoading } = useMembershipQuery();
  
  if (isLoading) return <Loading />;
  
  return data?.isMember 
    ? <MemberCard membership={data} /> 
    : <NonMemberCard />;
}
```

### 2.2 로직 분리 패턴

UI 컴포넌트에서 로직을 분리합니다.

```
[기능]/
├── api/         → API 엔드포인트 정의
├── service/     → 비즈니스 로직 (순수 함수)
├── queries/     → 데이터 페칭 훅
├── mutations/   → 데이터 변경 훅
└── ui/          → 순수 UI 컴포넌트
```

---

## 3. Deprecated 경로 마이그레이션

### 3.1 즉시 마이그레이션 필수

다음 경로를 사용하는 코드를 발견하면 **즉시** 마이그레이션합니다.

| Deprecated 경로 | 마이그레이션 대상 |
|----------------|-----------------|
| `app/shared/hooks/` | `shared/hooks/` |
| `app/shared/components/` | `shared/ui/` |
| `app/features/` | `domains/[domain]/` |
| `app/[route]/components/` (공용) | `domains/[domain]/components/` |

### 3.2 마이그레이션 체크리스트

기능 개발 시 다음을 확인합니다:

- [ ] deprecated 경로에서 import하는 코드가 있는가?
- [ ] 새로 작성하는 코드가 deprecated 경로를 사용하는가?
- [ ] 기존 코드를 수정하는 김에 마이그레이션할 수 있는가?

---

## 4. 트래킹 코드 통합

### 4.1 트래킹 함수 중앙화

Mixpanel 등 트래킹 코드는 `shared/libs/`에 통합합니다.

```typescript
// shared/libs/mixpanel/tracking/membership-tracking.ts
export const membershipTracking = {
  trackCancelStart: (reason: string) => {
    mixpanel.track('membership_cancel_start', { reason });
  },
  trackCancelComplete: (membershipId: string) => {
    mixpanel.track('membership_cancel_complete', { membershipId });
  },
};
```

**사용:**
```tsx
import { membershipTracking } from '@/shared/libs/mixpanel/tracking/membership-tracking';

// UI 컴포넌트에서
membershipTracking.trackCancelStart(reason);
```

### 4.2 트래킹 분리 원칙

- ❌ UI 컴포넌트 내에 `mixpanel.track()` 직접 호출
- ✅ 도메인별 트래킹 함수로 래핑하여 사용

---

## 5. 성능 최적화 규칙

### 5.1 `'use client'` 최소화

클라이언트 컴포넌트는 필요한 경우에만 사용합니다.

**불필요한 `'use client'` 제거 대상:**
- 상태(state)를 사용하지 않는 컴포넌트
- 이벤트 핸들러가 없는 컴포넌트
- 브라우저 API를 사용하지 않는 컴포넌트

### 5.2 상수 중복 제거

동일한 상수가 여러 파일에 정의되어 있으면 하나로 통합합니다.

```typescript
// 잘못된 예: 여러 파일에 중복
// file1.ts
const MONTHLY_AVG_SAVINGS = 15000;

// file2.ts
const MONTHLY_AVG_SAVINGS = 15000;

// 올바른 예: 하나의 파일에서 export
// constants/membership.ts
export const MONTHLY_AVG_SAVINGS = 15000;
```

---

## 6. 의존성 관리

### 6.1 양방향 의존성 금지

모듈 간 양방향 의존성을 만들지 않습니다.

```
❌ 양방향 의존성
app/(route-a)/ ←→ app/(route-b)/

✅ 단방향 의존성
app/(route-a)/ → domains/[domain]/components/
app/(route-b)/ → domains/[domain]/components/
```

### 6.2 Cross-route 컴포넌트 처리

여러 라우트에서 사용되는 컴포넌트는 `domains/` 또는 `shared/`로 이동합니다.

---

## 7. 코드 정리 규칙

### 7.1 미사용 코드 제거

- 미사용 컴포넌트 파일 삭제
- 미사용 import 문 제거
- 미사용 변수/함수 제거

### 7.2 주석 처리된 코드 제거

주석 처리된 코드는 버전 관리 시스템이 있으므로 삭제합니다.

---

## 8. 리팩터링 적용 시점

### 8.1 기능 개발 중 적용

**리팩터링을 별도 PR로 분리하지 않습니다.**

기능 개발 시 다음 순서로 진행합니다:

1. 기능 구현
2. 구현 중 발견한 리팩터링 대상 즉시 처리
3. 테스트
4. PR 제출

### 8.2 리팩터링 범위

기능 개발 시 리팩터링 범위:

- **필수**: 직접 수정하는 파일의 리팩터링
- **권장**: 수정하는 파일이 import하는 파일의 리팩터링
- **선택**: 같은 디렉토리 내 관련 파일의 리팩터링

---

## 9. 체크리스트

PR 제출 전 확인사항:

### 구조
- [ ] `app/`에 비즈니스 로직이 없는가?
- [ ] 새로운 컴포넌트가 올바른 위치에 있는가?
- [ ] deprecated 경로를 사용하지 않았는가?

### 분리
- [ ] 컴포넌트가 단일 책임을 가지는가?
- [ ] API/로직/UI가 적절히 분리되었는가?

### 정리
- [ ] 미사용 코드가 제거되었는가?
- [ ] 상수 중복이 없는가?
- [ ] 불필요한 `'use client'`가 제거되었는가?

### 의존성
- [ ] 양방향 의존성이 없는가?
- [ ] Cross-route 의존성이 해결되었는가?

---

## 참고

### PR #3036 리팩터링 사례

PR #3036에서 수행된 리팩터링을 참고하세요:

1. **위젯 분리**: `app/widgets/myshop/` 내 혼재된 컴포넌트를 MemberCard, NonMemberCard 등으로 분리
2. **도메인 구조화**: `domains/membership/manage/` 표준 구조 신설 (api, service, queries, mutations)
3. **Deprecated 경로 마이그레이션**: `app/shared/hooks/` → `shared/hooks/`
4. **공용 컴포넌트 이동**: `CategoryScrollButton` → `shared/ui/scroll-button/ScrollButton`
5. **Cross-route 의존 해소**: `BestProductsSection` → `domains/product/components/`
6. **트래킹 통합**: `shared/libs/mixpanel/tracking/membership-tracking.ts`
7. **성능 개선**: 불필요한 `'use client'` 제거
8. **상수 통합**: `MONTHLY_AVG_SAVINGS` 중복 제거

이러한 리팩터링이 기능 개발 시 함께 이루어져야 합니다.
