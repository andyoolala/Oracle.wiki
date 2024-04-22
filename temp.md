--gen_planBysqlid.sql
set linesize 100;
select * from table(dbms_xplan.display_cursor('&1',&2));
