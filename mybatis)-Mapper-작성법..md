추가중...

<br/>

select : tag : select<br/>
insert : tag : insert<br/>
delete : tag : delete<br/>
update : tag : update<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
id = "";<br/>
각 SQL문을 구분하는 용도, 고유한 값을 가져야함.<br/>
<br/>
<br/>
resultType = "";<br/>
select 문 실행결과를 담는 객체.<br/>
패키지 이름을 포함한 전체 Class 명을 지정하거나 객체의 alias를 지정하여 사용할 수 있음.<br/>
alias 는 MyBatis의 설정 파일에서 설정함.<br/>
<br/>
MyBatis는 SELECT 결과를 저장하기 위해 resultType에 지정된 class의 인스턴스를 생성.<br/>
그 후 각 column에 대응하는 setter를 호출.<br/>
column에 대응하는 setter가 존재하지 안흔 경우 해당 cloumn의 값은 객체에 저장되지 않게 됨.<br/>
<br/>
<br/>
paameterType 속성.
자바에서 String 값이 들어올거란걸 인지시켜주고, 쿼리에서 자바에서 보낸 #{요거}를 사용한다.<br/>
<br/>
<br/>
SqlSession : 개발자가 작성한 SQL문을 호출해주는 기능을 해준다고 생각하면 된다.<br/><br/>
SqlSessionFactoryBuilder : MyBatis 설정 파일을 바탕으로 SqlSessionFactory를 생성한다.<br/>
SqlSessionFactory : SqlSession을 생성한다.<br/>
SqlSession : 핵심적인 역할을 하는 클래스로서 SQL 실행이다 트랙잭션 관리를 실행한다. SqlSession 오브젝트는 Thread-Safe 하지 않으므로 thread마다 필요에 따라 생성한다.<br/>
Mapping 파일(user.xml) : SQL문과 OR Mapping을 설정한다.<br/>