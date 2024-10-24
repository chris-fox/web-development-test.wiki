___Never add personal or confidential into public free GPTs--it may be cycled into future iterations of the GPT model and redistributed to anyone.___

* It's OK to interrupt the GPT. E.g., it might have misunderstood your prompt and is providing a not-useful answer.
* Use shift-enter to organize prompt--GPT doesn't care about extra or blank lines. (It may help to use another app to type prompt for copy/paste into minuscule esriChatGPT window.)
* Misspelling and punctuation are not particularly critical.
* Tone (e.g., politeness) affects tone of response.
* Speaking in perfectly natural language may work best, e.g., talking as if to a colleague.
* When you hit the internal limit of conversation size (the token limit), the oldest parts of the conversation are lost, and answers start getting off-track. "Let me refresh your memory:" and re-insert original prompt(s).
* You can ask for the evaluation of a script or other text.
* What is not specified by you is inferred by the GPT.
* A GPT can confidently supply a bogus answer. E.g, a company's public-facing customer-service AI once responded with a non-existent refund policy that the company was legally forced to honor.
* Including "You do not hallucinate. If you don't know the answer, you will tell me so." _might_ help.
* Use custom instructions in the System Message box (lower left side of esriChatGPT page) to tell about you. This is also known as a "system prompt" and it is sent along with your conversation. Fill it up, including development environment. If you're running out of space in a conversation, perhaps ask "please minify, compact, and optimize this system prompt for my use here with you. Here it is: ...".  Or, "refactor to optimize the system prompt specifically for" esriChatGPT.
* You can use GPT to generate a reusable prompt. Useful, perhaps, for a prompt that you run repeatedly with different data. E.g., using your Python version, your skill level with the language, and other factors, generate a general prompt to which you would add the particular Pythonic thing that you want to learn.
* The "temperature" setting influences how much randomness is allowed in answers. In esriChatGPT, temperature is specified via the "Conversation Style" options, and the three choices are "Precise" (temperature = 0), "Professional" (temperature = 0.5), and "Creative" (temperature = 0.8).
* A token (what words are broken into and how GPT usage is charged) is approximately 4 English-language characters.
* In VSCode, GitHub Copilot Chat has "@" commands for getting help.
  * `@workspace` for asking about the current workspace, e.g., `@workspace list configuration files` lists configuration files with short descriptions
  * `@vscode` for asking how to do things in VSCode, e.g., `@vscode how do i iterate through a list` returns how to write a loop in Python, JavaScript, C#, and Java.
  * `@terminal` for asking how to do things in the VSCode terminal, e.g., `@terminal how do I debug a web page` tells how to run Chrome in debug mode.

The GitHub repository https://github.com/timothywarner/elements has links to more information. It includes some useful prompt style guidance in the [warner-element.pptx PowerPoint file](https://github.com/timothywarner/elements/raw/main/warner-elements.pptx), slides 17-28.

The presenter has an idea that he calls a "[Prompt Sharing Framework (PSF)](https://github.com/timothywarner-org/psf)" with the goal to make "it easy to share and discover prompts for generative AI models". Perhaps it might be something that we can think about with our [esriChatGPT example prompts wiki](https://devtopia.esri.com/WebGIS/solutions-development-support/wiki/esriChatGPT-example-prompts).

_From "Elements of Prompt Engineering" presentation by Tim Warner via O'Reilly Books on 6/17/24._