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


# 2025/05/19

**1.修改了post-stimulus的时间窗，固定为12ms ~ 124ms(和bipolar时的一致)**

**2.得到了bipolar的极性结果**

## Monopolar

**Phase**

![ventralFF_phase](https://github.com/user-attachments/assets/2c5502c0-e233-4bc7-ac8b-d3fe392a880e)

***

![ventralFB_phase](https://github.com/user-attachments/assets/fdf01aac-3dcc-46cc-ad19-c1994f7cebe7)

***

![dorsalFF_phase](https://github.com/user-attachments/assets/aac36e13-2e91-4cd6-9fcc-3ec2207b5593)

***

![dorsalFB_phase](https://github.com/user-attachments/assets/1a6f1e69-731a-43f8-a344-93ffeccf2ec7)

**Power**

![ventralFF_power](https://github.com/user-attachments/assets/de9cdabd-32bd-4432-be19-cc80eccd5d24)

***

![ventralFB_power](https://github.com/user-attachments/assets/4920fb62-6627-42ed-a6a4-1219e6293f08)

***

![dorsalFF_power](https://github.com/user-attachments/assets/71b9df80-d9bf-4f75-abc0-2c1b7eaa15d9)

***

![dorsalFB_power](https://github.com/user-attachments/assets/be9f6721-a8cf-4f4e-af72-ed9aa74926b5)


## Bipolar

**Phase**

![ventralFF_phase](https://github.com/user-attachments/assets/40c42bf5-ebb1-4640-8936-82ee2077fc95)

***

![ventralFB_phase](https://github.com/user-attachments/assets/932d31ff-5b97-4df4-ad1b-aec0ecd846d8)

***

![dorsalFF_phase](https://github.com/user-attachments/assets/1ec15b5b-2301-4c4b-b804-a210d942371c)

***

![dorsalFB_phase](https://github.com/user-attachments/assets/083060cc-8290-4992-86b0-4051d3a89272)

**Power**

![ventralFF_power](https://github.com/user-attachments/assets/49dbd190-9f6c-4a62-9df8-0c057846480b)

***

![ventralFB_power](https://github.com/user-attachments/assets/5dc4051f-168e-416f-8869-2db27c0bd58e)

***

![dorsalFF_power](https://github.com/user-attachments/assets/9bef0709-320f-4331-a2c3-c8d3de742838)

***

![dorsalFB_power](https://github.com/user-attachments/assets/e9f97ff0-4c90-44f2-b1a7-eb70fae7bf4d)



***

**1.仅挑选了阴性阳性均存在N1也都在Cluster1中的电极对**

## Monopolar更新

**Phase**

![ventralFF_phase](https://github.com/user-attachments/assets/7e5f391b-57f0-4944-9dd1-c459e95fcd78)

***
![ventralFB_phase](https://github.com/user-attachments/assets/a48d4586-65cd-41ed-ad48-22ae9cfc8eaa)

***
![dorsalFF_phase](https://github.com/user-attachments/assets/1a7498df-f741-4b2d-a880-1e92e599642e)

***
![dorsalFB_phase](https://github.com/user-attachments/assets/05a383a8-bd75-4b32-ac4f-951ee1d91762)


**Power**

![ventralFF_power](https://github.com/user-attachments/assets/e6999b53-39df-41f5-8834-72689c9c5d4e)

***
![ventralFB_power](https://github.com/user-attachments/assets/884f3ba7-c7f5-41e6-b0e0-12f5b603448a)

***
![dorsalFF_power](https://github.com/user-attachments/assets/7e3f644a-bdf9-4b3e-b005-f41a405e6f34)

***
![dorsalFB_power](https://github.com/user-attachments/assets/ef4bba03-a2a0-4d66-99f9-80480069069f)


## 频谱范围更新（monopolar）

**Phase**

![ventralFF_phase](https://github.com/user-attachments/assets/4e6ce019-6a62-4b57-9a56-a12aab6bb664)

***
![ventralFB_phase](https://github.com/user-attachments/assets/4cadd1ff-5efc-4c82-8009-eeaff7231b77)

***
![dorsalFF_phase](https://github.com/user-attachments/assets/104a70de-48fa-4ec7-a4c6-79073f098042)

***
![dorsalFB_phase](https://github.com/user-attachments/assets/b6694301-614f-4174-9f18-4901e7803708)


**Power**

![ventralFF_power](https://github.com/user-attachments/assets/cd09b780-fdf8-44c7-8119-8111b581f583)

***
![ventralFB_power](https://github.com/user-attachments/assets/176bc902-dc0b-4907-8f04-6ed33d57f71d)

***
![dorsalFF_power](https://github.com/user-attachments/assets/4c5ea16a-0215-4b08-a74c-8b2efe627b15)

***
![dorsalFB_power](https://github.com/user-attachments/assets/4b0dae41-9618-4133-b012-7e811ed9d372)



## 合并数据后结果（monopolar）

**Phase**

->不分前馈和反馈

![phase](https://github.com/user-attachments/assets/346c6e3a-c6c5-4ae0-87d5-d553cfa8dccd)

->前馈

![phase_FF](https://github.com/user-attachments/assets/960f7e16-fef5-4bb7-93f6-258382a60bf3)

->反馈

![phase_FB](https://github.com/user-attachments/assets/2cf4e3bb-ff36-42f2-a05c-85ec5091fa0e)


**Power**

->不分前馈和反馈

![power](https://github.com/user-attachments/assets/b46e4eb3-b6f4-4abb-ad15-92dd86395da8)

->前馈

![power_FF](https://github.com/user-attachments/assets/65312de7-f5a1-4f17-a725-9e026372d2e8)

->反馈

![power_FB](https://github.com/user-attachments/assets/779b573f-c877-4c5c-a1c3-2f7f4c8048fa)


## 频谱范围更新（bipolar）

**Phase**

![ventralFF_phase](https://github.com/user-attachments/assets/a7dd1290-6dc8-4133-8485-ba67aab66631)
***
![ventralFB_phase](https://github.com/user-attachments/assets/3263947c-9789-4ea6-9390-543deff051f7)
***
![dorsalFF_phase](https://github.com/user-attachments/assets/c0aa0dbb-6dc2-4168-b676-e73a01af09d9)
***
![dorsalFB_phase](https://github.com/user-attachments/assets/f8fc1ee7-d4ed-496a-9e05-834c71ab22e3)

**Power**
![ventralFF_power](https://github.com/user-attachments/assets/025e6b47-1cbe-47de-917d-78c777ea9193)
***
![ventralFB_power](https://github.com/user-attachments/assets/c1d1d125-0177-466b-863b-016a0608c0a5)
***
![dorsalFF_power](https://github.com/user-attachments/assets/eb91285e-d351-49e4-9fbf-5d55975e28e0)
***
![dorsalFB_power](https://github.com/user-attachments/assets/b5a400e1-106e-4069-a985-feb1de0c18ce)


## 合并数据后结果（bipolar）

**Phase**

->不分前馈和反馈

![phase](https://github.com/user-attachments/assets/66650128-b028-4fe4-b6df-1437b3c25b74)

->前馈

![phase_FF](https://github.com/user-attachments/assets/606ca339-8ed6-4262-9fe8-1238515b0a22)

->反馈

![phase_FB](https://github.com/user-attachments/assets/7d7062e6-0632-4427-934e-56789dd85403)

**Power**

->不分前馈和反馈

![power](https://github.com/user-attachments/assets/533d4f3f-5a4d-4d05-8220-5d3d0aaae808)

->前馈

![power_FF](https://github.com/user-attachments/assets/6d021a6a-81d8-4df4-b878-b04f2c84f05e)

->反馈

![power_FB](https://github.com/user-attachments/assets/6f58da71-b7f0-4474-a764-fbcde895e47f)


# 2025/05/20

## Bipolar ccep结果

**原始数据（不人为将N1转为正值）**

->不分前馈和反馈

![ccep_allpair](https://github.com/user-attachments/assets/40d735d4-5a2d-48bb-abc8-a9c71e09c945)

->前馈和反馈

![FF_FB](https://github.com/user-attachments/assets/8742b1a3-278d-443f-bdf2-c78cad5ec568)

->腹侧和背侧通路

![ccep_original](https://github.com/user-attachments/assets/ff71971b-8d1a-4605-a206-fc973f5d7b4c)


**转换后数据（人为将N1转为正值）**

->不分前馈和反馈

![ccep_allpair_turn2pos](https://github.com/user-attachments/assets/a6f832d4-5897-407a-add5-523ae541e416)

->前馈和反馈

![FF_FB_turn2pos](https://github.com/user-attachments/assets/2528e5f0-71e9-429d-b2af-0d49d5e375a4)

->腹侧和背侧通路

![ccep_turn2pos](https://github.com/user-attachments/assets/c377d569-03ad-48d3-ad06-6093ef708f06)