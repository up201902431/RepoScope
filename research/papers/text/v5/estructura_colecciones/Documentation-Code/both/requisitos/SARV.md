# SARV - OCR text

Source: the repository copy `research/papers/pdf/Documentation-Code/both/requisitos/SARV.pdf` does not render (its eight pages are blank and the PDF renderer reports a zlib error). This text was extracted from the user-supplied `SARV.docx`, rendered locally with LibreOffice 26.2.7.3 to an eight-page PDF, then OCRed with Tesseract 5.5.0 (English, page segmentation mode 3; 180 DPI).

This is uncorrected OCR, not a verified transcription. OCR can misread symbols, names, figures, and tables; check the corresponding page image before citing exact wording or numbers. Page numbers below refer to the PDF generated from the DOCX; no printed page numbering was visible in the rendered source.


## Page 1 (physical page in the locally rendered PDF)

2026 International Joint Conference on Neural Networks (IJCNN) | 979-8-3195-3135-3/26/$31.00 ©2026 IEEE | DOI:

SARV: Structure-Aware Retrieval and Multi-Agent
Verification for Software Traceability

Tongjia Ma!?, Yuan Huang!, Ziwei Lei?*. Chen Ling’, Yanfei Lv?, Huihong He

'School of Information and Electrical Engineering, Hebei University of Engineering, Handan 056038, China

“Center for Information Research, Academy of Military Sciences, Beijing 100142, China
‘China Mechanical and Electrical Equipment Tendering Center, Beijing 100142, China
“Corresponding authors: leiziwei08 @nudt.edu.en (Ziwei Lei), hehuihong@ miitente.org.en (Huihong He)

Abstract—In software engineering, establishing te trace-
ity links between requirements and source code is essential
for many development and maintenance tasks, yet it remains
challenging in large and structurally complex software systems.
Recent retrieval-augmented gene! hes based on
large language models have introduced new opportunities for
automated traceability link recovery. However, their effectiveness
is often cons ty and the vuln ity of
single-pass decision mechanisms to reasoning errors and halluci-
nations. This paper proposes SARV, a framework that explicitly
decouples candidate link generation from link validation. In
the retrieval stage, a structure-aware hybrid retrieval strategy
is employed to identify potential links. In the validation stage,
SARY introduces a multi-agent collaborative mechanism guided
by auxiliary information, which applies a_reflect-and-c ct
strategy to transform traceability decisions from a one-shot cle
fication process into a verifiable and error-correctable validation
process. Experimental results on multiple public datasets show
that SARV achieves competitive and stable performance across
diverse project settings.

Index Terms—Sottware Traceability, Traceability Link Recov-
ery, Retrieval-Augmented Generation, Large Language Models,
Multi-Agent Systems

I. INTRODUCTION

In complex software development processes, developers and
other stakeholders are required to handle a large number of
heterogeneous software artifacts, such as requirements, source
code, documentation, and models. As a result, the success of
software development largely depends on understanding the
relationships among these artifacts. In particular, establishing
accurate traceability links between requirements and source
code—commonly referred to as Traceability Link Recovery
(TLR)—is crucial for downstream tasks such as change impact
analysis, compliance verification in safety-critical systems, and
software maintenance [1]. However, maintaining traceability
links manually is both labor-intensive and error-prone [2].

To address this issue, a wide range of automated TLR
approaches have been proposed, including methods based on
information retrieval (IR), deep learnin
and heuristic strategies [3], [4]. Among these approaches,
textual similarity computation has consistently played a cen-
tral role. Nevertheless, due to the substantial semantic gap
between requirements documents written in natural language
and source code expressed in programming languages in terms
of lexical expression and abstraction levels, methods that

pre-trained models,

rely solely on textual similarity often fail to capture deeper
logical relationships. As a result, the performance of existing
approaches remains insufficient to meet the demands of real-
world industrial applications [5].

Large language models (LLMs) have demonstrated strong
potential in natural language understanding and have proven
effective in various software engineering tasks, such as code
generation [6], [7], code summarization [8], and API rec-
ommendation [9]. However, directly applying LLMs to the
TLR task presents several limitations. In large-scale software
systems, when models are required to reason over tens of
thousands of requirements, design documents, and source
code files, they are vulnerable to input length constraints and
contextual noise. Moreover, full-scale inference leads to high
computational costs and low response efficiency, making it
difficult to satisfy the timeliness requirements of real-world
engineering scenarios. Consequently, retrieval-augmented gen-
eration (RAG) [10] has emerged as a promising solution,
in which information retrieval techniques are used to filter
relevant artifacts and provide contextual support for LLM-
based reasoning.

Despite its potential, existing RAG-based LLM approaches
still face several challenges when applied to complex real-
world projects. First, the overall performance of current meth-
ods is constrained by the recall quality of the retrieval stage,
as low-quality retrieved contexts directly determine the upper
bound of subsequent LLM-based decisions. In terms of code
representation, most existing studies treat source code as
isolated textual units. Although some appro:
call relationships or dependency information, such structured
knowledge is often not explicitly transformed into reasoning
evidence that can be effectively understood by LLMs. As
a result, when a requirement is implemented through the

shes incorporate

collaboration of multiple classes, models struggle to capture
the overall business logic and consequently miss critical indi-
rect traceability links. From a reasoning perspective, existing
frameworks typically treat LLMs as one-pass decision makers.
This lack of reflection and self-correction mechanisms makes
them highly susceptible to hallucinations and superficial tex-
tual similarity, leading to high false-positive rates in scenarios
where domain concepts overlap but the underlying logic differs
fundamentally.

To address these challenges, we propose SARV, a multi-

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 2 (physical page in the locally rendered PDF)

agent verification framework for retrieval-augmented software
traceability. SARV explicitly separates candidate link gener-
ation in the retrieval stage from reliable link verification. In
the retrieval stage, a structure-aware hybrid retrieval mecha-
nism is introduced, in which LLM-based semantic structure
parsing is used to transform requirements and source code
into unified natural language descriptions, thereby bridging the
semantic gap between heterogeneous artifacts. On this basis,
SARV combines BM25-based lexical retrieval with relevance
propagation over code dependency graphs to obtain candidate
traceability links. In the verification stage, SARV moves be-
yond simple one-pass LLM decisions and instead constructs an
auxiliary-information-guided dual-agent collaborative strategy,
in which auxiliary information, including call relationships and
contextual descriptions, is explicitly incorporated as reasoning
evidence, transforming single-pass decisions into iterative rea-
soning with self-correction capabilities.

The main contributions of this paper are summarized as
follows:

e We propose SARY, a multi-agent verification framework
for retrieval-augmented software traceability. By explic-
itly decoupling candidate link generation from link veri-
fication, SARV provides a new approach for constructing
stable and reliable TLR pipelines in complex software
systems.

e We design a structure-aware hybrid retrieval strategy
that leverages LLM-based semantic parsing to unify the
representations of requirements and source code, and
combines lexical retrieval with dependency propagation
to enhance retrieval quality.

e« We
and-correct multi-agent verification mechanism. By in-

introduce an auxiliary-information-guided _reflect-

corporating auxiliary information as reasoning evidence
and employing dual-agent collaboration to review and
correct decisions, this mechanism effectively reduces
hallucinations and false positives arising from one-pass.
LLM reasoning in complex scenarios.

e We conduct systematic evaluations on multiple public
requirement—code traceability datasets. Experimental re-
sults demonstrate that SARV achieves superior overall
performance and stability across diverse project settings
compared to state-of-the-art approaches.

II. RELATED WoRK

This section focuses on state-of-the-art techniques for
Requirement-to-Code Traceability Link Recovery (TLR), sys-
tematically reviews the landscape of existing methods, and
elaborates on recent advancements in the application of Large
Language Models (LLMs) within this domain

A. Classical Approaches for Requirement—Code Traceability
Link Recovery

Requirement—code Traceability Link Recovery (TLR) aims
to identify semantic correspondences among different software
artifacts and serves as a fundamental basis for tasks such as

change impact analysis, software maintenance, and consis-
tency checking. Early traceability studies primarily relied on
information retrieval (IR) techniques, such as VSM, LSI, and
LDA, to recover links by computing textual similarity |11]—
[15]. Although these approaches exhibit good scalability, their
effectiveness is often limited by the lexical gap between
requirements and source code [16].

Beyond IR-based methods, several representative ap-
proaches model TLR directly as a link validity determina-
tion problem and incorporate stronger reasoning capabilities
or fine-grained semantic modeling. For example, COMET,
proposed by Moran et al. [17], integrates similarity evidence
across multiple stages using Bayesian reasoning and enhances
results by leveraging feedback and transitive relationships.
Fine-Grained Trace Link Recovery (FTLR), introduced by Hey
et al. [2], adopts “requirement statement-code method” pairs
as fine-grained analysis units and utilizes word embeddings to
capture more detailed semantic associations, thereby improv-
ing the precision of sentence-level traceability link recovery.

To alleviate the impact of lexical mismatch, Gao et al.
[18], [19] enhance artifact representations by incorporating co-
occurring term pairs from requirements and code, thereby im-
proving semantic consistency within traditional IR pipelines.
In addition, some studies extend traceability relationships
by introducing intermediate artifacts or exploiting transitive
links. Nishikawa et al. [20] propose lever
ate artifacts to enable indirect traceability across heteroge-
neous artifact types. Rodriguez et al. [21] conduct a sys-
tematic analysis of path aggregation strategies under multiple
source—intermediate—-target paths, comparing functions such
as maximum, summation, and weighted summation. With the

wing intermedi-

advancement of pre-trained language models, researchers have
further introduced Transformer-based pre-trained models, such
as BERT [22] and its variants, to obtain context-sensitive
semantic representations [23], [24].

B. Applications of Large Language Models in TLR

With the emergence of large language models (LLMs),
researchers have begun to explore their potential applications
in TLR tasks. Rodriguez et al. [25] evaluate the capability
of LLMs to directly determine traceability links through
natural language prompting. Their results indicate that LLMs
are able to understand domain-specific knowledge, such as
abbreviations and implicit semantics. but their performance
is highly sensitive to prompt design. Zou et al. [26] further
conduct a systematic evaluation of multiple mainstream LLMs
on TLR tasks and point out that relying solely on textual
similarity is insufficient. while structural information and
semantic reasoning capabilities play a critical role in achieving
better performance.

However, directly applying LLM reasoning to all require-
ment—code pairs in large-scale projects faces challenges related
to context length limitations and high computational costs. To
address these issues, retrieval-augmented generation (RAG)
[10] has been introduced into the TLR domain to improve
reasoning quality while maintaining scalability. Ali et al. [27]

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 3 (physical page in the locally rendered PDF)

propose the RARTG approach, which combines keyword-
based indexing with vector-based retrieval to identify
classes and code fragments from codebases and uses them
as contextual input for LLM-based decision making. Their
method achieves superior performance compared to traditional
IR approaches on multiple public datasets.

The LiSSA framework, proposed by Fuchb et al. [28], [29],
further validates the effectiveness and generality of RAG in
TLR tasks. LiSSA constructs retrieval contexts using code
chunking strategies at different granularities, such as fixed-line
segmentation or method-level splitting, and employs LLMs as
decision makers for candidate traceability links. The frame-
work demonstrates favorable precision and scalability across
multiple requirement-to-code tasks, and its accompanying
datasets have been publicly released to facilitate subsequent
comparative studies.

Different from the aforementioned studies, existing LLM-
and RAG-based TLR approaches typically treat source code
as raw programming language text during the retrieval stage,
failing to effectively bridge the representational heterogeneity
between requirements and source code, and rarely model
structured dependencies among code artifacts explicitly. In the
reasoning stage, these methods often employ LLMs as one-
pass decision makers, lacking systematic mechanisms for re-
viewing and correcting reasoning outcomes, and are therefore
susceptible to hallucinations and superficial textual similarity
To address these limitations, this paper unifies the represen-
tations of requirements and source code through semantic
structure parsing during retrieval and generates high-quality
candidate links by combining lexical retrieval with structured
dependency propagation. On this basis, a multi-agent collab-
orative verification mechanism is introduced, which improves
traceability precision and result interpretability through a “pre-
liminary reasoning—review and correction” workflow, rather
than relying on prompt engineering techniques.

relevant

Il. MeTHOD

This section introduces the two core components of
the SARV automated traceability link frame-
work: a structure-aware hybrid retrieval mechanism and an
auxiliary-information-guided multi-agent collaborative verifi-
cation mechanism.

recovery

A. Structure-Aware Hybrid Retrieval Stage

As illustrated in Fig. 1, the structure-aware hybrid retrieval
stage generates a high-confidence candidate set through a
cascaded strategy. Specifically, heterogeneous textual repre-
sentations are first unified via semantic parsing: preliminary
filtering is then performed based on hybrid similarity compu-
tation; finally, code dependency propagation is introduced to
“activate” potential implicit traceability links.

1) Data Preprocessing and Semantic Structure Extraction:
In requirement-code traceability tasks, requirements docu-
ments and source code differ substantially in their forms of
expression. Therefore, the primary objective of this subsection
is to normalize both requirements and code into alignable

natural language representations. Meanwhile, we construct a
BM25 index to preserve precise sparse retrieval capability for
program symbols.

To bridge the heterogeneity between requirements and code,
we further introduce semantic Lever-
aging the strong comprehension and abstraction capabilities
of LLMs, unstructured requirement texts and semi-structured
code snippets are unified into a structured representation
along four semantic dimensions: core functionality w,, which
captures high-level business intent for goal alignment; key
which identify core data objects and roles to
ensure accurate alignment between domain concepts and code
classes; operational process wp, Which abstracts away low-
level syntactic details while focusing on logical transitions
and algorithmic steps to capture deeper behavioral consis-
tency; and business context w,, which defines the contextual

structure extraction.

entities We.

constraints under which a functionality is triggered. Through
this structured extraction, complex code implementations are
transformed into requirement-isomorphic natural language de-
scriptions, providing a stable and interpretable foundation for
subsequent similarity computation.

Different types of requirements exhibit distinct information
distributions across semantic dimensions. For example, data
modeling or persistence-related requirements rely more heav-
ily on entity and attribute information, whereas algorithmic
or business-rule-oriented requirements emphasize operational
processes and conditional constraints. Motivated by this ob-
servation, we further introduce an adaptive weight generation
mechanism.

Specifically, during semantic structure extraction, the LLM
simultaneously acts as a domain expert and dynamically
assigns a set of normalized importance weights Wy, =
{We. We. Wp. Ws} based on the semantic characteristics of the
requirement.

For interaction-oriented requirements such as “when the
user clicks the delete button,” the model automatically in-
creases the weight of the business context dimension w,.
For computation-oriented requirements such as “calculating
interest using a specific formula,” the weight of the operational
process dimension wy is significantly amplified. This mech-
anism enables the model to simulate the cognitive behavior
of human developers during traceability analysis, adaptively
focusing on the most critical semantic dimensions according to
task type, and thereby achieving robust similarity computation
across diverse query scenarios.

2) Vector Generation and Hybrid Similarity Computation:
To jointly capture deep semantic relevance and pre
matching, we design a hybrid scoring mechanism. Specifically,
based on the adaptive weights Wj, obtained in the previous
stage, we first compute a weighted cosine similarity between
requirement and code vectors. Meanwhile, the BM25 score,
normalized using Min-Max normalization and denoted as
Shyps+ iS incorporated as a complementary signal. The final
hybrid relevance score Synqi is defined as:

Stinal = O y WER) COS(UE Ru) MCyd) +A A)Sgyn5
ded

ise lexical

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 4 (physical page in the locally rendered PDF)

Semantic
Structure Extraction

Aa A- ( 8.. |

‘east

Datasets

Tour

=

Data Preprocessing

eee

Mixed Similarity Scoring

BEL) a4

Embedding
Vector Generation

099
3072D Vector GQ
(Dependency Propagation

}

Open AT
‘model

3072D Vector

WBA

Operation
bud M25 index Datasets [HE Business scenario} weight /
LLM-criven automatic weight generation. /

where uy) and ve.) denote the vector representations of
the requirement and the code, respectively, under semantic
dimension d, and a € {0,1| controls the relative contribution
of semantic similarity and lexical matching signals.

Based on the overall distribution of Sj, we further in-
troduce an adaptive threshold 7 = f: + Ao to dynamically
truncate low-confidence candidates, thereby generating the
initial candidate set Co.

3) Dependency Propagation: Although some target code
artifacts exhibit low direct textual similarity with the  re-
quirement, they are often connected to high-confidence code
through invocation or dependency relationships. To exploit
such structural cues, we construct a code dependency graph
G = (V. EB) and introduce a structure-aware score propagation
mechanism.

Starting from the initial candidate set Cy as seed nodes,
relevance scores are propagated to neighboring nodes along
dependency edges. To suppress noise propagation, only the
Top-/ neighboring nodes with the highest hybrid relevance
scores are selected for weighted enhancement. The propagated
score for a candidate node e’ is defined as:

Sprop (2)

where e’ denotes a candidate node being enhanced during the
propagation process, Njop-,(e) represents the set of Top-/
neighbors of ¢’ ranked by Syyqi. and 3 controls the strength
of structural propagation,

After propagation, nodes whose scores exceed the prede-
fined threshold are incorporated into the expanded candidate
set.

B. Auxiliary-Information-Guided Multi-Agent Collaborative
Verification

As illustrated in Fig. 2, this stage adopts a dual-agent collab-
orative architecture to perform auditable verification of candi-
date traceability links. By incorporating auxiliary information

ce i into high-precision
ners ret tts gh re we aa A J

» Overview of the structure-aware hybrid retrieval stage.

derived from code structure and employing a “reflection—
correction” mechanism, the proposed approach enables sys-
tematic review and refinement of verification decisions.

1) Auxiliary Information Generation: We adopt a
lightweight static analysis approach to extract structural
dependency relationships among code files from the source
code reposite For each code file to be verified, we
characterize its invocation context (i... which code files
invoke this file within the business workflow) as well as
its external dependencies (i.e.. which other code files and
key methods are invoked by this file). These structured
dependency into semi-structured
natural language descriptions—specifically detailing “Context:
This code is called by [Callers]’ and ‘Dependencies: [Callee]
(uses: [methods])’—which serve as auxiliary inputs for the
i-agent reasoning module.

By incorporating such structured auxiliary information, the
verification stage is able to analyze requirement-code relation-
ships from the perspective of a code artifact’s functional role
and business position within the overall system, rather than
relying solely on local code snippets or superticial keyword
overlap.

2) Agent A: Agent A serves as the first analytical role
in the verification stage and is responsible for performing
preliminary association reasoning on requirement—code candi-
date pairs. Rather than directly producing a final decision, its
objective is to generate plausible linkage hypotheses through
systematic analysis. while simultaneously outputting interme-
diate reasoning results that can be inspected and reviewed in
subsequent stages.

At the input level, Agent A receives the requirement text, the
code text, and the auxiliary structural information generated
via static analysis. During inference, the agent is explicitly
guided to adopt step-by-step Chain-of-Thought reasoning,
integrating information from the requirement, the code, and
the auxiliary inputs in a progressive manner. The reasoning
process is constrained along three dimensions: (1) consistency
between the functional objectives of the requirement and the

relations are organized

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 5 (physical page in the locally rendered PDF)

& QAgent A:
» Initial
Reasoner

dopendeney-based links)

Output initiel Yes No decision
explicit reasoniag steps &

ipporting

Agent A's

{ ) Reflect on A’s rationale and evidence

Examine porential issues (unsupported
sword-only matehing
erie utility-domain logic confusion)

Confirm/reviselreject initial
decision; output final decision with
refined evidence chain

ZG

Agent B's
Output

3

Verified
Link Decision

evidence

irements Text, Code Text
including eode
dependencies and fine-grained details)

Inputs

Fig. 2. Overview of the auxiliary-information

core behaviors implemented in the code: (2) the supportive
or connective role played by the code within the overall
business workflow; and (3) whether the structural dependency
information provides concrete evidence for the hypothesized
association.

Under these constraints, Agent A outputs not only a prelim-
inary decision, but also the corresponding reasoning process,
key supporting evidence, and potential sources of uncertainty,
thereby facilitating subsequent review and correction by other
agents in the collaborative verification framework.

3) Agent B: After Agent A produces a preliminary judg-
ment, Agent B intervenes in the verification process as an in-
dependent reviewing role. Rather than regenerating association
reasoning from scratch, the primary responsibility of Agent B
is to conduct a systematic review and correction of the existing
reasoning process.

To this end, Agent B receives the complete requirement text,
the code text, the auxiliary structural information, as well as
the decision output by Agent A together with its corresponding
Chain-of-Thought reasoning. The review focuses on three key
aspects: (1) whether the key evidence cited in the reasoning
truly reflects alignment at the level of business logic or system
functionality, rather than remaining at superficial semantic
similarity; (2) whether the reasoning steps exhibit issues such
as logical leaps, evidence over-generalization, or unwarranted
conclusion expansion; and (3) whether the structural position
of the code within the invocation and dependency network
is consistent with the functional module implicated by the
requirement.

By treating the Chain-of-Thought reasoning itself as an
explicit object of scrutiny, Agent B is able to identify and
correct potential logical deficiencies in the preliminary analy-

sis, thereby enabling more robust and reliable verification of

candidate traceability links.
TV. EVALUATION
This section presents a systematic evaluation of the pro-
posed approach. The experiments are conducted on the task

wn 3 J |

ded multi

went collaborative verification stage.

of requirement-to-code Traceability Link Recovery (TLR) and
compare our method against multiple representative baseline
approaches, with the goal of analyzing its effectiveness and
robustness across different project scenarios.
A. Datasets

We evaluate SARV on four widely used datasets: SMOS,
eTour, iTrust, and Dronology. which cover diverse domains
(education, tourism, healthcare, and aerospace) as summarized
in Table I. For Dronology, we employ both RE—Code and
DD-+Code mappings [28], where Design Definitions (DD) are
considered low-level requirements closer to implementation
details.

TABLE |

OVERVIEW OF THE DATASETS
Dataset Language™ tistics”

NI Code Req Code TL
SMOS 1T Tava 67 100 1044 (15.0%)
eTour EN Java 58 116 308 (4.6%)
iTrust EN Java 131 226 286 (1.0%)
Dronology (RE) EN — Java, Python 99 602 (1.4%)
Dronology (DD) EN Java, Python 211 740 (0.8%)
TT = Malian, EN = English’

"Rey = Requirements, TL = Traceability Links.

B. Evaluation Metrics

To assess the performance of the proposed approach, we
adopt evaluation metrics that are commonly used in the
TLR literature, including Precision, Recall, and the F'3 score.
In fully automated TLR settings, the /| score is used as
the primary evaluation metric. In semi-automated scenarios,
where coverage of true traceability links is emphasized, we
additionally report the Fy score, which assigns a higher weight
to recall.

These metrics enable direct and fair comparison between
the proposed approach and existing traceability link recovery
methods.

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 6 (physical page in the locally rendered PDF)

TABLE II
PERFORMANCE COMPARISON ON INDIVIDUAL DATASETS AND OVERALL AVERAGES (MERGING ABLATION STUDY).

Trust

Troi ogy DD}

Approach F zy TR
VSMoys DIT 235 ‘840071
LSho 253.254 757 O14
COMET 2 My =
FTLR 280183 161172165129 1S4 140148 | 278300 | 273277
FTLRopt 238.4084 17077173 140147144146 | 303327 | 204 320
RARTG ee -
LISSA 216360226 273 3M 17738024139 | 222308 | 299
RT t 04911104 O17 17075 664.138 252 | te7 00 [197
ous * { ! 107.222, 032 064131088 SHR 1442272 | 198.328 | 233
1A : ATT 327.050 103.201 108 Ist 304 | 270400 | 300
nt B 221 S213 AIO 214 253 284.220 27135 | 391 ast | 394

TABLE UL

REPRESENTATIVE CASES WHERE AGENT B CORRECTS FALSE POSITIVES PRODUCED BY AGENT A (REASONING SUMMARIZED).
Case Requirement-Code Pair Agent A (Initial Reasoning) Agent B (Correction Rationale)
Cl UCl © ICulturalMer Judged as related due to shared domain entity and Rejected because the requirement specifies a delete oper
itageCommonManager package-level proximity. ation, while the code only implements read and feedback-
modification logic.
C2 AgencyOpera- Considered related due to the presence of a delete-related Rejected because the code deletes tag entities rather than

method and invocation proximity,

cultural heritage objects required by the use case.

TABLE IV
FILTERING PERFORMANCE OF AGENT B (ACCURACY BREAKDOWN).

Dataset Correctly Incorrectly Accui
Filtered Filtered

SMOS 385 103 TS8.89%
eTour 82 89.71%
iTrust 1378 64 95.56%
Dronology (RE) 4938 150 97.05%
Dronology (DD) 2475 150 94.29%
Overall 9891 549 94.74%

C. Model Configuration

1) Configuration of the Structure-Aware Hybrid Retrieval
Stage: For semantic parsing, we employ the DeepSeek-V
Chat model with the temperature set to 1.0, and use the t
embedding-3-larg
To balance semantic matching and precise lexical matching,
the fusion coefficient a is set to 0.7, allowing semantic
similarity to serve as the dominant signal while preserving
the advantages of BM25 in matching program identifiers and
abbreviated terms. The adaptive threshold parameter A is set to
1.2. For the Dronology (DD) dataset, which has a significantly
larger search space, \ is increased to 2.5 in order to control
the candidate set size and reduce the computational cost of
subsequent LLM-based verification, This adjustment is made
primarily due to computational cost constraints rather than
performance-oriented tuning.

During the dependency propagation (graph propagation)
Stage, to achieve a balance between incorporating structural
information and suppressing noise, the number of neighbors
is set to hi y

> model to generate vector representations.

is set to

3, and the propagation coefficient 3
0.3. This configuration helps prevent semantic drift caused by
excessive reliance on neighboring nodes.

2) Agent Model Configuration: To balance performance
and computational cost, we adopt heterogeneous model collab-
oration in the verification stage. Agent A, responsible for pre-

liminary reasoning, employs the doubao-seed-1-6-lite
model, while Agent B, which performs review and correction,
uses the DeepSeek-V3.2 Chat model. The temperature param-
eter is set to 1.0 for both agents, following the official recom-
mendations of the corresponding models for data processing
tasks.

D. Baselines

1) Internal Baselines and Ablation Variants: To quantify
the contribution of semantic structure extraction and the roles:
of different agents, we construct a series of progressively
enhanced internal baselines as follows:

Unstructured Retrieval (denoted as RI): As an ablation
baseline, this setting removes semantic structure extraction.
The full texts of requirements and code artifacts are directly
fed into the embedding model to generate global vector rep-
resentations. This baseline is used to assess the effectiveness.
of semantic structure parsing.

Structure-Aware Hybrid Retrieval (denoted as R2): This
baseline adopts the complete retrieval pipeline of SARV but
does not introduce any agent-based verification. It serves as a
benchmark for evaluating the performance of retrieval alone.

Agent A: In this setting, based on the candidate set generated
by R2, only Agent A is introduced to perform preliminary
reasoning and decision-making on requirement—code candidate

pairs.

Agent B: This baseline corresponds to the full proposed
method (SARV), in which Agent B is introduced on top of
Agent A to conduct review and correction.

2) Requirement-to-Code Traceability Link Recovery Base-
In addition to the internal baselines, we also include
he

lines:
several representative external methods for compa
technical details of these methods are described in Section I.

For FTLR, we report the best-performing configuration
provided in the original work (denoted as FTLR_OPT). The
results of COMET on the SMOS, eTour, and iTrust datasets are

son.

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 7 (physical page in the locally rendered PDF)

directly taken from the reproduction package released by Hey
et al, [30]; due to the lack of a reproducible implementation,
COMET is not evaluated on the Dronology dataset. For VSM
and LSL. we directly adopt the experimental results reported
by Dominik Fuchs er al. in the LiSSA study [28]. This work is
based on standard reproduction code with systematic parame-
ter search, and its results can be regarded as the performance
upper bounds of these methods on the corresponding datasets.

In addition, the comparison results of LiSSA are taken
from its original paper using the GPT-4o model with Chain-
of-Thought prompting under the best-performing configura-
tion [28]. The results of RARTG are directly adopted from the
best parameter variant (RARTG-C1) reported in the original
paper [27].

E. Resulis

1) Overall Performance and Ablation Analysis: The exper-
imental results in Table Il demonstrate the progressive per-
formance improvements contributed by different components
of the SARV framework. Compared to the unstructured re-
trieval baseline (R1), the structure-aware hybrid retrieval (R2)
achieves consistent gains in both weighted average Fl and F2
scores (e.g., W. Avg FI increases from 0.199 to 0.233). This
validates that unifying artifact representations via semantic
structure parsing effectively bridges the representational gap
and improves candidate quality. Furthermore, R2 reduces the
candidate search space by 59.6% to 94.7%, significantly low-
ering the computational overhead for subsequent reasoning.

Building upon the retrieval stage, the introduction of
multi-agent verification further improves overall performance.
Agent A effectively eliminates a large portion of obvious false
positives through preliminary reasoning, leading to notable
precision gains. More importantly, the complete SARV con-
figuration with Agent B achieves a more favorable precision—
recall trade-off on most datasets and attains the best weighted-
average /) score of 0.394, indicating the effectiveness of the
proposed collaborative verification mechanism.

Wilcoxon signed-rank tests confirm that these improvements
are statistically significant (» < 0.05). Given the substantial
costs of LLM inference, we focused this validation on the
compi tion with the best average
F\ score (i.c., Agent B) and the baselines.

2) Insights into Review and Correction Behaviors: To ana-
lyze the correction effectiveness of Agent B, we conduct both
quantitative and qualitative analyses of its rejection behavior.
As summarized in Table IV, Agent B correctly filtered 9.891
out of 10,440 rejected candidate links, achieving a correction
accuracy of 94.74%, while introducing only a small number
of incorrect rejections.

Further inspection of representative cases in Table TI reveals:
that Agent B effectively acts as a “logical auditor.” Specifically,
it is capable of identifying superficial traps caused by domain-

ison between the configu

term overlap—such as cases where keyword similarity exists
without actual functional alignment
nated judgments produced by Agent A. Through such review

and correction, Agent B not only improves precision but

and correcting halluci-

also enhances the interpretability #14 reability of the tinal
traceability results,
V. CONCLUSION AND FUTURE WORK

This paper proposes the SARV framework, which effec-
tively addresses the semantic gap and model hallucination
issues in automated traceability link recovery by explicitly
decoupling candidate generation from link verification. Ex-
perimental results demonstrate that the proposed  structure-
aware hybrid retrieval strategy compresses the search space by
59.6% to 94.7% while maintaining high recall, thereby signif-
icantly reducing computational cost. Moreover, the reflection—
correction-based multi-agent collaborative verification mech-
anism further improves the precision—recall trade-off and en-
hances the interpretability of the recovered traceability links.

Future work will primarily focus on two directions. First,
cross-domain extension: we plan to extend the proposed verifi-
cation framework to heterogeneous traceability scenarios such
as requirement—requirement and model—code traceability, in
order to support complex development paradigms including
Model-Driven Development and Model-Based Systems En-
gineering. Second, adaptive parameter optimization: for key
hyperparameters that are currently manually specified in the
framework, we will explore automated configuration mecha-
nisms that dynamically search for optimal parameter combi-
nations based on project-specific code characteristics and data
distributions. This direction aims to substantially improve the
ibility of the proposed approach.

generality and practical appli

ACKNOWLEDGMENT

This paper was supported by the National Key Research and
Development Program of China (No. 2024YFB3312905).

REFERENCES

[1] W. van Oosten, R. Rasiman, F. Dalpia
effectiveness of automated tracing from model changes to project
issues.” Inf. Softw, Technol, vol. 160, no. C, Aug. 2023. [Online].
Available: https://doi.org/10.1016/.infsol.2023. 107226

[2] 7. Hey, F. Chen, S. Weigelt, and W. F. Tichy, “Improving traceability
link recovery using fin ned requirements-to-code relations,” in 37¢h
IEEE International Conference on Software Maintenance and Evolution
(ICSME), 27.9.-01,10.2021 Luxemburg. Institute of Electrical and
Electronics Engineers (IEEE 21, p. 12-22

[3] B. Wang, Z. Zou, H. Wan, Y. Li, Y. Deng, and X. Li, “An empirical study
on the state-of-the-art methods for requirement-to-code traceability link
recovery?” J. King Saud Univ, Comput, Inf. Sci.. vol. 36, m0. 6, Jul
2024, [Online]. Available: hips://doi.org/10.1016f.jksuci.2024. 102118

[41T. W. W. Aung, H. Huo, and Y. Sui, “A literature review of
automatic. traceability links for sofiware chang
analysis.” in. Proceedings of the 28th International Conference on
Program Comprehension, ser. ICPC °20. New York, NY, USA:

. and T. Hurkmans, “On the

recovery impact

Association for Computing Machinery. 2020, p. 14-24. [Online].
Available: https://doi org/ 10.1 145/3387904,338925 |

[5] G. Antoniol, J. Cleland-Huang, J. 1H. Hayes, and M. Vier=
hauser, “Grand challenges of traceability: ‘The next ten
years” CoRR, vol, abs/1710.03129, 2017. [Online]. Available:
hutp://arxiy.org/abs/17 10.03 129

[6] X. Du, M. Liu. K. Wang, H. Wang, J. Liu. Y, Chen, J. Feng. ia.

X. Peng, and Y. Lou, “Evaluating large kan models in class-level
code generation.” in Proceedings of the IEEE/ACM 46th International
Conference on Software Engineering, set. ICSE °24, New York. NY,
USA: Association for Computing Machinery, 2024. [Online]. Available:
https://doi.org/10. 1 145/3597503.36392 19

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.

## Page 8 (physical page in the locally rendered PDF)

(8

U1]

112]

114]

(17)

U8]

119)

[20]

A framework for enhancing Ilm- based code

reirements clarification” Proc, ACM Softw. Eng.. vol. 1, no.
- 2024. [Online], Available: hipsfédoi.ore/10. 1145/3660810

» D. Dong, He Wang, Jin, X. Mao, and

e models are ews shot s summarizers: Multi-intent

in Proceedings of the

tion via

FSE,

ICSE
2024. [Online]. Available: http:

“24. New York. NY. USA: Association for Comput
/doi.org/10.1145/3597503.3608 134

! C. Wang, J. Chen, X. Xu, and Q. Lu,
et's chat to find the apis: Connecting human, Im and knowledg
graph through ai chain.” in Proceedings of the 38th IEEE/ACM
International Conference on Automated Software Engineering. ser.

23. Press, 2024, p. 471-483. [Online]. Available:
hutps://doi.org/ 10.1 109/ASE56229,2023,00075
P. Lewis, E. Perez, A. Piktus, Pewoni, V. Karpukhin, N, Goyal.

H. Kiittler, M. Lewis, W.-t. Yih, T. Rocktiischel, S. Riedel, and D. Kiel
“Retrieval-augmented generation for knowle tensive nip tasks.” in
Proceedings of the 34th International Conference on Neural Information
Processing Systems, ser. NIPS *20, Red Hook, NY, USA: Curran
Associates Inc., 2020.

R. Oliveto, M. Gethers, D, Poshyvanyk, and A, De Lucia, “On the
equivalence of information retrieval methods for automated traceability
link recovery: A ten-year retrospective.” in Proceedings of the 28th
International Conference on Program Comprehension, ser. \CPC *20.
New York. NY. USA: Association for Computing Machinery. 2020,
p. 1. [Online]. Available: https://doi.org/10.1145/3387904.339449 1

G. Antoniol, G. Canfora, G. Casazza, A. De Lucia, and E, Merlo,
“Recoverii aceability links between code and documentation: A
retrospective.” /EEE Trans. Softw. Eng., vol. 51, no. 3, p. 8 32, Mar.
2025, [Online], Available: https://doi.org/10, 1 109/TSE.2025,3534027
H. U. Asuncion, A. U. Asuncion, and R. N. Taylor, “Software
traceability. with topic modeli in Proceedings of the 32nd
ACMAEEE International Conference on Software E)
Volume 1, ser. ICSE “10. New York, NY, USA: Association
for Computing Machine 2010, p. 95-104. |Online]. Available:
https://doi.org/10.1145/1806799. 18068 17

M. Gethers, R. Oliveto, D, Poshyvanyk, and A, D. Lucia, “On inte-
ing orthogonal information retrieval methods to improve traceability
recovel in 2014 27th IEEE International Conference on Software
Maintenance (ICSM), 2011, pp. 133-142.

A. Mahmoud and N, Niu, “On the role of semantics in automated
requirements tracing,” Requir, Eng., vol. 20, no. 3, p. 281-300, Sep.
2015. [Online]. Available: https://doi.org/10.1007/s00766-013-0199-y
T. Dasgupta, M. Grechanik. E. Moritz, B. Dit, and D. Poshyvanyk,
“Enhancing software traceability by automatically expanding corpora
with relevant documentation,” in 20/3 /EEE International Conference
on Sofiware Maintenance, 2013, pp. 320-329.

K. Moran, D. N. Palacio, C, Bernal-Cardenas, D, MeCrystal,
D. Poshyvanyk, ©. Shenetiel, and J. Johnson, “Improving the
effectiveness of traceability link recovery using hierarchical bayesian
networks.” in Proceedings of the ACMAEEE 42nd International

Conference on Software Engineering. ser. \CSE °20. New York,
NY. USA: Association for Computing Machinery, 2020, p. 873-885.

[Online]. Available: https://doi.org/10.1145/33778 113380418

H. Guo, H. Kuang. ». C. Mayr-Dorn, G. Rong,
H hang, X. Ma, a “Triad; Automated traceability
recovery based on biterm-enhanced deduction of transitive links

among artifacts.” in
Conference on Software Engineering, s
USA: Association for Computing Machiner
Aoi org/ 10.1 145/3597503.3639 164

Sun, X. Ma, A. Egyed, P, Méider, G. Rong.
2 consensual biterms from text structures
of requirements and code to improve ir-hased traceability recovery.”
in Proceedings of the 37th IEEE/ACM International Conference on
Automated Software Engineer
USA: Association for Computing Machinery, 2
hutps://doi.org/10.1145/355 1349.3556948
K. Nishikawa, H. Washizaki, Y. Fukazawa. K. Oshima, and
“Recove : i
2015 IEEE International Conference on Sofiware Maintenance
Evolution (ICSME), 2015, pp. 576-580.

Proceedings of the IEEE/ACM 46th International
ICSE "24. New York, NY,
2024. |Online}. Available:

and

[22]

[26]

[27] s

[28]

[29]

[30]

A. D. Rodriguez, J. Cleland-Huang. and D. Falessi,
termediate artifacts to improve automated trace link retrieval,
IEEE International Conference on Software Maintenance and Evolution
(ICSME), 2021, pp. 81-92.
J. Devlin, M.-W. Chang, K. Lee, and K.
training of deep bidirectional transformers for language understanding,”
in Proceedings of the 2019 Conference of the North American
Chapter of the Association for Computational Linguistics: Human
Language Technologies, Volume 1 (Long and Short Papers). J. Burstein,
C, Doran, and T. Solorio, Eds. Minneapolis, Minnesota: Association
for Computational Linguistics, Jun. 2019. pp. 4171-4186. [Online].
Available: https://aclanthology.org/N19-1423/
J. Lin, Y. Liu, Q. Zeng, M. Jiang, and J. Cleland-Huan; ability
transformed: Generating more accurate links with pre-trained bert
models” in Proceedings of the 43rd International Conference on
Software Engineering, ser. \C 21. IBEB Press, 2021, p. 324—
[Online|], Available: https://doiorg/!0.1 LO9/ICSE43902.202 1.00040
T. Hey, J. Keim, and S. Corallo, "Requirements classification for uace-
ability link recovery.” in 2024 IEEE 32nd International Requirements
Engineering Conference (RE), 2024, pp. 155-167.
A. D. Rodriguez, K. R. Dearstyne, and J. Cleland-Huang, “Prompts
matter: Insights and strategies for prompt engineering in automated
software traceability,” in 2023 (EEE 31st International Requirements
Engineering Conference Workshops (REW), 2023, pp. 455464.
Z. Zou, B. Wang. P. Liang, T. Bi, and HH. Jin, “Natural
language-programming language  softw ability link recovery
needs more than textual similari [Online]. Availa
https://arxivorg/abs/2509,05585
f nd D. Bork. “Establishing traceability between
natural language requirements and software artifacts by combining rag
in Conceptual Modeling, WW. Maass, H. Han, H. Yasar, and
N. Multari, Eds. Cham: Springer Nature Switzerland, 2025, pp. 295-
3i4.
D. Fuchb, T. Hey. J. Keim, H. Liu, N. Ewald, T. Thirolf, and A, Koziolek,
“Lissa: Toward generic traceability link recovery through  retrieval-
augmented generation.” in 2025 IEEE/ACM 47th International Confer-
ence on Sofiware Engineering (ICSE), 2025, pp. 1396-1408.
Db. Fuchh, Corallo, Keim, J. Speit, and A. Koziolek,
“Establishing a benchmark dataset for traceability link recovery
between sofiware architecture documentation and models,” in Sofiware
Architecture. ECSA 2022 Tracks and Workshops: Prague, Czech
Republic, September 19-23, 2022, Revised Selected Papers. Berlin,
Heidelberg: Springer-Verlag, 2022, p. 455-464. [Online]. Available:
i.org/10.1007/97;
" i rained traceability link recovery (PTLR).”
[Online| Available: https://doi.org/10.528 1/zenodo.8367343.

Toutanova, “BERT: Pre-

le:

2023, zenodo,

Authorized licensed use limited to: b-on: UNIVERSIDADE DO PORTO. Downloaded on November 28,2026 at 18:38:36 UTC from IEEE Xplore.
