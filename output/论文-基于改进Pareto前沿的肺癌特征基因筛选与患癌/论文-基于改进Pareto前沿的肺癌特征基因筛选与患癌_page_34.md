表3-3随机森林筛选部分结果

<table><thead><tr><td>序号</td><td>基因ID</td><td>平均MDI</td></tr></thead><tbody><tr><td>1</td><td>AGER</td><td>6.2709</td></tr><tr><td>2</td><td>CLEC3B</td><td>5.6915</td></tr><tr><td>3</td><td>ADRB2</td><td>5.6677</td></tr><tr><td>4</td><td>SAPCD2</td><td>5.6106</td></tr><tr><td>5</td><td>TEDC2</td><td>5.4318</td></tr><tr><td>6</td><td>LANCL1.AS1</td><td>4.9425</td></tr><tr><td>7</td><td>RS1</td><td>4.0581</td></tr><tr><td>8</td><td>ARHGEF39</td><td>3.4221</td></tr><tr><td>9</td><td>GOLM1</td><td>3.0711</td></tr><tr><td>10</td><td>SPN</td><td>2.5741</td></tr><tr><td>11</td><td>AC236972.3</td><td>2.4320</td></tr><tr><td>12</td><td>DPEP2</td><td>2.3456</td></tr><tr><td>13</td><td>UBE2T</td><td>2.0068</td></tr><tr><td>14</td><td>AGMAT</td><td>1.8392</td></tr><tr><td>15</td><td>ODAM</td><td>1.8154</td></tr></tbody></table>

通过上述筛选流程,共移除了63个基因,显著减少了基因集的维度,同时保留了对模型预测能力有重要贡献的基因。从而提高了模型的效率,还增强了其在实际应用中的可解释性和稳定性。

## 3.4 Pareto 前沿分析

为了进一步筛选出在基因重要性和表达稳定性之间达到最优平衡的基因,我们在3.3节的基础进一步采用了 Pareto 前沿分析方法。具体步骤如下:

1. 计算基因重要性评分: 使用随机森林模型对每个基因进行重要性评分的计算。这一评分反映了基因在模型中的贡献程度,为后续的多目标优化提供了关键指标。
2. 评估基因表达的稳定性: 计算每个基因的表达变异系数 (Coefficient of Variation),

28