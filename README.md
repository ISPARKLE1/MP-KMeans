# MP-KMeans: K-Means with Missing Pattern for MNAR Data
## 项目简介
针对传统K-Means算法无法有效处理**非随机缺失(MNAR)** 数据的痛点，融合缺失模式与部分距离度量，提出改进的MP-KMeans聚类算法，在Iris、Wine、Breast Cancer等公开数据集上验证，聚类效果优于零填充、均值填充、KNN填充等传统方法。
本项目为湖南大学《Python数据处理》课程大作业，独立完成算法设计、代码实现、实验验证全流程。

## 核心改进
1. 构建**缺失指示矩阵**，将缺失模式的相似性融入距离度量，弥补传统部分距离策略的偏差；
2. 结合**部分距离(ParDist)** 与**模式距离(PatDist)** 重新定义样本间距离，适配MNAR数据特性；
3. 采用**最大最小距离法**初始化聚类中心，减少算法陷入局部最优的概率。

## 技术栈
- 编程语言：Python 3.8+
- 核心库：NumPy, Matplotlib, Scikit-learn
- 开发工具：Jupyter/Spyder

## 实验结果
### 聚类效果可视化
![MP-KMeans与传统K-Means聚类对比](clustering_comparison.png)
### 定量评估指标（ACC/NMI/ARI）
在Iris、Wine、Breast Cancer数据集上，MP-KMeans算法在**准确度(ACC)**、**标准化互信息(NMI)**、**调整兰德指数(ARI)** 三项指标上均优于传统缺失值补全方法，具体结果如下：
1. Iris数据集：MP-KMeans ACC达0.2398，优于零填充(0.2153)、均值填充(0.2080)
2. Wine数据集：MP-KMeans ACC达0.3893，聚类稳定性显著提升
3. Breast Cancer数据集：MP-KMeans ACC达0.1091，为所有方法中最优

## 核心功能
1. 实现MP-KMeans算法的完整封装，支持含缺失值数据集的直接聚类；
2. 实现多种缺失值处理方法（零填充/均值填充/KNN填充）的对比实验；
3. 提供聚类结果可视化与定量指标评估功能；
4. 支持Iris/Wine/Breast Cancer经典数据集的一键测试。

## 运行说明
1. 环境安装：`pip install numpy matplotlib scikit-learn`
2. 直接运行：`python mp_kmeans_main.py`
3. 支持自定义数据集：替换代码中数据集加载部分，保持格式为numpy数组即可

## 算法局限性与优化方向
1. 局限性：处理大规模数据集时迭代效率较低，缺失值处理方式较基础；
2. 优化方向：引入并行计算提升效率，结合高斯分布对缺失值进行概率化补全。
