# AI Tools Dataset

![MIT License](https://img.shields.io/badge/license-MIT-green.svg)
![JSON](https://img.shields.io/badge/data-JSON-blue.svg)
![AI](https://img.shields.io/badge/topic-AI-purple.svg)
![Dataset](https://img.shields.io/badge/type-Dataset-orange.svg)

A curated open dataset of 50 popular AI tools for developers, builders, researchers, and product teams.

This repository provides a clean, structured JSON dataset of real AI products organized by category. It is designed to be easy to inspect, import, transform, and use in websites, apps, dashboards, internal tools, experiments, and research projects.

## Features

- 50 real AI tools with consistent metadata
- Human-readable JSON files
- Curated categories for discovery and filtering
- Stable slugs suitable for routes and indexes
- Useful tags for search, recommendations, and UI filters
- MIT licensed for broad reuse

## Dataset Structure

```text
data/
  tools.json
  categories.json
```

Each tool includes:

- `id`: Numeric identifier
- `name`: Tool name
- `slug`: URL-friendly identifier
- `description`: Short unique description
- `website`: Official website URL
- `category`: Primary category
- `pricing`: Pricing model
- `company`: Company or organization behind the tool
- `featured`: Boolean highlight flag
- `tags`: Search and classification tags

## Categories

Categories are stored in [`data/categories.json`](data/categories.json) and include areas such as AI Chat, Coding, Image Generation, Video Generation, Audio, Writing, Marketing, Productivity, Research, Automation, SEO, Design, Education, Business, and Developer Tools.

## Example JSON

```json
{
  "id": 1,
  "name": "ChatGPT",
  "slug": "chatgpt",
  "description": "A general-purpose AI assistant for conversation, writing, coding, research, and multimodal reasoning.",
  "website": "https://chatgpt.com",
  "category": "AI Chat",
  "pricing": "Freemium",
  "company": "OpenAI",
  "featured": true,
  "tags": [
    "chatbot",
    "llm",
    "writing"
  ]
}
```

## How to Use

Import the JSON directly in JavaScript:

```js
import tools from "./data/tools.json" assert { type: "json" };

const codingTools = tools.filter((tool) => tool.category === "Coding");
console.log(codingTools);
```

Fetch it in a web app:

```js
const response = await fetch("/data/tools.json");
const tools = await response.json();
```

Use it for:

- AI tool directories
- Search and filter interfaces
- Recommendation prototypes
- Market research
- Internal comparison dashboards
- Developer demos and examples

## License

This dataset is released under the [MIT License](LICENSE).

## Contributing

Contributions are welcome. Please keep entries accurate, concise, and useful:

- Add only real AI tools with working official websites
- Use consistent categories and slugs
- Keep descriptions original and non-promotional
- Validate JSON before opening a pull request

## Website

This dataset is maintained alongside the NeutrixFlow AI Tool Finder.

- https://neutrixflow.com
- https://neutrixflow.com/tools
