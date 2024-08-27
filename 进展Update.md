# 2024/08/20

## 预处理部分

### step1: epoch

这一步骤用于截取trial，时间窗设置为[-1,2];

可用的被试数据有两类，一是刺激包含60试次，二是刺激包含40试次

删除了这两种试次数以外的刺激

### step2: visualreject

该步骤用于删除方差较大的电极，尝试过这一步骤省略，结果没什么太大差别，目前的结果未作该步骤

### step3: baselineCorrectionRefer

该步骤做基线校正，使用的时间窗为[-0.2,-0.01]，重参考方式为Bipolar

### step4: meanTrials

该步骤将之前的每个刺激的40/60个trial数据平均

## 聚类部分

### step1: detectN1

该步骤用于检测N1，最终得到N1peak的time矩阵和response矩阵

首先导入上步骤得到meanTrials的数据，提取出所有刺激电极，得到stimLabel的表并存储；遍历每个被试的meanTrials，读取meanTrials对应的所有响应电极的数据

N1时间窗设为[0.01,0.25]，baseline时间窗设为[-0.1,-0.01]，方法为findpeaks，MPH=基线sd*7。获取每个响应电极上的数据，检测N1

对于找到的最大的peak，如果是负的，将整个数据都乘以-1，如果是正的，则乘以1（这步骤能够保证后续的cluster的peak最明显）；汇总得到每个被试各电极对上的N1数据

### step2: cluster

该步骤用于将N1 latency聚类，最终得到三个聚类，以及三个聚类的由刺激电极、响应电极、latency/response组成的矩阵，并根据聚类结果得到三个聚类的响应线图

首先根据上一步骤的N1数据得到每个被试的peak latency矩阵和response矩阵；使用汇总的N1 latency进行k-means，聚类个数设置为3，迭代次数为1000；画出三个聚类的平均响应的线图，时间窗为[-0.05,0.5]

latency_odd
![image](https://github.com/user-attachments/assets/9559a765-0772-476e-94d5-e6230036404b)

response_odd
![image](https://github.com/user-attachments/assets/a6007e01-cb98-4930-9b5e-dba9266767ed)

latency_even
![image](https://github.com/user-attachments/assets/9fae79e3-39c9-4120-85e7-d6187c0f3b94)

response_even
![ResponsePlot_even](https://github.com/user-attachments/assets/995c2e46-5079-40ad-9448-901f6686180c)

## 统计部分

### step1: network statistics
该步骤用于将cluster1的电极匹配标签，从而得到stim -> response的网络方向，并统计各网络间的电极对数量

首先导入上一步骤得到的cluster1的latency的数据，在电极表中得到刺激电极和响应电极对应的Yeo7网络标签（这里删除了所有标签为FreeSurfer_Defined_Medial_Wall的电极）
最终得到各被试stim -> response的网络方向的矩阵以及各网络间电极对数量的统计信息

总的各网络间电极对数量的统计信息如图
![image](https://github.com/user-attachments/assets/92f0ccb7-73c8-4a27-8f9f-da62ee3972be)

### step2: original frequency

该步骤计算每个被试各网络间的频率，以及所有被试各网络间的平均频率

首先导入上一步骤得到的各被试各网络间电极对数量的统计信息，转换为频率；将各被试的频率累加除以被试数得到各网络间的平均频率
![image](https://github.com/user-attachments/assets/bce3597c-9c2b-4c70-a55c-6704aca3a2cb)

### step3: permutation

这一步骤用于置换检验，并最终得到各网络间的p值

首先导入七个网络所有的电极，还有电极对。把这些电极的网络标签打乱后，然后重新分给这些电极对，比如说电极对'V1-V2'-'B2-B3'，V1-V2的标签是visual，B2-B3的标签是default，原先的电极对标签就是default ->visual，打乱标签后V1-V2的标签是Frontoparietal，B2-B3的标签是Limbic，电极对标签就变成了Frontoparietal ->Limbic。每个网络的电极数量保持不变。置换100000次，每次置换后计算出各网络间的平均频率，并与上一步骤得到的各网络间的平均频率（original frequency）比较，若>=original frequency，该网络间则记1,否则记0，每次累加，最后将累加值除以100000次，得到的值作为置换检验的p值。
![image](https://github.com/user-attachments/assets/37a2386b-46c2-4480-8a66-9b796ab9dabb)



# 2024/08/26
## cluster
由于odd和even的聚类结果没什么差别，因此将两类数据合并在一起，其他参数保持不变

latency
![image](https://github.com/user-attachments/assets/84c7d197-42f3-4c14-833d-b0a93f7c6e31)

response
![image](https://github.com/user-attachments/assets/b56fd715-a4b2-4aa3-904e-f1d731d96343)

## permutation
得到每个网络的被试数，将所有被试的各网络频率相加，将每个网络的频率除以每个网络的被试数，算出原始的平均频率。

打乱被试的标签，得出新的频率分布。得到新的各网络的被试数，将所有被试的各网络频率相加， 将每个网络的频率除以每个网络的被试数，算出新的平均频率。

比较原始平均频率和新的平均频率。

原始的电极分布

![image](https://github.com/user-attachments/assets/2fa48229-8020-43db-a3cf-7d5ecfccc5c6)

打乱后的电极分布

![image](https://github.com/user-attachments/assets/9032d53d-cde7-4e7b-8d71-3e876125bd6c)

可以看到打乱后这个被试的在Somatomotor->Somatomotor出现了电极，后续我在计算Somatomotor->Somatomotor的平均频率时，就不能算上了这个被试了

所以每次shuffle后，不仅各网络的频率变化了，各网络的被试数也变化了














