# Module I — Introduction to AI
**Date:** December 20, 2026  
**Source:** `lessons/1-Intro/README.md` (Microsoft *AI for Beginners*)

---

## 1. Programmable Tasks vs. AI Tasks
- **Programmable tasks:** Rules are explicit and written step-by-step by a human (e.g., sorting a list, calculating tax, running a payroll formula).
- **AI tasks:** Rules are intuitive or too complex to hardcode (e.g., estimating a person's age from a photo, detecting spam patterns), so the system learns patterns directly from example data.
- **Key takeaway:** Traditional programming = *Data + Rules → Output*. AI / Machine Learning = *Data + Output → Learned Rules*.

## 2. Weak AI vs. Strong AI (AGI)
- **Weak (Narrow) AI:** Trained and specialized for one specific task or narrow domain (e.g., Siri/Alexa, Netflix/YouTube recommendation engines, customer service chatbots). Excels at its task but has no true understanding or consciousness.
- **Strong AI (AGI):** Theoretical human-level intelligence capable of reasoning, learning, and adapting across any intellectual domain with self-awareness. Does not exist yet.
- **Key takeaway:** All production AI systems today are **Weak AI**.

## 3. Defining Intelligence & The Turing Test
- **Core problem:** There is no universal definition of "intelligence" (e.g., abstract thinking, self-awareness, problem-solving).
- **The Turing Test:** Proposed by Alan Turing—if a human interrogator cannot reliably distinguish between a real person and a computer in a text-based conversation, the machine is considered intelligent.
- **Key nuance (Eugene Goostman, 2014):** A chatbot pretending to be a 13-year-old Ukrainian boy convinced 30% of judges in a 5-minute dialogue by using persona tricks to excuse errors. Passing a conversation test shows *convincing imitation*, not necessarily genuine intelligence.

## 4. Top-Down (Symbolic) vs. Bottom-Up (Neural) Approaches
- **Top-Down Approach (Symbolic Reasoning):** Extracts human expert knowledge and represents it as formal rules and logic (e.g., medical expert systems: *if fever → check for inflammation*). Strong at explicit reasoning, but hard to scale because tacit human knowledge is difficult to write down.
- **Bottom-Up Approach (Neural Networks):** Models the brain using networks of simple units called **neurons** (weighted averages of inputs) trained on large datasets—similar to how a child learns through observation.
- **Other approaches (covered later):**
  - *Emergent / Multi-Agent Systems:* Complex intelligence arises from many simple agents interacting.
  - *Evolutionary / Genetic Algorithms:* Optimization inspired by natural selection and evolution.
- **Note on ML:** Machine Learning is the subset of AI focused on computers learning from data rather than explicit rules.

## 5. History & Why Modern AI Took Off (~2010+)
- **1970s — The AI Winter:** Early symbolic expert systems were too expensive and brittle to maintain at scale, causing research interest and funding to drop.
- **Evolution by domain:**
  - *Chess:* Search trees (*alpha-beta pruning*) → Case-based reasoning → Neural Networks + **Reinforcement Learning** (self-play).
  - *Dialogue:* Rule-based scripts (*Eliza*) → Hybrid assistants (Siri/Cortana/Google Assistant) → Pure neural **LLMs** (BERT, GPT, Turing-NLG).
- **Modern Breakthroughs (3 key drivers):**
  - **Big Data:** Massive labeled datasets like **ImageNet** (~14M images).
  - **Compute:** Parallel GPU processing making deep neural networks practical to train.
  - **Human Parity Milestones:**
    - 2012: CNNs cut ImageNet error from ~30% to 16.4%.
    - 2015: Image Classification (ResNet, Microsoft Research).
    - 2016: Conversational Speech Recognition.
    - 2018: Automatic Machine Translation (Chinese-to-English).
    - 2020: Image Captioning.
  - **Pre-training & LLMs:** Foundation models pre-trained on massive text corpora and adapted to specific downstream tasks.

---

## Lesson Challenge — 3 Real-World Areas for AI
1. **Healthcare & Medicine:** Analyzing X-rays/MRIs with