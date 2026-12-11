# Chapter 4 — Introduction to Artificial Intelligence

## Learning objectives

After studying this chapter, students should be able to:

- explain the broad meaning of artificial intelligence;
- distinguish artificial intelligence from machine learning;
- describe selected milestones in the development of AI;
- identify major areas and capabilities associated with AI;
- recognise applications of AI in science, engineering and society; and
- discuss limitations, ethical concerns and responsible use of AI.

## 4.1 From machine learning to artificial intelligence

The previous chapter introduced machine learning as a field in which algorithms use data or experience to improve performance on a task. Machine learning is an important part of modern artificial intelligence, but the two terms do not mean exactly the same thing.

Artificial intelligence is the broader field. It includes the study and development of computational systems that perform tasks associated with capabilities such as perception, language processing, reasoning, planning, learning and decision support.

Some AI systems use machine learning. Other systems may rely on explicitly represented knowledge, logical rules, search procedures or combinations of these approaches.

For example:

- A rule-based expert system may use a set of human-defined rules to support a diagnosis or technical decision.
- A machine-learning system may learn patterns from examples.
- A language-based AI system may process and generate human language.
- A robotics system may combine sensing, planning, control and learning.

## 4.2 Meaning of artificial intelligence

**Artificial intelligence (AI)** is a field of computer science concerned with designing computational systems that can perform tasks that typically require aspects of human intelligence.

These tasks may include:

- interpreting information from the environment;
- recognising patterns in images, sound or other signals;
- understanding or generating language;
- solving problems and reasoning with information;
- planning actions to achieve goals;
- learning from data or experience; and
- supporting decisions under defined conditions.

AI does not necessarily imply consciousness, emotions or human-like understanding. A system may perform a task effectively without possessing human experiences or intentions.

## 4.3 A brief historical overview

The development of AI has involved several waves of ideas and technologies.

### Early foundations

The foundations of AI emerged from developments in mathematics, logic, statistics, neuroscience and computing. Researchers explored whether aspects of reasoning and problem-solving could be represented computationally.

### Symbolic AI

Early AI research placed substantial emphasis on symbols, rules, logic and search. Systems were designed to solve problems by manipulating explicitly represented knowledge and applying defined procedures.

### Expert systems

Expert systems attempted to reproduce selected decision-making tasks by representing specialist knowledge as rules. They were applied in areas such as technical diagnosis and configuration.

### Data-driven methods and machine learning

As data availability and computational power increased, machine-learning approaches became increasingly important. These methods estimate patterns from examples rather than relying entirely on manually written rules.

### Deep learning and modern AI

Deep learning uses multi-layer neural network architectures to learn representations from data. Advances in computing, data and algorithms have supported progress in image analysis, speech processing, language technologies and other applications.

### Generative AI

Generative AI systems produce new content, such as text, images, audio or code, in response to input or prompts. These systems can be useful, but their outputs may contain errors and require verification.

This overview is selective. AI has developed through overlapping research directions rather than a single uninterrupted sequence.

## 4.4 Relationship between artificial intelligence, machine learning and deep learning

The terms AI, ML and deep learning are related, but they are not interchangeable.

- **Artificial intelligence** is the broad field concerned with computational systems that perform tasks associated with intelligent behaviour.
- **Machine learning** is an area within AI concerned with algorithms that learn from data or experience.
- **Deep learning** is a family of machine-learning methods based on neural networks with multiple layers.

A simplified conceptual relationship is:

$$
\text{Artificial Intelligence}
\supset
\text{Machine Learning}
\supset
\text{Deep Learning}
$$

This diagram expresses a broad conceptual inclusion. It does not mean that every AI system uses machine learning or that every machine-learning model uses deep learning.

## 4.5 Major areas of artificial intelligence

AI includes several areas that may be used separately or combined in a larger system.

### 4.5.1 Knowledge representation and reasoning

Knowledge representation concerns how information about objects, concepts, relationships and rules is organised so that a computer system can use it.

Reasoning methods use represented information to derive conclusions or support decisions. For example, a rule-based system may use engineering rules to identify whether a measured operating condition violates a specified constraint.

### 4.5.2 Search and problem-solving

Search algorithms explore possible states or solutions to find one that satisfies a goal or criterion. They are used in planning, scheduling, games and optimisation-related problems.

### 4.5.3 Machine learning

Machine learning develops models from data or experience. It includes supervised learning, unsupervised learning and reinforcement learning, which are introduced in the next chapter.

### 4.5.4 Natural language processing

Natural language processing (NLP) concerns computational processing of human language. Applications include text classification, translation, information extraction, summarisation and conversational systems.

### 4.5.5 Computer vision

Computer vision enables computational systems to analyse images and video. Applications include object detection, image classification, defect inspection and medical image analysis.

### 4.5.6 Speech processing

Speech technologies process spoken language. Tasks include speech recognition, speaker-related analysis and speech generation.

### 4.5.7 Robotics

Robotics combines sensing, computation, planning and physical action. AI methods may help robots interpret their surroundings, plan movements and adapt to changing conditions.

### 4.5.8 Planning and decision-making

Planning concerns selecting actions or sequences of actions to achieve a goal. Decision-making systems may evaluate alternatives under constraints and uncertainty.

## 4.6 Applications of AI in science and engineering

AI applications are found across many scientific and industrial settings.

| Area | Example application | Possible AI capability |
|---|---|---|
| Materials science | Assist in analysing relationships between composition, processing and material properties | Machine learning and data analysis |
| Semiconductor manufacturing | Identify patterns associated with defects in inspection data | Computer vision or machine learning |
| Electronics | Detect abnormal signals in circuit measurements | Pattern recognition |
| Nanoscience | Analyse microscopy images and classify structures | Computer vision |
| Environmental science | Analyse satellite images or sensor streams | Image analysis and prediction |
| Astronomy | Identify and classify objects in large image collections | Machine learning and computer vision |
| Robotics | Guide a robot performing a laboratory or manufacturing task | Perception, planning and control |

AI can assist scientific work, but scientific conclusions still require validation, suitable experimental design and domain expertise.

## 4.7 Artificial intelligence and human decision-making

AI systems can support human decision-making by processing information, identifying patterns and generating recommendations. The level of human involvement varies by application.

A useful distinction is:

- **Decision support:** the system provides information or recommendations for a human to consider.
- **Automated decision:** the system makes or executes a decision under predefined conditions.
- **Human oversight:** a person or authorised team reviews system behaviour, handles exceptions and remains accountable where required.

The appropriate level of automation depends on the application, the consequences of errors, legal requirements and the reliability of the system.

## 4.8 Benefits of artificial intelligence

Potential benefits include:

- processing large volumes of information;
- identifying patterns that may be difficult to detect manually;
- supporting repetitive or time-consuming tasks;
- assisting image, signal and language analysis;
- improving consistency in some well-defined workflows;
- supporting scientific exploration and hypothesis generation; and
- helping people compare alternatives and make informed decisions.

These benefits are potential rather than guaranteed. They depend on system design, data quality, evaluation and the context of use.

## 4.9 Limitations and challenges of AI

AI systems have important limitations.

### Data dependence

Many AI systems depend on data that are accurate, relevant and representative. Poor-quality or biased data can lead to poor results.

### Limited generalisation

A system developed for one environment may not perform reliably in a different environment. Changes in equipment, populations, materials or operating conditions can affect performance.

### Interpretability

Some AI systems are difficult to interpret. It may be challenging to explain why a particular output was produced.

### Errors and uncertainty

AI outputs can be incorrect, incomplete or misleading. A fluent or confident-looking response is not proof of accuracy.

### Privacy and security

AI applications may involve personal, confidential or sensitive information. Data must be collected, stored and processed under appropriate safeguards.

### Cost and resources

Developing and maintaining AI systems may require specialised skills, computing resources, infrastructure and ongoing monitoring.

### Accountability

Organisations must decide who is responsible for checking, approving and acting on AI-generated outputs, particularly in high-impact applications.

## 4.10 Responsible and ethical use of AI

Responsible AI involves designing, evaluating and using AI systems in ways that respect people, safety, rights and relevant rules.

Important considerations include:

1. **Fairness:** examine whether system performance or decisions disadvantage particular groups or cases.
2. **Transparency:** communicate when AI is used and provide appropriate information about its role and limitations.
3. **Privacy:** protect personal and confidential information.
4. **Reliability and safety:** test systems under relevant conditions and monitor their performance.
5. **Human oversight:** ensure that people can review important outputs and intervene when necessary.
6. **Accountability:** define responsibility for system development, deployment and use.
7. **Security:** protect systems and data from unauthorised access or manipulation.

In scientific education, AI-generated explanations, references, calculations and code should be checked. Students should understand the work they submit and follow institutional rules concerning permitted AI assistance.

## 4.11 AI in scientific research: an illustrative workflow

Consider a project that uses microscopy images to study the morphology of nanomaterials.

1. Researchers collect images under documented experimental conditions.
2. Image-quality checks are performed.
3. Relevant regions or structures are identified.
4. An image-analysis or machine-learning system may assist with segmentation or classification.
5. Researchers compare system outputs with suitable reference annotations or measurements.
6. Results are interpreted using materials-science knowledge.
7. Limitations and uncertainty are reported.

The AI system supports the workflow; it does not replace experimental validation or scientific judgement.

## 4.12 Chapter summary

Artificial intelligence is a broad field concerned with computational systems that perform tasks associated with aspects of intelligent behaviour, such as perception, reasoning, language processing, planning and learning. Machine learning is an important area within AI, and deep learning is a family of machine-learning methods based on multi-layer neural networks.

AI includes symbolic reasoning, search, machine learning, natural language processing, computer vision, speech processing, robotics and planning. Applications span science, engineering and many other fields. AI can support analysis and decision-making, but it also raises challenges involving data quality, bias, reliability, privacy, interpretability, security and accountability. Responsible use requires evaluation, transparency appropriate to the context and human oversight.

## Review questions

1. Define artificial intelligence.
2. Why is AI broader than machine learning?
3. Distinguish AI, machine learning and deep learning.
4. What is symbolic AI? Give one example of a rule-based system.
5. Explain any four major areas of AI.
6. Give three examples of AI applications in science or engineering.
7. State four potential benefits and four limitations of AI.
8. Why should AI-generated scientific information be verified?
9. Explain the importance of fairness, privacy and human oversight.
10. Does an AI system necessarily possess consciousness or human-like understanding? Explain.

## Practical and discussion activities

1. Identify an AI application in nanoscience, electronics or materials science. Describe the input, output and intended purpose.
2. Compare a rule-based inspection system with a machine-learning inspection system.
3. Discuss the risks of using an AI-generated explanation or code without verification.
4. For a hypothetical AI system used in laboratory image analysis, prepare a short checklist covering data quality, validation, privacy and human review.
