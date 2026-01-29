create table department(dno int,dname varchar(50) NOT NULL UNIQUE,location varchar(50) DEFAULT "Main Block",constraint department_dno_pkey primary key(dno));

create table employee(empno int,name varchar(50) NOT NULL,gender char(1),salary DECIMAL(7,2),email varchar(100),dno int,constraint employee_empno_pkey primary key(empno),constraint employee_salary_check CHECK(salary>0),constraint employee_email_unique UNIQUE(email));


QUESTIONS

alter table employee add phone char(10);
alter table employee modify column name char(100);
alter table employee add constraint employee_phone_unique UNIQUE(phone);
alter table employee add constraint employee_salary_check CHECK(salary>=10000);
alter table employee drop email;
alter table employee add constraint employee_name_phone_unique UNIQUE(name,phone);
alter table employee rename column name to ename;
alter table department rename to dept;
