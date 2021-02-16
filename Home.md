Welcome to the Training_Progress wiki!
pick a sector in hive.
	Hive is being used by multiple departments spread across data analytics, engineering, data science, and product management. It is being used for fetching and generating all the product metrics, for fetching legal data whenever required. All the product history data is stored in it,
It is.
	The sector I am picking is marketing for this I am considering a hospital which got huge and started expanding over the country and got huge applause around due best service

**Build on the use case.**


	Hive is a powerful project and process management platform that powers the fast pace at companies like Google, Uber, Starbucks and We Work.
, In the initial days the team was managing all the patients in Excel, but it wasn’t scalable, and it was prone to error when the flow of patients became high. It was also separate from the way they file the history of patients and their prescription conversations in a small mail. As the branches of the hospital divided between Delhi and Hyderabad and their work spread out among so many different technical ways, it was impossible to file all the data at right time.
The hospital wanted the best way to come out of the problem and start partitioning the data equally. They also wanted a solution that could accommodate many different working styles, integrate with the mailing system, and maintain a shared record of information.
	Since switching to Hive, the speed of designing new stores has increased significantly. Every project – from vetting specific items to catalog management – is managed in Hive. At a glance, anyone can easily see which tasks are unstarted, in progress, under review, or completed.
Hive has also been able to accommodate different working styles on the team with flexible project views. From Gantt charts, status view, calendars, and more, each team member can work in the style that suits them best. Having actions automatically updated on each project view, and on each individual’s action list, has allowed for full transparency across the entire team.
Hive has transformed the way the concept design studio works, centralizing work and allowing Starbucks to open new markets faster than before.




**Sources of data.**
Depending on the measure, data can be collected from different sources, including medical records, patient surveys, and administrative databases used to pay bills or to manage care. Each of these sources may have other primary purposes, so there are advantages and challenges when they are used for the purposes of quality measurement and reporting.
•	Administrative
•	Patient Records
•	Patient Survey
•	Pharmaceutical data
•	Cost data
•	Claims data
**what kind of problem you're trying to solve?**
The problem that I am trying to sort is how to maintain the patient data in a newly establishes organization in the right manner.
If we to Hive, the speed of updating the patient portal has increased significantly. Every project like pharmaceutical data from various pharmacies such as specific medicines in the catalog now been started can be managed using Hive. Immediately, anyone can easily see which tasks are in progress...
Having automatically updated each patient portal, and everyone’s patient has allowed for full transparency across the entire hospital.
Hive can change the way a hospital works, and it will be centralizing work and allowing a hospital to increase reputation faster than before.



**Ingestion pipeline.**
You can ingest data in real-time, in batches, or in a combination of the two (this is called lambda architecture). When you ingest data in batches, data is imported at regularly scheduled intervals. This can be very useful when you have processes that run on a schedule, such as reports that run daily at a specific time. Real-time ingestion is useful when the information gleaned is very time-sensitive, such as data from a power grid that must be monitored moment-to-moment. Of course, you can also ingest data using a lambda architecture. 
 
**Use hive optimization technique. the one step cheaper solution for storing and fetching all the analytics data**
hive optimization technique that can be used in hospital
Map join:-Map join can be used on smaller data sets only 
Partitioning:- Partitioning allows you to store data in separate sub-directories under table location. It greatly helps the queries which are queried upon the partition key(s). Although the selection of partition key is always a sensitive decision, it should always be a low cardinal attribute, e.g. if your data is associated with a time dimension, then date could be a good partition key.
Bucketing:- Bucketing in Hive distributes the data in different buckets based on the hash results on the bucket key. It also reduces the I/O scans during the join process if the process is happening on the same keys 
Looking up at the above few techniques it's better to use partitioning and bucketing because Bucketing decomposes data into more manageable or equal parts. With partitioning, there is a possibility that you can create multiple small partitions based on column values.

Links that I used for information gathering
https://www.alooma.com/blog/what-is-data-ingestion#:~:text=Data%20ingestion%20is%20a%20process,%2C%20CSVs%2C%20or%20from%20streams.
https://www.qubole.com/blog/hive-best-practices/
