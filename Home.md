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

## Prediction Model

We train a logistic regression model using the following features to predict if a loan will be funded or not:

Unfunded ~ Sector + Loan Amount + Repayment Term + Num Tags + Video Present

We have chosen Unfunded to be the response variable since that is the more important and rarer event. An unfunded loan leads to an inefficiency where all the money collected so far is returned to the lenders and the borrower potentially does not get funded (there are a few cases where Kiva's partner organization funds them). 

## Evaluation

There were a few metrics that we considered for evaluating our model. Our first thought was to use Accuracy i.e. the fraction of predictions that our model gets right. The problem with taking this approach is that the accuracy is always high (at around 95%) due to class imbalance. Following that, we are using the ROC Curve to evaluate how well our model performs. At this stage, our model gives a ROC Area under the Curve of 0.71. Our next step is to verify the validity of our metric by varying the features and checking if it leads to corresponding changes in the metric.