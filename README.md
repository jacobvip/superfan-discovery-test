# Superfan Discovery Test

Isolated test repo for the `superfan-build-from-viral-video` Claude Code skill.

No CI/CD, no hooks, no connection to the main superfan-system codebase.

## What this tests

The skill scrapes a viral AI-generated video, researches the AI model, assembles
a structured research document, and (optionally) creates a draft Superfan template.

This repo exists so the scraping + research steps can be tested without risk to
the main codebase's CI/CD or Supabase environments.

## Prerequisites

1. Apify MCP connected in your Claude Code session
2. Skill installed: `~/.claude/skills/superfan-build-from-viral-video/SKILL.md`
3. (Optional, for template creation) Copy `.env.example` → `.env.local` and add your `SUPABASE_SERVICE_ROLE_KEY`

## Usage

Open Claude Code in this directory, then:

- **Discovery mode** (find a trending video): `find me a trending AI video format`
- **URL mode** (you have a video): `build a template from this TikTok: <url>`

The skill will run the research phase fully without Supabase creds.
Template creation (final step) requires `.env.local`.
