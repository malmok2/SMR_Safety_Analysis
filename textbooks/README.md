# 교재 원본

슬라이드 덱을 만든 교재(Word)와 그 PDF 다. 수치를 바꿔야 하면 **교재가 기준**이고, 교재와 덱을 같이 고친다.

| 교재 | 덱 | 비고 |
|---|---|---|
| `THINK Lab SMR 설계요건과 공학적안전설비 (Rev1.0).pdf` | `w02-03_smr-design-requirements` | 60쪽. **PDF 만** — 원본(원고·Word)은 `malmok2/Documents` 의 같은 이름 Rev 폴더. 거기서 다시 구우면 PDF 를 이리로 다시 복사한다 |
| `THINK Lab SMR 자료를 찾는 법과 PWR형 SMR (Rev1.0).docx` · `.pdf` | `w03-04_smr-data-and-pwr-smrs` | 81쪽 |
| `THINK Lab 물을 쓰지 않는 SMR - VHTR SFR MSR (Rev1.0 수치정정).docx` · `.pdf` | `w05a_htgr-vhtr` · `w05b_sfr` · `w06_msr` | 94쪽. 2026-10 수치 정정 반영(CHANGELOG 참조) |
| `THINK Lab 파이썬으로 만드는 SFR 안전해석 코드 (Rev2.2).docx` · `.pdf` | (덱 없음 — 실습 교재. 강의 슬라이드는 webPPTs `2026-11_w07-sfr-system-code`) | 196쪽, 그림 139개. RELAP5·MARS-KS 계통코드의 구조(1.2절), 계통 노드 구성도와 장별 위치 지도. RELAP5·MARS-KS 방식으로 입력 덱에 체적·접합부를 하나씩 정의해 30 MWt 풀형 SFR 계통코드를 짓고, 벤치마크 B1–B5·사고 4종·오리피스 민감도까지. 원고·실습 코드(`code/minisys`)는 `malmok2/Documents` 의 같은 이름 Rev 폴더 |

**PDF 는 Word 에서 굽는다** — 손으로 고치지 않는다. Word 를 고치면 PDF 도 다시 구워 같이 커밋한다.
`malmok2/Documents` 의 교재 키트로 굽는다(LibreOffice 가 목차를 채우고 Pretendard 를 심는다):

```bash
python3 "<Documents>/_kit/scripts/topdf.py" "<교재>.docx" "<교재>.pdf"
```

LibreOffice Math 가 없으면 PDF 에서 수식이 전부 사라진다(키트 `cloud/setup.sh` 가 함께 깐다).

MS World 「수업」 화면이 이 PDF 를 **파일 이름으로** 찾아 주차마다 「교재」 단추를 단다
(`malmok2/MSWorld` 의 `src/data/courses.ts`). 이름을 바꾸면 그쪽도 고친다 — 안 고치면 단추 대신
「교재 PDF 를 찾지 못했습니다」가 뜬다.

이 폴더는 GitHub Pages(`docs/`)로 서빙되지 않는다. 저장소가 공개이므로 GitHub 에서는 누구나 받을 수 있다.
