# Manual for Mendelian disorder based on predigree

标签： Mendelian disorder BGI

---
[Chinese version](https://github.com/chenyu600/rdscreening/wiki/rdscreening_chinese_manual-v20151001)   
[English version](https://github.com/chenyu600/rdscreening/wiki/rdscreening_english_manual-v20151001)

---

基于家系的单基因疾病研究策略如下图所示，包括五个主要阶段，前期准备，建库测序，信息分析，筛选解读和验证，每个阶段的工作都非常重要。接下来将分别介绍每个阶段的具体内容和注意事项。

The strategy for Mendelian disorder study based on predigree is illustrated in figure below. There are five phases, including preparation, library construction and sequencing, bioinformatics analysis, screening and validation. Work for each phase is equally important. Detailed instructions for each phase is shown below.

![research_strategy](http://i.imgur.com/PXLshej.png)

## 前期准备 Preparation
前期准备指开展NGS测序分析前进行的一系列准备和调研工作，目的是充分了解家系和疾病相关信息，制定合理的研究策略。可以从以下方面对重要信息进行整理：

Preparation includes a serial of investigations. The purpose is to fully understand the predigree information and the studying disease, so that rational strategy can be designed. We suggest to start from the following aspects:

### 系谱分析 Predigree analysis 
该部分要求根据患者家系情况绘制系谱图，并运用遗传学基本原理对系谱进行分析，观察疾病的遗传规律，判断遗传病的遗传方式。

Draw predigree for the studying family and decide the mode of inheritance.



* 常染色体显性遗传的判断 Characteristics of autosomal dominant inheritance:

1. 通常每一代都有患者（可能由于一定的外显率或者未到发病年龄而使某一代没有患病个体）；
2. 男女患者的比例接近；
3. 通常男女患者严重程度接近；
1. Dominant traits are usually seen in multiple successive generations (sometimes there may be no affected individuals in cetain generations due to penetrance or late onset);
2. Males and females are equally likely to be affected;
3. Affected males and females suffer from similar severity of the disease;

* 常染色体隐性遗传的判断 Characteristics of autosomal recessive inheritance

1. 患病个体的父母通常不患病；
2. 近亲结婚家系通常都是患的隐性病；
3. 男女患者比例接近；
4. 男女患者症状严重程度相同；
5. 非近亲结婚家系内患者数较少，甚至可能只有一个患者，而表现为散发。
1. Affected individuals often have unaffected parents;
2. Affected individuals are observed more frequently in offsprings of consanguineous union;
3. Males and females are equally likely to be affected;
4. Affected males and females suffer from similar severity of the disease;
5. 非近亲结婚家系内患者数较少，甚至可能只有一个患者，而表现为散发。

* 伴X连锁显性遗传病判断 Characteristics of X-linked dominant inheritance

1. 从家系图上看不到疾病从患病男性传递至患病男性；
2. 患病男性的女儿都患病，儿子通常不患病；
3. 患病女性的儿子和女儿患病概率相同；
4. 一般男性发病比女性早且严重，有些疾病对男性来讲可能是致命的或直接导致患病男性胎儿的流产（原因：患病女性拥有一个正常的等位基因）。
1. There is no male-to-male transmission;
2. Daughters of affected males usually show disease traits while sons do not;
3. Sons and daughters of affected females are equally likely to be affected;
4. Affected males often have earlier onset and more severe conditions than affected females;

* 伴X连锁隐性遗传病的判断 Characteristics of X-linked recessive inheritance

1. 家系图上看不到疾病从患病男性传递给患病男性；
2. 非近亲结婚的家系通常只有男性患病；
1. There is no male-to-male transmission;
2. Males are primarily affected in non-consanguineous union families;


* 伴Y连锁遗传病的判断 Characteristics of Y-linked inheritance

1. 家系内只有男性患者；
1. There are only affected males;

> 说明：
> * 伴X连锁显性遗传和常染色体显性遗传有时难以分辨；

> Note
> * Sometimes it is hard to tell whether it is X-linked dominant inheritance or autosomal dominant inheritance;

### 临床表征 Clinical features
该部分要求如实记录患者家系中各成员的临床表征，目的是准确的鉴定所患的疾病，同时为后续的解读工作提供详实的信息。
Record clinical features of each affected individual faithfully. The purpose is to pursuit an accurate diagnosis for each affected individual. This work also helps the follow-up interpretation.

> 说明：
> * 如果研究者不是相关专业的医生，与医疗机构的临床专科医生或遗传咨询医生合作将有助于即将进行的研究。合作可以使研究者在短时间内快速了解该遗传病，也可以使其有机会接触更多的该种遗传病的家系。

> Note
> * If researchers are experts for the studying disease, collaboration with professional medical organization will be a great help. Such cooperation will not only help researchers to understand the disease quickly, but also enable researchers to reach more predigrees of the same disease.

### 疾病调研 Disease reviews
该部分要求全面的了解所关注的疾病，包括疾病的定义、流行病学数据（发病率）、疾病分类（亚型）、已知基因和变异、机制与功能、未解决的问题等，这些信息对研究策略的选择，致病变异的筛选和解读非常重要。

Review the studying disease as much as possible. This includes but is not limited to, disease description,  population genetics (penetrance), molecular genetics, gene function, unsolved problems and ect. Such kinds of information are critical to the choice of strategy, screening and interpretation.

> 说明：Note:
> * 该部分信息对致病变异的筛选和解读非常关键，所调研的信息建议不断积累完善。
> * 推荐资源：OMIM，LOVD，HGMD，ClinVar, 专业数据库，文献等。

> Note
> * Accumulation of the disease information is highly recommended. 
> * Databases like OMIM, LOVD, HGMD，ClinVar, professional databases and literatures are all good resources for review.

### 已知基因排查 Screening of known causative genes
该部分要求基于调研的结果对已知致病基因进行排查，在排查完已知致病基因后，如果没有找到致病基因再进行测序研究，这样可以避免经费和人工的浪费，也更可能获得新的科学发现。

Screen known causative genes for the studying disease based on the previous reviews. If no mutations were found in known causative genes, then whole exome or whole genome sequencing is recommended. This strategy can avoid wasting fund and other cost. It also increases the chance to make scientific discovery.

* 常规PCR+Sanger测序 PCR + Sanger sequencing

适用于已报道致病基因少且小，否则成本、成功率、时间不划算

* PCR + Sanger sequencing

This method is suitable for disease whose number of known causative genes is small. Besides, the size of each known causative gene should not be large.

* 连锁定位

适用于有多个致病基因、区域报道的疾病；要求有较大的家系，定位到一个新的区域，相当于排除了已知的所有信息；若定位到一个区域，相当于排除了其他的区域信息；

* Linkage analysis

This method is suitable for diseases that have multiple known causative genes and/or regions. It usually requires large predigrees.

* 直接测1个样本外显子序列 Exome sequencing directly

选择捕获平台，主要参考所选用平台设计用的数据库是否对要排查的基因有很好的覆盖，少数无法覆盖的还是需要用常规PCR+Sanger测序补洞

* Exome sequencing directly

Choose capture platforms that have covered known causative genes well. For regions of the known causative genes that have not been covered, PCR and Sanger sequencing should be used to fill the gaps.


> 说明：
> * 排查工作很重要，是否进行排查还需要考虑实际情况，如果已知基因数目很多，经费和人工投入很大，也可以选择不做排查

> Note
> * Whether to perform screening of known causative genes or not depends on the specific disease. If the number of known causative genes is large, the cost to screen them all may be high. In such circumstances, performing exome sequencing directly might be a better choice.

### NGS测序样本选择 Choice of samples to be sequenced

本部分要求基于前期准备阶段了解到的信息，选择用于测序的样本。目标是既满足研究的需要，又经济合理。不同的家系，样本选择策略有所不同。

Based on information collected from the preparation phase, choose appropriate samples to do the sequencing. The purpose is to make a cost-effective choice that can satisfy both the research requirement and economic principle.

* 样本选择的通用原则（这些原则适用于各种遗传方式): General guideline for choosing samples:

1. case之间亲缘关系尽量远；
2. case尽量选择表型严重、症状典型且一致的患者，如先证者；
3. control尽量选择和所有case都有亲缘关系（因为case之间取交集的部分主要来自同一个祖先，因此该祖先对case交集部分的过滤作用较强）；
4. 避免case的表型正常的兄妹作为control，避免case的表型正常的子代作为control，control尽量选择父辈或祖辈(理由：对于发病年龄不确定或晚发病的疾病，尽量选择年龄大的表型正常的个体作为control。)；

1. Relation between affected individuals that are chose to perform exome sequencing should be as distant as possible; 
2. Affected individuals with severe and typical symptoms, such as the proband, are suggested to be sequenced first;
3. Samples as controls chose to be sequenced should have blood relationship with ALL the sequenced affected samples;
4. Considering the individual differences in onset age, controls should be picked up from elder generations；

* 常染色体显性遗传家系样本选择原则： Guideline for choosing samples in AD predigree

1. 通常情况建议家系内选2~4个case，1~2个control；
2. 若考虑de novo突变，则建议选择先证者及其父母；
3. 若有所分析家系有准确的连锁定位区，则可选择更少的样本，有时只需要1个case；

1. We suggest to sequenced 2~4 affected samples and 1~2 unaffected samples if possible;
2. When a de novo mutation is being considered, we suggest to sequence the proband and his/her parents if possible;
3. If there are positive results from linkage analysis, fewer samples are required to be sequenced, sometimes even 1 case is enough;

* 常染色体隐性遗传家系样本选择原则：Guideline for choosing samples in AR predigree

1. 通常情况建议家系内选1~3个case，1~2个control；
2. 若考虑是复合杂合致病，建议选择较多的样本，如2~3case，1~2control；
3. 若是近亲家系考虑纯合致病，可通过纯合子定位快速锁定到较小的区域，通常可以选择更少的样本，如1~2个case，0~1个control；

1. We suggest to sequence 1~3 affected samples and 1~2 unaffected samples if possible;
2. When compound heterozygous mutation is being considered, we suggest to sequenced more samples, like 2~3 affected individuals and 1~2 unaffected individuals;
3. If the studying predigree is a consanguineous family, homozygosity mapping could be used to norrow down the searching space. In such circumstances, fewer samples are required to be sequenced, say 1~2 affected individuals and 0~1 unaffected individuals;

* X连锁遗传家系样本选择原则： Guideline for choosing samples in X-linked predigree

1. 如果能够确定为X连锁显性遗传病，则可以只选1-3个case；
2. 优先选择患病男性作为case。原因：男性患者为X染色体的半合子，测序时X染色体上的SNP都是纯合SNP。而纯合SNP的假阳性率相比杂合SNP要低；
3. 如果做过连锁定位，则可以只选1-2个case；

1. 1~3 affected samples are enough if it is X-linked dominant inheritance;
2. Affected males are prferrable to others;
3. 1~2 affected samples will be enough if there are results of linkage analysis;

> 说明：
> * 以上样本选择策略均是在样本数充足、研究经费充裕以及所选样本DNA可获得的情况下制定的，在实际操作时，则应根据实际情况，具体问题具体分析；
> * 以上样本选择策略均只考虑单个家系内进行研究，如果要不同家系混合分析，需考虑疾病的异质性问题，尽量将表型一致的家系样本放到一起分析；
> * 散发样本如果考虑de novo突变，建议选择患者及其父母进行测序；

> Note
> * Guidelines above are proposed given that there are enough samples, adequate fund and available DNA samples. However, researchers should choose practical strategy based on the specific questions;
> * All samples choosing strategies above are for single predigree. If there are multiple predigrees, heterogeneity of the particular disease has to be taken into account. Samples with identical conditions are suggested to be analyzed together.
> * When considering de novo mutation in sporadic patients, we suggest to sequence the affected individual and his/her parents.

* 样本选择小结

|遗传方式|家系/疾病特点|样本选择建议|
|----|----|----|
|AD|通常情况|2~4个case，1~2个control|
|AD|De novo|case, case normal parents|
|AD|有定位区|1~2case|
|AR|通常情况|1~3个case，1~2个control|
|AR|复合杂合致病|2~3case，1~2control|
|AR|近亲婚配，纯合致病|1~2个case，0~1个control|
|XL|通常情况|1~3case|
|XL|有定位区|1~2case|

* Summary

|Mode of inheritance|Predigree / other information|Guideline for sample choosing|
|----|----|----|
|AD|General|2~4 case, 1~2 control|
|AD|De novo|case and his/her parents|
|AD|Linkage analysis|1~2 cases|
|AR|General|1~3 cases, 1~2 controls|
|AR|Compound heterozygous|2~3 case, 1~2 controls|
|AR|Consanguineous union|1~2 case, 0~1 controls|
|XL|General|1~3 cases|
|XL|Linkage analysis|1~2 cases|


## 建库测序 Library construction and sequencing

建库测序指对选定的家系样本进行高通量测序的过程，通常涉及捕获平台和测序平台的选择，目的是通过测序获得供下游信息分析使用的碱基序列数据。

This phase refers to the process of sequencing samples from the very beginning. It involved with choosing capture platforms and sequencing platforms. The purpose is to provide data for downstream analysis.

### 测序平台 Sequencing platforms

测序平台主要指二代测序平台，通常有Illumina，Complete Genomics，Ion proton三个平台作为选择，每一个测序平台都有多款测序仪，不同的测序平台具有不同的特点，研究人员可以根据具体的项目情况进行选择。

Sequencing platforms here mainly refer to Illumina, Complete Genomics，and Ion proton. Each platform has several kinds of sequencers with its own characteristics. Researchers are encouraged to choose the proper sequencer based on the specific questions.

### 捕获平台 Capture platforms

捕获平台主要指全外显子捕获平台，通常有Agilent SureSelect_Human_All_Exon，BGI Exome， NimbleGen SeqCapEZ_Exome，三个平台作为选择。每个捕获平台都有多款捕获芯片，不同的捕获芯片具有不同的捕获区和性能，研究人员可以根据具体的项目情况进行选择。

Capture platforms here mainly refer to Agilent SureSelect_Human_All_Exon，BGI Exome, and NimbleGen SeqCapEZ_Exome. Each capture platform has several kinds of capture chips with different target regions. Researchers are encouraged to choose the proper capture chip based on the specific questions.

## 信息分析 Bioinformatics analysis

信息分析部分通常有自动化流程完成，包括比对处理，变异检测和注释，三个主要分析内容。信息分析的结果将作为筛选解读的对象，不同的流程具备不同的特点，其结果用于筛选和解读，存在效率上的差别。

Bioinformatics analysis includes alignment, variant calling and annotation. It can be done automatically. Results from this phase are used for screening. Different pipelines have their own characteristics, and results from various pipelines might be a little bit different.

> 说明：
> BGI开发的单基因病分析流程适用于家系水平的单基因病致病基因发现研究，主要基于Illumina平台的人全外显子组测序或全基因组测序数据，通过序列比对，变异检测（包括SNP/InDel），注释筛选等分析过程，得到候选致病变异。具有以下特点：
> * 流程封装了整个单基因病信息分析过程，提供了自动化的一键式操作；
> * 流程整合多种比对、变异检测工具，提供高质量的变异结果；
> * 流程适用于各种孟德尔遗传模式的家系分析，包括染色体显性遗传（AD），常染色体隐性遗传（AR），X染色体连锁遗传（XL）；
> * 自主开发的筛选标签，使筛选过程更加高效便捷，可快速确定候选致病变异；

> Note

> Pipeline developed by BGI is designed for Mendelian disorder study based on predigree. It primarily performs alignment, variant calling (both SNPs and InDels), annotation and screening based on sequenced data of whole exome or whole genome from Illumina. Features of our pipeline are list below：
> * Our pipeline has packed the whole analysis procedure, offering simple one-button operation;
> * Our pipeline integrates several mapping and variant calling tools, and provides users with high quality variants;
> * Our pipeline can deal with AD, AR and X-linked diseases;
> * With multiple in-house tags, screening procedure is efficient. This helps to locate the causative mutation；

## 筛选解读 Screening and interpretation

筛选解读指基于医学遗传学基本理论和测序数据的特点，对变异信息进行一系列过滤，最终得到可能与所研究疾病相关的变异集，对这部分变异集进行证据搜集，结合患者临床表征，按照一定规则对变异的致病性进行判定，评估其与所研究家系的疾病或临床表型之间的关系的过程。筛选解读的结果将作为候选，通过进一步的验证进行确认。筛选解读时考虑的主要因素如下：

Sreening and interpretation refer to several steps, including (1)a serial of filters on variants which will lead to a much smaller set of variants that may cause the studying disease; (2)collection of evidences that support each suspicious variant causing the disease; (3)evaluation of relationships between certain mutations with the clinical features of affected individuals; (4)further validation of the variants.
For procedure of filtering, we suggest consider the following aspects:

### 群体罕见 Low prevalence

考虑单基因疾病发病率低，通常属于罕见病，其致病变异在正常群体中通常不携带或频率很低，所以在筛选单基因疾病候选变异时，可以过滤掉群体频率较高的变异。

Considering the low prevalence of Mendelian diseases, causative alleles are supposed to have pretty low frequency in the population. Therefore, filtering out variants with high frequency in various databases is a common practice.

> 说明
> * 通常推荐使用的低频阈值为小于等于0.005，即变异后的等位基因在群体中的携带率小于等于千分之五。需要注意的是，不同的疾病的发病率高低不同，可以基于调研的结果进行调整。设置为0.005时，如果是显性遗传，则发病率约为5/1,000；如果是隐性遗传，则发病率约为0.005的平方，即2.5/100,000。

> Note
> * The most frequently used threshold is 0.005. It means that the corresponding allele is less than five per thousand within certain population. However, different diseases have their own prevalence. Researchers are encouraged to modify this threshold based on the review information. If it is a disease of dominant inheritance, then threshold of 0.005 means that the prevalence is about 5/1,000. If it is a disease of recessive inheritance, then threshold of 0.005 means that the prevalence is square of 0.005, which is 2.5/100,000.

### 功能影响 Functional impact
考虑单基因疾病患者临床表征通常很严重，常会致死、致畸、致残，倾向于认为致病变异严重影响基因的转录或翻译过程，所以在筛选单基因疾病候选变异时，可以优先关注功能影响严重的变异，如transcript_ablation，splice_acceptor_variant，splice_donor_variant，stop_gained，frameshift_variant，stop_lost，missense_variant等。

Considering the severe symptoms of Mendelian diseases, scientists are inclined to focus on mutations that have serious consequences on gene transcription and/or translation. Therefore, variants that cause severe functional impact, such as transcript_ablation，splice_acceptor_variant，splice_donor_variant，stop_gained，frameshift_variant，stop_lost，and missense_variant, can be researchers' first priority. 

> 说明
> * 通常将落在不同基因元件的变异注释成不同的功能影响，不同的工具注释出来的功能元件在命名上可能不一样，但主要的考虑和意义基本相同，具体使用时可以相互参考进行理解。如VEP工具会注释出三十多种不同的功能影响，从严重的transcript_ablation到无影响的intergenic_variant。

> Note
> * Variants within different genetic elements can cause various consequences. Tools like VEP can annotate ~30 kinds of consequences, ranging from the severe kinds like transcript_ablation to less serious kinds like intergenic_variant. Different tools may have different names for the same consequence. Researchers should understand the basic meaning of each consequence.

### 家系分离 Cosegregation

考虑单基因疾病的致病变异倾向于直接影响基因的表达，在一个家系内通常假设疾病完全外显，基因型和表型在家系中呈现共分离，即家系成员中的患者都携带致病基因型，正常人都不携带致病基因型。

Since mutations causing Mendelian diseases tend to affect gene functions directly, we usually suppose that causative mutations cosegregate with affected individuals within a predigree. That is all affected family members are the disease genotype while the other members are not.

> 说明
> * 疾病的形成往往是复杂的，包括许多单基因疾病的发生也会受到各样的因素影响，而呈现出不同的疾病特点。单基因病分析应当考虑这些因素的影响，如不完全显性遗传，共显性遗传，遗传异质性，延迟显性，基因的多效性，外显率，表现度，遗传早现，同一基因可产生显性和隐性突变，遗传印记，从性遗传，限性遗传，X染色体失活，生殖腺嵌合，拟表型等。所以在研究具体的家系时，需要针对具体问题进行具体调研和探索。

> Note
> * Researchers should keep in mind that diseases are complicated. Even Mendelian diseases which are supposed to be caused by a single mutated gene, can be affected by various kinds of factors and present different characteristics. Factors like incomplete dominance, codominant inheritance, genetic heterogeneity, pleiotropy, incomplete penetrance, various expressivity, anticipation, imprinting, sex-influenced inheritance, sex-limited inheritance, X-Chromosome Inactivation, gonadal mosaicism, phenocopy and so on should be considered when studying Mendelian disease. Researchers should take specific strategy based on certain situations.

### 先验预测 Hazard prediction

考虑到致病变异由于导致某类疾病，通常使生物体的生存状态受到影响，在自然选择的过程中，理论上该致病变异会受到负选择导致对应的基因型频率降低。通过比较基因组的方法找到基因组上保守的区域，理论上认为这些区域功能上十分保守，受到很强的选择作用，一旦发生变异很可能致病。当前有许多生物信息学工具可以对变异进行有害性的预测，不同的工具有不同的特点，使用时需要根据实际情况参考使用。

Generally speaking, conserved regions on genome refer to regions that are suffering from strong negative selection. Mutations within such regions are much more likely to cause diseases. There are various tools that predict the hazards caused by certain mutations based on conservation. Different tools have their own features. Researchers should use them based on the actual situations.

> 说明
> * 基于保守性的有害性预测方法，主要包括两种，一种是基于核酸序列的方法，工具有phastCons，GERP，phyloP等；一种是基于蛋白序列的方法，工具有SIFT，polyPhen等。新的工具不断出现，但需要注意的是，这类工具具有较高的假阳性和假阴性，使用时可以将结果作为标注进行参考，不建议直接用于过滤。

> Note
> * There are two major categories of hazards prediction tools. One is based on the conservation of nucleotide sequence, and the other is based on the conservation of protein sequence. Tools like phastCons，GERP，and phyloP belong to the former category, and tools like SIFT and polyPhen belong to the latter category. New tools continue to emerge, but they are all criticized for high false positive and false negative. Results from such tools should only treated as reference, but not as a filter criteria.

### 基因/变异解读 Interpretation
基于以上医学遗传学考虑和测序数据的特点，通过一系列过滤，最终得到可能与所研究疾病相关的变异集，接下来需要对这部分变异集进行证据搜集，结合患者临床表征，按照一定规则对变异的致病性进行判定，评估其与所研究家系的疾病或临床表型之间的关系。推荐参考文献: [Guidelines for investigating causality of sequence variants in human disease]

After performing previous filters, researchers now have a much smaller subset of variants that might cause the studying disease. Next step is to collect evidences that support remained variants causing the corresponding disease and evaluate the relationships between these variants with clinical features of affected individuals.See [Guidelines for investigating causality of sequence variants in human disease]

(http://www.nature.com/nature/journal/v508/n7497/abs/nature13127.html)

> 说明
> * 从基因水平和变异水平两个层面收集证据，考虑的因素和证据分类参考：
> * Evidence related to both the involving gene and variant should be collected:
> ![解读](http://i.imgur.com/QagXajL.jpg)
> ![解读证据分类](http://i.imgur.com/KPvgLGt.jpg)

## 验证 Validation
筛选解读的结果将作为候选，通过进一步的验证进行确认。验证需要对变异所在的基因和变异本身，从遗传学、生物信息学等角度加以考察，并结合相关实验，最终得出变异与功能（致病性）是否相关的结论。任何致病性方面的结论得出时都需要谨慎考虑。

Both the involving gene and variant itself need to be validated. Validations from genetics and gene function are needed. Functional validations are suggested to be done in terms of bioinformatics and experiments. Conclusion that certain mutation is the cause of a particular disease should be drawn with extra caution.

### 遗传学验证 Genetic validation

* 家系内验证
* 其他家系或散发患者验证
* 正常人验证
* Validation within the studying predigree
* Validation within other predigrees or sporadic patients
* Validation within unaffected populations


### 功能验证 Functional validation

* 生物信息学层面 Bioinformatics aspect

	1. 蛋白三维结构预测
	1. Three-dimensional protein structure prediction


* 生物学实验层面 Experimental aspect

	1. 基因产物表达水平研究
	2. 基因产物表达的空间研究
	3. 基因互作或蛋白互作的研究
	4. 动物模型
	1. Gene expression profiling
	2. Interaction between genes or with proteins
	3. Animal models


## 附录 Appendix
### 候选列表格式说明 Explanations for candidates list

#### 位置及变异信息 Position and variant information

* 实例 Example

|CHR|POS|ID|REF|ALT|VarType|Allele|
|----- | ----| ----|----- | ----| ----|----|
|1|987189|rs540580770|C|T|snv|T|


* 列说明 Explanations

|列|说明|
|:----:|----|
|CHR|染色体|
|POS|染色体坐标|
|ID|发生变异的位置在dbsnp或COSMIC中对应记录的ID，没有则标注为点`.`|
|REF|参考基因组序列，`POS`对应序列最左边的碱基坐标|
|ALT|变异，单个样本或多个样本在`POS`位置检测出的不同于`REF`的序列，有多个时用逗号分隔|
|VarType|变异类型，分为SNV和InDel，此处的VarType与下一个域 `Allele` 对应|
|Allele|等位基因，后续的等位基因频率，功能影响等注释都是描述该等位基因|

|Column|Explanation|
|:----:|----|
|CHR|Chromosome|
|POS|Position|
|ID|Identifiers in dbSNP or COSMIC database, `.` represents that there is no record for this position|
|REF|Nucleotides on reference genome on corresponding position|
|ALT|Comma separated list of alternate non-reference alleles called on at least one of the samples|
|VarType|Variant type|
|Allele|One of the bases list in the `ALT`|

* 推荐筛选操纵 Recommended manipulations

	1. 利用Excel自带筛选功能，筛选特定的`变异类型`的记录
	2. 利用Excel自带筛选功能，筛选特定的`染色体`的记录
	3. 利用Excel自带筛选功能，筛选特定的`坐标`的记录
	4. 利用Excel自带筛选功能，筛选特定的`ID`的记录
	1. Use the built-in filter of Excel to gain variants of specific variant type by filtering `VarType`
	2. Use the built-in filter of Excel to gain variants that located on specific chromosomes by filtering `CHR`
	3. Use the built-in filter of Excel to gain variants on specific position by filtering `POS` 
	4. Use the built-in filter of Excel to gain variants with specific identifiers by filtering `ID`

![位置和变异信息](http://i.imgur.com/K79ez7y.gif)

> 备注
> * 标注ID的时候只考虑了位置，如果数据库中在该坐标有变异，则标注数据库中记录的ID，变异类型不一定相同；对于InDel只要InDel区域与数据库中的变异记录位置有overlap，则标注出；
> * 候选列表中的基因型沿用VCF格式的规范，使用`0/0`表示纯合的REF，`0/1`表示杂合变异，`1/1`表示纯合变异，其中的0,1,2等编码规则为：REF，ALT从左到右依次编码为0,1,2,...（1代表ALT中第一个allele，2代表ALT中第二个allele，……），看到对应的编码即能对应上实际的基因型；
> * 候选文件中的行数不等于变异位点数，因为每一行记录一种allele， 即“CHR:POS:REF:ALLELE”是唯一的，对应ALT有多个时，将分成多行记录
> Note
> * Our pipeline only consider the position of the variant but not the allele type when trying to present the identifiers. If it is a InDel, then identifier will be presented as long as it is located within the InDel regions;
> * Genotype in the candidate list follows the VCF format. The allele values are 0 for the reference allele (what is in the `REF`), 1 for the allele listed in ALT, 2 for the second allele list in `ALT` and so on. If a call cannot be made for a sample at a given locus, '.' is specified for each missing allele;
> * There will be several records for a certain position if more than one alternate is found (Comma separated list of alternate non-reference alleles in the `ALT`);

#### 群体频率数据库 Allele frequency in various databases

* 实例 Example

|\# of databases (AF>0.005)|KG|ESP|PVFD|IN-HOUSE-1|IN-HOUSE-2|IN-HOUSE-3|CG|HapMap|Wellderly|ExAC|
|----|----- | ----| ----|----- | ----| ----|----|----- | ----| ----|
|0|0.0006|0.0002|0.0005|0.0005|-1|-1|-1|-1|-1|0.00074549|


* 列说明 Explanation

|信息列|说明|
|:----:|----|
|\# of databases (AF>0.005) |数据库数，根据后续10个群体频率库中有多少个数据库记录的等位基因频率大于设定的阈值（默认为0.005）进行标注，可用于进行快速的筛选操作，后续10列分别给出每个群体数据库中记录的等位基因频率，对应群体中没有携带该等位基因时标注为'-1'|
|KG|公共数据库, ~2500 WES/WGS|
|ESP|公共数据库, ~6500 WES|
|PVFD|BGI内部数据库, ~1000 WES/WGS|
|IN-HOUSE-1|BGI内部数据库, ~1000 WES|
|IN-HOUSE-2|BGI内部数据库, ~1000 WES|
|IN-HOUSE-3|BGI内部数据库, ~200 WGS|
|CG|公共数据库, 51 WGS|
|HapMap|公共数据库, 270 WGS|
|Wellderly|公共数据库, 454 WGS
|ExAC|公共数据库, ~60,000 WES|

|Column|Explanation|
|:----:|----|
|\# of databases (AF>0.005) |Number of databases in which the allele (present ahead) frequency is >0.005. We used 10 databases (both public and in-house databases) in our pipeline. If no frequency is available, it will present '-1' in the corresponding column.|
|KG|Public database, ~2500 WES/WGS|
|ESP|Public database, ~6500 WES|
|PVFD|BGI in-house database, ~1000 WES/WGS|
|IN-HOUSE-1|BGI in-house database, ~1000 WES|
|IN-HOUSE-2|BGI in-house database, ~1000 WES|
|IN-HOUSE-3|BGI in-house database, ~200 WGS|
|CG|Public database, 51 WGS|
|HapMap|Public database, 270 WGS|
|Wellderly|Public database, 454 WGS
|ExAC|Public database, ~60,000 WES|


* 推荐筛选操纵 Recommended manipulations

	1. 快速筛选：过滤掉`# of databases (AF>0.005)`大于N的记录，则剩下的变异在后续10个数据库中 有N个数据库对应的AF>0.005,建议N可以是0，1，2，3；
	2. 精确筛选：针对不同的数据库选择阈值进行筛选，留下符合条件的记录，推荐阈值0.005，可根据疾病及数据库的特点进行调整；
	1. Quick filter：Fliter out records with >N `# of databases(AF>0.005)`. N could be 0,1,2,3;
	2. Advanced filter：Use different thresholds for different databases. The most frequently used threshold is 0.005. Researchers are encouraged to modify the threshold based on the prevalence of the studying disease.

![群体频率数据库](http://i.imgur.com/5vBh7f5.gif)

#### BGI内部芯片信息 BGI in-house capture chips
* 实例 Example

|SureSelect_Human_All_Exon_V1|SureSelect_Human_All_Exon_V2|SureSelect_Human_All_Exon_50Mb|SureSelect_Human_All_Exon_V4|SureSelect_Human_All_Exon_V4+UTRs|SeqCapEZ_Exome_v2.0|SeqCapEZ_Exome_v3.0|
|----|----- | ----| ----|----- | ----| ----|
|19|702|274|21|6|643|48|

* 列说明 Explanations

|信息列|芯片厂商|芯片大小|BGI内部样本数|
|:----: |----|----|----|
|SureSelect_Human_All_Exon_V1|Agilent|38.00Mbp|71|
|SureSelect_Human_All_Exon_V2|Agilent|44.00Mbp|1103|
|SureSelect_Human_All_Exon_50Mb|Agilent|50.00Mbp|390|
|SureSelect_Human_All_Exon_V4|Agilent|51.00Mbp|27|
|SureSelect_Human_All_Exon_V4+UTRs|Agilent|71.00Mbp|7|
|SeqCapEZ_Exome_v2.0|NimbleGen|44.1Mbp|1026|
|SeqCapEZ_Exome_v3.0|NimbleGen|64Mbp|82|

|Column|Capture Platforms|Capture chips|Samples|
|:----: |----|----|----|
|SureSelect_Human_All_Exon_V1|Agilent|38.00Mbp|71|
|SureSelect_Human_All_Exon_V2|Agilent|44.00Mbp|1103|
|SureSelect_Human_All_Exon_50Mb|Agilent|50.00Mbp|390|
|SureSelect_Human_All_Exon_V4|Agilent|51.00Mbp|27|
|SureSelect_Human_All_Exon_V4+UTRs|Agilent|71.00Mbp|7|
|SeqCapEZ_Exome_v2.0|NimbleGen|44.1Mbp|1026|
|SeqCapEZ_Exome_v3.0|NimbleGen|64Mbp|82|

* 推荐筛选操纵 Recommended manipulations
	
	1.  针对不同的芯片选择阈值进行筛选，留下符合条件的记录，推荐阈值20，即留下小于等于20的记录
	1.  Choose different thresholds for various capture chips. Threshold of 20 is a regular threshold.
![BGI内部芯片信息](http://i.imgur.com/rLMjhbG.gif)

> 备注
> * 当过滤掉群体高频的位点后，BGI内部芯片信息主要用于去除系统假阳性变异，如果某变异在群体中罕见，却在内部芯片样本中比很高，则倾向于认为该变异是系统假阳性，建议过滤掉
> * BGI内部芯片信息仅供非盈利合作项目使用
> Note
> * In-house capture chips information are used to get rid of system error. Suppose that a variant is of low frequency in population, but frequently detected by NGS, then we are inclined to consider it as a system error which should be filtered out.
> * In-house capture chips information are only used in non-profit projects.

#### 有害性预测 Hazard prediction
* 实例 Example

|\# of tools (predicted harmful or conserved)|SIFT|PolyPhen2_HDIV|PolyPhen2_HVAR|LRT|MutationTaster|MutationAssessor|FATHMM|GERP_plus|PhyloP|SiPhy|Gerp|PhastCons|GWAWA|
|----|----|----|----|----|----|----|----|----|----|----|----|----|-----|
|6|0.03|0.979|0.92|0.000074|0|4.06|2.16|3.74|0.783|11.0086|3.74|0.997|0.42|
 

* 说明 Explanations


|Column|Explanation|
|----|:----|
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

* 推荐筛选操纵 Recommended manipulations
	1. 快速筛选：过滤掉`# of tools (predicted harmful or conserved)`小于N的记录，则剩下的变异在后续13个预测工具中 至少有N个工具预测有害,建议N可以是0，为避免假阴性，不推荐进行筛选，可作为标注信息供查看；
	2. 精确筛选：根据每种工具的阈值进行筛选，为避免假阴性，不推荐进行筛选，可作为标注信息供查看；
	1. Quick filter：Filter out records with <N `# of tools (predicted harmful or conserved)`. N could be 0. Since hazard prediction tools have high false positive and high false negative, we suggest to use the information as a reference, but not as a criterion of filter.
	2. Advanced filter: Use different thresholds for various tools. Since hazard prediction tools have high false positive and high false negative, we suggest to use the information as a reference, but not as a criterion of filter.
![有害性预测](http://i.imgur.com/y2rLocY.gif)

#### 基因水平相关注释 Annotations for genes
* 实例 Example

|OMIM|GeneTag|GO_BP|GO_MF|GO_CC|KEGG_Pathway|Proteins_Expression_profiles_of_Normal_Tissue|
|----|----- | ----| ----|----- | ----| ----|
|Neutrophilia, hereditary, 162830 (3)|novel|GO:0006952,defense response\|GO:0007155,cell adhesion\|GO:0007165,signal transduction	|GO:0004872,receptor activity\|GO:0004896,cytokine receptor activity|GO:0005576,extracellular region\|GO:0005886,plasma membrane\|GO:0005887,integral to plasma membrane	|hsa04060,Cytokine-cytokine receptor interaction\|hsa04630,Jak-STAT signaling pathway\|hsa04640,Hematopoietic cell lineage\|hsa05200,Pathways in cancer|"ENSG00000119535" "skin 2" "epidermal cells" "Not detected" "APE" "Supportive"|


* 列说明 Explanations

|Column|Explanation|
|----|----|
|OMIM|Information from OMIM for the mutated gene|
|Genetag|Whether the mutated gene has ever been reported for the studied disease before. If the mutation is in a causative gene for the studying disease, it will present "known" for that variant in this column; otherwise, "novel" will be presented. This utility depends on the information (HGNC symbol of known causative genes) provided to the pipeline|
|[GO](http://geneontology.org) BP|Gene ontology annotation in terms of biological process|
|[GO](http://geneontology.org) MF|Gene ontology annotation in terms of molecular function|
|[GO](http://geneontology.org) CC|Gene ontology annotation in terms of cellular component|
|KEGG||
|[The Human Protein Atlas](http://www.proteinatlas.org/about/download)||

* 推荐筛选操纵 Recommended manipulations

	1. 如果关注该疾病的已知致病基因，通过筛选`Genetag`，选择`Known`获得，注意该疾病已知致病基因是通过前期调研阶段获得
	2. 如果关注OMIM上有信息的基因，通过筛选`OMIM`列有信息的记录
	3. 如果关注特定组织上蛋白表达的基因，通过筛选`The Human Protein Atlas`列有信息的记录
	4. 如果关注基因在GO或KEGG的信息，通过查看GO、KEGG对应列的信息
	1. Use the built-in filter of Excel to view variants in known causative genes by tag 'Known' in `Genetag`. HGNC symbol of known causative genes should be provided to the pipeline before start bioinformatics analysis.
	2. If you are interested in genes with information in OMIM, perform filter on `OMIM`.
	3. If you are interested in genes expressed in certain tissue, perform filter on `The Human Protein Atlas`.
	4. If you are interested in genes with GO or KEGG annotation, perform filter on the corresponding columns.
![基因水平相关注释](http://i.imgur.com/tBI2Jhx.gif)

#### 转录本相关注释 Annotations for transcripts
由于可变剪切，一个基因通常会有多个转录本（平均10个），变异落在不同转录本上产生的功能影响会有所不同，因此注释时转录本的选择将影响分析的结果。为了尽量避免假阴性，同时兼顾转录本选择的可靠性，候选列表中给出了两种转录本的信息；第一种是功能最有害的转录本，第二种是权威转录本。

Due to alternative splicing, there may be several transcripts for a single gene. The same variant within different transcripts might have different consequence. For each variant our pipeline offers annotations for two transcripts that contains the corresponding variant. One is the transcript whose function was most affected by the mutation and the other is the canonical transcript of the gene defined by Ensembl.

* 实例 Example

|CLIN_SIG|IMPACT|Consequence|HGNC(SYMBOL)|Feature|BIOTYPE|HGVSc|HGVSp|EXON|INTRON|DOMAINS|SWISSPROT|TREMBL|UNIPARC|SIFT|PolyPhen|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|.|MED:11|missense_variant|EPHA2|ENST00000358432|protein_coding|ENST00000358432.5:c.71C>T|ENSP00000351209.5:p.Ala24Val|'1/17'|'.'|Low_complexity_(Seg):Seg&Cleavage_site_(Signalp):Sigp&PIRSF_domain:PIRSF000666|EPHA2_HUMAN|Q96HF4_HUMAN&Q8IZL0_HUMAN|UPI00000731AB|tolerated(0.56)|possibly_damaging(0.75)|


* 列说明 Explanations

|Annotation|Explanation|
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

* 推荐筛选操纵 Recommended manipulations

	1. 基于最有害转录本进行筛选
	2. IMPACT根据功能影响的有害性程度从1到34进行了编码，非常直观的，推荐根据IMPACT列进行筛选，优先考虑功能影响较严重的变异
	3. 注释给出转录本对应的SIFT、PolyPhen的预测，建议参考但不建议过滤
	4. 权威转录本也可作以上筛选，为了避免假阴性，不建议做过滤，得到较少候选后可比较各转录本信息进行详细解答
	5. 其他信息如HGVS、Exon、Intron、DOMAINS等更详细的描述了变异或提供了在蛋白层面进一步解读的ID，可供参考
	1. Filter based on transcript whose function was affected.
	2. Filter based on values in `IMPACT`; Values ranges from 1 to 34, with "1" meaning the most serious impact to the function.
	3. Use prediction from SIFT and PolyPhen as a guideline.
	4. Filter based on canonical transcript.
	5. Use information such as HGVS, Exon, Intron, and DOMAINS as guideline.	
![转录本相关注释](http://i.imgur.com/5TJItwT.gif)

#### 质控相关信息 Quality control
|Filter|
|:----:|
|ACC,TR,PASS|
|ACC,TR,VQSRTrancheSNP99.00to99.90|


* 域说明 Explanations

|Field|Explanation|Values|
|----|----|----|
|Target region or not|whether the varaint is inside ("TR") or outside ("FLANK") the target region of the capture chip used for this project|TR, FLANK|
|Concordance|We apply two variants calling strategies in our pipeline. The first is the common practice of using GATK HaplotypeCaller, and the second one is to call variants on cohorts of samples using the HaplotypeCaller in GVCF mode. There are discrepancies between the results from these two calling strategies. Since being unable to tell which is correct by now, we use the first filed in this column to indicate whether the two results are concordant. "ACC" means results from the two calling strategies are concordant, while "DIFF" means the opposite|ACC, DIFF|
|GATK filters|whether the corresponding variant has passed the GATK Variant Quality Score Recalibration(VQSR). Only the tag "PASS" means the variant is reliable according to the recalibration processure. However, there are false positive and false negative.|PASS, LowQual, VQSRTrancheSNP99.00to99.90, VQSRTrancheINDEL99.00to99.90, VQSRTrancheSNP99.90to100.00, VQSRTrancheINDEL99.90to100.00|

* 推荐筛选操纵 Recommended manipulations

	1. 对于Exome测序通常会获得芯片所设计探针覆盖的区域以及探针周边部分扩展区的数据，探针覆盖的区域通常就是我们说的目标区，这部分的测序深度通常较好，扩展区的数据也建议尽量利用，但深度或质量通常没有目标区好
	2. 对于同样的区域，不同的变异检测方法或工具可能得到不同的分型结果，流程处理过程中已经对这部分结果进行了调整，但不一定都能调整正确，分析时如果遇到不一致的记录需要注意，可通过sanger测序进行确认
	3. 流程使用GATK进行VQSR分析时，基于模型对每个位点进行了矫正，通过模型矫正的位点质量值较高，可优先考虑
	1. Target regions refer to those that are covered exactly by the designed probes. Generally speaking, such regions should have been well-sequenced. Flanking regions refers to +/-200bp around each target regions. Though flanking regions might not sequenced as well as the target regions, it is recommended to make best use of it.
	2. Different variant calling tools might produce different genotypes for the same position. Our pipeline will perform modification when there is discrepancy. However, not all modification are correct. It can only be validated by Sanger sequencing.
	3. Our pipeline perform GATK VQSR which use Gaussian model to find variants with high confidence. Variants with "PASS" are treated as reliable.

![质控相关注释](http://i.imgur.com/ywVfKDG.gif)

#### 家系分离信息 Cosegregation

* 实例 Example

|AD|AR|XL|
|----|----|----|
|AD:YY:2:3:0|AR:YN:0:3:0|XL:YN:0:0:0|

* 域说明 Explanations


|信息域|说明|取值范围|
|----|----|----|
|遗传模式||AD/AR/XL/Compound Heterozygous
|是否有明确分型||Y/N|
|是否共分离||Y/N|
|case分离的数据||大于等于0, 小于等于case样本数|
|control分离的数目||大于等于0, 小于等于control样本数|
|unknown表型的数目||大于等于0, 小于等于未知表型样本数|

|Field|Explanation|Value|
|----|----|----|
|Mode of inheritance||AD/AR/XL/Compound Heterozygous
|Genotype||Y/N|
|Cosegregate||Y/N|
|Number of cases that fit cosegregation||[0, #cases]|
|Number of controls that fit cosegregation||[0, #controls]|
|Number of individuals with unknown phenotype that fit cosegregation||[0, #individuals with unknown phenotype]|

* 推荐筛选操纵 Recommended manipulations

	考虑单基因疾病的致病变异倾向于直接影响基因的表达，在一个家系内通常假设疾病完全外显，基因型和表型在家系中呈现共分离，即家系成员中的患者都携带致病基因型，正常人都不携带致病基因型。如下图所示家系为近亲家系，AR遗传模式，2个case，3个control，则优先选择对应遗传模式下共分离的记录：`AR:YY:3:2:0`或`AR:NY:3:2:0`，其中`AR:NY:3:2:0`中的N表示在该位点存在样本没有明确分型（可能是深度不够），但有分型的样本都共分离，为了避免假阴性建议留下作为候选

Since mutations causing Mendelian diseases tend to affect gene functions directly, we usually suppose that causative mutations cosegregate with affected individuals within a predigree. That is affected family members are all disease caused genotype while unaffected family members are not. Figure below show how to filter based on cosegregation when the studying disease is AR inheritance. There are 2 affected samples (cases) and 3 unaffected samples (controls). It is recommended to keep records that are following the AR inheritance, that is AR:YY:3:2:0.
![家系分离信息](http://i.imgur.com/a3ZQdqF.gif)

#### 样本信息 Detailed sample information
* 实例 Example

|Detail_INFO_Format|detail-case-1|detail-case-2|detail-control-3|detail-control-4|detail-control-5|case-1|case-2|control-3|control-4|control-5|
|----|----|----|----|----|----|----|----|----|----|----|
|BGI_GD:DNM:SL_GT:ROH:FL_GT:AD:GQ|'d(M-P)\|d(P-M):DNM-FP:0/1:ROH-lt5M:0/1:2,6:45'|'d(M-P)\|d(P-M):DNM-FP:0/1:ROH-lt5M:0/1:7,3:86'|'gd-unknown:DNM-unknown:0/0:ROH-lt5M:0/0:11,0:21'|'gd-unknown:DNM-unknown:0/0:ROH-lt5M:0/0:6,0:.'|'g(B-N):DNM-unknown:0/0:ROH-Unkown:0/0:7,0:21'|'0/1'|'0/1'|'0/0'|'0/0'|'0/0'|

* 域说明 Explanation

|Field|Explanation|Value|
|----|----|----|
|Detail_INFO_Format|This column specifies the tag types and order (colon-separated). This is followed by one column per sample, with the colon-separated tag in this field corresponding to the types specicfied in this column. Seven keywords are prsented|BGI_GD:DNM:SL_GT:ROH:FL_GT:AD:GQ|
|BGI_GD|基于子代及其双亲在该位点的基因型判断等位基因的来源，是通过遗传获得，还是通过de novo突变获得|g(B-N), d(M-P)\|d(P-M), g(B-N), d(M-P), d(P-M), d(N-B)fp, d(M-P)\|d(N-B)fp, g(B-N)\|d(P-M), g(B-N)\|d(P-M), g(B-N)\|d(M-P), d(P-M)\|d(N-B)fp, g(B-N)\|d(M-P), gd-unknown, g(B-N), g(B-N)|
|DNM|基于随机森林算法对在trio家系中分型符合de novo的SNV进行分类判断，可有效区分假阳性的De novo SNV，暂时只能处理常染色体和X染色体上的SNV，不针对InDel|DNM-TP, DNM-FP|
|SL_GT|GATK样本水平分型结果||
|ROH|纯合区段分析结果，如果考虑近亲婚配，纯合致病变异通常落在ROH-gt5M的区域，即大于5M的纯合区段内|ROH-unknown, ROH-lt5M, ROH-gt5M|
|FL_GT|GATK样本水平分型结果||
|AD|等位基因深度，各等位基因深度以逗号分隔，顺序与ref,alt的顺序对应||
|GQ|基因型质量值，来自家系水平分型|0~99|

|Field|Explanation|Value|
|----|----|----|
|Detail_INFO_Format|This column specifies the tag types and order (colon-separated). This is followed by one column per sample, with the colon-separated tag in this field corresponding to the types specicfied in this column. Seven keywords are prsented|BGI_GD:DNM:SL_GT:ROH:FL_GT:AD:GQ|
|BGI_GD|Tag that given to each sample based on the genotypes of his/her parents at the corresponding position. It describes from who each allele comes from|g(B-N), d(M-P)\|d(P-M), g(B-N), d(M-P), d(P-M), d(N-B)fp, d(M-P)\|d(N-B)fp, g(B-N)\|d(P-M), g(B-N)\|d(P-M), g(B-N)\|d(M-P), d(P-M)\|d(N-B)fp, g(B-N)\|d(M-P), gd-unknown, g(B-N), g(B-N)|
|DNM|Random forest classifier to distinguish true de novo SNVs|DNM-TP, DNM-FP|
|SL_GT|Genotype result from GATK on sample level||
|ROH|Runs of homozygosity|ROH-unknown, ROH-lt5M, ROH-gt5M|
|FL_GT|Genotype result from GATK on family level|||
|AD|Allelic read depths for the ref and alt alleles||
|GQ|Genotype quality score derived from GATK on family level|0~99|

* 推荐筛选操纵 Recommended manipulations

	ROH：对于进行婚配的家系，可以进行纯合子定位分析，候选列表中样本详细信息部分的`ROH`标签可以筛选出纯合子区段。如下图所示，先筛选出对应遗传模式下共分离的记录，再更加纯合区段信息筛选出大于等于5M的纯合区段（越大的区域越可能是近亲婚配来自同一祖先的区段）

	ROH：When the studying predigree is consanguineous union, homozygosity mapping analysis will be of great help. ROH tag in each sample detailed information column indicates such information. As showed below, for AR inheritance disease of consanguineous family, first filter out records that do not follow the AR inheritance pattern, then keep those with ROH-gt5M. Greater ROH regions are more likely the identical haplotypes which the parents themselves derived from the common ancestor.


![样本信息-ROH](http://i.imgur.com/ZxTMUBx.gif)

* 推荐筛选操纵 Recommended manipulations

	DNM：对于trio家系，可以考虑De novo突变，候选列表中样本详细信息部分的`BGI_GD`和`DNM`标签可以筛选出纯合子区段。如下图所示，先筛选出对应遗传模式下共分离的记录，再根据随机森林模型预测的结果找出真阳性的 De novo SNV。

	DNM: BGI_GD and DNM tags can be used for de novo mutations. Figure below show first keep records that cosegregate with corresponding inheritance, then use the DNM tag to find de novo SNVs that were considered as true positive by random forest classifier.

![样本信息-DNM](http://i.imgur.com/tf2cLZ1.gif)


> BGI_GD
> * 格式：   
	a(b-c)或gd-unknown
> * 说明：   
	该标签根据子代及其双亲在该位点的基因型进行判断获得，用以描述子代等位基因的来源情况；   
	a，描述该位点等位基因的来源，通过遗传获得，还是通过de novo突变获得，值可以是[g,d]，分别表示germline和de novo；   
	(b-c)，括号内‘-’分开的左右两个字符分别描述遗传和de novo的等位基因来源情况，值可以是[M,P,B,N],分别表示matermal(母本的)， paternal（父本的）, both（亲本的）, none（非亲本的）；   
	gd_unknown，表示未能判断该位点等位基因的来源，通常没有双亲信息时会出现这种情况；   
> * 实例：   
	g(B-N),表示该个体在该位点两个等位基因都来自遗传，没有发生de novo突变，所以该位点的基因型来自种系遗传；   
	d(M-P),表示该个体在该位点两个等位基因中来自父本的等位基因发生了de novo，所以判断该位点存在de novo的情况
> * 应用：
	1. 如果只考虑遗传获得的基因型，分析是可以过滤掉d(b-c)的记录   
	2. 如果只考虑de novo的情况，可以过滤掉g(b-c)的记录，当关注de novo SNV时，可结合DNM标签，关注通过随机   森林算法预测的高质量de novo SNV，当关注de novo InDel时，可结合varType筛选InDel变异，再对剩下的基因进行解读    

> BGI_GD
> * format：   
	a(b-c)或gd-unknown
> * Explanation：   
	This tag is given to each sample based on the genotype of his/her parents at the corresponding position. It can be used to describe from who each allele comes from.
	a, indicates whether the allele is germline or a de novo. Values for it could be [g, d], which represents germline and de novo, respectly.   
	(b-c), '-' inside brackets separates two characters that describe the source of the allele. Values for 'b' and 'c' could be [M, P, B, N], which represents maternal, paternal, both, none.  
	gd_unknown, meaning that the pipeline can not tell the source of each allele for that sample. This happens when parents genotypes are unknown.

> * Example：   
	g(B-N), means that both allele of the sample are germline;   
	d(M-P), means that allele from paternal side is a de novo mutation. 
> * Function：
	1. Filter out records with d(b-c) when germline genotypes are primarily interest;
	2. Filter out records with g(b-c) when de novo mutations are primarily interest. If the variants are de novo SNVs, then tag DNM should be used to tell which are more reliable. 当关注de novo InDel时，可结合varType筛选InDel变异，再对剩下的基因进行解读    



----------