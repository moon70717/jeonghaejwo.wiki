1. review페이지 구현필요<br>
2. ~~파일 업로드 경로 aws용으로 지정 필요(aws업로드 전까지 해결필요)~~ 해결<br>
3. 파일 업로드 경로를 따로 지정할수있는 관리자용 페이지 제작필요(여유나면)

--구현되어야 되는 페이지
1. 길안내
2. 리뷰
3. 로그인
4. 관리자용 페이지(여유나면)



```
select * from recommendation;


select code, avg(point) from recommendation
group by code order by point asc;


select l.code, avg(r.avgPoint)
from recommendation l
inner join (
  select 
   code, avg(point) as avgPoint 
  from recommendation 
  group by code
) r
  on l.code = r.code
order by point asc
```
