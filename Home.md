# Java Strings and Immutability

# Background
Java strings are immutable - when we allocate a string that the reference point to an object on the heap. 
String are immutable and are allocated to the String pool
String abc  = “abc” not the same as String abc =  new String(abc);
It is possible for several String refences to point to the same heap reference value. When they are no longer being pointed at - what happens?? 
* In the old days, before Java 7, String data would build up in their String pool - and out of memory exception could happen.
* In Java 7 the String elements were moved to the heap - there is a distinct pool for the string objects, but this is Garbage collected.

In our test framework we have been using String and reallocated them new values (e.g. with replace) – the concern was that this might cause in very long running scenarios (e.g. where we leave the framework running as a monitoring tool us to run out of memory).

**This testing aimed to assess in Java 8, how much of problem this may be.**

Here is some theory discussion that someone has posted..
[string-vs-stringbuilder-vs-stringbuffer-in-java](https://stackabuse.com/string-vs-stringbuilder-vs-stringbuffer-in-java/)

This testing aligns with that theory, and proposes a migration for our test framework.

## Measuring Java Memory.
To look at the heap size - stack size

* java -XX:+PrintFlagsFinal -version | findstr /i "HeapSize ThreadStackSize"

We can measure the size fot he string using the following

* java -XX:+PrintFlagsFinal -version | findstr /i "String“


# Measuring things
Some of the ueful flags are
* -XX:+PrintFlagsFinal
* -XX:+PrintStringTableStatistics

There are some tools that part of the JDK -  see your bin folder
•	Jconsole
•	Java VisualVM

# Limitations in the study
It is assumed that the use of random number generated and the us a String array in arraylist is not distorting the results. 
The allocation of data did not cause an out of memory exception to occur and JVM and garbage collection continued.

# Possible Solutions
You can increase the size of the StringTableSize – use a large prime number ideally. If we want to increase the pool size in terms of buckets, we can use the StringTableSize JVM option:
* -XX:StringTableSize=16729
* Alternatively use StringBuilder and StringBuffer – (latter only if you need to be thread safe)
* Use of the .intern() method on the string to mark it ready for Garbage Collection

# Conclusions
The testing showed on Java 8, that the behaviour observed a difference between using String and String builder / string buffer. The approach repeatedly allocated strings from
* A relatively small set of strings (approx. 450) 
* or a large number of strings (suing large random strings)
Thus, at this stage, there is a desire to update DX CERES to replace allocated String with String Builder or String Buffer. 

String buffer is synchronised, and is slower than String Builder - it took 10% longer to run across the randomised data.
Using the intern method was run on the limited strings (result 7) and the randomised data (result 6) and there were no specific observations made.

# Testing Structure
The testing compared and contrasted using 
* **Case A** a small set of strings (likely to be in the heap) 
* **Case B** versus a large set of strings (random strings that were unlikely to be in the heap). The heap rapidly was rapidly filled with ‘unusual and unrepeated strings’ – 10 million times with 405 random strings.

This was tested as below
* **String and case A** Tested an allocated set of data using String allocations from a small set of strings - 450 strings - repeated many millions of times to allocate the strings - Result 1
* **String and case B** Tested an allocated set of data using String allocations from a large randomised set of strings - Result 2
* **Mutable String Builder and Case A **Tested an allocated set of data using StringBuilder from a small set of strings - 450 strings - repeated many millions of times to allocate the strings - Result 3
* **Mutable String Builder Tested and case B** an allocated set of data using String Builder from a large randomised set of strings - Result 4
* **Mutable String Buffer Tested and case B** an allocated set of data using String Builder from a large randomised set of strings - Result 5
* **Case A String with intern() method** added – this allowed garbage collection to act upon the data. This case was done with a large set of randomised data -  thus low chance of finding match in the heap. Result 6
* **Case B String with intern() method added** – this allowed garbage collection to act upon the data. This case was done with a small set of known strings -  thus high chance of finding match in the heap. Result 7

Test were carried out twice -  one using JConsole and once suing J Visual VM
* JConsole test were for 4 million cycles 
* JVisualVM were for 10 million iterations

Each cycle had 450 string allocations.

Results are in the attached document.

![DetailedResultsTable](file:///C:/temp/Captureabcde.jpg)