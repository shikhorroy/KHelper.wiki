# Troubleshooting

## Clicking Competitive Companion does nothing

Work through these checks in order.

| Check                    | How                                                                                      | Fix                                                                                                                                             |
|--------------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Is a project open?       | KHelper sends the problem to the project you used last                                   | Open a project in IntelliJ IDEA, then click the extension again                                                                                 |
| Is the server running?   | Open `http://localhost:10043/` in your browser                                           | `{"status":"healthy"}` means it runs. If the page does not load, see the next row                                                               |
| Is the port free?        | A balloon "KHelper server not started" appears when the port is in use                   | Close the other tool that uses `10043` (another IDE with KHelper, or a tool like Caide), or pick another port in **Settings > Tools > KHelper** |
| Same port on both sides? | Compare the port in **Settings > Tools > KHelper** with the extension's custom ports     | `10043` needs no setup. Any other port must be added as a custom port in Competitive Companion                                                  |
| Still nothing?           | **Help > Show Log in Files**, search `idea.log` for `KHelper` or `Competitive Companion` | Open an [issue](https://github.com/shikhorroy/KHelper/issues) with those log lines, your IntelliJ IDEA version, OS and browser                  |

Version 1.0 failed silently when the port was busy, and it created the problem in every open project. Version 2.0 shows
a message for a busy port and uses only the active project, so update first if you still use 1.0.

## Tests do not run

| Symptom                                                          | Cause                                                                    | Fix                                                                                                                                         |
|------------------------------------------------------------------|--------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `Could not load class problems....`                              | The solution did not compile, or its package does not match its folder   | Fix the compile errors. Keep the generated `package problems.<id>` line                                                                     |
| `has been compiled by a more recent version of the Java Runtime` | The project JDK is older than the Java version the code was compiled for | Use the same JDK for the project and for compiling, 11 or newer (**File > Project Structure > Project > SDK**)                              |
| `Module not found for file`                                      | The solution file is not in a source folder                              | Mark `src/main/kotlin` or `src/main/java` as **Sources** (see [KHelper Setup](KHelper-Setup))                                               |
| `Time Limit Exceeded` on a correct solution                      | Local times include class loading and a cold JIT                         | The run waits at least 10 seconds before it stops a test. A note under the verdict warns when a passing test was slower than the time limit |

## The KHelper tool window or run configuration has no icon

Icon packs such as **Material Theme UI** or **Atom Material Icons** replace IDE icons and can hide plugin icons. Turn
off the icon pack, or its option that replaces tool window icons, and restart the IDE. KHelper works the same either
way.

## Main is not generated

KHelper writes `Main.kt` or `Main.java` into the output folder after every run (default `output`, change it in
**Settings > Tools > KHelper**). If a balloon says "Failed to generate Main", its message names the cause. Usually the
solution has a compile error, or the Kotlin file has neither a `main()` function nor a `KSolution` class.
