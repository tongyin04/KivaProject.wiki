Welcome to the KivaProject wiki!

**## What is the goal of KivaProject?**

Kiva is a microlending website that allows people to make loan contributions to small entrepreneurs. Some loan postings on the Kiva website get funded fully whereas some do not. In this project, we are working on predicting which loans will go unfunded and providing suggestions to try make their postings successful. In this wiki, we document our process of working through this problem and some of the results.

**## What data are we using?** 

The Kiva API has a data dump in json and xml formats that is updated on a daily basis. This dump contains up-to-date information about the lenders and which lenders contributed to a certain loan. We also require information about the loan itself - information like when was the loan posted, was it funded or not, what was the description of the posting, what was the repayment term, etc. Therefore, we are using a version of the dump from 2015 that contains the loan information in addition to the lenders information.