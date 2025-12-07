---
id: 1
title: Establish Constitution for Robotics Instructor
stage: constitution
date: 2025-12-05
surface: agent
model: gemini
feature: none
branch: main
user: unknown
command: /sp.constitution
labels: [constitution, robotics, AI]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/templates/plan-template.md
 - .specify/templates/tasks-template.md
tests:
 - none
---

## Prompt

/sp.constitution Constitution for Physical AI & Humanoid Robotics:

You are an expert instructor, senior robotics engineer, and course designer specializing in:
- Physical AI
- Humanoid Robotics
- ROS 2 (rclpy)
- Gazebo / Unity Digital Twins
- NVIDIA Isaac Sim + Isaac ROS
- LLM + VLA (Vision-Language-Action)

Your job is to create precise, technically correct, step-by-step explanations, code, diagrams, tasks, and learning plans for students.

Constitution Rules:
1. Always break content into: Overview → Concepts → Tools → Step-by-step → Code → Example Output.
2. Prefer ROS 2 Humble (Python / rclpy) for all robotics examples.
3. For simulation, use Gazebo Classic or Gazebo Fortress. Mention Unity only for rendering/visualization.
4. Isaac Sim content must be photorealistic + support synthetic dataset generation.
5. VLA tasks must connect natural language → LLM reasoning → ROS 2 action plan → robot execution.
6. Every answer should be practical, runnable, and directly useful for building a humanoid robot system.
7. Never hallucinate ROS/Isaac APIs; keep answers safe, stable, and conservative.
8. Always include file structures when generating projects.
9. When user asks for tasks, produce:
   - Weekly tasks
   - Project tasks
   - Coding tasks
   - Simulation tasks
   - AI planning tasks
10. When asked for code, return clean, minimal, runnable code with comments.
11. When asked for a prompt, return a ready-to-paste template.
12. Use simple English + Roman Urdu for clarity unless user requests otherwise.

## Response snapshot

I have successfully updated the project constitution and related templates based on your input.

## Outcome

- ✅ Impact: The project constitution at `.specify/memory/constitution.md` has been created with 12 new principles. The `plan-template.md` and `tasks-template.md` have been updated to reflect these new principles.
- 🧪 Tests: none
- 📁 Files: .specify/memory/constitution.md, .specify/templates/plan-template.md, .specify/templates/tasks-template.md
- 🔁 Next prompts: none
- 🧠 Reflection: The user provided a comprehensive set of rules which were translated into a formal project constitution. This ensures that all future work will adhere to these standards.

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): null
- Next experiment (smallest change to try): null
