# Writing Good Eval Assertions

## Binary Is Everything

Every assertion must be answerable with true/false. No scales, no ratings, no subjective judgment.

**Good (binary):**
- "Does the output contain a heading?"
- "Is the word count under 300?"
- "Does the first line stand alone as a sentence?"
- "Is it free of em-dashes?"
- "Does it contain at least one specific number or statistic?"
- "Is the final line NOT a question?"

**Bad (subjective):**
- "Is the writing compelling?"
- "Does it have a good structure?"
- "Is the tone professional?"
- "Does it feel concise?"

## Sweet Spot for Assertion Count

- 3-5 test prompts per skill
- 4-6 assertions per test prompt
- 15-30 total assertions across all tests
- Run each test 3-5 times per iteration to account for output variance

## Common Assertion Categories

### Structural
- Does it have a heading/title?
- Is there a clear opening line?
- Are there bullet points / numbered lists?
- Does it follow the expected section order?

### Content Constraints
- Is it under/over N words?
- Does it contain required keywords or phrases?
- Is it free of forbidden patterns (em-dashes, exclamation marks, etc.)?
- Does it include at least one example/statistic/number?

### Format Rules
- Is the output valid markdown / JSON / code?
- Does it use the correct file extension or code block language?
- Are there proper line breaks between sections?

### Process Adherence
- Did it reference the expected files or context?
- Did it follow the steps in the correct order?
- Did it produce all required output sections?

## Pitfalls to Avoid

1. **Too narrow**: "Must contain exactly 5 bullet points" — the model will game this and ignore quality
2. **Too many**: 50+ assertions leads to the model parroting eval criteria back into the output without genuine quality improvement
3. **Contradictory**: Assertions that conflict with each other or with the skill's reference files
4. **Compound**: "Is it under 300 words AND free of jargon?" — split into two separate assertions so you know which one fails

## Score Calculation

```
total_checks = num_tests x assertions_per_test x num_runs
passed_checks = count(assertion == true)
score = (passed_checks / total_checks) x 100
```

Example: 5 tests x 5 assertions x 5 runs = 125 checks
If 118 pass → score = 94.4%
