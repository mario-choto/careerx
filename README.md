# CareerX

CareerX is a multi-agent career discovery and workforce readiness platform built with **IBM watsonx Orchestrate**.

It helps users understand their strengths, identify realistic career paths, see skill gaps, explore nearby academic pathways, get IBM SkillsBuild learning suggestions, and review salary outlook by location.

## Problem

Many students, career changers, and job seekers have potential but lack clarity.

They often do not know:
- what their strongest transferable skills are
- which roles fit them best
- what they are missing
- what to learn next
- how close they may be to other majors or minors
- what salary range to expect in their location

## Solution

CareerX uses one orchestrator agent to coordinate multiple specialist agents and return one concise, user-friendly answer.

Instead of forcing the user to query separate tools, CareerX combines:
- strengths discovery
- career path matching
- current role matching
- skill gap analysis
- academic pathway estimation
- IBM SkillsBuild learning guidance
- labor market intelligence

## Architecture

### Main agent
- `careerx_orchestrator_agent`

### Specialist agents
- `strengths_discovery_agent`
- `career_path_matching_agent`
- `role_match_agent`
- `gap_to_growth_agent`
- `academic_pathway_agent`
- `skillsbuild_learning_agent`
- `labor_market_intelligence_agent`

### Knowledge bases / RAG
CareerX uses retrieval-augmented generation (RAG) to ground some responses in uploaded documents.

Current knowledge sources include:
- academic pathway documents
- SkillsBuild learning documents
- labor market / salary documents

## Key Features

- Discover strengths from coursework, experience, and projects
- Match users to realistic career paths
- Recommend current entry-level role fits
- Identify top skill gaps
- Suggest practical next learning steps
- Estimate nearby academic pathways and approximate progress
- Provide local salary outlook

## Example Use Case

A user provides:
- Business Administration background
- classes in statistics, Excel, public speaking, marketing, and Python
- 2 years of retail sales experience
- an Excel dashboard project
- a simple Python data script
- location in Los Angeles

CareerX returns:
- best-fit roles such as business analyst, marketing analyst, or customer success analyst
- key skill gaps such as SQL, visualization tools, and reporting
- learning recommendations through IBM SkillsBuild-aligned guidance
- nearby academic pathways such as analytics or information systems
- estimated salary outlook in Los Angeles

## Project Structure

```text
careerX/
├── agents/
├── data/
├── knowledge_base/
├── tools/
├── ui/
└── README.md
