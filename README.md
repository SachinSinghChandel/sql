# sql
create table customer1(
id int primary key auto_increment,
f_name varchar(20) not null,
l_name varchar(20) not null,
acc_type varchar(20) not null default 'saving'

);
insert into customer1(f_name,l_name)
values('sachin','singh'),
('ram','bhadur'),
('som','sung'),
('rohit','sharma'),
('viral ','kohli');
select * from customer1;
select concat_ws('_',f_name,l_name) as full_name from customer1; 
select substring(f_name,1,5) from customer1;
select reverse(f_name) from customer1;
select upper(f_name) from customer1;
select lower(f_name) from customer1;
select f_name,char_length(f_name) as length from customer1;
