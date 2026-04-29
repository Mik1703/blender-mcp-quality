# Blender MCP Project

This project uses the **blender-mcp** MCP server to control Blender 5.1 via AI.

## Critical Rules

When working with Blender through any MCP tool (`execute_blender_code`, `get_scene_info`,
`get_object_info`, `get_viewport_screenshot`), you MUST load and follow the
`blender-mcp-quality` skill. This skill contains mandatory validation scripts,
polygon budgets, and correct Blender 5.1 API patterns.

**Before modeling**, follow the pre-modeling planning checklist from Section 0
of the skill (anatomy inventory, proportion estimation, build order).

**Never skip the post-creation validation step.** Run the validation script from
Section 1 of the skill after every creation or modification.

**After completing a scene**, run the six-side structured inspection protocol
from Section 11.2 to catch hidden defects.
