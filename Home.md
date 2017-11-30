Welcome to the Hibernate5Example wiki!

## Introduction

  This is a Hibernate 5 Maven project based on http://o7planning.org/en/10201/java-hibernate-tutorial-for-beginners. 

  WildFly package comes with a lightweight database, H2 database, so for convenience I modified the project to use H2. So pom.xml and hibernate.cfg.xml was modified accordingly. Oracle, MySQL and SQL Server connection settings were also included for future use.

  It mainly use annotation for Entity beans.For a brief tutorial of relation mapping: 
  https://www.javacodegeeks.com/2015/03/hibernate-tutorial.html

  The examples covers many ways to query data from Hibernate using HQL. Create Query Object using HQL, create Query Object w/ params using HQL, query a few columns (instead of whole row) using HQL, query a few columns using HQL and JavaBean.

  It also covers 1) transient to persistent using save(), saveOrUpdate(), persist() and merge(). 2) Persistent to detached w/ evict() and clear(); 3) detached to persistent state using update(), saveOrUpdate(), merge(), refresh() and lock().

  A good explanation of the purpose and use case of some of the above methods can be found: http://www.baeldung.com/hibernate-save-persist-update-merge-saveorupdate 

## Requirements:
  * JDK 8
  * Hibernate 5.2.2.Final
  * WildFly 10.1.0.Final and H2 1.3.173
  * Maven 3.5.2
  * Eclipse Oxygen Release 4.7.0

## Steps:

  1. prepare database: 
     1.1 find the h2 jar in WildFly 10 package (wildfly-x.x.x.Final/modules/.../com/h2database/h2/main/), double click it 
         to start the db. 
     1.2 populate database with data.
       notes: H2 does not have to_date function, but parsedatetime function, use the following query to insert employee 
         data:       for oracle, MySQL and SQL Server, see http://o7planning.org/en/10117/sample-database
       employee table:
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7839, 'KING', 'E7839', PARSEDATETIME('17-11-1981', 'dd-MM-yyyy'), 'PRESIDENT', 5000, 10, null); 
        
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7566, 'JONES', 'E7566', PARSEDATETIME('02-04-1981', 'dd-MM-yyyy'), 'MANAGER', 2975, 20, 7839);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7902, 'FORD', 'E7902', PARSEDATETIME('03-12-1981', 'dd-MM-yyyy'), 'ANALYST', 3000, 20, 7566);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7369, 'SMITH', 'E7369', PARSEDATETIME('17-12-1980', 'dd-MM-yyyy'), 'CLERK', 800, 20, 7902);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7698, 'BLAKE', 'E7698', PARSEDATETIME('01-05-1981', 'dd-MM-yyyy'), 'MANAGER', 2850, 30, 7839);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7499, 'ALLEN', 'E7499', PARSEDATETIME('20-02-1981', 'dd-MM-yyyy'), 'SALESMAN', 1600, 30, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7521, 'WARD', 'E7521', PARSEDATETIME('22-02-1981', 'dd-MM-yyyy'), 'SALESMAN', 1250, 30, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7654, 'MARTIN', 'E7654', PARSEDATETIME('28-09-1981', 'dd-MM-yyyy'), 'SALESMAN', 1250, 30, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7782, 'CLARK', 'E7782', PARSEDATETIME('09-06-1981', 'dd-MM-yyyy'), 'MANAGER', 2450, 30, 7839);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7788, 'SCOTT', 'E7788', PARSEDATETIME('19-04-1987', 'dd-MM-yyyy'), 'ANALYST', 3000, 20, 7566);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7844, 'TURNER', 'E7844', PARSEDATETIME('08-09-1981', 'dd-MM-yyyy'), 'SALESMAN', 1500, 30, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7876, 'ADAMS', 'E7876', PARSEDATETIME('23-05-1987', 'dd-MM-yyyy'), 'CLERK', 1100, 20, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7900, 'ADAMS', 'E7900', PARSEDATETIME('03-12-1981', 'dd-MM-yyyy'), 'CLERK', 950, 30, 7698);
          
        insert into Employee (EMP_ID, EMP_NAME, EMP_NO, HIRE_DATE, JOB, SALARY, DEPT_ID, MNG_ID)
        values (7934, 'MILLER', 'E7934', PARSEDATETIME('23-01-1982', 'dd-MM-yyyy'), 'CLERK', 1300, 10, 7698);
      department table:
        insert into Department (DEPT_ID, DEPT_NAME, DEPT_NO, LOCATION)
        values (10, 'ACCOUNTING', 'D10', 'NEW YORK');
          
        insert into Department (DEPT_ID, DEPT_NAME, DEPT_NO, LOCATION)
        values (20, 'RESEARCH', 'D20', 'DALLAS');
          
        insert into Department (DEPT_ID, DEPT_NAME, DEPT_NO, LOCATION)
        values (30, 'SALES', 'D30', 'CHICAGO');
          
        insert into Department (DEPT_ID, DEPT_NAME, DEPT_NO, LOCATION)
        values (40, 'OPERATIONS', 'D40', 'BOSTON');
      salary_grade table
        insert into Salary_Grade (GRADE, HIGH_SALARY, LOW_SALARY)
        values (1, 9999, 3001);
      
      * for embedded/in-memoery mode, the database was populated in main program. Ended up using embeded/file mode, so
      change       <!-- property name="connection.url">jdbc:h2:mem:test</property-->
      to           <property name="connection.url">jdbc:h2:~/test;AUTOCOMMIT=OFF</property>
      * note connection can block after program run. need to use server mode for serious usage.

    2. create maven project, modify pom.xml. for oracle see  https://blogs.oracle.com/dev2dev/get-oracle-jdbc-drivers-and-ucp-from-oracle-maven-repository-without-ides
       https://docs.oracle.com/middleware/1213/core/MAVEN/config_maven_repo.htm#MAVEN9012
    3. create java classes
    4. configure hibernate. 
     
    5. To run the program,  right click on QueryObjectDemo, run as -> configuration -> project: Hibernate5Example, 
          Main 'class': com.java.hibernate.Hibernate5Example.query.QueryObjectDemo, then click run. 
    Note1:  Unique result -> partially works. department getEmployees() return 0 employees in unique result demo in mem 
           mode, -> * file mode solves the problem. 
    Note2:  if errors because of "locked by another process...", open task manager and kill the javaw.exe process. 
      ==> or better off, call HibernateUtils.shutdown() at the end of main() to close db connection.
