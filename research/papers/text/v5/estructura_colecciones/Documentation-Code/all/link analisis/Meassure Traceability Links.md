# Towards Leveraging Fine-Grained Dependencies to Check Requirements Traceability Correctness

- source_pdf: ../../../../../../pdf/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links.pdf
- extraction_tool: PyMuPDF
- extraction_date: 2026-11-29
- status: automatic-text-extraction; not manually verified
- pagination: physical PDF pages, starting at 1

> Copia de trabajo para búsqueda y citas. Verifica tablas, fórmulas, figuras y orden visual en el PDF original o en el PNG de la página.

<!-- PDF page 1 -->

## Página PDF 1

[Vista original de la página 1](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links/page-01.png>)

![Página PDF 1, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links/page-01.png>)

Towards Leveraging Fine-Grained Dependencies to Check
Requirements Traceability Correctness
Anamaria-Roberta Preda
Christoph Mayr-Dorn
Atif Mashkoor
ISSE, Johannes Kepler University
Linz, Austria
firstname.lastname@jku.at
Wesley K. G. Assunção
Department of Computer Science,
North Carolina State University
Raleigh, USA
wguezas@ncsu.edu
Alexander Egyed
ISSE, Johannes Kepler University
Linz, Austria
firstname.lastname@jku.at
ABSTRACT
Efficient software maintenance and evolution rely heavily on ef-
fective software traceability, which is crucial for understanding
the relationships between code elements and their correspond-
ing requirements. However, ensuring the accuracy of trace links,
whether manually or automatically, is a significant challenge due
to the labor-intensive and error-prone nature of traceability tasks.
The granularity issue in traceability compounds this challenge, as
most existing research focuses on class-level traceability, while fine-
grained dependencies (e.g., method-level traces) are more pertinent
in daily development practices.
Our primary aim is to facilitate the checking of requirement-
to-method traces. To this end, we investigate an approach that
utilizes the method’s calling information and textual embeddings
of requirement-to-method traces to identify inaccuracies in trace
links. Our preliminary results are promising. By leveraging a Ran-
dom Forest (RF) classifier, we have achieved notable improvements
in both precision (≈10%) and recall (≈30%) compared to existing
methods. This advancement highlights the potential of our method
in enhancing the accuracy and efficiency of traceability processes
in software development.
ACM Reference Format:
Anamaria-Roberta Preda, Christoph Mayr-Dorn, Atif Mashkoor, Wesley K.
G. Assunção, and Alexander Egyed. 2024. Towards Leveraging Fine-Grained
Dependencies to Check Requirements Traceability Correctness. In 2024
IEEE/ACM 46th International Conference on Software Engineering: Companion
Proceedings (ICSE-Companion ’24), April 14–20, 2024, Lisbon, Portugal. ACM,
New York, NY, USA, 2 pages. https://doi.org/10.1145/3639478.3643091
1
INTRODUCTION
Traceability in software development identifies relationships be-
tween various software artifacts, essential for tasks like change
impact analysis and bug localization [2]. Trace links help locate
code implementations of specific requirements and track a require-
ment’s lifecycle from implementation to retirement [4]. However,
achieving effective traceability is challenging. Automated trace
Permission to make digital or hard copies of all or part of this work for personal or
classroom use is granted without fee provided that copies are not made or distributed
for profit or commercial advantage and that copies bear this notice and the full citation
on the first page. Copyrights for components of this work owned by others than the
author(s) must be honored. Abstracting with credit is permitted. To copy otherwise, or
republish, to post on servers or to redistribute to lists, requires prior specific permission
and/or a fee. Request permissions from permissions@acm.org.
ICSE-Companion ’24, April 14–20, 2024, Lisbon, Portugal
© 2024 Copyright held by the owner/author(s). Publication rights licensed to ACM.
ACM ISBN 979-8-4007-0502-1/24/04...$15.00
https://doi.org/10.1145/3639478.3643091
link identification often results in poor performance, impacting the
traceability process negatively [9]. Manual link creation is laborious
and error-prone, complicated by the differences between natural
language requirements and programming code [2]. This complexity
increases at the method level due to the many methods involved.
Thus, the accuracy and granularity of trace links are critical. In-
correct traces can lead to ineffective code changes and software
decay [5].
Existing literature highlights the benefits of fine-grained trac-
ing to software development. Requirement-to-method links help
developers in maintenance tasks and overall software development
cycle [6]. Requirement-to-method traceability is essential to iden-
tify requirement implementation, supporting testing, change man-
agement, and quality improvement. For instance, Rahimi et al. [7]
introduced TLE, focusing on the dynamic evolution of trace links
between requirements and source code, managing changes across
software versions with heuristics and algorithms. While TLE auto-
mates trace link evolution, our approach aims to check the accuracy
of these links, especially at the method level.
2
APPROACH, EVALUATION, AND RESULTS
Our approach focuses on checking the correctness of requirements-
to-method traces, considering trace links already exist. One input
for the approach is the source code of the system with the trace
links to be checked. We extract the method dependencies from the
source code. For method dependencies, our approach relies on calling
information, specifically extracting all the callers and callees of a
given method. Additionally, we collect the classes to which each
method belongs since methods in the same class have the structural
relationship of containment. The method, its callers and callees,
and its class are used as features to create instances for the training
Random Forest (RF) classifiers.
We extract the method signature as a crucial part of the method’s
textual information, utilizing it for encoding. The classifier in-
tegrates key features such as the cosine similarity derived from
BERT [1] and Tf-Idf [8] encodings of the method signature. Using
cosine similarity is especially important, as it assesses the semantic
similarity between a method and its associated callers and callees,
providing a nuanced understanding of their relationships. This fea-
ture captures essential semantic information about the methods,
which is crucial in determining the correctness of a trace. The clas-
sifier outputs ‘T’ if there is indeed a trace or ‘N’ if there should
be no trace. In our approach, the RF is trained and validated using
10-fold cross-validation on four open-source projects, as explained
292
2024 IEEE/ACM 46th International Conference on Software Engineering: Companion Proceedings (ICSE-Companion)

<!-- PDF page 2 -->

## Página PDF 2

[Vista original de la página 2](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links/page-02.png>)

![Página PDF 2, representación visual original](<../../../../../../images/v5/estructura_colecciones/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links/page-02.png>)

ICSE-Companion ’24, April 14–20, 2024, Lisbon, Portugal
Preda, et al.
Table 1: Results of the different settings of the models
Model
F1
Precision
Recall
T
N
T
N
T
N
baseline [3]
0.49
0.41
0.72
0.99
0.37
0.26
RF
0.67
0.99
0.76
0.99
0.59
0.99
Tf-idf+RF
0.78
0.99
0.82
0.99
0.75
1.00
BERT+RF
0.69
0.99
0.83
0.99
0.59
1.00
below. Specifically, 70% of the data from each project is used for
training the classifier, and the remaining 30% is utilized for testing.
For the evaluation of our approach, we employ a dataset with
2925 requirement-to-method pairs for the chess system, 23509 pairs
for the Gantt system, 7480 pairs for iTrust, and 12658 pairs for
JHotDraw. These pairs serve as the basis for the training and testing
of RF in checking existing trace links. We chose these systems due
to their complexity (at least 7 KLOC) and relevance to our research
objectives. We explore two research questions in our study:
RQ1. To what extent can the traceability link checking be
automated using RF? This preliminary study evaluates an RF
algorithm’s ability to verify traceability links between methods
and requirements, using Precision, Recall, and F1-score for assess-
ment (see Table 1). We compare the algorithm’s effectiveness in
classifying existing links as true ‘T’ or false ‘N’ against an existing
heuristic [3], developed by experts analyzing method call sequences
and execution stacks. This approach provides a robust baseline for
our comparison, enhancing the reliability of our preliminary study.
RQ1 Findings: The results indicate that by employing RF, trace-
ability checking can be automated. We explored three distinct
configurations: RF, Tf-Idf combined with RF (Tf-Idf+RF), and
BERT combined with RF (BERT+RF), as shown in Table 1. Each
configuration outperformed the baseline in terms of F1-Score, av-
eraging a 40% improvement. This result suggests a more optimal
precision-recall balance compared to the baseline. The notably
higher accuracy for N instances than T instances is likely attrib-
uted to our evaluation scenarios’ lower frequency of positive
trace instances.
RQ2. How does the integration of word embeddings, coupled
with RF classification, impact the performance of identifying
invalid trace links? This research question investigates the effec-
tiveness of integrating Tf-Idf and BERT in preprocessing, followed
by RF for classification, focusing on their impact on precision, re-
call, and F1 score in trace link checking. This RQ aims to assess the
strengths and limitations of Tf-Idf and BERT in capturing text fea-
tures, alongside the robustness of RF classifiers, to identify the best
configuration for requirement-to-method traceability checking.
RQ2 Findings: When analyzing both T and N classes, the Tf-
Idf encoding, combined with RF, gives the most balanced result,
reaching an F1-score of 0.78. This score reflects a well-managed
balance between precision and recall. In particular, for the T
class, the integration of Sentence-BERT with RF leads to higher
precision, whereas the Tf-Idf setup is more effective regarding
recall. Using method-calling information alongside RF is the most
effective for the N class in obtaining a higher recall.
3
IMPLICATIONS OF PRELIMINARY FINDINGS
When developers have limited knowledge about requirement-to-
method traceability, incorrect trace links are more likely. RF per-
formed well in automatically checking trace link accuracy, and
flagging inaccuracies for review and correction. This reduces work-
load and costs, improving traceability quality and ensuring effi-
cient, effective development for reliable software. Our preliminary
study underscores the role of method-calling information in en-
hancing RF-based traceability systems. It compares configurations
(Tf-Idf+RF and BERT+RF), offering insights for selecting the best
method for specific requirements. Continued research and experi-
mentation are key for future advancements.
4
CONCLUDING REMARKS
Our approach is a first step towards verifying the correctness of
requirement-to-method traces using code dependencies and textual
similarity, which shows a considerable increase in recall compared
to the baseline. Future work includes exploring CodeBERT for
enhanced code representation and incorporating method body sig-
natures for improved trace verification. Further research will also
focus on expanding the experiment scope to handle larger code
and text volumes, assessing scalability and generalization of the
approach in software development.
ACKNOWLEDGMENT
This work was funded by by the LIT AI and LIT Secure and Correct
System Labs sponsored by the province of Upper Austria, the Aus-
trian Science Fund (FWF) under the grant numbers P 34805-N and
P31989; and partially supported by the FFG, Contract No. 881844:
𝑃𝑟𝑜2𝐹𝑢𝑡𝑢𝑟𝑒.
REFERENCES
[1] Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. 2019. BERT:
Pre-training of Deep Bidirectional Transformers for Language Understanding.
Association for Computational Linguistics, Minneapolis, Minnesota, 4171–4186.
https://doi.org/10.18653/v1/N19-1423
[2] Davide Falessi, Justin Roll, Jin L. C. Guo, and Jane Cleland-Huang. 2020. Lever-
aging Historical Associations between Requirements and Source Code to Iden-
tify Impacted Classes. IEEE Trans. Software Eng. 46, 4 (2020), 420–441.
https:
//doi.org/10.1109/TSE.2018.2861735
[3] Achraf Ghabi and Alexander Egyed. 2011. Observations on the connectedness
between requirements-to-code traces and calling relationships for trace validation.
In 26th IEEE/ACM International Conference on Automated Software Engineering
(ASE 2011), Lawrence, KS, USA, November 6-10, 2011, Perry Alexander, Corina S.
Pasareanu, and John G. Hosking (Eds.). IEEE Computer Society, 416–419. https:
//doi.org/10.1109/ASE.2011.6100087
[4] O. C. Z. Gotel and A. Finkelstein. 1994. An analysis of the requirements traceability
problem. In First IEEE International Conference on Requirements Engineering, ICRE
’94. Colorado Springs, Colorado, USA, 94–101.
[5] Patrick Mäder and Alexander Egyed. 2011. Do software engineers benefit from
source code navigation with traceability?—An experiment in software change man-
agement. In 2011 26th IEEE/ACM International Conference on Automated Software
Engineering (ASE 2011). IEEE, 444–447.
[6] Patrick Mäder and Alexander Egyed. 2015. Do developers benefit from require-
ments traceability when evolving and maintaining a software system? Empir.
Softw. Eng. 20, 2 (2015), 413–441. https://doi.org/10.1007/s10664-014-9314-z
[7] Mona Rahimi and Jane Cleland-Huang. 2018. Evolving software trace links be-
tween requirements and source code. Empirical Software Engineering 23 (08 2018).
https://doi.org/10.1007/s10664-017-9561-x
[8] Claude Sammut and Geoffrey I. Webb (Eds.). 2010. Encyclopedia of Machine
Learning. Springer. https://doi.org/10.1007/978-0-387-30164-8
[9] Fangchao Tian, Tianlu Wang, Peng Liang, Chong Wang, Arif Ali Khan, and Muham-
mad Ali Babar. 2021. The impact of traceability on software maintenance and
evolution: A mapping study. Journal of Software: Evolution and Process 33, 10
(2021), e2374.
293
