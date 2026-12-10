# hana-axile-plugins (비공개)

AXile Crew 교육용 Claude 조직 플러그인 등록 저장소입니다. 하나캐피탈 AX추진TFT.

- `.claude-plugin/marketplace.json`이 플러그인 **hana-daily-kit**(팀 데일리 키트)를 등록합니다.
- 플러그인 원본은 공개 템플릿 저장소 https://github.com/ingstats/daily-template 의 `kit/` 폴더입니다(git-subdir). 이 저장소에는 등록 파일만 둡니다.
- Claude 조직 설정 › Plugins & skills › Add › Sync from GitHub로 이 저장소를 등록합니다(조직 동기화는 비공개 저장소만 받음).
- **배포 방법**: 새 브랜치(예 `release/v1.6.1`)에서 `source.sha`에 daily-template의 배포할 커밋(40자)과 `version`을 적고, **PR을 만들어 main에 병합**하면 조직 동기화가 자동으로 돕니다.
  main에 직접 push하면 동기화가 돌지 않습니다. 동기화가 안 돌았으면 조직 설정 › 플러그인 및 Skills › 마켓플레이스에서 「Re-sync」를 누릅니다.
  daily-template에 푸시만 해서는 교육생 플러그인이 바뀌지 않습니다.
- 현재 배포: 키트 v1.6.4 = daily-template b29acb8 (v1.6.4: 설문 스킬 이름 survey-1st-1208로 정리, /survey_1st_1208 입력도 실행. v1.6.3: 설문 스킬 이름 survey_1st_1208로 변경, 안내문 1인 1회 줄 제거. v1.6.2: /survey 안내문 간결화, 페이지 자동 열기 시도 제거. v1.6.1: 배포 절차 정정, v1.6.0 재배포. v1.6.0: /survey 정기모임 설문 페이지 열기 스킬 추가. v1.5.5: 인사 섹션 id 수정, 추천 지표 9종 1년치 템플릿 포함, 텔레그램 아이디 32자 규칙·점검 재실행. 이전부터: 텔레그램 배포, 지표 Claude 직접 수집 6종, 받는 시각 선택, AXile Crew 작업계획 자동 기록, 본부·팀 조직표 18개 팀, 6단계: 첫 호 미리보기 및 피드백 후 텔레그램 연동, 입력 양식)
