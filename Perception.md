### Instructions

This review will focus on the writing and evaluation technique.

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

State the hypotheses and comment on why they are (or not) meaningful. (1-3 sentences)

State two strong points about the writing quality.  (1 sentence each) 

1. be specific: what is strong, why?  Point to examples.
2. be specific: what is strong, why?  Point to examples.

This is an experimental and analysis paper. Based on this paper (and perhaps others in the reading list),
describe the steps and considerations you would use to evaluate the perceptual hypothesis:
"the variability of adjacent data in a visualization affects their judgement accuracy".

1. step 1...
2. step 2...
3. etc...

```


# Reviews

## kg2949: Kevin Gao

State the hypotheses and comment on why they are (or not) meaningful. (1-3 sentences)

The goal of this paper is to gain further understanding about what drove the results that Cleveland and McGill observed in their study about the human perception of bar charts. 

State two strong points about the writing quality.  (1 sentence each) 

1. One strength of the paper is how transparent they were with experiment design. For example, they outline exactly how the experiment is conducted, the test subjects (AMT workers with 95% and above scores), the payment structure (8$ per hour).
2. Another strength of this paper is how it designed or mirrored its experiments to test hypotheses posed by other papers, by identifying a finding from another paper and outlining how it intended to test the hypothesis. For example, experiment 1 is noted to compare adjacent and separated bars to disentangle the effects of visual separation and distractors on error.

This is an experimental and analysis paper. Based on this paper (and perhaps others in the reading list),
describe the steps and considerations you would use to evaluate the perceptual hypothesis:
"the variability of adjacent data in a visualization affects their judgement accuracy".

1. To set up the experiment population, I would look both for AMT volunteers, as well as domestic volunteers that we could recruit on campus or from the general population, say 100 of each. (This controls for possible confounding bias in the AMT population as the majority of AMT workers are in lower-income countries and might have a different educational background than our local population, while not strictly necessary I think this difference is worth studying)
2. The baseline is to evaluate a series of individual bars, without any intervening data. 
3. I would follow the case offered in experiment 1 (short and tall distractors) to see how distractors affect the perception of data 
4. I would additionally test for visual bias caused by distractors and intervening charts. For example, I might ask the user to estimate the heights of two different bars with intervening distractors but the intermediate bars being placed in ascending or descending order. This tests the hypothesis (that is untested in Talbot’s paper) that perception bias can be induced by the arrangement of data presented- for example, if data is arranged in ascending order, would there be a bias towards estimating higher values for the rightmost data point and vice versa? 
5. As an extension of the above test, I would also test ratios of ascending/descending distractors, or in what proportion and relative positioning. Would a series of ascending distractors with a small taper at the end offer the same bias as all ascending distractors? Would the mix of larger/smaller distractors offer a difference in perception (for example, 90% tall distractors vs 50/50 taller and smaller?)

## hp2565 Haoran Pu

 - Q1: There exist papers about some designs of the histogram that have much fewer perception errors than the others with few justifications. And this paper recognized this situation, proposed and executed experiments under some hypothesis factors, and analyzed the data to show the effect is statistically significant. For me, I believe such research is paper because 1) bar plot is indeed one of the commonly used chart and 2) knowing the weakness has the potential of designing bar plot that tackles them specifically.

 - Q2: Strong Points
     - 1. From a statistician perspective, this paper's methodology and terminology just make sense: from the experimental design (independent factors) to data analysis (CI bootstrap, outlier normalization, and learning effect adjustment due to randomness restriction), and I cannot expect anything more for than this.
     - 2. Another non-trivial point is actually the hypothesised factors (relative vertical distance, relative horizontal distance, short/tall, relative position) to answer why. The reason why I pick this one is that this is not statistical, and purely depends on the domain knowledge: if I execute this research, my weakest point will be this `effect definition` part since I have little idea on how to measure this.

 - Q3: This will be executed by the following procedure:
     - Brainstorming the measures (what do we mean for variability and accuracy)
     - Proposing valid factors to answer the questions (either intuitively or from prior papers)
     - estimating the budget and asking the scope of the experiments:
         - can we do a full experiment to measure all interactive effects, with p^{k-q} design which interactive effects are not interested in.
         - can we afford experiment without learning effect, if not what assumption we shall make to adjust the effect
         - what is the experiment environment (lab, subject normal space, online, etc)
         - other forms of the experiment (such as A/B testing)
     - Once the experiment is executed and for the data analysis:
         - Data exploration to see the possibility of feature correlation and feature engineering.
         - which statistical model I shall use (normal, chi-2, etc)
         - what is the interpretation

## cab2299: Ciaran Beckford

* Hypothesis: Talbot et al hypothesize that design choices for data visualizations, specifically that of adjacent data in bar charts, impact the understanding of the viewer. The authors want to extend the research of Cleveland & McGill by answering how and why these visualizations affect users’ comparative judgments. This research is meaningful because it allows researchers to provide empirical evidence that some data visualizations are more meaningful to the user than other visualizations. 

* Strong point 1:
The sections on explaining the existing work are quite strong. As this paper is an extension of prior research, the sections such as “Cleveland & McGill” clearly define the prior hypotheses, explain the experimental setup, and present the numerical results. 

* Strong point 2:
For each experiment, the authors posit 2-3 questions for their experiment and explicitly state them before diving into the experiment which allows the reader to keep these questions in mind while reading about the experiment. 

* Experiment:
  * Step 1: Gather a cohort of participants that are familiar with data visualizations like charts
  * Step 2: Create a control scenario of having a bar chart with the reference on the left and immediately adjacent to it, another bar of which the user will estimate the percentage of the bar to the reference bar. The bars will be in black and white with the “fill color” being white and the outline being black. 
  * Step 3: Create different scenarios that will test how the variability of adjacent data can affect their judgment accuracy. For example, set the “fill” color of the reference bar and judgment bar to be of the same blue color. Another scenario is using diagonal stripes as the fill. 
  * Step 4: Give the users ten seconds to give a guess on the percentage of the judgment bar to the reference bar. 
  * Step 5: Evaluate the data to make sure that the users understand their tasks and set up more rounds to collect more data. 
  * Step 6: Conduct analysis on the data -- calculating confidence intervals for the data. 

## by2297: Ben Yang

In this paper, Talbot et al. performs four follow up experiments on a preexisiting paper that found that people understand stacked bar charts worse than aligned bar charts to figure out why such a discrepancy exists. Overall, I would take the results with a grain of salt, mainly becuase only 50 people participated in each individual experiment. It would seem to me that the experiment group doesn't properly reflect the entire population.


In general, each of the four experiments repeats key information across the different sections of method, results, and discussion for a smoother reading experience - for example, in Experiment 1, the authors propose the main motivations for the specific experiment and then in the Method section, repeats these main motivations for clarity as well as explaining why they're important.
Since this paper is a follow-up / response to another paper, it is important to reiterate the conclusions from the previous paper for accurate comparison - indeed, Talbot et al. not only has a strong and clearly written related work section, but in each experiment introduction section, also reiterates the conclusions from Cleveland & McGill with numerical details as well for a better reading experience.


1. The most important step is gathering a cohort that accurately reflects the population. We need to account for education level, age, geographical location, etc. However, in practice, this is very hard to truly obtain. One of the big weaknesses in Talbot et al. is that we only gather 50 Amazon Mechanical Turk members, all with a HIT greater than 95%. We should try to increase the budget that we have on hand (easier said than done), but also try to gather people from different intelligence levels, and also from locations that aren't AMT. It is possible that there is something common across all AMT members that isn't being shown, confounding the results.
2. Aside from repeating the same experiments from Talbot et al., I would also test for the effect of color on perception, which is mentioned in the discussion section of experiment 3. In practice, a large majority of bar charts are shown with some color component, which is different from the testing environment described in the paper.
3. For all of the experiments described in the paper, I would try to write some sort of tool or program to allows for these bar charts to be highlighted / manipulated in some way. In the discussion of experiment 2, Talbot et al. alludes to some sort of tool that allows for tick marks to be shown when highlighting / selecting a specific bar. Allowing this option when performing the experiment more accurately reflects current implementations of bar chart online, and allows for some measure of importance in allowing this type of interactivity.

## cc4651 : Chuhui Chen
Q1: This paper studies the result of Cleveland & McGill’s paper on graphical perception. It verifies and reason Cleveland & McGill’s study through 4 experiments. Those experiments are meaningful in future bar chart design. For example, we know putting related bars next to each other will help viewers make comparisons.

Q2:
1. All the experiments are explained in detail. From motive to methodology, a clear logic chain is constructed in this paper.
2. Add on to the first point, this paper demonstrates strong logic in its structure. Instead of aggregating all experiments and discussion into two disjointed paragraphs, this paper attaches related detailed discussion right after the result of each experiment which is easy to digest. 

Q3:

Step 1: find target participant of the experiments. To me Amazon Mechanical Tusk users are not a good candidate. I prefer volunteers since they are not 
motivated by money. They probably can see the value of this experiment and treat it more seriously. 

Step 2: select variations of the virtualization and comparison. such as comparison between separate bars and adjacent bars etc.

Step 3:remove outlier before doing statistical analysis

Step 4:Using statistical analysis results to test the hypothesis.

## sc4917 : Samuel Coburn
In “Four Experiments on the Perception of Bar Charts” by Justin Talbot, Vidya Setlur, and Anushka Anand, the authors attempt to expand upon the discoveries found in a fundamental graphical perception paper written by Cleveland and McGill. The authors’ goal in writing this paper is to explain or uncover the reasons why the accuracy of bar charts changes depending on its graphical design. 

One strong aspect of this paper is the methodology the authors used to conduct their research. For all four of their experiments, the authors are finding the balance between holding true to their primary point of reference and eliminating the aspects from prior works that would impair their analysis. For instance, the authors decided to utilize the same seven percentages when comparing adjacent bars and separated bars in experiment one, but they also decided not to randomize the ordering of their graphs. 

Another strong aspect of this paper is the related work portion of the paper. Given that the nature of the paper is focused on expanding upon notable prior work in the field, the authors make sure to explain the context and methodology of the Cleveland and McGill paper while also mentioning other similar experiments.

Reading this paper, I would use the following steps and criteria to evaluate a perceptual hypothesis:

1) In an effort to get a general understanding for my hypothesis, I would attempt to gather a large sample size of individuals with varying familiarity with the particular graphic.

2) When conducting the experiments, I would create multiple different examples of graphics that I would show to different sets of participants. Doing this, we would be able to observe how the changes between graphics affect larger groups rather than randomizing the graphics per individual. 

3) After retrieving the data based on my observations, I would perform a statistical analysis on it similar to the ones explained in this paper.

4) To ensure that my hypothesis can be considered generalized, I would repeat this experiment multiple times before reaching a conclusion. 


## sc4294: Shelly Cheng

**Hypotheses**

The paper expands on Cleveland & McGill's work and further investigates the perception of bar charts on four areas: adjacent bars vs. separated bars, aligned bars vs. unaligned bars, divided bars, and effects of true percent and rounding. The paper has detailed information about experiment designs, steps, and the corresponding conclusions. 


**Strong points about the writing quality**

1. I really like the section where researchers highlight different questions they are trying to solve in each experiment. It's very effective for readers to evaluate the effectiveness of the experiment design and conclusions.
2. The paper pays great attention to details such as the position of the dot in the initial Cleveland & McGill, which I wouldn't realize if researchers don't point out.

**Evaluate the perceptual hypothesis:** "the variability of adjacent data in a visualization affects their judgment accuracy".
In the context of comparing heights of bar chart, the hypothesis means that the height of the bar next to the original tall bar will impact the accuracy of the comparison.

1. The first step is to design the experiment: isolate the causes and reduce the impacts of other variables 
2. Figure out the budget and how to recruit people to participate in our research
3. Conduct the research and check the quality of the data
4. If the quality of data doesn't match the requirement, then re-do the research or re-design the experiment

## hz2653 Hazel Zhu
Q1:
In this paper, Talbot et al conducted follow up experiments on Cleveland & McGill’s study of how different bar chart design affect the viewers’ accuracy in perceiving data from the charts, in an attempt to offer explanations for why such differences occur. This research is meaningful because it fills the gap left by a classic research and raises new question that give insights into future studies. 

Q2: 
1. This is a content-heavy paper with four complete experiments. However, the way Talbot et al present each experiment is very clear. In particular, I like how they introduce the experiment before delving into the methodology. For each experiment, they start with summarizing questions that are pertinent to the goal of the experiment; in this process, they also summarized the relevant information in Cleveland & McGill’s study, and highlight new questions they propose. This structure allows the reader to know the significance of the experiment, and keep the questions in mind when reading the rest of the experiment. 
2. When discussing the experiment results, Talbot et al point out ideas for possible future studies right after their explanation for the result, which highlights the meaning and significance of their experiment. For example, in experiment 3, after explaining why divided bar comparisons have a large negative bias for middle true percents, they immediately follow up with “an interesting research question” that underlines the implication of the experiment. 

Q3:
1. The first step is to do literature review on previous studies that are relevant to this hypothesis, and analyze their strengths and limitations to scope the hypothesis into one that either fills the gap or acts as a meaningful extension from previous studies. 
2. Before conducting the experiment, I will first break the hypothesis down into more concrete and measurable metrics. Specifically, I will define what “adjacent data” means, how will the variability of the “adjacent data” be quantified, and what will be used to determine “judgement accuracy”. Experiments will be designed based on the definitions and measurements.
3. The next step is to recruit participants for the experiment. The ideal group of participants should include people with various levels of literacy and cultural backgrounds.
4. After the execution of the experiment, the data needs to be validated to ensure that the participants understand the task. I will be looking at correlations between responses and reject those with extremely low correlation.
5. After the data is cleaned, I will conduct statistical analysis on the data, compare the result with results from previous study to find similarities or discrepancies, before reaching a conclusion. 

## awy2108: Alex Yao
Talbot et al build upon Cleveland and McGill’s work on bar charts by exploring four new hypotheses about how bar chart designs affect accuracy. It seems to me the meaningful contribution is splitting the experiments on bar chart design into pairwise comparisons. They obtain detailed results on sub-hypotheses for interesting bar chart pairs.

Two strong points:
1. Result graphs for sub-hypotheses are grouped together in sections. This means the reader does not forget any relevant information about the experiment when reading each result graph. While this is likely an unorthodox approach compared to other papers, it works really well here with the sheer number of sub-hypotheses explored.
2. Extremely thorough presentation of the experiment designs, allowing for a high degree of reproducibility. Talbot et al go into extensive detail about the way the experiment was administered using Mechanical Turk and there is plenty of detail on exact visual specifications down to the pixel sizes of bars.

Designing an experiment for “the variability of adjacent data in a visualization affects their judgement accuracy”

1. Design specific sub-hypotheses to explore through experiments. First, we need to pin down what type of visualization is being explored and what “variability” means in this context. For example, we could propose the hypothesis: in a bar chart, do larger differences in height between adjacent bars affect perception accuracy?
2. Find an experimental group. Since this experiment is very similar to some of the hypotheses explored in Talbot et al, especially the Separation Effect experiments, we can repeat the same process using 50 AMT workers meeting all the same requirements on HIT.
3. Generate target graphs. To minimize the scope of investigation, we can fix the target adjacent graph bars to have the left one be shorter and the right one be taller. We can generate a series of 36 different graphs, consistent across all subjects. To do this, we start with a normal distribution centered at 0.5 with variance X, generate two bar heights and sort them. We consistently increase X  starting from 0 to generate bars with higher variance. 
4. A step mentioned in Talbot et al is to compare the correlation of user results to guarantee they understood the task. In this case, we can compute the correlation coefficient for the user responses against the truth values to ensure they understood the task. 
5. The exact confidence intervals for the results can be obtained by aggregating over the individual user results. We can measure for higher variance X whether the user confidence intervals were further away from the truth.

## sl4922: Su Li

* Talbot et al. believes the accuracy of comparing bars task is not examined thoroughly in the previously works since some of them(Cleveland & McGill) failed to examine the effect of distractor bars, height of the judged bars, dot position on the accuracy and some of them(Cleveland & McGill, Zacks et al) are not using the correct error function to isolate the outliers in the experiments. 
The hypotheses is meaningful because Cleveland & McGill did fail to controll the variables in there experiment design. The five types of chart picked by Celeveland & McGill have too many uncontrolled variables - the position of dot in type 1 chart differs from that of type 2 chart and the distractor bars of type 1 chart differs from that of type 3 chart.


* Two strong points

  1. This work was very clear about why it mentions the previous works and its relation with them by spending the whole section 2 on them and introduce the function of each following subsection(work) in the first paragraph of section 2. (Compared to this work, Beaudouin-Lafon is weak on explaining the relation between his Instrumental Interaction's work and previous work.)

  2. In all four experiments, Talbot et al. explained the experiments designs really well with the accompanying figures to help the readers understand the variable being experimented in each pair. Without the chart, Talbot et al. would have spent additional paragraph explaining the pairs used in the experiments.


* Experiment design
  1. Define variability of adjacent data - Do we mean the overall data is variable and the adjacent data are not guaranteed variable? Or do we mean the adjacent data themselves are variable? (In the latter case, we also need to define/examine the environment -> are the distractor data variable as well?)

  2. Define the representation of the chart. Depending on the chart type(bar or line), the result can be different. Additional experiments can be added to evaluate the effect of chart type on the judgement accuracy.

  3. Define representation of the marks. Color (different or same), symbol and size(width of the bar) can affect the result. Since there can be too many symbols, we will use the same symbol for all visualizations.

  4. Define the degree of variability. Since variability can be continuous, we can group them by high, low and medium and test the subjects with each group. 

  => so now we need to produce 2(chart type) * 2(color) * 2(width of the bar/line) * 3(degree of variability) = 24 visualizations.

  5. Select participants. If we will use crowdsource, then we also need to define validations on the participants and their environments(display, internet, etc.).

  6. Once we have the data, we need to define error function - how to evaluate whether a test result is accurate or not because we are aware of the estimate from the subjects will not be the same as the actual data. 

  7. Analysis (CI would be beneficial here as well) and draw conclusion.

## zl2891: Charlotte Li
Q1. State the hypotheses and comment on why they are (or not) meaningful. (1-3 sentences)
The main goal of this research paper is to better understand how different designs of bar charts (separation, alignment, divided singular bar, and true percent represented by the bar) impact the accuracy of human perception. This study is a meaningful addition to past research on this topic because it explores individual aspects of design separately avoiding confounding variables. It also provides some insights for how people perceive bar charts. 

Q2. State two strong points about the writing quality.  (1 sentence each) 
1. This paper is strong in that it provides a very detailed description of their experimental design, which allows easy replication of the experiments, specifically through giving the numbers used in their calculation, such as in the introduction of experiments on page 2, where numbers used in computation for inference is provided. 
2. Another aspect of this paper that is strong is the attempt to answer questions with visual information. Specifically, Figure 18 simply plots the relative frequency of different answers seen in the experiment, but it is not only used to explore Cleveland & McGill’s hypothesis about data trend, but it also provides additional insights. 

Q3. To evaluate the perceptual hypothesis: "the variability of adjacent data in a visualization affects their judgement accuracy," I think several possible aspects of a chart that might impact the perception accuracy should be tested individually, including differences in data point, types of marks/data encoding, and how many variables are encoded. I would use the following steps and considerations:
1. To set up comparisons for differences in data points, I would use something similar to experiment 4 in Talbot’s paper, where different true percentages are used and performance on different true values is measured. 
2. To test how types of encoding impact perception of adjacent data, I would set up bar charts, line charts, dot plots, and etc with the same adjacent differences and see how having different encoding would change the perception (this is also to get at comparing points instead of length)
3. Lastly to test how the number of information encoded impacts the perception of adjacent data. I would start with a plain bar chart, and add layers of information such as color and groups to see how this would change the overall accuracy of perception. 
4. For testing, I think it makes sense to use within subject design since individual perceptions and chart-literacy would be different.


## yt2448: YY Teng

**Hypotheses and comment**

The paper hypothesizes that Cleveland & McGill’s classic bar charts perception findings - aligned bar charts are perceived more accurately than stacked bar charts -  were correct, but they failed to uncover the reasons behind their findings. In order to provide additional explanation to the original findings, the authors conducted four extended experiments and proposed additional hypotheses. 
Advancing an existing important research is somewhat meaningful; however, it would be stronger if the research is further motivated by a data visualization problem or sub-problem unsolved by the original findings. 

**Two strong points about the writing quality**

1. I appreciate the clear overall structure of the paper, using bullet points which correspond to subsection titles. For example, the four bullet points in “1 Introduction” section correspond to the findings from the four experiments respectively; and in the beginning of “3 Experiments” section, four bullet points outlining the experiments correspond to subsections on each experiment. The start of each experiment subsection is listed with three clearly defined questions. The structure enables reading by sequentially sections together, or by each experiment separately. 

2. I applaud the authors’ honesty in their findings. When the results of the experiment do not yield clear answers to the question investigated, the authors are very humbly honest with their own work and clearly state the limitations. For example, page 4 “Discussion” subsection writes “Since we did not find a clear difference between short and tall distractors, we cannot determine whether distractors increase error by adding visual clutter or by interfering with the visual task.” 


**Steps and considerations to evaluate the perceptual hypothesis** :
"the variability of adjacent data in a visualization affects their judgement accuracy".

Step 1: Define variability, adjacent data, and judgement accuracy. What are the parameters in each terminology? What are the quantitative measurements? Are there contextual differences in different data types or different visualization types? It might be helpful to narrow down to a more specific hypothesis. 

Step 2: Research prior works on the topic. Understand their methods and findings. Question whether or not their methods and findings make sense? What are some of the confounding variables in their methods? What are some of the further questions yet to be answered?

Step 3: Define research questions. What are the questions my/our experiments aim to answer? 

Step 4: Design experiments to answer the research questions defined in step 3. Consider the control variables and the experiment variables. Consider participants recruitment, experiment data collection and analysis methods. Consider potential confounding variables. Each experiment should be effective in answering the question. Since we want to answer the relationship between variability, data adjacency and judgement accuracy, it might be helpful to draw a matrix/table to determine how to limit the scope for each experiment. Conduct pilot experiments to help evaluate our design.

Step 5: Analyze experiment data and report findings. Determine if the findings provide clear answers to the question. If yes, discuss the answers. If no, discuss why findings are ambiguous, and what further hypotheses might be raised and investigated. 

Step 6: State conclusion, discuss its impacts, limitations and future works. Since the given hypothesis is rather broad, it might have aspects not covered in the experiments and need future research. 

## cee2130: Carlos Eguiluz Rosas

**Hypothesis + Meaning:**

The authors hypothesized that Cleveland & McGill's study on bar chart estimation error can be further extended to examine why certain variations of bar chart designs could contribute to higher error in perceiving estimations. By identifying the key factors that contributed to higher or lower error-estimations, the authors were not only able to see how well their results held to those of Cleveland and McGill, but also provide a structural framework for how one should design and test a visualization's representation of data to minimize perceived error. 

**Strong Points:**

1. Rigorous methodology and statistical analysis performed to evaluate bar chart interpretation error for several cases (including those on bias) and followed by comprehensible discussions and visualizations.   

2. Frequently referencing previous works in their discussions to justify their methodology, remove any confounding factors to focus on the contributing factors, and validate their results for each contributing effect.

**Steps and considerations to evaluate the perceptual hypothesis: "The variability of adjacent data in a visualization affects their judgement accuracy".**

1. Given the broadness of the perceptual hypothesis, I would first type to define some of the terms to this hypothesis (ex. variability, judgement accuracy) and then scope the research to one or a few types of visualizations that have similar or shared features (ex. scatterplots, line-graphs, time-series graphs). 
2. Conduct literature review to see how previous studies measured or could be improved to measure accuracy for adjacent data in visualization. Note: This could be done before or after (3). 
3. Since we're examining how variability of adjacent data affects accuracy from a perception point of view, I would list every known factor / variable (including confounding) that could attribute to how estimates are made based on the data's positioning for each visualization-type. As done in the study, I would also keep in mind of any perceived bias user might have for every visualization-type and add that to the experiment. 
4. Design a study for each objective similar to those experiment from Talbot et al's paper
5. Experiment: Split work according to variations in visualization-type, collect participants, perform comparative statistical analysis (for each variation, related factor, and bias), analyze results, and present findings.
6. Like any research project, there is room for future work to follow up this experiment.

## jat2164: Jeff Tao

**Hypothesis**

Talbot et al. extend the work of Cleveland & McGill (along with two partial replications in Heer & Bostock and Zacks et al.) to understand how different aspects of bar chart layout affect the viewer's perception of relative sizes of bars. This study seems to provide compelling evidence for the effects of certain layout choices on perception of relative size, and the authors make some recommendations on bar chart design from their results.

**Two Strong Points**

1. The authors make consistent comparisons against the three prior studies, highlighting where their results agree or disagree with the prior papers. In cases where they agree, this lends credence to their methodology and the soundness of their results. Reproducible results in science are good! In cases where they disagree, or where the prior studies did not investigate a particular detail, they add context and show how their methodology allows them to study a particular chart design aspect in isolation.
2. The authors are meticulous in documenting their methodology and their rationale for why a particular method will allow them to isolate the effects of a given chart layout choice. They also go as far as to mention when they deemed Mechanical Turk results inadmissible. This could aid  both in reproduction of the results in this study and in the design of further studies.

**Experimental Design: "the variability of adjacent data in a visualization affects their judgement accuracy"**

I'm having trouble interpreting what this hypothesis means, but I believe it might be rephrased like "the degree of visual contrast between adjacent data in a visualization affects how accurately the viewer perceives their degree of difference". This sounds like a generalization of the study that was performed in Talbot et al. but abstracted over both visual encodings and chart types. There might be multiple ways of encoding differences in data, both in overall encoding layout (chart type) and visual features (marks). The combination of chart type and mark encoding matters: for example, pie charts and donut charts both encode part-to-whole proportional relationships as "size", but pie charts encode proportions in terms of area whereas donut charts encode proportion as arc length. Length is supposedly easier for humans to interpret accurately [citation needed]. Thus, we will probably need to conduct studies on multiple chart types for the same visual encoding.

1. Determine the kind of visual contrast we're interested in studying. Some examples might include color (human color perception doesn't map neatly on to digital color spaces so this might be tricky to devise experiments for), size (rectangular dimension? area? stroke width?), angle/rotation, density (fill pattern), distance. Given that Talbot et al. conducted an entire study about the effects that different layouts can have on one particular combination of chart and encoding (bar chart, length), we should probably only attempt to target one of these encodings in a single study.
2. For a mark encoding of interest, list all of the chart types to which it is applicable. "Adjacency" will mean something different depending on the chart type, and we will probably want to study different degrees of adjacency. 
3. For a given chart/mark combination, we would need to devise an experiment to try to measure the accuracy of viewers in estimating the degree of difference between two data points vs. the ground truth difference. We would want to cover as many combinations of pairs of data point encodings across the domain of the encoding as possible (e.g. for hue we'll want to cover as much of the visible spectrum as is feasible).
4. Conducting this experiment online via a service such as Mechanical Turk seems reasonable as long as we can get good sample coverage across the whole population. Color perception, for example, might be affected by age.
5. After collecting results across multiple chart types for the same type of visual encoding, we might be able to draw some conclusions about human visual response to differences in that encoding, especially if certain trends in perception accuracy hold across multiple chart types.

##ahd2125, Alan Du
The main idea of this paper is to further investigate what impacts
people's ability to accurate judge ratios of bar lengths against each
other in a bar plot. In particular, the authors seem interested in
probing the effect of "distractors" against other perceptual variables.

1. Overall, I *really* liked the explicit writeup of the experimental
questions that each eperiment is aimed at along with the figures
demonstrating the different conditions. Having these laid out so
explicitly made it super easy to follow th eexperimental logic (in many
ways, I didn't even really need to read the "Method" section because the
high-level idea was so obvious from the figures + the questions).
2. The frequent comparisons to prior work (particularly Cleveland &
McGill) made it easy to understand (1) what exactly is *new* about this
paper vs previous results while also (2) lettings us sanity-check how
well the results "line up" with previous work.

Evaluating something like "the variability of adjacent data in a
visualization affects their judgement accuracy" seems pretty tricky
since it's such a broad hypothesis! For such a broad principle we'd want
to test multiple specific instantiations where we precisely define
"adjacent", "variability", and "judgement". For instance, let's say we
want to take inspiration from this paper and compare two separate
histograms from each otherfrom each other

1. We'd start by trying by defining the task / application we want to
get better at -- for instance, maybe we want to compare two different
histograms of data.
2. Based on the task, we'd come up with precise definitions of
"adjacent", "variability", and "judgement" -- for instance, we can vary
the distributionof data and ask which histogram hsa a higher quartile
(for a randomly chosen quartile). Then the "judgement" is "which
histogram has a higher quartile", the "adjacent" data is defined based
on the distance to the true quartile, and the "variability" is hte
variability in the CDF of the data.
3. Based on these definitions, we'd want to come up with a specific
hypothesis (e.g. increasing slope of the CDF makes histogram comparison
harder/easier to do) and then parametrize a bunch of test cases.
4. From there, I'd probably copy this paper's Mechanical Turk
recruitment procedure to gather subjects.
5. Hopefully based on (3) the statistical analysis would be
straightforward.
