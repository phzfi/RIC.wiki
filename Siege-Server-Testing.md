https://www.joedog.org/siege-home/

As a group we decided that the Siege program met our needs well.

With Siege we are able to do the following well:
* Run tests through multiple URLS (images) through a test file. The test file
is a plain text document which contains a list of target URLS.
* We can control the quantity of concurrent users during the tests as well as the number of transactions per user.
We can also stress test for a certain period of time where Siege sends as many requests as possible for the quantity of concurrent users given for a certain period of time. -c25 -r50 -f testURLS.txt 
* The tests gives us the following information which we can save to logs:
Lifting the server siege...      done.


* Transactions:                   2744 hits
* Availability:                 100.00 %
* Elapsed time:                  59.92 secs
* Data transferred:             975.29 MB
* Response time:                  0.02 secs
* Transaction rate:              45.79 trans/sec
* Throughput:                    16.28 MB/sec
* Concurrency:                    1.00
* Successful transactions:        2744
* Failed transactions:               0
* Longest transaction:            0.08
* Shortest transaction:           0.01



* We can create separate logs which include the transaction time per transaction as well as the URL used for that transaction. We decided that with a little script we can also give each transaction an artificial timestamp if necessary.


