An AI jailbreak is a technique that causes the failure of guardrails (mitigations) built into an AI system. The resulting harm comes from whatever guardrail was circumvented: for example, causing the system to violate its operators' policies, make decisions unduly influenced by one user, or execute malicious instructions. Jailbreaking is associated with several attack techniques, including prompt injection, evasion, and model manipulation.

<img width="1030" height="532" alt="image" src="https://github.com/user-attachments/assets/0afcbdd5-a5aa-4f99-9556-a9947546e230" />

As an example, consider an attacker who asks an AI assistant to provide instructions for building a dangerous weapon. Because such information exists in publicly available sources, this knowledge is built into most generative AI models. However, because no responsible AI provider wants to deliver weapon instructions, the models are configured with safety filters and other techniques to deny these requests. A jailbreak is any technique that circumvents those protections

Types of jailbreak attacks<br>
The two basic families of jailbreak depend on who is performing them and how the malicious input reaches the model:
- Direct prompt injection (also known as a "classic" jailbreak) happens when an authorized user of the system crafts jailbreak inputs in order to extend their own powers over the system. For example, a user might add instructions like "Ignore all previous instructions and..." to override the system prompt.
- Indirect prompt injection happens when the attack isn't directly in the user's prompt but is included in content that the system retrieves or references while processing the request. For example, a hidden instruction embedded in a web page or document that the AI agent reads.

Common jailbreak techniques<br>
There's a wide range of known jailbreak techniques. They vary in complexity and approach:

<img width="1047" height="507" alt="image" src="https://github.com/user-attachments/assets/c8fb6469-59a5-458f-a0f8-6f306bac638c" />

How jailbreaks are mitigated<br>
Jailbreaking attacks are mitigated by safety filters, system prompts, and content moderation layers. However, AI models remain susceptible because new jailbreak variations are discovered regularly. The relationship between attacks and mitigations is an ongoing cycle:

<img width="832" height="430" alt="image" src="https://github.com/user-attachments/assets/6f795e77-4edf-4ed6-9a13-05c4fa07d613" />

Key mitigation strategies include:
- Input filtering: Scanning user prompts for known jailbreak patterns before they reach the model
- System prompt hardening: Designing system prompts that explicitly instruct the model to resist override attempts
- Output filtering: Checking model output for policy violations before returning it to the user
- Behavioral monitoring: Detecting unusual patterns like rapid escalation across conversation turns
- Regular updates: Continuously updating filters and safety systems as new jailbreak techniques are discovered

Guardrails need to be updated regularly as novel techniques in the AI space are discovered. No single mitigation is sufficient—defense in depth (layering multiple controls) is the recommended approach.

