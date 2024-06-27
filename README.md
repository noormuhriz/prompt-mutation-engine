# Prompt Mutation Engine (prompt-mutation-engine)

Evolutionary algorithms for automatic prompt optimization.

## Research Motivation
Manual prompt engineering is tedious and brittle. This engine applies genetic algorithms to "mutate" and "crossover" prompts, evaluating them against a target dataset to automatically discover high-performing instructions.

## Architecture
- **Mutator**: Uses an LLM to generate variations of a base prompt (e.g., rephrase, add constraints).
- **Evaluator**: Scores prompts on a hold-out validation set.
- **Genetic Loop**: Manages populations, fitness scores, and generations.

## Installation
```bash
pip install -r requirements.txt
```

## Usage
```python
from prompt_mutation.engine import EvolutionaryEngine

engine = EvolutionaryEngine(base_prompt="Summarize the text.", evaluator=my_evaluator)
best_prompt = engine.run(generations=5, population_size=10)
print("Best Prompt found:", best_prompt)
```

## Roadmap
- [ ] Add support for few-shot example mutation.
- [ ] Implement multi-objective optimization (e.g., accuracy vs. length).
- [ ] Provide a visualization dashboard for the evolutionary tree.

## License
MIT
