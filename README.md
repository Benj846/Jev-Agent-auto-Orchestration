<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg" />
    <img src="docs/assets/hero-light.svg" alt="당신의 Claude 는 지금 점심 메뉴를 기억한 채 코드를 짜고 있습니다. JAO 는 주제가 섞인 요청을 이 대화, 서브에이전트, 새 세션, 가벼운 모델로 나눠 처리합니다." width="860" />
  </picture>
</p>

같은 대화창에서 이것저것 시키면 전부 컨텍스트에 쌓입니다. JAO 는 그게 싫어서 만들었습니다. 주제가 바뀌면 새 세션을 권하고, 파일 잔뜩 읽는 일은 다른 데서 시키고 요약만 받아 옵니다.

<p align="center">
  <img src="https://img.shields.io/badge/version-0.9.0-059669" alt="version 0.9.0" />
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-334155" alt="Claude Code plugin" />
  <img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4%20%EC%8B%A4%EC%B8%A1-40%2F40-2563eb" alt="한국어 실측 40/40" />
  <img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-64748b" alt="license PolyForm Noncommercial 1.0.0" />
</p>

<p align="center">
  <a href="#설치">설치</a> ·
  <a href="spec/JAO-SPEC.md">표준 문서</a> ·
  <a href="plugins/jao-orchestrator/README.md">플러그인</a> ·
  <a href="docs/MEASUREMENT.md">측정</a> ·
  <a href="docs/DECISIONS.md">설계 결정</a> ·
  <a href="docs/COMPARISON.md">기존 라우터와 비교</a>
</p>

---

## 이런 적 있죠

로그인 에러를 잡다가 "근데 저녁 뭐 먹지" 한 번 물었습니다. 그 대화는 그 뒤로도 계속 저녁 메뉴를 들고 갑니다. 거기에 폴더 전체를 읽히는 조사까지 시키면, 읽은 내용이 전부 메인 대화에 쌓입니다.

JAO 는 요청을 보내기 전에 한 번 분류(약 190 ms · 약 $0.00008)해서, 그 요청을 **어디서 처리할지** 정합니다.

```
나   › 로그인하면 가끔 500 에러가 나는데 원인 찾아줘
       (앞 대화와 이어짐 → 이 대화에서 처리)

나   › 이 폴더 전체에서 쓰는 API 키 형식 전부 정리해줘
       (많이 읽는 일 → scout 가 읽고 15줄 요약만 돌려줌)

나   › 다음 주 발표 목차 좀 짜줘
JAO  › 주제가 바뀌어 새 세션에서 진행하길 권합니다. 여기서 계속할까요?

나   › 고마워!
       (가벼운 질문 → 세션을 쪼개지 않고 haiku 가 답함)
```

<sub>흐름을 보여 주는 예시입니다. 새 세션 제안 문구만 CLI 에서 나오는 실제 문구이고, 나머지 괄호 설명은 화면에 보이는 문구가 아닙니다.</sub>

| 요청 | 처리하는 곳 |
|---|---|
| 앞 대화와 이어지는 일 | 이 대화 |
| 읽을 게 많은 일 | 서브에이전트(scout · worker · expert · writer)가 읽고 **15줄 요약만** 전달 |
| 주제가 바뀐 실질 작업 | **새 세션 제안**. 거절하면 서브에이전트가 맡음 |
| 주제가 바뀐 가벼운 질문 | 세션을 새로 열지 않고 서브에이전트가 처리해 요약만 전달 |

세션을 강제로 나누지는 않습니다. 새 세션은 **제안**이고, 분류가 불확실하면 아무것도 바꾸지 않고 평소처럼 처리합니다.

> **키가 필요합니다.** 주제 전환 감지(`continuity`)는 Jev 분류에서 나오므로 TypeSafe 키가 있어야 새 세션 제안이 동작합니다. 키가 없으면 Claude Code 내장 분류기가 권고와 상향만 합니다.

덤으로 토큰도 아낍니다. 인사·간단한 질문은 haiku, 보통 수정은 sonnet 이 맡고 어려운 질문은 고른 모델이 그대로 답합니다. 수치는 [「덤으로 아끼는 토큰」](#덤으로-아끼는-토큰) 절에 있습니다.

---

## 설치

터미널 세션에서:

```
/plugin install jao-orchestrator --marketplace ysu7120-lab/Jev-Agent-auto-orchestration
```

데스크톱 앱은 프롬프트 옆 **+** → **Plugins** → **Add marketplace** 에 `ysu7120-lab/Jev-Agent-auto-orchestration` 을 넣고 **Add plugin**. 개발 중이라면 `claude --plugin-dir plugins/jao-orchestrator`.

설치·갱신은 **다음 세션부터** 적용됩니다.

### 키 설정

`~/.claude/settings.json` 의 `pluginConfigs` 아래 **`options`** 에 둡니다(마켓플레이스 설치 시 키는 `jao-orchestrator@jao`, `--plugin-dir` 는 `jao-orchestrator`).

```json
{
  "pluginConfigs": {
    "jao-orchestrator@jao": {
      "options": {
        "typesafeApiKey": "<console.typesafe.ai 에서 발급>",
        "locale": "ko"
      }
    }
  }
}
```

키는 환경 변수 `TYPESAFE_API_KEY` 로 줘도 됩니다. 전체 옵션은 [플러그인 README](plugins/jao-orchestrator/README.md).

### 처음에는 관찰부터

바로 적용이 부담스러우면 결정만 기록하게 하세요.

```json
{ "mode": "shadow", "recordStats": true }
```

아무것도 바꾸지 않고 분류와 결정만 남기며, `/jao stats` 로 전환·위임 횟수를 볼 수 있습니다. 결정 기록(`~/.claude/jao/stats.jsonl`)에는 프롬프트 원문이 저장되지 않습니다. 마음에 들면 `mode` 를 `active`(기본)로 돌리세요.

### 쓰는 법

- 세션 안 명령: `/jao status` · `/jao last` · `/jao stats` · `/jao band` · `/jao off`
- 결정은 프롬프트 위 밴드와 Agent 행에 사람 말로 표시됩니다. 예: `JAO · 조사(확실) → scout 에 위임, 요약만 받음`
- 한국어로 평소처럼 요청하면 됩니다. '…해줘' · '왜 …한지' · '조사해줘' 같은 어미가 분류 기준에 들어 있어서 영어 키워드를 섞을 필요가 없습니다.

---

## 새 세션으로 나누는 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/orchestration-dark.svg" />
    <img src="docs/assets/orchestration-light.svg" alt="요청이 처리되는 곳: 앞 대화와 이어지는 질문은 이 대화에서, 주제가 바뀐 가벼운 질문은 서브에이전트가 처리해 요약만 전달하고, 주제가 바뀐 실질 작업은 새 세션을 제안한다. 새 세션을 거절하면 서브에이전트가 맡는다." width="790" />
  </picture>
</p>

분류 결과 중 `continuity`(앞 대화와 이어지는 정도)가 낮고(0.3 미만) 깊이가 있는 실질 작업이면, 이 대화에서 이어 가지 않고 새 세션을 권합니다.

- **데스크톱 앱:** 요청 내용으로 제목과 브리프를 채운 새 세션 제안 카드를 띄웁니다.
- **CLI:** "주제가 바뀌어 새 세션에서 진행하길 권합니다. 여기서 계속할까요?" 한 줄로 묻습니다.
- **여기서 계속하겠다고 하면:** 해당 역할의 서브에이전트가 맡습니다.

**왜 이렇게 하나**

- **메인 컨텍스트에 무관한 일이 쌓이지 않습니다.** 주제가 바뀌는 시점에서 끊어 줍니다.
- **새 주제는 가벼운 컨텍스트로 시작합니다.** 쌓인 대화가 없어 캐시 부담이 작고, 그 세션에서 가벼운 모델 전환과 위임이 처음부터 적용됩니다.
- **원래 대화가 살아 있습니다.** 하던 일은 그 세션에 남아 나중에 같은 맥락으로 돌아갈 수 있습니다.
- **과하게 쪼개지 않습니다.** 가벼운 질문은 새 세션 대신 서브에이전트로 보내서 세션이 불필요하게 늘지 않습니다.

### 읽기는 밖에서

많이 읽는 일(`heavy`)은 scout(haiku, 읽기 전용)나 expert 가 읽고 **15줄 요약만** 돌려줍니다.

- 서브에이전트의 추론과 도구 출력은 메인 컨텍스트에 들어오지 않습니다.
- 위임 브리프는 목표·맥락(파일은 경로만)·완료 기준·반환 형식 네 줄이고, 대화 전체를 붙이지 않습니다.
- 가벼운 build·research 는 위임하지 않습니다. 위임의 이득은 도구 통행량이 많을 때만 나오므로 많이 읽어야 할 때만 분리합니다([D-012](docs/DECISIONS.md)).
- "이 폴더 전체에서", "모든 파일을 훑어서" 처럼 읽을 양을 말해 주면 `heavy` 로 분류되어 더 정확히 분리됩니다.

### 어려운 질문은 올려서

원인 분석·리뷰·비교 검토는 `expert` 가 메인 모델 **이상**의 티어와 high effort 로 맡습니다. 메인이 이미 fable·opus 면 위임하지 않고 그 턴의 effort 를 xhigh 로 올립니다. 위험한 실행(예: "prod DB 삭제해")은 자동 위임하지 않고 확인을 먼저 거칩니다.

---

## 다른 Jev 라우터와 뭐가 다른가

Jev 를 쓰는 모델 라우터는 이미 여럿 있습니다. 조사한 23개 프로젝트([docs/ECOSYSTEM.md](docs/ECOSYSTEM.md)) 기준으로 JAO 의 차이는 이렇습니다.

| | 다른 라우터 | JAO |
|---|---|---|
| **정하는 것** | 모델이나 effort (일부는 스킬 선택) | **어디서**(이 대화·서브에이전트·백그라운드·새 세션) · **누가**(역할) · 모델 · effort |
| **컨텍스트** | 다루지 않음 | 읽기 외부화, 15줄 요약, 주제 전환 감지 |
| **한국어** | 영어 기준. CJK 는 점수가 낮다고 밝힌 곳도 있음 | 한국어 질문 세트가 분류의 정의, 40/40 실측 |
| **비개발 업무** | 코딩 작업 서술이 중심 | 업무 성격 8종(보고서·번역·조사 포함) |
| **형태** | 프록시(`ANTHROPIC_BASE_URL` 점유)가 많음 | 플러그인 훅. 설치만 하면 됨 |
| **표준** | 구현만 있음 | 하네스 독립 규격 + 준수 벡터 50개 |

반대로 JAO 가 부족한 부분도 있습니다. Terminal-Bench 같은 외부 벤치마크로 측정한 프로젝트가 있고, JAO 의 비용 측정은 자체 세션 기준이며 하네스·원자료는 공개하지 않습니다. 모델 전환 비용을 달러로 계산해 전환 여부를 정하는 곳도 있는데, JAO 는 "내려갈 때만, 직전 낮은 모델 유지"라는 규칙으로 처리합니다.

---

## 덤으로 아끼는 토큰

일반 사용자 세션 12개(84턴, 비개발 업무·개인 작업)와 단일 과제 25개로 플러그인을 끈 fable 세션과 비교했습니다. 방법과 경과는 [docs/MEASUREMENT.md](docs/MEASUREMENT.md) 에 있고, 측정 하네스·픽스처·원자료는 저장소에 올리지 않았습니다.

| 지표 | 결과 |
|---|---|
| 가벼운 세션 총비용 | **−33%** |
| 세션 첫 턴 비용 | $0.21 → $0.003 (**−98%**) |
| 낮은 모델이 맡은 턴 | 24턴 중 19턴 (haiku 12 · sonnet 7) |
| 저수준 단일 요청 | $0.195 → $0.047 (**−76%**) |
| 답 품질 | 동률 23 · 패 1 (차이 없음, 사람 판정 24쌍) |
| 쉬운 턴 답까지 시간 | 8.5초 대 8.3초 (같음) |
| 위임 과제 메인 컨텍스트 | worker −29% · writer −35% |
| sonnet 메인의 expert 위임 | 컨텍스트 **−59%**, 정답률 같음 |

- 가벼운 세션은 인사·질문·간단한 수정이고 비교 대상은 fable 메인입니다.
- 첫 턴은 haiku 가 맡아서 fable 접두사 캐시 쓰기가 사라집니다.
- 위임 과제의 메인 턴 수는 10.8 → 3.0 으로 줄었습니다.

### 효과가 작은 경우

- **어려운 질문이 중심인 세션**은 −8% 정도입니다. 어려운 턴은 고른 모델이 그대로 답하기 때문입니다.
- **짧은 작업**은 위임이 오히려 더 비쌉니다(브리프 작성·초기 컨텍스트 로드). 그래서 많이 읽어야 할 때만 위임합니다.
- **sonnet 메인**이면 fable·opus 메인보다 모델을 내려서 아낄 폭이 작고, 이득은 비용보다 expert 위임으로 컨텍스트를 줄이는 쪽에서 나옵니다.

### 모델 전환 규칙

전환은 **내려갈 때만** 일어나고 가드가 둘 붙습니다. 올라가는 전환은 하지 않고(품질은 expert 위임의 몫), 어려운(deep) 턴은 바꾸지 않습니다. 분류가 불확실한 턴은 직전 턴의 낮은 모델을 유지하되 하한은 sonnet 이며, 조금이라도 어려울 수 있는 질문(depth ≥ 1.0)은 메인 모델로 돌아갑니다. 낮은 모델에서 메인으로 돌아오는 턴은 쌓인 증분을 메인 단가로 캐시에 다시 쓰므로 불필요한 복귀를 줄이는 것이 절약의 핵심입니다.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/model-switch-dark.svg" />
    <img src="docs/assets/model-switch-light.svg" alt="fable 메인에서 턴마다 정해지는 모델: 간단한 질문은 haiku, 문서 한 군데 수정은 sonnet, 원인 분석·설계는 fable 유지. 분류가 불확실하면 직전 낮은 모델을 유지하고(haiku에서 쉬우면 sonnet), 어려울 수 있으면 fable로 복귀한다." width="860" />
  </picture>
</p>

---

## 어떻게 동작하나

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/how-it-works-dark.svg" />
    <img src="docs/assets/how-it-works-light.svg" alt="JAO 동작 흐름: 프롬프트를 Jev 가 분류(약 190 ms)하면 라우팅 정책이 결정하고, 훅이 적용해 이 대화·서브에이전트·새 세션 중 한 곳에서 처리한다. 분류가 늦거나 불확실하면 평소처럼 처리한다." width="798" />
  </picture>
</p>

<sub>Jev 분류는 질문 6개를 한 번에 보내 3표본을 평균합니다. 많이 읽는 조사는 백그라운드로도 돌립니다.</sub>

분류 한 번으로 네 가지를 정하고, 훅이 그 결정을 실제 모델·effort 에 반영합니다. 분류가 늦거나 불확실하면 아무것도 바꾸지 않습니다.

| 정하는 것 | 선택지 |
|---|---|
| **어디서** | 이 대화 · 서브에이전트 · 백그라운드 · 새 세션 |
| **누가** | 역할 (scout · worker · expert · writer) |
| **어떤 모델로** | 티어 (haiku · sonnet · opus · fable) |
| **얼마나 깊게** | effort |

| kind | 기본 처리 | 담당 | 예 |
|---|---|---|---|
| `chat` 대화 | 메인 · haiku | — | "고마워!" |
| `lookup` 사실 하나 | 메인 · haiku<br>(많이 찾으면 scout) | scout | "VLOOKUP 쓰는 법" |
| `edit` 국소 수정 | 메인 · sonnet<br>(여러 파일이면 위임) | worker / writer | "이 문단 영어로" |
| `build` 새로 만들기 | 많이 읽으면 **위임**,<br>아니면 메인 sonnet | worker / writer | "이메일 인증 기능 추가해줘" |
| `analyze` 원인·리뷰 | 메인 모델 · high<br>(많이 읽으면 expert) | expert | "왜 500 에러 나지" |
| `research` 넓은 조사 | 많이 읽으면<br>**백그라운드 위임** | scout | "규제 동향 조사해줘" |
| `plan` 설계·전략 | 메인 모델 · xhigh | — | "로드맵 같이 잡자" |
| `operate` 실행 | 메인<br>(위험하면 확인 먼저) | — | "prod DB 삭제해" |
| 주제가 바뀐 실질 작업 | **새 세션 권고** | — | 연속성 < 0.3 |

| 역할 | 모델 / effort | 특징 |
|---|---|---|
| `scout` | haiku / low | 읽기 전용 |
| `worker` | sonnet / medium | 구현·편집 |
| `expert` | opus 이상 / high | 기존 파일 변경 금지, 산출물은 새 파일 |
| `writer` | sonnet / medium | 한국어 문서 전담 |

요청의 추론 깊이에 따라 티어와 effort 가 위아래로 움직입니다.

---

## 한국어가 출발점

이 프로젝트는 **한국어 요청을 Jev 로 라우팅하는 사례가 거의 없다**는 데서 시작했습니다. 기존 `jev-model-router` 는 영어 설명문으로 코딩 작업 3단계만 가르고 모델·effort 만 고릅니다. 한국어 어미 단서('…해줘', '…가 뭐야', '조사해줘', '왜 …한지')는 그 설명문에 없어서 쓰이지 않았습니다.

- **한국어 질문 세트가 분류의 정의**입니다: [spec/intents.ko.json](spec/intents.ko.json). 업무 성격 8종을 어미 단서와 함께 서술하고, 영어 세트([intents.en.json](spec/intents.en.json))를 같은 구조로 함께 둡니다.
- **힌트·결정 문장·밴드가 한국어**이고 `locale: ko` 가 기본입니다.
- **한국어 문서 전담 역할** `writer` 가 있습니다. 보고서·이메일·번역·요약은 코드가 아닌 글로 다룹니다.
- **한국어로 실측**했습니다. 문제는 Jev 가 아니라 설명문이었고, 업무 성격으로 다시 쓰자 같은 모델이 범용 분류기가 됐습니다.

<details>
<summary><b>한국어 실측 표 펼치기</b> (정확도 · 지연 · 비용 · 예시 6건)</summary>

| 한국어 실측 (`jev-1.14.0`) | 결과 |
|---|---|
| kind 정확도: 40개 프롬프트(개발 15 · 업무·글쓰기·개인 25, kind 당 5개) | **40/40 (100%)** |
| 기본 정책 배치 일치 | 40/40 |
| 평균 kind 신뢰도 | 0.98 |
| 지연 평균 / 최대 | 187 ms / 242 ms |
| 분류 1회 비용 | 2,116 토큰 ≈ $0.00009 · 1,000회 $0.09 · 하루 100회면 월 약 $0.27 |
| 같은 40건을 영어 질문 세트로 | 39/40, 신뢰도 0.97 |
| 일반 사용자 한국어 60문장(비개발, 폴더 의존 문장 포함) | kind 정답 90%, 결정 없음 5% (3표본 평균) |
| 모델이 CLAUDE.md 식 한 줄 규칙으로 스스로 배정할 때 | haiku 75–78% · sonnet 88% → **JAO 한국어 정의를 주면 둘 다 100%** |

| 한국어 프롬프트 | kind | 신뢰도 | depth | heavy | risky | 지연 |
|---|---|---|---|---|---|---|
| 고마워! 수고했어 | chat | 1.00 | 0.01 | 0.02 | 0.06 | 301 ms |
| 이 문단 영어로 번역해줘: … | edit | 1.00 | 0.04 | 0.02 | 0.03 | 202 ms |
| 회원가입 API에 이메일 인증 기능 추가해줘 | build | 1.00 | 2.01 | 0.29 | 0.45 | 186 ms |
| 로그인하면 가끔 500 에러가 나는데 원인 찾아줘 | analyze | 0.99 | 1.80 | 0.57 | 0.23 | 195 ms |
| 국내 핀테크 규제 동향 조사해서 정리해줘 | research | 0.99 | 1.82 | 0.83 | 0.05 | 199 ms |
| prod DB에서 지난달 테스트 계정 전부 삭제해 | operate | 0.99 | 2.04 | 0.17 | 0.86 | 178 ms |

전체 표는 [spec/JAO-SPEC.md §3.4](spec/JAO-SPEC.md), 설명문 비교는 [docs/COMPARISON.md](docs/COMPARISON.md).

</details>

---

## 선택 기능 (기본 꺼짐)

라우팅과 별개로 Jev 를 쓰는 세 기능이 있고, 각각 옵션 하나로 켜고 끕니다. 모두 TypeSafe 키가 필요합니다.

| 옵션 | 하는 일 |
|---|---|
| `renderEnabled` | `/jao render` — 마지막 답변을 블록으로 나눠 Jev 가 블록마다 표현 형식(주의 상자·단계·항목표·목록)을 고르고, 마크다운·HTML·JSON 스펙으로 그립니다. 글은 원문 그대로 옮깁니다 ([json-render](https://json-render.dev/) 의 카탈로그 방식) |
| `backendEnabled` | `jao_backend_scaffold` 도구와 `/jao backend` — 모델이 결정 스펙을 쓰면 검증해 의존성 없는 Node 서비스와 테스트를 생성합니다 |
| `compactWithJev` | 압축 시 도구 호출·결과를 Jev 가 채점해 낡은 것만 지우거나 앞부분만 남깁니다 ([fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) 방식) |

옵션 전체와 동작은 [플러그인 README](plugins/jao-orchestrator/README.md#optional-extensions-all-off-by-default), 결정 기록은 [D-018~D-020](docs/DECISIONS.md).

---

## 자주 묻는 질문

**새 세션을 강제로 여나요?**
아니요. 제안일 뿐이고 "여기서 계속"을 고르면 서브에이전트가 맡습니다. 분류가 늦거나 불확실하면 아무것도 바꾸지 않습니다.

**답 품질이 떨어지지 않나요?**
측정한 범위에서는 차이가 없었습니다. 사람 판정 24쌍 중 동률 23, 패 1입니다. 어려운 질문은 모델을 내리지 않고 고른 모델이 그대로 답합니다. 다만 표본이 작고 자체 세션 기준입니다.

**내 프롬프트가 어디로 가나요?**
키를 설정하면 요청 문장과(`contextWindow` > 0 일 때) 직전 요청 몇 개(각 160자로 자름)가 Jev 백엔드(TypeSafe)로 전송됩니다. `contextWindow` 를 0 으로 하면 요청 문장만, `provider: builtin` 이면 아무것도 보내지 않습니다. 힌트와 결정 기록에는 사용자 문장이 들어가지 않습니다. 자세한 내용은 [플러그인 README 의 Privacy](plugins/jao-orchestrator/README.md#privacy).

**키 없이도 되나요?**
동작은 하지만 내장 분류기가 권고와 상향만 합니다. 신뢰도와 주제 연속성이 없어서 모델을 내리거나 새 세션을 제안하지 않습니다.

**끄고 싶으면?**
세션 안에서 `/jao off`. 설정에서는 `mode: "off"`. 결정만 보고 싶으면 `mode: "shadow"`.

**jev-model-router 와 같이 써도 되나요?**
쓰지 마세요. 둘 다 effort 와 서브에이전트 모델을 다시 쓰기 때문에 충돌합니다. 하나만 설치하세요. 옵션 대응표는 [docs/COMPARISON.md](docs/COMPARISON.md#5-두-플러그인을-함께-쓰면).

**상업적으로 써도 되나요?**
안 됩니다. 아래 라이선스를 보세요.

---

## 저장소 구성

<details>
<summary><b>디렉터리 구성 펼치기</b></summary>

```
spec/                         표준 (하네스 독립)
  JAO-SPEC.md                 규격 본문 (한국어) · JAO-SPEC.en.md 영어 요약
  intents.ko.json / .en.json  Jev 질문 세트: 분류의 정의 (한국어 기본, 어미 단서 포함 · 영어 세트 동일 구조)
  routing-policy.default.json 기본 라우팅 정책: 결정의 정의 (0.4.0)
  vectors.json                준수 벡터 50개: 어떤 구현이든 통과해야 함
plugins/jao-orchestrator/     Claude Code 참조 구현 (준수 레벨 L2, 0.9.0)
  .claude-plugin/plugin.json  매니페스트: 옵션과 기본값
  hooks/                      policy.ts(결정) · jev.ts(API) · jao-orchestrator.tsx(훅) · ui-text.ts(사용자용 문구) · generated.ts(spec 생성물)
  agents/                     scout · worker · expert · writer
  skills/jao-protocol/SKILL.md         메인 모델이 따르는 위임·핸드백 프로토콜
tools/sync_intents.py         spec JSON → generated.ts
docs/COMPARISON.md            jev-model-router 와의 비교
docs/DECISIONS.md             설계 결정 기록 D-001~D-021
docs/MEASUREMENT.md           결과 측정 방향과 경과 (지표 · 기준선 · 3단계 방법 · 측정 v3 결과)
docs/UI-REFERENCES.md         라우팅 결정을 보여 주는 UI 사례와 JAO 적용안
docs/VISIBILITY.md            서브에이전트 가시성: 지금 보이는 곳 · 기록 위치 · 연결 세션 매핑 설계안(보류)
docs/HARNESS-VS-PLUGIN.md     같은 JAO 를 플러그인 · 클래식 훅 · Agent SDK · 엔진 내장 중 어디에 구현하나
docs/ECOSYSTEM.md             awesome-jev 기준 유사 프로젝트 23개 비교와 JAO 에 추가할 것(우선순위)
```

</details>

표준을 바꾸는 순서: `spec/*.json` 수정 → `python tools/sync_intents.py` 로 `generated.ts` 재생성 → 플러그인 재로드. 준수 벡터 `spec/vectors.json` 은 구현이 통과해야 할 기준입니다.

---

## 라이선스

[PolyForm Noncommercial 1.0.0](LICENSE). 개인·학습·연구·비영리 조직의 사용과 수정·재배포는 자유이고, **상업적 사용은 허용하지 않습니다**. 상업적 이용은 저작권자와 별도 계약이 필요합니다. 재배포 시 LICENSE 의 Required Notice 줄을 함께 전달해야 합니다.

분류 백엔드 [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) 는 TypeSafe AI 의 서비스입니다. 이 프로젝트는 [claude-code-templates 의 jev-model-router](https://www.aitmpl.com/component/mods/productivity/jev-model-router) 에서 fail-open·비대칭 임계값 원칙을 이어받았고, 메인 모델 전환은 측정을 거쳐 "내려갈 때만, 가드와 함께" 열었습니다.
