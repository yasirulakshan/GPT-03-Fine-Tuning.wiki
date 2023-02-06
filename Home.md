# Welcome to the GPT-03-Fine-Tuning wiki!

In this Wiki explain how to Fine-Tune Chat-GPT and how to use that Fine-Tuned language model.

## Install the prerequisite 
Run these commands in your terminal.
* `pip install openai` - For Install OpenAI
* `pip install tiktoken`- For tiktoken

## Import Required Libries

```Python
import numpy as np
import openai
import pandas as pd
import pickle
import tiktoken

COMPLETIONS_MODEL = <YOUR_MODEL>      #to get a pretrained model just use this "text-davinci-003"
EMBEDDING_MODEL = "text-embedding-ada-002"
```
