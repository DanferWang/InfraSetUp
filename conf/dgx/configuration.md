# Setup HF_TOKEN for accessing hugging face models

```shell
read -s HF_TOKEN
# paste hugging face token here
export HF_TOKEN
echo

# validate
test -n "$HF_TOKEN" && echo "HF_TOKEN validated"
hf auth login --token "$HF_TOKEN"
hf auth whoami
```
