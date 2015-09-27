##附录
###候选列表格式说明

`CHR`

- 染色体
- chromosome: An identifier from the reference genome pointing to a contig in the assembly file

`POS`

- 染色体坐标
- position: The reference position, with the 1st base having position 1

`ID` 

- 发生变异的位置在dbsnp或COSMIC中对应记录的ID，没有则标注为`.`
- identifier: Semi-colon separated list of unique identifiers where available. If this is a dbSNP variant it is encouraged to use the rs number(s). No identifier should be present in more than one data record. If there is no identifier available, then there will be dot in this column.
*注意：标注ID的时候只考虑了位置，如果数据库中在该坐标有变异，怎标注数据库中记录的ID，变异类型不一定相同；对于InDel只要InDel区域内包含数据库中的变异记录，则标注出

`REF` 

- 参考基因组序列，`POS`对应序列最左边的碱基坐标
- reference base(s): Each base must be one of A, C, G, T, N (case insensitive). Multiple bases are permitted. The value in the POS column refers to the position of the first base in the String. For simple insertion and deletions in which either the REF or one of the ALT alleles would otherwise be null/empty, the REF and ALT Strings must include the base before the event (which must be reflected in the POS column), unless the event occurs at position 1 on the contig in which case it must include the base after the event.

`ALT` 

- 变异，单个样本或多个样本在`POS`位置检测出的不同于`REF`的序列，有多个时用逗号分隔
- alternate base(s): Comma separated list of alternate non-reference alleles called on at least one of the samples. Options are base Strings made up of the bases A, C, G, T, N (case insensitive).

```
候选列表中的基因型沿用VCF格式的规范，使用`0/0`表示纯合的REF，`0/1`表示杂合变异，`1/1`表示纯合变异，其中的0,1,2等编码规则为：REF，ALT从左到右依次编码为0,1,2,...，看到对应的编码即能对应上实际的基因型
```

`VarType` 

- 变异类型，分为SNV和InDel，此处的VarType与下一个域 `Allele` 对应
- variant type: When the record is a point mutation, it is SNV. When the record is a insertion or deletion, it is INDEL.

`Allele` 

- 等位基因，
- Allele detected for this position (POS). It should be one of the bases list in the ALT column. There will be several lines of records for the position if more than one alternate is found.

`# of databases (AF>0.005)` 

- 数据库数，根据后续10个群体频率库中有多少个数据库记录的等位基因频率大于设定的阈值（默认为0.005）进行标注，可用于进行快速的筛选操作，后续10列分别给出每个群体数据库中记录的等位基因频率
- Number of databases in which the allele (present ahead) frequency is >0.005. We used 10 databases (both public and in-house databases) in our pipeline.  

|数据库|数据库类型|样本数情况|相关链接|
|---
|KG|公共数据库|~2500 WES/WGS|
|ESP|供数据库|~6500 WES|
|PVFD|BGI内部数据库|~1000 WES/WGS|
|IN-HOUSE-1|BGI内部数据库|~1000 WES|
|IN-HOUSE-2|BGI内部数据库|~1000 WES|
|IN-HOUSE-3|BGI内部数据库|~200 WGS|
|CG|公共数据库|51 WGS|
|HapMap|公共数据库|270 WGS|
|Wellderly|公共数据库|454 WGS
|ExAC|公共数据库|~60,000 WES|

(9)~(18): Names of databases mentioned in point (8). If no frequency is available, it will present "-1" in the corresponding column.

|芯片类型|芯片厂商|芯片大小|样本数|
|---
|SureSelect_Human_All_Exon_V1|Agilent|38.00Mbp|71|
|SureSelect_Human_All_Exon_V2|Agilent|44.00Mbp|1103|
|SureSelect_Human_All_Exon_50Mb|Agilent|50.00Mbp|390|
|SureSelect_Human_All_Exon_V4|Agilent|51.00Mbp|27|
|SureSelect_Human_All_Exon_V4+UTRs|Agilent|71.00Mbp|7|
|SeqCapEZ_Exome_v2.0|NimbleGen|44.1Mbp|1026|
|SeqCapEZ_Exome_v3.0|NimbleGen|64Mbp|82|

(19) # of tools (predicted harmful or conserved): The number of hazard prediction tools that have predicted the variant as a deleterious mutation.
(20)~(22): Hazard prediction tools that have been used in our analysis pipeline.
|预测工具|说明|阈值|链接|
|---
|SIFT||Deleterious(<0.05)||
|PolyPhen2_HDIV||Probably damaging (>=0.957), possibly damaging (0.453<=pp2_hdiv<=0.956); benign (<=0.452)||
|PolyPhen2_HVAR||Probably damaging (>=0.909),possibly damaging (0.447<=pp2_hdiv<=0.909); benign (<=0.446)||
|LRT||-||
|MutationTaster||-||
|MutationAssessor||Deleterious(>1.938)||
|FATHMM||Deleterious(<-1.5)||
|GERP++||Deleterious(>3)||
|PhyloP||Deleterious(>2.5)||
|SiPhy||-||
|Gerp||||
|PhastCons||Deleterious(>0.6)||
|GWAWA||-||


`OMIM` Information from OMIM for the mutated gene.
`Genetag`: Whether the mutated gene has ever been reported for the studied disease before. If the mutation is in a causative gene for the studying disease, it will present "known" for that variant in this column; otherwise, "novel" will be presented. This utility depends on the information (HGNC symbol of known causative genes) provided to the pipeline.
`GO_BP` - Gene ontology annotation in terms of biological process. Gene Ontology (GO) is an international standardized gene functional classification system which offers a dynamic-updated controlled vocabulary and a strictly defined concept to comprehensively describe properties of genes and their products in different organism. GO has three categories: molecular function, cellular component and biological process. For detailed information, please refer to http://geneontology.org/.
`GO_MF` - Gene ontology annotation in terms of molecular function.
`GO_CC` - Gene ontology annotation in terms of cellular component.
`KEGG_Pathway`: KEGG PATHWAY annotation. KEGG (Kyoto Encyclopedia of Genes and Genomes) PATHWAY database is a collection of pathway maps integrating many entities including genes, proteins, RNAs, chemical compounds, glycans, and chemical reactions, as well as disease genes and drug targets, which are stored as individual entries in the other databases of KEGG. For detailed information, please refer to http://www.genome.jp/kegg/.
`Proteins_Expression_profiles_of_Normal_Tissue`: Annotations for the involved gene acquired from Human Proteome Project, which include annotated cell type ("Cell type"), expression value ("Level"), the type of annotation ("Expression type"), and the reliability or validation of the expression value ("Reliability"). For detailed information, please refer to http://www.proteinatlas.org/about/download.

|注释|说明|
|---
|CLIN_SIG|clinical significance of variant from dbSNP; It should be one of the following value [unknown, untested, non-pathogenic, probable-non-pathogenic, probable, pathogenic, pathogenic, drug-response, histocompatibility, other];|
|IMPACT|impact of variant, ranging from 1 to 25, with "1" meaning the most serious impact to the function|
|Consequence|Consequence: consequence type of the corresponding variation, detailed information please refer to http://asia.ensembl.org/info/genome/variation/predicted_data.html#consequences|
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

(30)~(61): Various annotations for transcripts which include the variant position. There may be several transcripts for a gene due to alternative splicing. Columns (30) to (45) present annotations for the transcript whose function was most affected by the mutation while columns (46) to (61) present annotations for the canonical transcript of the gene defined by Ensembl. (30)CLIN_SIG: clinical significance of variant from dbSNP; It should be one of the following value [unknown, untested, non-pathogenic, probable-non-pathogenic, probable, pathogenic, pathogenic, drug-response, histocompatibility, other]; (31)IMPACT: impact of variant, ranging from 1 to 25, with "1" meaning the most serious impact to the function; (32)Consequence: consequence type of the corresponding variation, detailed information please refer to http://asia.ensembl.org/info/genome/variation/predicted_data.html#consequences ;(33)HGNC(SYMBOL): gene symbol from HGNC; (34)Feature: Ensembl stable ID of feature; (35)BIOTYPE: Biotype of transcript or regulatory feature; (36)HGVSc: the HGVS coding sequence name; (37)HGVSp: the HGVS protein sequence name; (38)Exon: the exon number involved in the mutation (out of total number); (39)Intron: the intron number involved in the mutation (out of total number); (40)DOMAINS: the source and identifer of any overlapping protein domains; (41)SWISSPROT: UniProtKB/Swiss-Prot identifier of protein product; (42)TREMBL: UniProtKB/TrEMBL identifier of protein product; (43)UNIPARC: UniParc identifier of protein product; (44)~(45): prediction and/or score from hazard prediction tools of SIFT and PolyPhen; Explanation for columns(46)~(61) are similar to that of (30)~(45), but they are regarding to the canonical transcript of the gene.
(62) Filter: There are three fields in this column. We apply two variants calling strategies in our pipeline. The first is the common practice of using GATK HaplotypeCaller, and the second one is to call variants on cohorts of samples using the HaplotypeCaller in GVCF mode. There are discrepancies between the results from these two calling strategies. Since being unable to tell which is correct by now, we use the first filed in this column to indicate whether the two results are concordant. "ACC" means results from the two calling strategies are concordant, while "DIFF" means the opposite. The second field of this column indicates whether the varaint is inside ("TR") or outside ("FLANK") the target region of the capture chip used for this project. The third field of the column indicates whether the corresponding variant has passed the GATK Variant Quality Score Recalibration(VQSR). Only the tag "PASS" means the variant is reliable according to the recalibration processure. However, there are false positive and false negative.
(63)AD: This column supposes that the inheritance mode of the disease is autosomal dominant (AD), and presents information telling whether the sequenced samples fitted into this inheritance mode. There are five filed in this column. The first field is "AD", meaning that the inheritance mode is autosomal dominant. The second field indicates whether all the sequenced samples have been successfully genotyped and whether the genotyped samples follow the inheritance mode. The value for this field could be [YY, YN, NY, NN]. "Y" means "YES" and "N" means "NO". The first letter of this tag indicates the genotype result for all sequenced samples. In other words, if ALL samples are successfully genotyped, the first letter will "Y", otherwise it will be "N". The second letter indicates whether the genotyped samples fitted the corresponding inheritance mode. If they do, the second letter will be "Y", otherwise it will be "N". The third field presents the number of cases whose genotypes are concordant with the AD inheritance mode. The forth field presents the number of control whose genotypes follow the corresponding mode.For example, If there are five sequenced samples, two cases, two controls and one sample with unknown phenotype. If ALL five samples have been successfully genoytped and all the cases and controls follow the AD inheritance (only the cases carry the varaint in their genotypes), the column will present "AD:YY:2:2:1". If any one of the five samples has failed genotyping, but the successfully genotyped samples fit the AD inheritance, then this column will present "AD:NY", and the numbers depends on how many cases and controls have been successfully genotyped. However, If any one of the genotyped samples fail to follow the corresponding inheritance, then "AD:NN" will be given.
(64)AR: This column supposes that the inheritance mode of the disease is autosomal recessive (AR), and presents information telling whether the sequenced samples fitted into this inheritance mode. The explanation for each field is similar to that of "AD" column.
(65)XL: This column supposes that the inheritance mode of the disease is X chromosome linkage, and presents information telling whether the sequenced samples fitted into this inheritance mode. The explanation for each field is similar to that of "AD" column.
(66)Detail_INFO_Format: This column specifies the tag types and order (colon-separated). This is followed by one column per sample, with the colon-separated tag in this field corresponding to the types specicfied in this column. Seven keywords are prsented. 
"BGI_GD": This tag illustrates where the alleles of the offsprings in the sequenced trios are derived from. Information will be presented in form of "A(B-C)". Value for "A" could be [g, d]. "g" indicates that the both alleles of the corresponding sample are from his or her parents while "d" means that there is a de novo mutation. "B" and "C" illustrate from whom the offsprings gain their germline alleles and de novo mutations. Values for "B" and "C" could be [M,P,B,N]. "M" stands for "matermal", "P" for "paternal", "B" for "both" and "N" for "NO". If information of parents is not available, then this tag will be presented as "gd_unknown". If any one of the trios fails to be genotyped, then it will be presented as "". For example, "g(B-N)" means that the the two alleles are inherited from parents, there is NO de novo mutation. "d(M-P)" means that the inherited allele is from his or her mother, and that the allele from his/her father develops a mutation.
"DNM": De novo mutation. The pipeline also applies a random forest classifier to distinguish true de novo mutations. Values for this field DNM could be [Unknown, T, F]. "Unknown" means the classifier is not sure whether the varaint is a de novo mutation or not. "T" represents "TRUE" while "F" stands for "False".
"SL_GT" and "FL_GT": As mentioned before, we used two calling strategies in our pipeline. One is based on sample level, the other is based on family level. "SL_GT" is the genotype result from the former strategy, and "FL_GT" is the genotype result from the latter strategy.
"ROH": Runs of homozygosity. ROH are sizeable stretches of homozygous genotypes at consecutive polymorphic DNA marker positions. Generally speaking, offsprings of consanguineous marriage are more likely to inherit from each parent identical haplotypes which the parents themselves derived from the common ancestor. Causative mutations are probably locate in such regions if the disease follows an AR inheritance mode. For each variant, the pipeline analysize the runs of homozygosity around it. This ROH information is helpful when studying AR disease, especially for cases of consanguineous marriage. Values for ROH could be [unknown, lt5M, gt5M]. "unknown" indicates that no ROH was found around the variant from the exome data at hand. "lt5M" means that the ROH around the variant is less than 5Mb, while "gt5Mb" means that length of ROH is greater than 5Mb. 
AD: Allelic read depths for the ref and alt alleles.
GQ: Conditional genotype quality, encoded as a phred quality -10lgP(genotype call is wrong, conditioned on the site's being variant) (Integer).










