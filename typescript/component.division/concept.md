# Division Component

## Introduction

A division is a software component that implements some of the software's feature functions.

It works as independently as possible and coordinates with other components to implement features efficiently.

## Folder Name

- Use the short format `d.{division_name}` inside a miniapp or megaapp.
- Use the long format `{division_name}.division` for an independent division.

## Parts

Division content falls into three groups.

1. Development guide
2. Code
3. Tests

### Development Guide

- The `_development` folder should contain the entire guide. The guide explains how to understand, write, and edit the division.
- Read the guide when using the division or writing or editing its code.

#### Parts of the Development Guide

##### Purpose

- `purpose.canvas` should be an Obsidian canvas describing the division's purpose, whether it stands alone or belongs to a miniapp or megaapp.
- It should cover at least these three items.
  1. functional requirements
  2. feature functions
  3. responsibility
  4. others (like - data object, configurations, state, events, error , other notes , etc...)
- The canvas can include notes and diagrams that show relationships.

##### Feature Breakdown

- `features_breakdown.md` gives an overview of how the division works. It should explain how each feature function will be implemented.
- Describe implementation details and dependencies, including how the implementation gets local project resources and where it imports installed packages directly.
- It should be a Markdown file. Aim for a concise description that both people and AI can understand.

##### Working Model

- `working_model.canvas` should be an Obsidian canvas. It shows how the division's feature functions, other functions, classes, and data objects interact to implement its feature functions.

- Represent each function and class as a node with a description. The model should include these details.
  1. For each function, list its parameters with their types and descriptions. Give the return type, describe the return value, and explain how the function works.
  2. For each class, list its public properties with their types and descriptions. List its methods and describe each one as you would a function.
  3. For each data object, describe its structure and the types it contains. You can use TypeScript notation directly.

- Group functions and classes according to the division's purpose and working model.
- Use standard coloring practices.
- Connections show how components interact. Data object nodes should remain unconnected.
- Space the nodes so the diagram is easy to read.

###### Proposed External Changes

External changes are additions, edits, or removals the working model proposes outside the division's folder.

- Propose external changes only to local dependencies. A local dependency is a resource defined in the same project outside the division's folder that the division uses or plans to use. Examples include a sibling division's public API, the parent miniapp's `board.ts`, and the parent miniapp's `_import.ts`.
- Add one Canvas group labeled `Proposed External Changes` when the model proposes at least one external change. Omit the group when there are none.
- Set the group's `color` to `#a24448`.
- Place one text node per affected resource inside the group's bounds. Include all proposed changes to that resource in its node.
- In each node, name the owning component and the affected resource. State what to add, modify, or remove. Explain the benefit and name the feature or requirement it supports when applicable.

In an example shop miniapp, the checkout division needs to verify that an order is in stock before accepting it. Its `Proposed External Changes` group could include this node.

> **Public API of the inventory division (`d.inventory`)**
>
> Add `checkOrderStock(items)` to `inventoryDivision`. Checkout can check every item in the order with one call, and the inventory division keeps the stock-checking rules in one place.

##### Coding Plan

- `coding_plan.md` explains in Markdown how the division will be implemented.
- Include the division's folder structure, decisions, technology stacks, and dependencies. All four are required. The plan should also include other relevant implementation details.
- Show how local project resources cross the division boundary and where the implementation imports installed packages directly.

### Code

Division code lives within the division folder and implements its features.

### Test

Tests belong in the division's `test` folder. They cover its feature functions and other units or components.

## Standard Folder Structure

`d.{division_folder}`

- \_import.ts (file) (optional)
- \_export.ts (file) (required)
- board.ts (file) (optional)
- general file (file) (optional). A grouping folder is the preferred location for general files.
- \_feature (folder) (required)
- \_development (folder) (required)
- test (folder) (optional)
- {general folder} (folder) (optional)

## Standard Subfiles and Subfolders

The examples use `.js` paths for a setup where TypeScript emits `.js` files and the runtime requires explicit extensions in relative imports and re-exports.

### Import File (\_import.ts)

- `_import.ts` re-exports only local project resources defined outside the division, such as a sibling division's public API or the parent miniapp's shared state.
- Import installed packages directly in the files that use them.

**Example**

In the shop miniapp, the checkout division's `_import.ts` makes the sibling inventory API and the parent miniapp's shared settings available to checkout features.

```typescript
export { inventoryDivision } from "../d.inventory/_export.js";
export { shopSettings } from "../board.js";
```

A file directly in `_feature` imports those resources from `_import.ts`. If the project installs a package such as the hypothetical `order-validation`, the feature imports its values and types directly from the package.

```typescript
import { validateOrder, type Order } from "order-validation";

import { inventoryDivision, shopSettings } from "../_import.js";
```

### Export File (\_export.ts)

- `_export.ts` exposes only resources defined inside the division for use by other components.
- When importing project resources into `_export.ts`, use resources defined in the division.

- The division can export the following resources.
  1. types
  2. constants and variables
  3. feature functions

**Export Rules**

1. Export types directly.
2. All other exports should be wrapped in an object whose name matches `{divisionName}Division`.
3. Use nested objects to match the folders that group feature functions inside `_feature`.

**Example**

```typescript
export type { Something } from "./board.js";

import { featureFunctionOne } from "./_feature/feature_function_one.js";
import { featureFunctionTwo } from "./_feature/feature_function_two.js";
import { featureFunctionThree } from "./_feature/group1/feature_function_three.js";

export const divisionNameDivision = {
  featureFunctionOne,
  featureFunctionTwo,
  group1: { featureFunctionThree },
};
```

### Board File (board.ts)

- The board file holds constants, variables, types, error classes, and other resources that are global within the division.

- It does not hold any utility functions.

```typescript
/**JS DOCS */
export const CONSTANT_ONE = 2303;

/**JS DOCS */
export const CONSTANT_TWO = "flajfd";

/**JS DOCS */
export const balls = [];
```

### Development Folder (\_development)

- This folder holds all instructions and guides for developing the division's code.
- It should not contain executable code that runs as part of the division.

**Standard Folder Structure**

- `purpose.canvas` (required file) describes the division's purpose.
- `features_breakdown.md` (required file) contains the division's feature breakdown.
- `working_model.canvas` (required file) contains the division's working model.
- `coding_plan.md` (required file) contains the division's coding plan.

Use the Obsidian skill to read and edit `.canvas` files.

### Feature Folder (\_feature)

- This folder contains all feature functions, one feature function per file.
- You can use subfolders to organize feature functions.

### Test Folder (test)

- This folder contains the division's test files, including feature function tests and other tests.

### Container Folders ({container_name})

- Container folders organize the division's units and components, such as functions and classes.
- They generally contain code files and can also contain other types of files when needed.

### General File ({filename}.ts)

- A general file can contain code as well as other data.
- Prefer to place general files in a container or grouping folder. This makes the division's structure easier to understand.

- A file can go directly in the division folder if that placement makes sense, if it fits no category, or if it is the only file in its category.

## General Working Model

- The division's import and export rules apply to resources defined in the project.
- Import installed packages directly by package name or package subpath in each file that uses them. This applies to both values and types.
- Use the division's `_import.ts` for local project resources defined outside the division.
- Access a sibling division's resources through that sibling's `_export.ts`.
- In a miniapp, the division's `_import.ts` can get local project resources only from the miniapp's `_import.ts`, its `board.ts`, or a sibling division's `_export.ts`.
- Within the division, import its own resources from internal modules. Reserve the division's `_export.ts` for consumers outside the division.

- Make the division's locally defined constants, variables, types, and feature functions available to other components only through `_export.ts`.

- Export constants and variables only when there is no other option.
- Export types directly and use a wrapper object for feature functions and other resources.

- A division's main purpose is to implement feature functions. It must export those functions for use outside the division. Internally, they should be organized in the `_feature` folder.

- Variables and other resources that are global within the division should be defined in its board file. Create the file only if the division needs such resources.

## Development

A division should be developed in phases. Each phase can have multiple steps, as described in the [Development Guide](./development.md).

## Division Inside a Miniapp

-NA-

## Division Inside a Megaapp

-NA-

## Division That Exists Independently

-NA-
