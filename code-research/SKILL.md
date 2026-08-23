---
name: code-research
description: Use this skill when writing code — search GitHub for similar open-source projects before starting implementation to gather inspiration, reference architectures, and avoid reinventing the wheel.
whenToUse: 当你需要编写代码时，先用此skill在GitHub上搜索相关项目，获取参考和灵感
---

# Code Research — GitHub Search Before Coding

## Purpose

Before writing any code, search GitHub for existing open-source projects that solve similar problems. This helps you:
- Avoid reinventing the wheel
- Learn from established patterns and architectures
- Understand best practices in the industry
- Find inspiration for edge cases and design decisions

## When to Use

Trigger this skill when:
- The user asks you to write code or implement a feature
- You are starting a new coding task
- You need to build something that might already exist

## How to Use

### Step 1: Analyze the Task

Extract key concepts from the user's request:
- What does the project do?
- What technologies are involved?
- What patterns are mentioned (e.g., "CRUD API", "real-time chat", "authentication system")

### Step 2: Search GitHub

Use the `web_search` tool to search GitHub for relevant projects. Craft effective search queries:

```
GitHub "similar project description" site:github.com
```

Examples:
- "implementing a REST API with authentication" → `GitHub REST API authentication site:github.com`
- "building a real-time chat application" → `GitHub real-time chat app site:github.com`
- "creating a task manager with React" → `GitHub React task manager site:github.com`

### Step 3: Evaluate Results

For each promising result, consider:
- **Stars**: More stars usually indicates community validation
- **Recent commits**: Active maintenance is valuable
- **README quality**: Well-documented projects are easier to learn from
- **License**: Check if the license allows your intended use

### Step 4: Extract Insights

From the best matches, note:
1. **Architecture patterns**: How is the project structured?
2. **Tech stack**: What libraries/frameworks are used?
3. **Key design decisions**: How do they handle common problems?
4. **Edge cases**: What edge cases did they consider?

### Step 5: Proceed with Implementation

Write your code with the insights gained, adapting patterns to your specific needs. Always cite inspiration sources if you reference specific implementations.

## Important Notes

- Do not copy code verbatim from other projects
- Use found projects as inspiration, not as direct templates
- Give credit where appropriate
- If no relevant projects are found, proceed with your own design
