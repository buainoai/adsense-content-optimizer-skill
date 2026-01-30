# AdSense Content Optimizer Skill

**A comprehensive toolkit for diagnosing and fixing "low-value content" issues to achieve Google AdSense approval and enhance long-term monetization.**

This repository contains the complete documentation and reference materials for the AdSense Content Optimizer skill, designed to be used by AI agents like Manus to systematically improve website content quality according to Google's Publisher Policies.

## Overview

Navigating the Google AdSense approval process can be challenging, with "low-value" or "thin" content being a common reason for rejection. This skill provides a structured, end-to-end workflow to address this specific problem. It guides an AI agent through a data-driven process of content auditing, remediation planning, and high-value content generation, significantly increasing the chances of passing the AdSense review.

## Features

- **Content Diagnostics**: Scores web pages against 10 specific dimensions, including originality, E-E-A-T (Experience, Expertise, Authoritativeness, Trust), and information density.
- **Pattern Recognition**: Identifies 12 common "thin-content" patterns, from placeholder pages to raw AI output, and provides clear, actionable fixes for each.
- **Strategic Remediation**: Generates both page-level (e.g., merge, expand, restructure) and site-level (e.g., add About/Contact pages, fix `robots.txt`) action plans.
- **High-Value Content Generation**: Includes 10 proven article templates (e.g., In-Depth Reviews, How-To Guides, Case Studies) to create content that offers real value to readers.
- **Structured Rollout**: Provides a 7-day execution schedule to systematically implement changes and prepare the site for a successful AdSense review.

## Who is this for?

- **Website Owners & Publishers**: Individuals who have been rejected by AdSense for low-value content and need a clear path to compliance.
- **SEO Professionals & Agencies**: Specialists looking for a standardized, repeatable process to improve content quality for their clients.
- **Content Creators & Bloggers**: Writers who want to ensure their content meets Google's standards for monetization from day one.

## How It Works

The skill operates on a procedural, low-freedom workflow, ensuring consistent and high-quality output. The process is as follows:

1.  **Scope & Collect**: The agent gathers the target content, either by crawling URLs or reading provided text files.
2.  **Diagnose & Score**: Using the `criteria.md` reference, each page is scored to identify specific quality issues.
3.  **Identify Patterns**: The agent maps the diagnosed issues to the predefined anti-patterns in `patterns.md`.
4.  **Plan Remediation**: A comprehensive plan is created to fix identified issues at both the page and site level.
5.  **Generate Outlines**: Leveraging `templates.md`, the agent produces skeletons for new, high-value articles tailored to the site's niche.
6.  **Schedule Execution**: A 7-day plan from `schedule-7d.md` is adapted to guide the implementation of all changes.
7.  **Package & Deliver**: The final output is a consolidated report containing the audit, remediation plan, content outlines, and schedule.

## What's Included

This repository contains the core reference documents that power the skill:

-   **`SKILL.md`**: The master instruction file for the AI agent, defining the workflow, tools, and guardrails.
-   **`references/criteria.md`**: The 10-dimension scoring rubric for evaluating content quality.
-   **`references/patterns.md`**: A list of 12 common thin-content patterns and their corresponding solutions.
-   **`references/templates.md`**: 10 versatile templates for creating high-value, AdSense-compliant articles.
-   **`references/schedule-7d.md`**: A 7-day action plan for a fast and effective rollout of content improvements.

## Disclaimer

This skill and its associated documentation provide a structured methodology for improving content quality based on publicly available Google Publisher Policies and industry best practices. While it is designed to significantly increase the likelihood of AdSense approval, it does not guarantee it. Google's review process is multifaceted and subject to change. Final approval remains at the sole discretion of Google.
