Welcome to the Ala_gradu_repo wiki!

The pipeline for this Gradu has been created under the name of **_Ala_blink_** and it seems to be working well, however, there are some issues within the script that need to be handled, for example:
1.  the current script cannot handle different types of datasets, it can only handle the datasets which are rather clean, meaning that there is no need for defining the channel locations, referencing and initial filtration. [Posible solution: To make the script/pipeline more capable and functional, other functions such as _CTAP_load_chanlocs_, _CTAP_reref_data_ should be added to the script.  
2. Based on the results, apparently, the blink rejection is not working: the ERP after is the same as before, the blink signal is still part of the EEG. [possible solution: the pipeline parameters can be massaged, or other data need to be obtained and tested, in either case, the blink signal should be removed.

**Questions**--> * Do we need to filter the data before feeding it to _CTAP_blink2event_? if yes, why and what type of filter should be used, do we have a CTAP function intended for that?



At this stage of the project, the methods part of your gradu needs to be studied. First in the blink detection/correction pipe, calculating a time-domain feature that can be used to classify/label blinks in time domain. This step needs to be understood, by examining the code and describing it in plain language and math notation (Toivanen et al will of course help with this, but our code is not guaranteed to be exactly like theirs). The key question here is: does the CTAP version work well enough, or can it be improved? This implies two tasks (to start):
What is the state of the art in this kind of method? Toivanen and follow up papers that cite it could be a good starting point. 
Can Ala actually propose an improvement here? It might be that this line of inquiry Involves methods with complex calculus, mathematics, probability, etc. 

[for this step Toivanen paper together with some other related papers such as:
* EEG signal processing Model for Eye Blink Detection (Zavala et al.,)
* Eye Movement Analysis for Activity Recognition Using EEG (Bulling et al.,)
* Eye-blink artifact detection in the EEG (Babusiak et al.,)
* Data mining process for identification of non-spontaneous saccadic movements in clinical EOG (Becerra-Garcia et al.,)
* Automatic Identification of eye movements using the largest lyapunov exponent (Korda et al.,)
* Automated protocol for evaluation of electromagnetic component separation (APECS): Application of a framework for evaluating statistical methods of blink extraction from multichannel EEG (Frank et al.,)
* Correction of blink artifacts using independent component analysis and empirical mode decomposition (Lindsen et al.,)
* Analysing EOG Signal Features for the Discrimination of Eye Movements with Wearable Devices (Vidal et al.,)


Another important task is to understand and sketch out the whole blink pipe, which has these steps:

  1. Derive time-domain feature F
  2. Do time-domain classification of F = blink V not-blink
  3. Use the (empirical mode decomposition) EMD technique to obtain blink IC
  4. Compare data-derived ICs to blink IC. This step has 2 alternatives:
     * take the 1 most-similar IC
     * check each IC, in turn, to see how its removal affects the blink ERP (attached in email as resultant figures) 
  5. Correct the detected blink ICs. This step has 2 alternatives:
     * remove the blink IC
     * filter the blink IC

**So the possible Agenda for our bi-weekly meeting, Monday 9th of November would be:**
 1. Discussing the findings extracted from the papers above.
 2. Discussing the resultant figures and how to read them properly, what are the key features and benchmarks.
 3. discussing how to address the current issue(s) in the pipe, if other functions e.g. CTAP_load_chanlocs & CTAP_reref_data must be added? and/or if other dataset(s) need to be obtained?
 4. Discussing the main reason behind the chanlocs and reref functions? in other words, Why do we need to define channel locations and why do we need a reference? (my current answers to these questions are probably not so correct. I also try to have a recap on EEG signal and its characteristics by Monday)
 5. Do we need a filter **before** we feed the EEG signal into blink2event function? or only we need a filter **after** executing blink2event function?
 6. A brief report on my understanding of the second task will be given and most probably there will be questions regarding the steps and alternatives mentioned above. (second task = understanding and sketching out the whole blink pipe)


