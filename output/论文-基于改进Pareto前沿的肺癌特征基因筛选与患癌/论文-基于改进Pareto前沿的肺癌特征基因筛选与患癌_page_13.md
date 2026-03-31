表2-1 TCGA数据库包含的数据类型

<table><thead><tr><th>数据类别 (Data Category)</th><th>详细说明</th></tr></thead><tbody><tr><td>DNA Methylation</td><td>癌症样本DNA的甲基化情况</td></tr><tr><td>Clinical</td><td>包括病人的一般情况、诊治情况、TNM分期、<br/>肿瘤病理、生存情况等</td></tr><tr><td>Copy Number Variation</td><td>癌症样本基因组的拷贝数变异情况</td></tr><tr><td>Sequencing Reads</td><td>癌症样本测序读取情况</td></tr><tr><td>Biospecimen</td><td>与癌症患者相关的生物样本信息</td></tr><tr><td>Transcriptome Profiling</td><td>癌症患者样本中的基因组转录产物进行分析和<br/>测量的数据情况</td></tr><tr><td>Simple Nucleotide Variation</td><td>对癌症患者样本中的基因组中的单个核苷酸变<br/>异进行分析和记录的数据情况</td></tr></tbody></table>

TCGA 数据库是一个庞大的资源库,研究人员已经深入挖掘其中的信息资源,从多个角度进行了大量研究,并在学术期刊上发表了众多相关论文[36][37][38]。且数据结果可靠,免费提供给科学界[39]。鉴于此,本文选择利用TCGA数据库中的肺癌患者的临床资料(Clinical)和转录数据(Transcriptome Profiling),来进行实证分析。

### 2.1.2 TCGA 数据的下载与整理

访问TCGA的官方网站,选择搜索条件如下:点击Cohort Builder,从Cohort Builder 的Project栏目中勾选“TCGA-LUAD”;再点击Repository,分布从Repository的Data Category栏目中勾选“transcriptome profiling”、Data Type栏目中勾选“Gene Expression Quantification”,选择以上检索条件下的所有文件,把他们放进购物车,只需点击“Add All Files to Cart”按钮,就能满足后续批量下载的需求。确认后可从Cart中下载并导出600

7