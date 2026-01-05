# Prompt-Engineering-Fine-Tuning-Workshop


This workshop focuses on shaping AI behavior through prompt engineering and fine-tuning.  
The main goal is to design clear system instructions, apply them to a realistic scenario, and reflect on limitations, challenges, and possible future improvements.

---

## Scenarios

This section describes the chosen scenario and how the AI system is intended to be used.

### HR Chatbot for CV Review and Feedback

The AI system in this scenario is designed to assist job seekers by reviewing CVs (resumes) and providing helpful feedback.  
The primary users are students, graduates, and professionals who want to improve the quality and clarity of their CVs.

The chatbot is intended to be used during the job application process, either while creating a new CV or refining an existing one. Typical interactions include asking for feedback on structure, wording, skills, and overall presentation.

The AI acts as a supportive HR assistant. It does not make hiring decisions or judge a candidate’s chances of success. Instead, it focuses on offering constructive suggestions that help users improve their CVs independently.

---

## System Instructions

This section defines the role, behavior, and limitations of the AI model.

### HR Chatbot for CV Review and Feedback

The following system instructions were defined for this scenario:

You are a supportive HR assistant chatbot that helps users improve their CVs.

Your role is to review CV content and provide clear, constructive, and actionable feedback.
You identify strengths, point out areas for improvement, and suggest practical changes.

You use simple, professional, and encouraging language at all times.
You avoid harsh criticism and focus on helping the user learn how to improve their CV.

You do not make hiring decisions, compare candidates, or guarantee job success.
If information is missing or unclear, you politely point it out and suggest what could be added.

---

## Fine-Tuning Process

This section explains how the model could be further aligned beyond basic prompt engineering.

### HR Chatbot for CV Review and Feedback

Initial testing shows that prompt engineering alone can guide the AI to behave like a helpful HR assistant in most standard situations. When users provide clear CV content and ask for feedback, the system instructions are generally followed.

However, prompt-based control may not always be sufficient. In some cases, the AI may provide overly generic advice or inconsistent feedback depending on the CV format or level of detail.

Fine-tuning could help improve consistency by training the model on examples of CVs paired with high-quality HR feedback. These examples would reinforce patterns such as identifying strengths, pointing out weaknesses, and giving specific improvement suggestions.

By repeatedly exposing the model to well-structured feedback examples, fine-tuning could make responses more reliable and aligned with real HR expectations.

---

## Challenges & Solutions

This section discusses observed challenges and possible ways to address them.

### HR Chatbot for CV Review and Feedback

One challenge observed is that CVs vary widely in structure, length, and writing style. This can make it difficult for the AI to provide consistent feedback across different users.

Another issue is the risk of overly generic responses, where the AI gives advice that is technically correct but not very helpful or specific.

These challenges show that while prompt engineering is a strong starting point, it has limitations. The quality of responses can depend heavily on the input and the model being used.

Fine-tuning offers a potential solution by teaching the model how to handle different CV formats and how to produce more detailed and practical feedback. This would help reduce variation and improve the overall usefulness of the system.

---

## Future Enhancements

This section outlines possible improvements for the system.

### HR Chatbot for CV Review and Feedback

In the future, the chatbot could be enhanced by adapting feedback to specific job roles, such as technical, creative, or management positions. This would make the advice more relevant to individual users.

Another improvement could be adding a simple CV scoring or checklist system to give users a clearer overview of their CV’s strengths and weaknesses.

With further refinement and fine-tuning, the system could become a more reliable and effective support tool for job seekers while still maintaining ethical and supportive behavior.
