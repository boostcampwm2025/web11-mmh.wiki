> 이 글에 참조된 코드는 예시입니다. 실제 구현 코드와 다를 수 있습니다!
> 

# 현재 구조

- Next.js 를 BFF로 두고, 인증 상태는 쿠키 기반으로 유지
- API 서버(Nest.js)가 실제 인증/인가의 책임을 갖는 형태

이 구조에서 Role Guard + Bearer 토큰(JWT)을 적용하는 방식은 아래와 같다.

---

# 적용 방식

## 1. 전체 권한 흐름 정리

```
[Browser]
  └─ 요청
     └─ Next.js (BFF)
         ├─ HttpOnly Cookie (access_token)
         ├─ Role Guard (페이지/서버 액션)
         └─ Authorization: Bearer <token>
              ↓
         [Nest.js API]
             ├─ JwtAuthGuard
             ├─ RolesGuard
             └─ @Roles(...)
```

핵심 원칙은 다음과 같다. 

1. 토큰은 브라우저 **JS에서 직접 다루지 않는다.**
2. Next.js는 **쿠키 → Bearer** 토큰 변환 역할만 수행
3. 최종 권한 판단은 **API 서버**에서 수행

---

## 2. API 서버(Nest.js)에서 해야 할 일

### 2.1 로그인 시 JWT 발급 + HttpOnly 쿠키 설정

```tsx
// AuthController
@Post('login')
async login(
  @Res({ passthrough: true }) res: Response,
  @Body() dto: LoginDto,
) {
  const { accessToken } = await this.authService.login(dto);

  res.cookie('access_token', accessToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60,
  });

  return { success: true };
}
```

‼️중요한 부분

- `access_token` 은 JS에서 접근 불가
- Next.js 서버 컴포넌트만 쿠키 접근 가능

---

### 2.2 JWT Payload에 Role 포함

```json
// jwt payload
{
  sub: user.id,
  role: user.role, // 'ADMIN' | 'USER'
}
```

---

### 2.3 JwtAuthGuard + RolesGuard 구성

```tsx
// jwt-auth.guard.ts
@Injectable()
exportclassJwtAuthGuardextendsAuthGuard('jwt') {}
```

```tsx
// roles.decorator.ts
exportconstRoles = (...roles:string[]) =>
SetMetadata('roles', roles);
```

```tsx
// roles.guard.ts
@Injectable()
exportclassRolesGuardimplementsCanActivate {
constructor(privatereflector:Reflector) {}

canActivate(ctx:ExecutionContext):boolean {
const roles =this.reflector.get<string[]>(
'roles',
      ctx.getHandler(),
    );
if (!roles)returntrue;

const { user } = ctx.switchToHttp().getRequest();
return roles.includes(user.role);
  }
}
```

```tsx
@UseGuards(JwtAuthGuard,RolesGuard)
@Roles('ADMIN')
@Get('/admin')
getAdminResource() {
return'admin only';
}

```

→ **API 서버가 최종 보안 책임자**

---

## 3. Next.js (BFF)에서 Bearer 토큰 적용 방법

### 3.1 쿠키 → Authorization 헤더 변환

현재 `fetchWithCookies`는 **쿠키를 그대로 전달**하고 있는데, Bearer 토큰 방식으로 가려면 **이 부분을 분리해야함!**

```tsx
async function fetchWithAuth(
  url: string,
  options: RequestInit = {},
) {
  const cookieStore = await cookies();
  const token = cookieStore.get('access_token')?.value;

  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      ...(token && {
        Authorization: `Bearer ${token}`,
      }),
    },
  });
}
```

→ 이제 API 서버는 **Cookie를 신뢰하지 않고 Authorization 헤더만 신뢰**하게 됨

---

### 3.2 기존 코드에서 변경된 부분

```diff
- const response = await fetchWithCookies(`${API_BASE_URL}/api/users/me`);
+ const response = await fetchWithAuth(`${API_BASE_URL}/api/users/me`);
```

```diff
- credentials: "include",
+ // 제거 (Bearer 방식에서는 필요 없음)
```

---

## 4. Next.js Role Guard (UI / Route 레벨)

**중요한 개념**

> Next.js의 Role Guard는 보안이 아니라 UX 최적화이다.
> 
> 
> 진짜 보안은 반드시 API 서버에서 처리해야 한다.
> 

### 4.1 서버 컴포넌트에서 Role 체크

```tsx
export async function requireRole(role: 'ADMIN' | 'USER') {
  const user = await getCurrentUser();

  if (!user || user.role !== role) {
    redirect('/unauthorized');
  }

  return user;
}
```

```tsx
// admin/page.tsx
export default async function AdminPage() {
  await requireRole('ADMIN');
  return <AdminDashboard />;
}
```

---

### 4.2 Middleware에서 1차 차단 (선택)

```tsx
// middleware.ts
import { NextResponse } from 'next/server';

export function middleware(req: NextRequest) {
  const token = req.cookies.get('access_token');

  if (!token && req.nextUrl.pathname.startsWith('/admin')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
}
```

---

## 5. 정리

1. 쿠키는 **BFF**까지만
2. **API 서버는 Bearer 토큰만 신뢰**
3. **Role Guard는 반드시 Nest.js에서**
4. Next.js Role Guard는 보조 수단

> 쿠키 → 상태를 저장하고 자동으로 전달하는 운반 수단
토큰 → 이 요청을 누가, 어떤 권한으로 보냈는가

Browser ──(cookie)──▶ BFF ──(Bearer)──▶ API

1. 브라우저는 토큰을 모른다.
2. API는 쿠키를 모른다.
3. BFF만 둘을 연결한다.
>