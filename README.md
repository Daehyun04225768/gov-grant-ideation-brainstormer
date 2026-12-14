# gov-grant-ideation-brainstormer

정부지원사업 **트랙별 아이템 브레인스토밍 · 기획 초안 작성** 에이전트 스킬 (Aerogravity / Claude Code 스킬 형식, `SKILL.md`).

> Korean government startup/R&D grant ideation skill — 예비창업패키지(예창패), 초기창업패키지(초창패), 디딤돌 R&D, 교원·실험실창업 · PSST 사업계획서 초안 · K-Startup

## 무엇을 하나

트랙마다 심사 관점이 달라서, **트랙 선택 → 아이템 3가지 발산 → 탈락 방지 검증 → 기획 요약서(.md) 저장** 4단계를 한 번에 질문 하나씩 대화로 진행합니다. 결과물은 브레인스토밍 초안이며 신청서 본문이 아닙니다.

## 지원 트랙 (4종)

| 트랙 | 참조 파일 |
|---|---|
| 예비창업패키지 (예창패) | `references/track_psst_startup.md` |
| 초기창업패키지 (초창패) | `references/track_psst_startup.md` |
| 디딤돌 R&D (창업성장기술개발) | `references/track_rnd_didimdol.md` |
| 교원·실험실창업 | `references/track_lab_faculty.md` |

공통: `references/restricted_biz.md` (지원 제외 업종·피벗 사례). 트랙을 모르면 보유 자산을 보고 하나를 추천합니다.

## 설치

스킬 폴더를 `~/.aerogravity/skills/` 아래에 둡니다.

```bash
git clone https://github.com/Daehyun04225768/gov-grant-ideation-brainstormer.git ~/.aerogravity/skills/gov-grant-ideation-brainstormer
# 또는 다른 곳에 클론한 뒤 심볼릭 링크
ln -s "$PWD/gov-grant-ideation-brainstormer" ~/.aerogravity/skills/gov-grant-ideation-brainstormer
```

Claude Code 등 `SKILL.md` 형식을 읽는 다른 에이전트는 해당 도구의 스킬 폴더에 같은 방식으로 두면 됩니다.

## 사용 예시

1. `예창패 아이템 정하고 싶어. 나는 물류 회사 5년 다녔어.`
2. `디딤돌 R&D 과제용 기술 개발 아이디어 도출해 줘. 제조 공정 불량 검출 쪽이야.`
3. `정부지원사업 뭐가 나한테 맞는지 모르겠어. 대학 연구실에서 특허 2건 있어.`

시험용 요청은 `evals/evals.json`에 있습니다. 산출물은 현재 폴더에 `기획서_<트랙>_<아이템요약>.md`로 저장됩니다.

## 구조

```
SKILL.md          # 스킬 본문(프론트매터 name/description)
references/       # 트랙별 평가 관점·템플릿·제외 업종
evals/evals.json  # 시험 요청 3개
```

## 면책

- 지원금·수행기간·자격 요건·배점은 **공고마다 다릅니다. 반드시 최신 공고문(K-Startup 등)을 확인하세요.**
- 이 스킬은 **합격·선정을 보장하지 않습니다.** 산출물은 초안이며 신청 전 별도 검토가 필요합니다.
- 공식 기관과 무관한 비공식 도구입니다.

## 라이선스

GPL-3.0 © 2026 DAEHYUN LEE. You may use and modify this skill, but any distributed copy or modified version must be published under the same GPL-3.0 terms with source, keeping the original copyright notice.

가져다 쓰거나 수정해서 공개하는 경우 같은 GPL-3.0 조건으로 소스와 함께 공개해야 하며 원저작자 표시를 유지해야 합니다. 직접 수정한 부분의 저작권은 수정한 사람에게 있습니다.
