# Lê Trương Uyển Nhi

**Computer Engineering student at the University of Danang – University of Science and Technology**  
AI Engineering Intern at MekongAI · Đà Nẵng, Vietnam

I build computer vision models for small devices and study how AI systems use documents and tools. I like tracing errors back to their source, whether that’s a cropped character on a license plate or a missing table in a retrieved document.

## Current work at MekongAI

I work on **Retrieval-Augmented Generation (RAG)** and **Agentic Backend**. I trace how a system gets from a user request to an answer and check which steps support the result.

- **RAG** — I follow PDF and DOCX content through parsing, chunking, indexing and retrieval. I check whether a retrieved passage preserves the original table structure, reading order and source references.
- **Agentic Backend** — I trace how the agent orchestrator builds context, selects tools and uses their results to decide what to do next. I also examine when it pauses for human input and how it resumes after a decision.

## Selected projects

### MeKong-Assistant · Agentic Backend

I test how an AI assistant handles a task when the user provides a goal but no reference answer. I compare the assistant’s final response with its tool calls and their results to check which steps it completed and where it needed human input.

*Private repository* · Agent orchestration, tool use and human review

### mekongai-template · Retrieval-Augmented Generation (RAG)

I investigate why a document assistant might miss an answer that appears in the source file. For example, when the answer is in a table, I check whether the parser kept the row labels with their values and whether retrieval returned the right passage and source reference.

*Private fork* · PDF and DOCX processing, Qdrant and retrieval evaluation

### [VietLPR](https://github.com/nhi2h4ever/VietLPR_v2) · Vietnamese license plate recognition

I worked on two lightweight networks for reading Vietnamese license plates. TinyDBNet locates lines of text, then TinyCRNN reads the characters in each crop. Splitting the task lets us check whether a reading error started with the crop or the recognizer.

[Model definitions](https://github.com/nhi2h4ever/VietLPR_v2/blob/main/vietlpr/models.py) · [Inference pipeline](https://github.com/nhi2h4ever/VietLPR_v2/blob/main/vietlpr/infer.py) · [Synthetic data generator](https://github.com/nhi2h4ever/VietLPR_v2/blob/main/vietlpr/synth_data.py)

### [Edge AI Challenge 2026](https://github.com/nhi2h4ever/Edge-AI) · Traffic signs on ESP32-S3

I worked on a classifier for **10 traffic sign classes** under a 200,000-parameter limit. Our notebook explores knowledge distillation, where a larger model teaches a smaller CNN. The student model uses **150,954 parameters** and takes 32 × 32 RGB images.

[Training and export notebook](https://github.com/nhi2h4ever/Edge-AI/blob/main/chung_k%E1%BA%BFt_EdgeAIArchitecture.ipynb) · **Top 4** in the qualifying round

### [Student FAQ Router](https://github.com/nhi2h4ever/NLP-AI-assistant) · Vietnamese NLP

Our team built a tool that routes student questions to the right university office. It classifies seven topics and flags uncertain cases for staff review. On **446 test questions**, version 1 scored **0.946 macro-F1** for topic classification and **95.3% accuracy** for office routing.

[Model comparison](https://github.com/nhi2h4ever/NLP-AI-assistant/blob/main/reports/v1/so_sanh_mo_hinh.csv) · [Test results](https://github.com/nhi2h4ever/NLP-AI-assistant/blob/main/reports/v1/danh_gia_test.csv) · [Routing logic](https://github.com/nhi2h4ever/NLP-AI-assistant/blob/main/router.py)

### [Surface crack detection](https://github.com/nhi2h4ever/crack_detection_pioneer) · Wall-climbing robot

I worked on the vision system for a robot that inspects walls. Our team explored YOLO and NanoDet for detecting cracks in a camera feed on Raspberry Pi.

[Demo video](https://github.com/nhi2h4ever/crack_detection_pioneer/blob/main/demo/video_demo.mp4) · [Raspberry Pi code](https://github.com/nhi2h4ever/crack_detection_pioneer/tree/main/for_raspberry) · **Second Prize**, Pioneer Go Up 2025

## More work

- **Smart Campus 2025** — Our team combined QR scanning, camera-based book recognition and a document assistant in a self-service library prototype.
- **[Tremor-compensating spoon](https://github.com/nhi2h4ever/parkinsonSpoon)** — I worked on PCB layout and motor control for a prototype using an inertial sensor and PID feedback.

**Research recognition** · Second Prize, Student Scientific Research Conference, 2025–2026  
**Tools** · Python, C++, PyTorch, OpenCV, scikit-learn, Streamlit, Qdrant

<sub>VietLPR, surface crack detection and the spoon prototype are team projects. The linked forks credit the original repositories.</sub>
