# How do you want to fail today?

**How to handle Teradata DEADLOCK/TIMEOUT/Transaction Aborted handling in your software application.**

* .Net Core 3.1 LTS
* Teradata 16.20 Express
* Teradata .Net Drivers 17.10

According to https://docs.teradata.com/r/Teradata-Database-SQL-Request-and-Transaction-Processing/June-2017/Transaction-Processing/Minimizing-Deadlock Teradata documentation, if such nasty error occurs then developer have to handle them in source code respectfully.

![Teradata (C) documentation](https://1click.lv/github/TeradataDeadlock/i1.jpg)
 
Not following this instruction might cause early and unnecessary failure.


Make sure that your home Teradata Express DBMS Server is accessible from your personal development environment. We going to use new Database “DEV” and very simple table “STORAGE1”.

![Teradata DBMS is running](https://1click.lv/github/TeradataDeadlock/i2.jpg)
 
Inside your application we are simultaneously running few threads with DML SQL statements pointed to the same table DEV.STORAGE1
 
![Running three threads](https://1click.lv/github/TeradataDeadlock/i3.jpg)

Here is our master function for bulletproof execution of SQL statement:

![Master of disaster](https://1click.lv/github/TeradataDeadlock/i4.jpg)
 
aThreadId – just for debug purpose. 
aRunInTransaction – as you could see we do not close transaction if it was opened. Again, this PoC to demonstrate possibility of proper error handling. Without closing transaction we just able to play more different failure scenarios.
Mostly errors occur during running the command TdCommand.ExecuteReader, TdCommand.ExecuteNonQuery & etc and we have to handle this error respectfully.
 
So, on top level of our bulletproof error handling we have error catching and decision making about how we should deal with this specific error, based on Error Code, should we Retry, as says in Teradata Documentation, or should we fail? We do not need to Retry for sure, if meaning of error is that: User Id is incorrect, or, server name is wrong, or, SQL statement itself is incorrect. But we have to Retry on DeadLock, Timeout, DeadLock Timeout, Transaction Abort(?), and Connection Timeout.
 
![Top level error handling](https://1click.lv/github/TeradataDeadlock/i5.jpg)

As before aThreadId – just for debug purpose.  


Finally, on low level we are handling error on such way. NOTE: A lot of illustrative output for debug purposes and they must be excluded from production release, as well as that count of maximum attempt must be variable:

![Low level error handling](https://1click.lv/github/TeradataDeadlock/i6.jpg)

As usually aThreadId – just for debug purpose.  
Here is result:
Success on 3rd attempt (3 threads):
 
![Sample](https://1click.lv/github/TeradataDeadlock/i7.jpg)
 
Lock everything and raise error as usual after 3rd failed attempt:
 
![Sample](https://1click.lv/github/TeradataDeadlock/i8.jpg)
 
Samples of successful error handling:

![Sample](https://1click.lv/github/TeradataDeadlock/i9.jpg)
  
Success on 3rd attempt (3 threads):

![Sample](https://1click.lv/github/TeradataDeadlock/i10.jpg)

## DEAD LOCK Handling 

![Sample with DEAD LOCK](https://1click.lv/github/TeradataDeadlock/i11.jpg)

Bottom line: Instead of failing immediately sometimes we have to retry :)

Code on Java are very familiar but because of the drivers and platform specific, DBMS Error Code and their handling will be a little bit different, however all main principles and logic are still the same.

Source code (C#) available on https://github.com/KohrAhr/TeradataDeAdLock
