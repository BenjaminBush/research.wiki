Collection of interesting arXiv papers and GitHub Repo's + Datsets with cool ideas for traffic prediction algos:

PeMS howto: http://pems.dot.ca.gov/PeMS_Intro_User_Guide_v5.pdf

* http://ieeexplore.ieee.org/document/7804912/
* https://pdfs.semanticscholar.org/2a58/66ee10c7ab2a0369513a48bd5df0190ea9b5.pdf
* https://github.com/xiaochus/TrafficFlowPrediction
* http://www.dot.ca.gov/trafficops/mpr/source.html

* http://traffic.berkeley.edu/sites/default/files/downloads/mobile_century_data_manual.pdf

* http://www.kdd.org/kdd2017/News/view/announcing-kdd-cup-2017-highway-tollgates-traffic-flow-prediction
* https://tianchi.aliyun.com/getStart/information.htm?spm=5176.100067.5678.2.473f4411YZF09D&raceId=231597 (dataset)

* https://jingqingz.github.io/files/projects/2017-09-EnglandHighway/report.pdf
* https://arxiv.org/pdf/1708.08079v1.pdf (Local GPs)
* https://arxiv.org/pdf/1710.05465v1.pdf


Okay, time to start selecting which data from PEMS we want! We need to figure out which section of highway/how many lanes we want to consider. From a sample of 4 lanes of D7 N of 605N:

We can only select 1 weeks worth of data if we want 5 minute intervals. This yields ~ 1850 data points for 4 lanes of traffic. If we want a whole year's worth, thats 52*1850 ~= 100,000 data points. This is a lot of data. Seems pretty good to me! Just gotta figure out where we want. 
