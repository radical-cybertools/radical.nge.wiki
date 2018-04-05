
## Deployment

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

## Configuration

  * port number: `export RADICAL_NGE_PORT=8080` (default: 8080, see [here](https://github.com/radical-cybertools/radical.nge/blob/master/bin/radical-nge-service.py#L147))
  * host name:   `export RADICAL_NGE_HOST=0.0.0.0` (default: 0.0.0.0, used for socket binding, see [here](https://github.com/radical-cybertools/radical.nge/blob/master/bin/radical-nge-service.py#L148))
  * accounts:    hard coded [here](https://github.com/radical-cybertools/radical.nge/blob/master/bin/radical-nge-service.py#L16)
  
`queue` and `project` can be set while requesting backfill or pilot instantiation ([example](https://github.com/radical-cybertools/radical.nge/blob/master/examples/00_nge.py))