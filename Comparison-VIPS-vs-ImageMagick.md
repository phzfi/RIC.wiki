Here is a comparison table with 150s siege run on ImageMagick and VIPS

RIC with ImageMagick

    ** SIEGE 3.0.8
    ** Preparing 50 concurrent users for battle.
    The server is now under siege...

    Lifting the server siege...      done.

    Transactions:                    591 hits
    Availability:                 100.00 %
    Elapsed time:                 149.68 secs
    Data transferred:              96.44 MB
    Response time:                 10.39 secs
    Transaction rate:               3.95 trans/sec
    Throughput:                     0.64 MB/sec
    Concurrency:                   41.01
    Successful transactions:         570
    Failed transactions:               0
    Longest transaction:           24.00
    Shortest transaction:           0.00


RIC with VIPS:

    ** SIEGE 3.0.8
    ** Preparing 50 concurrent users for battle.
    The server is now under siege...

    Lifting the server siege...      done.

    Transactions:                   3977 hits
    Availability:                 100.00 %
    Elapsed time:                 149.29 secs
    Data transferred:             252.27 MB
    Response time:                  0.38 secs
    Transaction rate:              26.64 trans/sec
    Throughput:                     1.69 MB/sec
    Concurrency:                   10.03
    Successful transactions:        3569
    Failed transactions:               0
    Longest transaction:            3.38
    Shortest transaction:           0.00

How ever VIPS does not support lanczos filtering or liquid rescale natively. Therefore for better quality and liquid resize ImageMagick would be needed.