## 候选列表格式说明

### 位置及变异信息

* 实例

|CHR|POS|ID|REF|ALT|VarType|Allele|
|----- | ----| ----|----- | ----| ----|----|
|1|987189|rs540580770|C|T|snv|T|


* 列说明

|列|说明|
|:----:|----|
|CHR|染色体|
|POS|染色体坐标|
|ID|发生变异的位置在dbsnp或COSMIC中对应记录的ID，没有则标注为点`.`|
|REF|参考基因组序列，`POS`对应序列最左边的碱基坐标|
|ALT|变异，单个样本或多个样本在`POS`位置检测出的不同于`REF`的序列，有多个时用逗号分隔|
|VarType|变异类型，分为SNV和InDel，此处的VarType与下一个域 `Allele` 对应|
|Allele|等位基因，后续的等位基因频率，功能影响等注释都是描述该等位基因|

* 推荐筛选操纵

	1. 利用Excel自带筛选功能，筛选特定的`变异类型`的记录
	2. 利用Excel自带筛选功能，筛选特定的`染色体`的记录
	3. 利用Excel自带筛选功能，筛选特定的`坐标`的记录
	4. 利用Excel自带筛选功能，筛选特定的`ID`的记录

![位置和变异信息](http://i.imgur.com/K79ez7y.gif)

> 备注
> * 标注ID的时候只考虑了位置，如果数据库中在该坐标有变异，则标注数据库中记录的ID，变异类型不一定相同；对于InDel只要InDel区域与数据库中的变异记录位置有overlap，则标注出；
> * 候选列表中的基因型沿用VCF格式的规范，使用`0/0`表示纯合的REF，`0/1`表示杂合变异，`1/1`表示纯合变异，其中的0,1,2等编码规则为：REF，ALT从左到右依次编码为0,1,2,...（1代表ALT中第一个allele，2代表ALT中第二个allele，……），看到对应的编码即能对应上实际的基因型；
> * 候选文件中的行数不等于变异位点数，因为每一行记录一种allele， 即“CHR:POS:REF:ALLELE”是唯一的，对应ALT有多个时，将分成多行记录

### 群体频率数据库

* 实例

|\# of databases (AF>0.005)|KG|ESP|PVFD|IN-HOUSE-1|IN-HOUSE-2|IN-HOUSE-3|CG|HapMap|Wellderly|ExAC|
|----|----- | ----| ----|----- | ----| ----|----|----- | ----| ----|
|0|0.0006|0.0002|0.0005|0.0005|-1|-1|-1|-1|-1|0.00074549|


* 列说明

|信息列|说明|
|:----:|----|
|\# of databases (AF>0.005) |数据库数，根据后续10个群体频率库中有多少个数据库记录的等位基因频率大于设定的阈值（默认为0.005）进行标注，可用于进行快速的筛选操作，后续10列分别给出每个群体数据库中记录的等位基因频率，对应群体中没有携带该等位基因时标注为'-1'|
|KG|公共数据库, ~2500 WES/WGS，包括多个群体，参考[这里](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/README_populations.md)|
|ESP|公共数据库, ~6500 WES，群体包括`非裔美洲人`和`欧裔美洲人`|
|PVFD|BGI内部数据库, ~1000 WES/WGS，亚洲群体，包括银屑病700个正常对照样本，千人计划中的BGI亚洲样本（实际使用323个）|
|IN-HOUSE-1|BGI内部数据库, ~1000 WES，群体为二型糖尿病对照|
|IN-HOUSE-2|BGI内部数据库, ~1000 WES，群体为二型糖尿病患者|
|IN-HOUSE-3|BGI内部数据库, ~200 WGS， 样本为自闭症trio家系|
|CG|公共数据库, 51 WGS，样本来自[CG官网public data: 69 Genomes Data](http://www.completegenomics.com/public-data/69-genomes) (家系只随机取了其中的一个样本)|
|HapMap|公共数据库, 270 WGS，多群体|
|Wellderly|公共数据库, 454 WGS，样本为健康老人（年龄大于85岁，没有慢性病史），美国人,参考[这里](https://www.scripps.org/news_items/4757-scripps-wellderly-genome-resource-now-available-to-researchers)|
|ExAC|公共数据库, ~60,000 WES，多群体|

* 推荐筛选操纵

	1. 快速筛选：过滤掉`# of databases (AF>0.005)`大于N的记录，则剩下的变异在后续10个数据库中 有N个数据库对应的AF>0.005,建议N可以是0，1，2，3；
	2. 精确筛选：针对不同的数据库选择阈值进行筛选，留下符合条件的记录，推荐阈值0.005，可根据疾病及数据库的特点进行调整；


![群体频率数据库](http://i.imgur.com/5vBh7f5.gif)

### BGI内部芯片信息
* 实例

|SureSelect_Human_All_Exon_V1|SureSelect_Human_All_Exon_V2|SureSelect_Human_All_Exon_50Mb|SureSelect_Human_All_Exon_V4|SureSelect_Human_All_Exon_V4+UTRs|SeqCapEZ_Exome_v2.0|SeqCapEZ_Exome_v3.0|
|----|----- | ----| ----|----- | ----| ----|
|19|702|274|21|6|643|48|

* 列说明

|信息列|芯片厂商|芯片大小|BGI内部样本数|
|:----: |----|----|----|
|SureSelect_Human_All_Exon_V1|Agilent|38.00Mbp|71|
|SureSelect_Human_All_Exon_V2|Agilent|44.00Mbp|1103|
|SureSelect_Human_All_Exon_50Mb|Agilent|50.00Mbp|390|
|SureSelect_Human_All_Exon_V4|Agilent|51.00Mbp|27|
|SureSelect_Human_All_Exon_V4+UTRs|Agilent|71.00Mbp|7|
|SeqCapEZ_Exome_v2.0|NimbleGen|44.1Mbp|1026|
|SeqCapEZ_Exome_v3.0|NimbleGen|64Mbp|82|

* 推荐筛选操纵
	
	1.  针对不同的芯片选择阈值进行筛选，留下符合条件的记录，推荐阈值20，即留下小于等于20的记录

![BGI内部芯片信息](http://i.imgur.com/rLMjhbG.gif)

> 备注
> * 当过滤掉群体高频的位点后，BGI内部芯片信息主要用于去除系统假阳性变异，如果某变异在群体中罕见，却在内部芯片样本中比很高，则倾向于认为该变异是系统假阳性，建议过滤掉
> * BGI内部芯片信息仅供非盈利合作项目使用


### 有害性预测
* 实例

|\# of tools (predicted harmful or conserved)|SIFT|PolyPhen2_HDIV|PolyPhen2_HVAR|LRT|MutationTaster|MutationAssessor|FATHMM|GERP_plus|PhyloP|SiPhy|Gerp|PhastCons|GWAWA|
|----|----|----|----|----|----|----|----|----|----|----|----|----|-----|
|6|0.03|0.979|0.92|0.000074|0|4.06|2.16|3.74|0.783|11.0086|3.74|0.997|0.42|
 

* 说明


|信息列|说明|
|----|:----|
|\# of tools (predicted harmful or conserved)|The number of hazard prediction tools that have predicted the variant as a deleterious mutation|
|SIFT|Deleterious(<0.05)|
|PolyPhen2_HDIV|Probably damaging (>=0.957), possibly damaging (0.453<=pp2_hdiv<=0.956); benign (<=0.452)|
|PolyPhen2_HVAR|Probably damaging (>=0.909),possibly damaging (0.447<=pp2_hdiv<=0.909); benign (<=0.446)|
|LRT|-|
|MutationTaster|-|
|MutationAssessor|Deleterious(>1.938)|
|FATHMM|