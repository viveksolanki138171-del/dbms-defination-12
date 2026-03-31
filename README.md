Definition 12: (2)
--Write a PL/SQL block that uses a cursor attribute %ISOPEN and
%NOTFOUND to raise the basic salary of employees of department
number 20 by 5% and also display the appropriate message based on
the existence to the record in the EMP table. Whenever any such raise is
given to the employees, a record for the same is maintained in the
emp_update table. (Perform using both Implicit and Explicit Cursor)
(explicit cursor)

set serveroutput on
declare
cursor c1 is
select basicsal from emp where deptno = 20 for update;
v_sal emp.basicsal%type;
begin
open c1;
if c1%ISOPEN then
dbms_output.put_line('cursor open');
end if;
loop
fetch c1 into v_sal;
exit when c1%NOTFOUND;
update emp set basicsal = basicsal + (basicsal * 0.05) where current of c1;
end loop;
dbms_output.put_line('total updated records: ' || c1%ROWCOUNT);
close c1;
end;
/
