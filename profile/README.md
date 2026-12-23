<p><img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/banner.png" alt="여러 동행자의 대화를 기억하는 여행 동행 에이전트. 민재의 못 먹는 음식, 이번 여행의 식사비 합의, 소은의 오늘만 짧은 도보 한도를 대화에서 기억하는 예시." width="100%"></p>

친구들과 여행을 준비하면 조건은 단체 대화 곳곳에 흩어집니다.<br>
누구는 생선을 못 먹고, 예산은 이번 여행에만 정한 것이고, "오늘은 조금만 걷자"는 말은 오늘만 유효합니다.

이 에이전트는 그 대화에서 **사람, 적용 범위, 기간, 정정**을 구분해 기억합니다.<br>
이번에 함께 가는 사람과 지금 일정에 맞는 조건만 골라 저녁 식당이나 관광지를 제안합니다.

## 앱 화면

<table>
  <tr>
    <th width="25%" nowrap>대화에서 찾은 기억</th>
    <th width="25%" nowrap>기억을 반영한 제안</th>
    <th width="25%" nowrap>일정 지연 알림</th>
    <th width="25%" nowrap>변경안 확인</th>
  </tr>
  <tr>
    <td width="25%"><img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/app-memories.png" alt="가람의 방문 경험과 못 먹는 음식이 원문 문장과 함께 표시된 기억 화면" width="100%"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/app-proposal.png" alt="근거가 된 기억을 보여 주며 채소 식당을 제안하는 일정 초안 화면" width="100%"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/app-delay.png" alt="예상 지연 약 12분을 알리는 오늘의 여행 화면" width="100%"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/app-replan.png" alt="빠지는 일정과 추가되는 일정을 비교하는 변경안 화면" width="100%"></td>
  </tr>
  <tr>
    <td width="25%" align="center" nowrap>원문 근거를 보고<br>고치거나 지우기</td>
    <td width="25%" align="center" nowrap>제안에 쓴 기억을<br>함께 표시</td>
    <td width="25%" align="center" nowrap>앱을 쓰는 동안<br>위치로 지연 확인</td>
    <td width="25%" align="center" nowrap>수락한 뒤에만<br>일정에 반영</td>
  </tr>
</table>

화면 속 인물, 대화, 장소는 모두 합성 데이터입니다.

## 기억하는 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/flow-dark.png">
  <img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/flow-light.png" alt="단체 대화에서 LLM이 기억을 추출하고, 규칙으로 원문 근거와 주체를 검증해 저장한 뒤, 계획 요청이 오면 참여자, 범위, 기간 규칙으로 기억을 선택해 LLM이 계획을 생성하는 흐름." width="100%">
</picture>

LLM은 대화에서 기억을 뽑을 때와 계획을 만들 때만 씁니다.<br>
저장하고 고르는 일은 정해진 규칙이 맡아서, 저장된 기억이 같으면 같은 요청에 늘 같은 기억이 쓰입니다.<br>
생성기는 장소를 제안하거나, 확인 질문을 하거나, 맞는 후보가 없다고 답합니다.

## 평가 결과

기억 방식만 바꾸고 계획 생성 모델, 후보 장소, 기억 분량(최대 20개, 1,500토큰)은 똑같이 맞춰 비교했습니다.

| 방식 | 기억하는 방법 |
| --- | --- |
| B0 | 기억 없이 현재 요청만 사용 |
| B1-profile | 사람별 프로필을 대화마다 갱신 |
| B1-mem0 | 범용 기억 프레임워크 Mem0의 기본 설정, 임베딩 검색 |
| **B2 (우리 방식)** | 사람, 범위, 기간, 정정을 구분해 저장하고 규칙으로 선택 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/results-dark.png">
  <img src="https://raw.githubusercontent.com/Agents-KHU/.github/main/profile/assets/results-light.png" alt="유효 계획 성공률은 B0 13.8%, B1-profile 85.3%, B1-mem0 40.7%, B2 95.3%. 객관식 기억 정답률은 B0 0%, B1-profile 85.6%, B1-mem0 22.5%, B2 98.7%." width="100%">
</picture>

B2와 B1-profile의 차이는 이번 여행에만 적용되는 합의와 임시 예외에서 가장 컸습니다.

평가에는 직접 만든 한국어 합성 대화(일행 35개, 발화 6,567개, 요청 350개)를 썼습니다.<br>
위 수치는 그중 최종 평가용 150개 요청의 결과입니다.<br>
실제 사용자의 대화로는 평가하지 않았고, 정답 기준과 B2 규칙을 같은 팀이 설계했습니다.

## 저장소

| 저장소 | 내용 | 기술 |
| --- | --- | --- |
| [App](https://github.com/Agents-KHU/App) | iOS·Android 앱 | React Native, Expo, TypeScript |
| [Server](https://github.com/Agents-KHU/Server) | API 서버, 기억 시스템, 평가 데이터와 실험 도구 | Python, FastAPI, SQLite |

두 저장소는 현재 비공개라 팀원만 열 수 있습니다.

## 팀

| 이름 | 맡은 일 |
| --- | --- |
| [신정안](https://github.com/SJA-03) (팀장) | 기획, 평가 데이터 설계, B2 기억 시스템, 실험 실행기 |
| [곽민서](https://github.com/rhkralstj) | B1 기억 시스템 두 가지, 실험 실행과 결과 분석 |
| [최상규](https://github.com/csa906) | 앱과 서버, 계획 생성기, 위치 기반 변경안, 데이터 버전 관리 |

경희대학교 2026학년도 2학기 캡스톤디자인 프로젝트입니다.
