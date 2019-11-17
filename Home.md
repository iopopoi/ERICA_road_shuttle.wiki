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
<br>2.평가 기준 및 주제 구상 문서 업데이트
<br>3[주말 판단 함수](https://github.com/iopopoi/ERICA_road_shuttle/commit/1035c15d1de7101eb9cc9eec58b1ed0d359bde48), [시간->분 환산 함수](https://github.com/iopopoi/ERICA_road_shuttle/commit/3227028924fcc5890df8d65fafb73493abd1ac66) 업데이트
<br>4.PyQt5 패키지 설치

**<br>2019.11.13**
<br>1.한글깨짐오류 발생 및 해결([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/2))
<br>2.[project문서](https://github.com/iopopoi/ERICA_road_shuttle/blob/5ed63ce6c524c3a72b59cda29065baa400165f34/doc/project.txt) 작성(프로젝트 내용 및 개발 계획 정리)
<br>3.블로그 페이지 개설 ( [Step to Accept;](https://step2a.tistory.com/) )  

**<br>2019.11.17**
<br>1.셔틀 시간표 정리(shuttle.txt)
<br>2.현재 시간에서 가까운 셔틀 시간을 찾는 [timecheck.py](https://github.com/iopopoi/ERICA_road_shuttle/commit/8bfaa5e16011b286aebc7e6080be0b19bfaddc4d) 코드 완성
<br>3.timecheck.py에서 셔틀 시간표 파일을 불러오는데 에러 발생 및 해결([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/3))
<br>4.[GUI 스크린 관리 클래스](https://github.com/iopopoi/ERICA_road_shuttle/commit/0fa70bfa228eedab7accc7c07956a7fa089c63d3) 생성

**<br>2019.11.18**
<br>1.shuttle_select.py(timecheck.py)에서 오늘 탈 수 있는 셔틀이 없는 경우 에러 발생([issue기록](https://github.com/iopopoi/ERICA_road_shuttle/issues/5)) 