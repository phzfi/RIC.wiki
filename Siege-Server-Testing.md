https://www.joedog.org/siege-home/

Note! Siege does not run natively on windows(requires cygwin)!!! We decided this was not a problem for this project.

As a group we decided that the Siege program met our needs well.

With Siege we are able to do the following well:
* Run tests through multiple URLS (images) through a test file. The test file
is a plain text document which contains a list of target URLS.
* We can control the quantity of concurrent users during the tests as well as the number of transactions per user.
We can also stress test for a certain period of time where Siege sends as many requests as possible for the quantity of concurrent users given for a certain period of time. For example: <code>siege -c25 -r50 -f testURLS.txt</code>

The tests gives us the following information which we can save to logs:

    Lifting the server siege...      done.
    Transactions:                   2744 hits
    Availability:                 100.00 %
    Elapsed time:                  59.92 secs
    Data transferred:             975.29 MB
    Response time:                  0.02 secs
    Transaction rate:              45.79 trans/sec
    Throughput:                    16.28 MB/sec
    Concurrency:                    1.00
    Successful transactions:        2744
    Failed transactions:               0
    Longest transaction:            0.08
    Shortest transaction:           0.01

* We can create separate logs which include the transaction time per transaction as well as the URL used for that transaction. We decided that with a little script we can also give each transaction an artificial timestamp if necessary. Example of such transaction log is as follows:

<code>HTTP/1.1 200   0.03 secs:  372693 bytes ==> GET  /images/4193997844_5302d929a6_o.jpg</code>

* Siege automatically updates the same log with new tests, so a simple script must be used to save the log somewhere else with a separate name as well as clearing the current log if the test is changed.
