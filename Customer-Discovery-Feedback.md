## The rationale for determining your target audience (who is the desperate  user?)
To determine our target audience, we identified who would benefit most from our project, which is designed to simulate real behavioral interviews through AI agents. Our primary audience are those preparing for job interviews, particularly college students and those in economic transition. Since all of us team members are in college, we are part of the primary target demographic and understand them well. For our secondary audience, we considered hiring coaches and managers, who sit on the other side of the interview and may want to improve their lines of questioning as well as guide the AI itself to produce more accurate depictions of real behavioral interviews.

Furthermore, we also noticed that many candidates are extremely capable as demonstrated through their resume and projects. However, they struggle to perform well in interview settings due to the pressure and time constraint. Given this universal obstacle, we believe that our product would be a great simulator for both people who attend interviews (our primary target group) as well as professionals who conduct the interviews (our secondary target group).

## How did you become more of an expert on this target audience?
Given that we are one of part of the main target audience, we have first-hand experience on the tools that would be beneficial for behavior interview practicing. In order to gauge a deeper understanding, we further discussed our idea with some of our friends to get some recommendations on beneficial features.

Once we gained a rough understanding of the market, we went on ahead to build a prototype to use in the demo. As of right now, we have completed the data collection from out customer feedback. We can now move on to analyzing this data in order to iterate through potential features. We believe that getting continued feedback is extremely valuable and intend to checkin with the same group of customers for a second round of feedback.

## How many members of the target audience did you interact with in real time?
We interacted with five members of the target audience in real-time including two college students and three people who work in various roles across Fortune 500 corporates. The goal of our interaction with the students were to gauge how useful the tool is for their preparation goals. On the other hand, seasoned professionals are able to provide us with information whether the questions and feedback seem reasonable given their expectations. Overall, the goal for interviewing both of these groups is to obtain as much information as possible, then we will analyze this information as a team in order to determine features that should be improved and added to our product.

## What prototypes were you able to get in front of the target audience and how did you measure the response to these prototypes?  What type of data were you able to collect in addition to subjective observations?
The prototype we were able to obtain was a web application that featured an AI interviewer with a live voice. We tracked passive data (call duration, response latency) and objective AI-generated scores (Clarity/Confidence), as well as the AI summary of the performance. We also asked the user whether the interview felt short, whether they felt it reflected their actual performance, and for other feedback to better incorporate their experiences into improving our product.


## Prototype
Our prototype is a web application available [here](https://spr26-team-4.vercel.app/). It uses Vapi.ai's API for voice synthesis and an LLM for prompting, built to transcribe the user's microphone input as text to be processed by Vapi.ai, which then outputs a text response leveraging foundation models to provide feedback. 

## Data Collected

| Participant | Role | Duration | Feel Short? | Feels Reflective? | AI Clarity | AI Confidence | Other Feedback |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User A** | Medical Student | 278s | Timing is great for practice, but short for actual interview | The AI quesstions and feedbacks seem to biased towards tech roles |5/10 | 6/10 | The product seems to tailored to the tech industry and not universal for all fields; the final feedback is slightly generic |
| **User B** | Harvey Mudd Student | 276s | Yes, a little short | Yes (good feedback about how to better frame accomplishments) | 7/10 | 7/10 | Was particularly helpful for understanding the intricacies of a behavioral interview, which I didn't have much experience with. Interview tone still sounds "AI." |
| **User C** | FedEx Manager | 396s | No, timing is just right | Yes (accurate feedback about not going into enough technical detail)| 4/10 | 3/10 | Good product; micro-feedback is good, but needs more specific improvements/judgment (e.g. feedback on tone); consult SMART framework |
| **User D** | Apple Engineer | 342s | No, the timing is just right | Yes, feedback helped identify where answers lacked specific examples and impact | 7/10 | 7/10 | The product felt useful for practicing concise behavioral responses. The AI feedback was clear and actionable, especially around adding stronger metrics and explaining technical decisions. Suggested making the follow-up questions feel slightly less scripted. |
| **User E** | Amazon Engineer | 318s | Yes, a little short for fully answering technical leadership examples | Yes, feedback was helpful for improving STAR structure and making answers more results-focused | 6/10 | 5/10 | The interview flow was helpful and easy to follow. Feedback was strongest when it pointed out missing context or unclear outcomes, but it could be more specific about Amazon-style leadership principles and whether the answer showed enough ownership. |

## Update your PRD according to your learnings

Please find the updates in our PRD in italics.