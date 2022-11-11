Welcome to the Teradata DeAdLock Handler wiki!

How to handle Teradata DEADLOCK/TIMEOUT/Transaction Aborted handling in your software application.

// .Net Core 3.1 LTS
// Teradata 16.20 Express
// Teradata .Net Drivers 17.10

According to https://docs.teradata.com/r/Teradata-Database-SQL-Request-and-Transaction-Processing/June-2017/Transaction-Processing/Minimizing-Deadlock Teradata documentation, if such nasty error occurs then developer have to handle them in source code respectfully.
 
Not following this instruction might cause early and unnecessary failure.







Make sure that your home Nuclear Reactor Teradata Express DBMS Server is accessible from planet Pluto your personal development environment. We going to use new Database “DEV” and very simple table “STORAGE1”.
 

 
Inside out application we are simultaneously running few threads with DML SQL statements pointed to the same table DEV.STORAGE1
 


 
Here is our master function for bulletproof execution of SQL statement:
 
aThreadId – just for debug purpose. 
aRunInTransaction – as you could see we do not close transaction if it was opened. Again, this PoC to demonstrate possibility of proper error handling. Without closing transaction we just able to play more different failure scenarios.
Mostly errors occur during running the command TdCommand.ExecuteReader, TdCommand.ExecuteNonQuery & etc and we have to handle this error respectfully.
 
So, on top level of our bulletproof error handling we have error catching and decision making about how we should deal with this specific error, based on Error Code, should we Retry, as says in Teradata Documentation, or should we fail? We do not need to Retry for sure, if meaning of error is that: User Id is incorrect, or, server name is wrong, or, SQL statement itself is incorrect. But we have to Retry on DeadLock, Timeout, DeadLock Timeout, Transaction Abort(?), and Connection Timeout.
 
As before aThreadId – just for debug purpose.  
Finally, on low level we are handling error on such way. NOTE: A lot of illustrative output for debug purposes and they must be excluded from production release, as well as that count of maximum attempt must be variable:
 
As usually aThreadId – just for debug purpose.  
Here is result:
Success on 3rd attempt (3 threads):
 

 
Lock everything and raise error as usual after 3rd failed attempt:
 

 
Samples of successful error handling:
 
 
  
Success on 3rd attempt (3 threads):
 

 
Bottom line: Instead of failing immediately sometimes, we have to retry 
Code on Java are very familiar but because of the drivers and platform specific, DBMS Error Code and their handling will be a little bit different, but all main principles and logic are the same.

Source code (C#) available on https://github.com/KohrAhr/TeradataDeAdLock

