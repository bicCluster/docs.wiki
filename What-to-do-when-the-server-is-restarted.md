1. Change the hostname to argonne.bic.cmu.edu

```
sudo hostname argonne.bic.cmu.edu
```

2. Restart Ambari Server

```
sudo ambari-server restart
```

3. Restart Ambari Agent on each machine, including argonne, losalamos, whitesands, groomlake, brookhaven 

```
sudo ambari-agent restart
```

4. Restart other service on ambari, hdfs, map reduce, yarn.