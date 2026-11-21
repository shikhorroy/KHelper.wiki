# Installation

KHelper 2.0 needs **IntelliJ IDEA 2025.3 or newer**.

To install KHelper you have two options:

1. You can search KHelper in JetBrains Marketplace from IntelliJ IDEA (Go to `Settings > Plugins > KHelper`)

<img width="664" height="515" alt="Jetbrains Marketplace" src="https://github.com/user-attachments/assets/e9b68cc4-2c8f-43d6-b616-b052bcc1c278" />

2. Download the latest release from [here](https://github.com/shikhorroy/KHelper/releases) and install it manually
   (`Settings > Plugins > Install Plugin from Disk`)

<img width="672" height="544" alt="image" src="https://github.com/user-attachments/assets/433d6c79-28f1-46d2-8b14-c9fe362b69ca" />

# Configuration

1. **New Project**: Create a new project in IntelliJ IDEA
    * **Empty Project**: Select an empty project, provide project information and hit on Create button.

   <img width="800" height="540" alt="image" src="https://github.com/user-attachments/assets/f83e11ef-1323-405a-a56f-0a1aefec35b8" />

    * **Verification**: After project creation successful, click on KHelper icon from tool windows. It should show
      KHelper information if installed properly.

   <img width="800" height="540" alt="image" src="https://github.com/user-attachments/assets/68b84b71-48a3-4b26-8be1-ab24d0241872" />

***

2. **Toolbar (optional)**: Since 2.0, the KHelper actions are also icons in the KHelper tool window title bar, so this
   step is optional. To add them to the main toolbar too, right click on toolbar and select **Customize Toolbar**

   <img width="800" height="540" alt="Toolbar setup" src="https://github.com/user-attachments/assets/694f0c08-788d-4d5d-9fec-48ddc0e83855" />

    * **Add KHelper**: Select Right and Click on Add

   <img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/9b7d9df0-893c-4fb3-b0d9-0eff9fa375f2" />

    * **Find KHelper**: Search Khelper, Select it, Change icon to KHelper and hit on Ok

   <img width="470" height="650" alt="image" src="https://github.com/user-attachments/assets/d536b34b-f8c7-4914-82e4-1bcd3692302f" />

    * **Verification**: KHelper tool should be added on main toolbar

   <img width="800" height="540" alt="image" src="https://github.com/user-attachments/assets/b355cc0c-99a9-44ea-8ddb-f5261cdebb3e" />

***

3. **KHelper Settings**: Click on KHelper tool and click on Settings.

   <img width="951" height="535" src="https://github.com/user-attachments/assets/4e80e32d-e0c7-43b8-88de-5057a61f67e5" alt="KHelper Settings"/>

    * **Customize Settings**: You can (1) select your preferred language (Kotlin or Java), (2) set your code template or
      (3) reset it to default, (4) set your Main source generator directory.
    * Since 2.0 there is also the **Competitive Companion port** (default `10043`), with a **Reset to Default** link.
      The screenshot below still shows the 1.0 settings page.

   <img width="1080" height="620" alt="image" src="https://github.com/user-attachments/assets/22801f97-3930-413b-9013-21c44081e575" />

***

4. **Project Settings**: Create a `kotlin` (or `java`) folder as: `src/main/kotlin` (or `src/main/java`). Open Project
   Structure from `File > Project Structure`.

    * **Project**: Select (1) Project and (2) SDK should be **11 or later** (1.0 needed 21). You can set (3) Language
      level as `SDK Default`

   <img width="1080" height="620" alt="image" src="https://github.com/user-attachments/assets/1b950185-85f1-40ca-ac37-5672350db051" />

    * **Module**: Select (1) Modules, (2) Select `src/main/kotlin` or `src/main/java` (or you can select both, if you
      have both). (3) Mark as `Sources`. It should add (4) Source Folders. Click on OK.

   <img width="970" height="560" alt="image" src="https://github.com/user-attachments/assets/8b9af663-5211-4a78-8735-cc567904cc93" />

***

Congratulations! You successfully set up your KHelper plugin. 👏

Something does not work? See [Troubleshooting](Troubleshooting).