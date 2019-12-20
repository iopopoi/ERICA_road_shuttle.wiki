Welcome to the ERICA_road_shuttle wiki!
<br><br>2019년 11월 12일에 개설된 프로젝트입니다.<br><br>


***


# 프로젝트 목표
<br>erica 셔틀을 고려한 도착 예정 시간 알아보기
<br>기존의 이동시간 계산 : 도보 + 자가용 + 버스 + 지하철 
<br>road_shuttle : + shuttle<br><br>


***


# 진행현황<br>
**<br>2019.11.12**
<br>1.프로젝트 생성, 동료 추가
<br>2.[평가 기준 및 주제 구상](https://github.com/iopopoi/ERICA_road_shuttle/blob/master/doc/%ED%8F%89%EA%B0%80%EA%B8%B0%EC%A4%80_and_%EC%A3%BC%EC%A0%9C%EA%B5%AC%EC%83%81.txt) 문서 업데이트
<br>3[주말 판단 함수](https://github.com/iopopoi/ERICA_road_shuttle/commit/1035c15d1de7101eb9cc9eec58b1ed0d359bde48), [시간->분 환산 함수](https://github.com/iopopoi/ERICA_road_shuttle/commit/3227028924fcc5890df8d65fafb73493abd1ac66) 업데이트
<br>4.PyQt5 패키지 설치

**<br>2019.11.13**
<br>1.한글깨짐오류 발생 및 해결([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/2))
<br>2.[project문서](https://github.com/iopopoi/ERICA_road_shuttle/blob/5ed63ce6c524c3a72b59cda29065baa400165f34/doc/project.txt) 작성(프로젝트 내용 및 개발 계획 정리)
<br>3.블로그 페이지 개설 ( [Step to Accept;](https://step2a.tistory.com/) )  

**<br>2019.11.17**
<br>1.셔틀 시간표 정리([shuttlecok_to_subwaystation.txt](https://github.com/iopopoi/ERICA_road_shuttle/blob/master/code/Time_Check/shuttlecok_to_subwaystation_weekday.txt))
<br>2.현재 시간에서 가까운 셔틀 시간을 찾는 [timecheck.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/8bfaa5e16011b286aebc7e6080be0b19bfaddc4d) 코드 완성
<br>3.timecheck.py에서 셔틀 시간표 파일을 불러오는데 에러 발생 및 해결([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/3))
<br>4.timecheck.py에서 주말에 셔틀을 탈 경우에 대한 [처리 추가](https://github.com/iopopoi/ERICA_road_shuttle/commit/90d6c9cd39b9b69e12668a1b63f03ac01b8ca2e9)
<br>5.[GUI 스크린 관리 클래스](https://github.com/iopopoi/ERICA_road_shuttle/commit/0fa70bfa228eedab7accc7c07956a7fa089c63d3) 생성
<br>6.분을 00:00 형식으로 바꿔주는 [minute2time.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/8b1d240618ca9a1e500df49e4c94e79874b528aa)함수 추가
<br>7. 00:01분의 경우 0:1로 리턴하는 버그 발견 및 해결([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/4))

**<br>2019.11.18**
<br>1.shuttle_select.py(timecheck.py)에서 오늘 탈 수 있는 셔틀이 없는 경우 에러 발생([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/5)) 
<br>2.셔틀 시간표 정리
<br>      - [shuttlecok_to_dom_weekday.txt](https://github.com/iopopoi/ERICA_road_shuttle/commit/4296c7a16c603e5e3b597fe649a2555b69b2d6bf)
<br>      - [shuttlecok_to_dom_weekend.txt](https://github.com/iopopoi/ERICA_road_shuttle/commit/4296c7a16c603e5e3b597fe649a2555b69b2d6bf)
<br>      - [shuttlecok_to_subwaystation_weekend.txt](https://github.com/iopopoi/ERICA_road_shuttle/commit/bb2384c0ba51ba68d6cc79b207c0dbf3b1acb120)

**<br>2019.11.19**
<br>1. 몇 시간, 몇 분, 몇 일 뒤의 날짜 및 시간을 리턴해주는 deltatime함수 생성
<br>2. 날짜, 시간, 분을 받아서 지정된 날짜 형식의 데이터를 만들어주는 make_time함수 생성 
<br>3.시간 관련 함수 통합하여 모듈 생성 
<br>      -  [Date.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/0bbf1df13bfbd96e11009e051447db78c0d641a0) : now + deltaminute + deltahour + deltaday + deltaTime + IsWeekend + Tominute + make_time
<br>      -  [shuttle_select.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/83830d8967033089f13c0ad99ccbcb6f2378374d): Find_txt_path + shuttle_select
<br>4.셔틀 시간표 추가 및 정리
<br>      -  [dom_to_shuttlecok_weekday.txt](https://github.com/iopopoi/ERICA_road_shuttle/commit/fbc16140670be24de963cf59b62831f8c3fc19b4)
<br>      -  [dom_to_shuttlecok_weekend.txt](https://github.com/iopopoi/ERICA_road_shuttle/commit/fbc16140670be24de963cf59b62831f8c3fc19b4)

**<br>2019.11.20**
<br>1.[shutle_select 함수 수정]( https://github.com/iopopoi/ERICA_road_shuttle/commit/3a51dea33712b503f0aa23608be4130759582514) (당일 셔틀이 모두 떠났을 경우 다음날 셔틀시간표를 탐색)
<br>2.[main.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/6217a22a74c767f9967c82171d55b7329072193c) 파일 생성 및 입력 코드 완성
<br>3.셔틀 시간표 주말, 평일 분류하여 [텍스트 파일 경로 찾는 코드](https://github.com/iopopoi/ERICA_road_shuttle/commit/669e90fb45bb45edf4822db42062a42851c4c47a) 간소화

**<br>2019.11.22**
<br>1.개발환경 윈도우에서 wsl로 변경
<br>2.vscode와 wsl연동
<br>3.[캠퍼스 지도](https://github.com/iopopoi/ERICA_road_shuttle/commit/a356160a711024f0e261c3a28da56adc1a2ccade?short_path=89ad597#diff-89ad5975837f10809553e6e7b9094fce) 업로드

**<br>2019.11.26**
<br>1.캠퍼스 이미지에 건물 및 지름길 포함 교차점 표시한 [이미지](https://github.com/iopopoi/ERICA_road_shuttle/commit/8de01a51cb12931cad91fdb06ee774ee918ea6d7?short_path=661a6f2#diff-661a6f2edb84249dc6856663b902aa03) 업로드
<br>2.이미지를 이용한 GUI의 한계로 인해 지도를 화면에 띄울 수 있는 다른 방법 조사

**<br>2019.11.29**
<br>1.각 인접한 경로의 도보시간 이미지에 추가하여 [업로드](https://github.com/iopopoi/ERICA_road_shuttle/commit/2cf5e16baa6ab95bdfeba9588b5f1395d9d0bd26?short_path=c136c79#diff-c136c79a3edc814df2d56be088f75cf1)
<br>2.도보시간 파이썬 리스트에 저장하여 [업로드](https://github.com/iopopoi/ERICA_road_shuttle/commit/1bcd08c20c040bfd6b60d2d5698baad7f5ebeaad)
<br>3.이미지 대신 위도와 경도를 기준으로 서버에서 지도를 불러올 수 있는 folium 모듈, 아나콘다, 주피터 노트북 설치

**<br>2019.11.30**
<br>1.변경된 GUI개발 계획 정리한 문서 [업로드](https://github.com/iopopoi/ERICA_road_shuttle/commit/a7c0d336f189afe451c719dd8787eca05fc78696)
<br>2.건물의 위도와 경도 데이터 수집하여 파이썬 딕셔너리에 [저장](https://github.com/iopopoi/ERICA_road_shuttle/commit/de3c7dfee5646eaeb7d9577c9359d793967036fc)
<br>3.folium 모듈의 기능 [테스트](https://github.com/iopopoi/ERICA_road_shuttle/commit/3688fc993a8adcb5d34c71c8d67850f489259df5)

**<br>2019.12.02**
<br>1. folium 모듈로 불러온 맵을 저장한 html 페이지를 PyQt5로 열때, QtWebEngineProcess.exe를 찾을 수 없다는 오류 발생<[issue](https://github.com/iopopoi/ERICA_road_shuttle/issues/9)> 
<br>2. PyQt5를 대체할 방법을 조사. folium 모듈의 plugin 중 Search 모듈 발견
<br>3. folium Search 모듈로 캠퍼스 내 건물들의 위치를 검색할 수 있는 검색창 구현[<commit 보기>](https://github.com/iopopoi/ERICA_road_shuttle/commit/21942c35c5eea2d3f0ea30bb54ae38934d8f5a06) 

**<br>2019.12.03**
<br>1. [folium_search_spot.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/21942c35c5eea2d3f0ea30bb54ae38934d8f5a06)에 장소 검색 기능 추가

**<br>2019.12.04**
<br>1. folium 모듈의 맵에 [마커 팝업](https://github.com/iopopoi/ERICA_road_shuttle/commit/d6fe1d0b906f15530f826ee35c43bf360446a960) 기능 추가]
<br>2.다익스트라를 이용한 [최단 거리 탐색기능](https://github.com/iopopoi/ERICA_road_shuttle/commit/c43e967ed36d08b28b83b1191b828231f2692dba)추가

**<br>2019.12.06**
<br>1.Dijkstra.py의 최단 거리 탐색에 [셔틀이동](https://github.com/iopopoi/ERICA_road_shuttle/commit/75c2a2c82752fd88c884e6adff1c369c85edb6d5) 추가

**<br>2019.12.07**
<br>1.GUI 구현 모듈 변경(PyQt5 -> [tkinter](https://github.com/iopopoi/ERICA_road_shuttle/commit/0a41649f292f00e48437005de567e1a4ab2bb717))
<br>2.[셔틀 이동 경로](https://github.com/iopopoi/ERICA_road_shuttle/commit/f1d28b27347435720a1e70b68c62162a622313ee) 추가
<br>3.지도에 [이동경로](https://github.com/iopopoi/ERICA_road_shuttle/commit/fdd26db0f49c933dd3a88167bf4a4c58307b131e)를 알려주는 기능 추가
<br>4.출,도착지[ 마커](https://github.com/iopopoi/ERICA_road_shuttle/commits/master?after=b21674a1e4eb47aede1babe3ae069faf8f1e8839+34) 추가

**<br>2019.12.08**
<br>1.[GUI](https://github.com/iopopoi/ERICA_road_shuttle/commit/2b4d423bf0b367575ca70eff06a806dd6373607c)창 생성
<br>2.GUI에서 [웹페이지](https://github.com/iopopoi/ERICA_road_shuttle/commit/bc2b3b8fd5e153540e21549a53d45bea770a0515)를 띄울 수 있도록 수정

**<br>2019.12.11**
<br>1.출,도착지 선택 [콤보박스](https://github.com/iopopoi/ERICA_road_shuttle/commit/43a9db9f7c7928ba1c510e42dbdbfa0e5df07ed0) 추가
<br>2.[셔틀 시간표](https://github.com/iopopoi/ERICA_road_shuttle/commit/5fe5598397b4f20f4108e19d0c7874ee183a3bea) 추가

**<br>2019.12.12**
<br>1.[경로확인버튼](https://github.com/iopopoi/ERICA_road_shuttle/commit/8fa42b6874617caa56b924374a69544eed658420)추가

**<br>2019.12.13**
<br>1.경로 표시 방법 변경 ( [실선->점선](https://github.com/iopopoi/ERICA_road_shuttle/commit/2e8e5861d540776d36a6bf9e29c28dffa67a9942) )

**<br>2019.12.14**
<br>1.[건물 정보추가](https://github.com/iopopoi/ERICA_road_shuttle/commit/5a43263fc60fe52eafc9e0cbc82bad148d922750)
<br>2.지도의 처음 [로딩 위치 변경](https://github.com/iopopoi/ERICA_road_shuttle/commit/3e30c4b4fa34e7b0cd77f2e2f851a8b02614b08a)

**<br>2019.12.20**
<br>1.[셔틀이동 경로 추가](https://github.com/iopopoi/ERICA_road_shuttle/commit/59695c6324b0457b8bf8741e493f0c8783afaaee)
<br>2.[README.md](https://github.com/iopopoi/ERICA_road_shuttle/commit/b21674a1e4eb47aede1babe3ae069faf8f1e8839) 수정