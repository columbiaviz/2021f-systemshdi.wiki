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
            - can we do a full experiment to measure all interactive effect, if not which p^{k-q} design is the one can provide the most information
            - can we afford experiment without learning effect, if not what assumption we shall make to adjust the effect
            - what is the experiment environment (lab, subject normal space, online, etc)
            - other forms of the experiment (such as A/B testing)
        - Once the experiment is executed and for the data analysis:
            - Data exploration to see the possibility of feature correlation and feature engineering.
            - which statistical model I shall use (normal, chi-2, etc)
            - what is the intepretation

