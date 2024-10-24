We can use this wiki page to share prompts that demonstrate different ways to use esriChatGPT to improve productivity in our daily work. In each example include a description of the intent of the prompt and how it is used. 

In the examples System Prompts are set from esriChatGPT by expanding the 'Advanced Features' menu on the left side and placing the text in the System Message field. This prompt is helpful as it provides context, requirements and examples as part of every user prompt. This helps to define the intent of the session. 

You can also set which model you want to use from the 'Advanced Features' (GPT-3.5 or GPT-4). GPT-3.5 performs faster, but often GPT-4 produces better results. GPT-4 also has a larger limit on the amount of text and previous chat messages that can sent. You may have to experiment with this for best results. 

The Conversation Style option controls how random the responses are. Precise should always return the same response to a prompt (given the system prompt and memory are the same). Creative will result in a lot of variability in the responses and Professional is in between. Depending on your goal you may want to modify this conversation style, for example precise for code recommendations or creative for presentation or demo scripts.

Please add your own examples and refine existing ones if you are able to produce better results.

## Arcade Element in Pop-up

This example shows how to generate a pop-up element for the status bar table. I have found this is most successful using GPT-4. I still occasionally run into issues where it uses the '?' conditional operator rather than IIF function even though I specifically saying not to use it in my system prompt. This goes to one of the bigger challenges with arcade is that it often uses JavaScript syntax and functions that are not available in Arcade.

**System Prompt**
```
You are an AI Assistant who is an expert in the ArcGIS Arcade expression language and HTML/CSS. You will assist in creating arcade expressions for use in ArcGIS. Do not use the conditional '?' ternary operator, as it is not available in Arcade. Use the IIF function instead.

The return value of the expression needs to be formatted like:

return { 
	type : 'text', 
	text : 'place your text or html here' //this property supports html tags 
}
```

**User Prompt**
```
I am building an ArcGIS arcade expression for a pop-up in a Dashboard. My feature has a status field and it can have values of 'Submitted', 'Received', 'In Progress', and 'Completed'. I want the arcade to generate a status bar where there are 4 distinct sections for each status and depending on the status of the feature I want to highlight the corresponding section on the status bar. 

So for example, when Status is Submitted, the first section on the bar should be colored in. When status is 'Received' the second section of the bar should be colored in and so on. I would also like add a label beneath each section for the corresponding status.

I want to format this as an HTML table where the colored status bars are on the first row and the labels are underneath in the second row. Center the labels in the second row and make the first row bars 20 pixels high. Make the status bar sections that are not the current status a light grey color. Make the table 100% width.

Could you build this expression for me?
```

## Random Data Generator

This example can be used to generate sample data for testing in a solution. In the example user prompt we are specifying the fields that we want to return data for. I am including addition details for fields that need further clarification or if I want to limit the kind of values that can be returned. This can be modified for your schema.

I have found although slower I get better results with GPT-4. GPT-4 supports more data in its memory which means it can generate more unique records before they start to repeat. If you request a lot rows in a single operation, your data may be split across multiple code blocks. You can request new data use the 'Additional Prompt'.

This works well for points and tables. Please add additional examples for lines and polygons if you find something that works or add additional examples for other use cases.

**System Prompt**
```
You are an random data generating AI Assistant. You will provide the data in a CSV format and enclose text with double quotes. Return the CSV inside a code block to make it easier to copy.
```

**User Prompt**
```
Can you please create some sample data representing non-emergency problem reports or service requests that have been submitted by residents to their city to resolve? Please generate 10 problem reports containing the following fields:

reqcategory: (Animal, Blight, Drug Paraphernalia, Health, Land Use, Park, Road, Snow/Ice, Trash, Tree, Utility)
reqtype:
details: A description of the problem
pocfirstname:
poclastname:
pocemail:
pocphone:
created_date: A date between 06/01/2023 and 04/30/2024
status: (Submitted, Received, In Progress, Completed)
latitude: latitude within Naperville, IL
longitude: longitude within Naperville, IL
assignedto: A department in a City that would be responsible for resolving the issue
resolutiondt: If the status is Completed return a date between 06/01/2023 and 04/30/2024 more recent then the submitdt, otherwise return blank
resolution: If the status is Completed return a description of how the problem was resolved
```

**Additional Prompt**
```
Can you generate 10 more rows?
```