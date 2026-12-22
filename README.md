# POMFS Release History

이 저장소는 POMFS의 공개 릴리즈 히스토리입니다.

각 항목은 private source repo의 release metadata에서 생성되며, 공개 가능한 요약만 포함합니다. iOS, Android, Web, Backend, Data Pipeline, Operations 변경을 시간순으로 모아 보여줍니다.

공개 노트에는 source code, 내부 경로, 개인 이메일, private infrastructure detail, token/key, raw commit hash, sensitive security detail을 포함하지 않습니다.

상세 항목에는 Summary, Changes, Known Issues가 있으며, 시간이 확인된 항목은 `Released at`을 함께 표시합니다.

## About P.O.MFS Dev Team

P.O.MFS Dev Team은 P.O.MFS와 MiSFY 생태계를 설계하고 운영하는 제품·엔지니어링 팀입니다. 커뮤니티 앱, 백엔드/API, 데이터 파이프라인, 운영 자동화, AI 기반 개발 워크플로우, 오픈소스 도구를 함께 만들며 실제 서비스 운영에서 검증된 개선 사항을 공개 가능한 형태로 정리합니다.

이 공개 릴리즈 히스토리는 P.O.MFS Dev Team의 David Kwon이 만들고 관리합니다. P.O.MFS 공식 홈페이지는 [prideofmisfits.com](https://www.prideofmisfits.com)입니다.

## AI Lifetime Token Usage

Codex와 Claude Code의 전체 누적 토큰량입니다. 로컬 세션 로그는 시간이 지나면 정리되므로, 정리와 무관하게 누적값이 단조 증가(감소하지 않음)하도록 영구 ledger로 보존합니다. 각 값은 매일 갱신되는 정적 스냅샷이며(Snapshot = 집계 시각, Last activity = 마지막 사용 시각), Weekly/Monthly는 최근 기간 윈도 값입니다. 집계 방식을 바로잡은 경우에는 해당 표 위에 보정 내용과 보정 전 공개값을 함께 표기합니다.

### Codex

Codex 전체 누적 토큰량입니다. 이 값은 실시간 대시보드가 아니라 public release notes가 갱신될 때 함께 기록되는 정적 스냅샷입니다.

> 집계 방식 보정(2026-09-15): 보관(archived) 처리된 세션 로그가 집계에서 빠져 있어 포함했습니다. 보정 전 공개값은 12,934,864,490 tokens였습니다.

<table>
  <tr>
    <th align="left">Snapshot</th>
    <td>2026-12-22 10:00 KST</td>
  </tr>
  <tr>
    <th align="left">Last activity</th>
    <td>2026-11-05 01:01 KST</td>
  </tr>
  <tr>
    <th align="left">Scope</th>
    <td>Codex session logs (active + archived)</td>
  </tr>
  <tr>
    <th align="left">Sessions</th>
    <td>1,700 sessions</td>
  </tr>
  <tr>
    <th align="left">Cumulative total</th>
    <td><strong>13,081,229,534 tokens</strong></td>
  </tr>
  <tr>
    <th align="left">Input</th>
    <td>13,024,292,009 tokens</td>
  </tr>
  <tr>
    <th align="left">Cached input</th>
    <td>12,431,978,880 tokens</td>
  </tr>
  <tr>
    <th align="left">Output</th>
    <td>56,937,525 tokens</td>
  </tr>
  <tr>
    <th align="left">Reasoning output</th>
    <td>22,340,779 tokens</td>
  </tr>
</table>

<table>
  <tr>
    <th align="left">Scale</th>
    <th align="left">Usage Graph</th>
    <th align="right">Percent</th>
  </tr>
  <tr>
    <td>13,100,000,000 tokens</td>
    <td><code>████████████████████</code></td>
    <td align="right">99.9%</td>
  </tr>
</table>

### Claude Code

Claude Code 전체 누적 토큰량입니다. 이 값은 Claude Code session logs를 응답 메시지 단위로 중복 제거해 집계한 정적 스냅샷입니다. 대화 세션과 자동화 레인(비대화형 실행)을 나누어 표기하며, Weekly·Monthly·Daily avg는 같은 집계 대상·같은 기준으로 계산합니다.

> 집계 방식 보정(2026-09-15): 응답 1건이 로그에 여러 줄로 기록되어 중복 합산되던 문제를 응답 메시지 단위 중복 제거로 바로잡고, 집계에서 빠져 있던 세션 로그를 포함했습니다. 로그가 남아 있지 않은 2026-08-06 이전 기간은 남아 있는 로그에서 측정한 중복 비율을 적용한 추정치입니다. 보정 전 공개값은 69,843,429,729 tokens였습니다.

> 집계 범위 보정: 자동화 레인(사람이 대화하지 않고 자동으로 도는 실행)은 세션 로그가 남지 않아 이전 집계에서 빠져 있었습니다. 2026-08-25부터의 레인 실행분을 실행 결과 기록에서 복원해 포함했고, 그 이전 레인 사용량은 복구할 수 없습니다. 이전에 집계되지 않던 대화 계정 한 곳의 2026-09-08~2026-10-01 구간은 보존본으로 소급 반영했으며, 2026-10-01 이후 그 계정의 대화는 기록이 남지 않아 포함되지 않았습니다.

> 집계 범위 보정(콘솔 사용량): 로그가 남아 있지 않은 2026-03-07~2026-04-21 구간의 Claude Code 전용 API 키 사용분은 Anthropic 콘솔 사용량 내보내기에서 반영했습니다. 2026-04-22 이후 같은 키 사용분은 세션 로그에 이미 집계되어 있어 중복을 피하려고 더하지 않았습니다. Claude Code 외 API 키 사용분 391,466,684 tokens(2026-03-11~2026-10-19, 콘솔 사용량 기준)는 위 누적에 포함하지 않고 별도로 표기합니다.

<table>
  <tr>
    <th align="left">Snapshot</th>
    <td>2026-12-22 10:00 KST</td>
  </tr>
  <tr>
    <th align="left">Last activity</th>
    <td>2026-12-22 09:47 KST</td>
  </tr>
  <tr>
    <th align="left">Scope</th>
    <td>Claude Code session logs (deduplicated per message) + automation lane runs (one per session)</td>
  </tr>
  <tr>
    <th align="left">Session files</th>
    <td>8,381 files</td>
  </tr>
  <tr>
    <th align="left">Assistant messages</th>
    <td>294,579 messages</td>
  </tr>
  <tr>
    <th align="left">Cumulative total</th>
    <td><strong>94,978,054,870 tokens</strong></td>
  </tr>
  <tr>
    <th align="left">Input</th>
    <td>85,870,673 tokens</td>
  </tr>
  <tr>
    <th align="left">Cache creation</th>
    <td>2,305,386,777 tokens</td>
  </tr>
  <tr>
    <th align="left">Cache read</th>
    <td>92,132,938,115 tokens</td>
  </tr>
  <tr>
    <th align="left">Output</th>
    <td>453,859,305 tokens</td>
  </tr>
  <tr>
    <th align="left">Weekly 7d</th>
    <td>2,155,950,674 tokens</td>
  </tr>
  <tr>
    <th align="left">Monthly 30d</th>
    <td>21,310,830,396 tokens</td>
  </tr>
  <tr>
    <th align="left">Daily avg</th>
    <td>710,361,013 tokens/day (Monthly 30d ÷ 30)</td>
  </tr>
</table>

<table>
  <tr>
    <th align="left">Source</th>
    <th align="right">Cumulative</th>
    <th align="right">Weekly 7d</th>
    <th align="right">Monthly 30d</th>
    <th align="right">Daily avg (30d÷30)</th>
  </tr>
  <tr>
    <td>대화 세션</td>
    <td align="right">82,930,235,205</td>
    <td align="right">1,990,295,188</td>
    <td align="right">17,346,537,992</td>
    <td align="right">578,217,933</td>
  </tr>
  <tr>
    <td>자동화 레인</td>
    <td align="right">11,975,445,292</td>
    <td align="right">165,655,486</td>
    <td align="right">3,964,292,404</td>
    <td align="right">132,143,080</td>
  </tr>
  <tr>
    <td>콘솔 API(Claude Code 키)</td>
    <td align="right">72,374,373</td>
    <td align="right">0</td>
    <td align="right">0</td>
    <td align="right">0</td>
  </tr>
</table>

별도 집계 — Claude API(Claude Code 외): **391,466,684 tokens** (위 Claude Code 누적에 포함되지 않음)

<table>
  <tr>
    <th align="left">Scale</th>
    <th align="left">Usage Graph</th>
    <th align="right">Percent</th>
  </tr>
  <tr>
    <td>95,000,000,000 tokens</td>
    <td><code>████████████████████</code></td>
    <td align="right">100.0%</td>
  </tr>
</table>

## Latest

| Date | Version | Component | Summary |
|---|---|---|---|
| 2026-12-21 | [r1.56.209](releases/2026-12-21_r1.56.209_web_invitation-code-regeneration-blocked.md) | Web | 이미 발급된 초대 코드를 새로 받는 기능이 제한되어, 초대 코드가 한 번 발급된 뒤에는 바뀌지 않습니다. |
| 2026-12-19 | [r1.56.208](releases/2026-12-19_r1.56.208_web_show-cancel-refund-safeguards.md) | Web | 공연 취소와 회원 탈퇴 상황에서 환불이 더 정확하게 처리되도록 보강했습니다. |
| 2026-12-19 | [r1.56.207](releases/2026-12-19_r1.56.207_web_instagram-connect-button-fix.md) | Web | 인스타그램 연결 중 다른 앱으로 나갔다 돌아오면 연결 버튼이 눌리지 않던 문제를 해결했습니다. |
| 2026-12-19 | [r1.56.206](releases/2026-12-19_r1.56.206_web_artist-invite-benefits-and-links.md) | Web | 아티스트가 지인을 초대하고 혜택을 받을 수 있도록 초대 화면과 공유 링크가 개선되었습니다. |
| 2026-12-11 | [r1.56.205](releases/2026-12-11_r1.56.205_web_instagram-connect-app-return.md) | Web | 인스타그램 계정을 연동한 뒤 MiSFY 앱으로 돌아오는 과정을 더 안정적으로 개선했습니다. |
| 2026-12-07 | [3.0.7 (27)](releases/2026-12-07_3.0.7-27_android_android-live-broadcast-microphone.md) | Android | 안드로이드 앱에서 라이브 송출 시 마이크를 사용할 수 있도록 준비했습니다. |
| 2026-12-06 | [r1.56.204](releases/2026-12-06_r1.56.204_web_ticket-list-stable-order.md) | Web | 티켓 목록과 결제 완료 화면에서 티켓이 항상 같은 순서로 보이도록 개선했습니다. |
| 2026-12-05 | [r1.56.203](releases/2026-12-05_r1.56.203_web_tab-navigation-display-fix.md) | Web | 탭을 이동할 때 화면 표시가 어색하던 문제를 바로잡았습니다. |
| 2026-12-05 | [r1.56.202](releases/2026-12-05_r1.56.202_web_guest-list-application-upgrade.md) | Web | 게스트 리스트 신청 양식이 풍부해지고, 마감과 검토 안내가 더 정확해졌습니다. |
| 2026-12-04 | [r1.56.201](releases/2026-12-04_r1.56.201_web_faster-discover-loading.md) | Web | 발견 화면이 더 빠르게 열리도록 불러오는 방식을 개선했습니다. |
| 2026-12-02 | [r1.56.200](releases/2026-12-02_r1.56.200_web_refund-deadline-timezone.md) | Web | 환불 마감 시각이 공연장이 있는 지역의 시간대로 계산됩니다. |
| 2026-12-02 | [r1.56.199](releases/2026-12-02_r1.56.199_web_settlement-payout-date-display.md) | Web | 정산 화면에서 다음 지급 예정일과 지급 보류 표시가 실제 지급 기준에 맞게 보입니다. |
| 2026-12-02 | [r1.56.198](releases/2026-12-02_r1.56.198_web_signup-instagram-and-post-guidance.md) | Web | 가입 첫 단계에서 인스타그램 아이디를 고를 수 있고, 게시와 계좌 연결 실패 시 이유를 안내합니다. |
| 2026-12-02 | [r1.56.197](releases/2026-12-02_r1.56.197_web_profile-photo-original-and-genre-name.md) | Web | 프로필 사진이 원본 비율로 더 자연스럽게 보이고, 장르 이름이 정리되었습니다. |
| 2026-12-02 | [r1.56.196](releases/2026-12-02_r1.56.196_web_mixcloud-artist-application.md) | Web | 아티스트 등급 신청과 공연 카드 링크에서 Mixcloud를 사용할 수 있습니다. |
| 2026-11-30 | [r1.56.195](releases/2026-11-30_r1.56.195_web_search-video-posts-fix.md) | Web | 검색 결과에서 영상이 포함된 게시물이 빠지지 않고 표시되도록 수정했습니다. |
| 2026-11-30 | [r1.56.194](releases/2026-11-30_r1.56.194_web_venue-owner-profile-fix.md) | Web | 공연장 주인을 눌렀을 때 프로필 화면이 정상적으로 열리도록 개선했습니다. |
| 2026-11-27 | [r1.56.193](releases/2026-11-27_r1.56.193_web_home-hero-youtube-alerts-and-security.md) | Web | 홈 화면의 영상 표시와 새 영상 알림을 정리하고 보안을 강화했습니다. |
| 2026-11-24 | [r1.56.192](releases/2026-11-24_r1.56.192_web_posting-security-hardening.md) | Web | 공연 및 피드 글을 작성하고 수정하는 과정의 보안을 강화했습니다. |
| 2026-11-10 | [r1.56.191](releases/2026-11-10_r1.56.191_web_service-stability-and-experience-improvements.md) | Web | 앱 전반의 화면 사용성과 서비스 안정성을 개선했습니다. |
| 2026-11-09 | [r1.56.190](releases/2026-11-09_r1.56.190_web_ranking-stability.md) | Web | 이용자가 몰리는 시간대에도 랭킹이 안정적으로 표시되도록 개선했습니다. |
| 2026-11-09 | [r1.56.189](releases/2026-11-09_r1.56.189_web_security-hardening.md) | Web | 로그인과 협업 정보 보호를 위해 보안을 강화했습니다. |
| 2026-10-28 | [r1.56.188](releases/2026-10-28_r1.56.188_web_super-admin-recognition.md) | Web | 관리 화면에서 슈퍼관리자 권한이 항상 정확하게 표시되도록 개선했습니다. |
| 2026-10-28 | [r1.56.187](releases/2026-10-28_r1.56.187_web_new-member-push-default-off.md) | Web | '새로운 회원' 알림의 기본 설정을 꺼짐으로 바꿨습니다. |
| 2026-10-26 | [3.0.7 (25)](releases/2026-10-26_3.0.7-25_android_android-3-0-7-new-address.md) | Android | 안드로이드 앱이 새 접속 환경으로 연결되도록 업데이트했습니다. |
| 2026-10-26 | [r1.56.186](releases/2026-10-26_r1.56.186_web_security-hardening.md) | Web | 로그인, 명단 조회, 기록 관리 전반의 보안과 개인정보 보호를 강화했습니다. |
| 2026-10-26 | [r1.56.185](releases/2026-10-26_r1.56.185_web_venue-info-privacy-and-alerts.md) | Web | 공연장 화면의 공개 정보 범위를 정리하고 알림 표시를 개선했습니다. |
| 2026-10-26 | [r1.56.184](releases/2026-10-26_r1.56.184_web_poster-full-display.md) | Web | 공연 포스터가 잘리지 않고 4:5 비율로 전체가 보이도록 개선했습니다. |
| 2026-10-25 | [r1.56.183](releases/2026-10-25_r1.56.183_web_speed-and-security.md) | Web | 화면 로딩 속도를 개선하고 보안을 강화했습니다. |
| 2026-10-25 | [r1.56.182](releases/2026-10-25_r1.56.182_web_settlement-and-refund-clarity.md) | Web | 정산 시작 안내와 환불 상태 표시를 더 정확하게 다듬었습니다. |
| 2026-10-25 | [r1.56.181](releases/2026-10-25_r1.56.181_web_genre-and-visitor-view.md) | Web | 가입·공연장 신청의 장르 선택지를 통일하고 방문자 화면을 정돈했습니다. |
| 2026-10-25 | [r1.56.180](releases/2026-10-25_r1.56.180_web_sharing-and-address-fixes.md) | Web | 프로필 공유 미리보기와 옛 주소 이동, 로그인 복귀 동작을 바로잡았습니다. |
| 2026-10-25 | [r1.56.179](releases/2026-10-25_r1.56.179_web_artist-drop-profile-editing.md) | Web | 아티스트 드롭과 프로필에서 직접 수정할 수 있는 항목이 크게 늘었습니다. |
| 2026-10-25 | [r1.56.178](releases/2026-10-25_r1.56.178_web_audio-player.md) | Web | 음악을 앱 어디에서든 이어서 들을 수 있는 공용 오디오 플레이어와 미니 플레이어가 추가되었습니다. |
| 2026-10-24 | [3.0.7 (25)](releases/2026-10-24_3.0.7-25_android_android-app-misfy-links.md) | Android | app.misfy.ai 주소의 링크를 안드로이드 앱에서 바로 열 수 있습니다. |
| 2026-10-24 | [r1.56.177](releases/2026-10-24_r1.56.177_web_security-hardening.md) | Web | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-10-24 | [r1.56.176](releases/2026-10-24_r1.56.176_web_new-share-link-address.md) | Web | 공유 링크와 미리보기의 대표 주소가 app.misfy.ai로 바뀌었습니다. |
| 2026-10-24 | [r1.56.175](releases/2026-10-24_r1.56.175_web_maintenance-notice-screen.md) | Web | 서비스 업데이트나 일시적인 장애 시 오류 화면 대신 점검 안내 화면이 표시됩니다. |
| 2026-10-24 | [r1.56.174](releases/2026-10-24_r1.56.174_web_service-reservation-refund.md) | Web | 서비스 예약 주문을 운영자가 환불할 수 있고, 예약 정보와 금액이 더 알아보기 쉽게 표시됩니다. |
| 2026-10-23 | [r1.56.173](releases/2026-10-23_r1.56.173_web_share-image-notification-security.md) | Web | 공유 이미지 생성과 알림 수신 설정을 바로잡고 보안을 강화했습니다. |
| 2026-10-23 | [r1.56.172](releases/2026-10-23_r1.56.172_web_profile-and-share-page-updates.md) | Web | 공연장 프로필과 공유 페이지의 구성과 화면 대응을 개선했습니다. |
| 2026-10-23 | [r1.56.171](releases/2026-10-23_r1.56.171_web_screen-display-improvements.md) | Web | 여러 화면에서 잘못 보이던 표시를 바로잡고 공연장 관련 화면의 불러오기 속도를 개선했습니다. |
| 2026-10-23 | [r1.56.170](releases/2026-10-23_r1.56.170_web_project-and-keyboard-fixes.md) | Web | 프로젝트 모집과 입력 화면에서 발생하던 여러 불편을 바로잡았습니다. |
| 2026-10-23 | [r1.56.169](releases/2026-10-23_r1.56.169_web_ops-event-management-upgrade.md) | Web | 운영자가 공연을 더 쉽게 찾고 수정할 수 있도록 공연 관리 화면을 개편했습니다. |
| 2026-10-23 | [r1.56.168](releases/2026-10-23_r1.56.168_web_live-concert-push-and-explore.md) | Web | 관심 장르의 공연 실황을 저녁에 알려 드리는 알림이 새로 생겼습니다. |
| 2026-10-21 | [r1.56.167](releases/2026-10-21_r1.56.167_web_private-venue-review-ratings.md) | Web | 공연장 리뷰의 별점이 다른 이용자에게 공개되지 않도록 바뀌었고, 리뷰 작성 화면에서 이를 안내합니다. |
| 2026-10-20 | [3.0.7 (25)](releases/2026-10-20_3.0.7-25_android_android-new-address-rollout.md) | Android | 안드로이드 앱이 새 서비스 주소로 접속하도록 업데이트되었습니다. |
| 2026-10-20 | [r1.56.166](releases/2026-10-20_r1.56.166_web_promoter-label-dashboard.md) | Web | 프로모터와 레이블 계정의 대시보드 이동과 공개 카드 표시를 개선했습니다. |
| 2026-10-20 | [r1.56.165](releases/2026-10-20_r1.56.165_web_venue-pages-privacy-and-permissions.md) | Web | 공연장 화면의 정보 노출과 권한 확인을 정비하고 보안을 강화했습니다. |
| 2026-10-20 | [r1.56.164](releases/2026-10-20_r1.56.164_web_poster-full-display.md) | Web | 공연 포스터가 잘리지 않고 원본 모습 그대로 보이도록 개선했습니다. |
| 2026-10-18 | [r1.56.163](releases/2026-10-18_r1.56.163_web_app-login-and-official-address.md) | Web | 앱에서의 로그인 과정과 공식 주소 안내를 개선했습니다. |
| 2026-10-18 | [r1.56.162](releases/2026-10-18_r1.56.162_web_security-hardening.md) | Web | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-10-18 | [r1.56.161](releases/2026-10-18_r1.56.161_web_unified-genre-choices.md) | Web | 가입과 공연장 신청 화면의 장르 선택지를 하나의 기준으로 통일했습니다. |
| 2026-10-17 | [r1.56.160](releases/2026-10-17_r1.56.160_web_login-stability-improvements.md) | Web | 이미 로그인된 상태에서 Studio로 이동할 때 오류 화면이 나타나던 문제를 해결했습니다. |
| 2026-10-17 | [r1.56.159](releases/2026-10-17_r1.56.159_web_public-card-links-section.md) | Web | 공개 카드의 링크 섹션이 'SNS 링크' 설정과 별개로 표시되도록 개선했습니다. |
| 2026-10-16 | [r1.56.158](releases/2026-10-16_r1.56.158_web_old-profile-link-redirect.md) | Web | 프로필 아이디를 바꾼 뒤에도 이전 프로필 주소로 접속하면 새 주소로 자동 연결됩니다. |
| 2026-10-15 | [r1.56.157](releases/2026-10-15_r1.56.157_web_payment-status-accuracy.md) | Web | 주문 결제 상태와 판매자 정산 관련 알림 처리의 정확도를 높였습니다. |
| 2026-10-15 | [r1.56.156](releases/2026-10-15_r1.56.156_web_artist-drop-multi-cover.md) | Web | 아티스트 드롭 편집 화면에서 커버 설정이 여러 장 커버 방식으로 통일되었습니다. |
| 2026-10-14 | [r1.56.155](releases/2026-10-14_r1.56.155_web_settlement-status-display.md) | Web | 티켓 판매가 불가능한 판매자의 국내 정산 수단이 '활성'으로 표시되던 문제를 바로잡았습니다. |
| 2026-10-14 | [r1.56.154](releases/2026-10-14_r1.56.154_web_directory-loading-speed.md) | Web | 여러 조건을 함께 선택했을 때 디렉터리가 느려지거나 불러오지 못하던 문제를 개선했습니다. |
| 2026-10-14 | [r1.56.153](releases/2026-10-14_r1.56.153_web_share-preview-auto-subscribe.md) | Web | 공개 프로필 주소 공유 화면과 아티스트 구독 흐름을 개선했습니다. |
| 2026-10-14 | [r1.56.152](releases/2026-10-14_r1.56.152_web_artist-drop-profile-editing.md) | Web | 아티스트 드롭과 프로필에서 직접 수정할 수 있는 항목이 늘어났습니다. |
| 2026-10-12 | [r1.56.151](releases/2026-10-12_r1.56.151_web_security-hardening.md) | Web | 웹 접속 보안을 강화했습니다. |
| 2026-10-12 | [r1.56.150](releases/2026-10-12_r1.56.150_web_refund-accessibility.md) | Web | 환불 버튼과 환불 안내 창이 화면 낭독 프로그램에서 더 정확하게 읽히도록 개선했습니다. |
| 2026-10-12 | [r1.56.149](releases/2026-10-12_r1.56.149_web_payout-onboarding-and-guidance.md) | Web | 정산 계정 등록 링크를 발급받아 중단된 등록을 이어서 진행할 수 있게 했습니다. |
| 2026-10-12 | [r1.56.148](releases/2026-10-12_r1.56.148_web_service-request-refund-status.md) | Web | 서비스 주문이 환불되면 연결된 신청도 환불 상태로 정확히 표시되도록 개선했습니다. |
| 2026-10-10 | [r1.56.147](releases/2026-10-10_r1.56.147_web_faster-loading-and-security.md) | Web | 앱 화면에 들어갈 때 데이터를 더 빠르게 불러오도록 개선하고, 로그인 보안을 강화했습니다. |
| 2026-10-09 | [r1.56.146](releases/2026-10-09_r1.56.146_web_apple-login-stability.md) | Web | Apple 계정으로 로그인하는 과정이 정상적으로 완료되도록 개선했습니다. |
| 2026-10-09 | [r1.56.145](releases/2026-10-09_r1.56.145_web_refunded-status-and-relisting.md) | Web | '내 신청' 목록에서 환불된 신청 건을 바로 확인할 수 있고, 판매 재개한 상품의 표시 오류가 고쳐졌습니다. |
| 2026-10-08 | [3.0.6 (22)](releases/2026-10-08_3.0.6-22_android_android-app-links-misfy.md) | Android | app.misfy.ai 주소의 링크를 안드로이드 앱에서 바로 열 수 있게 되었습니다. |
| 2026-10-08 | [r1.56.144](releases/2026-10-08_r1.56.144_web_artist-avatar-privacy.md) | Web | 아티스트 연결 화면의 대체 프로필 이미지를 외부 서비스 없이 표시하도록 개선했습니다. |
| 2026-10-08 | [r1.56.143](releases/2026-10-08_r1.56.143_web_maintenance-screen.md) | Web | 서비스 업데이트나 일시적 장애 시 오류 화면 대신 점검 안내 화면이 표시됩니다. |
| 2026-10-08 | [r1.56.142](releases/2026-10-08_r1.56.142_web_public-share-address.md) | Web | 공유 링크와 미리보기의 대표 주소를 app.misfy.ai로 통일했습니다. |
| 2026-10-08 | [r1.56.141](releases/2026-10-08_r1.56.141_web_service-booking-refund.md) | Web | 예약형 서비스 주문을 관리자가 결제 취소(환불)할 수 있게 되었고, 예약 정보 표시도 보완했습니다. |
| 2026-10-07 | [r1.56.140](releases/2026-10-07_r1.56.140_web_settlement-test-order-exclusion.md) | Web | 운영자가 확인을 마친 테스트 주문이 결제 정산 현황에서 제외됩니다. |
| 2026-10-07 | [r1.56.139](releases/2026-10-07_r1.56.139_web_logout-and-app-install-stability.md) | Web | 로그아웃 시 로그인 정보가 더 확실하게 정리되고, 홈 화면에 설치한 앱의 정체성이 고정되었습니다. |
| 2026-10-06 | [r1.56.138](releases/2026-10-06_r1.56.138_web_account-withdrawal-record-protection.md) | Web | 결제·정산·지급 기록이 있는 계정은 탈퇴할 때 기록을 지우지 않고 개인 식별 정보만 익명 처리하도록 개선했습니다. |
| 2026-10-05 | [r1.56.137](releases/2026-10-05_r1.56.137_web_home-speed-and-app-link-fix.md) | Web | 홈 화면의 주요 숫자가 더 빠르게 표시되고, 앱 링크가 올바른 앱으로 연결되도록 바로잡았습니다. |
| 2026-10-05 | [r1.56.136](releases/2026-10-05_r1.56.136_web_live-concert-push-notifications.md) | Web | 공연이 진행되는 저녁 시간에 관심 장르별 라이브 소식을 알림으로 받아보실 수 있습니다. |
| 2026-10-04 | [r1.56.135](releases/2026-10-04_r1.56.135_web_notification-settings-and-search-exposure.md) | Web | 알림 수신 설정이 모든 메일에 정확히 적용되고, 공개 공연이 검색에 더 잘 노출됩니다. |
| 2026-10-04 | [r1.56.134](releases/2026-10-04_r1.56.134_web_screen-layout-and-loading-fixes.md) | Web | 공유 명함 카드, 공연장 신청 지도, 공연장 관련 화면, 공유 이미지 표시를 개선했습니다. |
| 2026-10-04 | [r1.56.133](releases/2026-10-04_r1.56.133_web_listener-page-and-venue-hosted-events.md) | Web | 리스너 공개 주소 페이지가 앱 디자인과 일관되게 정리되고, 공연장 프로필에 주최한 이벤트가 표시됩니다. |
| 2026-10-03 | [r1.56.132](releases/2026-10-03_r1.56.132_web_venue-and-service-display-fixes.md) | Web | 공연장 화면의 진입 속도를 개선하고 이름과 소개 문구가 잘못 표시되던 문제를 바로잡았습니다. |
| 2026-10-03 | [r1.56.131](releases/2026-10-03_r1.56.131_web_ops-event-management-upgrade.md) | Web | 운영자용 공연 관리 화면에서 공연을 더 쉽게 찾고 상세 정보를 확인하며 포스터를 수정할 수 있게 되었습니다. |
| 2026-10-02 | [r1.56.130](releases/2026-10-02_r1.56.130_web_screen-display-and-security.md) | Web | 노치가 있는 기기의 상단바 표시와 홈 화면 상단 지표 표시를 바로잡고 보안을 강화했습니다. |
| 2026-10-02 | [r1.56.129](releases/2026-10-02_r1.56.129_web_project-recruitment-polish.md) | Web | 프로젝트 모집 화면의 입력 창과 목록 표시, 모집 상태 관리를 안정적으로 개선했습니다. |
| 2026-09-27 | [3.0.5 (21)](releases/2026-09-27_3.0.5-21_android_android-google-login-fix.md) | Android | 일부 안드로이드 기기에서 Google 로그인 시 계정을 선택한 뒤 로그인이 완료되지 않던 문제를 수정했습니다. |
| 2026-09-27 | [r1.56.128](releases/2026-09-27_r1.56.128_web_map-filter-collapse.md) | Web | 공연 지도의 필터 영역을 접을 수 있게 되어 지도를 더 넓게 볼 수 있습니다. |
| 2026-09-27 | [r1.56.127](releases/2026-09-27_r1.56.127_web_project-recruit-edit-improvements.md) | Web | 프로젝트 모집 공고를 수정하고 저장할 때 내용이 제대로 반영되도록 개선했습니다. |
| 2026-09-16 | [r1.56.126](releases/2026-09-16_r1.56.126_web_ios-date-input-overflow-fix.md) | Web | iOS 기기에서 날짜·시간 입력칸이 화면 밖으로 벗어나던 문제를 고쳤습니다. |
| 2026-09-16 | [r1.56.125](releases/2026-09-16_r1.56.125_web_artist-card-layout-polish.md) | Web | 아티스트 카드 화면의 여백과 버튼 배치를 다듬었습니다. |
| 2026-09-16 | [r1.56.124](releases/2026-09-16_r1.56.124_web_epk-download.md) | Web | 아티스트 드롭 페이지에서 소개 자료를 파일로 내려받을 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.123](releases/2026-09-15_r1.56.123_web_artist-page-improvements.md) | Web | 아티스트 소개 화면의 디자인과 사용성을 개선했습니다. |
| 2026-09-15 | [r1.56.122](releases/2026-09-15_r1.56.122_web_artist-drop-track-duration.md) | Web | 아티스트 드롭 카드에서 대표곡의 재생 시간과 대표 계정 여부를 확인할 수 있습니다. |
| 2026-09-15 | [r1.56.121](releases/2026-09-15_r1.56.121_web_stability-and-security-hardening.md) | Web | 여러 화면의 안정성을 높이고 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.120](releases/2026-09-15_r1.56.120_web_payment-and-settlement-stability.md) | Web | 결제와 정산 과정에서 발생하던 여러 문제를 해결했습니다. |
| 2026-09-15 | [r1.56.119](releases/2026-09-15_r1.56.119_web_show-listing-management-improvements.md) | Web | 공연 등록과 관리 기능을 더 정교하게 다듬었습니다. |
| 2026-09-15 | [r1.56.118](releases/2026-09-15_r1.56.118_web_dj-practice-room-booking.md) | Web | DJ 연습실을 30분 단위로 예약하고 바로 결제할 수 있는 기능을 새롭게 선보입니다. |
| 2026-09-15 | [r1.56.117](releases/2026-09-15_r1.56.117_web_artist-listener-profile-cards-revamp.md) | Web | 아티스트와 리스너 프로필 카드를 새롭게 디자인하고 기능을 확장했습니다. |
| 2026-09-15 | [r1.56.116](releases/2026-09-15_r1.56.116_web_public-handle-profile-url.md) | Web | 나만의 고유 주소로 프로필 페이지를 공유할 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.115](releases/2026-09-15_r1.56.115_web_saved-invites-space-rental.md) | Web | 저장(북마크), 초대 수락/거절, 공간 대관 신청 기능을 새로 추가했습니다. |
| 2026-09-15 | [r1.56.114](releases/2026-09-15_r1.56.114_web_ticket-payment-and-settlement-improvements.md) | Web | 티켓 결제 화면을 개편하고 해외 카드 결제를 지원했으며, 정산 절차의 여러 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.113](releases/2026-09-15_r1.56.113_web_login-reliability-fix.md) | Web | 구글·페이스북 계정 로그인이 실패하던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.112](releases/2026-09-15_r1.56.112_web_search-results-accuracy-fix.md) | Web | 검색 결과에서 공연 정보가 잘못 표시되던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.111](releases/2026-09-15_r1.56.111_web_profile-card-revamp.md) | Web | 아티스트 프로필 화면에 갤러리, 링크, 공연 이력, 고유 주소 기능을 추가했습니다. |
| 2026-09-15 | [r1.56.110](releases/2026-09-15_r1.56.110_web_event-video-playback.md) | Web | 아티스트와 공연장 페이지에서 공연 영상을 바로 재생할 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.109](releases/2026-09-15_r1.56.109_web_map-search-list-improvements.md) | Web | 지도와 공연 목록, 검색 결과 표시 방식을 개선했습니다. |
| 2026-09-15 | [r1.56.108](releases/2026-09-15_r1.56.108_web_lineup-invite-notifications.md) | Web | 공연 라인업과 공동 주최 초대를 알림으로 받아볼 수 있는 기능이 추가되었습니다. |
| 2026-09-15 | [r1.56.107](releases/2026-09-15_r1.56.107_web_ticket-scanner-camera-fix.md) | Web | 티켓 스캐너에서 카메라를 사용할 수 없던 문제를 해결했습니다. |
| 2026-09-15 | [r1.56.106](releases/2026-09-15_r1.56.106_web_settlement-amount-fixes.md) | Web | 일부 판매자의 정산 금액이 잘못 표시되거나 조회되지 않던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.105](releases/2026-09-15_r1.56.105_web_global-payouts-and-settlement-status.md) | Web | 해외 아티스트를 위한 정산 수단과 정산 신청 진행 상황 확인 기능이 추가되었습니다. |
| 2026-09-15 | [r1.56.104](releases/2026-09-15_r1.56.104_web_listener-profile-card.md) | Web | 나만의 음악 취향과 공연 관람 기록을 담은 리스너 프로필 카드가 새로 생겼습니다. |
| 2026-09-15 | [r1.56.103](releases/2026-09-15_r1.56.103_web_profile-feed-improvements.md) | Web | 프로필과 피드 등 여러 화면을 다듬었습니다. |
| 2026-09-15 | [r1.56.102](releases/2026-09-15_r1.56.102_web_ticket-sale-cancel-safety.md) | Web | 티켓 판매와 취소·환불 과정의 안전장치를 강화했습니다. |
| 2026-09-15 | [r1.56.101](releases/2026-09-15_r1.56.101_web_event-chat-overhaul.md) | Web | 공연 채팅을 더 쉽게 찾고 참여할 수 있도록 개편했습니다. |
| 2026-09-15 | [r1.56.100](releases/2026-09-15_r1.56.100_web_growth-diagnosis-radar-chart.md) | Web | 내 성장 진단에 한눈에 보는 레이더 차트를 추가했습니다. |
| 2026-09-15 | [r1.56.99](releases/2026-09-15_r1.56.99_web_artist-ranking-redesign.md) | Web | 아티스트 랭킹 화면의 정렬과 표시 방식을 다듬었습니다. |
| 2026-09-15 | [r1.56.98](releases/2026-09-15_r1.56.98_web_event-info-display-fixes.md) | Web | 여러 화면에서 정보가 잘못 표시되거나 비어 보이던 오류를 정리했습니다. |
| 2026-09-15 | [r1.56.97](releases/2026-09-15_r1.56.97_web_notification-security-fixes.md) | Web | 알림 전달 문제를 고치고 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.96](releases/2026-09-15_r1.56.96_web_ticket-payment-settlement-fixes.md) | Web | 티켓 구매와 정산 관련 표시 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.95](releases/2026-09-15_r1.56.95_web_creator-venue-tools.md) | Web | 아티스트와 공연장 운영자를 위한 기능을 추가·정비했습니다. |
| 2026-09-15 | [r1.56.94](releases/2026-09-15_r1.56.94_web_home-explore-redesign.md) | Web | 홈 화면 상단과 탐색 화면을 새롭게 단장했습니다. |
| 2026-09-15 | [r1.56.93](releases/2026-09-15_r1.56.93_web_artist-ranking-score-redesign.md) | Web | 아티스트 랭킹과 MiSFY Score 화면을 더 보기 쉽게 다듬었습니다. |
| 2026-09-15 | [r1.56.92](releases/2026-09-15_r1.56.92_web_promoter-label-tier.md) | Web | 공연 기획사와 음반 레이블을 위한 새로운 계정 등급을 도입했습니다. |
| 2026-09-15 | [r1.56.91](releases/2026-09-15_r1.56.91_web_settlement-notification-accuracy.md) | Web | 주최자·판매자를 위한 정산 정보와 알림 설정 반영을 정확하게 개선했습니다. |
| 2026-09-15 | [r1.56.90](releases/2026-09-15_r1.56.90_web_event-info-display-fixes.md) | Web | 공연 목록과 상세 정보 표시의 여러 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.89](releases/2026-09-15_r1.56.89_web_ranking-directory-improvements.md) | Web | 아티스트·공연장 랭킹 디렉터리의 정렬과 필터 기능을 새롭게 개선했습니다. |
| 2026-09-15 | [r1.56.88](releases/2026-09-15_r1.56.88_web_ticket-purchase-reliability.md) | Web | 티켓 구매 과정의 안정성과 공정성을 강화했습니다. |
| 2026-09-15 | [r1.56.87](releases/2026-09-15_r1.56.87_web_security-hardening.md) | Web | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.86](releases/2026-09-15_r1.56.86_web_feed-home-improvements.md) | Web | 게시글과 홈 화면 표시 관련 여러 문제를 개선했습니다. |
| 2026-09-07 | [r1.56.85](releases/2026-09-07_r1.56.85_web_ui-copy-and-theme-polish.md) | Web | 여러 화면의 문구, 아이콘, 배지 위치와 다크 테마 표시를 일관되게 다듬었습니다. |
| 2026-09-07 | [r1.56.84](releases/2026-09-07_r1.56.84_web_screen-state-accuracy-fixes.md) | Web | 실제 상태와 다르게 보이던 화면과 돌아갈 방법이 없던 화면들을 바로잡았습니다. |
| 2026-09-07 | [r1.56.83](releases/2026-09-07_r1.56.83_web_home-today-banner-redesign.md) | Web | 홈 화면 Today 배너와 채널 선택 디자인을 새로 정리하고 로딩 중 빈 화면을 없앴습니다. |
| 2026-09-07 | [r1.56.82](releases/2026-09-07_r1.56.82_web_personalized-feed-recommendations.md) | Web | 피드가 선호 장르로 시작하고 '당신을 위한 추천' 영역에서 취향에 맞는 글을 보여드립니다. |
| 2026-09-07 | [r1.56.81](releases/2026-09-07_r1.56.81_web_service-store-payment.md) | Web | 서비스 스토어에서 수락된 신청을 앱 안에서 바로 결제하고 결제 상태를 확인할 수 있습니다. |
| 2026-09-07 | [r1.56.80](releases/2026-09-07_r1.56.80_web_artist-ranking-misfy-score.md) | Web | 가입 아티스트 랭킹을 MiSFY Score 하나로 통일하고, 점수 기준 안내와 성장 진단을 새로 제공합니다. |
| 2026-08-31 | [r1.56.79](releases/2026-08-31_r1.56.79_web_venue-registration-and-management.md) | Web | 공연장 사진 등록에 구도 조정을 추가하고, 신청·관리 과정에서 발생하던 입력 문제를 수정했습니다. |
| 2026-08-31 | [r1.56.78](releases/2026-08-31_r1.56.78_web_artist-profile-improvements.md) | Web | 아티스트 탐색에 정렬·필터를 더하고, 프로필과 활동 지표가 실제 데이터를 보여주도록 개선했습니다. |
| 2026-08-31 | [r1.56.77](releases/2026-08-31_r1.56.77_web_home-service-store.md) | Web | 홈 화면에서 바로 서비스 스토어를 둘러볼 수 있도록 하고, 서비스 화면의 표시 문제를 함께 수정했습니다. |
| 2026-08-31 | [r1.56.76](releases/2026-08-31_r1.56.76_web_ticket-and-settlement-clarity.md) | Web | 티켓과 정산 화면의 날짜·수수료·지급 안내를 실제 기준에 맞게 정정했습니다. |
| 2026-08-31 | [r1.56.75](releases/2026-08-31_r1.56.75_web_notifications-and-community-access.md) | Web | 알림과 커뮤니티 글을 지난 항목까지 모두 확인할 수 있게 하고, 참여 과정에서 발생하던 문제들을 수정했습니다. |
| 2026-08-31 | [r1.56.74](releases/2026-08-31_r1.56.74_web_event-discovery-and-map-fixes.md) | Web | 지도와 목록에서 원하는 기간의 공연을 빠짐없이 찾을 수 있도록 개선하고, 공연 정보 표시 오류를 바로잡았습니다. |
| 2026-08-24 | [r1.56.73](releases/2026-08-24_r1.56.73_web_stability-security-a11y.md) | Web | 동시에 이용이 몰리는 상황에서 생기던 오류와 중복 알림을 바로잡고, 보안과 접근성을 강화했습니다. |
| 2026-08-24 | [r1.56.72](releases/2026-08-24_r1.56.72_web_counts-profile-accuracy.md) | Web | 아티스트 구독자 수와 내 구독 목록, 선호 장르, 랭킹이 실제와 다르게 표시되던 문제를 수정했습니다. |
| 2026-08-24 | [r1.56.71](releases/2026-08-24_r1.56.71_web_ui-display-fixes.md) | Web | 여러 화면에서 내용이 가려지거나 어긋나 보이던 표시 오류를 모아 수정했습니다. |
| 2026-08-24 | [r1.56.70](releases/2026-08-24_r1.56.70_web_map-venue-accuracy.md) | Web | 공연장 지도 링크와 지도 화면, 공연장 상세 페이지의 표시 오류를 수정했습니다. |
| 2026-08-24 | [r1.56.69](releases/2026-08-24_r1.56.69_web_action-failure-feedback.md) | Web | 여러 기능에서 처리가 실패해도 아무 안내가 없던 문제를 수정해, 실패 시 바로 알 수 있도록 했습니다. |
| 2026-08-24 | [r1.56.68](releases/2026-08-24_r1.56.68_web_discussions-actions-fix.md) | Web | 토론에서 글 작성과 추천, 좋아요가 실제로 반영되지 않던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.67](releases/2026-08-17_r1.56.67_web_security-stability-hardening.md) | Web | 서비스 전반의 보안을 강화하고, 일부 기능이 멈춘 채 진행되지 않던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.66](releases/2026-08-17_r1.56.66_web_ui-usability-improvements.md) | Web | 글 작성 추천 속도를 높이고, 좋아요 목록·공유 링크·검색 화면 등의 표시 오류를 수정했습니다. |
| 2026-08-17 | [r1.56.65](releases/2026-08-17_r1.56.65_web_collaboration-recruitment-fixes.md) | Web | 프로젝트 협업 모집에서 모집 상태 표시와 지원자 수락·거절 과정의 오류를 수정했습니다. |
| 2026-08-17 | [r1.56.64](releases/2026-08-17_r1.56.64_web_chat-send-failure-feedback.md) | Web | 채팅 메시지 전송에 실패했을 때 아무 안내 없이 입력한 내용이 사라지던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.63](releases/2026-08-17_r1.56.63_web_notification-fixes.md) | Web | 알림을 눌렀을 때 이동이 되지 않던 문제와 푸시 알림 설정이 앱 안 알림함까지 끄던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.62](releases/2026-08-17_r1.56.62_web_upcoming-shows-date-accuracy.md) | Web | 어느 지역·시간대에서 접속해도 공연 날짜와 '다가오는 공연' 목록이 정확하게 표시되도록 개선했습니다. |
| 2026-08-14 | [r1.56.61](releases/2026-08-14_r1.56.61_web_guidance-and-security-improvements.md) | Web | 잘못된 안내 문구와 표시 오류를 바로잡고 보안을 강화했습니다. |
| 2026-08-14 | [r1.56.60](releases/2026-08-14_r1.56.60_web_likes-bookmarks-fixes.md) | Web | 좋아요와 즐겨찾기의 표시·동작 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.59](releases/2026-08-14_r1.56.59_web_project-collaboration-fixes.md) | Web | 프로젝트 관리와 협업 화면의 동작 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.58](releases/2026-08-14_r1.56.58_web_date-time-display-accuracy.md) | Web | 앱 곳곳의 날짜와 시간 표시를 한국 시간 기준으로 정확하게 바로잡았습니다. |
| 2026-08-14 | [r1.56.57](releases/2026-08-14_r1.56.57_web_venue-map-photo-display.md) | Web | 콘서트맵에서 공연장 사진이 올바르게 표시되도록 개선했습니다. |
| 2026-08-14 | [r1.56.56](releases/2026-08-14_r1.56.56_web_service-store-application-revamp.md) | Web | 서비스 스토어의 신청 과정을 개편하고 표시 오류를 정리했습니다. |
| 2026-08-14 | [r1.56.55](releases/2026-08-14_r1.56.55_web_language-and-screen-fixes.md) | Web | 앱 언어 표시와 아티스트 전용 화면 등 여러 화면의 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.54](releases/2026-08-14_r1.56.54_web_security-and-privacy.md) | Web | 개인정보 보호와 계정 안전을 위한 보안을 강화했습니다. |
| 2026-08-14 | [r1.56.53](releases/2026-08-14_r1.56.53_web_service-store-and-my-projects.md) | Web | 서비스 스토어의 신청 과정이 정상 동작하도록 완성되고, 내 프로젝트·공지 관련 편의 기능이 더해졌습니다. |
| 2026-08-14 | [r1.56.52](releases/2026-08-14_r1.56.52_web_ranking-and-apply-improvements.md) | Web | 아티스트·공연장 등록 신청 과정의 안내가 자세해지고 랭킹 화면 이용이 편해졌습니다. |
| 2026-08-14 | [r1.56.51](releases/2026-08-14_r1.56.51_web_event-create-and-discovery.md) | Web | 공연 등록 시 날짜와 시간을 화면에서 바로 선택할 수 있고, 지도와 공연 목록이 더 정확하게 표시됩니다. |
| 2026-08-14 | [r1.56.50](releases/2026-08-14_r1.56.50_web_group-chat-upgrade.md) | Web | 활동 단체 채팅방에 멤버 확인·초대·공유·사진 전송 기능이 더해지고 채팅 사용성이 개선되었습니다. |
| 2026-08-11 | [r1.56.49](releases/2026-08-11_r1.56.49_web_venue-apply-sns-check.md) | Web | 공연장 신청 시 입력한 SNS 계정이 실제로 존재하는지 확인합니다. |
| 2026-08-11 | [r1.56.48](releases/2026-08-11_r1.56.48_web_display-glitch-fixes.md) | Web | 지도 화면과 운영자 회원 화면의 표시 오류를 수정했습니다. |
| 2026-08-11 | [r1.56.47](releases/2026-08-11_r1.56.47_web_chat-channel-name-language.md) | Web | 1:1 대화와 랭킹 채널의 이름이 앱 언어 설정에 맞게 표시됩니다. |
| 2026-08-11 | [r1.56.46](releases/2026-08-11_r1.56.46_web_subscribed-venue-photos.md) | Web | 프로필의 구독 공연장 카드에 공연장 대표 사진이 함께 표시됩니다. |
| 2026-08-11 | [r1.56.45](releases/2026-08-11_r1.56.45_web_display-and-link-stability.md) | Web | 공유 링크로 게시글이 열리지 않던 문제와 여러 화면 표시 오류를 수정했습니다. |
| 2026-08-11 | [r1.56.44](releases/2026-08-11_r1.56.44_web_notification-tab-and-translations.md) | Web | 알림함에 운영 탭을 추가하고 알림 개수 표시와 번역 누락 문제를 수정했습니다. |
| 2026-08-11 | [r1.56.43](releases/2026-08-11_r1.56.43_web_chat-welcome-and-notices.md) | Web | 채팅방 입장 안내와 신규 회원 환영 메시지를 추가하고 운영진 공지 범위를 넓혔습니다. |
| 2026-08-11 | [r1.56.42](releases/2026-08-11_r1.56.42_web_artist-tier-directory-profile.md) | Web | 아티스트를 티어별로 둘러볼 수 있는 목록과 프로필 포스트 관리 기능을 추가했습니다. |
| 2026-08-11 | [r1.56.41](releases/2026-08-11_r1.56.41_web_seller-settlement-accuracy.md) | Web | 판매자 정산 화면의 수수료 표시와 계산 기준을 바로잡고 정산 절차를 정비했습니다. |
| 2026-08-11 | [r1.56.40](releases/2026-08-11_r1.56.40_web_payment-refund-improvements.md) | Web | 티켓 결제 완료 화면 오류를 수정하고 환불 안내와 영수증 처리를 정비했습니다. |
| 2026-08-10 | [r1.56.39](releases/2026-08-10_r1.56.39_web_overseas-payout-support.md) | Web | 해외 42개국에서 정산 계정을 등록하고 수익을 받을 수 있게 되었습니다. |
| 2026-08-10 | [r1.56.38](releases/2026-08-10_r1.56.38_web_app-stability-and-security.md) | Web | 앱 실행과 저장 과정에서 발생하던 오류를 해결하고 보안을 강화했습니다. |
| 2026-08-10 | [r1.56.37](releases/2026-08-10_r1.56.37_web_chat-notification-display.md) | Web | 채팅과 알림, 공유 문구가 제대로 보이도록 여러 표시 문제를 수정했습니다. |
| 2026-08-10 | [r1.56.36](releases/2026-08-10_r1.56.36_web_map-search-date-accuracy.md) | Web | 지도와 검색에서 공연 수와 '오늘' 기준이 정확하게 표시되도록 수정했습니다. |
| 2026-08-10 | [r1.56.35](releases/2026-08-10_r1.56.35_web_live-video-playback.md) | Web | 공연 상세 화면에서 영상을 바로 재생할 수 있게 되었습니다. |
| 2026-08-10 | [r1.56.34](releases/2026-08-10_r1.56.34_web_artist-profile-ranking-improvements.md) | Web | 아티스트 프로필과 랭킹이 실제 활동 내용을 정확하게 보여주도록 개선했습니다. |
| 2026-08-10 | [r1.56.33](releases/2026-08-10_r1.56.33_web_promo-code-management.md) | Web | 프로모션 코드를 직접 삭제하거나 사용 중지할 수 있도록 하고 보안을 강화했습니다. |
| 2026-08-10 | [r1.56.32](releases/2026-08-10_r1.56.32_web_map-display-fixes.md) | Web | 지도에서 공연장 표시가 실제 공연 상황과 다르게 보이던 문제를 해결했습니다. |
| 2026-08-10 | [r1.56.31](releases/2026-08-10_r1.56.31_web_venue-management-fixes.md) | Web | 공연장 공지와 공연 정보 저장이 정상적으로 처리되도록 수정했습니다. |
| 2026-08-10 | [r1.56.30](releases/2026-08-10_r1.56.30_web_artist-profile-improvements.md) | Web | 아티스트 프로필과 공개 카드에 실제 활동 정보가 정확히 표시되도록 개선했습니다. |
| 2026-08-10 | [r1.56.29](releases/2026-08-10_r1.56.29_web_artist-rank-application.md) | Web | '나의 등급' 화면을 신청 상태에 맞춰 개편하고 신청 자료 첨부 과정을 개선했습니다. |
| 2026-08-10 | [r1.56.28](releases/2026-08-10_r1.56.28_web_notification-link-fix.md) | Web | 알림과 안내 메일에서 눌렀을 때 화면이 열리지 않던 문제를 해결했습니다. |
| 2026-08-03 | [r1.56.27](releases/2026-08-03_r1.56.27_web_legal-and-settlement-notices.md) | Web | 법적 고지와 취소·환불 정책 안내를 정비하고 사업자 정보 표기를 정리했습니다. |
| 2026-08-03 | [r1.56.26](releases/2026-08-03_r1.56.26_web_admin-active-user-stats.md) | Web | 관리자 통계 화면에 주간·월간 활성 사용자 수를 새로 제공합니다. |
| 2026-08-03 | [r1.56.25](releases/2026-08-03_r1.56.25_web_admin-tools-stability.md) | Web | 등급 신청 관리와 프로모션 코드 발행 화면의 오류를 바로잡았습니다. |
| 2026-08-03 | [r1.56.24](releases/2026-08-03_r1.56.24_web_notification-and-email-cleanup.md) | Web | 저녁 요약 알림의 내용 누락과 중복 알림 문제를 해결하고 메일 발신 이름을 통일했습니다. |
| 2026-08-03 | [r1.56.23](releases/2026-08-03_r1.56.23_web_show-list-display-fixes.md) | Web | 첫 화면과 공연 목록에서 공연이 빠지거나 잘못 보이던 문제를 바로잡았습니다. |
| 2026-08-03 | [r1.56.22](releases/2026-08-03_r1.56.22_web_rank-application-revamp.md) | Web | 아티스트·공연장 등급을 유료 상품 없이 무료 신청과 승인으로 받도록 절차를 정비했습니다. |
| 2026-07-25 | [r1.56.18](releases/2026-07-25_r1.56.18_web_mail-sender-identity.md) | Web | MiSFY에서 보내는 모든 메일의 발신 주소를 공식 주소로 통일했습니다. |
| 2026-07-24 | [r1.56.21](releases/2026-07-24_r1.56.21_web_security-hardening.md) | Web | 결제와 티켓, 로그인 관련 요청이 항상 올바르게 처리되도록 앱의 보안을 강화했습니다. |
| 2026-07-24 | [r1.56.20](releases/2026-07-24_r1.56.20_web_seo-crawler-info.md) | Web | 검색엔진이 MiSFY의 화면을 제대로 찾아갈 수 있도록 안내 정보 제공 방식을 바로잡았습니다. |
| 2026-07-24 | [r1.56.19](releases/2026-07-24_r1.56.19_web_collab-service-order-fix.md) | Web | 협업 제안 화면과 서비스 주문 과정에서 발생하던 오류를 수정했습니다. |
| 2026-07-24 | [r1.56.17](releases/2026-07-24_r1.56.17_web_ticket-email-event-name.md) | Web | 티켓 결제 완료 이메일과 알림에 다른 공연 이름이 표시되던 문제를 수정했습니다. |
| 2026-07-24 | [r1.56.16](releases/2026-07-24_r1.56.16_web_refund-request-restore.md) | Web | 티켓 환불 예상 금액 조회와 환불 신청이 정상적으로 진행되지 않던 문제를 수정했습니다. |
| 2026-07-24 | [r1.56.15](releases/2026-07-24_r1.56.15_web_chat-message-edit-followup.md) | Web | 채팅 메시지 수정 기능에서 발생하던 불편을 개선했습니다. |
| 2026-07-24 | [r1.56.14](releases/2026-07-24_r1.56.14_web_ticket-order-failure-fix.md) | Web | 티켓 구매 시 주문이 생성되지 않아 결제를 진행할 수 없던 문제를 수정했습니다. |
| 2026-07-23 | [r1.56.13](releases/2026-07-23_r1.56.13_web_artist-bio-sync-fix.md) | Web | 프로필 설정에서 아티스트 소개를 수정해도 공개 명함(DROP)과 프로필에 옛 소개가 남아 있던 문제를 긴급 수정했습니다. |
| 2026-07-23 | [r1.56.12](releases/2026-07-23_r1.56.12_web_chat-message-edit.md) | Web | 채팅에서 내가 보낸 메시지를 밀어서 수정할 수 있는 기능을 추가했습니다. |
| 2026-07-23 | [r1.56.11](releases/2026-07-23_r1.56.11_web_home-social-links.md) | Web | 홈 화면의 소셜 바로가기가 MiSFY 공식 유튜브·인스타그램 계정으로 올바르게 연결되도록 수정했습니다. |
| 2026-07-23 | [r1.56.10](releases/2026-07-23_r1.56.10_web_staff-channel-monitoring.md) | Web | 전체 채팅과 아티스트·공연장 채널에 새 메시지가 올라오면 스태프에게 알림이 전달되어 운영 대응이 더 빨라졌습니다. |
| 2026-07-23 | [r1.56.9](releases/2026-07-23_r1.56.9_web_artist-ranking-tiebreak.md) | Web | 아티스트 랭킹에서 점수가 같은 경우, 실제 프로필 사진과 장르 정보를 갖춘 아티스트가 먼저 표시되도록 정렬을 개선했습니다. |
| 2026-07-23 | [r1.56.8](releases/2026-07-23_r1.56.8_web_announce-self-receive.md) | Web | 공지를 보낸 스태프 본인도 알림을 받아 발송이 잘 되었는지 바로 확인할 수 있도록 개선했습니다. |
| 2026-07-22 | [3.0.2](releases/2026-07-22_3.0.2_android_google-login-fix.md) | Android | 안드로이드 앱 첫 화면에서 구글 로그인이 실패하던 문제를 근본적으로 해결했습니다. |
| 2026-07-22 | [r1.56.7](releases/2026-07-22_r1.56.7_web_app-update-detection.md) | Web | 업데이트 배포 후에도 일부 기기에서 이전 화면이 계속 실행되던 문제를 수정하고, 새 버전 안내가 정상적으로 표시되도록 복구했습니다. |
| 2026-07-22 | [r1.56.6](releases/2026-07-22_r1.56.6_web_chat-composer-improvements.md) | Web | 채팅에서 줄바꿈 입력, 길게 눌러 반응하기, 이모지 선택창 표시가 더 자연스럽게 동작하도록 개선했습니다. |
| 2026-07-22 | [r1.56.5](releases/2026-07-22_r1.56.5_web_staff-announce-broadcast.md) | Web | 스태프가 채팅에서 '공지로 보내기'를 켜고 메시지를 보내면 아티스트·공연장·스태프 전원에게 알림이 발송됩니다. |
| 2026-07-22 | [r1.56.4](releases/2026-07-22_r1.56.4_web_chat-link-thumbnails.md) | Web | 채팅에서 유튜브·사운드클라우드·틱톡 링크를 보내면 주소 대신 큰 썸네일 카드로 표시됩니다. |
| 2026-07-21 | [r1.56.3](releases/2026-07-21_r1.56.3_web_search-event-title-fix.md) | Web | 검색 결과에서 공연 포스트 제목이 표시되지 않던 문제와 국가 필터가 올바르게 동작하지 않던 문제를 수정했습니다. |
| 2026-07-20 | [r1.56.2](releases/2026-07-20_r1.56.2_web_hardening-privacy.md) | Web | 티켓 조회 시 개인정보 보호를 강화하고, 채팅 메시지 삭제가 모든 화면에 실시간으로 반영되도록 개선했습니다. |
| 2026-07-20 | [r1.56.1](releases/2026-07-20_r1.56.1_web_chat-translate-reactions.md) | Web | 모든 채팅 화면에서 메시지를 번역해 보고, 이모지로 반응할 수 있는 기능을 추가했습니다. |
| 2026-07-20 | [r1.56.0](releases/2026-07-20_r1.56.0_web_together-v3-map-hub.md) | Web | 함께 즐기기가 공연 지도와 하나로 통합되어, 지도에서 바로 모임을 찾고 공연 카드에서 곧장 모임을 만들거나 참여할 수 있게 되었습니다. |
| 2026-07-19 | [r1.55.42](releases/2026-07-19_r1.55.42_web_image-thumbnails.md) | Web | 업로드된 이미지에 경량 썸네일을 자동 생성하고 목록·지도·홈 화면에 적용하여 앱 전반의 이미지 로딩 속도를 크게 개선했습니다. |
| 2026-07-17 | [r1.55.41](releases/2026-07-17_r1.55.41_web_chat-participants-avatars.md) | Web | 전체 채팅 방 상단에서 지금 접속 중인 참여자들의 프로필 사진과 인원수를 한눈에 확인할 수 있게 되었습니다. |
| 2026-07-16 | [r1.55.40](releases/2026-07-16_r1.55.40_web_delete-reliability.md) | Web | 구독자나 판매 이력이 있는 공연·공연장, 피드 글을 삭제할 때 오류로 실패하던 문제를 수정하고, 삭제할 수 없는 경우 이유를 명확히 안내하도록 개선했습니다. |
| 2026-07-16 | [r1.55.39](releases/2026-07-16_r1.55.39_web_ux-error-polish.md) | Web | 공연장 이벤트 게스트리스트 오표시와 리뷰 제출 결과 안내를 바로잡고, 오류 상황에서의 안내를 전반적으로 개선했습니다. |
| 2026-07-15 | [r1.55.38](releases/2026-07-15_r1.55.38_web_paypal-copy-cleanup.md) | Web | 결제·정산 화면에 남아 있던 사용하지 않는 결제 수단(PayPal) 표기를 정리하여 현재 지원하는 결제 수단 기준으로 안내를 통일했습니다. |
| 2026-07-15 | [r1.55.37](releases/2026-07-15_r1.55.37_web_ai-venue-map-markers.md) | Web | 공연 지도에서 AI 수집 공연장도 마커로 표시되고, 상세 화면에서 배지로 구분할 수 있게 되었습니다. |
| 2026-07-15 | [r1.55.36](releases/2026-07-15_r1.55.36_web_together-polish.md) | Web | 함께 즐기기 모임 목록에서 각 모임이 어떤 공연과 연결되어 있는지 한눈에 확인할 수 있도록 개선했습니다. |
| 2026-07-14 | [r1.55.35](releases/2026-07-14_r1.55.35_web_initial-bundle-chat-realtime.md) | Web | 첫 접속 시 앱이 더 빠르게 열리고, 채팅이 새로고침 없이 실시간으로 반영되도록 개선했습니다. |
| 2026-07-14 | [r1.55.34](releases/2026-07-14_r1.55.34_web_map-home-payload-slim.md) | Web | 공연 지도와 홈 화면이 불러오는 데이터 양을 대폭 줄여 화면이 훨씬 빠르게 열리도록 개선했습니다. |
| 2026-07-13 | [r1.55.33](releases/2026-07-13_r1.55.33_web_loading-speed-phase1.md) | Web | 앱 첫 화면이 뜨는 속도를 크게 개선하고, 공연장 목록과 채팅의 데이터 처리를 가볍게 다듬었습니다. |
| 2026-07-13 | [r1.55.32](releases/2026-07-13_r1.55.32_web_intl-settlement-notice.md) | Web | 해외(한국 외) 정산 등록을 일시적으로 중단하고, 2026년 9월 중 지원 예정임을 미리 안내하도록 했습니다. |
| 2026-07-13 | [r1.55.31](releases/2026-07-13_r1.55.31_web_feed-link-embeds.md) | Web | 피드와 Today 게시글 본문에 적힌 링크가 자동으로 썸네일·영상 미리보기 카드로 표시됩니다. |
| 2026-07-13 | [r1.55.30](releases/2026-07-13_r1.55.30_web_notification-prompt-tap-fix.md) | Web | 알림 허용 안내 창의 버튼이 눌리지 않던 문제를 수정했습니다. |
| 2026-07-12 | [r1.55.29](releases/2026-07-12_r1.55.29_web_admin-theme-color-editor.md) | Web | 운영 관리자가 앱의 테마 색상을 직접 편집할 수 있는 관리 도구를 추가했습니다(현재 기본 색상은 그대로이며, 관리자가 값을 저장하기 전까지 사용자 화면은 변하지 않습니다). |
| 2026-07-11 | [r1.55.28](releases/2026-07-11_r1.55.28_web_legal-paypal-to-stripe.md) | Web | 이용약관·개인정보 처리방침에서 더 이상 사용하지 않는 PayPal 관련 문구를 정리하고, 결제·정산 안내를 현재 수단(토스·Stripe)에 맞게 갱신했습니다. |
| 2026-07-11 | [r1.55.27](releases/2026-07-11_r1.55.27_web_paypal-retirement.md) | Web | 결제 수단을 국내 토스·해외 Stripe로 일원화하고, 더 이상 사용하지 않는 PayPal 결제를 앱에서 전면 정리했습니다. |
| 2026-07-11 | [r1.55.26](releases/2026-07-11_r1.55.26_web_venue-edit-fields.md) | Web | 공연장 정보 수정 화면에서 전화번호·웹사이트·수용 인원·운영 시간을 저장해도 반영되지 않던 문제를 수정했습니다. |
| 2026-07-11 | [r1.55.25](releases/2026-07-11_r1.55.25_web_payment-region-routing.md) | Web | 티켓 결제 화면에서 결제사 선택 버튼을 없애고, 지역에 따라 결제 방식을 자동으로 정하도록 바꿨습니다. |
| 2026-07-11 | [r1.55.24](releases/2026-07-11_r1.55.24_web_admin-refund-approvals.md) | Web | 운영 관리자가 앱에서 직접 티켓 환불을 승인·거절할 수 있는 화면을 추가했습니다. |
| 2026-07-10 | [r1.55.23](releases/2026-07-10_r1.55.23_web_partial-refund-fix.md) | Web | 해외 티켓 부분 환불이 결제사에서는 처리됐으나 앱 기록이 갱신되지 않던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.22](releases/2026-07-10_r1.55.22_web_refund-request-feedback.md) | Web | 티켓 환불 신청이 접수돼도 화면에 아무 안내가 없어 여러 번 눌리던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.21](releases/2026-07-10_r1.55.21_web_venue-event-edit.md) | Web | 공연장 관리에서 등록한 공연의 수정 버튼이 동작하지 않던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.20](releases/2026-07-10_r1.55.20_web_intl-payment-stabilization.md) | Web | 해외 티켓 결제에서 주문이 거절되거나 카드 입력 화면이 나타나지 않던 문제를 수정하고, 첫 해외 실결제(태국 바트)를 검증했습니다. |
| 2026-07-10 | [r1.55.19](releases/2026-07-10_r1.55.19_web_intl-stripe-ticket-payment.md) | Web | 해외 공연 티켓을 현지 통화로 Stripe 카드 결제할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.18](releases/2026-07-09_r1.55.18_web_admin-stripe-settlement.md) | Web | 운영 스태프가 해외 정산 대상을 미리 확인하고 일괄 정산을 실행할 수 있는 관리자 콘솔을 추가했습니다. |
| 2026-07-09 | [r1.55.17](releases/2026-07-09_r1.55.17_web_deploy-stability.md) | Web | 서비스 업데이트 직후 일부 브라우저에서 빈 화면이 나타날 수 있던 문제를 방지하도록 배포 방식을 개선했습니다. |
| 2026-07-09 | [r1.55.16](releases/2026-07-09_r1.55.16_web_global-payouts-groundwork.md) | Web | 해외 아티스트·공연장 정산을 더 많은 국가로 확장하기 위한 기반을 준비했습니다(순차 활성화 예정). |
| 2026-07-09 | [r1.55.15](releases/2026-07-09_r1.55.15_web_paypal-surface-cleanup.md) | Web | 결제 수단을 국내(Toss)/해외(Stripe)로 일원화하는 과정에서, 화면에 남아 있던 PayPal 관련 표시를 정리했습니다. |
| 2026-07-09 | [r1.55.14](releases/2026-07-09_r1.55.14_web_admin-venue-images.md) | Web | 운영 스태프가 관리자 화면에서 공연장의 로고와 커버 이미지를 직접 등록·수정할 수 있습니다. |
| 2026-07-09 | [r1.55.13](releases/2026-07-09_r1.55.13_web_hangout-entry-on-map.md) | Web | 함께 즐기기를 별도 화면 이동 없이 공연 지도 위에서 바로 시작할 수 있습니다. |
| 2026-07-09 | [r1.55.12](releases/2026-07-09_r1.55.12_web_payment-amount-simplify.md) | Web | 결제 화면 상단의 중복 금액 카드를 없애고 금액을 결제 버튼에서 바로 확인하도록 정리해, 필수 동의가 한 화면에 보이게 했습니다. |
| 2026-07-09 | [r1.55.11](releases/2026-07-09_r1.55.11_web_collab-delete-hero-fallback.md) | Web | 협업·모집 글 상세에서 작성자와 운영 스태프가 글을 삭제할 수 있고, 포스터가 없을 때 장르색 배경이 표시됩니다. |
| 2026-07-09 | [r1.55.10](releases/2026-07-09_r1.55.10_web_payment-selector-cleanup.md) | Web | 티켓 결제 화면을 정리하고, 국내(Toss) 결제 시 필수 약관 동의 절차를 추가했습니다. 해외 결제 옵션은 준비 중입니다. |
| 2026-07-09 | [r1.55.9](releases/2026-07-09_r1.55.9_web_ticket-intl-phone.md) | Web | 티켓 구매 정보 입력 화면에서 국가 번호를 선택해 해외 전화번호도 입력할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.8](releases/2026-07-09_r1.55.8_web_collab-post-edit.md) | Web | 작성자와 운영 스태프가 등록한 협업·모집 글을 나중에 수정할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.7](releases/2026-07-09_r1.55.7_web_venue-profile-image-edit.md) | Web | 공연장 관리자가 공연장 프로필 사진을 직접 올리고 수정할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.6](releases/2026-07-09_r1.55.6_web_feed-story-rail-align.md) | Web | 피드 상단 스토리 줄에서 새 게시물이 있는 항목과 없는 항목의 크기·정렬이 어긋나던 부분을 맞췄습니다. |
| 2026-07-09 | [r1.55.5](releases/2026-07-09_r1.55.5_web_map-layer-source-split.md) | Web | 공연 지도의 상단 탭에서 '공연장'은 실제 등록된 공연장만, 'AI'는 AI로 수집한 공연장을 보여주도록 데이터 구분을 명확히 했습니다. |
| 2026-07-09 | [r1.55.4](releases/2026-07-09_r1.55.4_web_artist-youtube-preview.md) | Web | 아티스트 프로필 음악 탭에 YouTube 채널 링크만 넣어도 최신 영상이 자동으로 재생 미리보기로 뜨도록 인식 범위를 넓혔습니다. |
| 2026-07-08 | [r1.55.3](releases/2026-07-08_r1.55.3_web_feed-ai-author-profile.md) | Web | 피드에서 AI가 작성한 글의 작성자 프로필을 열 때 프로필을 불러오지 못하던 문제를 해결하고, 해당 프로필에서 AI 글이 함께 보이도록 했습니다. |
| 2026-07-08 | [r1.55.2](releases/2026-07-08_r1.55.2_web_feed-following-stories.md) | Web | 피드 상단에 팔로우한 프로필과 추천 아티스트를 가로로 보여주는 스토리 레일을 추가하고, 새 글이 올라온 프로필은 링으로 눈에 띄게 표시합니다. |
| 2026-07-08 | [r1.55.1](releases/2026-07-08_r1.55.1_web_chat-link-preview.md) | Web | 채팅 메시지 속 링크를 자동으로 눌러서 열 수 있게 하고, 링크의 제목·설명·이미지를 담은 미리보기 카드를 함께 보여줍니다. |
| 2026-07-08 | [r1.55.0](releases/2026-07-08_r1.55.0_web_chat-photo-attach.md) | Web | 전체 채팅(채널)에서도 사진을 첨부해 보낼 수 있도록 했습니다. 그동안 개인 메시지에서만 가능하던 사진 전송을 커뮤니티 채팅으로 넓혔습니다. |
| 2026-06-25 | [r1.54.12](releases/2026-06-25_r1.54.12_web_venue-photo-ai-fallback.md) | Web | 공연장 사진이 없을 때 빈 화면 대신 AI 포스터나 아바타 이미지로 자연스럽게 대체 표시되도록 해, 어떤 공연장이든 보기 좋은 화면을 보여줍니다. |
| 2026-06-25 | [r1.54.11](releases/2026-06-25_r1.54.11_web_pull-to-refresh.md) | Web | 메인 탭에서 화면을 아래로 당겨서 새로고침하는 기능을 지원해, 최신 콘텐츠를 더 쉽게 불러올 수 있도록 했습니다. |
| 2026-06-25 | [r1.54.10](releases/2026-06-25_r1.54.10_web_guest-list-checkin-tabs.md) | Web | 게스트리스트 관리 화면을 입장 전과 입장 완료로 구분한 탭으로 개편해, 행사 현장에서 입장 현황을 더 빠르게 파악할 수 있도록 했습니다. |
| 2026-06-25 | [r1.54.9](releases/2026-06-25_r1.54.9_web_map-source-toggle.md) | Web | 공연 지도에서 아티스트 소스와 AI 수집 소스를 토글로 구분해 볼 수 있게 했습니다. |
| 2026-06-25 | [r1.54.8](releases/2026-06-25_r1.54.8_web_map-artist-profiles.md) | Web | 공연 지도와 목록에 표시되는 AI 수집 아티스트를 실제 아티스트 프로필 기반으로 개편했습니다. 핀이나 행을 누르면 해당 아티스트의 상세 정보와 공연 목록을 함께 볼 수 있습니다. |
| 2026-06-24 | [r1.54.13](releases/2026-06-24_r1.54.13_web_android-app-links-verification.md) | Web | 외부에서 공유한 공연 링크를 Android 앱에서 열면 브라우저를 거치지 않고 앱이 바로 열리도록 앱 링크 검증을 추가했습니다. |
| 2026-06-24 | [r1.54.6](releases/2026-06-24_r1.54.6_operations_admin-member-profile-edit.md) | Operations | 관리 도구에 회원 통합 프로필 편집 기능을 추가하고, 아티스트 소개와 SNS 정보 저장이 제대로 반영되도록 관리 기능을 개선했습니다. 운영자 전용 기능입니다. |
| 2026-06-23 | [r1.54.7](releases/2026-06-23_r1.54.7_data-pipeline_ai-model-update.md) | Data Pipeline | 공연 정보 분석과 검색에 사용되는 AI 모델을 업데이트해 안정성을 높였습니다. |
| 2026-06-22 | [r1.54.5](releases/2026-06-22_r1.54.5_backend_rank-promotion-authz-hardening.md) | Backend | 등급 승격 처리의 보안을 강화했습니다. |
| 2026-06-22 | [r1.54.4](releases/2026-06-22_r1.54.4_backend_curation-feed-publish-date-sort.md) | Backend | 큐레이션 피드를 발행일 기준으로 정렬해 최신 콘텐츠가 먼저 보이도록 개선했습니다. |
| 2026-06-22 | [r1.54.3](releases/2026-06-22_r1.54.3_web_map-blank-cache-recovery.md) | Web | 일부 기기에서 공연 지도가 빈 화면으로 표시되던 문제를 지도 데이터 캐시 자동 복구로 해소했습니다. |
| 2026-06-22 | [r1.54.2](releases/2026-06-22_r1.54.2_web_event-like-guest-artist.md) | Web | 이벤트 상세에서 좋아요 상태가 유지되도록 수정하고 게스트 아티스트 표시 동작을 개선했습니다. |
| 2026-06-21 | [r1.54.1](releases/2026-06-21_r1.54.1_web_music-links-external-i18n.md) | Web | 아티스트 음악 링크에 외부 열기 버튼을 추가하고 입력 오류 메시지를 다국어로 제공하는 등 음악 링크의 표시와 저장 경험을 개선했습니다. |
| 2026-06-20 | [r1.54.0](releases/2026-06-20_r1.54.0_web_event-cohost.md) | Web | 공연에 공동 주최자를 초대해 함께 관리할 수 있는 기능을 추가했습니다. |
| 2026-06-20 | [r1.53.17](releases/2026-06-20_r1.53.17_web_shared-link-app-deeplink.md) | Web | 공유한 공연 링크를 앱에서 열면 해당 공연이 바로 보이도록 수정했습니다. |
| 2026-06-20 | [r1.53.16](releases/2026-06-20_r1.53.16_web_artist-lineup.md) | Web | 공연을 등록할 때 출연 아티스트(라인업)를 검색해 추가할 수 있게 했습니다. |
| 2026-06-20 | [r1.53.15](releases/2026-06-20_r1.53.15_web_staff-event-highlight.md) | Web | 운영진이 직접 올린 공연이 앱에서 눈에 띄게 강조되도록 했습니다. |
| 2026-06-18 | [3.0.2](releases/2026-06-18_3.0.2_android_play-closed-testing-prep.md) | Android | MiSFY 안드로이드 앱(3.0.2)을 Google Play 비공개 테스트에 올리기 위한 준비를 진행했습니다. |
| 2026-06-18 | [r1.53.12](releases/2026-06-18_r1.53.12_web_beta-tester-signup-page.md) | Web | 안드로이드 비공개 베타 테스터를 모집하는 신청 페이지를 추가했습니다. |
| 2026-06-18 | [r1.53.11](releases/2026-06-18_r1.53.11_web_account-deletion-page.md) | Web | 계정과 데이터 삭제 방법을 안내하는 공개 페이지를 추가했습니다. |
| 2026-06-18 | [r1.53.10](releases/2026-06-18_r1.53.10_web_ticket-organizer-name-snapshot.md) | Web | 공연 주최자 계정이 삭제되어도, 구매한 티켓에 구매 당시의 주최자 이름이 그대로 표시되도록 했습니다. |
| 2026-06-17 | [r1.53.14](releases/2026-06-17_r1.53.14_operations_admin-member-pagination.md) | Operations | 관리 도구의 회원 목록에서 전체 회원을 페이지로 나눠 보고, 등급별로 빠르게 필터링할 수 있도록 개선했습니다. |
| 2026-06-17 | [r1.53.13](releases/2026-06-17_r1.53.13_operations_admin-member-grade-change.md) | Operations | 관리 도구의 회원 관리에서 회원의 등급을 직접 변경할 수 있는 기능을 추가했습니다. |
| 2026-06-16 | [r1.53.9](releases/2026-06-16_r1.53.9_backend_artist-rank-profile-fields.md) | Backend | 아티스트 등업이 승인된 뒤에도 프로필에 장르가 "기타"로 보이거나 자기소개가 비어 있던 문제를 해결해, 등업 신청 시 입력한 정보가 프로필에 그대로 반영되도록 했습니다. |
| 2026-06-16 | [r1.53.8](releases/2026-06-16_r1.53.8_web_profile-photo-edit-touch.md) | Web | 프로필 사진 편집 화면에서 사진을 손가락으로 움직이거나 확대·축소할 수 없고, 완료를 눌러도 저장되지 않던 문제를 해결했습니다. |
| 2026-06-16 | [r1.53.7](releases/2026-06-16_r1.53.7_web_profile-photo-quality.md) | Web | 프로필 사진을 더 높은 화질로 저장하도록 개선해, 아티스트·리스너 프로필 카드의 큰 배경 이미지가 또렷하게 보입니다. |
| 2026-06-15 | [r1.53.6](releases/2026-06-15_r1.53.6_backend_admin-member-delete-fix.md) | Backend | 관리자 회원 관리에서 일부 회원을 삭제할 때 오류가 나던 문제를 해결해, 회원 삭제가 정상적으로 완료되도록 했습니다. |
| 2026-06-13 | [r1.53.5](releases/2026-06-13_r1.53.5_web_shared-event-link-blank-screen.md) | Web | 외부로 공유한 공연 링크를 열면 화면이 비어 보이던 문제를 해결했습니다. |
| 2026-06-12 | [3.0.0](releases/2026-06-12_3.0.0_ios_app-store-review-submission.md) | iOS | MiSFY iOS 3.0.0 빌드를 App Store 심사에 제출하고, App Store Connect에서 심사 대기 상태까지 확인했습니다. |
| 2026-06-12 | [r1.53.4](releases/2026-06-12_r1.53.4_operations_artist-hide-public-surface.md) | Operations | 관리 도구에서 아티스트를 숨김 처리하면 공개 화면에 곧바로 반영되도록 개선했습니다. |
| 2026-06-12 | [r1.53.3](releases/2026-06-12_r1.53.3_data-pipeline_today-card-images.md) | Data Pipeline | Today 화면의 추천 공연 카드에서 일부 이미지가 보이지 않던 문제를 해결해, 공연 이미지가 정상적으로 표시되도록 했습니다. |
| 2026-06-12 | [release-assistant-v0.1](releases/2026-06-12_release-assistant-v0.1_operations_ios-release-assistant-open-source.md) | Operations | iOS 앱 출시 준비를 단계별로 도와주는 iOS Release Assistant를 오픈소스 도구로 정리하고, 초보자도 따라갈 수 있도록 문서를 보강했습니다. |
| 2026-06-09 | [r1.53.2](releases/2026-06-09_r1.53.2_operations_report-notification-routing.md) | Operations | POMFS 운영 보고와 자동 알림 메일의 기본 수신 경로를 정리해, 중요한 운영 알림이 한 곳으로 모이도록 개선했습니다. |
| 2026-06-09 | [r1.53.1](releases/2026-06-09_r1.53.1_web_feed-genre-badges.md) | Web | Feed 카드에서 일반 AI 표시 대신 공연과 콘텐츠의 장르를 더 분명하게 볼 수 있도록 장르 뱃지를 표시했습니다. |
| 2026-06-09 | [release-history-v4](releases/2026-06-09_release-history-v4_operations_public-release-history-sanitized-refresh.md) | Operations | 공개 릴리즈 히스토리를 정제해 내부 개발 로그성 항목을 제거하고, 실제 사용자에게 설명할 수 있는 변경 이력 중심으로 다시 정리했습니다. |
| 2026-06-08 | [r1.53.0](releases/2026-06-08_r1.53.0_web_today-nearby-new-shows.md) | Web | Today 화면의 "새로운 공연"을 내 주변과 가까운 날짜를 기준으로 똑똑하게 추천하도록 개선했습니다. |
| 2026-06-07 | [r1.52.13](releases/2026-06-07_r1.52.13_web_curation-post-comments.md) | Web | 피드의 큐레이션 글에도 댓글로 의견을 나눌 수 있도록 댓글 기능을 추가했습니다. |
| 2026-06-07 | [r1.52.12](releases/2026-06-07_r1.52.12_data-pipeline_map-data-quality.md) | Data Pipeline | 공연 지도에 잘못 수집되거나 잘못된 위치에 표시되던 항목을 정리하고, 앞으로 더 정확한 공연 정보만 노출되도록 데이터 품질을 개선했습니다. |
| 2026-06-07 | [r1.52.11](releases/2026-06-07_r1.52.11_operations_app-homepage-stats-alignment.md) | Operations | 앱과 공식 홈페이지에 표시되는 공연장·아티스트·국가 수치가 항상 동일한 기준의 최신 값으로 함께 정렬되도록 정비했습니다. |
| 2026-06-06 | [r1.52.7](releases/2026-06-06_r1.52.7_web_venue-detail-upcoming-cards-fix.md) | Web | 공연 지도에서 공연장 상세로 들어갔을 때 예정 공연 카드가 비어 보이던 문제를 수정해, 예정 공연 정보가 정상적으로 표시됩니다. |
| 2026-06-06 | [r1.52.10](releases/2026-06-06_r1.52.10_data-pipeline_ai-event-geocode-enrichment.md) | Data Pipeline | AI로 수집된 공연이 지도에 올바른 위치로 표시되도록 위치 정보를 보강하고, 매일 진행되는 데이터 정리 과정을 더 빠르고 안정적으로 개선했습니다. |
| 2026-06-06 | [r1.52.8](releases/2026-06-06_r1.52.8_web_shows-list-viewport-scope.md) | Web | 공연 지도의 리스트 보기가 항상 현재 보이는 지도 화면 범위의 공연만 보여주도록 개선했습니다. |
| 2026-06-06 | [r1.52.9](releases/2026-06-06_r1.52.9_operations_event-auto-publish.md) | Operations | 매일 자동으로 수집된 공연 중 발행 기준을 충족하는 공연이 자동으로 앱에 올라가도록 개선했습니다. |
| 2026-06-06 | [r1.52.6](releases/2026-06-06_r1.52.6_backend_artist-follow-foundation.md) | Backend | 더 다양한 아티스트를 팔로우할 수 있는 기반을 마련하고, 일부 프로필에서 참석한 공연 목록이 보이지 않던 문제를 해결했습니다. |
| 2026-06-05 | [r1.52.4](releases/2026-06-05_r1.52.4_backend_public-pii-hardening-rollout.md) | Backend | 공개 화면에 제공되는 정보가 꼭 필요한 항목만 포함되도록 개인정보 보호를 한층 더 확대했습니다. |
| 2026-06-05 | [r1.52.5](releases/2026-06-05_r1.52.5_operations_release-deploy-automation.md) | Operations | 앱 업데이트가 더 빠르고 안정적으로 반영되도록 배포 과정을 정비했으며, 사용자가 체감하는 기능 변화는 없습니다. |
| 2026-06-05 | [r1.52.3](releases/2026-06-05_r1.52.3_web_event-map-image-display.md) | Web | 공연 지도의 리스트 보기에서 일부 공연 항목의 이미지가 깨져 보이던 문제를 개선해, 깔끔한 이미지로 표시되도록 했습니다. |
| 2026-06-05 | [r1.52.2](releases/2026-06-05_r1.52.2_backend_signup-email-duplicate-prevention.md) | Backend | 같은 이메일 주소로 서로 다른 로그인 방식을 쓰면 별개의 계정이 따로 만들어지던 문제를 개선해, 한 사람이 하나의 계정으로 일관되게 이용할 수 있도록 회원가입·로그인 처리를 강화했습니다. |
| 2026-06-05 | [r1.52.1](releases/2026-06-05_r1.52.1_backend_privacy-hardening.md) | Backend | 공개 화면에 제공되는 정보가 꼭 필요한 항목만 포함되도록 개인정보 보호를 강화했습니다. |
| 2026-06-05 | [r1.51.1](releases/2026-06-05_r1.51.1_web_shows-venue-detail-crash-fix.md) | Web | 공연 지도에서 공연장 상세 화면에 들어갈 때 모든 공연장에서 오류 페이지가 뜨던 문제를 해결했습니다. |
| 2026-06-05 | [r1.52.0](releases/2026-06-05_r1.52.0_operations_discovery-collection-publish-pipeline.md) | Operations | 공연·공연장 정보가 매일 자동으로 수집·정리되어 더 많은 공연장과 한국 공연이 앱에 노출됩니다. |
| 2026-06-05 | [r1.51.9](releases/2026-06-05_r1.51.9_backend_curation-feed-auto-publish.md) | Backend | 월간 큐레이션 일정의 공연 영상이 앱 피드에 자동으로 올라오는 과정을 정비해 더 자연스럽고 정확하게 발행됩니다. |
| 2026-06-05 | [r1.51.4](releases/2026-06-05_r1.51.4_web_legal-docs-bizinfo-toggle.md) | Web | 개인정보처리방침과 이용약관을 관련 법 기준에 맞게 보강하고, 법률 페이지에서 한국어와 영어를 바로 전환해 볼 수 있게 했습니다. |
| 2026-06-04 | [r1.51.2](releases/2026-06-04_r1.51.2_web_shows-list-4category-order.md) | Web | 공연 지도의 리스트 보기에서 공연이 더 직관적인 순서로 정렬되도록 개선했습니다. |
| 2026-06-04 | [r1.51.3](releases/2026-06-04_r1.51.3_web_refund-policy-consistency.md) | Web | 공연별 환불 정책이 구매 화면, 환불 화면, 실제 환불 처리에 일관되게 표시·적용되도록 정리했습니다. |
| 2026-06-04 | [r1.51.5](releases/2026-06-04_r1.51.5_web_artist-share-drop-card.md) | Web | 아티스트 프로필 공유 링크가 예시 데이터 대신 실제 정보가 담긴 "드롭 명함" 화면으로 곧바로 연결됩니다. |
| 2026-06-04 | [r1.51.7](releases/2026-06-04_r1.51.7_web_onboarding-nickname-duplicate-check.md) | Web | 가입 온보딩에서 이미 사용 중인 닉네임을 고르면 곧바로 알려주고 막아줍니다. |
| 2026-06-04 | [r1.51.8](releases/2026-06-04_r1.51.8_web_paypal-unsupported-notice.md) | Web | PayPal 미지원 국가에서의 안내 문구를 명확히 다듬고, 결제 후 주최자 알림과 환불 흐름을 함께 개선했습니다. |
| 2026-06-04 | [r1.51.6](releases/2026-06-04_r1.51.6_web_share-deeplink.md) | Web | 공유한 아티스트·공연장·게시물 링크가 앱의 알맞은 화면으로 더 정확하게 열립니다. |
| 2026-06-04 | [r1.51.10](releases/2026-06-04_r1.51.10_ios_onboarding-complete-fix.md) | iOS | 신규 가입 마지막 "시작하기" 단계에서 일부 사용자가 튕기던 문제를 찾아 수정했습니다. |
| 2026-06-03 | [r1.50.20](releases/2026-06-03_r1.50.20_web_sidebar-profile-sheet.md) | Web | 햄버거 메뉴 안의 프로필 사진을 눌러도 반응하지 않던 문제를 수정했습니다. |
| 2026-06-03 | [r1.50.19](releases/2026-06-03_r1.50.19_web_search-event-result-navigation.md) | Web | 검색 결과에서 이벤트를 선택해도 상세 화면으로 이동하지 않던 문제를 수정했습니다. |
| 2026-06-02 | [r1.51.0](releases/2026-06-02_r1.51.0_web_global-chat-full-go.md) | Web | MiSFY 커뮤니티에서 메시지와 이벤트 채팅을 더 안정적으로 사용할 수 있도록 글로벌 채팅 기반을 정식 적용했습니다. |
| 2026-06-01 | [r1.50.22](releases/2026-06-01_r1.50.22_backend_admin-member-delete-transactional-cleanup.md) | Backend | 관리자 패널에서 회원 삭제가 더 안정적으로 완료되도록 서버 삭제 흐름을 보강했습니다. |
| 2026-06-01 | [r1.50.21](releases/2026-06-01_r1.50.21_backend_misfy-email-template-delivery.md) | Backend | 회원가입, 인증, 비밀번호, 티켓, 문의 관련 메일을 MiSFY 브랜드 디자인 템플릿으로 보낼 수 있도록 메일 발송 구조를 정리했습니다. |
| 2026-06-01 | [r1.50.18](releases/2026-06-01_r1.50.18_web_today-sub-banners.md) | Web | Today 화면 상단 서브배너를 About Us, YouTube, Instagram 중심으로 정리하고, About Us 외부 링크와 YouTube 카드 테두리 가시성을 개선했습니다. |
| 2026-05-31 | [r1.50.20](releases/2026-05-31_r1.50.20_operations_multilingual-rollup.md) | Operations | POMFS의 다국어 작업 범위를 한 번에 정리했습니다. 커뮤니티 웹 active route, 알림/푸시, 기기 언어 자동 선택, iOS 언어 전달, 메일 템플릿까지 ko/en/ja/es/th 기준으로 일관된 언어 경험을 제공하도록 정리했습니다. |
| 2026-05-31 | [r1.50.19](releases/2026-05-31_r1.50.19_backend_notification-language-i18n.md) | Backend | 알림 목록과 푸시 알림이 사용자의 선택 언어 또는 기기 언어를 더 잘 따르도록 다국어 처리를 보강했습니다. |
| 2026-05-31 | [r1.50.17](releases/2026-05-31_r1.50.17_web_web-i18n-admin-checkpoint.md) | Web | 커뮤니티 웹 active route의 ko/en/ja/es/th 선택 UI 언어 전환 범위를 정리하고, 각 route family의 smoke 검증과 운영 배포를 완료했습니다. |
| 2026-05-28 | [r1.50.16](releases/2026-05-28_r1.50.16_web_paypal-checkout-redirect-recovery.md) | Web | 티켓 구매에서 PayPal 결제 승인 화면으로 이동하는 방식을 조정해 결제 테스트 중 PayPal 오류 페이지가 열리던 문제를 완화했습니다. |
| 2026-05-28 | [r1.50.15](releases/2026-05-28_r1.50.15_web_profile-payout-account-delete-fix.md) | Web | 프로필 설정의 정산 계좌 등록 이동과 계정 삭제 확인 흐름을 복구했습니다. |
| 2026-05-28 | [r1.50.14](releases/2026-05-28_r1.50.14_web_paypal-oauth-onboarding-payouts.md) | Web | 아티스트와 베뉴 회원가입 온보딩에서 국가에 따라 국내 계좌와 PayPal 정산 계정 연동을 안내하도록 확장했습니다. |
| 2026-05-28 | [r1.50.9](releases/2026-05-28_r1.50.9_web_paypal-live-settlement-fee-config.md) | Web | PayPal 결제 선택 흐름을 다시 활성화하고, 관리자 Payments 화면에서 정산 수수료를 직접 조정할 수 있게 했습니다. |
| 2026-05-28 | [r1.50.13](releases/2026-05-28_r1.50.13_backend_email-auth-session-member-delete-recovery.md) | Backend | 이메일 인증 완료 후 로그인 상태 유지와 관리자 회원 삭제 흐름을 서버에서 보강했습니다. |
| 2026-05-28 | [r1.50.12](releases/2026-05-28_r1.50.12_web_email-code-session-recovery.md) | Web | 이메일 인증번호 입력 후 인증 완료 상태가 바로 유지되도록 웹 인증 흐름을 보강했습니다. |
| 2026-05-28 | [r1.50.11](releases/2026-05-28_r1.50.11_web_share-actions-deeplink-recovery.md) | Web | 공유하기 버튼과 공연 상세 링크가 더 안정적으로 동작하도록 개선했습니다. |
| 2026-05-28 | [r1.50.10](releases/2026-05-28_r1.50.10_web_legacy-password-login-recovery.md) | Web | 기존 이메일 계정의 로그인 입력 검증과 비밀번호 재설정 진입 흐름을 보강했습니다. |
| 2026-05-25 | [r1.50.8](releases/2026-05-25_r1.50.8_ios_ios-payment-return-flow.md) | iOS | iOS 앱에서 Npay와 Toss 결제 후 POMFS 화면으로 돌아오는 흐름을 보강했습니다. |
| 2026-05-25 | [r1.50.8](releases/2026-05-25_r1.50.8_backend_ticket-payment-email-delivery.md) | Backend | 티켓 결제 후 완료 화면으로 이어지는 흐름과 결제/환불 메일 발송 흐름을 안정화했습니다. |
| 2026-05-23 | [r1.50.7](releases/2026-05-23_r1.50.7_backend_settlement-payout-reconciliation.md) | Backend | 정산 화면과 관리자 정산 흐름에서 PayPal 지급과 결제 대사 흐름을 더 정확하게 확인할 수 있도록 보강했습니다. |
| 2026-05-23 | [r1.50.7](releases/2026-05-23_r1.50.7_backend_my-settlement-aggregation.md) | Backend | 정산 화면이 최신 공연 티켓 주문 구조까지 반영해서 판매 금액을 집계하도록 보강했습니다. |
| 2026-05-22 | [r1.50.6](releases/2026-05-22_r1.50.6_backend_paypal-refund-cascade.md) | Backend | PayPal로 결제한 티켓도 환불 완료 후 안내 메일, 공연 생성자 알림, 환불 상태 표시가 Toss 결제와 같은 흐름으로 처리되도록 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_ios_ios-ticket-deeplink-scheme.md) | iOS | iOS 앱에서 티켓 메일의 앱 열기 버튼이 티켓 화면으로 이어질 수 있도록 딥링크 처리를 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_backend_ticket-refund-notifications-management.md) | Backend | 티켓 환불 완료 후 안내 메일과 공연 관리 화면의 환불 상태 표시가 더 정확해지도록 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_backend_ticket-refund-host-notifications.md) | Backend | 티켓 환불이 완료되면 공연 생성자가 알림에서 관련 티켓 관리 화면으로 이동할 수 있도록 알림 흐름을 보강했습니다. |
| 2026-05-22 | [release-history-v3](releases/2026-05-22_release-history-v3_operations_release-history-claude-code-token-snapshots.md) | Operations | Public release notes에서 Claude Code 누적 토큰 사용량도 함께 확인할 수 있도록 자동화를 보강했습니다. |
| 2026-05-22 | [r1.50.4](releases/2026-05-22_r1.50.4_backend_ticket-email-detail-scanner-recovery.md) | Backend | 결제 완료와 티켓 발급 메일, 나의 티켓 상세 보기, QR 확인, 티켓 스캐너 흐름을 실제 발급 티켓 기준으로 보강했습니다. |
| 2026-05-22 | [release-history-v2](releases/2026-05-22_release-history-v2_operations_release-history-codex-token-snapshots.md) | Operations | Public release notes와 iOS README가 같은 Codex 누적 토큰 스냅샷을 표시하도록 release history 자동화를 보강했습니다. |
| 2026-05-22 | [r1.50.3](releases/2026-05-22_r1.50.3_ios_ios-scoped-location-webview.md) | iOS | iOS 앱에서 위치 기능이 필요한 화면에서만 동작하도록 허용 범위를 조정했습니다. |
| 2026-05-22 | [r1.50.3](releases/2026-05-22_r1.50.3_web_scoped-location-routes.md) | Web | Today와 Shows에서 필요한 위치 기능을 다시 사용할 수 있도록 하면서 결제 화면에서는 위치 사용을 막았습니다. |
| 2026-05-22 | [r1.50.2](releases/2026-05-22_r1.50.2_backend_ticket-visibility-recovery.md) | Backend | 실제 승인된 티켓 결제가 나의 티켓에 표시되도록 결제 확정과 티켓 조회 흐름을 보강했습니다. |
| 2026-05-22 | [r1.50.4](releases/2026-05-22_r1.50.4_ios_ios-codex-token-usage-snapshot.md) | iOS | iOS 앱 README에서 Codex 누적 토큰 사용량을 확인할 수 있도록 공개 스냅샷을 추가했습니다. |
| 2026-05-22 | [r1.50.1](releases/2026-05-22_r1.50.1_backend_payment-completion.md) | Backend | 티켓 결제가 실제 승인 후 구매 완료와 티켓 발급으로 이어지도록 결제 완료 흐름을 개선했습니다. |
| 2026-05-22 | [r1.50.1](releases/2026-05-22_r1.50.1_ios_ios-payment-webview.md) | iOS | iOS 앱에서 결제 앱으로 이동하고 다시 돌아오는 흐름을 개선했습니다. |
| 2026-05-21 | [r1.49.13](releases/2026-05-21_r1.49.13_web_event-social-links-managed-cards.md) | Web | 공연 수정 후 상세 정보, 티켓 금액, 유튜브·인스타그램 링크 표시가 더 일관되게 반영되도록 개선했습니다. |
| 2026-05-21 | [r1.49.12](releases/2026-05-21_r1.49.12_web_managed-event-edit-navigation.md) | Web | 공연 수정 후 관리 목록의 가격 표시와 뒤로가기 흐름을 개선했습니다. |
| 2026-05-21 | [r1.49.11](releases/2026-05-21_r1.49.11_web_likes-auth-persistence-web.md) | Web | 앱 재실행 후에도 좋아요한 공연이 Likes 화면과 공연 상세에서 유지되도록 개선했습니다. |
| 2026-05-21 | [r1.49.11](releases/2026-05-21_r1.49.11_backend_likes-auth-persistence-api.md) | Backend | 공연 좋아요 상태를 더 정확히 조회하도록 서버 응답을 보강했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_web_event-detail-flow.md) | Web | 공연 상세, 좋아요, 티켓/게스트리스트, 공유 흐름의 안정성을 개선했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_web_apple-login-routing-fallback-fix.md) | Web | 운영 커뮤니티 웹에서 Apple 로그인 버튼이 잘못된 로그인 경로로 이동하던 문제를 수정했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_backend_event-owner-api-guard.md) | Backend | 공연을 만든 계정이 자신의 공연에 티켓 구매나 게스트리스트 신청을 하지 않도록 서버 검증을 추가했습니다. |
| 2026-05-21 | [release-history-v1](releases/2026-05-21_release-history-v1_operations_release-history-scaffold.md) | Operations | POMFS 변경 이력을 구조적으로 기록하고 검증하는 release history 체계를 추가했습니다. |
| 2026-05-17 | [r1.43](releases/2026-05-17_r1.43_operations_session-handoff-automation.md) | Operations | 내부 릴리스 및 세션 handoff 자동화를 개선했습니다. |

## By Component

### iOS

| Date | Version | Summary |
|---|---|---|
| 2026-06-12 | [3.0.0](releases/2026-06-12_3.0.0_ios_app-store-review-submission.md) | MiSFY iOS 3.0.0 빌드를 App Store 심사에 제출하고, App Store Connect에서 심사 대기 상태까지 확인했습니다. |
| 2026-06-04 | [r1.51.10](releases/2026-06-04_r1.51.10_ios_onboarding-complete-fix.md) | 신규 가입 마지막 "시작하기" 단계에서 일부 사용자가 튕기던 문제를 찾아 수정했습니다. |
| 2026-05-25 | [r1.50.8](releases/2026-05-25_r1.50.8_ios_ios-payment-return-flow.md) | iOS 앱에서 Npay와 Toss 결제 후 POMFS 화면으로 돌아오는 흐름을 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_ios_ios-ticket-deeplink-scheme.md) | iOS 앱에서 티켓 메일의 앱 열기 버튼이 티켓 화면으로 이어질 수 있도록 딥링크 처리를 보강했습니다. |
| 2026-05-22 | [r1.50.3](releases/2026-05-22_r1.50.3_ios_ios-scoped-location-webview.md) | iOS 앱에서 위치 기능이 필요한 화면에서만 동작하도록 허용 범위를 조정했습니다. |
| 2026-05-22 | [r1.50.4](releases/2026-05-22_r1.50.4_ios_ios-codex-token-usage-snapshot.md) | iOS 앱 README에서 Codex 누적 토큰 사용량을 확인할 수 있도록 공개 스냅샷을 추가했습니다. |
| 2026-05-22 | [r1.50.1](releases/2026-05-22_r1.50.1_ios_ios-payment-webview.md) | iOS 앱에서 결제 앱으로 이동하고 다시 돌아오는 흐름을 개선했습니다. |

### Android

| Date | Version | Summary |
|---|---|---|
| 2026-12-07 | [3.0.7 (27)](releases/2026-12-07_3.0.7-27_android_android-live-broadcast-microphone.md) | 안드로이드 앱에서 라이브 송출 시 마이크를 사용할 수 있도록 준비했습니다. |
| 2026-10-26 | [3.0.7 (25)](releases/2026-10-26_3.0.7-25_android_android-3-0-7-new-address.md) | 안드로이드 앱이 새 접속 환경으로 연결되도록 업데이트했습니다. |
| 2026-10-24 | [3.0.7 (25)](releases/2026-10-24_3.0.7-25_android_android-app-misfy-links.md) | app.misfy.ai 주소의 링크를 안드로이드 앱에서 바로 열 수 있습니다. |
| 2026-10-20 | [3.0.7 (25)](releases/2026-10-20_3.0.7-25_android_android-new-address-rollout.md) | 안드로이드 앱이 새 서비스 주소로 접속하도록 업데이트되었습니다. |
| 2026-10-08 | [3.0.6 (22)](releases/2026-10-08_3.0.6-22_android_android-app-links-misfy.md) | app.misfy.ai 주소의 링크를 안드로이드 앱에서 바로 열 수 있게 되었습니다. |
| 2026-09-27 | [3.0.5 (21)](releases/2026-09-27_3.0.5-21_android_android-google-login-fix.md) | 일부 안드로이드 기기에서 Google 로그인 시 계정을 선택한 뒤 로그인이 완료되지 않던 문제를 수정했습니다. |
| 2026-07-22 | [3.0.2](releases/2026-07-22_3.0.2_android_google-login-fix.md) | 안드로이드 앱 첫 화면에서 구글 로그인이 실패하던 문제를 근본적으로 해결했습니다. |
| 2026-06-18 | [3.0.2](releases/2026-06-18_3.0.2_android_play-closed-testing-prep.md) | MiSFY 안드로이드 앱(3.0.2)을 Google Play 비공개 테스트에 올리기 위한 준비를 진행했습니다. |

### Web

| Date | Version | Summary |
|---|---|---|
| 2026-12-21 | [r1.56.209](releases/2026-12-21_r1.56.209_web_invitation-code-regeneration-blocked.md) | 이미 발급된 초대 코드를 새로 받는 기능이 제한되어, 초대 코드가 한 번 발급된 뒤에는 바뀌지 않습니다. |
| 2026-12-19 | [r1.56.208](releases/2026-12-19_r1.56.208_web_show-cancel-refund-safeguards.md) | 공연 취소와 회원 탈퇴 상황에서 환불이 더 정확하게 처리되도록 보강했습니다. |
| 2026-12-19 | [r1.56.207](releases/2026-12-19_r1.56.207_web_instagram-connect-button-fix.md) | 인스타그램 연결 중 다른 앱으로 나갔다 돌아오면 연결 버튼이 눌리지 않던 문제를 해결했습니다. |
| 2026-12-19 | [r1.56.206](releases/2026-12-19_r1.56.206_web_artist-invite-benefits-and-links.md) | 아티스트가 지인을 초대하고 혜택을 받을 수 있도록 초대 화면과 공유 링크가 개선되었습니다. |
| 2026-12-11 | [r1.56.205](releases/2026-12-11_r1.56.205_web_instagram-connect-app-return.md) | 인스타그램 계정을 연동한 뒤 MiSFY 앱으로 돌아오는 과정을 더 안정적으로 개선했습니다. |
| 2026-12-06 | [r1.56.204](releases/2026-12-06_r1.56.204_web_ticket-list-stable-order.md) | 티켓 목록과 결제 완료 화면에서 티켓이 항상 같은 순서로 보이도록 개선했습니다. |
| 2026-12-05 | [r1.56.203](releases/2026-12-05_r1.56.203_web_tab-navigation-display-fix.md) | 탭을 이동할 때 화면 표시가 어색하던 문제를 바로잡았습니다. |
| 2026-12-05 | [r1.56.202](releases/2026-12-05_r1.56.202_web_guest-list-application-upgrade.md) | 게스트 리스트 신청 양식이 풍부해지고, 마감과 검토 안내가 더 정확해졌습니다. |
| 2026-12-04 | [r1.56.201](releases/2026-12-04_r1.56.201_web_faster-discover-loading.md) | 발견 화면이 더 빠르게 열리도록 불러오는 방식을 개선했습니다. |
| 2026-12-02 | [r1.56.200](releases/2026-12-02_r1.56.200_web_refund-deadline-timezone.md) | 환불 마감 시각이 공연장이 있는 지역의 시간대로 계산됩니다. |
| 2026-12-02 | [r1.56.199](releases/2026-12-02_r1.56.199_web_settlement-payout-date-display.md) | 정산 화면에서 다음 지급 예정일과 지급 보류 표시가 실제 지급 기준에 맞게 보입니다. |
| 2026-12-02 | [r1.56.198](releases/2026-12-02_r1.56.198_web_signup-instagram-and-post-guidance.md) | 가입 첫 단계에서 인스타그램 아이디를 고를 수 있고, 게시와 계좌 연결 실패 시 이유를 안내합니다. |
| 2026-12-02 | [r1.56.197](releases/2026-12-02_r1.56.197_web_profile-photo-original-and-genre-name.md) | 프로필 사진이 원본 비율로 더 자연스럽게 보이고, 장르 이름이 정리되었습니다. |
| 2026-12-02 | [r1.56.196](releases/2026-12-02_r1.56.196_web_mixcloud-artist-application.md) | 아티스트 등급 신청과 공연 카드 링크에서 Mixcloud를 사용할 수 있습니다. |
| 2026-11-30 | [r1.56.195](releases/2026-11-30_r1.56.195_web_search-video-posts-fix.md) | 검색 결과에서 영상이 포함된 게시물이 빠지지 않고 표시되도록 수정했습니다. |
| 2026-11-30 | [r1.56.194](releases/2026-11-30_r1.56.194_web_venue-owner-profile-fix.md) | 공연장 주인을 눌렀을 때 프로필 화면이 정상적으로 열리도록 개선했습니다. |
| 2026-11-27 | [r1.56.193](releases/2026-11-27_r1.56.193_web_home-hero-youtube-alerts-and-security.md) | 홈 화면의 영상 표시와 새 영상 알림을 정리하고 보안을 강화했습니다. |
| 2026-11-24 | [r1.56.192](releases/2026-11-24_r1.56.192_web_posting-security-hardening.md) | 공연 및 피드 글을 작성하고 수정하는 과정의 보안을 강화했습니다. |
| 2026-11-10 | [r1.56.191](releases/2026-11-10_r1.56.191_web_service-stability-and-experience-improvements.md) | 앱 전반의 화면 사용성과 서비스 안정성을 개선했습니다. |
| 2026-11-09 | [r1.56.190](releases/2026-11-09_r1.56.190_web_ranking-stability.md) | 이용자가 몰리는 시간대에도 랭킹이 안정적으로 표시되도록 개선했습니다. |
| 2026-11-09 | [r1.56.189](releases/2026-11-09_r1.56.189_web_security-hardening.md) | 로그인과 협업 정보 보호를 위해 보안을 강화했습니다. |
| 2026-10-28 | [r1.56.188](releases/2026-10-28_r1.56.188_web_super-admin-recognition.md) | 관리 화면에서 슈퍼관리자 권한이 항상 정확하게 표시되도록 개선했습니다. |
| 2026-10-28 | [r1.56.187](releases/2026-10-28_r1.56.187_web_new-member-push-default-off.md) | '새로운 회원' 알림의 기본 설정을 꺼짐으로 바꿨습니다. |
| 2026-10-26 | [r1.56.186](releases/2026-10-26_r1.56.186_web_security-hardening.md) | 로그인, 명단 조회, 기록 관리 전반의 보안과 개인정보 보호를 강화했습니다. |
| 2026-10-26 | [r1.56.185](releases/2026-10-26_r1.56.185_web_venue-info-privacy-and-alerts.md) | 공연장 화면의 공개 정보 범위를 정리하고 알림 표시를 개선했습니다. |
| 2026-10-26 | [r1.56.184](releases/2026-10-26_r1.56.184_web_poster-full-display.md) | 공연 포스터가 잘리지 않고 4:5 비율로 전체가 보이도록 개선했습니다. |
| 2026-10-25 | [r1.56.183](releases/2026-10-25_r1.56.183_web_speed-and-security.md) | 화면 로딩 속도를 개선하고 보안을 강화했습니다. |
| 2026-10-25 | [r1.56.182](releases/2026-10-25_r1.56.182_web_settlement-and-refund-clarity.md) | 정산 시작 안내와 환불 상태 표시를 더 정확하게 다듬었습니다. |
| 2026-10-25 | [r1.56.181](releases/2026-10-25_r1.56.181_web_genre-and-visitor-view.md) | 가입·공연장 신청의 장르 선택지를 통일하고 방문자 화면을 정돈했습니다. |
| 2026-10-25 | [r1.56.180](releases/2026-10-25_r1.56.180_web_sharing-and-address-fixes.md) | 프로필 공유 미리보기와 옛 주소 이동, 로그인 복귀 동작을 바로잡았습니다. |
| 2026-10-25 | [r1.56.179](releases/2026-10-25_r1.56.179_web_artist-drop-profile-editing.md) | 아티스트 드롭과 프로필에서 직접 수정할 수 있는 항목이 크게 늘었습니다. |
| 2026-10-25 | [r1.56.178](releases/2026-10-25_r1.56.178_web_audio-player.md) | 음악을 앱 어디에서든 이어서 들을 수 있는 공용 오디오 플레이어와 미니 플레이어가 추가되었습니다. |
| 2026-10-24 | [r1.56.177](releases/2026-10-24_r1.56.177_web_security-hardening.md) | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-10-24 | [r1.56.176](releases/2026-10-24_r1.56.176_web_new-share-link-address.md) | 공유 링크와 미리보기의 대표 주소가 app.misfy.ai로 바뀌었습니다. |
| 2026-10-24 | [r1.56.175](releases/2026-10-24_r1.56.175_web_maintenance-notice-screen.md) | 서비스 업데이트나 일시적인 장애 시 오류 화면 대신 점검 안내 화면이 표시됩니다. |
| 2026-10-24 | [r1.56.174](releases/2026-10-24_r1.56.174_web_service-reservation-refund.md) | 서비스 예약 주문을 운영자가 환불할 수 있고, 예약 정보와 금액이 더 알아보기 쉽게 표시됩니다. |
| 2026-10-23 | [r1.56.173](releases/2026-10-23_r1.56.173_web_share-image-notification-security.md) | 공유 이미지 생성과 알림 수신 설정을 바로잡고 보안을 강화했습니다. |
| 2026-10-23 | [r1.56.172](releases/2026-10-23_r1.56.172_web_profile-and-share-page-updates.md) | 공연장 프로필과 공유 페이지의 구성과 화면 대응을 개선했습니다. |
| 2026-10-23 | [r1.56.171](releases/2026-10-23_r1.56.171_web_screen-display-improvements.md) | 여러 화면에서 잘못 보이던 표시를 바로잡고 공연장 관련 화면의 불러오기 속도를 개선했습니다. |
| 2026-10-23 | [r1.56.170](releases/2026-10-23_r1.56.170_web_project-and-keyboard-fixes.md) | 프로젝트 모집과 입력 화면에서 발생하던 여러 불편을 바로잡았습니다. |
| 2026-10-23 | [r1.56.169](releases/2026-10-23_r1.56.169_web_ops-event-management-upgrade.md) | 운영자가 공연을 더 쉽게 찾고 수정할 수 있도록 공연 관리 화면을 개편했습니다. |
| 2026-10-23 | [r1.56.168](releases/2026-10-23_r1.56.168_web_live-concert-push-and-explore.md) | 관심 장르의 공연 실황을 저녁에 알려 드리는 알림이 새로 생겼습니다. |
| 2026-10-21 | [r1.56.167](releases/2026-10-21_r1.56.167_web_private-venue-review-ratings.md) | 공연장 리뷰의 별점이 다른 이용자에게 공개되지 않도록 바뀌었고, 리뷰 작성 화면에서 이를 안내합니다. |
| 2026-10-20 | [r1.56.166](releases/2026-10-20_r1.56.166_web_promoter-label-dashboard.md) | 프로모터와 레이블 계정의 대시보드 이동과 공개 카드 표시를 개선했습니다. |
| 2026-10-20 | [r1.56.165](releases/2026-10-20_r1.56.165_web_venue-pages-privacy-and-permissions.md) | 공연장 화면의 정보 노출과 권한 확인을 정비하고 보안을 강화했습니다. |
| 2026-10-20 | [r1.56.164](releases/2026-10-20_r1.56.164_web_poster-full-display.md) | 공연 포스터가 잘리지 않고 원본 모습 그대로 보이도록 개선했습니다. |
| 2026-10-18 | [r1.56.163](releases/2026-10-18_r1.56.163_web_app-login-and-official-address.md) | 앱에서의 로그인 과정과 공식 주소 안내를 개선했습니다. |
| 2026-10-18 | [r1.56.162](releases/2026-10-18_r1.56.162_web_security-hardening.md) | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-10-18 | [r1.56.161](releases/2026-10-18_r1.56.161_web_unified-genre-choices.md) | 가입과 공연장 신청 화면의 장르 선택지를 하나의 기준으로 통일했습니다. |
| 2026-10-17 | [r1.56.160](releases/2026-10-17_r1.56.160_web_login-stability-improvements.md) | 이미 로그인된 상태에서 Studio로 이동할 때 오류 화면이 나타나던 문제를 해결했습니다. |
| 2026-10-17 | [r1.56.159](releases/2026-10-17_r1.56.159_web_public-card-links-section.md) | 공개 카드의 링크 섹션이 'SNS 링크' 설정과 별개로 표시되도록 개선했습니다. |
| 2026-10-16 | [r1.56.158](releases/2026-10-16_r1.56.158_web_old-profile-link-redirect.md) | 프로필 아이디를 바꾼 뒤에도 이전 프로필 주소로 접속하면 새 주소로 자동 연결됩니다. |
| 2026-10-15 | [r1.56.157](releases/2026-10-15_r1.56.157_web_payment-status-accuracy.md) | 주문 결제 상태와 판매자 정산 관련 알림 처리의 정확도를 높였습니다. |
| 2026-10-15 | [r1.56.156](releases/2026-10-15_r1.56.156_web_artist-drop-multi-cover.md) | 아티스트 드롭 편집 화면에서 커버 설정이 여러 장 커버 방식으로 통일되었습니다. |
| 2026-10-14 | [r1.56.155](releases/2026-10-14_r1.56.155_web_settlement-status-display.md) | 티켓 판매가 불가능한 판매자의 국내 정산 수단이 '활성'으로 표시되던 문제를 바로잡았습니다. |
| 2026-10-14 | [r1.56.154](releases/2026-10-14_r1.56.154_web_directory-loading-speed.md) | 여러 조건을 함께 선택했을 때 디렉터리가 느려지거나 불러오지 못하던 문제를 개선했습니다. |
| 2026-10-14 | [r1.56.153](releases/2026-10-14_r1.56.153_web_share-preview-auto-subscribe.md) | 공개 프로필 주소 공유 화면과 아티스트 구독 흐름을 개선했습니다. |
| 2026-10-14 | [r1.56.152](releases/2026-10-14_r1.56.152_web_artist-drop-profile-editing.md) | 아티스트 드롭과 프로필에서 직접 수정할 수 있는 항목이 늘어났습니다. |
| 2026-10-12 | [r1.56.151](releases/2026-10-12_r1.56.151_web_security-hardening.md) | 웹 접속 보안을 강화했습니다. |
| 2026-10-12 | [r1.56.150](releases/2026-10-12_r1.56.150_web_refund-accessibility.md) | 환불 버튼과 환불 안내 창이 화면 낭독 프로그램에서 더 정확하게 읽히도록 개선했습니다. |
| 2026-10-12 | [r1.56.149](releases/2026-10-12_r1.56.149_web_payout-onboarding-and-guidance.md) | 정산 계정 등록 링크를 발급받아 중단된 등록을 이어서 진행할 수 있게 했습니다. |
| 2026-10-12 | [r1.56.148](releases/2026-10-12_r1.56.148_web_service-request-refund-status.md) | 서비스 주문이 환불되면 연결된 신청도 환불 상태로 정확히 표시되도록 개선했습니다. |
| 2026-10-10 | [r1.56.147](releases/2026-10-10_r1.56.147_web_faster-loading-and-security.md) | 앱 화면에 들어갈 때 데이터를 더 빠르게 불러오도록 개선하고, 로그인 보안을 강화했습니다. |
| 2026-10-09 | [r1.56.146](releases/2026-10-09_r1.56.146_web_apple-login-stability.md) | Apple 계정으로 로그인하는 과정이 정상적으로 완료되도록 개선했습니다. |
| 2026-10-09 | [r1.56.145](releases/2026-10-09_r1.56.145_web_refunded-status-and-relisting.md) | '내 신청' 목록에서 환불된 신청 건을 바로 확인할 수 있고, 판매 재개한 상품의 표시 오류가 고쳐졌습니다. |
| 2026-10-08 | [r1.56.144](releases/2026-10-08_r1.56.144_web_artist-avatar-privacy.md) | 아티스트 연결 화면의 대체 프로필 이미지를 외부 서비스 없이 표시하도록 개선했습니다. |
| 2026-10-08 | [r1.56.143](releases/2026-10-08_r1.56.143_web_maintenance-screen.md) | 서비스 업데이트나 일시적 장애 시 오류 화면 대신 점검 안내 화면이 표시됩니다. |
| 2026-10-08 | [r1.56.142](releases/2026-10-08_r1.56.142_web_public-share-address.md) | 공유 링크와 미리보기의 대표 주소를 app.misfy.ai로 통일했습니다. |
| 2026-10-08 | [r1.56.141](releases/2026-10-08_r1.56.141_web_service-booking-refund.md) | 예약형 서비스 주문을 관리자가 결제 취소(환불)할 수 있게 되었고, 예약 정보 표시도 보완했습니다. |
| 2026-10-07 | [r1.56.140](releases/2026-10-07_r1.56.140_web_settlement-test-order-exclusion.md) | 운영자가 확인을 마친 테스트 주문이 결제 정산 현황에서 제외됩니다. |
| 2026-10-07 | [r1.56.139](releases/2026-10-07_r1.56.139_web_logout-and-app-install-stability.md) | 로그아웃 시 로그인 정보가 더 확실하게 정리되고, 홈 화면에 설치한 앱의 정체성이 고정되었습니다. |
| 2026-10-06 | [r1.56.138](releases/2026-10-06_r1.56.138_web_account-withdrawal-record-protection.md) | 결제·정산·지급 기록이 있는 계정은 탈퇴할 때 기록을 지우지 않고 개인 식별 정보만 익명 처리하도록 개선했습니다. |
| 2026-10-05 | [r1.56.137](releases/2026-10-05_r1.56.137_web_home-speed-and-app-link-fix.md) | 홈 화면의 주요 숫자가 더 빠르게 표시되고, 앱 링크가 올바른 앱으로 연결되도록 바로잡았습니다. |
| 2026-10-05 | [r1.56.136](releases/2026-10-05_r1.56.136_web_live-concert-push-notifications.md) | 공연이 진행되는 저녁 시간에 관심 장르별 라이브 소식을 알림으로 받아보실 수 있습니다. |
| 2026-10-04 | [r1.56.135](releases/2026-10-04_r1.56.135_web_notification-settings-and-search-exposure.md) | 알림 수신 설정이 모든 메일에 정확히 적용되고, 공개 공연이 검색에 더 잘 노출됩니다. |
| 2026-10-04 | [r1.56.134](releases/2026-10-04_r1.56.134_web_screen-layout-and-loading-fixes.md) | 공유 명함 카드, 공연장 신청 지도, 공연장 관련 화면, 공유 이미지 표시를 개선했습니다. |
| 2026-10-04 | [r1.56.133](releases/2026-10-04_r1.56.133_web_listener-page-and-venue-hosted-events.md) | 리스너 공개 주소 페이지가 앱 디자인과 일관되게 정리되고, 공연장 프로필에 주최한 이벤트가 표시됩니다. |
| 2026-10-03 | [r1.56.132](releases/2026-10-03_r1.56.132_web_venue-and-service-display-fixes.md) | 공연장 화면의 진입 속도를 개선하고 이름과 소개 문구가 잘못 표시되던 문제를 바로잡았습니다. |
| 2026-10-03 | [r1.56.131](releases/2026-10-03_r1.56.131_web_ops-event-management-upgrade.md) | 운영자용 공연 관리 화면에서 공연을 더 쉽게 찾고 상세 정보를 확인하며 포스터를 수정할 수 있게 되었습니다. |
| 2026-10-02 | [r1.56.130](releases/2026-10-02_r1.56.130_web_screen-display-and-security.md) | 노치가 있는 기기의 상단바 표시와 홈 화면 상단 지표 표시를 바로잡고 보안을 강화했습니다. |
| 2026-10-02 | [r1.56.129](releases/2026-10-02_r1.56.129_web_project-recruitment-polish.md) | 프로젝트 모집 화면의 입력 창과 목록 표시, 모집 상태 관리를 안정적으로 개선했습니다. |
| 2026-09-27 | [r1.56.128](releases/2026-09-27_r1.56.128_web_map-filter-collapse.md) | 공연 지도의 필터 영역을 접을 수 있게 되어 지도를 더 넓게 볼 수 있습니다. |
| 2026-09-27 | [r1.56.127](releases/2026-09-27_r1.56.127_web_project-recruit-edit-improvements.md) | 프로젝트 모집 공고를 수정하고 저장할 때 내용이 제대로 반영되도록 개선했습니다. |
| 2026-09-16 | [r1.56.126](releases/2026-09-16_r1.56.126_web_ios-date-input-overflow-fix.md) | iOS 기기에서 날짜·시간 입력칸이 화면 밖으로 벗어나던 문제를 고쳤습니다. |
| 2026-09-16 | [r1.56.125](releases/2026-09-16_r1.56.125_web_artist-card-layout-polish.md) | 아티스트 카드 화면의 여백과 버튼 배치를 다듬었습니다. |
| 2026-09-16 | [r1.56.124](releases/2026-09-16_r1.56.124_web_epk-download.md) | 아티스트 드롭 페이지에서 소개 자료를 파일로 내려받을 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.123](releases/2026-09-15_r1.56.123_web_artist-page-improvements.md) | 아티스트 소개 화면의 디자인과 사용성을 개선했습니다. |
| 2026-09-15 | [r1.56.122](releases/2026-09-15_r1.56.122_web_artist-drop-track-duration.md) | 아티스트 드롭 카드에서 대표곡의 재생 시간과 대표 계정 여부를 확인할 수 있습니다. |
| 2026-09-15 | [r1.56.121](releases/2026-09-15_r1.56.121_web_stability-and-security-hardening.md) | 여러 화면의 안정성을 높이고 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.120](releases/2026-09-15_r1.56.120_web_payment-and-settlement-stability.md) | 결제와 정산 과정에서 발생하던 여러 문제를 해결했습니다. |
| 2026-09-15 | [r1.56.119](releases/2026-09-15_r1.56.119_web_show-listing-management-improvements.md) | 공연 등록과 관리 기능을 더 정교하게 다듬었습니다. |
| 2026-09-15 | [r1.56.118](releases/2026-09-15_r1.56.118_web_dj-practice-room-booking.md) | DJ 연습실을 30분 단위로 예약하고 바로 결제할 수 있는 기능을 새롭게 선보입니다. |
| 2026-09-15 | [r1.56.117](releases/2026-09-15_r1.56.117_web_artist-listener-profile-cards-revamp.md) | 아티스트와 리스너 프로필 카드를 새롭게 디자인하고 기능을 확장했습니다. |
| 2026-09-15 | [r1.56.116](releases/2026-09-15_r1.56.116_web_public-handle-profile-url.md) | 나만의 고유 주소로 프로필 페이지를 공유할 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.115](releases/2026-09-15_r1.56.115_web_saved-invites-space-rental.md) | 저장(북마크), 초대 수락/거절, 공간 대관 신청 기능을 새로 추가했습니다. |
| 2026-09-15 | [r1.56.114](releases/2026-09-15_r1.56.114_web_ticket-payment-and-settlement-improvements.md) | 티켓 결제 화면을 개편하고 해외 카드 결제를 지원했으며, 정산 절차의 여러 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.113](releases/2026-09-15_r1.56.113_web_login-reliability-fix.md) | 구글·페이스북 계정 로그인이 실패하던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.112](releases/2026-09-15_r1.56.112_web_search-results-accuracy-fix.md) | 검색 결과에서 공연 정보가 잘못 표시되던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.111](releases/2026-09-15_r1.56.111_web_profile-card-revamp.md) | 아티스트 프로필 화면에 갤러리, 링크, 공연 이력, 고유 주소 기능을 추가했습니다. |
| 2026-09-15 | [r1.56.110](releases/2026-09-15_r1.56.110_web_event-video-playback.md) | 아티스트와 공연장 페이지에서 공연 영상을 바로 재생할 수 있게 되었습니다. |
| 2026-09-15 | [r1.56.109](releases/2026-09-15_r1.56.109_web_map-search-list-improvements.md) | 지도와 공연 목록, 검색 결과 표시 방식을 개선했습니다. |
| 2026-09-15 | [r1.56.108](releases/2026-09-15_r1.56.108_web_lineup-invite-notifications.md) | 공연 라인업과 공동 주최 초대를 알림으로 받아볼 수 있는 기능이 추가되었습니다. |
| 2026-09-15 | [r1.56.107](releases/2026-09-15_r1.56.107_web_ticket-scanner-camera-fix.md) | 티켓 스캐너에서 카메라를 사용할 수 없던 문제를 해결했습니다. |
| 2026-09-15 | [r1.56.106](releases/2026-09-15_r1.56.106_web_settlement-amount-fixes.md) | 일부 판매자의 정산 금액이 잘못 표시되거나 조회되지 않던 문제를 수정했습니다. |
| 2026-09-15 | [r1.56.105](releases/2026-09-15_r1.56.105_web_global-payouts-and-settlement-status.md) | 해외 아티스트를 위한 정산 수단과 정산 신청 진행 상황 확인 기능이 추가되었습니다. |
| 2026-09-15 | [r1.56.104](releases/2026-09-15_r1.56.104_web_listener-profile-card.md) | 나만의 음악 취향과 공연 관람 기록을 담은 리스너 프로필 카드가 새로 생겼습니다. |
| 2026-09-15 | [r1.56.103](releases/2026-09-15_r1.56.103_web_profile-feed-improvements.md) | 프로필과 피드 등 여러 화면을 다듬었습니다. |
| 2026-09-15 | [r1.56.102](releases/2026-09-15_r1.56.102_web_ticket-sale-cancel-safety.md) | 티켓 판매와 취소·환불 과정의 안전장치를 강화했습니다. |
| 2026-09-15 | [r1.56.101](releases/2026-09-15_r1.56.101_web_event-chat-overhaul.md) | 공연 채팅을 더 쉽게 찾고 참여할 수 있도록 개편했습니다. |
| 2026-09-15 | [r1.56.100](releases/2026-09-15_r1.56.100_web_growth-diagnosis-radar-chart.md) | 내 성장 진단에 한눈에 보는 레이더 차트를 추가했습니다. |
| 2026-09-15 | [r1.56.99](releases/2026-09-15_r1.56.99_web_artist-ranking-redesign.md) | 아티스트 랭킹 화면의 정렬과 표시 방식을 다듬었습니다. |
| 2026-09-15 | [r1.56.98](releases/2026-09-15_r1.56.98_web_event-info-display-fixes.md) | 여러 화면에서 정보가 잘못 표시되거나 비어 보이던 오류를 정리했습니다. |
| 2026-09-15 | [r1.56.97](releases/2026-09-15_r1.56.97_web_notification-security-fixes.md) | 알림 전달 문제를 고치고 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.96](releases/2026-09-15_r1.56.96_web_ticket-payment-settlement-fixes.md) | 티켓 구매와 정산 관련 표시 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.95](releases/2026-09-15_r1.56.95_web_creator-venue-tools.md) | 아티스트와 공연장 운영자를 위한 기능을 추가·정비했습니다. |
| 2026-09-15 | [r1.56.94](releases/2026-09-15_r1.56.94_web_home-explore-redesign.md) | 홈 화면 상단과 탐색 화면을 새롭게 단장했습니다. |
| 2026-09-15 | [r1.56.93](releases/2026-09-15_r1.56.93_web_artist-ranking-score-redesign.md) | 아티스트 랭킹과 MiSFY Score 화면을 더 보기 쉽게 다듬었습니다. |
| 2026-09-15 | [r1.56.92](releases/2026-09-15_r1.56.92_web_promoter-label-tier.md) | 공연 기획사와 음반 레이블을 위한 새로운 계정 등급을 도입했습니다. |
| 2026-09-15 | [r1.56.91](releases/2026-09-15_r1.56.91_web_settlement-notification-accuracy.md) | 주최자·판매자를 위한 정산 정보와 알림 설정 반영을 정확하게 개선했습니다. |
| 2026-09-15 | [r1.56.90](releases/2026-09-15_r1.56.90_web_event-info-display-fixes.md) | 공연 목록과 상세 정보 표시의 여러 오류를 수정했습니다. |
| 2026-09-15 | [r1.56.89](releases/2026-09-15_r1.56.89_web_ranking-directory-improvements.md) | 아티스트·공연장 랭킹 디렉터리의 정렬과 필터 기능을 새롭게 개선했습니다. |
| 2026-09-15 | [r1.56.88](releases/2026-09-15_r1.56.88_web_ticket-purchase-reliability.md) | 티켓 구매 과정의 안정성과 공정성을 강화했습니다. |
| 2026-09-15 | [r1.56.87](releases/2026-09-15_r1.56.87_web_security-hardening.md) | 서비스를 더 안전하게 이용할 수 있도록 보안을 강화했습니다. |
| 2026-09-15 | [r1.56.86](releases/2026-09-15_r1.56.86_web_feed-home-improvements.md) | 게시글과 홈 화면 표시 관련 여러 문제를 개선했습니다. |
| 2026-09-07 | [r1.56.85](releases/2026-09-07_r1.56.85_web_ui-copy-and-theme-polish.md) | 여러 화면의 문구, 아이콘, 배지 위치와 다크 테마 표시를 일관되게 다듬었습니다. |
| 2026-09-07 | [r1.56.84](releases/2026-09-07_r1.56.84_web_screen-state-accuracy-fixes.md) | 실제 상태와 다르게 보이던 화면과 돌아갈 방법이 없던 화면들을 바로잡았습니다. |
| 2026-09-07 | [r1.56.83](releases/2026-09-07_r1.56.83_web_home-today-banner-redesign.md) | 홈 화면 Today 배너와 채널 선택 디자인을 새로 정리하고 로딩 중 빈 화면을 없앴습니다. |
| 2026-09-07 | [r1.56.82](releases/2026-09-07_r1.56.82_web_personalized-feed-recommendations.md) | 피드가 선호 장르로 시작하고 '당신을 위한 추천' 영역에서 취향에 맞는 글을 보여드립니다. |
| 2026-09-07 | [r1.56.81](releases/2026-09-07_r1.56.81_web_service-store-payment.md) | 서비스 스토어에서 수락된 신청을 앱 안에서 바로 결제하고 결제 상태를 확인할 수 있습니다. |
| 2026-09-07 | [r1.56.80](releases/2026-09-07_r1.56.80_web_artist-ranking-misfy-score.md) | 가입 아티스트 랭킹을 MiSFY Score 하나로 통일하고, 점수 기준 안내와 성장 진단을 새로 제공합니다. |
| 2026-08-31 | [r1.56.79](releases/2026-08-31_r1.56.79_web_venue-registration-and-management.md) | 공연장 사진 등록에 구도 조정을 추가하고, 신청·관리 과정에서 발생하던 입력 문제를 수정했습니다. |
| 2026-08-31 | [r1.56.78](releases/2026-08-31_r1.56.78_web_artist-profile-improvements.md) | 아티스트 탐색에 정렬·필터를 더하고, 프로필과 활동 지표가 실제 데이터를 보여주도록 개선했습니다. |
| 2026-08-31 | [r1.56.77](releases/2026-08-31_r1.56.77_web_home-service-store.md) | 홈 화면에서 바로 서비스 스토어를 둘러볼 수 있도록 하고, 서비스 화면의 표시 문제를 함께 수정했습니다. |
| 2026-08-31 | [r1.56.76](releases/2026-08-31_r1.56.76_web_ticket-and-settlement-clarity.md) | 티켓과 정산 화면의 날짜·수수료·지급 안내를 실제 기준에 맞게 정정했습니다. |
| 2026-08-31 | [r1.56.75](releases/2026-08-31_r1.56.75_web_notifications-and-community-access.md) | 알림과 커뮤니티 글을 지난 항목까지 모두 확인할 수 있게 하고, 참여 과정에서 발생하던 문제들을 수정했습니다. |
| 2026-08-31 | [r1.56.74](releases/2026-08-31_r1.56.74_web_event-discovery-and-map-fixes.md) | 지도와 목록에서 원하는 기간의 공연을 빠짐없이 찾을 수 있도록 개선하고, 공연 정보 표시 오류를 바로잡았습니다. |
| 2026-08-24 | [r1.56.73](releases/2026-08-24_r1.56.73_web_stability-security-a11y.md) | 동시에 이용이 몰리는 상황에서 생기던 오류와 중복 알림을 바로잡고, 보안과 접근성을 강화했습니다. |
| 2026-08-24 | [r1.56.72](releases/2026-08-24_r1.56.72_web_counts-profile-accuracy.md) | 아티스트 구독자 수와 내 구독 목록, 선호 장르, 랭킹이 실제와 다르게 표시되던 문제를 수정했습니다. |
| 2026-08-24 | [r1.56.71](releases/2026-08-24_r1.56.71_web_ui-display-fixes.md) | 여러 화면에서 내용이 가려지거나 어긋나 보이던 표시 오류를 모아 수정했습니다. |
| 2026-08-24 | [r1.56.70](releases/2026-08-24_r1.56.70_web_map-venue-accuracy.md) | 공연장 지도 링크와 지도 화면, 공연장 상세 페이지의 표시 오류를 수정했습니다. |
| 2026-08-24 | [r1.56.69](releases/2026-08-24_r1.56.69_web_action-failure-feedback.md) | 여러 기능에서 처리가 실패해도 아무 안내가 없던 문제를 수정해, 실패 시 바로 알 수 있도록 했습니다. |
| 2026-08-24 | [r1.56.68](releases/2026-08-24_r1.56.68_web_discussions-actions-fix.md) | 토론에서 글 작성과 추천, 좋아요가 실제로 반영되지 않던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.67](releases/2026-08-17_r1.56.67_web_security-stability-hardening.md) | 서비스 전반의 보안을 강화하고, 일부 기능이 멈춘 채 진행되지 않던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.66](releases/2026-08-17_r1.56.66_web_ui-usability-improvements.md) | 글 작성 추천 속도를 높이고, 좋아요 목록·공유 링크·검색 화면 등의 표시 오류를 수정했습니다. |
| 2026-08-17 | [r1.56.65](releases/2026-08-17_r1.56.65_web_collaboration-recruitment-fixes.md) | 프로젝트 협업 모집에서 모집 상태 표시와 지원자 수락·거절 과정의 오류를 수정했습니다. |
| 2026-08-17 | [r1.56.64](releases/2026-08-17_r1.56.64_web_chat-send-failure-feedback.md) | 채팅 메시지 전송에 실패했을 때 아무 안내 없이 입력한 내용이 사라지던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.63](releases/2026-08-17_r1.56.63_web_notification-fixes.md) | 알림을 눌렀을 때 이동이 되지 않던 문제와 푸시 알림 설정이 앱 안 알림함까지 끄던 문제를 수정했습니다. |
| 2026-08-17 | [r1.56.62](releases/2026-08-17_r1.56.62_web_upcoming-shows-date-accuracy.md) | 어느 지역·시간대에서 접속해도 공연 날짜와 '다가오는 공연' 목록이 정확하게 표시되도록 개선했습니다. |
| 2026-08-14 | [r1.56.61](releases/2026-08-14_r1.56.61_web_guidance-and-security-improvements.md) | 잘못된 안내 문구와 표시 오류를 바로잡고 보안을 강화했습니다. |
| 2026-08-14 | [r1.56.60](releases/2026-08-14_r1.56.60_web_likes-bookmarks-fixes.md) | 좋아요와 즐겨찾기의 표시·동작 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.59](releases/2026-08-14_r1.56.59_web_project-collaboration-fixes.md) | 프로젝트 관리와 협업 화면의 동작 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.58](releases/2026-08-14_r1.56.58_web_date-time-display-accuracy.md) | 앱 곳곳의 날짜와 시간 표시를 한국 시간 기준으로 정확하게 바로잡았습니다. |
| 2026-08-14 | [r1.56.57](releases/2026-08-14_r1.56.57_web_venue-map-photo-display.md) | 콘서트맵에서 공연장 사진이 올바르게 표시되도록 개선했습니다. |
| 2026-08-14 | [r1.56.56](releases/2026-08-14_r1.56.56_web_service-store-application-revamp.md) | 서비스 스토어의 신청 과정을 개편하고 표시 오류를 정리했습니다. |
| 2026-08-14 | [r1.56.55](releases/2026-08-14_r1.56.55_web_language-and-screen-fixes.md) | 앱 언어 표시와 아티스트 전용 화면 등 여러 화면의 오류를 수정했습니다. |
| 2026-08-14 | [r1.56.54](releases/2026-08-14_r1.56.54_web_security-and-privacy.md) | 개인정보 보호와 계정 안전을 위한 보안을 강화했습니다. |
| 2026-08-14 | [r1.56.53](releases/2026-08-14_r1.56.53_web_service-store-and-my-projects.md) | 서비스 스토어의 신청 과정이 정상 동작하도록 완성되고, 내 프로젝트·공지 관련 편의 기능이 더해졌습니다. |
| 2026-08-14 | [r1.56.52](releases/2026-08-14_r1.56.52_web_ranking-and-apply-improvements.md) | 아티스트·공연장 등록 신청 과정의 안내가 자세해지고 랭킹 화면 이용이 편해졌습니다. |
| 2026-08-14 | [r1.56.51](releases/2026-08-14_r1.56.51_web_event-create-and-discovery.md) | 공연 등록 시 날짜와 시간을 화면에서 바로 선택할 수 있고, 지도와 공연 목록이 더 정확하게 표시됩니다. |
| 2026-08-14 | [r1.56.50](releases/2026-08-14_r1.56.50_web_group-chat-upgrade.md) | 활동 단체 채팅방에 멤버 확인·초대·공유·사진 전송 기능이 더해지고 채팅 사용성이 개선되었습니다. |
| 2026-08-11 | [r1.56.49](releases/2026-08-11_r1.56.49_web_venue-apply-sns-check.md) | 공연장 신청 시 입력한 SNS 계정이 실제로 존재하는지 확인합니다. |
| 2026-08-11 | [r1.56.48](releases/2026-08-11_r1.56.48_web_display-glitch-fixes.md) | 지도 화면과 운영자 회원 화면의 표시 오류를 수정했습니다. |
| 2026-08-11 | [r1.56.47](releases/2026-08-11_r1.56.47_web_chat-channel-name-language.md) | 1:1 대화와 랭킹 채널의 이름이 앱 언어 설정에 맞게 표시됩니다. |
| 2026-08-11 | [r1.56.46](releases/2026-08-11_r1.56.46_web_subscribed-venue-photos.md) | 프로필의 구독 공연장 카드에 공연장 대표 사진이 함께 표시됩니다. |
| 2026-08-11 | [r1.56.45](releases/2026-08-11_r1.56.45_web_display-and-link-stability.md) | 공유 링크로 게시글이 열리지 않던 문제와 여러 화면 표시 오류를 수정했습니다. |
| 2026-08-11 | [r1.56.44](releases/2026-08-11_r1.56.44_web_notification-tab-and-translations.md) | 알림함에 운영 탭을 추가하고 알림 개수 표시와 번역 누락 문제를 수정했습니다. |
| 2026-08-11 | [r1.56.43](releases/2026-08-11_r1.56.43_web_chat-welcome-and-notices.md) | 채팅방 입장 안내와 신규 회원 환영 메시지를 추가하고 운영진 공지 범위를 넓혔습니다. |
| 2026-08-11 | [r1.56.42](releases/2026-08-11_r1.56.42_web_artist-tier-directory-profile.md) | 아티스트를 티어별로 둘러볼 수 있는 목록과 프로필 포스트 관리 기능을 추가했습니다. |
| 2026-08-11 | [r1.56.41](releases/2026-08-11_r1.56.41_web_seller-settlement-accuracy.md) | 판매자 정산 화면의 수수료 표시와 계산 기준을 바로잡고 정산 절차를 정비했습니다. |
| 2026-08-11 | [r1.56.40](releases/2026-08-11_r1.56.40_web_payment-refund-improvements.md) | 티켓 결제 완료 화면 오류를 수정하고 환불 안내와 영수증 처리를 정비했습니다. |
| 2026-08-10 | [r1.56.39](releases/2026-08-10_r1.56.39_web_overseas-payout-support.md) | 해외 42개국에서 정산 계정을 등록하고 수익을 받을 수 있게 되었습니다. |
| 2026-08-10 | [r1.56.38](releases/2026-08-10_r1.56.38_web_app-stability-and-security.md) | 앱 실행과 저장 과정에서 발생하던 오류를 해결하고 보안을 강화했습니다. |
| 2026-08-10 | [r1.56.37](releases/2026-08-10_r1.56.37_web_chat-notification-display.md) | 채팅과 알림, 공유 문구가 제대로 보이도록 여러 표시 문제를 수정했습니다. |
| 2026-08-10 | [r1.56.36](releases/2026-08-10_r1.56.36_web_map-search-date-accuracy.md) | 지도와 검색에서 공연 수와 '오늘' 기준이 정확하게 표시되도록 수정했습니다. |
| 2026-08-10 | [r1.56.35](releases/2026-08-10_r1.56.35_web_live-video-playback.md) | 공연 상세 화면에서 영상을 바로 재생할 수 있게 되었습니다. |
| 2026-08-10 | [r1.56.34](releases/2026-08-10_r1.56.34_web_artist-profile-ranking-improvements.md) | 아티스트 프로필과 랭킹이 실제 활동 내용을 정확하게 보여주도록 개선했습니다. |
| 2026-08-10 | [r1.56.33](releases/2026-08-10_r1.56.33_web_promo-code-management.md) | 프로모션 코드를 직접 삭제하거나 사용 중지할 수 있도록 하고 보안을 강화했습니다. |
| 2026-08-10 | [r1.56.32](releases/2026-08-10_r1.56.32_web_map-display-fixes.md) | 지도에서 공연장 표시가 실제 공연 상황과 다르게 보이던 문제를 해결했습니다. |
| 2026-08-10 | [r1.56.31](releases/2026-08-10_r1.56.31_web_venue-management-fixes.md) | 공연장 공지와 공연 정보 저장이 정상적으로 처리되도록 수정했습니다. |
| 2026-08-10 | [r1.56.30](releases/2026-08-10_r1.56.30_web_artist-profile-improvements.md) | 아티스트 프로필과 공개 카드에 실제 활동 정보가 정확히 표시되도록 개선했습니다. |
| 2026-08-10 | [r1.56.29](releases/2026-08-10_r1.56.29_web_artist-rank-application.md) | '나의 등급' 화면을 신청 상태에 맞춰 개편하고 신청 자료 첨부 과정을 개선했습니다. |
| 2026-08-10 | [r1.56.28](releases/2026-08-10_r1.56.28_web_notification-link-fix.md) | 알림과 안내 메일에서 눌렀을 때 화면이 열리지 않던 문제를 해결했습니다. |
| 2026-08-03 | [r1.56.27](releases/2026-08-03_r1.56.27_web_legal-and-settlement-notices.md) | 법적 고지와 취소·환불 정책 안내를 정비하고 사업자 정보 표기를 정리했습니다. |
| 2026-08-03 | [r1.56.26](releases/2026-08-03_r1.56.26_web_admin-active-user-stats.md) | 관리자 통계 화면에 주간·월간 활성 사용자 수를 새로 제공합니다. |
| 2026-08-03 | [r1.56.25](releases/2026-08-03_r1.56.25_web_admin-tools-stability.md) | 등급 신청 관리와 프로모션 코드 발행 화면의 오류를 바로잡았습니다. |
| 2026-08-03 | [r1.56.24](releases/2026-08-03_r1.56.24_web_notification-and-email-cleanup.md) | 저녁 요약 알림의 내용 누락과 중복 알림 문제를 해결하고 메일 발신 이름을 통일했습니다. |
| 2026-08-03 | [r1.56.23](releases/2026-08-03_r1.56.23_web_show-list-display-fixes.md) | 첫 화면과 공연 목록에서 공연이 빠지거나 잘못 보이던 문제를 바로잡았습니다. |
| 2026-08-03 | [r1.56.22](releases/2026-08-03_r1.56.22_web_rank-application-revamp.md) | 아티스트·공연장 등급을 유료 상품 없이 무료 신청과 승인으로 받도록 절차를 정비했습니다. |
| 2026-07-25 | [r1.56.18](releases/2026-07-25_r1.56.18_web_mail-sender-identity.md) | MiSFY에서 보내는 모든 메일의 발신 주소를 공식 주소로 통일했습니다. |
| 2026-07-24 | [r1.56.21](releases/2026-07-24_r1.56.21_web_security-hardening.md) | 결제와 티켓, 로그인 관련 요청이 항상 올바르게 처리되도록 앱의 보안을 강화했습니다. |
| 2026-07-24 | [r1.56.20](releases/2026-07-24_r1.56.20_web_seo-crawler-info.md) | 검색엔진이 MiSFY의 화면을 제대로 찾아갈 수 있도록 안내 정보 제공 방식을 바로잡았습니다. |
| 2026-07-24 | [r1.56.19](releases/2026-07-24_r1.56.19_web_collab-service-order-fix.md) | 협업 제안 화면과 서비스 주문 과정에서 발생하던 오류를 수정했습니다. |
| 2026-07-24 | [r1.56.17](releases/2026-07-24_r1.56.17_web_ticket-email-event-name.md) | 티켓 결제 완료 이메일과 알림에 다른 공연 이름이 표시되던 문제를 수정했습니다. |
| 2026-07-24 | [r1.56.16](releases/2026-07-24_r1.56.16_web_refund-request-restore.md) | 티켓 환불 예상 금액 조회와 환불 신청이 정상적으로 진행되지 않던 문제를 수정했습니다. |
| 2026-07-24 | [r1.56.15](releases/2026-07-24_r1.56.15_web_chat-message-edit-followup.md) | 채팅 메시지 수정 기능에서 발생하던 불편을 개선했습니다. |
| 2026-07-24 | [r1.56.14](releases/2026-07-24_r1.56.14_web_ticket-order-failure-fix.md) | 티켓 구매 시 주문이 생성되지 않아 결제를 진행할 수 없던 문제를 수정했습니다. |
| 2026-07-23 | [r1.56.13](releases/2026-07-23_r1.56.13_web_artist-bio-sync-fix.md) | 프로필 설정에서 아티스트 소개를 수정해도 공개 명함(DROP)과 프로필에 옛 소개가 남아 있던 문제를 긴급 수정했습니다. |
| 2026-07-23 | [r1.56.12](releases/2026-07-23_r1.56.12_web_chat-message-edit.md) | 채팅에서 내가 보낸 메시지를 밀어서 수정할 수 있는 기능을 추가했습니다. |
| 2026-07-23 | [r1.56.11](releases/2026-07-23_r1.56.11_web_home-social-links.md) | 홈 화면의 소셜 바로가기가 MiSFY 공식 유튜브·인스타그램 계정으로 올바르게 연결되도록 수정했습니다. |
| 2026-07-23 | [r1.56.10](releases/2026-07-23_r1.56.10_web_staff-channel-monitoring.md) | 전체 채팅과 아티스트·공연장 채널에 새 메시지가 올라오면 스태프에게 알림이 전달되어 운영 대응이 더 빨라졌습니다. |
| 2026-07-23 | [r1.56.9](releases/2026-07-23_r1.56.9_web_artist-ranking-tiebreak.md) | 아티스트 랭킹에서 점수가 같은 경우, 실제 프로필 사진과 장르 정보를 갖춘 아티스트가 먼저 표시되도록 정렬을 개선했습니다. |
| 2026-07-23 | [r1.56.8](releases/2026-07-23_r1.56.8_web_announce-self-receive.md) | 공지를 보낸 스태프 본인도 알림을 받아 발송이 잘 되었는지 바로 확인할 수 있도록 개선했습니다. |
| 2026-07-22 | [r1.56.7](releases/2026-07-22_r1.56.7_web_app-update-detection.md) | 업데이트 배포 후에도 일부 기기에서 이전 화면이 계속 실행되던 문제를 수정하고, 새 버전 안내가 정상적으로 표시되도록 복구했습니다. |
| 2026-07-22 | [r1.56.6](releases/2026-07-22_r1.56.6_web_chat-composer-improvements.md) | 채팅에서 줄바꿈 입력, 길게 눌러 반응하기, 이모지 선택창 표시가 더 자연스럽게 동작하도록 개선했습니다. |
| 2026-07-22 | [r1.56.5](releases/2026-07-22_r1.56.5_web_staff-announce-broadcast.md) | 스태프가 채팅에서 '공지로 보내기'를 켜고 메시지를 보내면 아티스트·공연장·스태프 전원에게 알림이 발송됩니다. |
| 2026-07-22 | [r1.56.4](releases/2026-07-22_r1.56.4_web_chat-link-thumbnails.md) | 채팅에서 유튜브·사운드클라우드·틱톡 링크를 보내면 주소 대신 큰 썸네일 카드로 표시됩니다. |
| 2026-07-21 | [r1.56.3](releases/2026-07-21_r1.56.3_web_search-event-title-fix.md) | 검색 결과에서 공연 포스트 제목이 표시되지 않던 문제와 국가 필터가 올바르게 동작하지 않던 문제를 수정했습니다. |
| 2026-07-20 | [r1.56.2](releases/2026-07-20_r1.56.2_web_hardening-privacy.md) | 티켓 조회 시 개인정보 보호를 강화하고, 채팅 메시지 삭제가 모든 화면에 실시간으로 반영되도록 개선했습니다. |
| 2026-07-20 | [r1.56.1](releases/2026-07-20_r1.56.1_web_chat-translate-reactions.md) | 모든 채팅 화면에서 메시지를 번역해 보고, 이모지로 반응할 수 있는 기능을 추가했습니다. |
| 2026-07-20 | [r1.56.0](releases/2026-07-20_r1.56.0_web_together-v3-map-hub.md) | 함께 즐기기가 공연 지도와 하나로 통합되어, 지도에서 바로 모임을 찾고 공연 카드에서 곧장 모임을 만들거나 참여할 수 있게 되었습니다. |
| 2026-07-19 | [r1.55.42](releases/2026-07-19_r1.55.42_web_image-thumbnails.md) | 업로드된 이미지에 경량 썸네일을 자동 생성하고 목록·지도·홈 화면에 적용하여 앱 전반의 이미지 로딩 속도를 크게 개선했습니다. |
| 2026-07-17 | [r1.55.41](releases/2026-07-17_r1.55.41_web_chat-participants-avatars.md) | 전체 채팅 방 상단에서 지금 접속 중인 참여자들의 프로필 사진과 인원수를 한눈에 확인할 수 있게 되었습니다. |
| 2026-07-16 | [r1.55.40](releases/2026-07-16_r1.55.40_web_delete-reliability.md) | 구독자나 판매 이력이 있는 공연·공연장, 피드 글을 삭제할 때 오류로 실패하던 문제를 수정하고, 삭제할 수 없는 경우 이유를 명확히 안내하도록 개선했습니다. |
| 2026-07-16 | [r1.55.39](releases/2026-07-16_r1.55.39_web_ux-error-polish.md) | 공연장 이벤트 게스트리스트 오표시와 리뷰 제출 결과 안내를 바로잡고, 오류 상황에서의 안내를 전반적으로 개선했습니다. |
| 2026-07-15 | [r1.55.38](releases/2026-07-15_r1.55.38_web_paypal-copy-cleanup.md) | 결제·정산 화면에 남아 있던 사용하지 않는 결제 수단(PayPal) 표기를 정리하여 현재 지원하는 결제 수단 기준으로 안내를 통일했습니다. |
| 2026-07-15 | [r1.55.37](releases/2026-07-15_r1.55.37_web_ai-venue-map-markers.md) | 공연 지도에서 AI 수집 공연장도 마커로 표시되고, 상세 화면에서 배지로 구분할 수 있게 되었습니다. |
| 2026-07-15 | [r1.55.36](releases/2026-07-15_r1.55.36_web_together-polish.md) | 함께 즐기기 모임 목록에서 각 모임이 어떤 공연과 연결되어 있는지 한눈에 확인할 수 있도록 개선했습니다. |
| 2026-07-14 | [r1.55.35](releases/2026-07-14_r1.55.35_web_initial-bundle-chat-realtime.md) | 첫 접속 시 앱이 더 빠르게 열리고, 채팅이 새로고침 없이 실시간으로 반영되도록 개선했습니다. |
| 2026-07-14 | [r1.55.34](releases/2026-07-14_r1.55.34_web_map-home-payload-slim.md) | 공연 지도와 홈 화면이 불러오는 데이터 양을 대폭 줄여 화면이 훨씬 빠르게 열리도록 개선했습니다. |
| 2026-07-13 | [r1.55.33](releases/2026-07-13_r1.55.33_web_loading-speed-phase1.md) | 앱 첫 화면이 뜨는 속도를 크게 개선하고, 공연장 목록과 채팅의 데이터 처리를 가볍게 다듬었습니다. |
| 2026-07-13 | [r1.55.32](releases/2026-07-13_r1.55.32_web_intl-settlement-notice.md) | 해외(한국 외) 정산 등록을 일시적으로 중단하고, 2026년 9월 중 지원 예정임을 미리 안내하도록 했습니다. |
| 2026-07-13 | [r1.55.31](releases/2026-07-13_r1.55.31_web_feed-link-embeds.md) | 피드와 Today 게시글 본문에 적힌 링크가 자동으로 썸네일·영상 미리보기 카드로 표시됩니다. |
| 2026-07-13 | [r1.55.30](releases/2026-07-13_r1.55.30_web_notification-prompt-tap-fix.md) | 알림 허용 안내 창의 버튼이 눌리지 않던 문제를 수정했습니다. |
| 2026-07-12 | [r1.55.29](releases/2026-07-12_r1.55.29_web_admin-theme-color-editor.md) | 운영 관리자가 앱의 테마 색상을 직접 편집할 수 있는 관리 도구를 추가했습니다(현재 기본 색상은 그대로이며, 관리자가 값을 저장하기 전까지 사용자 화면은 변하지 않습니다). |
| 2026-07-11 | [r1.55.28](releases/2026-07-11_r1.55.28_web_legal-paypal-to-stripe.md) | 이용약관·개인정보 처리방침에서 더 이상 사용하지 않는 PayPal 관련 문구를 정리하고, 결제·정산 안내를 현재 수단(토스·Stripe)에 맞게 갱신했습니다. |
| 2026-07-11 | [r1.55.27](releases/2026-07-11_r1.55.27_web_paypal-retirement.md) | 결제 수단을 국내 토스·해외 Stripe로 일원화하고, 더 이상 사용하지 않는 PayPal 결제를 앱에서 전면 정리했습니다. |
| 2026-07-11 | [r1.55.26](releases/2026-07-11_r1.55.26_web_venue-edit-fields.md) | 공연장 정보 수정 화면에서 전화번호·웹사이트·수용 인원·운영 시간을 저장해도 반영되지 않던 문제를 수정했습니다. |
| 2026-07-11 | [r1.55.25](releases/2026-07-11_r1.55.25_web_payment-region-routing.md) | 티켓 결제 화면에서 결제사 선택 버튼을 없애고, 지역에 따라 결제 방식을 자동으로 정하도록 바꿨습니다. |
| 2026-07-11 | [r1.55.24](releases/2026-07-11_r1.55.24_web_admin-refund-approvals.md) | 운영 관리자가 앱에서 직접 티켓 환불을 승인·거절할 수 있는 화면을 추가했습니다. |
| 2026-07-10 | [r1.55.23](releases/2026-07-10_r1.55.23_web_partial-refund-fix.md) | 해외 티켓 부분 환불이 결제사에서는 처리됐으나 앱 기록이 갱신되지 않던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.22](releases/2026-07-10_r1.55.22_web_refund-request-feedback.md) | 티켓 환불 신청이 접수돼도 화면에 아무 안내가 없어 여러 번 눌리던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.21](releases/2026-07-10_r1.55.21_web_venue-event-edit.md) | 공연장 관리에서 등록한 공연의 수정 버튼이 동작하지 않던 문제를 수정했습니다. |
| 2026-07-10 | [r1.55.20](releases/2026-07-10_r1.55.20_web_intl-payment-stabilization.md) | 해외 티켓 결제에서 주문이 거절되거나 카드 입력 화면이 나타나지 않던 문제를 수정하고, 첫 해외 실결제(태국 바트)를 검증했습니다. |
| 2026-07-10 | [r1.55.19](releases/2026-07-10_r1.55.19_web_intl-stripe-ticket-payment.md) | 해외 공연 티켓을 현지 통화로 Stripe 카드 결제할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.18](releases/2026-07-09_r1.55.18_web_admin-stripe-settlement.md) | 운영 스태프가 해외 정산 대상을 미리 확인하고 일괄 정산을 실행할 수 있는 관리자 콘솔을 추가했습니다. |
| 2026-07-09 | [r1.55.17](releases/2026-07-09_r1.55.17_web_deploy-stability.md) | 서비스 업데이트 직후 일부 브라우저에서 빈 화면이 나타날 수 있던 문제를 방지하도록 배포 방식을 개선했습니다. |
| 2026-07-09 | [r1.55.16](releases/2026-07-09_r1.55.16_web_global-payouts-groundwork.md) | 해외 아티스트·공연장 정산을 더 많은 국가로 확장하기 위한 기반을 준비했습니다(순차 활성화 예정). |
| 2026-07-09 | [r1.55.15](releases/2026-07-09_r1.55.15_web_paypal-surface-cleanup.md) | 결제 수단을 국내(Toss)/해외(Stripe)로 일원화하는 과정에서, 화면에 남아 있던 PayPal 관련 표시를 정리했습니다. |
| 2026-07-09 | [r1.55.14](releases/2026-07-09_r1.55.14_web_admin-venue-images.md) | 운영 스태프가 관리자 화면에서 공연장의 로고와 커버 이미지를 직접 등록·수정할 수 있습니다. |
| 2026-07-09 | [r1.55.13](releases/2026-07-09_r1.55.13_web_hangout-entry-on-map.md) | 함께 즐기기를 별도 화면 이동 없이 공연 지도 위에서 바로 시작할 수 있습니다. |
| 2026-07-09 | [r1.55.12](releases/2026-07-09_r1.55.12_web_payment-amount-simplify.md) | 결제 화면 상단의 중복 금액 카드를 없애고 금액을 결제 버튼에서 바로 확인하도록 정리해, 필수 동의가 한 화면에 보이게 했습니다. |
| 2026-07-09 | [r1.55.11](releases/2026-07-09_r1.55.11_web_collab-delete-hero-fallback.md) | 협업·모집 글 상세에서 작성자와 운영 스태프가 글을 삭제할 수 있고, 포스터가 없을 때 장르색 배경이 표시됩니다. |
| 2026-07-09 | [r1.55.10](releases/2026-07-09_r1.55.10_web_payment-selector-cleanup.md) | 티켓 결제 화면을 정리하고, 국내(Toss) 결제 시 필수 약관 동의 절차를 추가했습니다. 해외 결제 옵션은 준비 중입니다. |
| 2026-07-09 | [r1.55.9](releases/2026-07-09_r1.55.9_web_ticket-intl-phone.md) | 티켓 구매 정보 입력 화면에서 국가 번호를 선택해 해외 전화번호도 입력할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.8](releases/2026-07-09_r1.55.8_web_collab-post-edit.md) | 작성자와 운영 스태프가 등록한 협업·모집 글을 나중에 수정할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.7](releases/2026-07-09_r1.55.7_web_venue-profile-image-edit.md) | 공연장 관리자가 공연장 프로필 사진을 직접 올리고 수정할 수 있게 했습니다. |
| 2026-07-09 | [r1.55.6](releases/2026-07-09_r1.55.6_web_feed-story-rail-align.md) | 피드 상단 스토리 줄에서 새 게시물이 있는 항목과 없는 항목의 크기·정렬이 어긋나던 부분을 맞췄습니다. |
| 2026-07-09 | [r1.55.5](releases/2026-07-09_r1.55.5_web_map-layer-source-split.md) | 공연 지도의 상단 탭에서 '공연장'은 실제 등록된 공연장만, 'AI'는 AI로 수집한 공연장을 보여주도록 데이터 구분을 명확히 했습니다. |
| 2026-07-09 | [r1.55.4](releases/2026-07-09_r1.55.4_web_artist-youtube-preview.md) | 아티스트 프로필 음악 탭에 YouTube 채널 링크만 넣어도 최신 영상이 자동으로 재생 미리보기로 뜨도록 인식 범위를 넓혔습니다. |
| 2026-07-08 | [r1.55.3](releases/2026-07-08_r1.55.3_web_feed-ai-author-profile.md) | 피드에서 AI가 작성한 글의 작성자 프로필을 열 때 프로필을 불러오지 못하던 문제를 해결하고, 해당 프로필에서 AI 글이 함께 보이도록 했습니다. |
| 2026-07-08 | [r1.55.2](releases/2026-07-08_r1.55.2_web_feed-following-stories.md) | 피드 상단에 팔로우한 프로필과 추천 아티스트를 가로로 보여주는 스토리 레일을 추가하고, 새 글이 올라온 프로필은 링으로 눈에 띄게 표시합니다. |
| 2026-07-08 | [r1.55.1](releases/2026-07-08_r1.55.1_web_chat-link-preview.md) | 채팅 메시지 속 링크를 자동으로 눌러서 열 수 있게 하고, 링크의 제목·설명·이미지를 담은 미리보기 카드를 함께 보여줍니다. |
| 2026-07-08 | [r1.55.0](releases/2026-07-08_r1.55.0_web_chat-photo-attach.md) | 전체 채팅(채널)에서도 사진을 첨부해 보낼 수 있도록 했습니다. 그동안 개인 메시지에서만 가능하던 사진 전송을 커뮤니티 채팅으로 넓혔습니다. |
| 2026-06-25 | [r1.54.12](releases/2026-06-25_r1.54.12_web_venue-photo-ai-fallback.md) | 공연장 사진이 없을 때 빈 화면 대신 AI 포스터나 아바타 이미지로 자연스럽게 대체 표시되도록 해, 어떤 공연장이든 보기 좋은 화면을 보여줍니다. |
| 2026-06-25 | [r1.54.11](releases/2026-06-25_r1.54.11_web_pull-to-refresh.md) | 메인 탭에서 화면을 아래로 당겨서 새로고침하는 기능을 지원해, 최신 콘텐츠를 더 쉽게 불러올 수 있도록 했습니다. |
| 2026-06-25 | [r1.54.10](releases/2026-06-25_r1.54.10_web_guest-list-checkin-tabs.md) | 게스트리스트 관리 화면을 입장 전과 입장 완료로 구분한 탭으로 개편해, 행사 현장에서 입장 현황을 더 빠르게 파악할 수 있도록 했습니다. |
| 2026-06-25 | [r1.54.9](releases/2026-06-25_r1.54.9_web_map-source-toggle.md) | 공연 지도에서 아티스트 소스와 AI 수집 소스를 토글로 구분해 볼 수 있게 했습니다. |
| 2026-06-25 | [r1.54.8](releases/2026-06-25_r1.54.8_web_map-artist-profiles.md) | 공연 지도와 목록에 표시되는 AI 수집 아티스트를 실제 아티스트 프로필 기반으로 개편했습니다. 핀이나 행을 누르면 해당 아티스트의 상세 정보와 공연 목록을 함께 볼 수 있습니다. |
| 2026-06-24 | [r1.54.13](releases/2026-06-24_r1.54.13_web_android-app-links-verification.md) | 외부에서 공유한 공연 링크를 Android 앱에서 열면 브라우저를 거치지 않고 앱이 바로 열리도록 앱 링크 검증을 추가했습니다. |
| 2026-06-22 | [r1.54.3](releases/2026-06-22_r1.54.3_web_map-blank-cache-recovery.md) | 일부 기기에서 공연 지도가 빈 화면으로 표시되던 문제를 지도 데이터 캐시 자동 복구로 해소했습니다. |
| 2026-06-22 | [r1.54.2](releases/2026-06-22_r1.54.2_web_event-like-guest-artist.md) | 이벤트 상세에서 좋아요 상태가 유지되도록 수정하고 게스트 아티스트 표시 동작을 개선했습니다. |
| 2026-06-21 | [r1.54.1](releases/2026-06-21_r1.54.1_web_music-links-external-i18n.md) | 아티스트 음악 링크에 외부 열기 버튼을 추가하고 입력 오류 메시지를 다국어로 제공하는 등 음악 링크의 표시와 저장 경험을 개선했습니다. |
| 2026-06-20 | [r1.54.0](releases/2026-06-20_r1.54.0_web_event-cohost.md) | 공연에 공동 주최자를 초대해 함께 관리할 수 있는 기능을 추가했습니다. |
| 2026-06-20 | [r1.53.17](releases/2026-06-20_r1.53.17_web_shared-link-app-deeplink.md) | 공유한 공연 링크를 앱에서 열면 해당 공연이 바로 보이도록 수정했습니다. |
| 2026-06-20 | [r1.53.16](releases/2026-06-20_r1.53.16_web_artist-lineup.md) | 공연을 등록할 때 출연 아티스트(라인업)를 검색해 추가할 수 있게 했습니다. |
| 2026-06-20 | [r1.53.15](releases/2026-06-20_r1.53.15_web_staff-event-highlight.md) | 운영진이 직접 올린 공연이 앱에서 눈에 띄게 강조되도록 했습니다. |
| 2026-06-18 | [r1.53.12](releases/2026-06-18_r1.53.12_web_beta-tester-signup-page.md) | 안드로이드 비공개 베타 테스터를 모집하는 신청 페이지를 추가했습니다. |
| 2026-06-18 | [r1.53.11](releases/2026-06-18_r1.53.11_web_account-deletion-page.md) | 계정과 데이터 삭제 방법을 안내하는 공개 페이지를 추가했습니다. |
| 2026-06-18 | [r1.53.10](releases/2026-06-18_r1.53.10_web_ticket-organizer-name-snapshot.md) | 공연 주최자 계정이 삭제되어도, 구매한 티켓에 구매 당시의 주최자 이름이 그대로 표시되도록 했습니다. |
| 2026-06-16 | [r1.53.8](releases/2026-06-16_r1.53.8_web_profile-photo-edit-touch.md) | 프로필 사진 편집 화면에서 사진을 손가락으로 움직이거나 확대·축소할 수 없고, 완료를 눌러도 저장되지 않던 문제를 해결했습니다. |
| 2026-06-16 | [r1.53.7](releases/2026-06-16_r1.53.7_web_profile-photo-quality.md) | 프로필 사진을 더 높은 화질로 저장하도록 개선해, 아티스트·리스너 프로필 카드의 큰 배경 이미지가 또렷하게 보입니다. |
| 2026-06-13 | [r1.53.5](releases/2026-06-13_r1.53.5_web_shared-event-link-blank-screen.md) | 외부로 공유한 공연 링크를 열면 화면이 비어 보이던 문제를 해결했습니다. |
| 2026-06-09 | [r1.53.1](releases/2026-06-09_r1.53.1_web_feed-genre-badges.md) | Feed 카드에서 일반 AI 표시 대신 공연과 콘텐츠의 장르를 더 분명하게 볼 수 있도록 장르 뱃지를 표시했습니다. |
| 2026-06-08 | [r1.53.0](releases/2026-06-08_r1.53.0_web_today-nearby-new-shows.md) | Today 화면의 "새로운 공연"을 내 주변과 가까운 날짜를 기준으로 똑똑하게 추천하도록 개선했습니다. |
| 2026-06-07 | [r1.52.13](releases/2026-06-07_r1.52.13_web_curation-post-comments.md) | 피드의 큐레이션 글에도 댓글로 의견을 나눌 수 있도록 댓글 기능을 추가했습니다. |
| 2026-06-06 | [r1.52.7](releases/2026-06-06_r1.52.7_web_venue-detail-upcoming-cards-fix.md) | 공연 지도에서 공연장 상세로 들어갔을 때 예정 공연 카드가 비어 보이던 문제를 수정해, 예정 공연 정보가 정상적으로 표시됩니다. |
| 2026-06-06 | [r1.52.8](releases/2026-06-06_r1.52.8_web_shows-list-viewport-scope.md) | 공연 지도의 리스트 보기가 항상 현재 보이는 지도 화면 범위의 공연만 보여주도록 개선했습니다. |
| 2026-06-05 | [r1.52.3](releases/2026-06-05_r1.52.3_web_event-map-image-display.md) | 공연 지도의 리스트 보기에서 일부 공연 항목의 이미지가 깨져 보이던 문제를 개선해, 깔끔한 이미지로 표시되도록 했습니다. |
| 2026-06-05 | [r1.51.1](releases/2026-06-05_r1.51.1_web_shows-venue-detail-crash-fix.md) | 공연 지도에서 공연장 상세 화면에 들어갈 때 모든 공연장에서 오류 페이지가 뜨던 문제를 해결했습니다. |
| 2026-06-05 | [r1.51.4](releases/2026-06-05_r1.51.4_web_legal-docs-bizinfo-toggle.md) | 개인정보처리방침과 이용약관을 관련 법 기준에 맞게 보강하고, 법률 페이지에서 한국어와 영어를 바로 전환해 볼 수 있게 했습니다. |
| 2026-06-04 | [r1.51.2](releases/2026-06-04_r1.51.2_web_shows-list-4category-order.md) | 공연 지도의 리스트 보기에서 공연이 더 직관적인 순서로 정렬되도록 개선했습니다. |
| 2026-06-04 | [r1.51.3](releases/2026-06-04_r1.51.3_web_refund-policy-consistency.md) | 공연별 환불 정책이 구매 화면, 환불 화면, 실제 환불 처리에 일관되게 표시·적용되도록 정리했습니다. |
| 2026-06-04 | [r1.51.5](releases/2026-06-04_r1.51.5_web_artist-share-drop-card.md) | 아티스트 프로필 공유 링크가 예시 데이터 대신 실제 정보가 담긴 "드롭 명함" 화면으로 곧바로 연결됩니다. |
| 2026-06-04 | [r1.51.7](releases/2026-06-04_r1.51.7_web_onboarding-nickname-duplicate-check.md) | 가입 온보딩에서 이미 사용 중인 닉네임을 고르면 곧바로 알려주고 막아줍니다. |
| 2026-06-04 | [r1.51.8](releases/2026-06-04_r1.51.8_web_paypal-unsupported-notice.md) | PayPal 미지원 국가에서의 안내 문구를 명확히 다듬고, 결제 후 주최자 알림과 환불 흐름을 함께 개선했습니다. |
| 2026-06-04 | [r1.51.6](releases/2026-06-04_r1.51.6_web_share-deeplink.md) | 공유한 아티스트·공연장·게시물 링크가 앱의 알맞은 화면으로 더 정확하게 열립니다. |
| 2026-06-03 | [r1.50.20](releases/2026-06-03_r1.50.20_web_sidebar-profile-sheet.md) | 햄버거 메뉴 안의 프로필 사진을 눌러도 반응하지 않던 문제를 수정했습니다. |
| 2026-06-03 | [r1.50.19](releases/2026-06-03_r1.50.19_web_search-event-result-navigation.md) | 검색 결과에서 이벤트를 선택해도 상세 화면으로 이동하지 않던 문제를 수정했습니다. |
| 2026-06-02 | [r1.51.0](releases/2026-06-02_r1.51.0_web_global-chat-full-go.md) | MiSFY 커뮤니티에서 메시지와 이벤트 채팅을 더 안정적으로 사용할 수 있도록 글로벌 채팅 기반을 정식 적용했습니다. |
| 2026-06-01 | [r1.50.18](releases/2026-06-01_r1.50.18_web_today-sub-banners.md) | Today 화면 상단 서브배너를 About Us, YouTube, Instagram 중심으로 정리하고, About Us 외부 링크와 YouTube 카드 테두리 가시성을 개선했습니다. |
| 2026-05-31 | [r1.50.17](releases/2026-05-31_r1.50.17_web_web-i18n-admin-checkpoint.md) | 커뮤니티 웹 active route의 ko/en/ja/es/th 선택 UI 언어 전환 범위를 정리하고, 각 route family의 smoke 검증과 운영 배포를 완료했습니다. |
| 2026-05-28 | [r1.50.16](releases/2026-05-28_r1.50.16_web_paypal-checkout-redirect-recovery.md) | 티켓 구매에서 PayPal 결제 승인 화면으로 이동하는 방식을 조정해 결제 테스트 중 PayPal 오류 페이지가 열리던 문제를 완화했습니다. |
| 2026-05-28 | [r1.50.15](releases/2026-05-28_r1.50.15_web_profile-payout-account-delete-fix.md) | 프로필 설정의 정산 계좌 등록 이동과 계정 삭제 확인 흐름을 복구했습니다. |
| 2026-05-28 | [r1.50.14](releases/2026-05-28_r1.50.14_web_paypal-oauth-onboarding-payouts.md) | 아티스트와 베뉴 회원가입 온보딩에서 국가에 따라 국내 계좌와 PayPal 정산 계정 연동을 안내하도록 확장했습니다. |
| 2026-05-28 | [r1.50.9](releases/2026-05-28_r1.50.9_web_paypal-live-settlement-fee-config.md) | PayPal 결제 선택 흐름을 다시 활성화하고, 관리자 Payments 화면에서 정산 수수료를 직접 조정할 수 있게 했습니다. |
| 2026-05-28 | [r1.50.12](releases/2026-05-28_r1.50.12_web_email-code-session-recovery.md) | 이메일 인증번호 입력 후 인증 완료 상태가 바로 유지되도록 웹 인증 흐름을 보강했습니다. |
| 2026-05-28 | [r1.50.11](releases/2026-05-28_r1.50.11_web_share-actions-deeplink-recovery.md) | 공유하기 버튼과 공연 상세 링크가 더 안정적으로 동작하도록 개선했습니다. |
| 2026-05-28 | [r1.50.10](releases/2026-05-28_r1.50.10_web_legacy-password-login-recovery.md) | 기존 이메일 계정의 로그인 입력 검증과 비밀번호 재설정 진입 흐름을 보강했습니다. |
| 2026-05-22 | [r1.50.3](releases/2026-05-22_r1.50.3_web_scoped-location-routes.md) | Today와 Shows에서 필요한 위치 기능을 다시 사용할 수 있도록 하면서 결제 화면에서는 위치 사용을 막았습니다. |
| 2026-05-21 | [r1.49.13](releases/2026-05-21_r1.49.13_web_event-social-links-managed-cards.md) | 공연 수정 후 상세 정보, 티켓 금액, 유튜브·인스타그램 링크 표시가 더 일관되게 반영되도록 개선했습니다. |
| 2026-05-21 | [r1.49.12](releases/2026-05-21_r1.49.12_web_managed-event-edit-navigation.md) | 공연 수정 후 관리 목록의 가격 표시와 뒤로가기 흐름을 개선했습니다. |
| 2026-05-21 | [r1.49.11](releases/2026-05-21_r1.49.11_web_likes-auth-persistence-web.md) | 앱 재실행 후에도 좋아요한 공연이 Likes 화면과 공연 상세에서 유지되도록 개선했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_web_event-detail-flow.md) | 공연 상세, 좋아요, 티켓/게스트리스트, 공유 흐름의 안정성을 개선했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_web_apple-login-routing-fallback-fix.md) | 운영 커뮤니티 웹에서 Apple 로그인 버튼이 잘못된 로그인 경로로 이동하던 문제를 수정했습니다. |

### Backend

| Date | Version | Summary |
|---|---|---|
| 2026-06-22 | [r1.54.5](releases/2026-06-22_r1.54.5_backend_rank-promotion-authz-hardening.md) | 등급 승격 처리의 보안을 강화했습니다. |
| 2026-06-22 | [r1.54.4](releases/2026-06-22_r1.54.4_backend_curation-feed-publish-date-sort.md) | 큐레이션 피드를 발행일 기준으로 정렬해 최신 콘텐츠가 먼저 보이도록 개선했습니다. |
| 2026-06-16 | [r1.53.9](releases/2026-06-16_r1.53.9_backend_artist-rank-profile-fields.md) | 아티스트 등업이 승인된 뒤에도 프로필에 장르가 "기타"로 보이거나 자기소개가 비어 있던 문제를 해결해, 등업 신청 시 입력한 정보가 프로필에 그대로 반영되도록 했습니다. |
| 2026-06-15 | [r1.53.6](releases/2026-06-15_r1.53.6_backend_admin-member-delete-fix.md) | 관리자 회원 관리에서 일부 회원을 삭제할 때 오류가 나던 문제를 해결해, 회원 삭제가 정상적으로 완료되도록 했습니다. |
| 2026-06-06 | [r1.52.6](releases/2026-06-06_r1.52.6_backend_artist-follow-foundation.md) | 더 다양한 아티스트를 팔로우할 수 있는 기반을 마련하고, 일부 프로필에서 참석한 공연 목록이 보이지 않던 문제를 해결했습니다. |
| 2026-06-05 | [r1.52.4](releases/2026-06-05_r1.52.4_backend_public-pii-hardening-rollout.md) | 공개 화면에 제공되는 정보가 꼭 필요한 항목만 포함되도록 개인정보 보호를 한층 더 확대했습니다. |
| 2026-06-05 | [r1.52.2](releases/2026-06-05_r1.52.2_backend_signup-email-duplicate-prevention.md) | 같은 이메일 주소로 서로 다른 로그인 방식을 쓰면 별개의 계정이 따로 만들어지던 문제를 개선해, 한 사람이 하나의 계정으로 일관되게 이용할 수 있도록 회원가입·로그인 처리를 강화했습니다. |
| 2026-06-05 | [r1.52.1](releases/2026-06-05_r1.52.1_backend_privacy-hardening.md) | 공개 화면에 제공되는 정보가 꼭 필요한 항목만 포함되도록 개인정보 보호를 강화했습니다. |
| 2026-06-05 | [r1.51.9](releases/2026-06-05_r1.51.9_backend_curation-feed-auto-publish.md) | 월간 큐레이션 일정의 공연 영상이 앱 피드에 자동으로 올라오는 과정을 정비해 더 자연스럽고 정확하게 발행됩니다. |
| 2026-06-01 | [r1.50.22](releases/2026-06-01_r1.50.22_backend_admin-member-delete-transactional-cleanup.md) | 관리자 패널에서 회원 삭제가 더 안정적으로 완료되도록 서버 삭제 흐름을 보강했습니다. |
| 2026-06-01 | [r1.50.21](releases/2026-06-01_r1.50.21_backend_misfy-email-template-delivery.md) | 회원가입, 인증, 비밀번호, 티켓, 문의 관련 메일을 MiSFY 브랜드 디자인 템플릿으로 보낼 수 있도록 메일 발송 구조를 정리했습니다. |
| 2026-05-31 | [r1.50.19](releases/2026-05-31_r1.50.19_backend_notification-language-i18n.md) | 알림 목록과 푸시 알림이 사용자의 선택 언어 또는 기기 언어를 더 잘 따르도록 다국어 처리를 보강했습니다. |
| 2026-05-28 | [r1.50.13](releases/2026-05-28_r1.50.13_backend_email-auth-session-member-delete-recovery.md) | 이메일 인증 완료 후 로그인 상태 유지와 관리자 회원 삭제 흐름을 서버에서 보강했습니다. |
| 2026-05-25 | [r1.50.8](releases/2026-05-25_r1.50.8_backend_ticket-payment-email-delivery.md) | 티켓 결제 후 완료 화면으로 이어지는 흐름과 결제/환불 메일 발송 흐름을 안정화했습니다. |
| 2026-05-23 | [r1.50.7](releases/2026-05-23_r1.50.7_backend_settlement-payout-reconciliation.md) | 정산 화면과 관리자 정산 흐름에서 PayPal 지급과 결제 대사 흐름을 더 정확하게 확인할 수 있도록 보강했습니다. |
| 2026-05-23 | [r1.50.7](releases/2026-05-23_r1.50.7_backend_my-settlement-aggregation.md) | 정산 화면이 최신 공연 티켓 주문 구조까지 반영해서 판매 금액을 집계하도록 보강했습니다. |
| 2026-05-22 | [r1.50.6](releases/2026-05-22_r1.50.6_backend_paypal-refund-cascade.md) | PayPal로 결제한 티켓도 환불 완료 후 안내 메일, 공연 생성자 알림, 환불 상태 표시가 Toss 결제와 같은 흐름으로 처리되도록 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_backend_ticket-refund-notifications-management.md) | 티켓 환불 완료 후 안내 메일과 공연 관리 화면의 환불 상태 표시가 더 정확해지도록 보강했습니다. |
| 2026-05-22 | [r1.50.5](releases/2026-05-22_r1.50.5_backend_ticket-refund-host-notifications.md) | 티켓 환불이 완료되면 공연 생성자가 알림에서 관련 티켓 관리 화면으로 이동할 수 있도록 알림 흐름을 보강했습니다. |
| 2026-05-22 | [r1.50.4](releases/2026-05-22_r1.50.4_backend_ticket-email-detail-scanner-recovery.md) | 결제 완료와 티켓 발급 메일, 나의 티켓 상세 보기, QR 확인, 티켓 스캐너 흐름을 실제 발급 티켓 기준으로 보강했습니다. |
| 2026-05-22 | [r1.50.2](releases/2026-05-22_r1.50.2_backend_ticket-visibility-recovery.md) | 실제 승인된 티켓 결제가 나의 티켓에 표시되도록 결제 확정과 티켓 조회 흐름을 보강했습니다. |
| 2026-05-22 | [r1.50.1](releases/2026-05-22_r1.50.1_backend_payment-completion.md) | 티켓 결제가 실제 승인 후 구매 완료와 티켓 발급으로 이어지도록 결제 완료 흐름을 개선했습니다. |
| 2026-05-21 | [r1.49.11](releases/2026-05-21_r1.49.11_backend_likes-auth-persistence-api.md) | 공연 좋아요 상태를 더 정확히 조회하도록 서버 응답을 보강했습니다. |
| 2026-05-21 | [r1.49.10](releases/2026-05-21_r1.49.10_backend_event-owner-api-guard.md) | 공연을 만든 계정이 자신의 공연에 티켓 구매나 게스트리스트 신청을 하지 않도록 서버 검증을 추가했습니다. |

### Data Pipeline

| Date | Version | Summary |
|---|---|---|
| 2026-06-23 | [r1.54.7](releases/2026-06-23_r1.54.7_data-pipeline_ai-model-update.md) | 공연 정보 분석과 검색에 사용되는 AI 모델을 업데이트해 안정성을 높였습니다. |
| 2026-06-12 | [r1.53.3](releases/2026-06-12_r1.53.3_data-pipeline_today-card-images.md) | Today 화면의 추천 공연 카드에서 일부 이미지가 보이지 않던 문제를 해결해, 공연 이미지가 정상적으로 표시되도록 했습니다. |
| 2026-06-07 | [r1.52.12](releases/2026-06-07_r1.52.12_data-pipeline_map-data-quality.md) | 공연 지도에 잘못 수집되거나 잘못된 위치에 표시되던 항목을 정리하고, 앞으로 더 정확한 공연 정보만 노출되도록 데이터 품질을 개선했습니다. |
| 2026-06-06 | [r1.52.10](releases/2026-06-06_r1.52.10_data-pipeline_ai-event-geocode-enrichment.md) | AI로 수집된 공연이 지도에 올바른 위치로 표시되도록 위치 정보를 보강하고, 매일 진행되는 데이터 정리 과정을 더 빠르고 안정적으로 개선했습니다. |

### Operations

| Date | Version | Summary |
|---|---|---|
| 2026-06-24 | [r1.54.6](releases/2026-06-24_r1.54.6_operations_admin-member-profile-edit.md) | 관리 도구에 회원 통합 프로필 편집 기능을 추가하고, 아티스트 소개와 SNS 정보 저장이 제대로 반영되도록 관리 기능을 개선했습니다. 운영자 전용 기능입니다. |
| 2026-06-17 | [r1.53.14](releases/2026-06-17_r1.53.14_operations_admin-member-pagination.md) | 관리 도구의 회원 목록에서 전체 회원을 페이지로 나눠 보고, 등급별로 빠르게 필터링할 수 있도록 개선했습니다. |
| 2026-06-17 | [r1.53.13](releases/2026-06-17_r1.53.13_operations_admin-member-grade-change.md) | 관리 도구의 회원 관리에서 회원의 등급을 직접 변경할 수 있는 기능을 추가했습니다. |
| 2026-06-12 | [r1.53.4](releases/2026-06-12_r1.53.4_operations_artist-hide-public-surface.md) | 관리 도구에서 아티스트를 숨김 처리하면 공개 화면에 곧바로 반영되도록 개선했습니다. |
| 2026-06-12 | [release-assistant-v0.1](releases/2026-06-12_release-assistant-v0.1_operations_ios-release-assistant-open-source.md) | iOS 앱 출시 준비를 단계별로 도와주는 iOS Release Assistant를 오픈소스 도구로 정리하고, 초보자도 따라갈 수 있도록 문서를 보강했습니다. |
| 2026-06-09 | [r1.53.2](releases/2026-06-09_r1.53.2_operations_report-notification-routing.md) | POMFS 운영 보고와 자동 알림 메일의 기본 수신 경로를 정리해, 중요한 운영 알림이 한 곳으로 모이도록 개선했습니다. |
| 2026-06-09 | [release-history-v4](releases/2026-06-09_release-history-v4_operations_public-release-history-sanitized-refresh.md) | 공개 릴리즈 히스토리를 정제해 내부 개발 로그성 항목을 제거하고, 실제 사용자에게 설명할 수 있는 변경 이력 중심으로 다시 정리했습니다. |
| 2026-06-07 | [r1.52.11](releases/2026-06-07_r1.52.11_operations_app-homepage-stats-alignment.md) | 앱과 공식 홈페이지에 표시되는 공연장·아티스트·국가 수치가 항상 동일한 기준의 최신 값으로 함께 정렬되도록 정비했습니다. |
| 2026-06-06 | [r1.52.9](releases/2026-06-06_r1.52.9_operations_event-auto-publish.md) | 매일 자동으로 수집된 공연 중 발행 기준을 충족하는 공연이 자동으로 앱에 올라가도록 개선했습니다. |
| 2026-06-05 | [r1.52.5](releases/2026-06-05_r1.52.5_operations_release-deploy-automation.md) | 앱 업데이트가 더 빠르고 안정적으로 반영되도록 배포 과정을 정비했으며, 사용자가 체감하는 기능 변화는 없습니다. |
| 2026-06-05 | [r1.52.0](releases/2026-06-05_r1.52.0_operations_discovery-collection-publish-pipeline.md) | 공연·공연장 정보가 매일 자동으로 수집·정리되어 더 많은 공연장과 한국 공연이 앱에 노출됩니다. |
| 2026-05-31 | [r1.50.20](releases/2026-05-31_r1.50.20_operations_multilingual-rollup.md) | POMFS의 다국어 작업 범위를 한 번에 정리했습니다. 커뮤니티 웹 active route, 알림/푸시, 기기 언어 자동 선택, iOS 언어 전달, 메일 템플릿까지 ko/en/ja/es/th 기준으로 일관된 언어 경험을 제공하도록 정리했습니다. |
| 2026-05-22 | [release-history-v3](releases/2026-05-22_release-history-v3_operations_release-history-claude-code-token-snapshots.md) | Public release notes에서 Claude Code 누적 토큰 사용량도 함께 확인할 수 있도록 자동화를 보강했습니다. |
| 2026-05-22 | [release-history-v2](releases/2026-05-22_release-history-v2_operations_release-history-codex-token-snapshots.md) | Public release notes와 iOS README가 같은 Codex 누적 토큰 스냅샷을 표시하도록 release history 자동화를 보강했습니다. |
| 2026-05-21 | [release-history-v1](releases/2026-05-21_release-history-v1_operations_release-history-scaffold.md) | POMFS 변경 이력을 구조적으로 기록하고 검증하는 release history 체계를 추가했습니다. |
| 2026-05-17 | [r1.43](releases/2026-05-17_r1.43_operations_session-handoff-automation.md) | 내부 릴리스 및 세션 handoff 자동화를 개선했습니다. |

## Browse / Filters

- All releases
- iOS
- Android
- Web
- Backend
- Data Pipeline
- Operations
- Monthly archive
