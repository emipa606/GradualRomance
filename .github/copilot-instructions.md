# GitHub Copilot Instructions for Gradual Romance (Continued) Mod

## Mod Overview and Purpose

Gradual Romance (Continued) is an update to Nationality's mod, aiming to completely overhaul the relationship system in RimWorld. The mod adds new interactions, introduces additional romance stages, and changes how attraction is calculated. It is currently in alpha and may not be compatible with other relationship mods.

## Key Features and Systems

### New Interactions
1. **Flirt**: Pawns can flirt with each other in various ways, influenced by their personality and traits. Successful flirts encourage courting, while failed ones discourage it.
2. **AskToMoveIn**: After spending time together, pawns can ask each other to move in, even if they are already in a relationship.

### New Romance Stages
- **Lovebuddies**: Purely physical relationships.
- **Sweethearts**: Go out on dates but aren't ready for romance.
- **Paramours**: Engage in romantic activities but aren't formally dating.
- **Lovefriend**: More serious than paramours but not ready to live together.
- **Lovers**: Engage in all romantic activities and are ready to live together.

### Overhauled Attraction Calculation
Attraction is now influenced by a wide range of factors, configurable through XML. Pawns consider physical appearance, wealth, popularity, and similar outlooks when calculating attraction.

### Alien Integration
The mod automatically patches humanoid aliens if they don't already have a custom configuration.

### Load Order
- Load after Psychology and Hugslib.

## Coding Patterns and Conventions

### C# Files
- **AgeCalculationUtility.cs**: Contains methods for calculating maturity and maturity factors.
- **AttractionCalculator.cs**: Base class for attraction calculations.
- **AttractionCalculators/**: Contains specific attraction calculator classes for various factors like age difference, abilities, and beauty.

### XML Files
- **Defs/**: Contains various definition files such as AttractionFactorDefs, FlirtReactionDefs, TaleDefs, and ThoughtDefs.

## XML Integration

XML files are crucial for configuring various aspects of the mod, such as attraction factors, flirt reactions, and thoughts. These files are located in the `Defs/` directory.

### Example XML Snippet
xml
<Def>
    <defName>Gradual_Romance_AttractionFactorCategoryDef</defName>
    <label>Age Difference</label>
    <description>Calculates attraction based on age difference.</description>
</Def>


## Harmony Patching

The mod uses Harmony for patching existing RimWorld code to integrate new features. Harmony patches are used to modify the behavior of vanilla game methods without altering the original codebase.

### Example Harmony Patch
csharp
[HarmonyPatch(typeof(RelationshipManager), "StartInteraction")]
public static class StartInteractionPatch
{
    public static void Postfix(Pawn initiator, Pawn recipient)
    {
        if (initiator.IsFlirting(recipient))
        {
            // Custom flirting logic
        }
    }
}


## Suggestions for Copilot

1. **XML Definitions**: When generating XML content, ensure it aligns with the existing structure and conventions used in the mod.
2. **Harmony Patches**: When suggesting Harmony patches, include comments explaining the purpose and impact of the patch.
3. **Code Reusability**: Encourage the use of existing utility classes and methods to promote code reusability and maintainability.
4. **Testing**: Always include test cases to ensure the new features work as expected, especially when modifying existing behavior.

By following these guidelines, you can contribute effectively to the Gradual Romance (Continued) mod, ensuring that new features integrate smoothly with existing systems and maintain the mod's quality and functionality.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

