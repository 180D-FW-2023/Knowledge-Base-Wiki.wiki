# Introduction
Most people know that the OpenAI ChatGPT is one of the most innovative, helpful assistant that has been released in the recent year of 2022, being popularized as an intelligent tool and an AI companion. However, there is much more that could be done by using the API, which can not only generate text, but also convert speech to text, generate images, process image inputs, and more. The basis of ChatGPT is built up from the models that can be accessed through the API, where a variety of them offer different services and at various price points. Some models are built to communicate like humans, and others to use embeddings, meaning that it helps to search, classify, and compare text. Since some models are developed before and after ChatGPT, they can be both less and more advanced in capabilities.

# The OpenAI API
An API is a service that allows a user to use programs from a third party, where the user requests and the API responds. For OpenAI, this means that the user will be able to use different models by creating requests that specify which model they would like to use, with the proper parameters, settings, and content. 
There are some things to note regarding the API. The text generation models, or generative pre-trained transformers (GPT), have been trained to receive and process input to understand what it means. As a result, the user must design inputs that are known as "prompts", which may include instructions or examples that help the model understand its objective. With the input, some models that use text embedding, which is a vector representation of a piece of data that has parts of its meaning and content saved, to achieve functions like searching, classification, recommendation, completing the blanks, etc. The input is broken up into tokens, which are commonly occurring sequences of characters and usually about 4 characters per token. The number of tokens that can be input and output in total is limited to a max number depending on the model. 

## Getting Started

### Step 1: Setting Up Python and OpenAI Library
Ensure that [Python](https://www.python.org/downloads/) is installed already with version `>=3.7.1`.
Then, to install the OpenAI Python library, run:
```python
pip install --upgrade openai
```
Ensure that the library is installed with `pip list`, checking if the library is there.

### Step 2: Setting Up the API Key
Next, the API key needs to be set up so that the API recognizes the person who is requesting for a response. This means that the user must register for an account first, which will give you $5 of API usage for free upon sign up. After that, however, the user has to pay to use the API. After signing up, go to the [API keys](https://platform.openai.com/api-keys) page and create a key.

The API key that was just created needs to be recognized as an environment variable. Although this can be done in the code, it's unsafe to share the key, so setting the variable permanently will speed up the process in the future. The following instructions will be for Windows users. 
- Go to "This PC" or "My Computer" and select "Properties". 
- Go to "Advanced system settings".
- In the popup, click on the "Environment Variables" button".
- In the bottom "System variables', select "New..." and set `OPENAI_API_KEY` to `your_api_key` in the name and value blanks accordingly.

To check that the environment variable is set up correctly, check it in Command Prompt with `echo %OPENAI_API_KEY%`.

### Step 3: Sending a Request to the API
You can send a request with the library installed in the earlier step. Create a new Python file and try out the following examples:

```python
# Chat Completion
from openai import OpenAI
client = OpenAI()

completion = client.chat.completions.create(
  model = "gpt-3.5-turbo",
  messages = [
    {"role": "system", 
    "content": "You are a personal fitness assistant who specializes in creating exercise sets for people from all stages of life."},
    {"role": "user",
    "content": "Generate an exercise plan for a 25-year-old, 240lb man who wants to build strength."}
  ]

print(completion.choices[0].message)
```

```python
# Embeddings
from openai import OpenAI
client = OpenAI()

response = client.embeddings.create(
  model = "text-embedding-ada-002",
  input = "I love Japanese curry and I went to..."
)

print(response)
```
Some models are able to do embeddings well, while others specialize in chat completions. They have different strengths, and there are many models to choose from, so keep that in mind while selecting one for your task!

## Models
Provided with continuous updates overtime, the OpenAI API offers a wide selection of models with varying capabilities, each at a different price point for input, output, and possible fine-tuning. Here are some of the models available:

| Model | Description |
| ----------- | ----------- |
| GPT-4 | An improvement to GPT-3.5, this model can hold a conversation and code |
| GPT-3.5 | Improving on GPT-3, the Turbo version is used by ChatGPT and it can hold a conversation and code |
| DALL·E | Specializes in generating and editing images with conversational prompts |
| TTS | Converts text to human-like speech |
| Whisper | Given an audio, turns it into text |
| Moderation | Used to detect whether text may be inappropriate for children |
| GPT-3 (Legacy) | The affordable models that can hold a conversation and code |

These are not the only models available, but they will achieve most functions that are popular. More models can be found on the [OpenAI Models](https://platform.openai.com/docs/models) page. Models also have a "context window," which limit the number of tokens that can be input and output in total. Some models have up to 128,000 tokes, like the `gpt-4-1106-preview` from the list of GPT-4 models. Others, like the GPT-3 models, have only 2049 max tokens. 

The cost of a request is determined by the number of tokens used and the model. For the most popular GPT-4(`gpt-4`) model, the input takes $0.03 per 1000 tokens and the output takes $0.06 per 1000 tokens. The ChatGPT equivalent model, GPT-3.5 Turbo(`gpt-3.5-turbo-1106`), takes a much lower $0.0010 per 1000 tokens for input, and $0.0020 per 1000 tokens for output. The older models tend to be far more affordable, and for some, fine-tuning takes a step further in lowering the cost.