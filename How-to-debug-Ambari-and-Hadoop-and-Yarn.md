1. Look at ambari agent logs

```
tail -n 100 /var/log/ambari-agent/ambari-agent.log
```

2. Look at yarn logs

```
tail -n 100 /var/log/hadoop-yarn/yarn/yarn-yarn-nodemanager-losalamos.bic.cmu.edu.log
```

3. Look at iptables to see if the port is blocked or not.
[Port Assignment](https://github.com/bicCluster/docs/wiki/Port-Assignments)

