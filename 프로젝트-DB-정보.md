현재 프로젝트에서 사용하는 DB 정보<br/>
데이터베이스 이름 >><br/>
project<br/>

nodejs 연동 사용자 이름 >><br/>
id: nodejs<br/>
pw: 00000000<br/>
<pre><code>//사용자 생성을 위한 쿼리 (Debian 계열 Linux 서버에 설치되는 MySQL 기준):
CREATE USER 'nodejs'@'localhost' identified by '00000000';
GRANT ALL PRIVILEGES ON project.* TO 'nodejs'@'localhost'</code></pre>

테이블 목록 >><br/>
member - 회원정보<br/>
message - 쪽지 수발신<br/>
page - Journal 페이지 정보<br/>
photo - 사진 및 동영상 정보<br/>
subscribe - 구독 정보<br/>

테이블 내용 (member) >><br/>
(컬럼명 - 자료형 - 옵션 - 설명)<br/>
* member_id - varchar(20) - Primary Key, Not Null - 회원 id
* member_pw - varchar(20) - Not Null - 회원 비밀번호
* member_name - varchar(20) - Not Null - 회원 실명
* member_nick - varchar(20) - Unique - 회원 닉네임
* member_email - varchar(50) - Not Null - 회원 이메일 주소
* member_phone - varchar(12) - Not Null - 회원 전화번호
* member_img - varchar(100) - 없음 - 회원 프로필 사진 경로 (상대 경로, 사진파일은 서버에 저장)
* member_msg - varchar(100) - 없음 - 회원 개인메시지

테이블 내용 (message) >><br/>
(컬럼명 - 자료형 - 옵션 - 설명)<br/>
* num - int(11) - Primary Key, Not Null, auto-increment - 쪽지 고유번호
* s_nick - varchar(20) - Not Null - 발신자 닉네임
* r_nick - varchar(20) - Not Null - 수신자 닉네임
* isRead - varchar(10) - 없음 - 쪽지 읽음 여부
* date - datetime - 없음 - 발신 일자
* contents - varchar(800) - Not Null - 쪽지 내용

테이블 내용 (page) >><br/>
(컬럼명 - 자료형 - 옵션 - 설명)<br/>
* num - int(11) - Primary Key, Not Null - 페이지 번호
* member_id - varchar(20) - Primary Key, Not Null - 저널을 소유한 회원의 id
* music - varchar(40) - 없음 - 저널을 소유한 회원이 설정한 bgm (향후 기능추가를 위한 여유설계 - ver 1.0.0 에서는 사용되지 않음)
* date - datetime - 없음 - 저널 작성 일자
* title - varchar(20) - Not Null - 저널 제목

테이블 내용 (photo) >><br/>
(컬럼명 - 자료형 - 옵션 - 설명)<br/>
* type - varchar(10) - Not Null - 컨텐츠 종류 (사진, 동영상, 텍스트)
* photo_name - varchar(40) - Primary Key, Not Null - 컨텐츠 제목
* contents - varchar(1000) - 없음 - 컨텐츠 내용
* member_id - varchar(20) - Primary Key, Not Null - 회원 id
* room_num - int(11) - Not Null - 컨텐츠가 표시될 저널 페이지 번호
* x_pos - int(11) - 없음 - 컨텐츠가 표시될 x좌표(px)
* y_pos - int(11) - 없음 - 컨텐츠가 표시될 y좌표(px)
* date - datetime - 없음 - 컨텐츠 업로드 일자
* width - varchar(10) - 없음 - 컨텐츠 가로 길이(px)
* height - varchar(10) - 없음 - 컨텐츠 세로 길이(px)
* cnt - int(11) - 없음 - 컨텐츠 조회수

테이블 내용 (subscribe) >><br/>
(컬럼명 - 자료형 - 옵션 - 설명)<br/>
* s_id - varchar(20) - Primary Key, Not Null - 본인 회원 id
* r_id - varchar(20) - Primary Key, Not Null - 구독할 회원 id
* r_nick - varchar(20) - Not Null - 구독할 회원 닉네임

<pre><code>//생성을 위한 쿼리 (Debian 계열 Linux 서버에 설치되는 MySQL 기준):
drop database project;
create database project;
use project

set global time_zone = 'Asia/Seoul';
set time_zone = 'Asia/Seoul';

create table member (
member_id varchar(20) not null,
member_pw varchar(20) not null,
member_name varchar(20) not null,
member_nick varchar(20) not null,
member_email varchar(50) not null,
member_phone varchar(12) not null,
member_img varchar(100),
member_msg varchar(100),
primary key(member_id));

ALTER TABLE member convert to charset utf8;
ALTER TABLE member MODIFY COLUMN member_nick varchar(20) UNIQUE;

create table message (
num int AUTO_INCREMENT,
s_nick varchar(20) not null,
r_nick varchar(20) not null,
isRead varchar(10) DEFAULT 'n',
date datetime default current_timestamp,
contents varchar(800) not null,
primary key(num),
foreign key(s_nick) references member(member_nick) on delete cascade on update cascade,
foreign key(r_nick) references member(member_nick) on delete cascade on update cascade
) default character set utf8 collate utf8_general_ci;

create table subscribe (
s_id varchar(20) not null,
r_id varchar(20) not null,
r_nick varchar(20) not null,
primary key(s_id, r_id),
foreign key(s_id) references member(member_id) on delete cascade on update cascade,
foreign key(r_id) references member(member_id) on delete cascade on update cascade,
foreign key(r_nick) references member(member_nick) on delete cascade on update cascade
) default character set utf8 collate utf8_general_ci;

create table photo (
type varchar(10) not null,
photo_name varchar(40) not null,
contents varchar(1000),
member_id varchar(20) not null,
room_num int not null,
x_pos int default 0,
y_pos int default 200,
date datetime default current_timestamp,
width varchar(10),
height varchar(10),
cnt int default 0,
primary key(photo_name, member_id),
foreign key(member_id) references member(member_id) on delete cascade on update cascade
) default character set utf8 collate utf8_general_ci;

create table page (
num int not null,
member_id varchar(20) not null,
music varchar(40),
date datetime default current_timestamp,
title varchar(20) not null,
primary key(num, member_id),
foreign key(member_id) references member(member_id) on delete cascade on update cascade
) default character set utf8 collate utf8_general_ci;</code></pre>
