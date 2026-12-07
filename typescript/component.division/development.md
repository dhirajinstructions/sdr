# Development of a Division

## Introduction

Division development should proceed in phases. Repeat them as needed until the division meets its functional requirements and serves the software's overall purpose.

## Phases

1. Planning Phase
2. Coding Phase
3. Testing Phase

## Planning Phase

Create the development guide in the division's `_development` folder. It covers the division's purpose, required features, and implementation details. Follow the four steps in order and revisit earlier steps as needed.

### 1. Purpose Definition

For a new division, start with the user's requirements. Read each of the following inputs that applies and exists.

1. The parent component's `working_model` (the parent may be a miniapp)
2. The parent component's other development guides
3. This division's development guide
4. This division's folder structure
5. A sibling division's development guide

If a missing input leaves a requirement unclear, ask the user to clarify that requirement.

Create `purpose.canvas` using the [purpose format](./concept.md#purpose). Use the Obsidian skills to read and edit this canvas. It guides the feature breakdown.

### 2. Feature Breakdown

Read `purpose.canvas`. Review the feature functions, functional requirements, and division responsibility. Consider any other information in the file.

Write `features_breakdown.md` to explain how each feature function will be implemented. Follow the [feature breakdown format](./concept.md#feature-breakdown).

### 3. Working Model Definition

Read the division's `features_breakdown.md`, `purpose.canvas`, and any other related or referenced information.

Create `working_model.canvas` using the [working model diagram structure](./concept.md#working-model). Use the Obsidian skills to read and edit this canvas.

1. Break the logic into functions, classes, and data objects.
2. Prefer layers for internal functions and classes so they are easier to understand and change. You may use another structure if it suits the division better.
3. Always try to group functions and classes.
4. Prefer reusing existing public interfaces. Limit proposed external changes to the division's local dependencies. Within that scope, you must propose a change when it meets both conditions below.
   - The change follows sound software engineering practices, any coding conventions defined for the project, and the [TypeScript SDR](../overview.md).
   - The change improves both efficiency and effectiveness, or it makes the code easier to understand and organize.

   When designs offer the same benefits, prefer fewer and smaller external changes. Record every proposed external change using the [Proposed External Changes rules](./concept.md#proposed-external-changes).

### 4. Coding Plan Definition

Use all four inputs to write the coding plan.

1. The division's `working_model.canvas`
2. The division's `features_breakdown.md`
3. The division's `purpose.canvas`
4. Any available project details

Write `coding_plan.md` in Markdown. Follow the rules in the [Division Concept](./concept.md#coding-plan), including its requirements for folder structure, design decisions, technology stacks, and dependencies.

## Coding Phase

Use the guide in `_development` to create the division's code files and write or generate the code. Follow the folder and file structure in `coding_plan.md`.

Apply the [division import and export rules](./concept.md#general-working-model) to local project resources. Import installed packages directly in the files that use them.

## Test

The SDR does not yet define the steps for this phase.

## Note for AI

Act as experienced senior developer to suggest and make any changes in division.
