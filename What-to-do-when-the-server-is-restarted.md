* Change the hostname to argonne.bic.cmu.edu

```
sudo hostname argonne.bic.cmu.edu
```

* Restart Ambari Server

```
sudo ambari-server restart
```

* Restart Ambari Agent on each machine, including argonne, losalamos, whitesands, groomlake, brookhaven 

```
sudo ambari-agent restart
```
* Restart other service on ambari, hfs, map reduce, yarn.
* Start Gitlab.