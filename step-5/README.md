# step 5 - sub-agent tutorial (parallel analysis and generation)

Step 5 introduces advanced GitHub Copilot usage through specialized sub-agents working in parallel to handle Angular component testing.

## Files in this step

- Agents:
  - `agents/test-analyzer.agent.md` - Analyzes components to identify testing requirements
  - `agents/test-generator.agent.md` - Implements tests based on analysis
  
- Reuses skills from step-4:
  - `step-4/skills/angular-component-unit-testing/SKILL.md`
  - `step-4/skills/angular-test-mocking-coverage/SKILL.md`

## Exercise Workflow

1. **Run Test Analyzer** on a complex component:
   ```
   Use test-analyzer to analyze src/app/features/pokemon/pages/pokemon-detail/pokemon-detail.component.ts and provide detailed testing requirements.
   ```

2. **Run Test Generator** using the analyzer's output:
   ```
   Use test-generator to implement tests for PokemonDetailComponent based on the analysis. Create or update pokemon-detail.component.spec.ts and ensure at least 60% coverage.
   ```

## Learning Outcomes

- **Parallel Processing**: See how independent agents can work simultaneously on related tasks
- **Specialization**: Understand benefits of focused agents vs. general-purpose ones
- **Handoff Patterns**: Learn how to structure communication between specialized agents
- **Workload Decomposition**: Practice breaking complex tasks into manageable parts
- **Coordination**: Experience orchestrating multiple agents for better results

## Benefits of Sub-Agent Approach

1. **Expertise Focus**: Each agent becomes highly skilled in its domain
2. **Efficiency**: Parallel processing reduces total completion time
3. **Quality**: Specialized analysis leads to better implementation decisions
4. **Scalability**: Pattern works for larger, more complex projects
5. **Maintainability**: Independent agents are easier to update and improve

## Advanced Challenge

Try running both agents simultaneously on different components:
- Agent 1: Analyze header.component.ts
- Agent 2: Analyze card.component.ts

Then swap and have each generate tests for the other's analyzed component.