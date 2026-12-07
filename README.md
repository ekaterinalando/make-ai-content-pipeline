# AI content pipeline for a 3D visualization studio (Make)

A Make scenario I built for a client, a 3D visualization studio in Estonia. When a new project is added to Google Drive, the scenario prepares a blog post about it in WordPress. I read and edit every draft before it goes live.

## The problem

Each new project needed a blog post: SEO file names and alt text for the renders, facts about the location, the article itself, an SEO title and a meta description. By hand this took about half a day per article.

## How it works

```mermaid
flowchart LR
    A[Google Drive<br/>new project folder] --> B[Download and<br/>resize render]
    B --> C[OpenAI vision<br/>file name + alt text]
    C --> D[WordPress<br/>media library]
    D --> E[Perplexity<br/>location research]
    E --> F[OpenAI<br/>article in HTML]
    F --> G[Text parser<br/>title, meta, body]
    G --> H[WordPress<br/>draft post]
    H --> I[I edit and publish]
```

![The scenario in Make](scenario.png)

1. **Google Drive.** On a schedule, the scenario checks the projects folder and picks up a new project with its name and location.
2. **Images.** It downloads the render and resizes it.
3. **OpenAI (gpt-4o-mini, vision).** It looks at the image and returns an SEO file name and alt text as JSON.
4. **Drive and WordPress.** The renamed image is saved back to Drive and uploaded to the WordPress media library.
5. **Perplexity (sonar-pro).** It researches the location: history, landmarks, real estate trends, infrastructure, with sources.
6. **OpenAI (gpt-5-mini).** It writes the article in HTML from the project name, the location research and the image description. The prompt forbids inventing project details.
7. **Text parser.** Three regex steps split the answer into SEO title, meta description and article body.
8. **WordPress.** The post is created as a draft in the Projects section, and a copy is saved to Google Drive.
9. **Me.** I edit the draft and publish it.

An earlier version also adapted each article for social media and Pinterest. I removed that part later.

## Services

Google Drive, OpenAI, Perplexity and WordPress, connected through Make. API keys and OAuth connections stay in Make and are not part of this repository.

## Result

About half a day of manual work saved per article.

## What I'd change now

- **Perplexity module.** Perplexity is retiring the API endpoint behind the module I used. I'd move the research step to the new "Create an agent response" module.
- **Fact check before the draft.** The prompt tells the model not to invent project details, but nothing checks it. I'd add a step that compares the article against the inputs and flags any claim that is not in them, before the draft reaches WordPress.

## In this repository

- `README.md` — this description
- `scenario.png` — screenshot of the scenario in Make
- `prompts/` — the three prompts, with client details removed
