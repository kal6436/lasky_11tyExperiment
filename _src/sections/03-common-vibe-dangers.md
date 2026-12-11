---
title: 3. Common Vibe Dangers
order: 3
---
| Danger |	What it means |	Why it matters |
| :----------- | :----------- | :----------- |
| **Missing authentication** |	The app doesn’t properly check who a user is |	Strangers can reach areas meant for logged-in users |
|**Weak access control**	|The app doesn’t check what each user is allowed to see or do	|One customer might see another customer’s data|
|**Secrets in the code**	|Passwords or access keys are written directly into the source	|Anyone who sees the code can use them|
|**Insecure use of outside services**|	The app connects to other services (APIs) unsafely|	Data can leak or be manipulated in transit|
|**Risky dependencies**	|The AI pulls in third-party packages you never reviewed	|You inherit whatever flaws those packages have|
|**Legacy exploits**| AI models are trained on old code practices re-introducing classic vulnerabilities |Attackers already know how to bypass these vulnerabilities|
|**AI hallucinations**| AIs are prone to generating non-existent dependencies| Attackers know to look out for these fake packages that less knowledgable coders wouldn't catch|

<a class="shoutout" href="https://www.ibm.com/think/insights/vibe-coding-security-risks"><i class="fa-solid fa-star"></i> Dave Bergmann at IBM dives into why security problems in AI-written code are not expected even when you know the security basics explaining why these new code insecurities need to be addressed</a>