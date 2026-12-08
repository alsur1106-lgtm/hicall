# 🐋 하이퍼리퀴드 고래 트래커

하이퍼리퀴드(Hyperliquid) 고래 지갑의 실시간 포지션을 브라우저에서 바로 보는 정적 페이지입니다.
서버 없이 Hyperliquid 공개 API를 직접 호출합니다.

- 대상: 리더보드 자산 상위 65 + 월간 거래량 상위 50 지갑(중복 제거) 중 **$50k 이상** 활성 포지션 보유 지갑
- 표시: 포지션 가치 순 상위 55명 · 진입 평단 · 현재가 · 청산가 · 미실현손익 · 레버리지
- 필터: 코인(전체/BTC/ETH/SOL/HYPE/XRP) · 방향(롱/숏) · 관심(★) · 주소·이름 검색
- 지갑 상세: 총자산, 전체/30일 PnL(달러·원화), PnL 곡선(전체/30일/7일), 보유 포지션, 익절·손절·추매 대기 주문, 최근 체결
- 별칭·관심 지갑은 브라우저 localStorage에 저장

## 사용한 공개 API

- `POST https://api.hyperliquid.xyz/info` — `allMids`, `clearinghouseState`, `frontendOpenOrders`, `userFills`, `portfolio`
- `GET https://stats-data.hyperliquid.xyz/Mainnet/leaderboard` — 고래 후보 목록 (첫 방문 시 약 40MB 1회, 6시간 캐시)
- `GET https://open.er-api.com/v6/latest/USD` — USD/KRW 환율 (실패 시 1,450원)
