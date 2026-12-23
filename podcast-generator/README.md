# AI Podcast Generator

Turns a topic into a podcast using a Lovable website and an n8n workflow.

## Demo
https://github.com/user-attachments/assets/cb8b525d-7a25-45ed-833b-588ee6b0bb02

## How it works
1. The website sends the topic to an n8n webhook.
2. Gemini writes the podcast script.
3. The Murf API turns the script into audio.
4. The audio is sent back and plays on the website.

## Setup
1. Import `workflow.json` into n8n.
2. Add your Gemini credential and Murf API key.
3. Set a webhook path, publish the workflow and point your front end to its URL.

The workflow runs on a local n8n instance, so live generation isn't always available.
