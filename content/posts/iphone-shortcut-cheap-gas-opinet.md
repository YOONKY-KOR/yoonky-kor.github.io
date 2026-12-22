---
title: "아이폰 버튼 한 번으로 싼 주유소 찾기 (단축어 + 오피넷 API)"
date: 2026-12-22
draft: false
categories: ["Dev Notes"]
description: "현재 위치 주변의 싼 주유소 5곳을 네이버 지도로 여는 단축어 제작기"
showToc: true
---


![아이폰, Cloudflare, 오피넷, 네이버 지도로 이어지는 흐름](/images/iphone-shortcut-cheap-gas-opinet/1.svg)


운전하다가 기름이 떨어져 갈 때, 화면을 뒤적이지 않고 싼 주유소를 찾고 싶었습니다. 그래서 **아이폰 버튼 한 번으로 주변의 싼 휘발유 주유소 5곳**을 띄우는 단축어를 만들었습니다. 고르면 네이버 지도에 바로 표시됩니다.


사용법은 단순합니다. 운전자는 버튼만 누르고, 목록을 고르고 내비게이션에 입력하는 일은 동승자에게 맡깁니다.


## 1. 처음 생각과 달라진 점


처음에는 운전 중에 음성 대화로 주유소를 찾고, 내비게이션 경로에 경유지까지 추가하려고 했습니다. 하지만 흐름이 복잡했고, CarPlay 화면은 이미 동승자의 내비게이션이 쓰고 있었습니다.


그래서 목표를 줄였습니다. **내 아이폰에서 따로, 버튼 한 번으로, 내 위치 주변만** 검색하기로 했습니다.


## 2. 전체 구조

1. 아이폰 단축어가 현재 위치를 보냅니다.
2. Cloudflare Workers가 좌표를 KATEC으로 바꿔 오피넷을 조회합니다.
3. 가격이 싼 순서(같으면 가까운 순서)로 5곳을 돌려줍니다.
4. 목록에서 고르면 네이버 지도가 열립니다.

중간에 서버를 두는 이유는 **오피넷 API 키를 휴대폰에 넣지 않기 위해서**이고, 좌표 변환도 서버에서 처리합니다.


| 도구                 | 역할                  | 비용·한도       |
| ------------------ | ------------------- | ----------- |
| 오피넷 일반 API         | 주유소 가격·위치           | 무료, 하루 300회 |
| Cloudflare Workers | 좌표 변환, 정렬, API 키 보관 | 무료 요금제      |
| 아이폰 단축어            | 버튼, 목록, 지도 열기       | 무료          |
| 네이버 지도             | 위치 표시               | 무료          |


오피넷의 반경 검색은 최대 5km입니다. 5km 안에 5곳이 있으면 호출은 1회로 끝나고, 모자라면 주변을 더 검색해 10km까지 넓히며 총 7회를 씁니다.


## 3. 서버 만들기


준비물은 오피넷 API 키(일반 API는 신청하면 바로 발급), Cloudflare 무료 계정, Node.js LTS입니다.


### 3.1 파일 세 개


한 폴더에 아래 세 파일을 만듭니다.


`wrangler.toml`


```toml
name = "fuel-finder"
main = "index.js"
compatibility_date = "2026-12-01"
```


`package.json`


```json
{ "name": "fuel-finder", "private": true, "type": "module", "dependencies": { "proj4": "^2.11.0" }, "devDependencies": { "wrangler": "^4.0.0" } }
```


`index.js`


```javascript
import proj4 from "proj4";

// KATEC 정의 (비공식 좌표계). 결과는 네이버 지도에서 실제 위치와 대조해 확인한다.
const KATEC = "+proj=tmerc +lat_0=38 +lon_0=128 +k=0.9999 +x_0=400000 +y_0=600000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43";
const conv = proj4("WGS84", KATEC);
const PRODUCT = "B027"; // 보통휘발유
const COUNT = 5;
const R = 5000; // 오피넷 최대 반경(m)

export default {
  async fetch(request, env) {
    if (request.method !== "POST") return new Response("POST only", { status: 405 });
    if (!env.APP_KEY || request.headers.get("x-app-key") !== env.APP_KEY)
      return new Response("unauthorized", { status: 401 });
    try {
      const body = await request.json();
      const lat = Number(body.lat), lon = Number(body.lon);
      if (!(lat > 32 && lat < 39.5 && lon > 124 && lon < 132))
        return message("위치를 읽지 못했습니다");
      const [x, y] = conv.forward([lon, lat]);

      const found = new Map();
      const search = async (cx, cy) => {
        const q = new URLSearchParams({ code: env.OPINET_KEY, out: "json", x: cx.toFixed(1), y: cy.toFixed(1), radius: String(R), prodcd: PRODUCT, sort: "1" });
        const res = await fetch("https://www.opinet.co.kr/api/aroundAll.do?" + q);
        if (!res.ok) throw new Error("오피넷 응답 " + res.status);
        const data = await res.json();
        for (const s of data?.RESULT?.OIL ?? []) {
          const sx = Number(s.GIS_X_COOR), sy = Number(s.GIS_Y_COOR);
          found.set(s.UNI_ID, { name: String(s.OS_NM), price: Number(s.PRICE), x: sx, y: sy, dist: Math.hypot(sx - x, sy - y) });
        }
      };

      await search(x, y); // 1회 호출
      let limit = R;
      if (found.size < COUNT) {
        limit = 10000; // 주변 6개 원을 더 검색해 10km를 덮는다 (총 7회)
        const d = R * Math.sqrt(3);
        await Promise.all([0, 1, 2, 3, 4, 5].map((i) => search(x + d * Math.cos((i * Math.PI) / 3), y + d * Math.sin((i * Math.PI) / 3))));
      }

      const list = [...found.values()]
        .filter((s) => s.dist <= limit)
        .sort((a, b) => a.price - b.price || a.dist - b.dist)
        .slice(0, COUNT);
      if (!list.length) return message("10km 안에서 주유소를 찾지 못했습니다");

      const titles = [], links = {};
      list.forEach((s, i) => {
        const [slon, slat] = conv.inverse([s.x, s.y]);
        const diff = i ? "+" + (s.price - list[0].price) + "원" : "최저가";
        // 단축어의 "사전 값 가져오기"는 키의 마침표를 경로 구분자로 읽으므로 제목에 마침표를 쓰지 않는다
        const title = `${i + 1}) ${s.price.toLocaleString("en-US")}원 ${s.name.replaceAll(".", "·")} (${Math.round(s.dist).toLocaleString("en-US")}m, ${diff})`;
        titles.push(title);
        links[title] = `nmap://place?lat=${slat.toFixed(6)}&lng=${slon.toFixed(6)}&name=${encodeURIComponent(s.name)}&appname=com.example.fuel`;
      });
      return json({ titles, links });
    } catch (e) {
      // 오류 내용에 키가 섞이지 않도록 고정 문구만 돌려준다
      console.log(String(e?.message ?? e).replaceAll(env.OPINET_KEY ?? "\0", "***"));
      return message("조회에 실패했습니다, 잠시 후 다시 실행하세요");
    }
  },
};

const json = (o) => new Response(JSON.stringify(o), { headers: { "content-type": "application/json; charset=utf-8" } });
const message = (m) => json({ titles: [m], links: { [m]: "nmap://map?appname=com.example.fuel" } });
```


### 3.2 배포와 키 등록 (PowerShell)


그 폴더에서 한 줄씩 실행합니다. 순서대로 설치, 로그인, 배포, 오피넷 키 등록, 접속 키 생성입니다. **접속 키**는 내 단축어만 서버를 쓰도록 막는 비밀번호이며, 마지막 명령이 출력한 값을 잠시 뒤 단축어에 넣습니다.


```powershell
npm.cmd install
```


```powershell
npx.cmd wrangler login
```


```powershell
npx.cmd wrangler deploy
```


```powershell
npx.cmd wrangler secret put OPINET_KEY
```


```powershell
$k=[guid]::NewGuid().ToString('N'); $k | npx.cmd wrangler secret put APP_KEY; "새 접속 키: $k"
```


### 3.3 PC에서 먼저 확인


휴대폰을 만지기 전에 PC에서 서버를 확인하면 문제를 찾기가 훨씬 쉽습니다. `<계정>`은 배포할 때 출력된 주소에 맞게 바꿉니다. 좌표는 강남역입니다.


```powershell
(Invoke-RestMethod -Method Post -Uri "https://fuel-finder.<계정>.workers.dev" -Headers @{'x-app-key'=(Read-Host '접속 키')} -ContentType 'application/json' -Body '{"lat":37.4979,"lon":127.0276}').titles
```


주유소 5줄이 나오면 서버는 정상입니다.


## 4. 아이폰 단축어 만들기


### 4.1 동작 7개 (이름: 기름값)


아이폰 언어가 영어인 기준의 동작 이름입니다.


| 순서 | 동작                   | 설정                                                                           |
| -- | -------------------- | ---------------------------------------------------------------------------- |
| 1  | Get current location |                                                                              |
| 2  | Get contents of URL  | 배포 주소, POST, 헤더 `x-app-key`, JSON 본문 `lat`·`lon` (현재 위치의 Latitude·Longitude) |
| 3  | Get Dictionary Value | Key `titles`, 대상 Contents of URL                                             |
| 4  | Choose from List     | 대상 3번 결과                                                                     |
| 5  | Get Dictionary Value | Key `links`, 대상 Contents of URL                                              |
| 6  | Get Dictionary Value | Key Selected Item, 대상 5번 결과                                                  |
| 7  | Open URLs            | 6번 결과                                                                        |


6번의 `Selected Item`은 글자로 입력하지 않고 변수로 선택합니다. 5번과 6번은 이름이 같은 `Dictionary Value`가 생기므로 대상을 고를 때 주의합니다.


### 4.2 버튼에 연결하기


둘 중 편한 쪽을 고릅니다.

- 동작 버튼: Settings → Action Button → Shortcut → 기름값
- 뒷면 탭: Settings → Accessibility → Touch → Back Tap → Double Tap → 기름값

## 5. 내가 막혔던 곳


| 증상                  | 원인                                                          | 해결                                    |
| ------------------- | ----------------------------------------------------------- | ------------------------------------- |
| `unauthorized`      | 아이폰과 서버의 접속 키가 다름 (PC 테스트에서는 `APP_KEY`를 글자 그대로 입력한 경우도 있었음) | 같은 값을 서버에 다시 등록                       |
| 10km 안에서 주유소를 찾지 못함 | 서버에 등록한 오피넷 키 문제. 키가 틀려도 빈 목록이 옴                            | 오피넷을 직접 호출해 확인한 뒤 키 재등록               |
| 텍스트를 사전으로 변환할 수 없음  | 서버가 JSON 대신 `unauthorized` 글자를 보냄                           | Quick Look 동작을 URL 호출 바로 아래에 두고 응답 확인 |
| 지정된 URL 없음          | Open URLs에 빈 값 전달                                           | 5번의 Key와 6번의 대상 변수를 확인                |


헤더 이름 자리에 오피넷 키를 넣는 실수도 했습니다. 헤더 이름은 `x-app-key`, 값은 접속 키입니다. 오피넷 키는 서버에만 둡니다.


## 6. 확인한 것과 한계


### 6.1 직접 확인한 것

- PC와 아이폰에서 5곳이 조회되고, 지도까지 이어지는 흐름
- 지도에 표시된 위치와 실제 주유소 위치
- 오피넷 웹·현장 가격판과의 가격 비교
- 잠금 화면에서의 버튼 실행

### 6.2 알아 둘 한계

- 거리는 직선거리라서 실제 주행거리는 더 길 수 있습니다.
- 주행 방향과 경로를 반영하지 않아 길 건너편 주유소가 섞일 수 있습니다.
- 접속 키가 든 단축어는 남에게 공유하면 안 됩니다.

## 7. 참고 자료


유가 데이터는 한국석유공사 오피넷에서 가져옵니다.

- [오피넷 오픈 API 안내](https://www.opinet.co.kr/user/custapi/openApiIntro.do)
- [오피넷 유가정보 API 소개](https://www.opinet.co.kr/user/custapi/custApiInfo.do)
- 오피넷 API 가이드 PDF (2026.10)
- [Cloudflare Workers 문서](https://developers.cloudflare.com/workers/)
