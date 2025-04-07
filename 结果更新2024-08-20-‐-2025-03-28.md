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

**图例**

![image](https://github.com/user-attachments/assets/ca060fbf-3062-4503-8736-e95609a04d23)

***

**FB电极对**  

![g_dengqibin_161212_combine](https://github.com/user-attachments/assets/84a46818-37f0-48b8-98e4-e3c5071f4bdf)

![g_fangchao_150826_combine](https://github.com/user-attachments/assets/1dbd4700-34f4-4799-8f4d-bae063dce002)

![g_fengjinsen_161215_combine](https://github.com/user-attachments/assets/a1d4730d-b284-4866-a9c0-172a62324c43)

![g_guojin_160914_combine](https://github.com/user-attachments/assets/2ddab3fe-b309-49e8-9e26-cafe818fae6f)

![g_liangzhihui_150602_combine](https://github.com/user-attachments/assets/98c8ea11-0122-4b92-84c7-748b9da1f1ac)

![g_lisimeng_160615_combine](https://github.com/user-attachments/assets/0f07ce4b-6969-41a4-8278-4fd8e417c335)

![g_tanghaoqing_150708_combine](https://github.com/user-attachments/assets/7ee93ec8-b0ef-41b4-a517-16ab9419c400)

![g_zengzhenlun_151113_combine](https://github.com/user-attachments/assets/f09c6d41-31cb-4802-b8fd-90f2d1eee154)

![g_zhangcong_151127_combine](https://github.com/user-attachments/assets/23728d40-6118-4f7d-93ba-a54c2dbd5162)

![g_zouguomei_151209_combine](https://github.com/user-attachments/assets/5d060805-f035-430e-a106-58ebcd553547)

![s_heshaohang_190717_combine](https://github.com/user-attachments/assets/036dbca2-96a8-45a5-9dda-739382292efa)

![s_hesitong_190923_combine](https://github.com/user-attachments/assets/c1fbe2c6-725b-4c79-947b-9efda2aab9dc)

![s_yuchaohao_180303_combine](https://github.com/user-attachments/assets/9a3cc393-2141-4f63-8cbb-f8afcc70b7ea)

![s_zhuyinhong_190509_combine](https://github.com/user-attachments/assets/3fd47034-3655-4ce4-a1e0-0fd2e952bdb9)


***

**FF电极对**

![g_dengqibin_161212_combine](https://github.com/user-attachments/assets/9ca13d17-813e-4546-8fdc-96226cbc2020)

![g_fangchao_150826_combine](https://github.com/user-attachments/assets/563eab4b-7369-4c6f-aee8-78d6e231b39d)

![g_fangsuixian_150525_combine](https://github.com/user-attachments/assets/135b5bf0-0b02-4fb0-9984-74008805e4ca)

![g_fengjinsen_161215_combine](https://github.com/user-attachments/assets/fbc57205-acc9-4d69-a8b0-1957092d429d)

![g_lisimeng_160615_combine](https://github.com/user-attachments/assets/aa314d23-6c0d-4cbb-950b-95b65c417a5a)

![g_tanghaoqing_150708_combine](https://github.com/user-attachments/assets/b2447cae-e5d5-43a9-95af-9ce16c677d2e)

![g_zengzhenlun_151113_combine](https://github.com/user-attachments/assets/47c0f3c8-1acb-4967-9cc9-3f69485a3b53)

![g_zhangcong_151127_combine](https://github.com/user-attachments/assets/190d40d5-4fef-442a-ae28-9bfa3d3250c8)

![g_zouguomei_151209_combine](https://github.com/user-attachments/assets/8fedfe45-163d-4c1e-9693-7bc7b8a7489f)

![s_heshaohang_190717_combine](https://github.com/user-attachments/assets/f443c3d6-67be-4d64-bd38-8c04bcd1c266)

![s_hesitong_190923_combine](https://github.com/user-attachments/assets/10c8c1c8-27e1-470f-acc4-d67c272bea8a)

![s_yuchaohao_180303_combine](https://github.com/user-attachments/assets/7e377fe3-69ff-4ade-a8dd-8207cf00be65)

![s_zhuganqin_180329_combine](https://github.com/user-attachments/assets/ba800db3-e16d-4f7f-aff5-2b79eb66300b)

![s_zhuyinhong_190509_combine](https://github.com/user-attachments/assets/96462cb5-81fe-4f98-80cd-cf858e3ebf72)

***

# 2025/1/14
## 电极分布

**图例**

**L1包括V1,V2,V3; L2为hV4; L3包括TO,VO,LO**

![image](https://github.com/user-attachments/assets/d4f4d13f-9f17-4f1b-a529-3605a4708d4a)


***
**FB** ：L1有77个电极，L2有12个电极，L3有49个电极

![g_dengqibin_161212_level](https://github.com/user-attachments/assets/9bd50274-4548-4d7b-81d0-c290e9224daf)

![g_fangchao_150826_level](https://github.com/user-attachments/assets/d6da1f8c-0ef9-48d8-a721-6f0866190ee9)

![g_fengjinsen_161215_level](https://github.com/user-attachments/assets/b917111f-a3ed-4131-ad2b-9e48faa39b8c)

![g_guojin_160914_level](https://github.com/user-attachments/assets/94e16148-d46a-4773-a280-95da69966571)

![g_liangzhihui_150602_level](https://github.com/user-attachments/assets/ed2c28fe-8ae7-4c6e-a332-7272828dd381)

![g_lisimeng_160615_level](https://github.com/user-attachments/assets/1acd7ea9-c230-4147-9af9-9933dbdcc4dd)

![g_tanghaoqing_150708_level](https://github.com/user-attachments/assets/ce435e89-c1a6-414a-8c3c-ec3a8f176030)

![g_zengzhenlun_151113_level](https://github.com/user-attachments/assets/0153f55a-28a2-446b-b1af-5d17ae355d89)

![g_zhangcong_151127_level](https://github.com/user-attachments/assets/8eac5e8b-2873-45fa-abf6-e0ba31b94c11)

![g_zouguomei_151209_level](https://github.com/user-attachments/assets/0d8283f4-6ccb-4657-a55f-1c8292838325)

![s_heshaohang_190717_level](https://github.com/user-attachments/assets/f9c88b98-fb53-47da-a8e0-1f141edb57f8)

![s_hesitong_190923_level](https://github.com/user-attachments/assets/25e24a2b-8add-41d9-8a3e-84cdcfa3277b)

![s_yuchaohao_180303_level](https://github.com/user-attachments/assets/06a773f7-3751-4d98-bca6-a7386ec91aaa)

![s_zhuyinhong_190509_level](https://github.com/user-attachments/assets/84614a63-908e-46a2-b72e-972d765b68ce)


***
**FF** ： L1有92个电极，L2有14个电极，L3有80个电极

![g_dengqibin_161212_level](https://github.com/user-attachments/assets/ba3be04a-848a-4f3d-bbb6-0410295dd8ce)

![g_fangchao_150826_level](https://github.com/user-attachments/assets/ae93d1b4-da7c-4c2e-b5bc-ea59bba91928)

![g_fangsuixian_150525_level](https://github.com/user-attachments/assets/7f177025-a512-4d68-9e9d-a6fd7ec914d6)

![g_fengjinsen_161215_level](https://github.com/user-attachments/assets/63f68afd-bf23-448e-bb40-7aac4d2010ae)

![g_lisimeng_160615_level](https://github.com/user-attachments/assets/503df6b6-c8eb-4f08-a44c-0dc4500a6692)

![g_tanghaoqing_150708_level](https://github.com/user-attachments/assets/08de3de1-9232-4242-b0a0-aa63a4c41238)

![g_zengzhenlun_151113_level](https://github.com/user-attachments/assets/7ca8fcbf-ba63-4517-9c8b-cd5446e66234)

![g_zhangcong_151127_level](https://github.com/user-attachments/assets/ce6140b2-5f70-4ba7-aa9d-7df685dc5b91)

![g_zouguomei_151209_level](https://github.com/user-attachments/assets/e0403fc4-6328-4047-96d8-10439f01b7fa)

![s_heshaohang_190717_level](https://github.com/user-attachments/assets/c60537a0-19e2-40da-af5b-a716469f7448)

![s_hesitong_190923_level](https://github.com/user-attachments/assets/759c4379-dc17-4ca5-83b4-c75c250c5704)

![s_yuchaohao_180303_level](https://github.com/user-attachments/assets/bed717d5-5dcb-4064-afbe-ce8cc6ff1d33)

![s_zhuganqin_180329_level](https://github.com/user-attachments/assets/64505bb1-4994-45ad-a79c-4856f9f2c711)

![s_zhuyinhong_190509_level](https://github.com/user-attachments/assets/30c9d774-c856-423c-a3b5-09164fb6ff08)


# 2025/2/10

## 前馈和反馈通路结果更新

**使用resting的数据来做统计比较**

> 随机生成1000个起始时间点从resting数据中截取与ccep数据相同长度的epoch，做相同的预处理。分别得到1000个stim-resp和resp-resp的数据

> 得到前馈通路和反馈通路实际的stim-resp的rho与resp-resp的rho

> 取α = 0.05,得到随机生成数据的边界值，进行画图


**电极水平**
![FB(0 05)-stim-resp](https://github.com/user-attachments/assets/61612fb9-b4e7-4738-817f-00967177c3d9)

![FF(0 05)-stim-resp](https://github.com/user-attachments/assets/bb4aacb4-2d51-407c-830f-d8e12be514d6)

![FB(0 05)-resp-resp](https://github.com/user-attachments/assets/5fb9ee03-8917-40b8-8cb4-058925f0dec6)

![FF(0 05)-resp-resp](https://github.com/user-attachments/assets/b4ba825f-2df2-423c-b0b6-5ec42a7d2e9b)

这里我没找到原因为什么得到的resp-resp的rho和之前得到的不一致，没找到代码的问题


## 腹侧和背侧通路结果

![Ventral(0 05)-stim-resp](https://github.com/user-attachments/assets/10f59d0d-fcf3-4f6c-9fb9-1f925da88671)

![Dorsal(0 05)-stim-resp](https://github.com/user-attachments/assets/f5735d54-1e9b-4d47-bc85-60fc84640a92)

![Ventral(0 05)-resp-resp](https://github.com/user-attachments/assets/ee943269-4a6b-4a0f-b61b-ed62686c2ab8)

![Dorsal(0 05)-resp-resp](https://github.com/user-attachments/assets/38d90e36-e0f3-4b77-9f1a-c13b1bd43f1e)

# 2025/2/26

## phase-amp结果更新

**使用傅里叶变换的电极水平结果**

![电极水平的相位结果](https://github.com/user-attachments/assets/e3c7b7e1-c53e-4386-b5fb-7612434e10fa)

**使用傅里叶变换的被试水平结果**

![被试水平的相位结果](https://github.com/user-attachments/assets/bc9ffd0a-86b2-4f0a-a8ce-6f5af4e81164)

**使用傅里叶变换的各被试结果**

![各被试结果](https://github.com/user-attachments/assets/c9010885-fcb6-486b-8193-719bd39c5106)


![各被试结果2](https://github.com/user-attachments/assets/3394f29a-8dd4-42a7-a944-8823cdac8a74)


**使用希尔伯特变换的电极水平结果**

![使用Hilbert得到的结果](https://github.com/user-attachments/assets/f221287f-f859-4dd1-b639-f9a2793faaaa)


## power-amp结果更新

**使用傅里叶变换的电极水平结果**

![电极水平的功率结果](https://github.com/user-attachments/assets/cfc5e9c6-c97a-4149-9fe7-bc035bcd39c3)

**使用傅里叶变换的电极水平结果（单极）**

![电极水平的单极功率结果](https://github.com/user-attachments/assets/b42ca6a5-819d-42db-8509-5d993b4956f4)

# 2025/2/28

## 被试补充

'g_chenhuihua_141017','g_lanchen_190902','g_lishaowen_150407','g_liweidao_141231','g_tanjianjun_150106','s_panyiyun_180913'

## 电极分布

![g_chenhuihua_141017](https://github.com/user-attachments/assets/ce1e9e58-1f21-440c-ac5f-dc76feee5607)

![g_lanchen_190902](https://github.com/user-attachments/assets/4dddbd4f-112c-4f36-8075-1e676e79096a)

![g_lishaowen_150407](https://github.com/user-attachments/assets/d0d7781a-d3ca-4f0e-aed1-d9dac0347bd1)

![g_liweidao_141231](https://github.com/user-attachments/assets/0eeadca1-8310-477c-97e1-3df886945d26)

![g_tanjianjun_150106](https://github.com/user-attachments/assets/0ce872af-6699-4a70-91f3-83cb7df694cd)

![s_panyiyun_180913](https://github.com/user-attachments/assets/ac661bbe-ce7d-4e6b-828a-4e2d3774696f)

## 被试补充后结果更新

**电极水平Phase结果**

![新增被试后的phase结果](https://github.com/user-attachments/assets/cebc6f14-726a-46a5-a6a5-d6192b41ed45)


**电极水平Power结果**

![新增被试后的power结果](https://github.com/user-attachments/assets/deb8cefe-bb62-4e5a-b107-f06d0636fc10)

**新增被试的Phase结果**

ventral FB
***

![新增被试ventral](https://github.com/user-attachments/assets/6b23b42e-f43e-461e-a929-aaf149120db9)


hierarchy FB
***

![新增被试hierarchy](https://github.com/user-attachments/assets/380b48b3-33f9-432a-a22b-dffa081f3658)

# 2025/3/12

## 结果更新-使用ecHT获取phase和power

**phase-amplitude**

**电极水平**

![image](https://github.com/user-attachments/assets/31fc7fa4-07d9-4ce6-ad48-92370b727e9a)

**被试水平**

![image](https://github.com/user-attachments/assets/b19ad7a6-26ea-461a-a4a5-808531cb6c81)

**power-amplitude**

**电极水平**

![image](https://github.com/user-attachments/assets/7363559a-f4fa-4f34-b1c9-c3f624721639)


**被试水平**

![image](https://github.com/user-attachments/assets/7ce6be69-7f48-4dd8-8afa-97729cbc972b)


# 2025/3/28

## 相位分箱后，good phase和bad phase的ccep差异

**分箱结果**

![image](https://github.com/user-attachments/assets/6820684e-b21f-4a45-97a8-595a58940a31)


**ccep**

> 这部分结果在做试次平均前，每个trial都减各自的基线，基线窗口为[-0.1,-0.01]s

> ttest做的是单尾检验


**被试水平**

![image](https://github.com/user-attachments/assets/e13886e8-7072-49f2-bac8-db04593b655e)

![2dcece4dcd400a321d6e6071466f039](https://github.com/user-attachments/assets/b33dfa0e-099f-4c0c-bd53-fbac9d02778f)

![b713704707de7aaefdde6893f444314](https://github.com/user-attachments/assets/1e2e6d28-91e9-4fe2-8cce-21a37c55f756)


**电极水平**

![image](https://github.com/user-attachments/assets/97708bc3-d532-43ed-a7fd-07e8911ee7bc)

![60a0c9e9f4e914b38cc19e0516c2636](https://github.com/user-attachments/assets/9939afc8-b0fa-4d2d-8f53-739316b59216)

![3f927c7dc5ad72fcfc127f9f62266b8](https://github.com/user-attachments/assets/62ff383b-a99c-496b-af58-f26f1f8b8e8a)


> 这个结果是未在试次水平减基线，而是在分箱后，对每个分享内的被试做减基线的操作，基线窗口为[-0.1,-0.01]s

![image](https://github.com/user-attachments/assets/c4ab0270-6efa-4cc2-b0c4-56fe82fc9bab)



