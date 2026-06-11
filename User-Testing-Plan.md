### Welcome & Orientation
After greetings and thanking them for volunteering to test, let them know that they will be conducting a virtual behavioral interview. This should connect, given the student demographic.

### Setup
Make sure the application is immediately ready for use before testing.


- Confirm microphone permissions are enabled. (If headphones are used, a teammate should check that the AI agent can hear them first.)
- Start the interview app. (No need to upload resume; Template is provided)
- Make sure the app is sufficiently populated. (at least two saved previous sessions, so testers can evaluate session history; include a sample resume)

#### Feedback
Assign one teammate as the observer and note-taker. Examples of high-yield metrics to record:
* Setup: Does the tester know what to do?
* Transition periods (before/after interview): Can they intuit how to navigate around the app and its different tabs?
* Interview: Do they think the interview questions match the persona? Can they tell when they're supposed to speak or listen?
* End of interview: Do they know that the interview has ended?
* Report: Do they understand the value of the reports, as well as the session history?
* Final reaction: Would they want to use this app again?

### Feedback Mechanism
A teammate will take free-form notes as the testers interact with the app. The testers will also be able to submit bugs they encounter via the GitHub issues template as follows:

```
**Tester Context**
- First time user? (yes/no)
- Persona tested? (Tech Lead / Hiring manager)

**Evidence**
What did the tester do? (steps to reproduce)

**Expected Behavior**
What did the tester expect would happen?

**Possible Action**
Any recommendations to the team on how to fix it?

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Additional context**
Add any other context about the problem here.
```

The notes from the demo day are as follows:
- Seemed to understand implicitly when agent was speaking/listening
- Micro-feedback; being told that explicitly was a bit clunky
- Agent is prone to interruption. Could possibly be due to noisy environment but worth investigating
- Needed some prodding to get the agent to answer the next question. Make the agent take more initiative to lead the conversation while still balancing details from user input
- Be able to go back through questions; perhaps a list of questions to choose from
- Be able to copy-paste job description to tailor the interviewer. (company-specific)
- Sentiment: make it clearer; make it more fine-grained
- When user interrupts, model should stop. When silence, have model automatically start talking again (maybe some more professional but human-like interruptions)
- Have the model automatically end the call. (randomly select b/w after it says final words and after the user responds to that)
- While talking, have a real-time transcript

These have been organized and sorted into issues labeled by type and priority, which can be found in the Issues tab.


### Plan B
If testers get stuck, we will encourage them to continue pushing through it, but vocalize their thoughts for the note-taker and to help them articulate what issues they're having troubles with. After 1-2 minutes of unproductive time, a teammate should help.

### Reflection After Quarter
Overall, the user testing plan was essential for helping realize some of the gaps in our product. In order to address these concerns, we implemented interviews for multiple sectors, added LiteLLM for model flexibility, and created a functional resume parser.
