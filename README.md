# resourcepack

HardSurvival 서버 리소스 팩 (히로빈 스킨, 공포 배경 음악). 플러그인 저장소 `lililili`의 `release/server-resource-pack.zip`과 같은 파일입니다.

- 서버 `config.yml`의 `herobrine.skin.url`:
  `https://raw.githubusercontent.com/gunhuizzang-creator/resourcepack/main/server-resource-pack.zip`
- 팩이 바뀌면 `lililili/playserver/update.ps1 -Pack`(또는 `update.sh --pack`)이 이 저장소에 새 zip 을 올립니다. 올린 뒤 약 5분(GitHub raw 캐시) 기다렸다가 서버를 재시작합니다. 서버가 켜질 때 팩을 받아 해시를 계산합니다.
- `backup/`: 예전 팩. `server-resource-pack_pack_v1_2026-12-04.zip` = 릴리즈 `pack_v1` 첨부 파일(약 6.2MB, 2026-12-04, 공포 곡 12곡 시절)
- 2026-12-09: 배경 음악을 합성 곡에서 OpenGameArt CC0 곡(공포 32·사냥 3)으로 바꾼 팩(약 32MB). 그 전 합성 곡 팩(약 17MB)은 `backup/server-resource-pack_20261209-*.zip`
- 2026-12-15: 랜덤 이벤트 팩 `random-event-blocks.zip`(블록 텍스처 뒤섞기)·`random-event-items.zip`(아이템 텍스처 뒤섞기). 플러그인이 `herobrine.skin.url` 과 같은 폴더에서 받아 이벤트 동안만 기본 팩 위에 더함 (JSON 만, 바닐라 텍스처 없음). `update.ps1 -Pack` 이 함께 올림
- 2026-12-17: 차원 반전 팩 `random-event-dim-<지금 차원>-<보이는 차원>.zip` 6개. 텍스처 뒤섞기가 매번 같은 짝으로 바뀌지 않게 블록·아이템 팩을 10가지 버전으로 `random-event-blocks-1.zip`~`-10.zip`·`random-event-items-1.zip`~`-10.zip` (이벤트마다 플러그인이 하나씩 무작위로 고름). 예전 한 가지 버전 `random-event-blocks.zip`·`random-event-items.zip`은 지금 서버(업데이트 전 jar)가 쓰므로 남겨 둠, 서버를 업데이트한 뒤에는 지워도 됨
- 2026-12-18: 하드코어 이벤트 팩 `random-event-hardcore.zip` (하트를 바닐라 하드코어 하트로 바꿈, JSON 만). 이벤트 동안만 기본 팩 위에 더함
- 2026-12-20: 차원 반전 팩 3개(`end-nether`·`end-overworld`·`nether-overworld`)의 땅 블록을 보이는 차원의 땅으로 고침 (엔드 돌 → 네더랙/돌, 네더랙 → 돌)
