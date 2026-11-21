# Competitive Companion

Install the Competitive Companion browser extension.

- Chrome: [Chrome Web Store](https://chromewebstore.google.com/detail/cjnmckjndlpiamhfimnnjmnckgghkjbl)
- Firefox: [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/competitive-companion/)

---

# Solve a Problem

* Open a project in IntelliJ IDEA first. KHelper sends the problem to the project you used last.
* Open a problem from Codeforces, e.g. [Watermelon](https://codeforces.com/problemset/problem/4/A)

* Click on the **Parse Task** Competitive Companion button
  <img width="716" height="554" alt="image" src="https://github.com/user-attachments/assets/7e399f0e-e5b3-4f62-b74b-b6f9e04bb756" />

Based on the `KHelper Settings > Preferred Language`, it will generate a `Solution` source.

e.g. Kotlin solution:

<img width="978" height="554" alt="image" src="https://github.com/user-attachments/assets/043f7020-1e16-4aa0-95cc-a9ed9914b6f4" />

or Java solution:

<img width="978" height="554" alt="image" src="https://github.com/user-attachments/assets/2209a909-ae60-4a56-b992-8473053d2adc" />

---

# Kotlin Runtime Setup

First time for Kotlin, it may ask to `Configure` Kotlin runtime. Click on Configure and select Java.

<img width="978" height="554" alt="image" src="https://github.com/user-attachments/assets/250554de-7e45-4770-abb8-e54a2af8623a" />

---

# Run & Debug

Write your solution. KHelper already created a run configuration for you. Just click Run or Debug button to run your
solution against sample test case, parsed from online judge.

Each test shows a verdict: **Accepted**, **Wrong Answer** (with input, expected and actual output), **Runtime Error**
(with the stack trace) or **Time Limit Exceeded**. In Debug mode there is no time limit, so you can stop at breakpoints
as long as you need.

---

# Test Case Management

You can click KHelper tool from the right side tool window. It will show the problem information. From here you can
manage your test cases. The toolbar, from left to right:
(1) Enable All Tests, (2) Disable All Tests, (3) Add New Test, (4) Edit, (5) Duplicate, (6) Delete

Double click a test to edit it. Duplicate puts a copy right below the selected test. The screenshot below still shows
the 1.0 toolbar.

<img width="978" height="554" alt="image" src="https://github.com/user-attachments/assets/3dcec191-89be-48e6-90df-aaa033cca889" />

---

# Submit Your Solution

After **every** run or debug, KHelper generates a `Main.kt` or `Main.java` file in your `output` directory, whether the
tests passed or not. You can submit this Main file directly on online judge. Or click **Copy Submission** in the KHelper
tool window title bar (or **Tools > KHelper**) to put it on the clipboard.