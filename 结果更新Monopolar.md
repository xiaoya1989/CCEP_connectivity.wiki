# 2025/05/14

## Monopolar重参考电极选择

![image](https://github.com/user-attachments/assets/03e531f8-a8e5-4844-a135-d856686243e8)

## 数据处理

***

->step1：Re-refer 选择上一步骤得到三个响应电极，将每个电极的epoch数据减去三个响应电极的平均数据

->step2：BaselineCorrect 滤工频+基线校正

->step3：MeanTrial 将Even和Odd的epoch数据平均trial

->step4：DetectN1 找出有N1的电极对，删除其中电极距离少于15mm的电极对和电刺激极性不明的电极对

->step5：Cluster 找出阳性和阴性刺激下都有N1的电极对，做聚类


**选择在Visual有电极植入的被试38名，有效电极对一共176484对**

![image](https://github.com/user-attachments/assets/55bbad54-aa9e-477e-a762-9a715cda1f81)

***

**找出ventral feedforward、ventral feedback、dorsal feedforward、dorsal feedback的电极对**

early = {'V1d','V1v','V2d','V2v','V3d','V3v'};

hld = {'IPS0','IPS1','IPS2','IPS3','IPS4','IPS5'};

hlv = {'hV4','VO1','VO2','LO1','LO2','TO1','TO2'};


ventral feedforward: early -> hlv

ventral feedback: hlv -> early

dorsal feedforward: early -> hld

dorsal feedback: hld -> early

![image](https://github.com/user-attachments/assets/85987d35-cb6c-46be-a02c-de6368fbd511)


## 皮层深度划分

![image](https://github.com/user-attachments/assets/93892ab6-462d-4019-9c6f-5d235e11b4df)


### Electrode Pair Distribution Under Anodic Stimulation

| Region     | deep2deep | deep2superf | superf2superf | superf2deep | **Sum** |
|------------|----------:|------------:|--------------:|------------:|--------:|
| VentralFF  | 197       | 135         | 116           | 170         | **618** |
| VentralFB  | 143       | 109         | 70            | 39          | **361** |
| DorsalFF   | 176       | 75          | 106           | 146         | **503** |
| DorsalFB   | 51        | 12          | 102           | 105         | **270** |

![image](https://github.com/user-attachments/assets/3da3b949-e959-4452-8389-8c4b776153a1)


### Electrode Pair Distribution Under Cathodic Stimulation

| Region     | deep2deep | deep2superf | superf2superf | superf2deep | **Sum** |
|------------|----------:|------------:|--------------:|------------:|--------:|
| VentralFF  | 220       | 138         | 102           | 170         | **630** |
| VentralFB  | 147       | 110         | 79            | 55          | **391** |
| DorsalFF   | 195       | 69          | 105           | 154         | **523** |
| DorsalFB   | 43        | 6           | 99            | 108         | **256** |

![image](https://github.com/user-attachments/assets/c5a59324-0aa7-4546-8841-6a04b3439735)

## Pre-stimulus & post-stimulus

**->这部分修改了post-stimulus的时间窗，原先固定为12ms ~ 124ms，现在使用的是每个被试各自Cluster1的窗口（大约是12ms ~ 78ms）**

### Ventral FF

**Phase**

![image](https://github.com/user-attachments/assets/a591e577-7dee-4c9b-a118-0486db3a952d)

**Power**

![image](https://github.com/user-attachments/assets/559906ce-c898-4c29-b965-6458f734a105)

### Ventral FB

**Phase**

![image](https://github.com/user-attachments/assets/f9b87e7d-93f0-4372-a6b5-91f6adbce009)

**Power**

![image](https://github.com/user-attachments/assets/691c75f9-660e-49c3-b53f-9fe31dd0e505)

### Dorsal FF

**Phase**

![image](https://github.com/user-attachments/assets/1154684e-5a5e-4d57-bd35-0493ecc137fb)

**Power**

![image](https://github.com/user-attachments/assets/3f9d13f2-be4e-435b-a697-b0c77da924e4)

### Dorsal FB

**Phase**

![image](https://github.com/user-attachments/assets/52ed3787-7ec1-4d39-b0e8-149016aa1aad)

**Power**

![image](https://github.com/user-attachments/assets/0ed4606f-402e-4bc6-918e-03b997105f0f)


# 2025/05/16

**1.修改了post-stimulus的时间窗，固定为10ms ~ 250ms**

**2.修改了替代位点的选择**

### Phase

**Ventral FF**

![image](https://github.com/user-attachments/assets/3278815c-ea76-4375-a4c4-e8eec078d4b0)

**Ventral FB**

![image](https://github.com/user-attachments/assets/c1d59473-7886-42a6-a685-57221e92488b)

**Dorsal FF**

![image](https://github.com/user-attachments/assets/2d873dce-b4bc-4f94-9eb6-8c6840c1a530)

**Dorsal FB**

![image](https://github.com/user-attachments/assets/f5b765c7-5b00-4f39-9c96-e0e137081e66)


### Power

**Ventral FF**

![image](https://github.com/user-attachments/assets/363c5beb-a307-4e42-a6e3-c00aff1645e1)

**Ventral FB**

![image](https://github.com/user-attachments/assets/d2b8d108-c3b4-4dca-9a4f-0da3fdbd9abf)

**Dorsal FF**

![image](https://github.com/user-attachments/assets/47272ca9-6af0-4a1b-8fd5-84dbe54f4da6)

**Dorsal FB**

![image](https://github.com/user-attachments/assets/69c28ee7-5100-41b1-af98-bd555582ac97)



### 电极深度的分布
deep -0.3<GMPI<0.5
superf 0.5<GMPI<1.3 

**Electrode Pair Distribution Under Anodic Stimulation**

| Region     | deep2deep | deep2superf | superf2superf | superf2deep |
|------------|----------:|------------:|--------------:|------------:|
| ventralFF  | 23        | 24          | 18            | 21          |
| ventralFB  | 4         | 3           | 10            | 8           |
| dorsalFF   | 19        | 10          | 8             | 11          |
| dorsalFB   | 1         | 2           | 4             | 2           |

**Electrode Pair Distribution Under Cathodic Stimulation**

| Region     | deep2deep | deep2superf | superf2superf | superf2deep |
|------------|----------:|------------:|--------------:|------------:|
| ventralFF  | 21        | 24          | 15            | 17          |
| ventralFB  | 7         | 6           | 13            | 9           |
| dorsalFF   | 17        | 11          | 8             | 14          |
| dorsalFB   | 1         | 1           | 3             | 1           |
