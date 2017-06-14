# Simple Tetris

## Pygame으로 Tetris 만들기


<img src="http://i64.tinypic.com/amphq8.png" height = "400" width = "200">
<br></br><br></br><br></br><br></br>

> ### 메뉴얼 :<br></br>
> - 방향키 UP : 블럭을 회전한다.<br></br>
> - 방향키 Left : 블럭을 왼쪽으로 한칸 이동한다.<br></br>
> - 방향키 Right : 블럭을 오른쪽으로 한칸 이동한다.<br></br>
> - 방향키 Down : 블럭의 떨어지는 속도를 높인다.<br></br>
> - SPACE BAR : 블럭이 바로 끝까지 떨어지도록 한다.<br></br>
<br></br><br></br>
> ### 추가 구현된 기능 : <br></br>
> - X<br></br>
<br></br><br></br>
> ### 알고리즘(함수) 소개 : <br></br>
<br></br>
> > #### 기본 설계 : <br></br>
> > - row를 20, column을 10으로 2차원 배열 - area 을 만들고, 이 배열 크기를 토대로 스크린을 작성한다.
> > - 테트리스 블럭은 미리 배열을 통하여 정리하며, 회전의 편의를 위하여 회전된 블럭또한 같이 저장한다.
> > - area 의 값에 1이 찬 곳에 사각형을 그려 테트리스 블럭을 시각적으로 나타낸다.
> > - speed와 speed_up을 두어, 빠르게 내려가기와 속도 조절을 쉽게 만든다.

RowEnd : 블럭의 번호와 형태를 받아 블럭을 담은 2차원 배열의 row 끝값을 리턴한다.<br></br>
ColEnd : 블럭의 번호와 형태를 받아 블럭을 담은 2차원 배열의 col 끝값을 리턴한다.<br></br>
DrawBlock : 
    
