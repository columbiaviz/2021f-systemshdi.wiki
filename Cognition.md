### Instructions


Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

This work brings together well-founded ideas in another discipline (psychology)
to visualization.  Why was this paper necessary?  (1-2 sentences)

State the hypotheses and why it matters. (1-3 sentences)

Write a concise summary of the paper, focusing on the novelty wrt 
related work, the core technical idea, and the main implications of 
their findings. (3+ sentences)

Optional: comment on the pace of the class and, if applicable, 
any potential remedies. 

```


# Reviews

## hp2565 Haoran Pu

 - Q1: This paper is necessary for the sense that, data visualization is a special form of cognition problem with a specific technique, which in result may vary from the finding in standard cognition research bayesian. And this paper tries to fit the findings in generic cognition problems into data visualization to see the same and specific.
 - Q2: the paper has at least 3 hypotheses from the three studies:
    - human's cognition does not perfectly rational and so approximate Bayesian inference is a better fit than standard Bayesian inference
    - It is unclear that some parameters in data visualization (such as sample size) are sensitive in the Bayes model.
    - Uncertain data visualization (same visualization with deviation) encourage cognition to resemble from standard Bayesian model

 - Q3: for the 3 studies:
    - 1: for each participant, the authors measure the mode and its corresponding subjective probability, and then applying standard regression technique to minimize the square error. In the end, the paper finds that only 4% of the participant's Bayesian models are close to the normative Bayesian model.
    - 2: the paper performs the same experiment as `1` but uses datasets with sizes under different magnitude (158 vs 75000), and then computes the perceived data size by the semantic meaning of estimated beta distribution (alpha + beta = total). And the result shows two datasets perceived dataset is under the same magnitude, which suggests strong statistical evidence that data size is less sensitive.
    - 3: the paper deployed the technique of assuming data follows binomial distribution (N=n, p=success proportion), and then made a set of visualizations based on the synthesized dataset, where some participants are subject. In the end, the finding shows the uncertain sections perform a normative Bayesian model, in addition to correction of perceived data size.

## sc4917: Samuel Coburn
The paper “A Bayesian Cognition Approach to Improve Data Visualization” begins by describing the historically desirable data consumer as one who abandons their preconceived notions or perceptions and views the data in a vacuum. This paper is essential in the fact that it flips this norm on its head, providing a quantitative method to analyze the cognitive influences during visualization evaluation.

As mentioned before in this review, the paper attempts (and succeeds) to model cognitive influences in visualization evaluation using Bayesian cognitive models. Doing so, the authors can model how individuals’ prior experiences influence data interpretation, how cognitive influences are changed from data visualizations, and how beliefs can change over time.

The novelty of this paper is clear from the very beginning: seemingly for the first time, the authors are attempting to use psychological techniques in order to define and analyze how an individual’s background affects their interpretation of data, rather than assuming every user can perfectly understand data aside from their prior lives. The authors use a Bayesian cognition model in order to quantify and approximate these influences. Not only were the authors able to successfully model human cognition using their Bayesian approach, they were also able to get insight into how humans perceive and understand data; for instance, the results of their work implied that humans do not fully accept data as truth after viewing it.

The only thing that concerns me about the class pace of writing is the deadline for the research project proposal. I have an idea of what type of project I want to conduct, but I am unsure of any topics that would be considered novel within the field. I am finding the proposal a little daunting, especially considering it is due at the end of next week. 

## kg2949: Kevin Gao

This work brings together well-founded ideas in another discipline (psychology)to visualization.  Why was this paper necessary?  (1-2 sentences)

I would argue this paper was necessary because it provides a new perspective on how users interpret and digest visually presented information. 

State the hypotheses and why it matters. (1-3 sentences)

The hypothesis of this paper is that humans interpret data presentations according to a mechanism that resembles a Bayesian Inference model. 

Write a concise summary of the paper, focusing on the novelty wrt 
related work, the core technical idea, and the main implications of 
their findings. (3+ sentences)

The main novelty of this paper is that it establishes a Bayesian cognition model to predict/explain how people digest and interpret data presented visually, and presents a model for how people will update their beliefs after being presented with visual data. They run 3 experiments, the first establishing that a Bayesian model of cognition can be used to evaluate how people absorb visualization cognition. The second study evaluates differences in how elicitation methodology might affect how people report their priors and posteriors (and controls for several other variables, like how an individual might have different confidences or strength of prior beliefs based on personal experience) by controlling for data size and different subjects. Finally, they look to evaluating how the degree of one’s uncertainty might affect how one updates their beliefs.
The paper suggests that individuals will update their beliefs after a data presentation in a manner that reflects a Bayesian model. This is important because it drills into the purpose of creating a visualization: to inform the viewer and transfer information. If the goal of a presentation is to inform or educate the viewer, then the visualization is only as effective as how well it is able to educate the viewer and how much the viewer actually absorbs from the information presented. It it worth noting their conclusion that updated beliefs after information is presented approximately follows a Bayesian distribution, since it offers a model and insight into how much impact a visualization may have. This model also offers insight into how to evaluate the effectiveness of novel visualization techniques compared to previous models, since it establishes a theoretical foundation for what to expect when evaluating performance. 

Optional: comment on the pace of the class and, if applicable, 
any potential remedies.
I think the pacing of the class overall is fine right now, if a bit tight after Mondays since the response due on Monday has 5 days to complete whereas we have 2 days to complete the reading for Wednesday. So far the workload is manageable, and I’m both learning and enjoying the class a lot. 

## sl4922: Su Li

- While there were models of how people update their prior belief upon presented data, there was no prior work on predicting and evaluating how people update the prior beliefs they bring upon seeing visualization. Even with the work by Van Wijk, the focus was to elicit participants' belief about data, instead of predicting or evaluating the effect.

- Kim et al. proposed that bayesian cognitive model can be used to measure, predict and evaluate how people update their belief upon seeing visualizations. This hypotheses also can be applied to visualization evaluation for different purposes - for example, design a visualization aiming to be persuasive for general lay people, or visualization for a certain group. Since the prior can be elicited, the visualization will have target(predicted value by the model) to reach by optimizing.

- Kim et al. applied the idea of the Bayesian Cognition study done by Griffiths and Tenenbaum to the field of Visualization and belief update upon seeing a visualization. The first study verified that Bayesian Cognition Model is applicable to assess visualization interpretation since the aggregate responses are close to the normative predictions. In this study, Kim et al. used elicitation technique mentioned by Bennett L Fox in A Bayesian approach to reliability assessment to ensure the data is less sensitive. Since the first study only used 1 dataset on 1 visualization elicitation technique, to ensure the model's robustness, Kim et al. conducted the second study where 4 different elicitation techniques were applied on 2 different datasets - 2 of them are developed by Kim et al., internal elicitation is from study 1 and graphical distribution elicitation is based on Daniel G Foldstein and David Rothschild's work where they argue "balls and bins" interface allows people to articulate a distribution more accurately than that of numerical quantiles. Although the robustness was verified in the second study, poor performance of Bayesian model on large sample size indicates the discrepancy between Bayesian Cognition Model and people's belief update process. In the third study, to evaluate the effect of uncertainty visualization, Kim et al. used Hypothetical Outcome Plots mentioned by Hullman et al. in Hypothetical outcome plots outperform error bars and violin plots for inferences about reliability of variable ordering to elicit.

  Through a series of studies, Kim et al. has demonstrated the alignment between Bayesian Cognition Model and how groups of people update belief given visualization, with the exception of visualization draw from big data set. The alignment itself can be used to verify the effectiveness of visualizations and even the exception can be expanded - whether the insensitivity comes from lack of direct sample size encoding or cognitive reason can be verified in a separate study.

- Prof. Wu's handwriting requires significant amount of time to read. Since the class is not recorded, I can't even go back to read carefully. Would it be possible to have typed lecture note draft shared before lectures?

## by2297: Ben Yang

This paper was necessary because before its publication, there were little to none formal models on how people react to data visualizations. This paper introduces a neat, well supported formal model for human cognition and how it learns from data visualization, which in the future should lead to visualization technologies that are well informed of what allows people to learn the most.

One of the main hypothesis of the paper is that people act under a sample-based Bayesian cognition model, which is quite different from a fully correct Bayesian Inference model. Another important hypothesis (that seemed to be disproved) was that people's interactions with visualizations of large-scale datasets should match this sample-based Bayesian cognition model. Lastly, the paper tries to show that normative Bayesian Inference is a good evaluation framework for visualizations.

The paper proposes the idea that humans should act under a sample-based Bayesian cognition model when interacting with data visualizations. In other words, people have sort of sample-based prior with respect to some fact about the world, and then, after looking at a data visualization, should approximately update their probabilty beliefs in a Bayesian manner to have a new postier probability about their beliefs. The rest of the paper discusses three performed experiments to analyze the correctness and applicability of the theory. As a side note, the paper is an extension of the work done by Tversky and Kahneman - Tversky and Kahneman proposed the Bayesian cognition model, and the paper tries to verify the claims proposed in that paper by performing the three studies. From survey #1, we found out that people do indeed act in a manner similar to Approximate Bayesian Inference. From survey #2, we found that there are some inconsistencies when looking at visualizations of large datasets with respect to the Bayesian Inference model. In survey #3, the paper shows we can use our theory to evaluate visualization frameworks, implying that in the future, we have a good way of reviewing and improving upon preexisting designs.


## hz2653: Hazel Zhu

Q1:
This paper is necessary because it fills a gap in current visualization research by introducing models from a different discipline. As the authors point out, “research in data visualization has yet to develop descriptive or normative cognitive models for predicting and evaluating how people update the prior beliefs they bring upon view data”, while Bayesian cognitive modeling can both describe and prescribe people’s updated beliefs given prior knowledge and data, precisely targeting the highlighted problem.

Q2: Hypothesis and why it matters
1. Study 1: People are doing approximate Bayesian inference when making judgement from data visualizations. This hypothesis matters because it lays the foundation for the other two studies. 
2. Study 2: Different elicitation techniques and datasets may affect the observed Bayesian behaviors. This hypothesis attempts to prove the robustness of the approximate Bayesian model. 
3. Study 3: Bayesian inference can be used as an evaluative tool for how different visualization alternatives (such as visualizing uncertainty) can help with normative interpretations. This hypothesis highlights the possible application of this model.

Q3:
The paper presents 3 studies which explores the possibility of using an approximate Bayesian model to predict and evaluate people’s updated beliefs of the data from visualizations. The authors introduces works from both the field of data visualization and of cognitive science, which helps to map people’s knowledge before the visualization and the belief after the visualization to “priors” and “posteriors” in cognitive science, and Bayesian model is used to connect and predict the posteriors from the priors. 

The 3 studies go in a progressive manner. For the first study, the authors elicit participants’ prior and posterior distributions by asking for both the parameter’s probable values and their subjective probability, addressing the issue raised in the section “The Impact of Prior Knowledge & Beliefs”. After converting the prior and posterior beliefs to beta distributions and calculating the normative, they come to the conclusion that although few individuals act “fully Bayesian”, in aggregate the responses are close to the normative. The second study then goes on to test the robustness of the model by changing elicitation techniques and datasets. The result shows that the difference in techniques is much less pronounced than the difference in datasets. For the last study, the authors examine how their model can be used to evaluate the conditions in presenting data under varying conditions (uncertainty visualization X prior elicitation), and the result shows that presenting uncertainty information can not only improve log KLD, but also lead the viewers to a normative Bayesian inference. 

In general, these studies shows that people’s visualization cognition when updating their belief from prior knowledge can be interpreted using a Bayesian model under certain conditions such as small sample datasets. It also shows the potential for the model to support future researchers in studying the factors that affect people’s predicted and observed change in beliefs based on prior knowledge and new input. 
## cc4651 : Chuhui Chen
Q1:prior works only address data interpretation instead of data presentation and data visualization. This paper verifies those theories on those untested areas.
 
Q2:The main hypothesis is whether the Bayesian model can be used for human cognition in the data visualization field. Prior work shows humans  often use simple heuristics in their decisions”This leads to an important hypothesis - human cognition is approximately Bayesian inference. Due to this uncertainty, we need to verify the above hypothesis in the data visualization field.

Q3: There are three studies in this paper:
1: The first study uses a dataset consisting of a survey of results intended to measure attitudes towards mental health in the tech workplace. It uses one question to formulate its parameter. Once the data is abstained, normative distribution is calculated and used to compare with individual posterior distribution. The conclusion authors draw from this experiment is that most humans can update their belief rationally. 
2.In the second study, authors use different dataset and elicitation techniques. Authors found out the conclusion drawn from study 1 hold in study 2 with changes in dataset and elicitation. They also found out sample size is not an important parameter.
3.The last study itself is an application of the Bayesian model. It evaluates the different design of visualizations. In this case, the uncertainty of the presentation.  The result is surprising; it turns out that uncertainty in presentation is actually more effective. 

## zl2891: Charlotte Li
Q1. While both exploring evaluation methods for visualization designs (mostly on effective visual encodings and minimizing perceptual errors) and understanding the psychology of graphical comprehension (top down influences) are active areas of research, not much work has been done to answer the question of whether the effects of using visualizations to update users’ prior beliefs can be measured with a cognitive model. Hence, this paper fills a hole in our exploration of effectiveness of visualization designs, with a method from another discipline. 

Q2. The authors hypothesize that Bayesian cognitive models can describe how people update their beliefs in response to presented data, and it also prescribes a normative framework for evaluating data presentation. This is important because it not only helps with understanding how lay-people consume data presentations and change their beliefs in contexts such as data journalism, but it also helps with decision making in the design process to produce visualizations that have desired impacts for developers and designers. 

Q3. In this paper, the authors provided a Bayesian cognitive model for understanding how people interpret data visualizations. They first provided a study that evaluates to what extent one can evaluate visualization interpretations with a Beyasian model through comparing subjects’ posterior distribution of cognition aligned with the normative posterior distribution(study 1). Then they showed that the results of belief updating from study 1 hold across different prior and posterior elicitation methods (study 2). Lastly, they evaluate how well different data visualizations can elicit normative interpretations with the Bayesian cognition model(study 3). The main innovation of the work lies in providing diverse techniques of eliciting participants’ personalized prior and posterior instead of providing a given prior. A few of the implications of their study include:
1. Visualization cognition in real world settings can be understood as a Bayesian process, while people’s interpretation deviates from Bayesian predictions when encountering large sample size datasets. 
2. A Bayesian model can be used for designers to better understand how different aspects of visualization might impact user interpretation and belief changes.
3. A Bayesian model can also be used for evaluating how well different visualizations elicit rational understandings instead of trying to measure the accuracy of designs using specific questions. 

## sc4294: Shelly Cheng

1. HCI is situated at the intersection of computer science, behavioral sciences, design, media studies, and several other fields of study. It’s critical to bring knowledge from other disciplines, such as psychology, into the study of human data interfaces. 

2. The main hypothesis is the way people interpret data presentation is similar to the Bayesian cognitive model, and therefore, it can be used to help evaluate data presentations. The hypotheses can not only help data journalists better convey information via data visualizations, but also be applied to data analysis systems or even artificial intelligence. 

3. The paper establishes a Bayesian cognition model to evaluate how users update their beliefs before and after a visualization and how to use the model to evaluate the effectiveness of a viz in promoting rational behaviors. As the paper suggests, few formal models exist for evaluating the impacts of users’ prior beliefs in data visualization interactions. This paper is an important step forward for viz research.

## cab2299 : Ciaran Beckford

This paper was necessary because it investigates how peoples’ already held beliefs can influence their interpretation of data visualizations and this phenomenon, while acknowledged in other work, has not been rigorously explored. 

Kim et al. hypothesize that human cognition can be modeled as approximate Bayesian inference and this model can be applied to show how human judgments can change based on being presented with data. 

Kim et al. extend previous work in the cognitive Bayesian domain, such as Griffiths and Tenenbaum in “Optimal predictions in everyday cognition” where an aggregate of peoples’ evaluations aligned closely with the normative Bayesian posterior. Similarly, the authors’ are interested in the aggregate of peoples’ judgments with regards to data visualizations. The users, recruited through Amazon Mechanical Turk, performed proportional estimation sample-based tasks and gave confidence percentages in their answers which allowed the researchers to gather priors and posteriors from the users. In the aggregate with small sample-sized data, the subjects performed closely to the expected Bayesian distribution but diverged from the expected results in larger sample sizes. Nevertheless, the techniques and methodology that Kim et al. created and implemented from previous work lay out a clear path for future cognitive Bayesian studies. The authors’ Bayesian approach to modeling human cognition with regards to the users’ priors and posteriors directly impacts creators of visualizations as it allows them to quantify how people change their opinions based on new data. 

## yt2448: YY Teng

"This work brings together well-founded ideas in another discipline (psychology)
to visualization.  Why was this paper necessary?  (1-2 sentences)

State the hypotheses and why it matters. (1-3 sentences)

Write a concise summary of the paper, focusing on the novelty wrt related work, the 
core technical idea, and the main implications of their findings. (3 sentences)" 

## awy2108: Alex Yao

The motivation for this paper is very strong in that a confirmation of the model application could significantly affect the field. If the Bayesian inference behavior model provides strong explanations for user interpretations, many user interface studies could employ this model for evaluations. This paper is “necessary” to explore this possibility.

The overall question investigated by this paper is well stated in the conclusion: “Can Bayesian inference be used to explain how people update their beliefs upon viewing a data presentation?” The paper poses some sub-hypotheses which investigate this behavior, specifically posed in 3 different experiments.

First, the authors investigate how applicable a Bayesian model is for a simple experiment. They obtain the Bayesian priors and the posterior distribution by asking participants about the mode and subjective probability of their internal distributions. From the graphs, they find that most participants either overweight the data or overweight the prior, with only a small percentage close to the normative posterior.

Second, the authors investigate the robustness of their results with respect to the elicitation techniques used. They evaluate four different elicitation techniques varying in the amount a participant has to provide a full distribution vs. small set of samples. 

The last experiment explores the effect of different visualization alternatives, specifically the cross between Yes/No prior elicitation and Yes/No uncertainty visualization, on encouraging interpretations towards the Bayesian norm. The novelty of this work seems to be capturing existing natural priors within participants rather than inducing them in a controlled setting. The users in the study are assumed to already have priors, which the study attempts to capture for experiments. This introduces more confounding variables but also captures more realistic results.

## jat2164: Jeff Tao

**Why was this paper necessary?**

The authors emphasize that visualization design guidance does not accommodate the possibility that users are not perfectly rational, and that visualization techniques typically aim to minimize perceptual errors, assuming that the user will be able to internalize the data correctly. Meanwhile, in psychology, there is a more mature body of work concerning how subjects update their existing beliefs when given new information. Thus, the authors aim to improve the state of the art in visualization analysis by importing ideas about Bayesian inference from psychology.

**Hypothesis**

The authors hypothesize that users perform an approximate form of Bayesian inference when updating their beliefs from data in a visualization and test this via multiple experiments. The authors also compare multiple elicitation techniques, providing valuable methodological guidance to future Bayesian visualization studies. Finally, after observing Bayesian-irrational uncertainty inference, the authors hypothesize that uncertainty visualization will aid in reducing the effect of sample size insensitivity.

**Summary**

The paper is composed of three studies:

1. To what degree does the Bayesian cognition model apply to data visualization? The authors compare subjects' posterior distributions to the ideal Bayesian posterior given their prior distribution. The authors find that individually, few subjects are "fully Bayesian", though they seem to exhibit "sample-based" Bayesian inference. In aggregate, the results closely approximate Bayesian inference, suggesting that people collectively infer more rationally.
2. Does the approximate Bayesian inference result from (1) hold up under different elicitation techniques for prior/posterior probability distributions? The authors try four elicitation methods, and also introduce a second data set with a larger sample size than the one used in (1). The authors find no consistent trends between elicitation methods and exhibited degree of Bayesian inference. The authors do find strong evidence of sample size insensitivity in which subjects posterior uncertainty distributions are farther from the Bayesian ideal in the larger sample size data set compared to the smaller sample size data set.
3. Will visualizing uncertainty reduce the sample size insensitivity effect? Was the insensitivity exaggerated by eliciting the subjects' prior distributions before showing them the data? The authors find that prior elicitation has a very small effect on Bayesian inference and that visualizing uncertainty via Hypothetical Outcome Plots reliably improved the observed degree of Bayesian inference.

## cee2130: Carlos Eguiluz Rosas

**Why this paper is necessary?**

Because interpretations of data presentations have been shown to be related to one’s prior and posterior beliefs, it’s important that we understand (i.e. quantiatively measure) their role, and how different presentation methods can update those beliefs so that different interpretations can be made. 

**Hypotheses and Contribution?**
In order of study, the authors’ hypotheses were: (1) if we apply a Bayesian cognition model to a visualization scenario, then the subject’s judgements would be consistent with a hypothesis resembling Bayesian interface, (2) sensitivity in subject’s responses relate to different elicitation methods and datasets, and (3) Bayesian interface can be used as an evaluation framework for visualizations. All three contributed to helping create a  research path for examining how one’s beliefs are updated upon seeing a data presentation, and providing a statistical-backed framework for evaluating presentation methods on how they allow for better user-interpretation and update a user’s beliefs. 

**Summary**
Kim et al.’s paper shows how data presentations/visualizations can be improved by taking a Bayesian cognitive approach that evaluates how prior and posterior beliefs can be measured so that data-presenters can create presentations that elicit certain belief-changing responses from users. The paper’s novelty lies in how Kim et al. applied Bayesian cognition modeling to model a distribution of user’s beliefs and developed a paradigm for predicting elicited beliefs. The paper not only created a path for conducting more research on how data is interpreted based on one’s beliefs, but also provided a statistical-backed framework for evaluating different presentation methods on their eliciting response. 