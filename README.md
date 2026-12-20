# 옷씨
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 : 현재 기온과 강수확률을 보여 주고, 내 체질(추위·더위)과 일교차를 반영해 입을 옷을 추천하는 페이지를 친구들에게
- 만든 사람 : 이찬미(imzero281)
- 사이트 주소 : https://imzero281.github.io/web-final/
- 저장소 주소 : https://github.com/imzero281/web-final
- Velog 글 : https://velog.io/@imzero281/webfinal
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | TMDB 상영 중 영화 20편(포스터, 평점), 검색, 정렬, 찜 |
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | 어제 박스오피스 순위 10위와 포스터|
| 상세 | detail.html, detail.js, detail.css | 영화 한 편의 개봉일, 평점, 장르, 상영시간, 줄거리 |
| 플러스원 | pages/imzero281/ | 서울의 오늘 기온과 일교차, 옷차림 추천 |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | TMDB(The Movie Database) | https://api.themoviedb.org/3/movie/now_playing?api_key=KEY&language=ko-KR&region=KR | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | https://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=KEY&targetDt=YYYYMMDD | KOBIS_KEY | 박스오피스 |
| 기상청 | 공공데이터포털 | https://apis.data.go.kr/1360000/VilageFcstInfoService_2.0/getVilageFcst?serviceKey=KEY&base_date=YYYYMMDD&base_time=HHMM&nx=60&ny=127&numOfRows=1000&dataType=JSON | DATA_GO_KR_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | 상영 중 영화 20편이 포스터, 평점과 함께 나옴 |
| 2 요청을 바꾸는 검색 | 완성 | 검색창에 제목 입력 후 Enter -> 해당 영화 출력. 없는 제목은 "조건에 맞는 영화가 없습니다" 출력 |
| 3 정렬 2가지 | 완성 | 정렬 상자에서 평점순, 최신 개봉순, 제목 가나다순 선택하면 순서가 바뀜 |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | 완성 | 보드에서 카드 클릭하면 상세 페이지에 개봉일, 평점, 장르, 상영시간, 줄거리 출력 |
| 5 찜과 찜 모두 지우기 | 완성 | ♥ 클릭하면 색이 바뀌고 찜 개수가 올라가고, 새로고침해도 유지됨. "찜 모두 지우기" 누르면 0편으로 바뀜|
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 |  메뉴 박스오피스 누르면 어제 10편의 순위와 관객 수, 포스터(못 찾은 영화는 제목 첫 글자 대체 표시) 출력|
| 플러스원 페이지(키가 필요한 API) | 완성 | 기상청 단기예보로 오늘의 기온, 강수확률, 체감온도와 그에 맞는 아침/점심/저녁 옷차림 출력. 지역이나 체질을 바꾸면 결과가 바뀜|
| 도전 과제(했다면 이름) | 없음 | |

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| sso1126 | https://github.com/sso1126/web-final/pull/5 |
| chob334-cpu | https://github.com/chob334-cpu/web-final/pull/4 |
| nan041768-ui | https://github.com/nan041768-ui/web-final/pull/4 |
| hywoo325 | https://github.com/hywoo325/web-final/pull/2 |
| 030-4aud | https://github.com/030-4aud/web-final/pull/1 |
| bowmouse | https://github.com/bowmouse/web-final/pull/2 |
| jungshyeok | https://github.com/jungshyeok/web-final/pull/3|


받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| 030-4aud | SNS 인증 | https://github.com/imzero281/web-final/pull/3 |
| hywoo325 | 대전 탐방 | https://github.com/imzero281/web-final/pull/2 |
| chob334-cpu | 자리요 | https://github.com/imzero281/web-final/pull/4 |
| binbin-ai | 개봉일에 어떤 사건이? | https://github.com/imzero281/web-final/pull/9 |
| nan041768-ui | 과몰입보드 | https://github.com/imzero281/web-final/pull/5 |
| sso1126 | ChromaCel | https://github.com/imzero281/web-final/pull/8 |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 : 
> 옷씨(보낸 사람의 플러스원 페이지)에서 지역 선택, 지역 별 현재 온도, 체질 별 옷차림 추천, 다크모드 등의 기능을 확인하였습니다. 지역 및 체질 선택 시 로딩에서 "불러오는 중입니다."라는 문구를 확인하였습니다.

> 날씨만 알려주는 게 아니라 그에 맞는 옷차림도 알려주는 페이지라서 유용하네요! "체질" 선택하는 박스의 디자인도 하단의 지역 날씨와 옷차림 추천의 박스 디자인과 일치하도록 수정하면 깔끔해보일 것 같습니다.

> 날씨 정보뿐만 아니라 사용자가 추위와 더위에 민감한 정도까지 고려한 점이 인상적이었다. 일상생활에서 유용하게 활용할 수 있는 실용적인 아이디어라고 생각한다.

> 옷차림 추천과 함께 추천 이유를 간단하게 설명(예를 들어 일교차가 큰 날에는 아침과 저녁에 걸칠 수 있는 겉옷을 추천하는 식으로 구체적인 안내) 또한 날씨 정보가 제공되지 않거나 지역 선택이 잘못되었을 때 안내 메시지를 추가한다면 더욱 편리하게 이용할 수 있을 것 같습니다.

- 고친 것 1개 : 
> 체질 박스를 동일한 디자인으로 맞추고, 지역과 다크모드도 똑같이 맞춤.

> 옷차림 추천에 대한 간단한 설명을 넣는 칸을 따로 넣음.

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일
- 11/30, 스타터 파일을 복사해 넣었는데 커밋이 안되는 문제에 대해 질문, 채택, web-final-starter
- 11/30~12/3, 기상청 응답에서 기온, 강수확률 값을 찾는 방법 질문, 응답 경로(data.response.body.items.item)와 카테고리 코드(TMP, POP, PTY, WSD), Number 변환 방법 설명과 MDN 문서 안내, 채택, imzero281/app.js
- 11/30~12/3, Date, slice, for...of 등 모르는 문법 개념 설명과 MDN 문서 안내, imzero281/app.js
- 12/5, common.css를 수정하지 않고 다크 모드를 적용하는 방법 질문, MDN 문서 안내, 채택, imzero281/style.css
- 12/19, README 사용자 의견 깔끔하게 정리하는 방법, 줄 앞에 '>' 표시 사용하면 인용문으로 표시, 채택, pages/README  
- 12/20, 디자인 색상을 추천 받음, #f0f6ff(옷차림, 최저/최고/체감 기온, 우산 안내, 설명칸 배경), 다크모드 : #2a2a2e(지역, 체질, 다크모드, 온도, 옷차림의 배경색) , #555(테두리), #343e4e(#f0f6ff의 다크모드 버전), #f0f0f0, #ccc(지역 이름), 채택, imzero281/style.css