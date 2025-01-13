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

cluster1 [0.012, 0.080]

cluster2 [0.082, 0.166]

cluster3 [0.168,0.248]

![image](https://github.com/user-attachments/assets/b56fd715-a4b2-4aa3-904e-f1d731d96343)

## permutation
得到每个网络的被试数，将所有被试的各网络频率相加，将每个网络的频率除以每个网络的被试数，算出原始的平均频率。

打乱电极的标签，得出新的频率分布。将所有被试的各网络频率相加， 将每个网络的频率除以每个网络的被试数，得到shuffle后的平均频率。

比较原始平均频率和新的平均频率。

共shuffle 100000次

得出的p值如下
![image](https://github.com/user-attachments/assets/e4fe6090-21e4-43a6-95e6-d77e7f109a85)


# 2024/12/14

## 前馈和反馈通路的相位调节

### step1: 信息汇总

> 筛选出刺激电极和响应电极均在Yeo7 Visual区域的被试以及电极对信息，共34个被试。

> 由于刺激电极在受到电刺激时，会有非常大的伪迹，因此将刺激电极替换为刺激位点，从而形成新的stim-resp电极对。这里刺激位点的选择是寻找距离刺激电极最近的一个同字母电极，比如刺激电极时A2-A3，那刺激位点可以选择A4-A5，原则是不包含双极电极中的任何一个。储存刺激电极和刺激位点的对应关系。

### step2：做fft

> 估计刺激位点-10ms的相位和能量。

> 计算响应位点12ms ~ 124ms窗口内的振幅。

> 计算相位和活动强度的循环线性相关系数。

> 进行统计检验，做permutation 100000次，打乱的是每次的相位，与刺激后的响应振幅做相关。

> 合并奇偶。找出奇偶电刺激下均存在的电极对，并算出它们的相关系数的均值。

> 取α = 0.05，画出结果图

被试水平

![image](https://github.com/user-attachments/assets/fd102de5-f879-45de-9e63-0386ad8152ca)



### step3: 重新找出目标电极对

> 将之前合并奇偶步骤的电极重新分配到wangliang的altas中，只保留定位在TO、VO、LO、hV4、V3A、V3B、V2、V1的电极。

> 将刺激电极和响应电极分层级，定位在V3A、V3B、V2、V1的电极为level 1，定位在hV4的电极为level 2，定位在TO、VO、LO的电极为level 3。刺激电极在低层级，响应电极在高层级定义为前馈通路电极对，共有251对，反之为反馈通路电极对，共有170对。重新计算结果。

> 取α = 0.05，画出结果图

被试水平

![image](https://github.com/user-attachments/assets/7082c37f-20a5-45f9-b64b-135adb58d0fa)

![image](https://github.com/user-attachments/assets/cf4b6ca6-59ff-48ec-a678-9d8aa68b49c0)

电极水平

![image](https://github.com/user-attachments/assets/6cd7c278-dad9-4502-8cc7-6564e0d95bfb)

![image](https://github.com/user-attachments/assets/b8337323-6430-4a68-8b23-8fd44b3fbb88)


### step4: 考察响应位点相位对于响应位点振幅的调制作用

> 直接使用step3中得到的前馈通路电极对和反馈通路电极对。重复step2的处理步骤，不过相位选择的是响应位点的

> 估计响应位点-10ms的相位和能量。

> 计算响应位点12ms ~ 124ms窗口内的振幅。

> 计算相位和活动强度的循环线性相关系数。

> 进行统计检验，做permutation 100000次，打乱的是每次的相位，与刺激后的响应振幅做相关。

> 取α = 0.05，画出结果图

电极水平

![image](https://github.com/user-attachments/assets/37b83539-a5e0-440f-89de-968ace501cb1)

![image](https://github.com/user-attachments/assets/e6f1b3f9-89f9-48f1-ad08-120456851eba)



# 2024/12/24

**这部分工作使用resting的数据作为统计对比的对象**

## 前馈和反馈通路的相位调节

### step1: 获取实际的rho

>分别获取前馈通路和反馈通路实际的rho_stimP_respA(刺激位点的刺激前相位和响应位点的刺激后振幅的相关)和rho_respP_respA(响应位点的刺激前相位和响应位点的刺激后振幅的相关)


### step2：预处理resting的数据

>首先做epoch，数据长度设置为3.002s,保证和ccep数据epoch的时间点一样，均为1501个

>获取前20个trial，保证跟ccep的trial数一致

>和ccep数据处理一样，进行基线校正和滤波

### step3: permutation

1. 获取rho_stimP_respA_shuffled

>获取前馈通路电极对和反馈通路电极对

>使用step2得到的数据，估计刺激电极的刺激前相位，窗口为[-0.31 -0.01]，同ccep数据一致。计算响应电极12ms ~ 124ms窗口内的振幅。

> 进行统计检验，做permutation 100000次，打乱的是每次的相位，与刺激后的响应振幅做相关。

> 取α = 0.05，结合step1中的rho_stimP_respA，画出结果图

电极水平

![image](https://github.com/user-attachments/assets/745bf63b-1a4b-4a1e-913c-8232750a1ab0)

![image](https://github.com/user-attachments/assets/305bd304-73e3-4d60-a8c9-26a356f2636e)


2. 获取rho_respP_respA_shuffled

>获取前馈通路电极对和反馈通路电极对

>使用step2得到的数据，估计响应电极的刺激前相位，窗口为[-0.31 -0.01]，同ccep数据一致。计算响应电极12ms ~ 124ms窗口内的振幅。

> 进行统计检验，做permutation 100000次，打乱的是每次的相位，与刺激后的响应振幅做相关。

> 取α = 0.05，结合step1中的rho_respP_respA，画出结果图

电极水平

![image](https://github.com/user-attachments/assets/487a83a9-300e-48dd-8571-e6da4848338e)

![image](https://github.com/user-attachments/assets/dc7a7f24-6635-42d2-8c84-2d051e12fd33)


# 2025/1/13

## 电极分布

**跑左（右）侧脑的annot文件得到右（左）侧脑的顶点数目和颜色数目无法正确匹配，所以另一半脑子没办法正确画出来，还没找到解决的办法**

**图例**

![image](https://github.com/user-attachments/assets/ca060fbf-3062-4503-8736-e95609a04d23)

***

**FB电极对**

![g_dengqibin_161212](https://github.com/user-attachments/assets/a4edbb04-c03a-43aa-83b5-6b8375130d06)

![g_fangchao_150826](https://github.com/user-attachments/assets/aa2e3cfc-8f52-46f2-9267-feda6bc7fe44)

![g_fengjinsen_161215](https://github.com/user-attachments/assets/079569c9-0bfb-4791-8420-90a2b9cf406d)

![g_guojin_160914](https://github.com/user-attachments/assets/08f0f234-0eca-43a9-bf41-251bfa1c0456)

![g_liangzhihui_150602](https://github.com/user-attachments/assets/a4bb2461-127a-4a47-acee-9bbbb3e0ade9)

![g_lisimeng_160615](https://github.com/user-attachments/assets/0ab37db6-d0d8-432e-bd79-fefb4bd5badc)

![g_tanghaoqing_150708](https://github.com/user-attachments/assets/dda1e2c1-5e45-4ea0-b792-6a35a77f5f4f)

![g_zengzhenlun_151113](https://github.com/user-attachments/assets/cef364c7-44ec-4f5c-8c42-44e771751602)

![g_zhangcong_151127](https://github.com/user-attachments/assets/78c79ef9-e74d-4942-ac79-0f82b53afdf8)

![g_zouguomei_151209](https://github.com/user-attachments/assets/f0e36e31-9f6d-440a-be5a-6b619c74c4c5)

![s_heshaohang_190717](https://github.com/user-attachments/assets/05b272e6-fcd5-4de5-a2d1-c14d43a9b48d)

![s_hesitong_190923](https://github.com/user-attachments/assets/d8c4727e-38fa-4a6e-bdf7-5b879c53e1a4)

![s_yuchaohao_180303](https://github.com/user-attachments/assets/16d773e2-359a-4cd7-9edf-03831c454f9c)

![s_zhuyinhong_190509](https://github.com/user-attachments/assets/fc1e1f59-1014-44a0-add3-8400a42955f7)


***

**FF电极对**

![g_dengqibin_161212](https://github.com/user-attachments/assets/b4ff069b-f5cb-4b68-a11b-6908d86008d1)

![g_fangchao_150826](https://github.com/user-attachments/assets/1885c4a5-8e09-4ee4-8de4-bc264d82ecce)

![g_fangsuixian_150525](https://github.com/user-attachments/assets/27c85ef3-c97e-49b7-b6e9-ba65e31aaccf)

![g_fengjinsen_161215](https://github.com/user-attachments/assets/3cf91430-c9de-4ab0-80db-fbe0ba2bcb5f)

![g_lisimeng_160615](https://github.com/user-attachments/assets/2f156764-64ed-41e3-b15c-5881f1cc3157)

![g_tanghaoqing_150708](https://github.com/user-attachments/assets/8c9fb454-c30b-43ae-bb9a-13742de72f37)

![g_zengzhenlun_151113](https://github.com/user-attachments/assets/3904f547-72d5-40ad-b3d7-cabc2f10aca0)

![g_zhangcong_151127](https://github.com/user-attachments/assets/c645b7b6-0dd8-461d-9e70-b7e65a615585)

![g_zouguomei_151209](https://github.com/user-attachments/assets/2ec6870b-6451-4e1f-a1f4-73e19f524262)

![s_heshaohang_190717](https://github.com/user-attachments/assets/98f28717-b791-4e17-9db6-ef8baccef6c0)

![s_hesitong_190923](https://github.com/user-attachments/assets/3b35402c-fdc0-4471-9492-4bc7d0527056)

![s_yuchaohao_180303](https://github.com/user-attachments/assets/a7d1fa02-7f59-4a6a-90d5-bc87086042b7)

![s_zhuganqin_180329](https://github.com/user-attachments/assets/82259e78-90fb-4d0b-8e12-4a592df6741d)

![s_zhuyinhong_190509](https://github.com/user-attachments/assets/f31917de-1712-42a1-a753-bc7cda078ee8)
