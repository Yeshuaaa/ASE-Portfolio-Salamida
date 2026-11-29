# Reflection from Part A: Concept Analysis

This page contains my answers to the Week 02–04 Concept Analysis, followed by a short reflection on what I learned.

**i. What is Agentic Software Engineering?**

Agentic Software Engineering is the practice of planning, building, testing, and maintaining software that uses AI agents. It also includes using AI agents as helpers while coding, such as tools that can read code, suggest fixes, and run tests with a developer's approval. It still follows the basic software engineering activities of specification, design, validation, and evolution (Sommerville, 2016), but it adds a new challenge: the software can make some decisions on its own.

**ii. How does an AI agent differ from a traditional software application?**

A traditional application follows fixed rules written by programmers, so the same input always gives the same output, like a calculator. An AI agent, on the other hand, observes its environment, decides what to do, and takes action to reach a goal (Russell & Norvig, 2021). It can plan several steps, use tools, and change its approach based on results. For example, a scheduling agent can check calendars, pick a time, and send invitations by itself. Because agents make choices, their behavior is harder to predict and test.

**iii. Why are Agile methods appropriate for developing agentic systems?**

Agentic systems are full of uncertainty, since we cannot fully know how an agent will act until we try it on real tasks. Scrum is built on transparency, inspection, and adaptation, and it works in short cycles called Sprints (Schwaber & Sutherland, 2020). This lets teams build a small feature, test it, get feedback, and improve it quickly. Version control tools like Git also help by recording every change to the code and prompts, so the team can compare versions and undo mistakes (Chacon & Straub, 2014).

**iv. What risks should developers consider when deploying autonomous AI agents?**

Developers should consider wrong or harmful actions, such as an agent confidently giving false information or deleting the wrong file. There are also security risks, like prompt injection, where hidden instructions trick the agent, and giving an agent more access than it needs. Other risks include leaking private data, unfair or biased results, and unclear responsibility when something goes wrong. The NIST AI Risk Management Framework reminds developers that AI should be valid, reliable, safe, secure, fair, and privacy-enhancing (National Institute of Standards and Technology [NIST], 2023).

**v. Why is human oversight important in AI-enabled applications?**

AI agents can make mistakes quickly and at a large scale, and they do not truly understand the effects of their actions. Human oversight means a person reviews or approves important actions, checks the results, and can stop the system when needed. It also keeps someone accountable. The Govern function of the NIST AI RMF stresses clear roles, policies, and responsibilities for managing AI risks (NIST, 2023). In short, AI should support human decisions, not fully replace them.

## What I Learned

Before this activity, I thought of AI mostly as a model that gives predictions. Now I understand that an AI *agent* goes further: it can plan, use tools, and take actions on its own. That makes it more useful, but also riskier. I realized that good software engineering habits, such as working in short Sprints, using Git for every change, and testing often, matter even more when the software can make its own decisions. The NIST AI Risk Management Framework also showed me that safety, privacy, and human oversight should be planned from the start, not added at the end.

## References

- Chacon, S., & Straub, B. (2014). *Pro Git* (2nd ed.). Apress. https://git-scm.com/book/en/v2
- National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (NIST AI 100-1). https://doi.org/10.6028/NIST.AI.100-1
- Russell, S., & Norvig, P. (2021). *Artificial intelligence: A modern approach* (4th ed.). Pearson.
- Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.
