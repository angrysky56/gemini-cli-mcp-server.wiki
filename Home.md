GEMINI.md files are a powerful feature for project-specific AI customization! Based on the masterclass document, they're like "standing orders" that turn the generic Gemini model into a specialist for your specific codebase.
What GEMINI.md Does
Hierarchical Context System:

Global: ~/.gemini/GEMINI.md - applies to all projects
Project: ./GEMINI.md - applies to entire project
Local: ./src/GEMINI.md - applies to specific modules

The AI combines all found files, with more specific instructions taking precedence.

# What We Can Do Now

Since our MCP server already reads GEMINI.md files for context, we can create incredibly sophisticated project assistance:
1. Project-Specific Coding Standards:
markdown# My React Project Guidelines

## Core Mandates
- All code must be TypeScript
- Use Tailwind CSS only - no plain CSS
- Server Components by default, add "use client" only when needed
- All API routes in src/app/api/

## Architecture Rules  
- State management: Use Zustand only
- Data fetching: Direct async/await in Server Components
- Testing: Vitest + React Testing Library only

2. Technology Constraints:
markdown## Technology Stack
- Backend: Never suggest Express, use Next.js API routes
- Database: Prisma + PostgreSQL only
- Authentication: NextAuth.js required
- Deployment: Vercel only

3. Business Context:
markdown## Project Context

This is an e-commerce platform for vintage books.
- Users: Book collectors and casual readers
- Key features: Search, wishlist, reviews, marketplace
- Performance critical: search must be < 200ms

Powerful Combinations

Smart Code Analysis:
bash# The AI will analyze with full project context
gemini_analyze_code directory="./src" query="Review for security vulnerabilities, keeping in mind this is a payment processing system"

Context-Aware Generation:
bash# Will follow your exact architectural patterns
gemini_generate_app description="Add user authentication" output_directory="./src/auth"

Intelligent Git Assistance:
bash# Understands your branching strategy and code standards
gemini_git_assist repository_path="." operation="Create a feature branch for the new checkout flow"

Want to set up a GEMINI.md for your workstation project? I can help create one that maximizes the AI's understanding of your specific needs and coding preferences.