## 🥇골든 패스 알고리즘 (Golden Path Algorithm)

"가장 자주 나타나는 유저 행동 경로를 분석"해서
UX 개선, 마케팅 전략, 메뉴 구조 최적화 등에 활용하는 것!

<br>

## 🥇골든 패스 유저 행동 경로 추적 (Next.js + iron-session)

유저가 특정 페이지(예: `/payment-complete`)에 도달했을 때만 그 전까지의 **방문 경로**를 서버에 전송하는 시스템 
비로그인 유저는 UUID를 발급해 추적하며, 로그인 유저는 세션에 있는 user.id를 사용

<br>

---

### 1. 경로 수집 유틸

```ts
// utils/routeLogger.ts

let pathHistory: string[] = [];

export function logPath(path: string) {
  if (pathHistory[pathHistory.length - 1] !== path) {
    pathHistory.push(path);
  }
}

export function getPathHistory() {
  return [...pathHistory];
}

export function resetPathHistory() {
  pathHistory = [];
}
```

### 2. 모든 라우트 변경 시 경로 기록

```ts
// pages/_app.tsx
import { useEffect } from "react";
import { useRouter } from "next/router";
import { logPath } from "@/utils/routeLogger";

export default function App({ Component, pageProps }: any) {
  const router = useRouter();

  useEffect(() => {
    const handleRouteChange = (url: string) => {
      logPath(url);
    };
    router.events.on("routeChangeComplete", handleRouteChange);
    return () => router.events.off("routeChangeComplete", handleRouteChange);
  }, []);

  return <Component {...pageProps} />;
}
```

### 3. /payment-complete 도달 시 경로 서버 전송
 ```ts
 // pages/payment-complete.tsx
import { useEffect } from "react";
import axios from "axios";
import { getPathHistory, resetPathHistory } from "@/utils/routeLogger";

export default function PaymentCompletePage() {
  useEffect(() => {
    const sendGoldenPath = async () => {
      try {
        const pathHistory = getPathHistory();
        const res = await axios.post("/api/send-path", {
          pathHistory,
          timestamp: Date.now(),
        });
        resetPathHistory();
      } catch (err) {
        console.error("Failed to send path", err);
      }
    };
    sendGoldenPath();
  }, []);

  return <div>Payment Completed!</div>;
}
```

### 4. iron-session 세션 설정

```ts
// lib/session.ts
import { IronSessionOptions } from "iron-session";

export interface SessionData {
  user?: { id: string };
  anonymousId?: string;
}

export const ironOptions: IronSessionOptions = {
  cookieName: "cafepath_session",
  password: process.env.SESSION_SECRET as string,
  cookieOptions: {
    secure: process.env.NODE_ENV === "production",
  },
};
```

### 5. 비로그 유저 UUID 세션 부여

```ts
// pages/api/set-session.ts
import { withIronSessionApiRoute } from "iron-session/next";
import { ironOptions } from "@/lib/session";
import { v4 as uuidv4 } from "uuid";

export default withIronSessionApiRoute((req, res) => {
  if (!req.session.user && !req.session.anonymousId) {
    req.session.anonymousId = uuidv4();
  }
  req.session.save();
  res.status(200).json({ message: "Session ready" });
}, ironOptions);
```

### 6. 경로 수신 API
```ts
// pages/api/send-path.ts
import { withIronSessionApiRoute } from "iron-session/next";
import { ironOptions } from "@/lib/session";
import type { NextApiRequest, NextApiResponse } from "next";

const handler = async (req: NextApiRequest, res: NextApiResponse) => {
  if (req.method !== "POST") return res.status(405).end();

  const { pathHistory, timestamp } = req.body;
  const userId = req.session.user?.id || req.session.anonymousId;

  if (!userId || !pathHistory?.length) {
    return res.status(400).json({ message: "Invalid payload" });
  }

  // 여기서 DB 저장
  console.log({ userId, pathHistory, timestamp });

  res.status(200).json({ message: "Path stored" });
};

export default withIronSessionApiRoute(handler, ironOptions);
```


