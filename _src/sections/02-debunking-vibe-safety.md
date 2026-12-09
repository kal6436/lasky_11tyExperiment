---
title: Debunking Vibe Safety
order: 2
---
Vibe coded websites can look as professionally coded as expensive regularly maintained websites, but most vibe coders only focus on the appearance of the website with their prompts therefore their sites are full of hidden vulnerabilities. 
The AI is only optimizing the specific thing you asked for, such as a login page, a booking form, or a dashboard. Unless you also ask for security, protections like proper identity checks and access rules may be missing, and nothing within your code editor or browser will tell you, hey this software is dangerous to launch. 
Security researchers describe AI-written code as a rough draft that needs professional review or, at the very least, thorough testing before real people rely on it [Kaspersky 2026]. As AI-generated code becomes a larger portion of real codebases to the point that 22% of merged code on GitHub is AI-generated [DX report], the overall number of vulnerabilities is rising due to the new speed at which software can be pumped out with AI. For one studied repository their security findings jumped to over 10,000 new security risks per month after they introduced AI assistants into their development team spanning every category of risk an application can face, open-source dependencies, insecure coding patterns, exposed secrets, and cloud misconfigurations. [apiiro]

 While the rate of common vulnerabilities is skyrocketing, there are also new kinds of problems too. Attackers have started attempting to infect AI reliant open-source files, embedding malicious instructions in the form of hidden Unicode characters that are nearly impossible for a human to detect. Once the infected file is accepted into the project all code generated after will introduce more vulnerabilities in attempt to create a “backdoor” for the attacker to later exploit [ibm]. 

Veracode has a strong report on the rate of security risks after prompting 100+ AI models to write code. Their evaluation concluded 45% of the code samples failed security tests and introduced security vulnerabilities into the code. Java code was often the language that failed the most at a rate of 72% following by C# at 45%, Javascript at 43%, and Python at 38%. They noted that even though LLMs are getting better at writing functional or syntactically correct code, they were not getting better at writing secure code. This lack of improvement remained stagnant even when changing to larger sized models or more sophisticated prompting modes. “Smarter” AIs did not lead to safer more secure code. [Veracode] 

<!-- insert img here -->
<!-- fix citations -->

<a href="https://www.databricks.com/blog/passing-security-vibe-check-dangers-vibe-coding">Shout-out to the Databricks team for sharing real examples from their own team, showcasing how vibe coding creates serious vulnerabilities, and paring them with prompt practices that help secure your projects.</a>

<a href="https://www.ibm.com/think/insights/vibe-coding-security-risks">Dave Bergmann at IBM dives into why security problems in AI-written code are not expected even when you know the security basics explaining why these new code insecurities need to be addressed</a>