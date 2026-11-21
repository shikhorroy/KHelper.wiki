KHelper is a competitive programming plugin for **IntelliJ IDEA** that automates repetitive setup tasks and streamlines
the entire problem-solving workflow.  
The goal is simple: **spend time solving problems, not preparing projects**.

## Seamless Problem Import

- One-click problem import using the **Competitive Companion** browser extension
- Automatically fetches problem metadata and sample input/output
- Eliminates manual copy-paste from online judges

## Automatic Solution Setup

- Instantly generates solution files using your **custom code template**
- Supports both **Kotlin** and **Java**
- Ensures a consistent project structure for every problem

## Run & Debug Configuration

- Automatically creates **Run/Debug configurations**
- Execute code against sample and custom test cases
- Makes debugging fast and repeatable

## Judge-like Test Runs

- Clear verdict for every test: **Accepted**, **Wrong Answer**, **Runtime Error** or **Time Limit Exceeded**
- Each test starts with **fresh static state**, so a shared reader or a top-level `val` does not leak into the next test
- A **large stack** (256 MB) for deep recursion, like on online judges
- Output is compared like judges do: line endings and trailing spaces do not matter

## Test Case Management

- **Add, edit, duplicate and delete** test cases inside IntelliJ IDEA
- Turn single tests or all tests on and off
- Line breaks in test input are visible in the table; hover a cell to see the full text

## Source Code Management

- Detects existing solution files and asks before overwriting
- After **every run**, generates one merged **Main** file with your solution and the project code it uses
- Keeps the workspace clean and predictable

## Easy Submission Workflow

- **Copy Submission** puts the merged Main file on the clipboard at any time
- Open the problem statement in the browser instantly

## Quick Actions

- Icons in the KHelper tool window title bar: **open source**, **open in browser**, **copy submission**, **delete
  problem** and **settings**
- The same actions in **Tools > KHelper**, in the same order

## Theme Support

- Fully compatible with **Light** and **Dark** IDE themes
- Maintains readability and visual clarity in all environments
