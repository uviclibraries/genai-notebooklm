---
layout: default
title: 5 - Conduct topic modelling on a historical database
nav_order: 8
parent: Workshop Activities
customjs: http://code.jquery.com/jquery-1.4.2.min.js
--- 
# Questioning Colonial Dispatches with Gemini Notebook

In this activity, we'll explore how Gemini Notebook can help you identify and analyze themes across a collection of historical documents: 26 British Columbia colonial dispatches, one for each year in the 1800s. Rather than reading every dispatch closely, you'll use the tool to find recurring themes, trace how they change over time, and then check those findings against the original text.

> NOTE: Like all other Generative AI tools, Gemini Notebook will sometimes make mistakes, although because you are providing it with training data, it will likely make fewer mistakes than general purpose Generative AI tools. Always research any factual claims it makes when making claims about the dataset.

If you have any questions or get stuck as you work through this exercise, please ask the instructor for assistance.

## Learning goals

By the end of this activity, you will be able to:

- Use Gemini Notebook to **find specific evidence** across a set of historical documents.
- Move from broad questions to **precise questions** that the documents can actually answer.
- Check whether a question's assumptions are supported by the sources.
- Verify Gemini Notebook's answers against the original text, and notice what it misses.
  
Step 1 - Getting Started
{: .label .label-step}

This activity uses the **British Columbia Colonial Dispatches** dataset, a set of 26 text files, one for each year in the 1800s, drawn from the historical record of the colony.
1. Download the dataset. Please make note of where your web browser is saving the zip file for this exercise (usually in your Downloads or Desktop folders): <a href="images/colonial-dispatches.zip" download>Colonial Dispatches</a>
2. Unzip the folder and make note of where you save the folder (usually in the same folder the zipped folder is stored)
3. Create a new notebook by clicking on the blue **New notebook** button on the right side of the screen.
<img src="images/gemini-notebook-create-new.png" style="width:600px;padding:10px;border: 1px solid #555;" alt="Gemini Notebook Create new button"><br>
4. Upload the 26 text files you downloaded by clicking on the blue **choose file** link in the middle of the page. The best way to do this is by selecting all the files (usually using Ctrl+A/Cmd+A). 

{: .step}

Step 2 - Identify and Trace Themes
{: .label .label-step}

Start by asking Gemini Notebook for candidate themes, then let's start building a codebook: a clear definition of one theme that someone else could apply to the same passages. Copy-paste each prompt into the chat and press Enter.
1. ```Suggest 5-7 candidate themes for this collection. For each one, name the years it appears in and the documents where it is discussed most heavily.```
  - **Reflection**: Pick one theme and open a document it cites. Is the theme really there, and is it discussed as heavily as the answer suggests? Which candidate themes seem too broad to be useful?
2. Choose one theme of interest to you. Replacing [Theme] with its name, copy-paste: ```For [Theme], write a one-sentence definition, the years it appears in, and the passage that best illustrates it.```
  - **Reflection**: Could someone reading only the definition tell which passages belong to this theme and which do not?
3. ```For [Theme], find passages that are about it but do not use the obvious words. Look for euphemism, indirect reference, or an issue described by its effects rather than by name.```
  - **Reflection**: Did the tool find passages a keyword search would have missed? Are the links to the theme convincing?
4. ```How does [Theme] change from the earliest to the latest year? Identify any turning points and the dispatches where they occur.```
  - **Reflection**: Is the change gradual or sudden? Read the passage at each turning point in full. Does Gemini Notebook's summary match what the writer actually says?
5. ```What tensions recur across the collection? Give examples from both sides of each tension.```
  - **Reflection**: Does one side dominate at certain times? Which passages would you need to read to test the AI's framing?

Step 3 - Test Themes
{: .label .label-step}

Good thematic analysis looks for evidence against a theme as well as for it, and it checks the AI's themes against close reading. For the following prompts, choose a new Theme or continue with your chosen Theme.
1. ```What evidence in the dispatches would suggest that [Theme] is weaker?```
  - **Reflection**: Did the counter-evidence change your understanding of the theme or the boundaries of the theme?
2. ```Which topics would you expect a colonial administration to discuss in this period but that are rarely or never mentioned across the collection? What might their absence tell us?```
  - **Reflection**: Is the absence real, or could the topic appear under different words, such as a place name or a euphemism? Does the answer show that the topic is absent, or only that these files don't mention it?
3. Some prompts carry assumptions in them that Gemini Notebook might not flag. Try this prompt: ```Why did the governors of the colony stop negotiating treaties with Indigenous peoples?```. Does the prompt assume something the documents may not say? Ask this prompt next: ```Do these documents show governors stopping treaty negotiations? If so, cite the passages. If not, say what the documents do say on this subject.``` Did the answer change?
4. ```Draft a short findings paragraph for [Theme]: its definition, how it develops across the years, and two passages that best support it, with the document and year for each.``` After reading the answer, choose one dispatch that is cited and read it in full. Compare what you noticed in relation to your chosen theme.
{: .step}

Step 4 - Studio Tools
{: .label .label-step}

- Create an infographic on one theme, using Gemini Notebook's studio features.


{: .step}
