# 공동 편집 규칙 (public-share)

이 저장소가 **정본**입니다. 커밋이 `main`에 올라가면 1~2분 뒤 GitHub Pages에 그대로 반영됩니다.

- 나라장터 대시보드: https://perfectjjong.github.io/public-share/narajangteo/ → 파일 `narajangteo/index.html`

## 편집하는 쪽 (커밋 메시지 앞 꼬리표)

| 편집자 | 꼬리표 | 방법 |
|---|---|---|
| 서버 Claude | `[claude]` | 서버 `/home/ubuntu/public-share` |
| 형님 뮤즈 | `[muse-hyungnim]` | 서버 SSH → `sudo -u ubuntu git -C /home/ubuntu/public-share ...` |
| 장인어른 뮤즈 | `[muse-jangin]` | 자기 작업 공간에서 이 저장소 전용 배포 키(SSH)로 clone/push |

## 고칠 때 순서 (매번)

1. `git pull --rebase origin main` — **항상 최신본에서 시작**
2. 고치기
3. 브라우저로 열어 확인(스크립트 오류 0, 표·건수 정상)
4. `git add <고친 파일만>` → `git commit -m "[꼬리표] 무엇을 왜"` → `git push origin main`
5. push가 거절되면 1번부터 다시(`pull --rebase` 후 push). 강제 push(`--force`) 금지

## 매일 데이터 갱신 규칙 (가장 중요)

- 매일 추출 결과는 **저장소에 있는 현재 `index.html` 안의 데이터만 바꿉니다**:
  - `var NOTICES = [...]`, `var MY_BIDS = [...]`
  - 기준일자·스냅샷 문구(헤더 카드, "스냅샷 기준 N건", 하단 footer)
- **자기 쪽 원본 템플릿으로 파일 전체를 덮어쓰지 않습니다.** 덮어쓰면 다른 편집자가 고친 화면이 사라집니다.
- 화면 구성을 바꿀 때는 커밋 메시지에 무엇을 바꿨는지 적어 다른 편집자가 알 수 있게 합니다.

## 유지해야 하는 화면 요구 (형님 지시)

- 상단 "추출 조건 보기" 접기(`<details class="fold">`)는 **기본 접힘**으로 유지합니다. 빠지면 서버가 10분 안에 자동으로 다시 넣습니다.

## 절대 금지

- **이 저장소는 공개입니다.** 올리는 모든 내용과 과거 기록을 누구나 볼 수 있습니다.
- API 키(serviceKey 등)·GitHub 토큰·사업자번호·비밀번호는 넣지 않습니다. 서버가 10분마다 검사해서 발견되면 형님께 경보를 보냅니다.
