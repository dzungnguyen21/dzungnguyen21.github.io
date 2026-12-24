+++
title = "Curriculum Vitae"
template = "cv.html"
+++

## Research interests

- **Vision-language-action (VLA) models** for robotic manipulation and embodied AI.
- **Robot learning** — diffusion policy, flow matching, energy-based models.
- **Trustworthy vision-language models** for medical applications.
- **Hallucination mitigation** in large vision-language models (LVLMs).

## Education

**B.Eng. in Artificial Intelligence** — University of Engineering and Technology, Vietnam National University, Hanoi — *2022–2026*
- CPA: 3.37/4.00
- Bachelor thesis score: 9.5/10 — Best Thesis Award

## Publications

1. **Does This Object Exist? Object-Presence Verification for Hallucination Mitigation in LVLMs** — *Under review, 2026*
   - First author. Submitted to Applied Intelligence (Springer); currently under review.
   - Proposed an object-presence verification method for hallucination mitigation in large vision-language models.

## Experience

### Junior Machine Learning Scientist — VinRobotics — *07/2026 – Present*
- Fine-tuned VLN and VLA models for robot navigation with LoRA, DoRA and reinforcement learning.
- Trained segmentation and detection models for robot perception (use cases: cell pin, CNC, air leak, kitting).
- Optimized models with ONNX and TensorRT and deployed them on NVIDIA Jetson Orin edge devices.
- Built manipulation pipelines combining model-based control and VLA policies.
- *Tech stack:* Linux, ROS2, PyTorch, Hugging Face, TensorRT, ONNX, MuJoCo, Habitat-GS.

### Research Assistant — MAIL Lab, VinUniversity — *12/2025 – Present*

**Vision-Language-Action Models for Robotic Manipulation**
- Researching VLA policies that link visual perception, language instructions and robot actions for manipulation and embodied AI.
- Investigating diffusion policy, flow matching and energy-based models for robot action generation.
- Evaluating generalization, instruction following and manipulation performance on simulation benchmarks.
- *Tech stack:* Python, PyTorch, Transformers, VLA models, robot learning, simulation benchmarks.

**Trustworthy Vision-Language Models for Medical Applications**
- Developing a method to decide when a medical VLM's answer should be trusted, rejected or re-verified.
- Analyzing latent-space (hidden-state) representations of LLaVA, Qwen-VL and InstructBLIP to detect unreliable outputs.
- *Tech stack:* Python, PyTorch, Hugging Face Transformers, LLaVA, Qwen-VL, InstructBLIP.

### AI Engineer Talent Program — VINBIGDATA — *7/2025 – 12/2025*
Selected among the top 6.5% of applicants to the AI Engineer Talent Program.

**Deep Learning for Brain Aneurysm Detection**
- Built a 3D deep learning system for automated brain aneurysm detection from 3D scans.
- Benchmarked 3D CNNs and Vision Transformers, enhanced with attention modules (CBAM, SE) and hybrid pipelines.
- Achieved 0.882 AUC with EfficientNet-3D, supporting faster diagnosis and fewer human errors.
- *Tech stack:* Python, PyTorch, 3D CNNs, Transformers, EfficientNet-3D, ensemble models.

**NLP for Mathematics Misconception Mapping**
- Developed an NLP system to identify and classify mathematical misconceptions from students' explanations.
- Fine-tuned DeBERTa-v3 and Gemma-2-9B-IT with progressive unfreezing and class-weighted optimization.
- Built a weighted ensemble of top models reaching MAP@3 of 0.953.
- *Tech stack:* Python, PyTorch, Transformers, DeBERTa, Gemma, ensemble methods.

### Research Assistant — Avitech Lab, UET, VNU — *1/2025 – 7/2025*

**Federated Learning for Medical Imaging**
- Built a federated learning system to train MRI models collaboratively without sharing patient data.
- Implemented a Flask server and secure client communication (WireGuard VPN / Ngrok).
- Evaluated FedAvg vs. FedProx; FedProx improved non-IID accuracy by +13.8%.
- Trained a CNN for brain tumor MRI classification, reaching 98% accuracy.
- *Tech stack:* Python, PyTorch, MONAI, federated learning, FedAvg/FedProx, Flask, VPN, Ngrok, CNN, BIDS MRI.

## Projects

### Platonic Goal-Conditioned Reinforcement Learning for VLA Models — *Ongoing*
- Combining Platonic representation learning (JEPA with a frozen visual anchor, trained on largely unpaired data) with SimpleVLA-RL to improve VLA policies under sparse rewards.
- Using a goal-conditioned latent (visual, language-goal and proprioceptive) for policy conditioning and potential-based reward shaping.
- Planning evaluation on LIBERO and RoboTwin 2.0: success rate, sample efficiency and generalization to unseen objects and spatial relations.
- *Tech stack:* Python, PyTorch, OpenVLA-OFT, veRL, GRPO, JEPA, LIBERO, RoboTwin.

### Kinematics-Aware Diffusion Policy for VLA Manipulation — *Ongoing*
- Integrating robot kinematics and inverse kinematics (IK) into diffusion-policy action generation for physically feasible, precise manipulation.
- *Tech stack:* Python, PyTorch, Diffusion Policy, Inverse Kinematics, MuJoCo.

### Reinforcement Learning for Multi-Agent Battle Simulation — group project
- Trained Deep Q-Network (DQN) agents in a MAgent2 multi-agent battle simulation.
- Used replay memory and target networks to stabilize training, reaching a 100% win rate against random and pretrained baselines.
- *Tech stack:* Python, TensorFlow, PyTorch, MAgent, NumPy, Matplotlib.

### RAG Chatbot for Institutional Q&A — group project
- Built a RAG chatbot answering domain-specific questions over large, heterogeneous institutional documents.
- Combined Elasticsearch retrieval with LLM generation, adding relevance grading and web-search fallback.
- *Tech stack:* Python, Flask, Elasticsearch, LangChain, React, Docker.

## Skills

- **Languages & frameworks:** Python, PyTorch, TensorFlow, Linux, ROS2, Flask, JavaScript/HTML/CSS, React
- **AI/ML:** vision-language(-action) models, robot learning, diffusion policy, reinforcement learning, LLMs, NLP, computer vision, federated learning
- **Tools & infra:** Docker, TensorRT, ONNX, NVIDIA Jetson, MuJoCo, Habitat-GS, Elasticsearch, LangChain, MONAI, OpenCV, Git

## Contact

- Email: [tanguyendung2109@gmail.com](mailto:tanguyendung2109@gmail.com)
- GitHub: [dzungnguyen21](https://github.com/dzungnguyen21)
- LinkedIn: [linkedin.com/in/yourusername](https://www.linkedin.com/in/yourusername)
- Phone: +84 39 225 6885
