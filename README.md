# Price & Volume

가상자산의 하루 단위 가격과 거래량을 한 화면에서 보는 인터랙티브 차트예요.

![Mantra의 가격과 거래량 차트](docs/chart.png)

## 할 수 있는 일

- 캔들 차트와 거래량 막대를 같은 날짜 축으로 맞춰 봐요.
- 커서를 올리면 그날의 시가, 종가, 고가, 저가와 거래량이 나와요.
- 스크롤로 기간을 넓히거나 좁히면 오른쪽 위에 보고 있는 범위가 표시돼요.

지금 들어 있는 데이터는 Mantra와 Bitcoin이에요.

## 실행하기

HTML, JavaScript, ECharts, Tailwind CSS로 만들었어요. JSON 파일을 읽어 오기 때문에 로컬 서버로 열어 주세요.

```bash
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 열면 돼요.

| 파일 | 하는 일 |
|---|---|
| `chart.js` | 데이터를 읽고 차트를 그려요 |
| `buildoption.js` | 축, 툴팁, 색 같은 차트 설정을 만들어요 |
