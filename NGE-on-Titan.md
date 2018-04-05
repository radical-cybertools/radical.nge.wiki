 * deploy `radical.nge`
 * start the service endpoint
 * create an ssh tunnel so that the EP is accessible from the DTN.

```
# ssh titan
...
$ virtualenv ve
$ source ve/bin/activate
(ve) $ pip install radical.nge
(ve) $ nohup radical-nge-service.py &
(ve) $ ssh -fNL 8080:localhost:8080 dtn
```