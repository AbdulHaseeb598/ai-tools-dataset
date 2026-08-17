# AI Tools Dataset (JSON)

![MIT License](https://img.shields.io/badge/license-MIT-green.svg)
![JSON](https://img.shields.io/badge/data-JSON-blue.svg)
![AI](https://img.shields.io/badge/topic-AI-purple.svg)
![Dataset](https://img.shields.io/badge/type-Dataset-orange.svg)

A curated JSON dataset of 51 popular AI tools organized by category for developers, researchers, product teams, and AI enthusiasts.

This repository provides a structured collection of real AI tools with consistent metadata that can be used in websites, applications, dashboards, research projects, internal tools, and AI directories.

---

## 📊 Dataset Overview

- 📦 51 curated AI tools
- 🗂️ 15 organized categories
- 📄 JSON format
- ⚡ MIT License
- 🔄 Easy to extend
- 🚀 Developer friendly

---

## ✨ Features

- 51 real AI tools
- Clean and readable JSON
- Consistent metadata
- Stable URL slugs
- Search-friendly tags
- Categorized data
- MIT licensed
- Easy to integrate into any project

---

## 📁 Repository Structure

```text
data/
├── tools.json
└── categories.json
```

---

## 📄 Dataset Schema

Each tool contains the following fields:

| Field | Description |
|-------|-------------|
| id | Numeric identifier |
| name | Tool name |
| slug | URL-friendly identifier |
| description | Short description |
| website | Official website |
| category | Primary category |
| pricing | Pricing model |
| company | Company behind the tool |
| featured | Featured flag |
| tags | Search and filter tags |

---

## 🗂 Categories

The dataset currently includes 15 categories:

- AI Chat
- Audio
- Automation
- Business
- Coding
- Design
- Developer Tools
- Education
- Image Generation
- Marketing
- Productivity
- Research
- SEO
- Video Generation
- Writing

---

## 💡 Example JSON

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

---

## 🚀 Quick Start

Import directly into JavaScript:

```javascript
import tools from "./data/tools.json" assert { type: "json" };

const codingTools = tools.filter(
    tool => tool.category === "Coding"
);

console.log(codingTools);
```

Or fetch the dataset:

```javascript
const response = await fetch("/data/tools.json");
const tools = await response.json();
```

---

## 🎯 Use Cases

This dataset is suitable for:

- AI tool directories
- Search interfaces
- AI marketplaces
- Recommendation systems
- Developer projects
- AI research
- Educational websites
- Internal dashboards
- Product comparisons
- Learning projects

---

## 🛣 Roadmap

Future improvements may include:

- More AI tools
- Additional metadata
- More categories
- Better tagging
- API-ready exports

---

## 🤝 Contributing

Contributions are welcome.

Please ensure that:

- Only real AI tools are added.
- Official websites are used.
- Categories remain consistent.
- JSON stays valid.
- Descriptions are concise and original.

---

## 📜 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

## 🌐 Maintained by

This dataset is maintained alongside the **NeutrixFlow AI Tool Finder**, a platform for discovering, exploring, and comparing AI tools.

**Website**

https://neutrixflow.com

**AI Tool Finder**

https://neutrixflow.com/tools

---

If you find this dataset useful, consider giving the repository a ⭐ on GitHub.
