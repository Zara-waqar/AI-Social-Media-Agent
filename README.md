# AI Instagram Content Automation

This project automates the entire process of creating and publishing Instagram content using AI.

Starting from a single keyword, the workflow researches the topic, generates a social media caption, creates an AI image prompt, generates an image using Flux, and publishes the final post to Instagram automatically.

The goal of this project was to explore how AI can automate repetitive content creation tasks while keeping the workflow simple and efficient.

---

## What this workflow can do

- Research a topic from a keyword
- Generate a social media caption
- Create an AI image prompt
- Generate an image using Flux
- Publish the completed post directly to Instagram

---

## Technologies Used

- n8n
- GPT-5 mini (OpenAI)
- Tavily Search API
- Flux Image Generation
- Instagram API
- HTTP APIs

---

## How the workflow works

The user provides a keyword describing the topic they want to post about.

The workflow first searches the web using Tavily to gather relevant information about the topic. The AI then generates a caption suitable for Instagram before creating an image prompt.

The generated prompt is sent to Flux to create an AI-generated image. Finally, the workflow automatically publishes both the generated image and caption to Instagram.

---

## Why I built this project

Creating social media content often involves multiple repetitive steps including research, writing captions, generating visuals, and publishing posts.

I built this workflow to automate the entire process using AI and workflow automation, demonstrating how multiple AI services can work together to complete a real business task with minimal manual effort.

---

## Skills Demonstrated

- AI Workflow Automation
- Prompt Engineering
- AI Content Generation
- AI Image Generation
- API Integration
- Web Search Automation
- Social Media Automation
- Business Process Automation

---

## Repository Contents

- `workflow.json` – Exported n8n workflow
- `README.md` – Project documentation
- `screenshots/` – Project screenshots
- `architecture/` – Workflow diagram *(coming soon)*

---

## Future Improvements

- Multi-platform publishing
- Scheduled content publishing
- Brand-specific content generation
- Automatic hashtag generation
- Content approval workflow
- Analytics dashboard

---

## Author

**Zara Bukhari**

BS Software Engineering Student

Interested in AI Automation, LLM Applications, and Workflow Engineering.
