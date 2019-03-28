# 2016020946 김상훈 과제 보고서 - *shell* 
*2019/03/28 김상훈 작성*
<br /><br />
### 실행 환경 <br />
###### (Ubuntu 5.4.0-6ubuntu1~16.04.11) - gcc version 5.4.0 20160609
###### macOS Mojave 10.14.2(18C54) - Apple LLVM version 10.0.0 (clang-1000.10.44.4) (C++ 4.2.1)
<br />
### 함수 설명 <br />
###### int split_save(char* what,char* how, char* where[]) 
what을 받아 how로 잘라 where에 저장하는 함수<br />
return 값으로 원본 문자열에 포함된 세미콜론의 갯수를 준다.<br />
세미콜론이 없을 경우 -1을 리턴한다.

###### int lineex(char input[],int k)
input을 한 줄씩 받아 라인 단위로 실행시켜 주는 함수. <br />
k는 모드 옵션으로, interactive 모드와 batch 모드가 달라, 이를 판별하기 위한 인자이다.<br />
return 값으로 정수를 주는데, 정상 실행시 1, quit 입력 감지시 100을 return한다.
<br />
<br />
### 실행 구조 <br />
###### 간략한 플로우 차트
![](https://hconnect.hanyang.ac.kr/2019_ELE3021_12309/2019_ELE3021_2016020946/uploads/5d637513d1042966f8d01e1037c06849/스크린샷_2019-03-28_오후_10.15.54.png)
<br />
<br />
### 실행 화면 <br />
###### macOS Mojave 10.14.2(18C54) 구동
Interactive 모드
![](https://hconnect.hanyang.ac.kr/2019_ELE3021_12309/2019_ELE3021_2016020946/uploads/ccb36b0fc0bf096b9c9d1a9d37aa8e29/스크린샷_2019-03-28_오후_10.22.22.png)
Batch 모드
![](https://hconnect.hanyang.ac.kr/2019_ELE3021_12309/2019_ELE3021_2016020946/uploads/43cb443ec117f5e5ebfb61610d692b17/스크린샷_2019-03-28_오후_10.24.24.png)