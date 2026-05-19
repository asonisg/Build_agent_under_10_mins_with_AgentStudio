Hands On Lab

19th May, 2026

Cloudera Inc. 2026

Version: 5

Do Not Distribute

# Before You Begin

This lab is **instructor guided.** Please follow along with your
instructor.

**Every lab is independent.** If you don't manage to complete one it
will not stop you completing the rest. If you need help please raise
your hand and an instructor will assist you.

To **review this lab at home** with click by click directions please
check out our guided tour:
[[https://app.getreprise.com/launch/W6G3ON6/]{.underline}](https://app.getreprise.com/launch/W6G3ON6/)

Getting Started

**User assignment**:

Instructor will share your user assignment with you before getting
started with the hands on lab

**Login Credentials and URL:**

[Shared ahead of the HoL or during the Session.]{.mark}

# Getting to the lab

**Step 1:** Login with above login URL and that should bring you to
below screen as shown in step-2.

**Step 2:** If there are any pop up's for today's lab, just dismiss
them. You'll see the following screen. Click on Cloudera AI.

![](./images/media/image6.png){width="6.5in"
height="2.2916666666666665in"}

**Step 3:** From the earlier step, you were given the workspace. Makes
you pick the right workspace.

Click into the workspace based on your username. Please do not select
any other workbench as this could disturb the workload management.

> ***user 001 to user030 -\> hol-ml-wb01***
>
> ***user 031 to user060 -\> hol-ml-wb02***

![](./images/media/image47.png){width="6.5in"
height="3.013888888888889in"}

You will see your project. Click into it. (ensure that the project
number is matching with your user name) (example user001 -\>
AgentLab-001)

![](./images/media/image8.png){width="6.5in" height="2.625in"}

Using the left navigation pane, click on Agent
Studio![](./images/media/image37.png){width="3.7749704724409447in"
height="3.678176946631671in"}

Clicking on Agent Studio should bring you to the screen below and click
on option "Dont show this again", then get started (Below is the welcome
screen to Agent Studio and there is a possibility that this screen might
not show up. If you don't see this screen skip to next step)

![](./images/media/image11.png){width="6.5in"
height="3.0416666666666665in"}

**Awesome! We're set to go!**

# Lab1: Basic Calculator and Introduction

Lets walk through the following steps

**Step 1:** Click on "Create workflow"

![](./images/media/image5.png){width="6.5in"
height="2.8472222222222223in"}

**Step 2:** Provide Workflow Name "**Lab1: Calculate**"

![](./images/media/image26.png){width="6.5in" height="3.875in"}

**Step 3:** Add your first agent
![](./images/media/image49.png){width="5.4835903324584425in"
height="6.828125546806649in"}

**Step 3:** Generate Agent Prompt with "Generate with AI"
option![](./images/media/image45.png){width="6.5in"
height="3.8333333333333335in"}

**Step 4:** Enter the following, then click on the blue button.

***Prompt = "You are an expert at calculating financial formulas"***

![](./images/media/image19.png){width="6.5in"
height="3.2777777777777777in"}

Hit "**Apply suggestions**"
![](./images/media/image35.png){width="6.5in"
height="4.263888888888889in"}

**Step 5:** Select the LLM Model as shown below:
![](./images/media/image43.png){width="6.5in"
height="4.986111111111111in"}

**Step 6:** Hit "**create agent**" followed by clicking close and
"**Close**"![](./images/media/image17.png){width="6.5in"
height="4.03125in"}

![](./images/media/image39.png){width="6.5in"
height="4.069444444444445in"}

**Step 6:** Hit "**Save & Next**"
![](./images/media/image51.png){width="5.833333333333333in"
height="3.627136920384952in"}

**Step 7:** Hit "**Add Your First Task**" and populate the Task
Description, Expected Output and
Agent![](./images/media/image20.png){width="4.579648950131234in"
height="4.104166666666667in"}

> **Task Description**

- "You calculate the NPV of a cashflow with the Future Value: {FV}, Time
  Period: {years}, and Discount Rate: {discount}. Show your work"

> **Expected Output**

- "The steps to calculate the NPV and the final result"

> **Select Agent**

- Choose the Agent you Deployed Previously

**Step 8:** Hit Add Task and Save & next
![](./images/media/image9.png){width="6.5in"
height="7.055555555555555in"}

Now, keep values on in configuration and hit "**Save & Next**"
![](./images/media/image12.png){width="6.5in"
height="3.5555555555555554in"}

**Step 10:** Leave all the setting as is under the Configure and Under
test, enter the following

  -----------------------------------------------------------------------
  **FV** (Future Value)               **5000**
  ----------------------------------- -----------------------------------
  **years**                           **4.5**

  **discount** (interest rate)        **6.5**
  -----------------------------------------------------------------------

![](./images/media/image48.png){width="6.5in"
height="3.263888888888889in"}

**Then hit "run workflow"**![](./images/media/image22.png){width="6.5in"
height="4.638888888888889in"}

![](./images/media/image44.png){width="6.484375546806649in"
height="3.7053576115485565in"}

**Step 11:** Test Website

[[https://www.calculator.net/present-value-calculator.html]{.underline}](https://www.calculator.net/present-value-calculator.html)

![](./images/media/image18.png){width="6.5in" height="4.25in"}

**Notice the Discrepancies - Can you explain why they would be off?**

**Step 12:** We will proceed to the next lab. But please note that we
are into the testing phase of the workload and if we click on "Save &
next" - this would give an option to deploy this workflow as an
application. But due to time constraints we will not be able to deploy
this workflow. Let's move into the next lab. Here is the screen capture
for your easy reference. **DO NOT CLICK ON DEPLOY**

# Lab2: Calculate With Tools

**Step 1:** Navigate back to the Agent Studio Home Page
![](./images/media/image2.png){width="6.390625546806649in"
height="3.238347550306212in"}

If you see below screen then click on Get Started. If not proceed to
next step![](./images/media/image41.png){width="6.484375546806649in"
height="3.75411198600175in"}![](./images/media/image24.png){width="6.5in"
height="3.4722222222222223in"}

**Step 2**: Click onto the "View
All"![](./images/media/image27.png){width="6.5in"
height="3.0694444444444446in"}![](./images/media/image36.png){width="6.5in"
height="3.5416666666666665in"}

**Step 3**: Click on "Lab2:
CalculateWithTools"![](./images/media/image34.png){width="6.5in"
height="3.5in"}

**Step 4**: Click on "Actions" and "Create workflow from
Template"![](./images/media/image23.png){width="6.5in"
height="3.4722222222222223in"}
![](./images/media/image21.png){width="6.5in" height="3.5in"}

**Step 5**: Select "Pencil" option for the "Financial Modeling
Specialist"![](./images/media/image46.png){width="6.5in"
height="3.3472222222222223in"}![](./images/media/image38.png){width="6.5in"
height="3.5833333333333335in"}

**Step 6**: Lets Click the Calculator Tool being used by the Agent to
ensure it will return the correct
calculation![](./images/media/image7.png){width="6.5in"
height="3.486111111111111in"}

**Step 7**: Review the Tool

- Note the tool\'s name, review the code for missing custom logic, and
  check the Requirements.txt for necessary Python libraries.

![](./images/media/image30.png){width="6.5in"
height="3.4583333333333335in"}

**Step 8:** Adjust the Existing Tool Code (Please Note this will Open a
Popup Window and do not close the existing page). Click the Edit
Icon.![](./images/media/image42.png){width="6.5in" height="3.5in"}

**Step 9:** Now a new Tab should open showing the associated file. Click
on the "Pencil" icon for the [[tool.py]{.underline}](http://tool.py) to
open and review the code ![](./images/media/image1.png){width="6.5in"
height="1.6805555555555556in"}

**Step 10**: Here is how an integrated IDE should look
like.![](./images/media/image16.png){width="6.5in"
height="3.2083333333333335in"}

**Step 11**: Ensure you have the [[Tool.py]{.underline}](http://tool.py)
open by checking the top left hand corner and replace all existing code
with the code below (i.e. Copy and Paste - See Next Page).
![](./images/media/image29.png){width="6.5in"
height="1.0555555555555556in"}

\"\"\"

Tool to calculate the Present Value (PV) of a future sum of money.

\"\"\"

from pydantic import BaseModel, Field

import json

import argparse

class UserParameters(BaseModel):

\"\"\"

Parameters used to configure a tool. This may include API keys,

database connections, environment variables, etc.

\"\"\"

pass

class ToolParameters(BaseModel):

\"\"\"

Arguments of a tool call. These descriptions help the AI Agent

understand what data it needs to extract and pass to this tool.

\"\"\"

FV: float = Field(description=\"Future Value (FV) of the money\")

years: float = Field(description=\"Number of periods or years\")

discount: float = Field(description=\"Discount or interest rate as a
percentage (e.g., pass 4.5 for 4.5%)\")

def run_tool(config: UserParameters, args: ToolParameters) -\> dict:

\"\"\"

Main logic to calculate Present Value.

Formula: PV = FV / (1 + r)\^n

\"\"\"

\# Convert the percentage rate to a decimal for the formula

rate_decimal = args.discount / 100.0

\# Calculate Present Value

pv = args.FV / ((1 + rate_decimal) \*\* args.years)

\# Calculate Total Interest for extra context

total_interest = args.FV - pv

\# Return a dictionary so the calling Agent gets structured data

return {

\"present_value\": round(pv, 2),

\"total_interest\": round(total_interest, 2)

}

OUTPUT_KEY=\"tool_output\"

if \_\_name\_\_ == \"\_\_main\_\_\":

parser = argparse.ArgumentParser()

parser.add_argument(\"\--user-params\", required=True, help=\"JSON
string for tool configuration\")

parser.add_argument(\"\--tool-params\", required=True, help=\"JSON
string for tool arguments\")

args = parser.parse_args()

\# Parse JSON into dictionaries

config_dict = json.loads(args.user_params)

params_dict = json.loads(args.tool_params)

\# Validate dictionaries against Pydantic models

config = UserParameters(\*\*config_dict)

params = ToolParameters(\*\*params_dict)

\# Run the tool and print the output

output = run_tool(config, params)

\# Printing as a JSON string makes it easier for Agents to parse the
result

print(OUTPUT_KEY, json.dumps(output))



**Step 12: Ensure your changes have been saved**

Although the document is likely to have saved automatically, follow
these steps to confirm:

1.  Select File.

2.  Select Save.

![](./images/media/image4.png){width="6.5in"
height="1.1805555555555556in"}

**Step 13**: Close the Tab and Return to the Agent Studio's Page

![](./images/media/image25.png){width="6.5in"
height="3.5277777777777777in"}

**Step 14:** Refresh the Tool and validate that the change changes are
present ![](./images/media/image32.png){width="6.5in"
height="3.4583333333333335in"}

**Step 15**: Save the Tool

![](./images/media/image33.png){width="6.5in"
height="3.513888888888889in"}

**Step 16**: Close the Tool
![](./images/media/image40.png){width="6.5in"
height="3.5277777777777777in"}

**Step 17**: Save the Agent
![](./images/media/image15.png){width="6.5in"
height="3.513888888888889in"}

**Step 18**: Close the Agent
![](./images/media/image3.png){width="6.484375546806649in"
height="3.5074081364829395in"}

**Step 19**: No Further Changes Required "Save & Next" until you reach
the "Test" Page![](./images/media/image13.png){width="6.5in"
height="3.388888888888889in"}![](./images/media/image28.png){width="6.5in"
height="3.4027777777777777in"}

**Step 20**: Validate your Agent now returns the correct results

  -----------------------------------------------------------------------
  FV (Future Value)                   5000
  ----------------------------------- -----------------------------------
  years                               4.5

  discount (interest rate)            6.5
  -----------------------------------------------------------------------

![](./images/media/image14.png){width="6.5in"
height="3.388888888888889in"}![](./images/media/image50.png){width="6.5in"
height="3.388888888888889in"}

![](./images/media/image18.png){width="6.5in" height="4.25in"}

**Step 21**: Lab2 is complete Navigate back to the Agent AI Home
Page![](./images/media/image10.png){width="6.5in"
height="3.3472222222222223in"}
![](./images/media/image31.png){width="6.5in"
height="3.3333333333333335in"}

# 
