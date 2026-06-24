# Grouping Selectors — Exercise Solution

This repository contains my completed solution for the "Grouping Selectors" exercise from The Odin Project foundation path. The objective of this project was to practice DRY (Don't Repeat Yourself) CSS architecture by combining shared element rules into a single grouping selector while isolating unique properties using separate utility classes.

## 🚀 The Solution Approach
To hit the styling metrics for both elements efficiently, I structured the rules by balancing shared attributes with unique class identifiers:

* **Grouping Selector**: Combined both unique classes with a comma separated rule to simultaneously apply the shared `28px` typography framework, `Helvetica` and `Times New Roman` fonts, and the `sans-serif` fallback.
* **Unique Classes**: Separated individual style blocks to target the first element's distinct black background/white text setup and the second element's isolated yellow background design independently.

## 🔍 Validation & Outcome
The solution cleanly meets the following structural checks:
* Assigned a distinct, unique class attribute to each element in the markup.
* Leveraged grouped selectors to maintain clean, non-repetitive stylesheet rules.
* Configured isolated block logic for styles specific to each element.

### Final Layout Outcome
The final layout rendering can be verified via the screenshot repository asset:

![Project Solution Screenshot](solution/solution.png)