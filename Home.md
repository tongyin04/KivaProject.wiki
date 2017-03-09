Welcome to the KivaProject wiki!

## What is the Goal of the Project?

Kiva is a microlending website that allows people to make loan contributions to small entrepreneurs. Some loan postings on the Kiva website get funded fully whereas some do not. In this project, we are working on predicting which loans will go unfunded and providing suggestions to try make their postings successful. In this wiki, we document our process of working through this problem and some of the results.

## What Data are we Using?

The Kiva API has a data dump in json and xml formats that is updated on a daily basis. This dump contains up-to-date information about the lenders and which lenders contributed to a certain loan. We also require information about the loan itself - information like when was the loan posted, was it funded or not, what was the description of the posting, what was the repayment term, etc. Therefore, we are using a version of the dump from 2015 that contains the loan information in addition to the lenders information.

The important columns that we have in the loans data are:

* Status: Was the loan funded, expired or in the process of fundraising?
* Loan Amount.
* Repayment Interval: How long would it take to repay the whole loan?
* Repayment Term: Monthly or Yearly.
* Description: A description of why the borrower needs the loan.
* Sector in which the borrower is working.

Some interesting findings about the data:

* There are a total of 991,826 loan postings in our dataset.
* Of all the loan postings, x% were funded, y% were not funded and z% were in the process of fundraising.
* All loan postings have an (and only one) image associated with them. From the borrower page, we found that this is a mandatory requirement in order to create a posting.
* Only 543 of the 991,826 postings have a video in them.

## Training and Test Data

The dataset of 991,826 postings was divided into a training set (consisting of 70% of the data) and a test set (consisting of 30% of the data). Since the number of unfunded loans was a small number, we took care to divide the number of unfunded loans in proportion to the 70-30 training-test split (this ensured that the funded loans were also divided in the same ratio). To compensate for the class imbalance, we also undersample the common class ('Funded') by x times and oversample the rare class by y times ('Unfunded').