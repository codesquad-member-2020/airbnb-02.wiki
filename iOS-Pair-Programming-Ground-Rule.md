## 팀원

* [제이슨][jason]
* [하이디][heidi]

## Task 단위 개발

> [스프레드시트 링크][spreadsheet]

* TASK 목록을 작성하고, 하나의 태스크 단위로 이슈를 생성한다.
* 이슈 특성에 따라 의존성이 높은 구현사항일 경우 페어로 진행하고, 나머지는 각자 담당자를 정해서 진행한다.
* 페어 프로그래밍은 하루 2시간 한다.

## 스타일 가이드

* [StyleShare 스타일 가이드][swift-style-guide]를 따른다.

## 기타 규칙

* 페어를 해도 오후 6시 이전까지만 한다.
* 성능에 좋은 코드를 작성하려고 노력한다. ( 디자인 패턴을 해치지 않는 한에서 )
  * heap x, stack o
  * reference count x
  * dynamic dispatch x, static dispatch o

* SOLID를 지키려고 노력한다. ( 의존성을 떼어내려고 노력하자! )
* 메인 화면은 TDD 를 지킨다.


[jason]: https://github.com/ehgud0670
[heidi]: https://github.com/seizze
[spreadsheet]: https://docs.google.com/spreadsheets/d/1mEWSSgX4h4rGINgtG6D2y6Qk0B0QxjHbdrxlQimck3Y/edit#gid=1386834576
[swift-style-guide]: https://github.com/StyleShare/swift-style-guide
