# ULTRApowers — share post v2 (EN + KO)

> codex 교차평가 반영: 정확성 6정정 · 담백 제목 · mechanism-first · safety model · v0.1 한계 명시.
> 사용자 결정: dogfood(크리덴셜) 증거 제외 · 레포 private 유지(일반 기술 writeup, **Show HN 아님**).

---

## English  *(general technical writeup — repo private for now)*

**Title:** I added a Codex review gate + cross-session memory to Claude Code

I've been living in Claude Code, and kept hitting one failure mode: **once the plan is wrong, the agent gets really good at building the wrong thing.** A single model also tends to share its own blind spots — it reviews its own plan with the same biases that wrote it.

So I built a layer on top of obra's `superpowers` (kept as the backbone) that brings in a **second model (Codex/GPT) as an adversarial reviewer.** I call it ULTRApowers — homage to superpowers plus my own extensions.

**The core loop — a "Phase 0 Gate" before any code:** `Intake → Prior-art → Plan → Escalation`
- **Intake** — the agent re-questions me: intent, needs, success criteria; what I *mean* vs. what I literally typed.
- **Prior-art** — it surveys competitors/refs/prior projects and benchmarks against them, for *my* constraints.
- **Plan** — tags each sub-item converge / diverge / hybrid.
- **Escalation** — picks how much firepower + Codex's sandbox level.

**The review gate (`/kickoff`):** Claude writes the plan → Codex cold-reviews it (plan-first; it reads code only to fact-check a claim) → a `VERDICT: APPROVED / REVISE` loop until it converges (capped at 4 rounds). Two models from different labs don't share *all* the same blind spots, so one tends to catch what the other gets confidently wrong. It **reduces** that failure mode — I'm not claiming it eliminates it.

```bash
# what /kickoff runs under the hood — read-only + web search, foreground (visible):
codex exec -s read-only -c 'tools.web_search=true' \
  "Adversarially review this plan. Find where it fails in production, wrong scope,
   unstated assumptions. No compliments. End with: VERDICT: APPROVED or VERDICT: REVISE" < plan.md
```

In the highest-leverage phases (Phase 0 / research / planning / wrap-up), the rules ask *both* models to do their own subagent + web-search research in parallel, then converge. (The kickoff council itself is serial: draft → review → revise.)

**Safety model** (skeptics care about blast radius): Codex is `read-only` + web search during planning/review; `workspace-write` only for implementation; `danger-full-access` only in isolated throwaway environments.

**Cross-session memory:** a `~/main` command-center holds shared assets; a session-start hook injects recent cross-folder context (metadata pointers, not full transcripts), and every turn is archived to markdown. Reopen in any folder and it reconnects to recent context + links to full logs.

**Auto tech reports:** when I run `/techreport`, it writes a troubleshooting/changelog report; a SessionEnd hook then auto-commits + pushes it to a private repo (gated on a marker, so no noise).

**Wrap-up scoring:** before shipping — a competitor matrix + a multi-persona cold rubric (expert/novice/reviewer/customer).

**The actual point — discipline, not tools:** the principle I took from the masters is *"no over-engineering — the real leverage is your `CLAUDE.md` + the work loop + hooks, not flashy tools."* There's a lot of tooling here, but the core is a repeatable, disciplined loop.

**Limitations:** repo is private for now; `install.sh` is location-independent (clone anywhere; `COMMAND_CENTER` env for the memory/log home), but WSL chromium libs aren't bundled in the repo (install separately for vcheck/demo). Requires Claude Max + Codex Pro. Happy to go deeper on any piece.

---

## 한국어  *(일반 기술 공유글 — 레포 일단 private)*

**제목:** Claude Code에 Codex 리뷰 게이트 + 세션 간 기억을 붙였다

Claude Code를 계속 쓰면서 한 실패모드에 반복해 부딪혔다: **계획이 틀리면, 에이전트는 틀린 걸 아주 잘 만든다.** 그리고 단일 모델은 자기 맹점을 공유한다 — 계획을 쓴 그 편향으로 자기 계획을 리뷰한다.

그래서 obra의 `superpowers`(백본 유지) 위에, **두 번째 모델(Codex/GPT)을 적대적 리뷰어로** 들이는 레이어를 만들었다. 이름은 ULTRApowers — superpowers 오마주 + 내 확장.

**핵심 루프 — 코드 전 "Phase 0 Gate":** `Intake → Prior-art → Plan → Escalation`
- **Intake** — 에이전트가 재질의: 의도·니즈·성공기준, 내가 *친 것* vs 진짜 *원하는 것*.
- **Prior-art** — 경쟁자·레퍼런스·선행 프로젝트 조사 후 *내 조건*에 맞춰 벤치마킹.
- **Plan** — 각 항목 수렴/발산/하이브리드 태그.
- **Escalation** — 화력 + Codex sandbox 수위 결정.

**리뷰 게이트(`/kickoff`):** Claude가 계획 → Codex가 차갑게 리뷰(plan-first, 주장 확인할 때만 코드 읽음) → `VERDICT: APPROVED/REVISE` 루프로 수렴(최대 4R). 다른 랩의 두 모델은 *모든* 맹점을 공유하진 않아서, 한쪽이 자신있게 틀린 걸 다른 쪽이 잡는 경향. 그 실패모드를 *줄이는* 거지 없앤다고 주장하진 않는다.

```bash
# /kickoff 내부 — read-only + 웹검색, 포그라운드(가시):
codex exec -s read-only -c 'tools.web_search=true' \
  "이 계획을 적대적으로 검토하라. 프로덕션 실패 지점·잘못된 범위·숨은 가정을 찾아라.
   칭찬 금지. 끝에: VERDICT: APPROVED 또는 VERDICT: REVISE" < plan.md
```

레버리지 큰 단계(Phase 0·리서치·기획·마무리)에선 규칙상 *양쪽* 모델이 각자 서브에이전트+웹검색을 병렬로 돌리고 수렴한다. (kickoff council 자체는 순차: 초안→리뷰→수정.)

**안전 모델**(회의적 독자는 blast radius를 본다): Codex는 기획/리뷰 중 `read-only`+웹검색, 구현만 `workspace-write`, `danger-full-access`는 격리 환경만.

**세션 간 기억:** `~/main` 커맨드센터가 공유 자산을 갖고, 세션 시작 훅이 폴더 무관 최근 맥락(전체 대화 아니라 메타 포인터)을 주입, 매 턴이 markdown 아카이브. 어느 폴더서 다시 열어도 최근 맥락 + 로그 링크로 재연결.

**자동 기술보고서:** `/techreport`를 실행하면 트러블슈팅·변경로그 보고서를 쓰고, SessionEnd 훅이 마커가 있을 때 private 레포에 자동 commit+push(마커 게이트라 노이즈 없음).

**마무리 채점:** 출하 전 — 경쟁자 매트릭스 + 다중 페르소나 냉정 루브릭.

**진짜 핵심 — 도구가 아니라 규율:** 거장들에게서 가져온 원칙 — *"과적 금지, 진짜 레버리지는 `CLAUDE.md`+작업루프+hooks지 화려한 도구가 아니다."* 도구는 많지만 핵심은 반복 가능한 규율 루프.

**한계:** 레포 일단 private; `install.sh`는 위치 독립(어디에 clone하든·메모리/로그 홈은 `COMMAND_CENTER` env), 단 WSL chromium 라이브러리는 레포 미번들(vcheck/demo용 별도 설치). Claude Max + Codex Pro 필요.
