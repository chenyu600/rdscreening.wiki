# 单基因疾病研究与应用参考手册

标签（空格分隔）： 单基因疾病 参考手册 BGI

---
[中文版 Chinese version](https://github.com/chenyu600/rdscreening/wiki/rdscreening_chinese_manual-v20151001)   
[英文版 English version](https://github.com/chenyu600/rdscreening/wiki/rdscreening_english_manual-v20151001)

---
[TOC]
---
基于家系的单基因疾病研究策略如下图所示，包括五个主要阶段，前期准备，建库测序，信息分析，筛选解读和验证，每个阶段的工作都非常重要。接下来将分别介绍每个阶段的具体内容和注意事项。

![research_strategy](http://i.imgur.com/PXLshej.png

##前期准备
前期准备指开展NGS测序分析前进行的一系列准备和调研工作，目的是充分了解家系和疾病相关信息，制定合理的研究策略。可以从以下方面对重要信息进行整理：
### 系谱分析(pedigree analysis)
该部分要求根据患者家系情况绘制系谱图，并运用遗传学基本原理对系谱进行分析，观察疾病的遗传规律，判断遗传病的遗传方式。

* 常染色体显性遗传的判断
1. 通常每一代都有患者（可能由于一定的外显率或者未到发病年龄而使某一代没有患病个体）；
2. 男女患者的比例接近；
3. 通常男女患者严重程度接近；
 
* 常染色体隐性遗传的判断
1. 患病个体的父母通常不患病；
2. 近亲结婚家系通常都是患的隐性病；
3. 男女患者比例接近；
4. 男女患者症状严重程度相同；
5. 非近亲结婚家系内患者数较少，甚至可能只有一个患者，而表现为散发。

* 伴X连锁显性遗传病判断
1. 从家系图上看不到疾病从患病男性传递至患病男性；
2. 患病男性的女儿都患病，儿子通常不患病；
3. 患病女性的儿子和女儿患病概率相同；
4. 一般男性发病比女性早且严重，有些疾病对男性来讲可能是致命的或直接导致患病男性胎儿的流产（原因：患病女性拥有一个正常的等位基因）。

* 伴X连锁隐性遗传病的判断
1. 家系图上看不到疾病从患病男性传递给患病男性；
2. 非近亲结婚的家系通常只有男性患病；

* 伴Y连锁遗传病的判断
1. 家系内只有男性患者；

> 说明：
	伴X连锁显性遗传和常染色体显性遗传有时难以分辨；
	使用外显子测序时，并不是所有的芯片都能很好的染色体上研究所关注的基因，选择芯片是需了解清楚；

### 临床表征
该部分要求如实记录患者家系中各成员的临床表征，目的是准确的鉴定所患的疾病，同时为后续的解读工作提供详实的信息。
> 说明：
	如果研究者不是相关专业的医生，与医疗机构的临床专科医生或遗传咨询医生合作将有助于即将进行的研究。合作可以使研究者在短时间内快速了解该遗传病，也可以使其有机会接触更多的该种遗传病的家系。

### 疾病调研
该部分要求全面的了解所关注的疾病，包括疾病的定义、流行病学数据（发病率）、疾病分类（亚型）、已知基因和变异、机制与功能、未解决的问题等，这些信息对研究策略的选择，致病变异的筛选和解读非常重要。
> 说明：
	该部分信息对致病变异的筛选和解读非常关键，所调研的信息建议不断积累完善。
	推荐资源：OMIM，LOVD，HGMD，ClinVar, 专业数据库，文献等。

### 已知基因排查
该部分要求基于调研的结果对已知致病基因进行排查，在排查完已知致病基因后，如果没有找到致病基因再进行测序研究，这样可以避免经费和人工的浪费，也更可能获得新的科学发现。

* 常规PCR+Sanger测序
适用于已报道致病基因少且小，否则成本、成功率、时间不划算
* 连锁定位
适用于有多个致病基因、区域报道的疾病；要求有较大的家系，定位到一个新的区域，相当于排除了已知的所有信息；若定位到一个区域，相当于排除了其他的区域信息；
* 直接测1个样本外显子序列
选择捕获平台，主要参考所选用平台设计用的数据库是否对要排查的基因有很好的覆盖，少数无法覆盖的还是需要用常规PCR+Sanger测序补洞

> 说明：
	排查工作很重要，是否进行排查还需要考虑实际情况，如果已知基因数目很多，经费和人工投入很大，也可以选择不做排查

### NGS测序样本选择
本部分要求基于前期准备阶段了解到的信息，选择用于测序的样本。目标是既满足研究的需要，又经济合理。不同的家系，样本选择策略有所不同。

* 样本选择的通用原则（这些原则适用于各种遗传方式):
1. 优先选择case；
2. case之间亲缘关系尽量远；
3. case尽量选择表型严重、症状典型且一致的患者，如先证者；
4. control尽量选择和所有case都有亲缘关系（因为case之间取交集的部分主要来自同一个祖先，因此该祖先对case交集部分的过滤作用较强）；
5. 避免case的表型正常的兄妹作为control，避免case的表型正常的子代作为control，control尽量选择父辈或祖辈(理由：对于发病年龄不确定或晚发病的疾病，尽量选择年龄大的表型正常的个体作为control。)；

* 常染色体显性遗传家系样本选择原则：
1. 通常情况建议家系内选2~4个case，1~2个control；
2. 若考虑de novo突变，则建议选择先证者及其父母；
3. 若有所分析家系有准确的连锁定位区，则可选择更少的样本，有时只需要1个case；

* 常染色体隐性遗传家系样本选择原则：
1. 通常情况建议家系内选1~3个case，1~2个control；
2. 若考虑是复合杂合致病，建议选择较多的样本，如2~3case，1~2control；
2. 若是近亲家系考虑纯合致病，可通过纯合子定位快速锁定到较小的区域，通常可以选择更少的样本，如1~2个case，0~1个control；
* X连锁遗传家系样本选择原则：
1. 如果能够确定为X连锁显性遗传病，则可以只选1-3个case。
2. 优先选择患病男性作为case。原因：男性患者为X染色体的半合子，测序时X染色体上的SNP都是纯合SNP。而纯合SNP的假阳性率相比杂合SNP要低。
3. 如果做过连锁定位，则可以只选1-2个case。

* 常染色体显性遗传家系样本选择原则：

> 说明：
	以上样本选择策略均是在老师样本数充足、研究经费充裕以及所选样本DNA可获得的情况下制定的，在实际操作时，则应根据实际情况，具体问题具体分析；
	以上样本选择策略均只考虑单个家系内进行研究，如果要不同家系混合分析，需考虑疾病的异质性问题，尽量将表型一致的家系样本放到一起分析；
	散发样本如果考虑de novo突变，建议选择患者及其父母进行测序；

###前期准备小结
|遗传方式|家系/疾病特点|样本选择建议|
|----- | ----| ----|
|AD|通常情况|2~4个case，1~2个control|
|AD|De novo|case, case normal parents|
|AD|有定位区|1~2case|
|AR|通常情况|1~3个case，1~2个control|
|AR|复合杂合致病|2~3case，1~2control|
|AR|近亲婚配，纯合致病|1~2个case，0~1个control|
|XL|通常情况|1~3case|
|XL|有定位区|1~2case|

##建库测序
建库测序指对选定的家系样本进行高通量测序的过程，通常涉及捕获平台和测序平台的选择，目的是通过测序获得供下游信息分析使用的碱基序列数据。

### 测序平台
测序平台主要指二代测序平台，通常有Illumina，Complete Genomics，Ion proton三个平台作为选择，每一个测序平台都有多款测序仪，不同的测序平台具有不同的特点，研究人员可以根据具体的项目情况进行选择。

> 说明：
	该部分主要

### 捕获平台
捕获平台主要指全外显子捕获平台，通常有Agilent SureSelect_Human_All_Exon，BGI Exome， NimbleGen SeqCapEZ_Exome，三个平台作为选择。每个捕获平台都有多款捕获芯片，不同的捕获芯片具有不同的捕获区和性能，研究人员可以根据具体的项目情况进行选择。
> 说明：
	该部分主要

##信息分析
信息分析部分通常有自动化流程完成，包括比对处理，变异检测和注释，三个主要分析内容。信息分析的结果将作为筛选解读的对象，不同的流程具备不同的特点，其结果用于筛选和解读，存在效率上的差别。

> 说明：
BGI开发的单基因病分析流程适用于家系水平的单基因病致病基因发现研究，主要基于Illumina平台的人全外显子组测序或全基因组测序数据，通过序列比对，变异检测（包括SNP/InDel），注释筛选等分析过程，得到候选致病变异。具有以下特点：
（1） 流程封装了整个单基因病信息分析过程，提供了自动化的一键式操作；
（2） 流程整合多种比对、变异检测工具，提供高质量的变异结果；
（3） 流程适用于各种孟德尔遗传模式的家系分析，包括染色体显性遗传（AD），常染色体隐性遗传（AR），X染色体连锁遗传（XL）；
（4） 自主开发的筛选标签，使筛选过程更加高效便捷，可快速确定候选致病变异；


##筛选解读
筛选解读指基于医学遗传学基本理论和测序数据的特点，对变异信息进行一系列过滤，最终得到可能与所研究疾病相关的变异集，对这部分变异集进行证据搜集，结合患者临床表征，按照规则对变异的致病性进行判定，评估其与所研究家系的疾病或临床表型之间的关系的过程。筛选解读的结果将作为候选，通过进一步的验证进行确认。


### 群体罕见
考虑单基因疾病发病率低，通常属于罕见病，致病变异在正常群体中通常不携带或频率很低，所以在筛选单基因疾病候选变异时，可以过滤掉群体频率较高的变异。
> 说明：
    通常推荐使用的低频阈值为小于等于0.005，即变异后的等位基因在群体中的携带率小于等于千分之五。需要注意的是，不同的疾病的发病率高低不同，可以基于调研的结果进行调整。设置为0.005时，如果是显性遗传，则发病率约为5/1,000；如果是隐性遗传，则发病率约为0.005的平方，即2.5/100,000。

### 功能影响
考虑单基因疾病患者临床表征通常很严重，常会致死、致畸、致残，倾向于认为致病变异严重影响基因的转录和翻译过程，所以在筛选单基因疾病候选变异时，可以优先关注功能影响严重的变异，如transcript_ablation，splice_acceptor_variant，splice_donor_variant，stop_gained，frameshift_variant，stop_lost，missense_variant等。

> 说明：
	通常将落在不同基因原件的变异注释成不同的功能影响，如VEP工具会注释出三十多种不同的功能影响，从严重的transcript_ablation到无影响的intergenic_variant。不同的工具注释出来的功能原件在命名上可能不一样，但主要的考虑和意义基本相同，具体使用时可以相互参考进行理解。

### 家系分离
考虑单基因疾病的致病变异倾向于直接影响基因的表达，在一个家系内通常假设疾病完全外显，基因型和表型在家系中呈现共分离，即家系成员中的患者都携带致病基因型，正常人都不携带致病基因型。

> 说明：
   通常疾病是复杂的，即使是单基因疾病的发生也受到很多因素的影响，呈现出不同的特点，如不完全显性遗传，共显性遗传，遗传异质性，延迟显性，基因的多效性，外显率，表现度，遗传早现，同一基因可产生显性和隐性突变，遗传印记，从性遗传，限性遗传，X染色体失活，生殖腺嵌合，拟表型等。在研究具体的家系时，需要具体问题具体考虑。

### 先验预测
考虑到致病变异由于导致某类疾病，通常使生物体的生存状态受到影响，在自然选择的过程中，理论上该致病变异会受到负选择导致对应的基因型频率降低。通过比较基因组的方法找到基因组上保守的区域，理论上认为这些区域功能上十分保守，受到很强的选择作用，一旦发生变异很可能致病。当前有许多生物信息学工具可以对变异进行有害性的预测，不同的工具有不同的特点，使用时需要根据实际情况参考使用。

> 说明：
	基于保守性的有害性预测方法，主要包括两种，一种是基于核酸序列的方法，工具有phastCons，GERP，phyloP等；一种是基于蛋白序列的方法，工具有SIFT，polyPhen等。新的工具不断出现，但需要注意的是，这类工具具有较高的假阳性和假阴性，使用时可以将结果作为标注进行参考，不建议直接用于过滤。


### 基因/变异解读

> 说明：
	该部分主要

##验证
需要对变异所在的基因和变异本身，从遗传学、生物信息学等角度加以考察，并结合相关实验，才能得出与功能（致病性）相关的结论。任何致病性方面的结论得出时都是需要谨慎考虑的。

二代测序的结果需要用Sanger验证；按照优先级先验证最可能的点。

### 遗传学验证
* 家系内验证
* 其他家系或散发患者验证
* 正常人验证

> 说明：
	该部分主要

### 功能验证
* 生物信息学层面
蛋白三维结构预测
* 生物学实验层面
基因产物表达水平研究
基因产物表达的空间研究
基因互作或蛋白互作的研究
动物模型

> 说明：
	该部分主要

##附录
### 候选列表格式说明
#### 位置及变异信息
* 实例

|CHR|POS|ID|REF|ALT|VarType|Allele|
|----- | ----| ----|----- | ----| ----|----|
|1|987189|rs540580770|C|T|snv|T|


* Specification(英文版 English Version)

|field|description|
|----|----|
|CHR|An identifier from the reference genome pointing to a contig in the assembly file|
|POS|The reference position, with the 1st base having position 1|
|ID|Semi-colon separated list of unique identifiers where available. If this is a dbSNP variant it is encouraged to use the rs number(s). No identifier should be present in more than one data record. If there is no identifier available, then there will be dot in this column|
|REF|Each base must be one of A, C, G, T, N (case insensitive). Multiple bases are permitted. The value in the POS column refers to the position of the first base in the String|
|ALT|Comma separated list of alternate non-reference alleles called on at least one of the samples. Options are base Strings made up of the bases A, C, G, T, N (case insensitive)|
|VarType|When the record is a point mutation, it is SNV. When the record is a insertion or deletion, it is INDEL|
|Allele|Allele detected for this position (POS). It should be one of the bases list in the ALT column. There will be several lines of records for the position if more than one alternate is found|

* 说明

|信息列|说明|
|----|----|
|CHR|染色体|
|POS|染色体坐标|
|ID|发生变异的位置在dbsnp或COSMIC中对应记录的ID，没有则标注为点'.'|
|REF|参考基因组序列，`POS`对应序列最左边的碱基坐标|
|ALT|变异，单个样本或多个样本在`POS`位置检测出的不同于`REF`的序列，有多个时用逗号分隔|
|VarType|变异类型，分为SNV和InDel，此处的VarType与下一个域 `Allele` 对应|
|Allele|等位基因|

备注：
> * 标注ID的时候只考虑了位置，如果数据库中在该坐标有变异，怎标注数据库中记录的ID，变异类型不一定相同；对于InDel只要InDel区域内包含数据库中的变异记录，则标注出
> * 候选列表中的基因型沿用VCF格式的规范，使用`0/0`表示纯合的REF，`0/1`表示杂合变异，`1/1`表示纯合变异，其中的0,1,2等编码规则为：REF，ALT从左到右依次编码为0,1,2,...，看到对应的编码即能对应上实际的基因型


####群体频率数据库

* 实例

|\# of databases (AF>0.005)|KG|ESP|PVFD|IN-HOUSE-1|IN-HOUSE-2|IN-HOUSE-3|CG|HapMap|Wellderly|ExAC|
|----|----- | ----| ----|----- | ----| ----|----|----- | ----| ----|
|0|0.0006|0.0002|0.0005|0.0005|-1|-1|-1|-1|-1|0.00074549|

* Specification(英文版 English Version)

|field|description|
|---- |----|
|\# of databases (AF>0.005) |Number of databases in which the allele (present ahead) frequency is >0.005. We used 10 databases (both public and in-house databases) in our pipeline, If no frequency is available, it will present "-1" in the corresponding column|
|KG|public database, ~2500 WES/WGS|
|ESP|public database, ~6500 WES|
|PVFD|BGI in-house database, ~1000 WES/WGS|
|IN-HOUSE-1|BGI in-house database, ~1000 WES|
|IN-HOUSE-2|BGI in-house database, ~1000 WES|
|IN-HOUSE-3|BGI in-house database, ~200 WGS|
|CG|public database, 51 WGS|
|HapMap|public database, 270 WGS|
|Wellderly|public database, 454 WGS
|ExAC|public database, ~60,000 WES|

* 说明

|信息列|说明|
|----|----|
|\# of databases (AF>0.005) |数据库数，根据后续10个群体频率库中有多少个数据库记录的等位基因频率大于设定的阈值（默认为0.005）进行标注，可用于进行快速的筛选操作，后续10列分别给出每个群体数据库中记录的等位基因频率，对应群体中没有携带该等位基因时标注为'-1'|
|KG|公共数据库, ~2500 WES/WGS|
|ESP|供数据库, ~6500 WES|
|PVFD|BGI内部数据库, ~1000 WES/WGS|
|IN-HOUSE-1|BGI内部数据库, ~1000 WES|
|IN-HOUSE-2|BGI内部数据库, ~1000 WES|
|IN-HOUSE-3|BGI内部数据库, ~200 WGS|
|CG|公共数据库, 51 WGS|
|HapMap|公共数据库, 270 WGS|
|Wellderly|公共数据库, 454 WGS
|ExAC|公共数据库, ~60,000 WES|

#### BGI内部芯片信息
* 实例

|SureSelect_Human_All_Exon_V1|SureSelect_Human_All_Exon_V2|SureSelect_Human_All_Exon_50Mb|SureSelect_Human_All_Exon_V4|SureSelect_Human_All_Exon_V4+UTRs|SeqCapEZ_Exome_v2.0|SeqCapEZ_Exome_v3.0|
|----|----- | ----| ----|----- | ----| ----|
|19|702|274|21|6|643|48|

* 说明

|芯片类型|芯片厂商|芯片大小|样本数|
|---- |----|----|----|
|SureSelect_Human_All_Exon_V1|Agilent|38.00Mbp|71|
|SureSelect_Human_All_Exon_V2|Agilent|44.00Mbp|1103|
|SureSelect_Human_All_Exon_50Mb|Agilent|50.00Mbp|390|
|SureSelect_Human_All_Exon_V4|Agilent|51.00Mbp|27|
|SureSelect_Human_All_Exon_V4+UTRs|Agilent|71.00Mbp|7|
|SeqCapEZ_Exome_v2.0|NimbleGen|44.1Mbp|1026|
|SeqCapEZ_Exome_v3.0|NimbleGen|64Mbp|82|

#### 有害性预测
* 实例

|\# of tools (predicted harmful or conserved)|SIFT|PolyPhen2_HDIV|PolyPhen2_HVAR|LRT|MutationTaster|MutationAssessor|FATHMM|GERP_plus|PhyloP|SiPhy|Gerp|PhastCons|GWAWA|
|----|----|----|----|----|----|----|----|----|----|----|----|----|-----|
|6|0.03|0.979|0.92|0.000074|0|4.06|2.16|3.74|0.783|11.0086|3.74|0.997|0.42|
 

* 说明

|信息列|说明|
|---—-|:----|
|\# of tools (predicted harmful or conserved)|The number of hazard prediction tools that have predicted the variant as a deleterious mutation|
|SIFT|Deleterious(<0.05)|
|PolyPhen2_HDIV|Probably damaging (>=0.957), possibly damaging (0.453<=pp2_hdiv<=0.956); benign (<=0.452)|
|PolyPhen2_HVAR|Probably damaging (>=0.909),possibly damaging (0.447<=pp2_hdiv<=0.909); benign (<=0.446)|
|LRT|-|
|MutationTaster|-|
|MutationAssessor|Deleterious(>1.938)|
|FATHMM|Deleterious(<-1.5)|
|GERP++|Deleterious(>3)|
|PhyloP|Deleterious(>2.5)|
|SiPhy|-|
|Gerp||
|PhastCons|Deleterious(>0.6)|
|GWAWA|-|



#### 基因水平相关注释
* 实例

|OMIM|GeneTag|GO_BP|GO_MF|GO_CC|KEGG_Pathway|Proteins_Expression_profiles_of_Normal_Tissue|
|----|----- | ----| ----|----- | ----| ----|
|Neutrophilia, hereditary, 162830 (3)|novel|GO:0006952,defense response\|GO:0007155,cell adhesion\|GO:0007165,signal transduction	|GO:0004872,receptor activity\|GO:0004896,cytokine receptor activity|GO:0005576,extracellular region\|GO:0005886,plasma membrane\|GO:0005887,integral to plasma membrane	|hsa04060,Cytokine-cytokine receptor interaction\|hsa04630,Jak-STAT signaling pathway\|hsa04640,Hematopoietic cell lineage\|hsa05200,Pathways in cancer|"ENSG00000119535" "skin 2" "epidermal cells" "Not detected" "APE" "Supportive"|



* 说明

|信息列|说明|
|----|----|
|OMIM|Information from OMIM for the mutated gene|
|Genetag|Whether the mutated gene has ever been reported for the studied disease before. If the mutation is in a causative gene for the studying disease, it will present "known" for that variant in this column; otherwise, "novel" will be presented. This utility depends on the information (HGNC symbol of known causative genes) provided to the pipeline|
|GO BP|Gene ontology annotation in terms of biological process|
|GO MF|Gene ontology annotation in terms of molecular function|
|GO CC|Gene ontology annotation in terms of cellular component|

- OMIM中该基因条目的信息
- Information from OMIM for the mutated gene.

`Genetag`
- 是否是已知基因
- Whether the mutated gene has ever been reported for the studied disease before. If the mutation is in a causative gene for the studying disease, it will present "known" for that variant in this column; otherwise, "novel" will be presented. This utility depends on the information (HGNC symbol of known causative genes) provided to the pipeline.

[Gene ontology annotation](http://geneontology.org)

|GO categories|description|
|----|----|
|GO BP|Gene ontology annotation in terms of biological process|
|GO MF|Gene ontology annotation in terms of molecular function|
|GO CC|Gene ontology annotation in terms of cellular component|


[KEGG annotation](http://www.genome.jp/kegg)

 KEGG PATHWAY annotation. KEGG (Kyoto Encyclopedia of Genes and Genomes) PATHWAY database is a collection of pathway maps integrating many entities including genes, proteins, RNAs, chemical compounds, glycans, and chemical reactions, as well as disease genes and drug targets, which are stored as individual entries in the other databases of KEGG. For detailed information, please refer to http://www.genome.jp/kegg/.

`Proteins_Expression_profiles_of_Normal_Tissue`

- [The Human Protein Atlas](http://www.proteinatlas.org/about/download)

|注释信息|说明|
|----|----|
|Cell type|cell type|
|Level|expression value|
|Expression type|the type of annotation|
|Reliability|the reliability or validation of the expression value|

#### 转录本相关注释

|注释|说明|
|----|----|
|CLIN_SIG|clinical significance of variant from dbSNP; It should be one of the following value [unknown, untested, non-pathogenic, probable-non-pathogenic, probable, pathogenic, pathogenic, drug-response, histocompatibility, other];|
|IMPACT|impact of variant, ranging from 1 to 25, with "1" meaning the most serious impact to the function|
|Consequence|Consequence: consequence type of the corresponding variation, detailed information please refer to  [VEP consequences](http://asia.ensembl.org/info/genome/variation/predicted_data.html#consequences)|
|HGNC(SYMBOL)|gene symbol from HGNC| 
|Feature|Ensembl stable ID of feature|
|BIOTYPE|Biotype of transcript or regulatory feature|
|HGVSc|the HGVS coding sequence name|
|HGVSp|the HGVS protein sequence name|
|Exon|the exon number involved in the mutation (out of total number)|
|Intron|the intron number involved in the mutation (out of total number)|
|DOMAINS|the source and identifer of any overlapping protein domains|
|SWISSPROT|UniProtKB/Swiss-Prot identifier of protein product|
|TREMBL|UniProtKB/TrEMBL identifier of protein product|
|UNIPARC|UniParc identifier of protein product|
|SIFT|prediction and/or score from hazard prediction tools of SIFT|
|PolyPhen|prediction and/or score from hazard prediction tools of PolyPhen|

#### 质控相关信息
* `Filter`
There are three fields in this column. We apply two variants calling strategies in our pipeline. The first is the common practice of using GATK HaplotypeCaller, and the second one is to call variants on cohorts of samples using the HaplotypeCaller in GVCF mode. There are discrepancies between the results from these two calling strategies. Since being unable to tell which is correct by now, we use the first filed in this column to indicate whether the two results are concordant. "ACC" means results from the two calling strategies are concordant, while "DIFF" means the opposite. The second field of this column indicates whether the varaint is inside ("TR") or outside ("FLANK") the target region of the capture chip used for this project. The third field of the column indicates whether the corresponding variant has passed the GATK Variant Quality Score Recalibration(VQSR). Only the tag "PASS" means the variant is reliable according to the recalibration processure. However, there are false positive and false negative.

|信息域|说明|取值范围|
|----|----|----|
|是否在目标区|whether the varaint is inside ("TR") or outside ("FLANK") the target region of the capture chip used for this project|TR/FLANK|
|是否一致|We apply two variants calling strategies in our pipeline. The first is the common practice of using GATK HaplotypeCaller, and the second one is to call variants on cohorts of samples using the HaplotypeCaller in GVCF mode. There are discrepancies between the results from these two calling strategies. Since being unable to tell which is correct by now, we use the first filed in this column to indicate whether the two results are concordant. "ACC" means results from the two calling strategies are concordant, while "DIFF" means the opposite|ACC/DIFF|
|是否通过GATK过滤条件|whether the corresponding variant has passed the GATK Variant Quality Score Recalibration(VQSR). Only the tag "PASS" means the variant is reliable according to the recalibration processure|VQSR|

#### 家系分离信息
(63)AD: This column supposes that the inheritance mode of the disease is autosomal dominant (AD), and presents information telling whether the sequenced samples fitted into this inheritance mode. There are five filed in this column. The first field is "AD", meaning that the inheritance mode is autosomal dominant. The second field indicates whether all the sequenced samples have been successfully genotyped and whether the genotyped samples follow the inheritance mode. The value for this field could be [YY, YN, NY, NN]. "Y" means "YES" and "N" means "NO". The first letter of this tag indicates the genotype result for all sequenced samples. In other words, if ALL samples are successfully genotyped, the first letter will "Y", otherwise it will be "N". The second letter indicates whether the genotyped samples fitted the corresponding inheritance mode. If they do, the second letter will be "Y", otherwise it will be "N". The third field presents the number of cases whose genotypes are concordant with the AD inheritance mode. The forth field presents the number of control whose genotypes follow the corresponding mode.For example, If there are five sequenced samples, two cases, two controls and one sample with unknown phenotype. If ALL five samples have been successfully genoytped and all the cases and controls follow the AD inheritance (only the cases carry the varaint in their genotypes), the column will present "AD:YY:2:2:1". If any one of the five samples has failed genotyping, but the successfully genotyped samples fit the AD inheritance, then this column will present "AD:NY", and the numbers depends on how many cases and controls have been successfully genotyped. However, If any one of the genotyped samples fail to follow the corresponding inheritance, then "AD:NN" will be given.
(64)AR: This column supposes that the inheritance mode of the disease is autosomal recessive (AR), and presents information telling whether the sequenced samples fitted into this inheritance mode. The explanation for each field is similar to that of "AD" column.
(65)XL: This column supposes that the inheritance mode of the disease is X chromosome linkage, and presents information telling whether the sequenced samples fitted into this inheritance mode. The explanation for each field is similar to that of "AD" column.

|信息|说明|取值范围|
|----|----|----|
|遗传模式||AD/AR/XL/Compound Heterozygous
|是否有明确分型||Y/N|
|是否共分离||Y/N|
|case分离的数据||大于等于0, 小于等于case样本数|
|control分离的数目||大于等于0, 小于等于control样本数|
|unknown表型的数目||大于等于0, 小于等于未知表型样本数|


#### 样本信息
* `Detail_INFO_Format`
This column specifies the tag types and order (colon-separated). This is followed by one column per sample, with the colon-separated tag in this field corresponding to the types specicfied in this column. Seven keywords are prsented. 


|信息域|说明|取值范围|
|----|----|----|
|BGI_GD|基于子代及其双亲在该位点的基因型判断等位基因的来源，是通过遗传获得，还是通过de novo突变获得|g(B-N), d(M-P)\|d(P-M), g(B-N), d(M-P), d(M-P), d(P-M), d(P-M), d(N-B)fp, d(M-P)\|d(N-B)fp, g(B-N)\|d(P-M), g(B-N)\|d(P-M), g(B-N)\|d(M-P), d(P-M)\|d(N-B)fp, g(B-N)\|d(M-P), gd-unknown, g(B-N), g(B-N)|
|DNM|基于随机森林算法对在trio家系中分型符合de novo的SNV进行分类判断，可有效区分假阳性的De novo SNV，暂时只能处理常染色体和X染色体上的SNV，不针对InDel|DNM-TP, DNM-FP|
|SL_GT|GATK样本水平分型结果||
|ROH|纯合区段分析结果，如果考虑近亲婚配，纯合致病变异通常落在ROH-gt5M的区域，即大于5M的纯合区段内|ROH-unknown, ROH-lt5M, ROH-gt5M|
|FL_GT|GATK样本水平分型结果|||
|AD|等位基因深度，各等位基因深度以逗号分隔，顺序与ref,alt的顺序对应||
|GQ|基因型质量值，来自家系水平分型|0~99|

> * BGI_GD
格式：
	a(b-c)或gd-unknown
说明：
	该标签根据子代及其双亲在该位点的基因型进行判断获得，用以描述子代等位基因的来源情况；
	a，描述该位点等位基因的来源，通过遗传获得，还是通过de novo突变获得，值可以是[g,d]，分别表示germline和de novo；
	(b-c)，括号内‘-’分开的左右两个字符分别描述遗传和de novo的等位基因来源情况，值可以是[M,P,B,N],分别表示matermal(母本的)， paternal（父本的）, both（亲本的）, none（非亲本的）；
	gd_unknown，表示未能判断该位点等位基因的来源，通常没有双亲信息时会出现这种情况；
实例：
	g(B-N),表示该个体在该位点两个等位基因都来自遗传，没有发生de novo突变，所以该位点的基因型来自种系遗传；
	d(M-P),表示该个体在该位点两个等位基因中来自父本的等位基因发生了de novo，所以判断该位点存在de novo的情况
应用：
	1. 如果只考虑遗传获得的基因型，分析是可以过滤掉d(b-c)的记录
	2. 如果只考虑de novo的情况，可以过滤掉g(b-c)的记录，当关注de novo SNV时，可结合DNM标签，关注通过随机森林算法预测的高质量de novo SNV，当关注de novo InDel时，可结合varType筛选InDel变异，再对剩下的基因进行解读  


----------


> * SL_GT v.s. FL_GT







