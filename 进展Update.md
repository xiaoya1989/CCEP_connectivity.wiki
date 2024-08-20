2024/08/20

预处理部分

step1: epoch
这一步骤用于截取trial，时间窗设置为[-1,2];
可用的被试数据有两类，一是刺激包含60试次，二是刺激包含40试次
删除了这两种试次数以外的刺激

step2: visualreject
该步骤用于删除方差较大的电极，尝试过这一步骤省略，结果没什么太大差别，目前的结果未作该步骤

step3: baselineCorrectionRefer
该步骤做基线校正
使用的时间窗为[-0.2,-0.01]
重参考方式为Bipolar

step4: meanTrials
该步骤将之前的每个刺激的40/60个trial数据平均

step5: detectN1
该步骤用于检测N1，最终得到N1peak的time矩阵和response矩阵
首先导入上步骤得到meanTrials的数据，提取出所有刺激电极，得到stimLabel的表并存储
遍历每个被试的meanTrials，读取meanTrials对应的所有响应电极的数据
N1时间窗设为[0.01,0.25]，baseline时间窗设为[-0.1,-0.01]，方法为findpeaks，MPH=基线sd*7。获取每个响应电极上的数据，检测N1
汇总得到每个被试各电极对上的N1数据

step6: cluster
该步骤用于将各个被试的N1 latency的聚类，最终得到三个聚类，得到三个聚类的由刺激电极、响应电极、latency/response组成的矩阵，并根据聚类结果得到三个聚类的响应线图
首先根据上一步骤的N1数据得到每个被试的peak latency矩阵和response矩阵
使用汇总的N1 latency进行k-means，聚类个数设置为3，迭代次数为1000
画出三个聚类的平均响应的线图，时间窗为[-0.05,0.5]




