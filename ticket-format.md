# Support Ticket Guidelines

This document outlines the standard format for creating and managing support tickets for the RAAIN Data Tools project.
If you don't have access to Jira, you can use this Github repository to ask questions or report any concerns.

Ideally, tickets should be created in french, if not possible in english.

⚠️ **Important** : For Jira, use the Jira markup format (see section “Jira format” below).

## Ticket Template

```text 
Title: [Brief summary of the issue or feature]

Description:

   Context/Explanation:
     [Describe here the context or detailed explanation of the problem or new feature.
     Include all relevant details that can help understand the situation.]
   
   Impacted Component:
     Provider: [NOAA | MeteoFrance | RadarToRain | InfoClimat | N/A]
     Module: [UI | API | Polling | Task | Provider | Documentation | Other]
     Specific Component: [e.g., Customer Task System, etc.]
   
   Screenshots/Visual Evidence:
     [Insert here a screenshot (GIF, image, or private link) that illustrates the issue or feature.
     Ensure the link is private and not publicly accessible.]

   Reproduction Scenario (for bugs):
       [Delete this section if ticket type is not a bug]
       Step 1: [First step]
       Step 2: [Second step]
       Step 3: [Third step]
       
       Expected Result:
           [What should happen]
       Actual Result:
           [What actually happens]
   
   Use Case or Scenario (for features):
       [Delete this section if ticket type is a bug]
       [Describe here the use case or scenario in which the new feature will be used.
       Include the necessary steps to use this feature.]

   Potential Additional Information:
       [Delete this section if useless]
       Related Tasks: [Links to related gulp tasks]
       Configuration: [Relevant configuration settings]
       Data Samples: [Links to relevant data samples]
       Additional Notes: [Add here any additional information that might be useful]
```

## Example: Bug Report

`Title: [NOAA] NEXRAD Level 2 data parsing fails for Alaska stations`

`Description:`
`Context/Explanation:`
`The NEXRAD Level 2 data parser is failing specifically for stations located in Alaska.`
`This affects our ability to process weather radar data for the entire Alaska region,`
`impacting our coverage and data analysis capabilities for this geographic area.`

    `Impacted Component:`
        `Provider: NOAA`
        `Module: Polling`
        `Specific Component: NOAARadarMeasureContainer`

    `Screenshots/Visual Evidence:`
        `Error output screenshot: [secure-link-to-screenshot]`

    `Environment:`
        `RAAIN Version: 1.1.0`
        `Node.js Version: 14.17.0`
        `Python Version: 3.8.5`
        `Operating System: Ubuntu 20.04`
        `Provider API Version: NEXRAD Level 2`

`Reproduction Scenario:`
`Step 1: Configure NOAA provider with Alaska station (PAKC)`
`Step 2: Run 'gulp NOAA-taskTestNexradDownload'`
`Step 3: Check error output`

    `Expected Result:`
        `Successful parsing and coordinate system conversion for Alaska station data`
    `Actual Result:`
        `"Invalid coordinate system" error in NOAARadarMeasureContainer`

`Acceptance Criteria:`
`[ ] Parser successfully handles Alaska region coordinate systems`
`[ ] All NEXRAD stations in Alaska can be processed`
`[ ] No coordinate system errors for any US territory`
`[ ] Documentation updated with Alaska-specific considerations`

`Additional Information:`
`Related Tasks: NOAA-taskTestNexradDownload`
`Configuration: Default NOAA provider settings`
`Data Samples: /store/local.gitignored/PAKC_sample.txt`
`Additional Notes: Similar issues might affect other non-CONUS stations`

## Best Practices

Ideally, to be created in french, if not possible in english.

1. Title Format:
    - Start with component/provider in brackets
    - Keep it concise but descriptive
    - Include key identifying information

2. Priority Guidelines:
   Critical: System-breaking issues affecting operations
   High: Major functionality issues with workarounds
   Medium: Important features or non-critical bugs
   Low: Minor enhancements or documentation updates

3. Description Quality:
    - Provide clear context
    - Include all relevant technical details
    - Link to related documentation
    - Add visual evidence when possible

## Integration

### With GitHub Issues

- Use labels corresponding to Type and Priority
- Assign milestones for tracking
- Link related pull requests
- Use project boards for status tracking

### With Jira

- Markdown are not supported using the API, prefer the Jira format (below)
- Use custom fields for Provider and Component
- Create epics for major features
- Use sprints for tracking progress
- Link related development branches 

## Jira format

Warning: Jira uses its own markup system, different from Markdown:

### Titles :
- h1. Main title
- h2. Subtitle
- h3. Sub-subtitle

### Lists :
- * List item
- Numbered list

### Formatting:
- *bold*
- _italic_
- {{code}}
- {code}code block{code}

### Links:
- link text|URL]

### Tables:
||Header 1||Header 2||
|Cell 1|Cell 2|

### Acceptance criteria:
Use simple bulleted lists:
* Criteria 1
* Criteria 2
* Criteria 3
