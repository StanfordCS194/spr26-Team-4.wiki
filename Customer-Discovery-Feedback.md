## Target Audience
To determine our target audience, we identified who would benefit most from our project, which is designed to simulate real behavioral interviews through AI agents. Our primary audience are those preparing for job interviews, particularly college students and those newer to the job market. Since all of us team members are in college, we are part of the primary target demographic and understand them well. For our secondary audience, we considered hiring coaches and managers, who sit on the other side of the interview and may want to improve their lines of questioning as well as guide the AI itself to produce more accurate depictions of real behavioral interviews.

Therefore, we interacted with four people: two are college-aged sophomores at Stanford preparing to interview for jobs next summer, one is a college-aged freshman at Harvey Mudd who is less pressured about jobs than the sophomores but still eager and the other is a Senior Tech Advisor/Manager at FedEx, a Fortune 500 company, who has administered several behavioral interviews before.

## Prototype
Our prototype is a web application available [here](https://spr26-team-4.vercel.app/). It uses Vapi.ai's API for voice synthesis and an LLM for prompting, built to transcribe the user's microphone input as text to be processed by Vapi.ai, which then outputs a text response leveraging foundation models to provide feedback. We tracked passive data (call duration, response latency) and objective AI-generated scores (Clarity/Confidence), as well as the AI summary of the performance. We also asked the user whether the interview felt short, whether they felt it reflected their actual performance, and other feedback to better incorporate their experiences into improving our product.

## Data Collected

| Participant | Role | Duration | Feel Short? | Feels Reflective? | AI Clarity | AI Confidence | Other Feedback |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User A** | Stanford Student | tba | tba | tba | tba | tba | tba |
| **User B** | Stanford Student | tba | tba | tba | tba | tba | tba |
| **User C** | Harvey Mudd Student | 276s | Yes, a little short | Yes (good feedback about how to better frame accomplishments) | 7/10 | 7/10 | Was particularly helpful for understanding the intricacies of a behavioral interview, which I didn't have much experience with. Interview tone still sounds "AI." |
| **User D** | FedEx Manager | 396s | No, timing is just right | Yes (accurate feedback about not going into enough technical detail)| 4/10 | 3/10 | Good product; micro-feedback is good, but needs more specific improvements/judgment (e.g. feedback on tone); consult SMART framework |