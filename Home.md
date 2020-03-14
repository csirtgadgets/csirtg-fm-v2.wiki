# [Need Help?](https://csirtg.io/support)

# Getting Started

The FASTEST way to consume Threat Intel.

```
$ pip install 'csirtg-fm>=2.0a1,<3.0'
$ curl https://raw.githubusercontent.com/csirtgadgets/cif-v5/master/rules/csirtg.yml > csirtg.yml
$ csirtg-fm -r rules/csirtg.yml -f csirtgadgets/darknet
+-------+----------+----------------------------+-----------------+------+----------+-----+----------+---------+-------+----------------------------------+----------------------------------+------------+-----------+----------------------------------+
|  tlp  |  group   |        reported_at         |    indicator    | risk |   asn    |  cc | first_at | last_at | count |               tags               |           description            | confidence |  provider |            reference             |
+-------+----------+----------------------------+-----------------+------+----------+-----+----------+---------+-------+----------------------------------+----------------------------------+------------+-----------+----------------------------------+
| green | everyone | 2020-03-14T13:40:21.35835Z |  66.151.211.170 |      | 35913.0  | us  |          |         |   6   |           scanner,http           |        iptable drop logs         |    3.0     | csirtg.io | https://csirtg.io/users/csirtg.. |
| green | everyone | 2020-03-14T13:40:21.36123Z |  78.189.207.71  |      |  9121.0  | tr  |          |         |   1   |          scanner,telnet          |        iptable drop logs         |    3.0     | csirtg.io | https://csirtg.io/users/csirtg.. |
| green | everyone | 2020-03-14T13:40:21.36158Z |  94.102.124.175 |      | 29124.0  | ru  |          |         |   2   |          scanner,telnet          | sourced from firewall logs (in.. |    3.0     | csirtg.io | https://csirtg.io/users/csirtg.. |
...
```

# Overview

https://youtu.be/0nf1m-2Po8I

https://csirtgadgets.com/commits/2018/4/6/f-your-formats-just-show-me-the-data

<img width="1175" alt="screen shot 2018-05-02 at 9 52 18 am" src="https://user-images.githubusercontent.com/474878/39527101-9e75b164-4dee-11e8-9b2d-ba2752a0d624.png">

<img width="985" alt="screen shot 2018-05-02 at 9 53 45 am" src="https://user-images.githubusercontent.com/474878/39527152-c80e59ea-4dee-11e8-9546-2c0bf145352a.png">