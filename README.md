# Awesome Prompt Optimization ✨

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated collection of resources for prompt engineering, optimization, and automatic prompt generation across text, image, video, and multimodal AI systems.

Prompt optimization is the systematic process of improving prompts to achieve better AI model performance, consistency, and safety. This collection covers everything from manual techniques and best practices to cutting-edge automated optimization frameworks, evaluation tools, and research papers.

## Contents

- [Manual Prompt Engineering](#manual-prompt-engineering)
- [Automatic Prompt Optimization](#automatic-prompt-optimization)  
- [Multimodal Prompting](#multimodal-prompting)
- [Tools and Frameworks](#tools-and-frameworks)
- [Research Papers](#research-papers)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Educational Resources](#educational-resources)
- [Contributing](#contributing)

## Manual Prompt Engineering

### Best Practices and Techniques

- **[Prompt Engineering Guide](https://www.promptingguide.ai/)** - Comprehensive guide covering all major techniques including chain-of-thought, few-shot learning, and advanced applications with research backing
- **[Learn Prompting](https://learnprompting.org/docs/introduction)** - Most comprehensive free guide cited by Google, Microsoft, and Wikipedia with 3M+ learners across 13 languages
- **[OpenAI Prompt Engineering Best Practices](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)** - Official OpenAI documentation covering fundamental techniques and model-specific guidance
- **[Lakera's Ultimate Guide (2025)](https://www.lakera.ai/blog/prompt-engineering-guide)** - Latest techniques including adversarial prompting and security considerations with hands-on examples
- **[Microsoft Azure OpenAI Prompting](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/prompt-engineering)** - Technical guide for production implementation with system vs user messages and construction patterns

### Chain-of-Thought and Reasoning

- **[Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903)** - Foundational paper by Google Research showing how intermediate reasoning steps dramatically improve performance
- **[Zero-Shot Chain-of-Thought](https://arxiv.org/abs/2205.11916)** - Adding "Let's think step by step" enables zero-shot reasoning without examples  
- **[Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)** - Advanced technique addressing calculation errors by dividing tasks into subtasks before execution

### Domain-Specific Optimization

- **[IBM Prompt Engineering Guide](https://www.ibm.com/think/prompt-engineering)** - Enterprise-focused guide with business applications and GitHub repository with practical examples
- **[Google Cloud Vertex AI Strategies](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-design-strategies)** - Production considerations, avoiding pitfalls, and safety guidelines

### Interactive Learning

- **[Gandalf (Lakera)](https://gandalf.lakera.ai/)** - Interactive red teaming game for learning adversarial prompting and security testing techniques
- **[OpenAI Prompt Optimization Cookbook](https://cookbook.openai.com/examples/gpt-5/prompt-optimization-cookbook)** - Hands-on examples with before/after comparisons using optimization tools

## Automatic Prompt Optimization

### Frameworks and Libraries

- **[DSPy](https://github.com/stanfordnlp/dspy)** - Stanford's declarative framework for programming language models with automatic optimization (20k+ stars)
- **[Automatic Prompt Engineer (APE)](https://github.com/keirp/automatic_prompt_engineer)** - Treats instructions as programs optimized through LLM-proposed candidates with up to 25% improvement on benchmarks
- **[EvoPrompt](https://github.com/microsoft/EvoPrompt)** - Microsoft's evolutionary algorithm approach connecting LLMs with genetic optimization for discrete prompt optimization
- **[RLPrompt](https://github.com/mingkaid/rl-prompt)** - Reinforcement learning framework formulating prompt optimization as RL problem with policy networks

### Advanced Optimization Methods

- **[GeneticPromptLab](https://github.com/AmanPriyanshu/GeneticPromptLab)** - Python library using genetic algorithms with Sentence Transformers and k-means clustering
- **[PromptAgent](https://github.com/XinyuanWangCS/PromptAgent)** - Monte Carlo Tree Search approach for expert-level prompt optimization using strategic planning
- **[Promptomatix (Salesforce)](https://github.com/SalesforceAIResearch/promptomatix)** - AI-driven framework with DSPy integration and real-time human feedback

### Meta-Prompting and Instruction Optimization

- **[GEPA (Genetic-Pareto) Research](https://arxiv.org/abs/2507.19457)** - Outperforms GRPO by 10% average using 35x fewer rollouts than traditional RL approaches
- **[AutoPrompt](https://github.com/Eladlev/AutoPrompt)** - Intent-based prompt calibration framework for production moderation and classification tasks

## Multimodal Prompting

### Text-to-Image Optimization

- **[Comprehensive Text-to-Image Guide](https://letsenhance.io/blog/article/ai-text-prompt-guide/)** - Cross-platform strategies for DALL-E, Midjourney, and Stable Diffusion with structured templates
- **[Style Transfer Methodology](https://jaredzimmerman.medium.com/narrative-style-creation-transfer-with-llms-text-to-image-generative-ai-systems-646a79901e5b)** - Separating style and content prompts for consistent aesthetic control
- **[NegOpt Research](https://arxiv.org/html/2403.07605v3)** - Automated negative prompt optimization achieving 25% improvement in Inception Score
- **[PromptHero](https://prompthero.com/)** - World's largest searchable database with millions of prompts across major image generation models

### Vision-Language Models

- **[Awesome Prompting on Vision-Language Model](https://github.com/JindongGu/Awesome-Prompting-on-Vision-Language-Model)** - Comprehensive survey of prompting methods for CLIP, BLIP, LLaVA, and GPT-4V
- **[LLaVA](https://github.com/haotian-liu/LLaVA)** - Visual instruction tuning framework with two-stage training and GPT-4 generated data
- **[ViP-LLaVA](https://github.com/WisconsinAIVision/ViP-LLaVA)** - Framework for understanding visual prompts with rectangles, ellipses, points, and arrows

### Video and Audio Prompting

- **[OpenAI Sora Official Guide](https://openai.com/index/sora/)** - Authoritative source for video generation with complex scenes and 60-second capability
- **[Sora Cinematic Framework](https://gist.github.com/ruvnet/e20537eb50866b2d837d4d13b066bd88)** - Complete template for professional cinematic video generation with storyboard techniques
- **[Gemini Multimodal Audio](https://googlecloudplatform.github.io/applied-ai-engineering-samples/genai-on-vertex-ai/gemini/prompting_recipes/multimodal/multimodal_prompting_audio/)** - Production-ready techniques for audio analysis and processing

### Multimodal Integration

- **[Awesome Multimodal Chain-of-Thought](https://github.com/yaotingwangofficial/Awesome-MCoT)** - Survey of prompt-based, plan-based, and learning-based multimodal reasoning approaches
- **[DDCoT Prompting Method](https://openreview.net/forum?id=ktYjrgOENR)** - Duty-distinct chain-of-thought for advanced multimodal reasoning with negative-space prompting

## Tools and Frameworks

### Development and Testing

- **[promptfoo](https://github.com/promptfoo/promptfoo)** - Developer-friendly testing tool with red teaming, CI/CD integration, and multi-provider support (5k+ stars)
- **[Microsoft PromptBench](https://github.com/microsoft/promptbench)** - Unified evaluation framework supporting 30+ models with adversarial testing and dynamic evaluation
- **[DeepEval](https://github.com/confident-ai/deepeval)** - Pytest-like framework with G-Eval, hallucination detection, and safety vulnerability scanning
- **[PromptTools (Hegel AI)](https://github.com/hegelai/prompttools)** - Open-source platform for prompt testing with local playground and Jupyter integration

### IDE Extensions and Development Environment

- **[VS Code Prompt Runner](https://github.com/js8544/vscode-prompt-runner)** - Transforms VS Code into powerful prompt IDE with multi-provider support and agent workflows
- **[Microsoft Prompty Extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.prompty)** - VS Code extension for single-file prompt assets with built-in execution and debugging
- **[LangChain Visualizer](https://github.com/amosjyng/langchain-visualizer)** - Real-time visualization for LangChain workflows with cost tracking and interactive trace inspection

### Production and Optimization

- **[LangChain](https://github.com/langchain-ai/langchain)** - Comprehensive framework with prompt templates, chain system, and agent frameworks (90k+ stars)
- **[Promptim (LangChain Labs)](https://github.com/langchain-ai/promptim)** - Experimental optimization library with automated loops and human feedback integration

## Research Papers

### Foundational Work

- **[Language Models are Few-Shot Learners (GPT-3)](https://arxiv.org/abs/2005.14165)** - Introduced in-context learning paradigm establishing zero-shot, one-shot, and few-shot prompting concepts
- **[Chain-of-Thought Prompting Elicits Reasoning](https://arxiv.org/abs/2201.11903)** - Demonstrated that intermediate reasoning steps dramatically improve complex reasoning task performance
- **[Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916)** - Showed "Let's think step by step" enables reasoning without examples across arithmetic and logic tasks

### Automatic Prompt Engineering

- **[Survey of Automatic Prompt Engineering (2025)](https://arxiv.org/abs/2502.11560)** - First comprehensive survey organizing methods across discrete, continuous, and hybrid optimization spaces
- **[Systematic Survey of APO Techniques (2025)](https://arxiv.org/abs/2502.16923)** - 21-author comprehensive categorization with unifying 5-part framework across paradigms
- **[Prompt Engineering a Prompt Engineer (PE2)](https://arxiv.org/abs/2311.05661)** - Meta-prompting with detailed descriptions and reasoning templates showing 6.3% improvement on MultiArith
- **[Implicit Behavioral Alignment of Language Agents in High-Stakes Crowd Simulations (PersonaEvolve)](https://arxiv.org/abs/2509.16457)** - Uses an LLM as the optimizer to iteratively rewrite agent persona prompts until the simulated crowd behavior matches expert expectations, reducing distributional divergence by 84% on average versus no steering

### Evaluation and Robustness

- **[The Prompt Report (2024)](https://arxiv.org/abs/2406.06608)** - Most comprehensive survey with taxonomy of 58 LLM techniques and 40 multimodal techniques
- **[Benchmarking LLM Uncertainty](https://arxiv.org/abs/2409.10044)** - Introduced benchmark evaluating uncertainty metrics for prompt optimization with Answer, Correctness, Aleatoric, Epistemic measures

### Multimodal and Specialized Applications

- **[Visual Prompting in MLLMs Survey](https://arxiv.org/abs/2409.15310)** - First comprehensive survey on visual prompting methods examining alignment between visual encoders and LLMs
- **[Transferability of Visual Prompts](https://arxiv.org/abs/2404.11207)** - Proposed Transferable Visual Prompting enabling cross-MLLM prompt transfer with consistency alignment
- **[MathCoder2](https://arxiv.org/abs/2410.08196)** - Novel method for mathematical reasoning using model-translated code with comprehensive MathCode-Pile dataset

## Datasets and Benchmarks

### Comprehensive Evaluation Frameworks

- **[PromptBench (Microsoft)](https://github.com/microsoft/promptbench)** - Unified framework supporting GLUE, MMLU, BigBench Hard, GSM8K with adversarial and dynamic evaluation
- **[HELM (Stanford)](https://github.com/stanford-crfm/helm)** - Holistic evaluation across 16 scenarios and 7 metrics (accuracy, calibration, robustness, fairness, bias, toxicity, efficiency)
- **[BigBench Hard](https://github.com/suzgunmirac/BIG-Bench-Hard)** - 23 challenging tasks requiring chain-of-thought reasoning where LLMs previously failed to exceed human performance

### Prompt Collections and Templates

- **[P3 (Public Pool of Prompts)](https://huggingface.co/datasets/bigscience/P3)** - BigScience collection of 2,000+ prompts across 270+ datasets with Apache 2.0 license
- **[Awesome ChatGPT Prompts](https://huggingface.co/datasets/fka/awesome-chatgpt-prompts)** - Community-maintained repository of curated prompts for various applications
- **[Stable Diffusion Prompts](https://huggingface.co/datasets/Gustavosta/Stable-Diffusion-Prompts)** - 80,000+ prompts for text-to-image generation extracted from Lexica.art

### Mathematical and Reasoning Benchmarks

- **[GSM8K](https://huggingface.co/datasets/openai/gsm8k)** - 8.5K high-quality grade school math word problems (7.5K training, 1K test) with 2-8 step solutions
- **[MMLU (Massive Multitask Language Understanding)](https://huggingface.co/datasets/cais/mmlu)** - 15,908 questions across 57 subjects from elementary to professional level
- **[MultiArith](https://github.com/deepmind/AQuA)** - Arithmetic word problems requiring multi-step reasoning for chain-of-thought evaluation

### Bias and Safety Evaluation

- **[BOLD Dataset](https://github.com/amazon-science/bold)** - 23,679 prompts across 5 demographic domains for bias evaluation in open-ended language generation
- **[HolisticBias](https://github.com/facebookresearch/ResponsibleNLP)** - 460,000 sentence prompts across 13 demographic axes with 600 associated terms per category
- **[TruthfulQA](https://github.com/sylinrl/TruthfulQA)** - Evaluation framework for truthfulness and factual accuracy with adversarial question design

### Multimodal Evaluation Suites

- **[VQAv2](https://visualqa.org/)** - Visual question answering with image-text pairs for vision-language model evaluation
- **[MMBench](https://github.com/open-compass/MMBench)** - 3,000 single-choice questions across 20 vision skills with bilingual support
- **[MathVista](https://mathvista.github.io/)** - Visual mathematical reasoning evaluation combining multiple math datasets with visual elements

## Educational Resources

### Beginner-Friendly Guides

- **[Learn Prompting - Free Comprehensive Guide](https://learnprompting.org/docs/introduction)** - Most comprehensive resource with 3M+ learners, 13 languages, interactive content rated by difficulty
- **[MIT Sloan Effective Prompts](https://mitsloanedtech.mit.edu/ai/basics/effective-prompts/)** - Academic perspective on fundamentals with clear context provision and specificity examples
- **[ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)** - DeepLearning.AI course by OpenAI's Isa Fulford and Andrew Ng

### Advanced and Specialized Training

- **[DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** - Academic-grade resource with 1-hour lectures, notebooks, and latest research integration (40k+ stars)
- **[NirDiamant Tutorials](https://github.com/NirDiamant/Prompt_Engineering)** - 22 hands-on Jupyter notebooks covering beginner to advanced techniques with practical implementations (6k+ stars)
- **[IBM Prompt Engineering Course](https://www.ibm.com/think/prompt-engineering)** - Enterprise-focused training with business applications and hands-on GitHub repository

### Community Resources

- **[Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)** - Hand-curated collection focusing on GPT, ChatGPT, and PaLM with tools, datasets, and research papers (5k+ stars)
- **[The Big Prompt Library](https://github.com/0xeb/TheBigPromptLibrary)** - System prompts and custom instructions with multi-provider support and security focus
- **[F/Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)** - Curated collection of ready-to-use ChatGPT prompts for creative and professional applications

## Contributing

We welcome contributions! Here's how you can help improve this collection:

1. **Adding Resources**: Submit PRs with new tools, papers, or datasets that fit our focus on open-source and research resources
2. **Improving Descriptions**: Help make descriptions more accurate and helpful for both beginners and experts
3. **Categorization**: Suggest better organization or new categories as the field evolves
4. **Quality Control**: Report broken links, outdated information, or resources that no longer meet quality standards

### Contribution Guidelines

- Focus on open-source tools and freely accessible resources
- Include brief but informative descriptions (1-2 sentences)
- Provide context on target audience (beginner/intermediate/advanced)
- Verify links work and resources are actively maintained
- Follow the existing format and categorization structure

### Quality Criteria

- **Educational Value**: Resources should teach techniques or provide practical value
- **Accessibility**: Prefer free and open-source over commercial/proprietary tools
- **Recency**: Favor resources updated within the last 2 years unless foundational
- **Documentation**: Well-documented tools and clear usage instructions

---

**Maintained by the community** • **Licensed under CC0** • **Star this repo if it helps you!**


## License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
