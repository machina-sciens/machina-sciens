# Machina-Sciens
A Machina that knows.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Are language models seeking the Truth, machine?" \
  | uvx machina-sciens \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install machina-sciens
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
machina-sciens multilogue.txt
```
Or:
```bash
machina-sciens multilogue.txt > output.txt
```
Or:
```bash
machina-sciens multilogue.txt > tmp && mv tmp multilogue.txt
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-sciens
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-sciens > tmp && mv tmp multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Machina-Sciens?") \
  | machina-sciens
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-sciens > tmp && mv tmp multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | machina-sciens \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import machina_sciens
```
