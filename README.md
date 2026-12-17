# Generalizing-Machine
A machine that generalizes.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is it in general, machine?" \
  | uvx generalizing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install generalizing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
generalizing-machine -a multilogue.txt
```
Or:
```bash
generalizing-machine multilogue.txt > response.txt
```
Or:
```bash
generalizing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import generalizing_machine
```
