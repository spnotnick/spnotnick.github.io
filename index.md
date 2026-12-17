---
layout: page
title: "Satella RAG: Offline Wikipedia Question Answering"
---

## What is it and why did I build it
This is a project that I built primarily to further my own understanding of how LLMs work, and I can confidently say it did just that.
The system is this: At the core is a rebuild engine implementation to run Satella-0.8B-RAG.
Off of this is a RAG program that retrieves context based on an input question and returns both to the LLM to turn it into an answer.

## How a question becomes an answer
Similar to how input is tokenized in an llm, your input is broken up into individual words for searching in the dataset. Those words are used to find articles and score the paragraphs.
Once an article is determined, paragraphs are scored for relevancy and submitted back to the program to then be formed into an answer to your question.

## How the engine works
A short summary:
Input is tokenized, those tokens are embedded with a 1024 entry vector based on that token's specific values,
Each token is then passed through the layers of the model which causes it to lose and gain information.
The layers are set up like this: It is a 4-layer cycle, the first three of which are LinearAttention and the last is FullAttention
At each layer, the token undergoes this process: Normalization, Attention, add the original token back in, then feed forward.
As tokens reach the end they undergo one last normalization. After that, the values inside the embedding for that token are compared against the dictionary's words and scored.
Sampling includes a few methods for picking the best token, and once the best token is picked it's sent to the output buffer and then passed back through the layers all over again for the next token generation.

## What I built and what I started from
I built the RAG program that runs on top of the LLM engine. 
I started by asking an LLM to extract only what was necessary to run Satella-0.8B from llama.cpp and save it so that I could study the architecture.
I rebuilt the engine by following along with the generated version so that I could study the exact path data takes through the system.
Then, I built the RAG program ontop of it.

## What went wrong and what I'd change
I really didn't appreciate just how much math goes into LLM engines. It's almost entirely math,
most of the work was just spent trying to understand how tokens are modified and memorizing the layout of the layers.


The RAG system was fairly simple, I had to learn what Zim was since I was expecting a simple json file for the wikipedia dataset.
There's not much that I'd change, I learned a lot from this and it sparked some more ideas for personal projects that I can upload down the road.

[See the code](https://github.com/spnotnick/satella-rag-capstone)

## References

[1] ggml-org, "llama.cpp: LLM inference in C/C++," GitHub repository. [Online]. Available: https://github.com/ggml-org/llama.cpp. Accessed: Dec. 16, 2026.

[2] EphAsad, "SatellaRAG-0.8B," Hugging Face. [Online]. Available: https://huggingface.co/EphAsad/SatellaRAG-0.8B. Accessed: Dec. 16, 2026.

[3] openZIM, "python-libzim," GitHub repository. [Online]. Available: https://github.com/openzim/python-libzim. Accessed: Dec. 16, 2026.

[4] Wikipedia contributors, "Wikipedia, The Free Encyclopedia," ZIM archive, openZIM/Kiwix. Sample snapshot dated Mar. 19, 2026. [Online]. Available: https://lb.download.kiwix.org/zim/wikipedia/. Accessed: Dec. 16, 2026.

[5] Anthropic, "Claude," large language model. Used to extract the Satella-0.8B inference code from llama.cpp, and for feedback and wording help on the README and write-up. [Online]. Available: https://claude.ai. Accessed: Dec. 16, 2026.
