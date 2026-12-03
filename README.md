# 웹 앱 모음

서울 길찾기 지도, 지역별 날씨, 경복궁 문화유산 탐방 앱 3개를 한 화면에서 열어 볼 수 있는 시작 페이지(`index.html`)와 각 앱을 모아 둔 저장소입니다. 별도 빌드 없이 HTML 파일만으로 동작하며 GitHub Pages로 바로 게시할 수 있습니다.

## 앱 소개

| 앱 | 파일 | 설명 |
|---|---|---|
| 🗺️ 서울 길찾기 지도 | `Seoul_GoogleMaps_GPS_Navigation.html/Seoul_GoogleMaps_GPS_Navigation.html` | Google 지도 위에서 장소 검색, 대중교통·자동차·도보·자전거 길찾기, 현재 위치(GPS) 출발 |
| 🌤️ 지역별 날씨 | `weather_step06/weather-app-integrated.html` | 서울·부산·제주·대전과 전 세계 도시의 현재 날씨, 24시간 기온 그래프, 7일 예보, 즐겨찾기 |
| 🏯 경복궁 문화유산 탐방 | `경복궁앱/Gyeongbokgung.html` | 궁궐 소개, 영상, 테마 음악, 사진 갤러리 (jQuery Mobile) |

## 폴더 구조

```
.
├─ index.html                  # 3개 앱으로 연결되는 시작 페이지
├─ Seoul_GoogleMaps_GPS_Navigation.html/     # 폴더 이름이 .html로 끝남
│  └─ Seoul_GoogleMaps_GPS_Navigation.html
├─ weather_step06/
│  └─ weather-app-integrated.html
└─ 경복궁앱/
   ├─ Gyeongbokgung.html
   ├─ style.css
   ├─ assets/                  # 장면 이미지 등
   ├─ imges/                   # 이미지·영상·음악 파일
   └─ vendor/
```

> 폴더와 파일 이름의 **대소문자**는 GitHub Pages에서 그대로 구분됩니다. `index.html`의 링크와 실제 이름이 같아야 합니다.

## 시작 페이지(index.html)

- 카드를 누르면 같은 탭에서 해당 앱이 열리고, `새 탭` 버튼으로 새 탭에서도 열 수 있습니다.
- 웹 서버(GitHub Pages 포함)에서 열었을 때 연결된 파일이 없으면 해당 카드에 빨간 경고가 표시됩니다. 폴더·파일 이름을 확인하세요.
- 파일을 더블클릭해 `file://`로 열면 경고 검사는 동작하지 않습니다. 링크 이동은 정상 동작합니다.
- 시스템 다크 모드와 모바일 화면에 자동으로 맞춰집니다.

## 로컬에서 실행

`file://`로 직접 열면 위치(GPS)·외부 API 기능이 제한되므로 간단한 서버로 실행하는 것을 권장합니다.

```bash
# 저장소 폴더에서
python -m http.server 5500
# 브라우저에서 http://localhost:5500 접속
```

VS Code의 Live Server 확장으로 열어도 됩니다.

## GitHub Pages 게시

1. 이 폴더 전체를 GitHub 저장소에 올립니다. (`index.html`이 저장소 루트에 있어야 합니다.)
2. 저장소의 **Settings → Pages**로 이동합니다.
3. **Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 선택하고 저장합니다.
4. 잠시 뒤 `https://<사용자명>.github.io/<저장소명>/` 주소에서 시작 페이지가 열립니다.

GitHub Pages는 HTTPS로 제공되므로 현재 위치(GPS) 기능도 사용할 수 있습니다.

## 앱별 참고 사항

### 서울 길찾기 지도

- 앱 안의 지도와 장소 검색을 쓰려면 **Google Maps API 키**가 필요합니다. 왼쪽 메뉴의 `API 설정`에서 입력합니다.
- Google Cloud에서 결제 계정을 연결하고 **Maps JavaScript API, Places API (New), Routes API**를 활성화하세요. `지도에 직접 표시` 기능은 **Maps Embed API**도 필요합니다.
- 키는 현재 브라우저 탭의 `sessionStorage`에만 보관되며 저장소에 포함되지 않습니다. 브라우저용 키는 공개될 수 있으므로 HTTP 리퍼러(웹사이트) 제한과 API 제한을 설정하세요.
  - 게시 후 리퍼러 제한 예: `https://<사용자명>.github.io/*`
  - 로컬 실행 예: `http://localhost:5500/*`
- 한국에서는 Google의 자동차·도보·자전거 경로가 제공되지 않을 수 있습니다. 이때는 선택 사항인 **openrouteservice API 키**를 입력하면 OpenStreetMap 기반 경로를 지도에 표시합니다. 이 경우 출발지·도착지 좌표가 openrouteservice로 전송되며, 사용 전에 동의 항목을 체크해야 합니다.
- API 키 없이도 `Google 지도 열기` 버튼으로 Google 지도에서 길찾기를 열 수 있습니다.

### 지역별 날씨

- 처음에는 학습용 **모의 데이터** 모드로 시작합니다. `Open-Meteo API` 버튼을 누르면 실제 날씨를 불러옵니다.
- 날씨 데이터와 도시 검색은 [Open-Meteo](https://open-meteo.com/)(CC BY 4.0)를 사용하며 API 키가 필요 없습니다.
- 즐겨찾기와 온도 단위(°C/°F)는 브라우저의 `localStorage`에 저장됩니다.

### 경복궁 문화유산 탐방

- jQuery 1.11.1과 jQuery Mobile 1.4.5를 CDN(`code.jquery.com`)에서 불러오므로 인터넷 연결이 필요합니다.
- `style.css`와 `imges` 폴더의 이미지·영상·음악 파일이 `경복궁앱` 폴더 안에 있어야 모두 표시됩니다.
- 일부 파일(`../assets/palace-melody-2.mp3`, `../assets/scene-03.jpg`)은 한 단계 위(`전체앱/assets`)를 참조합니다. 해당 이미지·음악이 보이지 않으면 `Gyeongbokgung.html`의 경로를 `./assets/...` 등 실제 위치에 맞게 수정하세요.
- 음악 ①(`HAECHI.mp3`)과 영상(`kysong.mp4`)은 저작권이 있는 자료일 수 있으니 공개 저장소에 올리기 전에 사용 권한을 확인하세요.

## 사용 기술

- HTML / CSS / JavaScript (순수 JS)
- Google Maps JavaScript API, Places API (New), Routes API
- Open-Meteo Forecast / Geocoding API
- jQuery Mobile 1.4.5
