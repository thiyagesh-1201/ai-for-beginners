# Module II — Symbolic AI (Knowledge Representation & Expert Systems)
**Date:** December 23, 2026  
**Source:** `lessons/2-Symbolic/README.md` (Microsoft *AI for Beginners*)

---

## 1. The DIKW Pyramid (Data → Wisdom)
Symbolic AI (the **top-down** approach) is about putting human knowledge directly into a computer so it can reason.

- **Data:** Raw words or numbers (like text sitting in a book).
- **Information:** Understanding what a word means (knowing what a "cat" is).
- **Knowledge:** Connecting facts together (a cat has fur, eats meat, and is a pet).
- **Wisdom:** Knowing *when* and *how* to use that knowledge.

---

## 2. How We Store Knowledge in a Computer
Instead of training a neural network on millions of photos, Symbolic AI writes facts down explicitly:

- **Triplets (Semantic Networks):** `[Object] -> [Relationship] -> [Value]`  
  *(Example: `Python -> invented-by -> Guido van Rossum`)*
- **Frames (Hierarchies):** Like a class/object in Python with slots and default values.
- **Production Rules:** Simple `IF ... THEN ...` logic.  
  *(Example: `IF fever THEN possible inflammation`)*
- **Logic:** Formal rules (like Prolog or Description Logic) used to prove facts.

---

## 3. Expert Systems (Memory + Rules + Engine)
An expert system solves problems in a narrow domain (like diagnosing an illness or guessing an animal). It separates **knowledge** from **reasoning**:

- **Working Memory:** What we know *right now* about the current problem (e.g., user answers).
- **Knowledge Base:** The permanent list of `IF ... THEN ...` rules written by experts.
- **Inference Engine:** The code that checks the rules using one of two methods:
  - **Forward Chaining (Data → Answer):** Start with facts you already have, fire matching rules until you reach a conclusion.
  - **Backward Chaining (Goal → Check Facts):** Start with a guess/goal, then ask the user only the questions needed to prove it (like a doctor diagnosing a patient).

*Key advantage:* Expert systems are **explainable**—you can always trace which exact rules led to an answer.

---

## 4. Ontologies & Concept Graphs
- **Ontology:** A clean map/hierarchy of objects and their relationships (e.g., a family tree, WikiData, DBpedia). Built using Semantic Web standards (**RDF**, **RDFS**, **OWL**) and queried with **SPARQL**.
- **Microsoft Concept Graph:** Instead of humans writing the map by hand, computers read text from the internet and automatically learn `is-a` links (e.g., *Microsoft* `is-a` *company*).

---

## Quick Lab Checklist
- [ ] Run `lessons/2-Symbolic/Animals.ipynb` (forward & backward chaining)
- [ ] Run `lessons/2-Symbolic/FamilyOntology.ipynb` (family tree ontology)
- [ ] Skim/Run `lessons/2-Symbolic/MSConceptGraph.ipynb` (`is-a` concept graph)