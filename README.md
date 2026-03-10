 
Figure X: LLM-integrated NAO tutoring system architecture and interaction flow.





3.2 Behaviour Layer Architecture in Choregraphe
Following established practices for NAO programming, the system will utilise Choregraphe's Timeline boxes with multiple behaviour layers to enable parallel task execution. The proposed layer architecture includes:
Layer 1 - Core Conversation Management: This layer will handle the primary interaction loop, triggering speech recognition, processing recognised input, and coordinating responses. It will use Python script boxes to call LLM APIs and manage 
