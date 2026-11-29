# TAROT: Targeted Data Selection via Optimal Transport

- source_pdf: ../../../../../../pdf/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT.pdf
- extraction_tool: PyMuPDF
- extraction_date: 2026-11-29
- status: automatic-text-extraction; not manually verified
- pagination: physical PDF pages, starting at 1

> Copia de trabajo para búsqueda y citas. Verifica tablas, fórmulas, figuras y orden visual en el PDF original o en el PNG de la página.

<!-- PDF page 1 -->

## Página PDF 1

[Vista original de la página 1](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-01.png>)

![Página PDF 1, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-01.png>)

arXiv:2412.00420v2  [cs.LG]  2 Jul 2025
TAROT: Targeted Data Selection via Optimal Transport
Lan Feng 1 * Fan Nie 2 * Yuejiang Liu 2 Alexandre Alahi 1
Abstract
We propose TAROT, a Targeted data selection
framework grounded in Optimal Transport the-
ory. Previous targeted data selection methods
primarily use influence-based greedy heuristics
to enhance domain-specific performance. These
methods perform well on limited, unimodal data
(i.e., data following a single pattern) but become
less effective as target data increases in com-
plexity. Specifically, in multimodal distributions,
these heuristics fail to account for multiple in-
herent patterns, leading to suboptimal data selec-
tion. This work identifies two primary factors
contributing to this limitation: (i) the dispropor-
tionate impact of dominant feature components
in high-dimensional influence estimation, and (ii)
the restrictive linear additive assumptions inherent
in greedy selection strategies. To address these
challenges, TAROT incorporates whitened fea-
ture distance to mitigate dominant feature bias,
offering a more reliable measure of data influence.
Building on this, TAROT uses whitened feature
distance to quantify and minimize the optimal
transport distance between the selected data and
target domains. Notably, this minimization also
facilitates the estimation of optimal selection ra-
tios. We evaluate TAROT across multiple tasks,
including semantic segmentation, motion predic-
tion, and instruction tuning. Results consistently
show that TAROT outperforms state-of-the-art
methods, highlighting its versatility across various
deep learning tasks. Code is available at: https:
//github.com/vita-epfl/TAROT.
1. Introduction
Expanding model capacity and data volume has emerged
as a key strategy in both computer vision (CV) and large
*Equal contribution
1EPFL, Switzerlanzd 2Stanford, USA.
Correspondence to: Yuejiang Liu <yuejiang.liu@stanford.edu>,
Alexandre Alahi <alexandre.alahi@epfl.ch>.
Proceedings of the 42 nd International Conference on Machine
Learning, Vancouver, Canada. PMLR 267, 2025. Copyright 2025
by the author(s).
Figure 1: Left: the selection objective of TAROT, designed
to minimize optimal transport costs. The method operates
on a target distribution and a candidate data pool, selecting
a subset from the candidate data to reduce transport costs.
Right: the approximate performance improvements and
data efficiency achieved by TAROT across various tasks.
It illustrates that TAROT consistently enhances task per-
formance in different domains while requiring less data.
Detailed experimental results are provided in Section 4.
language models (LLMs) (Achiam et al., 2023; Zou et al.,
2024; Oquab et al., 2023; Feng et al., 2024). However, train-
ing a model on all available data may not be optimal or
feasible, as data quality varies and computational resources
are often limited (Albalak et al., 2024; Liu et al., 2024; En-
gstrom et al., 2024; Kang et al., 2024). To address this,
recent research has introduced targeted data selection meth-
ods. These methods aim to select data from a candidate pool
that maximizes model performance on specific target tasks.
Recent methods (Xia et al.; Engstrom et al., 2024) address
this challenge using a two-step approach: (1) influence es-
timation, which calculates data influence scores between
the candidate and target datasets, and (2) greedy heuristics,
which selects data with the highest average influence scores
for the target dataset.
Although these selection paradigms have shown to be ef-
fective in LLM applications (Engstrom et al., 2024; Xia
et al.), they rely heavily on the assumption that influence
functions are additive. This means that the influence of
multiple training samples on a target sample can be added
together. However, as noted by Hu et al. (2024), this as-
sumption, while efficient and broadly applicable, fails even
in simple linear regression scenarios. One main reason why
the additivity assumption works well in some cases is the
simple and unimodal distribution of the target domain, such
1

<!-- PDF page 2 -->

## Página PDF 2

[Vista original de la página 2](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-02.png>)

![Página PDF 2, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-02.png>)

TAROT: Targeted Data Selection via Optimal Transport
Figure 2: Overview of TAROT. Left: Raw gradient features are whitened and projected onto a unit hypersphere. Right:
A greedy algorithm iteratively selects candidate samples. During the second iteration, adding two new distant data points
increases the overall transport cost, prompting the algorithm to stop. As a result, only in-distribution data points are selected
to minimize the OT distance.
as a single task (e.g. code generation) in LLMs. In these sit-
uations, adding up the influences provides a good estimate
of how a candidate sample impacts the entire target task.
However, in other contexts like motion prediction, where
data distributions are often complex and multimodal, this
approach falls short. In such cases, the summed influence
does not capture the diverse nature of the target distribution,
reducing its effectiveness.
To this end, we adopt a distribution-matching approach for
targeted data selection. We first introduce whitened feature
distance (WFD), an influence estimation method designed
to mitigate the bias from dominant features. The benefits
of feature whitening are also discussed in (Ermolov et al.,
2021). Using WFD as pairwise cost estimation between
data points, we develop TAROT, an Optimal Transport
(OT)-based targeted selection framework. This method se-
lects data that minimizes the OT distance between the target
distribution and the selected samples. Figure 1 illustrates
the selection objective of our approach. Our choice of OT
is also supported by findings in (Just et al., 2023), which
demonstrate that training models on source data with smaller
OT distances to the target domain improves domain-specific
performance.
To validate the general effectiveness of our method, we
conduct experiments on semantic segmentation, motion
prediction, and instruction tuning tasks. Extensive results
demonstrate that our approach consistently outperforms pre-
vious methods. Notably, models trained on smaller, domain-
relevant datasets often surpass those trained on larger, less
relevant datasets. In summary, our contributions are:
• Improved influence estimation: we present WFD as a
reliable measure of data influence.
• Distribution matching-based data selection: we propose
TAROT, an OT-based pipeline for targeted data selection
that reduces distributional differences between the target
and selected datasets.
• Broad applicability and improved performance: ex-
tensive experiments in CV and LLMs demonstrate that
TAROT consistently outperforms existing methods, allow-
ing models trained on smaller, targeted datasets to match or
surpass the performance of those trained on full datasets.
2. Preliminary
2.1. Data Influence Formulation
Following Pruthi et al. (2020), we summarize how to esti-
mate the influence of a training data point on held-out data
using a first-order approximation of training dynamics.
First-order Approximation to Per-step Influence. Sup-
pose xi is the only training sample at time step t, and the
model θt is updated based on the loss L(xi; θt) using SGD
with learning rate ηt. The per-step influence of xi on a
target sample x is defined as the reduction in the loss of x
caused by training on xi. This can be approximated using a
first-order Taylor expansion. The per-step influence is:
−ηt⟨∇L(xi; θt), ∇L(x; θt)⟩,
(1)
where ∇L(xi, x; θt) is the loss gradient.
Trajectory Influence via Checkpoints. For practicality,
Pruthi et al. (2020) compute the trajectory influence by
summing the per-step influences over epochs:
InfSGD(xi, x) ≜
N
X
i=1
ηi⟨∇L(x; θi), ∇L(xi; θi)⟩.
(2)
2.2. Background on Optimal Transport
Given a complete, separable metric space X and probabil-
ity measures α, β ∈P(X), the Kantorovich formulation
(Kantorovitch, 1958) of OT is defined as:
OT(α, β) ≜
min
π∈Π(α,β)
Z
X×X
c(x, y) dπ(x, y),
(3)
where c(·, ·) : X × X →R+ is a cost function, and Π(α, β)
is the set of couplings with marginals α and β.
2

<!-- PDF page 3 -->

## Página PDF 3

[Vista original de la página 3](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-03.png>)

![Página PDF 3, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-03.png>)

TAROT: Targeted Data Selection via Optimal Transport
In practice, the measures α and β are approximated using
finite samples {x(i)} and {y(j)}, with corresponding dis-
crete measures α = Pn
i=1 aiδx(i) and β = Pm
j=1 bjδy(j).
The pairwise costs form an n × m matrix C, where Cij =
c(x(i), y(j)). Solving this problem as a linear program is
computationally expensive, with cubic complexity. In im-
plementation, we use the Sinkhorn algorithm (Cuturi, 2013)
for efficient calculation.
3. Method
The failure modes of influence-based greedy heuristics have
been systematically studied in (Hu et al., 2024). Specifically,
errors in the influence function and the inability to account
for the non-additive nature of collective influence can cause
these heuristics to fail even in simple linear regression tasks.
In contrast, we formulate targeted data selection as a dis-
tribution matching problem, aiming to select a subset of
candidate data that closely aligns with the target distribu-
tion. We employ the OT distance to quantify the discrepancy
between distributions.
Sections 3.1 and 3.2 demonstrate how to measure the OT
distance between datasets, and Section 3.3 discusses strate-
gies for selecting data to minimize the OT distance. An
overview of these processes is illustrated in Figure 2.
3.1. Optimal Transport Between Datasets
As discussed in (Alvarez-Melis & Fusi, 2020), estimating
OT distance between datasets begins with defining a dis-
tance metric between data pairs (x, y) and (x′, y′). In Sec-
tion 2.1, we introduced a gradient-based method for esti-
mating data influence, which embeds both input features
and labels into the model’s gradient. This gradient feature
captures the task-specific relationship between data points
and the model’s loss. By computing distances such as the
L2 distance, it provides a viable metric for the OT prob-
lem. Furthermore, it aligns with the model’s optimization
objective, ensuring that the OT distance reflects meaningful
differences between datasets in terms of their impact on
model training.
Formally, we define a dataset D as a set of feature-label
pairs (x, y) ∈X × Y, where X is the feature space and
Y is the label set. For convenience, we use the shorthand
z ≜(x, y) and Z ≜X ×Y. We consider a candidate dataset
Dc =
n
z(i)
c
oN
i=1 and a target dataset Dt =
n
z(i)
t
oM
i=1.
We embed z using the model’s parameters trained on Dc:
ϕ(z) =
T
X
i=1
∇L(z; θi),
(4)
where T is the total number of checkpoints, and ∇L(z; θi)
represents the gradient of the loss function with respect to
the model parameters at the i-th checkpoint θi.
The distance between two samples is then defined as:
dZ (z, z′) = ∥ϕ(z) −ϕ(z′)∥2.
(5)
3.2. Whitened Feature Distance
Directly computing the distance dZ (z, z′) as defined in
Equation (5) presents significant challenges due to the cor-
relation of gradient features. This correlation results in an
ill-conditioned covariance matrix, allowing certain feature
space directions to dominate distance estimation and distort
sample relationships. Additionally, varying gradient com-
ponent scales bias distance measurements, impairing the
accuracy of distance estimation.
To address these issues, we propose a novel application of
whitening to the gradient features. Whitening effectively
decorrelates the features and scales them to have unit vari-
ance, ensuring that each feature contributes equally to the
distance computation. Our method comprises three steps:
1. Random projection. We adopt the same random projec-
tion technique from (Xia et al.; Park et al., 2023) to reduce
the dimensionality of the gradients. The projected gradient
ϕ(z)proj
i
is computed as:
ϕ(z)proj
i
= PT · ϕ(z)i,
(6)
where PT is the projection matrix. We leverage the effi-
cient CUDA implementation from Park et al. (2023).
2. Whitening. Despite dimensionality reduction, projected
gradients remain correlated, creating an anisotropic feature
space. To address this, we perform Cholesky whitening to
decorrelate features. First, we center the projected gradi-
ents Φ(z)proj = [ϕ(z)proj
1 , . . . , ϕ(z)proj
N ]:
˜ϕ(z)proj
i
= ϕ(z)proj
i
−1
N
N
X
i=1
ϕ(z)proj
i
.
(7)
Next, we compute the covariance matrix Σ and apply
Cholesky decomposition, Σ = LL⊤, where L is lower
triangular. The gradients are whitened as:
ϕ(z)w = L−1 ˜ϕ(z)proj,
(8)
ensuring decorrelation.
3. Normalization. Each whitened gradient vector ϕ(z)w
i is
normalized to unit length to ensure consistent gradient
scales:
ˆϕ(z)i = ϕ(z)w
i
|ϕ(z)w
i |.
(9)
The WFD dw
Z (z, z′) is then calculated as:
dw
Z (z, z′) = ∥ˆϕ(z) −ˆϕ(z′)∥2.
(10)
This gradient-based distance also applies to data influence
estimation. Our experiments show that WFD outperforms
the state-of-the-art method (Park et al., 2023), as detailed in
Section 4.1.
Using dw
Z, we lift the metric to a dataset-level OT distance:
dOT (Dc, Dt) =
min
π∈Π(α,β)
Z
Z×Z
dw
Z (z, z′) π (z, z′) . (11)
3

<!-- PDF page 4 -->

## Página PDF 4

[Vista original de la página 4](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-04.png>)

![Página PDF 4, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-04.png>)

TAROT: Targeted Data Selection via Optimal Transport
3.3. Data Selection via OT Distance Minimization
Our objective is to select a subset Ds ⊆Dc of size S ≤N,
such that the OT distance between the selected subset Ds
and Dt is minimized.
Formally, let Ds =
n
z(i)
s
oS
i=1 be a subset of Dc. We aim to
find Ds such that:
dOT(Ds, Dt) < dOT(Dc, Dt),
(12)
where dOT is subject to the constraint that the masses for
each point are normalized.
Solving the subset selection problem to minimize the OT
distance is inherently combinatorial, as the number of possi-
ble subsets Ds ⊆Dc grows exponentially with the size of
Dc. An exhaustive search incurs prohibitive computational
costs. To address this, we propose a greedy algorithm that
efficiently approximates the solution by iteratively selecting
elements that locally minimize the OT distance.
Our method exploits the sparsity of gradient-based features
in high-dimensional space, which results in a sparse cou-
pling matrix in the OT problem. Specifically, most of the
transport mass in the OT plan is concentrated on the nearest
neighbors of target points in Dt. Leveraging this property,
the algorithm iteratively selects the nearest neighbors from
Dc for each point in Dt, providing a computationally effi-
cient solution.
Based on this, we introduce two selection schemes tailored
for different scenarios: (1) fixed-size selection for maxi-
mizing performance under a limited budget, and (2) OT
distance minimization selection to find a potentially optimal
selection ratio.
Fixed-Size Selection. This scheme selects a fixed number
of points S from Dc. For M target samples, we iteratively
add their nearest candidates from Dc to the selected set
Ds. In iteration k, the k-th nearest samples are considered.
If adding all of them keeps |Ds| ≤S, they are directly
added, and the process continues. Otherwise, we compute
the potential ϕi of the new candidates using the dual OT
problem:
min
π∈Π(Ds∪{zi},Dt)
Z
Ds∪{zi}×Dt
c(z, zt) dπ(z, zt),
(13)
where Π(Ds∪{zi}, Dt) is the set of couplings between Ds∪
{zi} and Dt. As noted in (Just et al., 2023), ϕi estimates
the benefit of adding zi for minimizing the OT distance. We
rank candidates by potential and select the top S −|Ds|
samples. The process ends once these samples are added.
OT-Distance Minimization Selection (OTM). This scheme
minimizes the OT distance between the selected data Ds
and the target distribution. To avoid overfitting to specific
points in Dt, we use a k-fold selection strategy with cross-
validation. The target dataset Dt is randomly split into k
equal subsets. In each fold, 1/k of Dt is used for selection,
while the OT distance is evaluated against the remaining
(k −1)/k data.
At each iteration, points from Dc are selected based on
their nearest-neighbor distances to 1/k of Dt, and the OT
distance is monitored. The process stops when the OT
distance increases:
dOT(Ds, Dt \ D(fold)
t
) > dOT

D(prev)
s
, Dt \ D(fold)
t

,
(14)
where D(fold)
t
is the 1/k subset used for selection.
After processing all k folds, the selected subsets are com-
bined to form the final dataset Ds. The choice of k balances
distribution alignment and generalization. In our experi-
ments, k = 10 ensures a good match with the target distri-
bution while avoiding overfitting.
3.4. Data Weighting with OT Potential
To highlight the importance of individual data points, we
assign weights based on their OT potentials from Equa-
tion (13). These potentials are scaled to positive integer
weights, determining the number of times each point is
duplicated within an epoch. The scaled weights {wi} are
normalized to satisfy PS
i=1 wi = R, where R is a customiz-
able repetition factor. For instance, R can be set to N + M
to match the same training steps as using the full dataset,
or adjusted based on specific training requirements, e.g.,
limited training budget.
4. Experiments
This section starts by evaluating the influence estimation
performance of WFD in Section 4.1. Following that, we
evaluate TAROT across diverse tasks, including semantic
segmentation (Section 4.2), motion prediction (Section 4.3),
and instruction tuning (Section 4.4).
4.1. WFD for Influence Estimation
Evaluation Metric. Following Park et al. (2023), we use
the Linear Data Modeling Score (LDS) as our evaluation
metric. LDS measures the effectiveness of an attribution or
influence estimation method in predicting changes in model
outputs when the training set is altered. Further details of
LDS are provided in the supplementary materials.
Target and Candidate Datasets. Following Park et al.
(2023), we evaluate image classification using ResNet-9
classifiers trained on the CIFAR-10 dataset. For motion
prediction, we adopt AutoBots (Girgis et al., 2021), training
on the nuScenes (Caesar et al., 2020) dataset (32k samples)
and validating on 9k target samples.
Baselines. We compare WFD against the state-of-the-art
data attribution method TRAK (Park et al., 2023) using the
same ensemble approach. Since WFD quantifies distance
(where smaller values indicate greater influence), we eval-
uate it with the LDS score by considering negative WFD
4

<!-- PDF page 5 -->

## Página PDF 5

[Vista original de la página 5](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-05.png>)

![Página PDF 5, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-05.png>)

TAROT: Targeted Data Selection via Optimal Transport
Figure 3: Illustration of target examples and their corresponding closest (most helpful) and furthest (most detracting)
candidate examples, identified by WFD. Top two rows: Visualization of motion prediction tasks using the nuScenes and
Waymo datasets. The dark-to-light blue lines indicate the past (input) and future (ground truth) trajectories for the target
vehicle, while green lines represent surrounding vehicle trajectories. Bottom two rows: Semantic segmentation tasks with
examples from the Cityscapes and GTA5 datasets. For each target example, the top image shows the RGB scene, and the
bottom image depicts the corresponding ground truth semantic segmentation mask. The WFD method selects training
examples that are semantically aligned with the target, demonstrating its effectiveness in identifying positive and negative
samples across different tasks.
1
5
10
20
30
50
Ensemble Number
0.05
0.10
0.15
0.20
0.25
 LDS 
Image Classification (CIFAR-10)
1
5
10
20
30
50
Ensemble Number
0.02
0.04
0.06
0.08
0.10
 LDS 
Motion Prediction (nuScenes)
TRAK (Park et al.) 
WFD
Figure 4: WFD outperforms baseline methods on both tasks.
The x-axis indicates the number of model checkpoints that a
given method uses to compute attribution scores. The y-axis
indicates the method’s efficacy as measured by LDS.
values. Additionally, we employ ZCA whitening instead of
Cholesky whitening to preserve data structure for improved
LDS performance. Differences between these two whiten-
ing methods are discussed in the supplementary materials.
Main Results. Figure 4 compares the performance of WFD
with TRAK on the LDS score. Key findings include:
• WFD outperforms TRAK regardless of ensemble sizes.
This indicates that WFD exhibits a higher correlation with
datamodels, which serves as an “oracle” of sorts for the
LDS objective.
• Inspecting WFD-identified examples. In Figure 3 we
display, for four randomly selected target samples from the
nuScenes (Caesar et al., 2020) and Cityscapes (Cordts et al.,
2016) dataset, the training examples from WOMD (Et-
tinger et al., 2021) and GTA5 (Richter et al., 2016) dataset
corresponding to the smallest (most positive) and largest
(most negative) whitened feature distance.
4.2. TAROT for Semantic Segmentation
Semantic segmentation involves assigning semantic labels
to every pixel in an image. Prior studies show that syn-
thetic data can significantly boost segmentation model per-
formance on real-world data (Richter et al., 2016). We
then address the following research question: Can TAROT
identify synthetic data that better align with real-world
distributions to enhance model performance?
Datasets. The GTA5 dataset (Richter et al., 2016) serves
5

<!-- PDF page 6 -->

## Página PDF 6

[Vista original de la página 6](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-06.png>)

![Página PDF 6, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-06.png>)

TAROT: Targeted Data Selection via Optimal Transport
Figure 5: Results of Targeted Selection for Semantic
Segmentation. Performance curves of DeepLabV3 trained
using different data selection methods.
Figure 6: Data selection visualization in gradient feature
space with T-SNE. We select 10% of Cityscapes’ training
set, with validation split as the target. Left: Samples se-
lected by DsDm cluster tightly around the target distribution
center. Right: Samples selected by TAROT are distributed
more broadly, capturing the target distribution’s complexity.
as the candidate dataset, while the Cityscapes (Cordts et al.,
2016) training split (2975 samples) is used as the target
dataset, with its validation split for evaluation. GTA5 con-
tains 24,966 synthetic images with pixel-level annotations of
urban scenes, whereas Cityscapes provides finely annotated
real-world urban images.
Baselines. We compare TAROT with state-of-the-art tar-
geted selection methods LESS and DsDm (Xia et al.; En-
gstrom et al., 2024), as well as random selection.
Data Selection and Model Training.
We employ
DeepLabV3 (Chen, 2017) with a ResNet50 (He et al., 2016)
backbone, using gradients from the last four checkpoints
to guide data selection. We evaluate selection ratios of 5%,
20%, 50% and OTM (Section 3.3). OTM selects approx-
imately 24% of the data. The repetition factor is set as:
R = N + M for data selected by TAROT (Section 3.4),
while other methods employ uniform repetition to match the
same size. A new DeepLabV3 model is then trained from
scratch on the selected subsets.
Evaluation Metric. Mean Intersection over Union (mIoU)
is used as the primary evaluation metric. We report the best
validation performance during training.
Figure 7: Results of Targeted Selection for Motion Predic-
tion. The figure illustrates the performance of Wayformer
under various data selection methods.
Main Results.
Figure 5 compares the performance of
TAROT and other baselines. Key findings include:
• Some synthetic data can degrade model performance.
Training model on the full synthetic GTA5 dataset low-
ers mIoU from 58.98 to 58.21, highlighting the negative
impact of misaligned synthetic data.
• Targeted data selection enhances domain-specific per-
formance. Model performance improves with increased
selection ratios but declines beyond an optimal point. No-
tably, TAROT consistently outperforms baselines, achiev-
ing the highest mIoU with about 24% of the GTA5 dataset.
This demonstrates the effectiveness of OT distance in guid-
ing optimal selection ratios.
• Additional insights from T-SNE visualizations. Fig-
ure 6 shows T-SNE visualizations of gradient features for
selected data. The visualizations reveal differing selec-
tion behaviors: DsDm tightly clusters around the target
distribution center, failing to capture its complexity. In
contrast, TAROT selects data that better aligns with the
broader target distribution, highlighting a key limitation of
averaging-based influence methods in handling complex
distributions.
4.3. TAROT for Motion Prediction
Motion prediction, the task of forecasting future trajecto-
ries from past data, is a critical component of autonomous
driving. This section addresses two key research questions:
• Is TAROT generic? Compared to traditional computer
vision tasks (e.g., image classification), motion prediction
involves more complex inputs (e.g., maps, trajectories) and
outputs (e.g., predicted trajectories and confidence scores).
Is TAROT still effective in a more challenging setting?
• Is TAROT transferable? For example, can a model
trained on data selected by a smaller model improve the
performance of a larger model?
Datasets. We use the UniTraj framework (Feng et al., 2024)
for unified training and evaluation across multiple datasets,
including Waymo Open Motion (WOMD) (Ettinger et al.,
6

<!-- PDF page 7 -->

## Página PDF 7

[Vista original de la página 7](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-07.png>)

![Página PDF 7, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-07.png>)

TAROT: Targeted Data Selection via Optimal Transport
Table 1: Performance of TAROT on instruction tuning for LLMs. ‘Transfer’ indicates that QWEN-2.5-7B is trained on data selected by
LLAMA-3.1-8B. Otherwise, the same base model is used for both selection and fine-tuning. ‘All’ denotes employing the full dataset.
5% indicates a selection ratio of 5%. The percentages within parentheses represent the selection ratios determined by OT-Minimization.
‘Subtask label’ specifies whether subtask labels are required during data selection.
LLAMA-3.1-8B
QWEN-2.5-7B
Transfer
Dataset
MMLU ↑
BBH ↑
MMLU ↑
BBH ↑
MMLU ↑
BBH ↑
Subtask label
All
63.8
63.3
74.1
63.8
74.1
63.8
-
5% Random
64.7
60.8
74.1
63.5
74.1
63.5
✗
5% LESS (Xia et al.)
65.7
62.6
74.3
66.3
74.3
65.0
✓
5% TAROT
66.0
65.0
74.1
66.9
74.2
65.3
✗
TAROT-OTM
65.7 (0.13%)
63.6 (0.21%)
74.3 (0.09%)
68.9 (0.13%)
74.3 (0.13%)
68.7 (0.21%)
✗
2021), Argoverse 2 (Wilson et al., 2021), nuScenes (Caesar
et al., 2020), and nuPlan (H. Caesar, 2021). The nuScenes
training set (32k samples) serves as the target dataset, while
the candidate pool comprises WOMD, Argoverse 2, and
nuPlan. From nuPlan, we filter trajectories with a moving
distance over 2 meters, yielding 1000k samples. We use
the official training splits of WOMD and Argoverse 2, in-
cluding 2000k samples. The evaluation is conducted on the
nuScenes validation set. This cross-dataset task involves
challenges like non-overlapping geographic regions and
varying annotation formats. We explore whether TAROT
can effectively curate multi-source data to enhance nuScenes
validation performance.
Baselines. We utilize the same baselines in Section 4.2.
Data Selection and Model Training. We employ Auto-
Bots (Girgis et al., 2021), a lightweight (1.5M parameters)
attention-based prediction model, for data selection. Auto-
bots is pretrained on candidate and target datasets for 50
epochs, and gradients from the final checkpoint guide se-
lection. We evaluate selection ratios of 5%, 20%, 50%,
and OTM. OTM selects approximately 31%, 53%, and 22%
from WOMD, Argoverse 2, and nuPlan, covering 29.8% of
the full dataset. The selected data is used to train the Way-
former (Nayakanti et al., 2023) model (15M parameters)
for 100 epochs. To highlight that TAROT can also achieve
performance gains with reduced training data and iterations,
the data weighting method (Section 3.4) is not applied.
Evaluation Metric. We use Brier Minimum Final Displace-
ment Error (Brier-minFDE) metric for evaluation, which is
used in the Argoverse 2 (Wilson et al., 2021) challenge. We
report the best validation performance for each method.
Main Results. Figure 7 compares the performance of Way-
former trained on datasets with different selection ratios.
Key findings include:
• Effectiveness of TAROT: TAROT consistently outper-
forms other baselines. Influence-estimation based heuris-
tics, such as LESS and DsDm, perform well at low selec-
tion ratios (5%) but lose effectiveness as the ratio increases,
emphasizing the benefits of the distribution-matching ap-
proach. Additionally, OTM selection outperforms training
on the entire dataset and other selection ratios, delivering
global optimal results. Moreover, TAROT archives the top
1 performance on the nuScenes leaderboard. Results are
shown in the Appendix D.
• Transferability of TAROT: Data selected by Autobots
significantly enhances the performance of Wayformer, a
model with 10× the capacity. Furthermore, despite differ-
ences in loss functions and model architectures between the
two models, the selected data still yields performance im-
provements. This highlights that although TAROT lever-
ages a pretrained model for selection, the selected dataset
retains strong model-agnostic properties.
4.4. TAROT for Instruction Tuning
Previous experiments demonstrate that TAROT is particu-
larly effective when dealing with complex target distribu-
tions. In this section, we evaluate whether TAROT can also
deliver strong performance in LLM tasks, where the target
distribution is relatively simple and existing methods have
already shown high effectiveness.
Datasets. To ensure a fair comparison and maintain consis-
tency with established benchmarks, we replicate the exper-
imental setup described by Xia et al.. We utilize the same
candidate dataset, comprising FLAN V2 (Longpre et al.,
2023), COT (Wei et al., 2022), DOLLY (Conover et al.,
2023) and OPEN ASSISTANT 1 (K¨opf et al., 2024), with
MMLU (Hendrycks et al., 2021b;a) and BBH (Suzgun et al.,
2023) serving as the target tasks for evaluation.
Data Selection and Model Training.
We conduct ex-
periments using LLAMA-3.1-8B (Dubey et al., 2024) and
QWEN-2.5-7B (Team, 2024) as the base models for both
data selection and fine-tuning. To evaluate the transferability
of our selection method, we also fine-tune a QWEN-2.5-7B
using data samples selected by LLAMA-3.1-8B. Data se-
lected by TAROT-OTM is weighted using OT potentials
(Section 3.4) with R = 0.5%N. More details are provided
in the supplementary materials.
Evaluation Metric. We employ Exact Matching (EM) for
BBH and Accuracy for MMLU as evaluation metrics.
7

<!-- PDF page 8 -->

## Página PDF 8

[Vista original de la página 8](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-08.png>)

![Página PDF 8, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-08.png>)

TAROT: Targeted Data Selection via Optimal Transport
Table 2: Ablation Study of WFD on nuScenes with ensem-
ble size ranging from 1 to 50. Evaluation metric is LDS.
Ensemble size
1
10
50
w/o whitened
0.007
0.010
0.017
w/o norm
0.024
0.060
0.097
w/o whitened+norm
0.005
0.008
0.015
WFD
0.028
0.065
0.098
Figure 8: Ablation study for the choice of k. The figure
shows the performance of Wayformer under different k.
Main Results.
Table 1 represents the performance of
TAROT compared with baselines. Among them, LESS re-
quires the subtask labels of target samples, whereas TAROT
operates without this requirement. Our key findings include:
• TAROT is effective, generalizable, and transferable.
TAROT consistently outperforms all baseline methods and
models trained on the full dataset without relying on sub-
task labels. Besides, data samples selected by LLAMA-3.1-
8B enhances performance for QWEN-2.5-7b, indicating
strong transferability across different model architectures.
• Effectiveness of OTM. Remarkably, TAROT-OTM se-
lects less than 0.5% of the data while achieving perfor-
mance that is comparable to or even surpasses that of
methods selecting 5% of the data. The results suggest that
only a small fraction of the candidate dataset is pertinent
to the target tasks, and TAROT-OTM successfully identi-
fies these critical samples, thereby significantly reducing
training costs without compromising performance.
4.5. Computational Complexity
The computational complexity of TAROT mainly arises
from two aspects: (1) gradient feature computation and (2)
data selection. The former shares the same complexity as
previous methods that use projected gradients (Park et al.,
2023; Liu et al., 2024; Engstrom et al., 2024). The latter
introduces additional computational overhead due to compu-
tation of OT distance. We compare the wall-clock runtime
of TAROT with baselines and provide a detailed asymptotic
complexity analysis in the Appendix G.
4.6. Ablation Study
Whitened Feature Distance. We conduct an ablation study
to analyze the impact of key components on WFD. The
results are presented in Table 2. Specifically, w/o whitened
indicates that we skip the whitening step and instead use the
original projected gradients to compute the distance. w/o
norm means that we compute the L2 distance of the gradi-
ent vectors without normalization. The results demonstrate
that removing these proposed components leads to a perfor-
mance drop, highlighting the effectiveness of our influence
estimation design.
K-Fold Selection in OTM. As introduced in Section 3.3,
TAROT employs k-fold cross-validation for OTM, where a
larger k results in less alignment with the target distribution.
We investigate how the choice of k affects data selection
in the motion prediction setting (Section 4.3). Specifically,
we perform experiments with OTM selection using k values
ranging from 1 to 20, evaluating the model’s performance
on both the test set and the target set. The results, shown
in Figure 8, indicate that as k increases, the model’s perfor-
mance on the test set improves, reaching its peak at k = 10.
Meanwhile, performance on the target set steadily declines,
suggesting that the selected data becomes less aligned with
the target distribution as k increases.
5. Related Work
We review the progress on data selection in this section.
More related work is deferred to App. A. Coreset selec-
tion aims to identify a dataset subset for optimal in-domain
performance (Xia et al., 2022; Mirzasoleiman et al., 2020;
Borsos et al., 2020; Killamsetty et al., 2021; Guo et al., 2022;
Xiao et al., 2024), assuming validation and candidate data
share the same distribution. Our work shifts focus to tar-
geted selection, optimizing performance on a distinct target
domain. Prior methods often rely on influence-estimation
heuristics: Engstrom et al. (2024) leveraged linear data-
model scores (Park et al., 2023) to select data for LLMs
pretraining; Xia et al. leveraged influence estimation to se-
lect data for LLMs fine tuning. Hu et al. (2024) highlighted
these methods’ limitations and proposed iterative heuristics.
A concurrent work (Liu et al.) also frames data selection as
an optimal transport problem. However it still follows the
same gradient distance estimation in (Xia et al.) and uses a
continuous OT-based formulation, making it less efficient
and effective. Our approach introduces a novel distance
estimation method and a greedy subset selection pipeline to
address these challenges.
6. Conclusion
This paper presents TAROT, a general targeted data se-
lection framework leveraging OT theory. By introducing
WFD, TAROT mitigates biases from dominant features and
enhances influence estimation. Through OT-based selection,
it aligns subsets closely with target distributions, consis-
tently outperforming traditional methods in tasks such as
semantic segmentation, motion prediction, and instruction
tuning. These results demonstrate TAROT’s effectiveness
8

<!-- PDF page 9 -->

## Página PDF 9

[Vista original de la página 9](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-09.png>)

![Página PDF 9, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-09.png>)

TAROT: Targeted Data Selection via Optimal Transport
in improving domain-specific performance with smaller,
more relevant datasets. Limitations: In cases with small
or highly specific target datasets, TAROT may overfit by
overly tailoring the selected data, potentially compromising
generalization. A promising future direction is incorporat-
ing distribution diversification into the selection objective.
Acknowledgments
The project was partially funded by Honda R&D Co., Ltd,
Valeo Paris, and the Swiss National Science Foundation
under the Grant P500PT 222293.
Impact Statement
This paper presents TAROT, a targeted data selection frame-
work using Optimal Transport to improve model efficiency
and performance across diverse tasks. By addressing biases
in influence-based heuristics, TAROT enables better dataset
alignment with target distributions, reducing computational
costs and potential environmental impact. This approach
can enhance data efficiency, benefiting scenarios where data
privacy or accessibility is a concern. However, like any
selection strategy, it may introduce biases if not carefully
managed. Future research should explore its implications on
fairness and generalization, but overall, TAROT represents
a step toward more efficient and responsible data selection
in machine learning.
References
Achiam, J., Adler, S., Agarwal, S., Ahmad, L., Akkaya, I.,
Aleman, F. L., Almeida, D., Altenschmidt, J., Altman, S.,
Anadkat, S., et al. Gpt-4 technical report. arXiv preprint
arXiv:2303.08774, 2023.
Albalak, A., Elazar, Y., Xie, S. M., Longpre, S., Lambert,
N., Wang, X., Muennighoff, N., Hou, B., Pan, L., Jeong,
H., et al. A survey on data selection for language models.
arXiv preprint arXiv:2402.16827, 2024.
Alvarez-Melis, D. and Fusi, N. Geometric dataset distances
via optimal transport. Advances in Neural Information
Processing Systems, 33:21428–21439, 2020.
Borsos, Z., Mutny, M., and Krause, A. Coresets via bilevel
optimization for continual learning and streaming. Ad-
vances in neural information processing systems, 33:
14879–14890, 2020.
Caesar, H., Bankiti, V., Lang, A. H., Vora, S., Liong, V. E.,
Xu, Q., Krishnan, A., Pan, Y., Baldan, G., and Beijbom, O.
nuscenes: A multimodal dataset for autonomous driving.
In Proceedings of the IEEE/CVF conference on computer
vision and pattern recognition, pp. 11621–11631, 2020.
Chen, L.-C. Rethinking atrous convolution for semantic
image segmentation. arXiv preprint arXiv:1706.05587,
2017.
Choe, S. K., Ahn, H., Bae, J., Zhao, K., Kang, M., Chung,
Y., Pratapa, A., Neiswanger, W., Strubell, E., Mitamura,
T., et al. What is your data worth to gpt? llm-scale
data valuation with influence functions. arXiv preprint
arXiv:2405.13954, 2024.
Conover, M., Hayes, M., Mathur, A., Xie, J., Wan, J., Shah,
S., Ghodsi, A., Wendell, P., Zaharia, M., and Xin, R. Free
dolly: Introducing the world’s first truly open instruction-
tuned llm. Company Blog of Databricks, 2023.
Cordts, M., Omran, M., Ramos, S., Rehfeld, T., Enzweiler,
M., Benenson, R., Franke, U., Roth, S., and Schiele,
B. The cityscapes dataset for semantic urban scene un-
derstanding. In Proceedings of the IEEE conference on
computer vision and pattern recognition, pp. 3213–3223,
2016.
Cuturi, M. Sinkhorn distances: Lightspeed computation
of optimal transport. Advances in neural information
processing systems, 26, 2013.
Deng, J., Li, T.-W., Zhang, S., and Ma, J. Efficient en-
sembles improve training data attribution. arXiv preprint
arXiv:2405.17293, 2024.
Dubey, A., Jauhri, A., Pandey, A., Kadian, A., Al-Dahle,
A., Letman, A., Mathur, A., Schelten, A., Yang, A., Fan,
A., et al. The llama 3 herd of models. arXiv preprint
arXiv:2407.21783, 2024.
Engstrom, L., Feldmann, A., and Madry, A. Dsdm: Model-
aware dataset selection with datamodels. arXiv preprint
arXiv:2401.12926, 2024.
Ermolov, A., Siarohin, A., Sangineto, E., and Sebe, N.
Whitening for self-supervised representation learning. In
International conference on machine learning, pp. 3015–
3024. PMLR, 2021.
Ettinger, S., Cheng, S., Caine, B., Liu, C., Zhao, H., Prad-
han, S., Chai, Y., Sapp, B., Qi, C. R., Zhou, Y., Yang,
Z., Chouard, A., Sun, P., Ngiam, J., Vasudevan, V., Mc-
Cauley, A., Shlens, J., and Anguelov, D. Large scale
interactive motion forecasting for autonomous driving:
The waymo open motion dataset. In Proceedings of the
IEEE/CVF International Conference on Computer Vision
(ICCV), pp. 9710–9719, October 2021.
Feng, L., Bahari, M., Amor, K. M. B., Zablocki, ´E., Cord,
M., and Alahi, A. Unitraj: A unified framework for
scalable vehicle trajectory prediction.
arXiv preprint
arXiv:2403.15098, 2024.
9

<!-- PDF page 10 -->

## Página PDF 10

[Vista original de la página 10](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-10.png>)

![Página PDF 10, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-10.png>)

TAROT: Targeted Data Selection via Optimal Transport
Girgis, R., Golemo, F., Codevilla, F., Weiss, M., D’Souza,
J. A., Kahou, S. E., Heide, F., and Pal, C. Latent variable
sequential set transformers for joint multi-agent motion
prediction. arXiv preprint arXiv:2104.00563, 2021.
Guo, C., Zhao, B., and Bai, Y. Deepcore: A comprehensive
library for coreset selection in deep learning. In Inter-
national Conference on Database and Expert Systems
Applications, pp. 181–195. Springer, 2022.
H. Caesar, J. Kabzan, K. T. e. a. Nuplan: A closed-loop
ml-based planning benchmark for autonomous vehicles.
In CVPR ADP3 workshop, 2021.
He, K., Zhang, X., Ren, S., and Sun, J. Deep residual learn-
ing for image recognition. In Proceedings of the IEEE
conference on computer vision and pattern recognition,
pp. 770–778, 2016.
Hendrycks, D., Burns, C., Basart, S., Critch, A., Li, J., Song,
D., and Steinhardt, J. Aligning ai with shared human
values. Proceedings of the International Conference on
Learning Representations (ICLR), 2021a.
Hendrycks, D., Burns, C., Basart, S., Zou, A., Mazeika, M.,
Song, D., and Steinhardt, J. Measuring massive multitask
language understanding. Proceedings of the International
Conference on Learning Representations (ICLR), 2021b.
Hu, Y., Hu, P., Zhao, H., and Ma, J. W. Most influential sub-
set selection: Challenges, promises, and beyond. arXiv
preprint arXiv:2409.18153, 2024.
Ilyas, A., Park, S. M., Engstrom, L., Leclerc, G., and Madry,
A. Datamodels: Predicting predictions from training data.
In Proceedings of the 39th International Conference on
Machine Learning, 2022.
Just, H. A., Kang, F., Wang, T., Zeng, Y., Ko, M., Jin, M.,
and Jia, R. Lava: Data valuation without pre-specified
learning algorithms. In The Eleventh International Con-
ference on Learning Representations. OpenReview, 2023.
Kang, F., Just, H. A., Sahu, A. K., and Jia, R. Performance
scaling via optimal transport: Enabling data selection
from partially revealed sources. Advances in Neural In-
formation Processing Systems, 36, 2024.
Kantorovitch, L. On the translocation of masses. Manage-
ment science, 5(1):1–4, 1958.
Killamsetty, K., Sivasubramanian, D., Ramakrishnan, G.,
and Iyer, R. Glister: Generalization based data subset
selection for efficient and robust learning. In Proceed-
ings of the AAAI Conference on Artificial Intelligence,
volume 35, pp. 8110–8118, 2021.
K¨opf, A., Kilcher, Y., von R¨utte, D., Anagnostidis, S.,
Tam, Z. R., Stevens, K., Barhoum, A., Nguyen, D., Stan-
ley, O., Nagyfi, R., et al. Openassistant conversations-
democratizing large language model alignment. Advances
in Neural Information Processing Systems, 36, 2024.
Liu, Z., Karbasi, A., and Rekatsinas, T. Tsds: Data selection
for task-specific model finetuning. In The Thirty-eighth
Annual Conference on Neural Information Processing
Systems.
Liu, Z., Zhou, K., Zhao, W. X., Gao, D., Li, Y., and Wen,
J.-R. Less is more: Data value estimation for visual in-
struction tuning. arXiv preprint arXiv:2403.09559, 2024.
Longpre, S., Hou, L., Vu, T., Webson, A., Chung, H. W.,
Tay, Y., Zhou, D., Le, Q. V., Zoph, B., Wei, J., et al. The
flan collection: Designing data and methods for effec-
tive instruction tuning. In International Conference on
Machine Learning, pp. 22631–22648. PMLR, 2023.
Mirzasoleiman, B., Bilmes, J., and Leskovec, J. Coresets
for data-efficient training of machine learning models.
In International Conference on Machine Learning, pp.
6950–6960. PMLR, 2020.
Nayakanti, N., Al-Rfou, R., Zhou, A., Goel, K., Refaat,
K. S., and Sapp, B. Wayformer: Motion forecasting via
simple & efficient attention networks. In 2023 IEEE
International Conference on Robotics and Automation
(ICRA), pp. 2980–2987. IEEE, 2023.
Oquab, M., Darcet, T., Moutakanni, T., Vo, H., Szafraniec,
M., Khalidov, V., Fernandez, P., Haziza, D., Massa, F., El-
Nouby, A., et al. Dinov2: Learning robust visual features
without supervision. arXiv preprint arXiv:2304.07193,
2023.
Park, S. M., Georgiev, K., Ilyas, A., Leclerc, G., and Madry,
A. Trak: Attributing model behavior at scale. In Inter-
national Conference on Machine Learning, pp. 27074–
27113. PMLR, 2023.
Pruthi, G., Liu, F., Kale, S., and Sundararajan, M. Estimat-
ing training data influence by tracing gradient descent.
Advances in Neural Information Processing Systems, 33:
19920–19930, 2020.
Richter, S. R., Vineet, V., Roth, S., and Koltun, V. Play-
ing for data: Ground truth from computer games. In
Computer Vision–ECCV 2016: 14th European Confer-
ence, Amsterdam, The Netherlands, October 11-14, 2016,
Proceedings, Part II 14, pp. 102–118. Springer, 2016.
Sun, Z., Wang, Z., Halilaj, L., and Luettin, J. Semantic-
former: Holistic and semantic traffic scene representation
for trajectory prediction using knowledge graphs. arXiv
preprint arXiv:2404.19379, 2024.
10

<!-- PDF page 11 -->

## Página PDF 11

[Vista original de la página 11](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-11.png>)

![Página PDF 11, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-11.png>)

TAROT: Targeted Data Selection via Optimal Transport
Suzgun, M., Scales, N., Sch¨arli, N., Gehrmann, S., Tay, Y.,
Chung, H. W., Chowdhery, A., Le, Q., Chi, E., Zhou, D.,
et al. Challenging big-bench tasks and whether chain-of-
thought can solve them. In Findings of the Association for
Computational Linguistics: ACL 2023, pp. 13003–13051,
2023.
Team, Q. Qwen2.5: A party of foundation models, Septem-
ber 2024.
URL https://qwenlm.github.io/
blog/qwen2.5/.
Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi,
E., Le, Q. V., Zhou, D., et al. Chain-of-thought prompting
elicits reasoning in large language models. Advances in
neural information processing systems, 35:24824–24837,
2022.
Wilson, B., Qi, W., Agarwal, T., Lambert, J., Singh, J.,
Khandelwal, S., Pan, B., Kumar, R., Hartnett, A., Pontes,
J. K., Ramanan, D., Carr, P., and Hays, J. Argoverse
2: Next generation datasets for self-driving perception
and forecasting. In Thirty-fifth Conference on Neural In-
formation Processing Systems Datasets and Benchmarks
Track (Round 2), 2021. URL https://openreview.
net/forum?id=vKQGe36av4k.
Xia, M., Malladi, S., Gururangan, S., Arora, S., and Chen,
D. Less: Selecting influential data for targeted instruc-
tion tuning. In Forty-first International Conference on
Machine Learning.
Xia, X., Liu, J., Yu, J., Shen, X., Han, B., and Liu, T. Mod-
erate coreset: A universal method of data selection for
real-world data-efficient deep learning. In The Eleventh
International Conference on Learning Representations,
2022.
Xiao, W., Chen, Y., Shan, Q., Wang, Y., and Su, J.
Feature distribution matching by optimal transport for
effective and robust coreset selection.
Proceedings
of the AAAI Conference on Artificial Intelligence, 38
(8):9196–9204, Mar. 2024.
doi: 10.1609/aaai.v38i8.
28771.
URL https://ojs.aaai.org/index.
php/AAAI/article/view/28771.
Yao, Z., Li, X., Lang, B., and Chuah, M. C. Goal-lbp:
Goal-based local behavior guided trajectory prediction
for autonomous driving. IEEE Transactions on Intelligent
Transportation Systems, 2023.
Zhang, H., Yan, B., Cao, L., Madden, S., and Rundensteiner,
E. Metastore: Analyzing deep learning meta-data at scale.
Proceedings of the VLDB Endowment, 17(6):1446–1459,
2024.
Zou, X., Yang, J., Zhang, H., Li, F., Li, L., Wang, J., Wang,
L., Gao, J., and Lee, Y. J. Segment everything everywhere
all at once. Advances in Neural Information Processing
Systems, 36, 2024.
11

<!-- PDF page 12 -->

## Página PDF 12

[Vista original de la página 12](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-12.png>)

![Página PDF 12, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-12.png>)

TAROT: Targeted Data Selection via Optimal Transport
A. More Related Work
Data Influence Estimation. Pruthi et al. (2020) proposed
a method to estimate data influence by tracing the gradi-
ent descent process. Another approach utilizes datamodels:
Ilyas et al. (2022) showed that simple linear datamodels can
predict model outputs effectively. Building on this, Park
et al. (2023) introduced a scalable technique for estimat-
ing datamodel scores. Subsequent works have optimized
these methods, focusing on checkpoint ensembles (Deng
et al., 2024), efficient gradient storage (Zhang et al., 2024),
and scalable gradient projection (Choe et al., 2024). Our
method extends Pruthi et al. (2020) by enhancing estimation
robustness through feature covariance whitening.
Optimal Transport for Data Selection. Optimal transport
has been used for dataset similarity estimation (Alvarez-
Melis & Fusi, 2020) and sensitivity analysis in data val-
uation (Just et al., 2023). Kang et al. (2024) applied it
to optimize data selection ratios across multiple sources.
We integrate influence estimation with optimal transport,
enabling effective subset selection to boost target domain
performance.
B. More Implementation Details
B.1. Influence Estimation
ZCA Whitening. As discussed in Section 4.1, we use ZCA
whitening to achieve higher LDS scores due to its ability to
preserve the data structure. However, our empirical analysis
revealed that ZCA whitening has minimal impact on data
selection performance. Therefore, for the data selection ex-
periments, we opted for the more computationally efficient
Cholesky whitening.
To apply ZCA whitening, we first compute the covariance
matrix:
Σ = 1
N
N
X
i=1
˜ϕ(z)i(˜ϕ(z)i)⊤,
(15)
where ˜ϕ(z)i represents the centered input features. Next,
we perform eigenvalue decomposition:
Σ = UΛU ⊤,
(16)
where U is the matrix of eigenvectors, and Λ is the diagonal
matrix of eigenvalues. The ZCA whitening transformation
is then defined as:
ϕ(z)ZCA = UΛ−1
2 U ⊤˜ϕ(z),
(17)
which ensures that the transformed features are uncorrelated
and have unit variance.
The key difference between ZCA whitening and Cholesky-
based whitening lies in the structure of the transformation
matrix. In Cholesky whitening, the lower triangular matrix
L introduces decorrelation sequentially, while ZCA whiten-
ing uses a symmetric transformation to minimize distortion
Table 3: Training Hyperparameters for Semantic Segmenta-
tion
Hyperparameter
Value
Batch Size
16
Learning Rate
1 × 10−4
Optimizer
SGD
Momentum
0.9
Weight Decay
1 × 10−4
Learning Rate Scheduler
WarmupPolyLR
Warmup Factor
1/3
Warmup Method
Linear
Table 4: Experiment Settings for Motion Prediction
Data Configurations
History Trajectory Time Length
2.1 seconds
Future Trajectory Time Length
6 seconds
Object Type
Vehicle
Line Type
Center Lane
Model Configurations
Autobots
Batch Size
256
Learning Rate
0.00075
Optimizer
Adam
Gradient Clipping
5
Wayformer
Batch Size
128
Learning Rate
1 × 10−4
Optimizer
AdamW
Gradient Clipping
5
Learning Rate Schedule
[10, 20, 30, 40, 50]
of the original data structure. This preservation of the data’s
original geometric structure may result in a better LDS score.
However, this structural similarity has a limited impact on
data selection tasks, where the primary goal is to identify
representative or diverse samples. Since both whitening
methods achieve decorrelation and normalization, the rel-
ative distances and informativeness of the samples, which
are key factors in data selection, remain largely unaffected
by the choice of whitening method.
Linear Data Modeling Score (LDS). As mentioned in
Sec. 4.1, we employ LDS as evaluation metric for influence
estimation. LDS is computed by the Spearman rank cor-
relation between the model outputs of models trained on
randomly selected subsets and the average of attribution
scores as predictions of those model outputs. For Cifar-10,
we directly reuse the provided outputs of models trained on
different subsets in the Github repository of TRAK (Park
et al., 2023), and utilize these outputs to calculate LDS. For
12

<!-- PDF page 13 -->

## Página PDF 13

[Vista original de la página 13](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-13.png>)

![Página PDF 13, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-13.png>)

TAROT: Targeted Data Selection via Optimal Transport
Table 5: Training Hyperparameters for Instruction Tuning
Hyperparameter
Value
Batch Size
128
Learning Rate
2 × 10−5
Optimizer
Adam
LoRA rank
128
LoRA α
512
dropout
0.1
Warmup Epoch
4
nuScences, we randomly select 100 subsets of the candidate
datasets. Each subset is sampled to be 50% of the size of the
candidate dataset. Then we independently train 100 models
on these subsets and utilize their model outputs to calculate
LDS.
Algorithm 1 Fixed-Size Selection
Require: • Candidate dataset Dc = {z(i)
c }N
i=1
• Target dataset Dt = {z(i)
t }M
i=1
• Desired subset size S = N
• Distance metric dZ
Ensure: Selected subset Ds ⊆Dc of size S
1: Initialize Ds ←∅
2: Initialize iteration counter k ←1
3: while |Ds| < S do
4:
Identify the k-th nearest candidates for each zt ∈Dt
based on dZ
5:
Let Dk be the set of these candidates
6:
if |Ds| + |Dk| ≤S then
7:
Ds ←Ds ∪Dk
8:
else
9:
Compute potential ϕi for each zi ∈Dk using:
ϕi = minπ∈Π(Ds∪{zi},Dt)
R
Ds∪{zi}×Dt dZ(z, zt) dπ(z, zt)
10:
Rank candidates in Dk by ϕi in ascending order
11:
Add zi ∈Dk to Ds if it is among the top S −|Ds|
candidates in Dk
12:
Break the loop
13:
end if
14:
k ←k + 1
15: end while
16: Compute potential ϕi for each zi ∈Ds to serve as
weight wi and scale to integers.
17: return Ds, {wi}
B.2. Semantic Segmentation
Table 3 shows detailed hyperparameters for the semantic
segmentation experiments.
Algorithm 2 OT-Distance Minimization Selection (OTM)
Require: • Candidate dataset Dc = {z(i)
c }N
i=1
• Target dataset Dt = {z(i)
t }M
i=1
• Number of folds K
• Distance metric dOT
Ensure: Selected subset Ds ⊆Dc
1: Initialize Ds ←∅
2: Split Dt into K equal subsets: D(1)
t , D(2)
t , . . . , D(K)
t
3: for fold = 1 to K do
4:
Let D(fold)
t
be the current fold
5:
Let D(tar)
t
←Dt \ D(fold)
t
6:
Initialize temporary subset D(fold)
s
←∅
7:
Initialize iteration counter k ←1
8:
Initialize Distance dpre ←‘inf’
9:
while True do
10:
Let Dk be the set of k-th nearest candidates for
each zt ∈D(tar)
t
based on dZ
11:
if dOT(D(fold)
s
∪Dk, D(fold)
t
) > dpre then
12:
Break the loop
13:
end if
14:
D(fold)
s
←D(fold)
s
∪Dk
15:
dpre ←dOT(D(fold)
s
, D(fold)
t
)
16:
k ←k + 1
17:
end while
18:
Ds ←Ds ∪D(fold)
s
19: end for
20: Compute potential ϕi for each zi ∈Ds to serve as
weight wi and scale to integers.
21: return Ds, {wi}
B.3. Motion Prediction
We use the UniTraj (Feng et al., 2024) framework for motion
prediction experiments. Detailed experiment settings are
provided in Table 4.
B.4. Instruction Tuning
We follow the settings and hyperparameters in LESS (Xia
et al.). Details are provided in Table 5.
C. Details for Algorithms
We present the detailed data selection algorithm described
in Section 3.3 in Algorithms 1 and 2
D. NuScenes Leaderboard Performance
In the motion prediction task, TAROT helps Wayformer
achieve the first place on the nuScenes leaderboard (Ta-
ble 7). surpassing MTR-UniTraj (Feng et al., 2024), which
relies on large-scale datasets (2000k samples). These results
13

<!-- PDF page 14 -->

## Página PDF 14

[Vista original de la página 14](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-14.png>)

![Página PDF 14, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-14.png>)

TAROT: Targeted Data Selection via Optimal Transport
Figure 9: More Qualitative Results of WFD in Motion Prediction. Visualization of motion prediction tasks using the
nuScenes and Waymo datasets. The dark-to-light blue lines indicate the past (input) and future (ground truth) trajectories for
the target vehicle, while green lines represent surrounding vehicle trajectories.
Figure 10: More Qualitative Results of WFD in Semantic Segmentation. Semantic segmentation tasks with examples
from the Cityscapes and GTA5 datasets. For each target example, the top image shows the RGB scene, and the bottom
image depicts the corresponding ground truth semantic segmentation mask.
14

<!-- PDF page 15 -->

## Página PDF 15

[Vista original de la página 15](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-15.png>)

![Página PDF 15, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-15.png>)

TAROT: Targeted Data Selection via Optimal Transport
Table 6: Performance comparison (↑means higher is better). All methods use 5% of the full training data. TAROT-OTM
shows relative improvement over TAROT-Fixed in parentheses.
Dataset
LLaMA-3.1-8B MMLU ↑
LLaMA-3.1-8B BBH ↑
Qwen-2.5-7B MMLU ↑
Qwen-2.5-7B BBH ↑
5% LESS
65.7
62.6
74.3
66.3
5% TSDS
65.2
63.1
73.9
66.2
5% TAROT
66.0
65.0
74.1
66.9
TAROT-OTM
65.7 (0.13%)
63.6 (0.21%)
74.3 (0.09%)
68.9 (0.13%)
demonstrate that targeted data selection offers a promising
alternative to data scaling for breaking performance bound-
aries.
E. Discussion and Comparison with TSDS
TSDS frames data selection as an optimal transport (OT)
problem, incorporating a diversity regularizer via kernel
density estimation. It selects samples based on distances in
gradient embedding space.
In contrast, TAROT uses Whitened Feature Distance
(WFD), which removes the confounding effects of gradi-
ent covariance and scale. This provides more robust and
accurate feature distance estimates, leading to better in-
fluence estimation—surpassing the state-of-the-art TRAK
Table 7: nuScenes Leaderboard.
Evaluated with mi-
nADE5 metric: the average of L2 distances between the
predicted trajectory and ground truth over the 5 most likely
predictions. Wayformer-All denotes Wayformer trained with
the full candidate dataset (WOMD, Argoverse 2 and nu-
Plan).
Method
Ranking (↓)minADE5 (↓)
Wayformer-TAROT
1
0.92
Wayformer-All (Nayakanti et al., 2023)
2
0.94
MTR-UniTraj (Feng et al., 2024)
3
0.96
Goal-LBP (Yao et al., 2023)
4
1.02
SemanticFormer (Sun et al., 2024)
5
1.14
Table 8: The wall clock runtime (measured as single H100
GPU hours) of TAROT compared with LESS and TSDS on
instruction tuning task. The gradient feature computation
stage is the same for all the methods.
Gradient Features Computation
Data Selection
LESS
32 Hours
46 Seconds
TAROT-Fixed
59 Seconds
TAROT-OTM
118 Seconds
TSDS
10 Hours
Table 9: Asymptotic complexity analysis.
Gradient Features Computation
Fixed-Size/OTM Selection
Complexity
O(|D| · N)
O (|D| · |Dtar | · d)
method. Besides, while TSDS uses a continuous OT-based
formulation and supports subset size control via sampling,
TAROT differs in its greedy, deterministic subset selection
that explicitly minimizes the empirical OT distance at each
iteration. This enables stronger control over the selected
subset and much faster speed for data selection. Indeed,
we empirically found that TSDS costs significantly more
time than TAROT. The wall-clock time analysis is shown
in Table 8. Finally, TAROT introduces an early stopping
criterion for OT-based selection via tracking OT distance
increase, allowing estimation of optimal selection ratios,
which TSDS does not address.
We also include experimental comparisons with TSDS, fol-
lowing the same evaluation settings as described in Sec-
tion 4.4. The results are shown in Table 6.
F. More Qualitative Results of WFD
We provide additional qualitative results of WFD in Fig-
ures 9 and 10. One clear observation is that the most sup-
portive samples tend to closely resemble the target sample
in both the input and output spaces. In motion prediction,
the most negative samples also share similarities with the
target sample in the input space (e.g., map and history trajec-
tories); however, their ground truth trajectories often exhibit
minor differences. For instance, in the first row of samples,
the most negative examples demonstrate behaviors such as
turning left or driving in the right-most lanes, whereas the
target sample follows a trajectory in the lane adjacent to the
right-most lane. These qualitative findings align with the
definition of influence estimation: the most positive samples
guide the model to make predictions similar to the target
sample, while the negative samples encourage divergent
predictions.
G. Computational Complexity Analysis
Table 9 presents the asymptotic complexity of TAROT. The
most computationally expensive step is the computation
of gradient features, with its cost scaling linearly with the
candidate dataset size |D|, the number of checkpoints N,
and the gradient dimension d. However, the computational
costs incurred during these two stages are one-time expenses
that can be amortized across multiple target tasks. The data
15

<!-- PDF page 16 -->

## Página PDF 16

[Vista original de la página 16](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-16.png>)

![Página PDF 16, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT/page-16.png>)

TAROT: Targeted Data Selection via Optimal Transport
selection process requires minimal computation.
Table 8 demonstrates the wall-clock runtime (in single H100
GPU hours) of TAROT compared to LESS and TSDS for
the instruction tuning task. The gradient feature compu-
tation time is identical for both methods. For data selec-
tion, both TAROT-Fixed and LESS complete in under one
minute, while TAROT-OTM incurs an additional runtime
of approximately one minute.
16
