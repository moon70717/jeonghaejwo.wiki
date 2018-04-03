1. review페이지 구현필요<br>
2. ~~파일 업로드 경로 aws용으로 지정 필요(aws업로드 전까지 해결필요)~~ 해결<br>
3. 파일 업로드 경로를 따로 지정할수있는 관리자용 페이지 제작필요(여유나면)

--구현되어야 되는 페이지
1. 길안내
2. 리뷰
3. 로그인
4. 관리자용 페이지(여유나면)



```
select re.code, avg(re.point), api.placename from recommendation as re, apidata as api 
where re.code=api.code
group by re.code order by re.point desc;
```
```
select us.userName, us.ImageURL, us.Email from user us
where us.userId=#{userId}
;

select * from user_plan
where userId = #{userId}
;

select * from history hi
left join apidata ap on ap.code = hi.code
where hi.userId=#{userId}
;

desc apidata;

desc user_plan;


select re.code code, avg(re.point) avg, count(re.point) count , api.placename, api.img, api.tel, api.addr from recommendation as re, apidata as api 
	where 	re.code=api.code
	group by re.code order by re.point desc;

select * from user
```