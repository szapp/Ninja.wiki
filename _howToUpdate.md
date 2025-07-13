# Ninja versioning

Ninja's version consists of a triplet `B.M.MI`, where `B` is the base version, `M` is the major version and `MI` is the
minor version.

- The minor version reflects the Ninja-specif LeGo version also found in `LeGo.d`.
- The major version reflects changes in the Ninja code itself.
- The base version holds no meaning and increases after the major version reaches 9. Alternatively it may signify breaking changes.

For technical reasons, the base and major version cannot exceed single digits. That means a major version 9 forces a
base version bump on the next major update and a reset of the major version to 0. Unlike the majors version, the minor
version (Ninja-specific LeGo version) increments without ever resetting.

The versioning is semi-automated by the GitHub workflow "release" in the
[szapp/Ninja](https://github.com/szapp/Ninja) repository with the two exceptions.

1. The Ninja-specific LeGo triplet has to be maintained in the LeGo scripts, see steps below.
2. The base version does not automatically update. When the major version is 9, see steps below.

# Release a new Ninja version

Walk through this check list in the specific chronological order.  
&nbsp;

<table><td>

**Contents**  

[Are there changes in Ikarus?](#are-there-changes-in-ikarus)  
&nbsp;&nbsp;&nbsp;&nbsp;[Update changes for all game versions](#update-changes-for-all-game-versions)  
&nbsp;&nbsp;&nbsp;&nbsp;[If a new version is to be released](#if-a-new-version-is-to-be-released-for-ikarus)  
[Are there changes in LeGo?](#are-there-changes-in-lego)  
&nbsp;&nbsp;&nbsp;&nbsp;[Update changes for all game versions](#update-changes-for-all-game-versions-1)  
&nbsp;&nbsp;&nbsp;&nbsp;[If a new version is to released](#if-a-new-version-is-to-be-released-for-lego)  
&nbsp;&nbsp;&nbsp;&nbsp;[Integrate changes into Ninja-specific LeGo scripts](#integrate-changes-into-ninja-specific-lego-scripts)  
[Are there changes in Ikarus or LeGo?](#are-there-changes-in-ikarus-or-lego)  
[Are there changes in Ninja?](#are-there-changes-in-ninja)  
[Release Ninja](#release-ninja)  
&nbsp;&nbsp;&nbsp;&nbsp;[1. Adjust the changelog](#1-adjust-the-changelog)  
&nbsp;&nbsp;&nbsp;&nbsp;[2. Trigger the version bump and automatic release](#2-trigger-the-version-bump-and-automatic-release)  
&nbsp;&nbsp;&nbsp;&nbsp;[3. Update Checksums](#3-update-checksums)  
&nbsp;&nbsp;&nbsp;&nbsp;[4. Update Spine](#4-update-spine)  
&nbsp;&nbsp;&nbsp;&nbsp;[5. Write release post in WoG](#5-write-release-post-in-wog)</td></table>

## Are there changes in Ikarus?

### Update changes for all game versions

1. Navigate to the directory "Ikarus" in the terminal.
2. Pull the latest changes from the branches master and gameversions.
    ```bash
    git checkout master
    git pull
    git checkout gameversions
    git pull
    ```
3. Merge the latest changes from master into the gameversions branch.
    ```bash
    git merge master --no-ff
    ```
4. If any changes are merged (i.e. the branches are not on par), copy them to the two extra Gothic file trees.
5. Also check for any memory or class dependent changes that need to be ported to the two extra Gothic binaries.
6. Once the gameversions branch is cleaned and is up-to-date with the master branch, push the changes.
    ```bash
    git push
    ```

### If a new version is to be released for Ikarus

1. Checkout the master branch.
    ```bash
    git checkout master
    ```
2. Bump the version number in Ikarus.d around lines 6 **and** 149 and commit and push the changes.
    ```bash
    git add Ikarus.d
    git commit -m "Bump version number"
    git push
    ```
3. Add an annotated tag to the commit.
    ```bash
    git tag -a v1.2.X
    ```
   This will open the default editor (or vim). There, add bullet points to summarize the version. This is how it was
   handled for the previous versions of Ikarus.
    ```
    Ikarus 1.2.X

     - Commit messages
     - of this
     - version
    ```
4. Push the tag to the repository.
    ```bash
    git push origin v1.2.X
    ```
5. Now merge the version bump into the gameversions branch.
    ```bash
    git checkout gameversions
    git merge master --no-ff
    ```
6. After confirming the commit message and changes, push the changes.
    ```bash
    git push
    ```
7. On GitHub navigate to the [releases page](https://github.com/Lehona/Ikarus/releases) and download the zip-archive of
   the previous release. Prepare a new zip-archive just like it.
8. On the [releases page](https://github.com/Lehona/Ikarus/releases) click "Draft a new release" and select the new tag
   in the dropdown menu "Choose a tag". Upload the zip archive and press "Publish release" without specifying a title or
   body.
9. Write a release post in the [Ikarus thread](https://forum.worldofplayers.de/forum/threads/1299679).
   Follow this template.  
   Title:
    ```
    Ikarus 1.2.3
    ```
   Body (be sure to replace all occurrences of "1.2.X" and replace the bullet points with a German changelog):
    ```
    Über die letzten Jahre haben sich einige Ausbesserungen an Ikarus angesammelt und wir möchten Version [b]1.2.X[/b] vorstellen. Größtenteils handelt es sich um interne Verbesserungen um seltenen Abstürzen entgegen zu wirken, kleine Fehler auszumerzen oder die Kompatibilität zu erhöhen.

    Folgende Verbesserungen wurden eingebaut (click [url=https://github.com/Lehona/Ikarus/releases/tag/v1.2.X]here[/url] for English):[LIST][*]Stichpunkt 1
    [*]Stickpunkt 2
    [*]Stichpunkt 3[/LIST]Für die Arbeite mit Ikarus ändert sich dadurch nichts. Aufgrund der vielen Fixes ist die Aktualisierung sehr zu empfehlen.

    Heruntergeladen können die Skripte zu [b]Ikarus 1.2.X[/b] hier: [url]https://github.com/Lehona/Ikarus/releases/tag/v1.2.X[/url]

    Vielen Dank an alle, die vor und hinter den Kulissen an den Korrekturen mitgearbeitet haben.

    Ich würde an dieser Stelle einen Moderatoren bitten, den Einleitungspost vom Ikarus-Thread mit dem Download-Link zur Version 1.2.3 zu ergänzen. Vielen Dank!
    ```

Ikarus does not require a Ninja-specific version. Hence there are no further steps to integrate it, aside from the instructions further below.

## Are there changes in LeGo?

### Update changes for all game versions

1. Navigate to the directory "LeGo" in the terminal.
2. Pull the latest changes from the branches stable, dev, and gameversions.
    ```bash
    git checkout dev
    git pull
    git checkout stable
    git pull
    git checkout gameversions
    git pull
    ```
3. Merge the latest changes from dev into the gameversions branch.
    ```bash
    git merge dev --no-ff
    ```
4. If any changes are merged (i.e. the branches are not on par), copy them to the two extra Gothic file trees.
5. Also check for any memory or class dependent changes that need to be ported to the two extra Gothic binaries.
6. Once the gameversions branch cleaned and is up-to-date with the dev branch, push the changes.
    ```bash
    git push
    ```

### If a new version is to be released for LeGo

1. Checkout the dev branch.
    ```bash
    git checkout dev
    ```
2. Bump the version number in LeGo.d around line 16 and commit and push the changes.
    ```bash
    git add LeGo.d
    git commit -m "Bump version number"
    git push
    ```
3. Merge the version bump into the stable branch.
    ```bash
    git checkout stable
    git merge dev --no-ff
    ```
4. After adjusting the commit message and confirming the changes, push them.
    ```bash
    git push
    ```
5. Add an annotated tag to the commit.
    ```bash
    git tag -a v2.X.X -m "LeGo 2.X.X"
    ```
6. Push the tag to the repository.
    ```bash
    git push origin v2.X.X
    ```
7. Now merge the version bump into the gameversions branch.
    ```bash
    git checkout gameversions
    git merge dev --no-ff
8. After confirming the commit message and changes, push the changes.
    ```bash
    git push
    ```
9. On GitHub navigate to the [releases page](https://github.com/Lehona/LeGo/releases) and download the 7z-archive of the
   previous release. Prepare a new 7z-archive just like it, including the textures.
10. On the [releases page](https://github.com/Lehona/LeGo/releases) click "Draft a new release" and select the new tag in
   the dropdown menu "Choose a tag" and follow this template.  
   Release title:
    ```
    LeGo 2.X.X
    ```
   Body (drop/adjust commit messages. Contributors are mentioned elsewhere):
    ```
    - commit message 1
    - commit message 2
    - commit message 3
    ```
   Upload the 7z-archive and press "Publish release".
11. Write a release post in the [LeGo thread](https://forum.worldofplayers.de/forum/threads/1505251).
   Follow this template.  
   Title: None  
   Body (be sure to replace all occurrences of "2.X.X" and replace the bullet points with a German changelog):
    ```
    [size=3][url=https://github.com/Lehona/LeGo/releases/tag/v2.X.X]LeGo 2.X.X[/url][/size]

    [LIST]
    [*][b]Wichtige Änderung 1[/b]
    [*][b]Wichtige Änderung 2[/b]
    [*][b]Wichtige Änderung 3 (Dank an XXXXXX)[/b]
    [*]Weitere Änderung 1
    [*]Weitere Änderung 2 (Dank an XXXXXX)
    [*]Weitere Änderung 3
    [/list]
    ```

### Integrate changes into Ninja-specific LeGo scripts

The changes (whether releasing a new LeGo version or not) need to be integrated into the Ninja-specific LeGo scripts.

1. Navigate to the directory "NinjaLeGo" in the terminal.
2. Make sure the correct branch is selected and up-to-date.
    ```bash
    git checkout ninja
    git pull
    ```
3. Only(!) fetch the relevant branch from the Lehona/LeGo.
    ```bash
    git fetch lego gameversions
    ```
4. Merge the upstream changes into the local branch.
    ```bash
    git merge lego/gameversions --no-ff
    ```
    If there is a new LeGo version, there will be a merge conflict in LeGo.d about the version number.
5. Carefully inspect the changes and adjust what is necessary for compatibility in the Ninja-specific version.
6. Bump version number (increase the triplet) in LeGo.d around line 18, e.g. "N014" to "N015".
7. Bump the version.
    ```bash
    git add LeGo.d
    git commit -m "Bump Ninja-specific version number"
    git push
    ```
8. Push a non-annotated tag, where `XXX` is the version triplet.
    ```bash
    git tag XXX
    git push origin XXX
    ```

## Are there changes in Ikarus or LeGo?

1. Navigate to the directory "Toolkit" in the terminal.
2. Make sure the latest changes are reflected locally.
    ```bash
    git pull
    ```
3. Update the submodules of [Lehona/Ikarus@gameversions](https://github.com/Lehona/Ikarus/tree/gameversions) and
   [szapp/NinjaLeGo@ninja](https://github.com/szapp/NinjaLeGo/tree/ninja).
    ```bash
    git submodule update --remote
    ```
4. Commit the changes and specify whether updating LeGo and/or Ikarus in the commit message.
    ```bash
    git commit -am "Update Ikarus/LeGo"
    git push
    ```  
5. The new Toolkit version is release by adding a new annotated tag based on the Ninja-specific LeGo version, e.g. "16.0":
    ```bash
    git tag -a vXXX.0 -m "Version XXX.0"
    git push origin vXXX.0
    ```
   This will trigger the Github release and deployment to Steam automatically.
6. Write a brief release post in the [Toolkit thread](https://forum.worldofplayers.de/forum/threads/1632399).
   Follow this template.  
   Title: Version XXX
   Body (be sure to replace all occurrences of "XXX"):
    ```
    [size=3][url=https://github.com/szapp/Toolkit/releases/tag/vXXX.0]Toolkit XXX[/url][/size]

    Die neusten Änderungen von Ikarus und LeGo sind kompatibel für modular Mods aufgenommen worden.

    Aktueller Download über [Spine](https://clockwork-origins.com/spine/), im Steam Workshop von [Gothic 1](https://steamcommunity.com/sharedfiles/filedetails/?id=3524697500) und [Gothic 2](https://steamcommunity.com/sharedfiles/filedetails/?id=3524696788) oder auf [GitHub](https://github.com/szapp/Toolkit/releases).
    ```
7. Finally upload the new version to Spine
  1. Download the and unzip the generated release from GitHub to obtain the Toolkit.vdf.
  2. Open Spine and navigate to the tab "Entwickler" in the top menu and open the "Mnagement" dialog (CTRL+M).
  3. Select Ninja and then click on the tab "Moddateien".
  4. Click the Plus "+" and add the Toolkit.vdf. Enter "Data" in the directory prompt.
  5. Click on "Hochladen" to upload the files.
  6. Adjust the version number above and press "Abschicken".
  7. In the dialog adjust the checkmark to mark as game save compatible but leave the release notes empty.
  8. Double check the new release by exiting out of Spine and restarting it. It should prompt for an update.

## Are there changes in Ninja?

No extra steps have to be taken.
Be sure to build Ninja locally to check for built errors and to verify the byte lengths.

1. Navigate to the directory "Ninja" in the Windows CMD(!) terminal.
2. Run the make command to trigger the build pipeline.
   ```cmd
   make
   ```

If the current major version is 9 (e.g. 3.9.16), then the base version bump needs to be manually prepared:

1. Navigate to the directory "Ninja" in the terminal.
2. Make sure the local files are up-to-date.
    ```bash
    git pull
    ```
3. Increment the base version and set the major version to -1 (not 0!) in metadata. For an example, see this
   [commit](https://github.com/szapp/Ninja/commit/0956f934364904f00a7b8b51acdb03b015b2277c).
4. Commit the changes.
    ```bash
    git add metadata
    git commit -m "Prepare to increase base version"
    git push
    ```

## Release Ninja

After completing all the steps above, continue on GitHub in the repository
[szapp/Ninja](https://github.com/szapp/Ninja).

### 1. Adjust the changelog

1. Navigate to the "[Wiki](https://github.com/szapp/Ninja/wiki)" tab and find the
   [Changelog page](https://github.com/szapp/Ninja/wiki/Changelog).
2. Edit the page and add a section at the top with the next expected version and correct date format.
3. Add the changes mimicking the format of the previous changelogs.

### 2. Trigger the version bump and release preparation

1. Navigate to the "[Actions](https://github.com/szapp/Ninja/actions)" tab and click on
   "[release](https://github.com/szapp/Ninja/actions/workflows/release.yml)" in the left navigation pane.
2. In the appearing banner click on "Run workflow".
3. For changes in Ninja select "Yes", if only updating Ikarus/LeGo select "No" for and click "Run workflow".
   A prior dry-run can help to confirm the correct version number by inspecting the workflow run summary output.
4. The workflow bumps the version number and release year in metadata in a commit.
5. It then drafts a release.
6. In order to build a signed release, pull the changes (the version bump commit) locally.
    ```bash
    git pull
    ```
7. Start the Certum software "SimplySign Desktop" which should start in the tray.
8. Right click on the tray icon and select "Connect to SimplySign".
9. Enter the token obtained from the SimpySign app on the phone. This will load and activate the certificate.
10. Open the "Developer Command Prompt for VS 2022" (or similar year) as it contains the signtool.
11. Navigate back to the Ninja directory and run the build command. Remake may be useful to ensure a clean start.
    ```CMD
    make remake
    ```
12. This will build and sign all DLLs and the setup as well as the packaged uninstall executable.
13. The GitHub release draft is not published yet.
14. Before publishing the release, edit the previous release and un-comment the outdated note at the top.
15. Edit the release draft and attach the freshly built Ninja-X.X.XX.exe.
16. Publishing the release triggers the deploy workflow which deploys Ninja to the Steam workshop automatically,
    runs a Virus Total report, and adds a link to that to the release notes.

> [!Note]
> Should the automatic version bump fail, that's absolutely no problem. To try again, follow these steps.
> 1. Navigate to the directory "Ninja" in the terminal.
> 2. Pull the automatically created bump commit and the new tag.
>     ```bash
>     git pull
>     ```
> 3. Delete the new tag both locally and on the remote, if any where created.
>     ```bash
>     git tag -d vX.X.XX
>     git push origin :vX.X.XX
> 4. Reset the bump commit and force push it, to get the chance to trigger the whole pipeline again.
>     ```bash
>     git reset --head HEAD~1
>     git push --force
> 5. Make any adjustments to the code or the repository and redo the steps above.

### 3. Update Checksums

1. Obtain the CRC32 hash of the Ninja.dll and the SHA-256 hash of the setup in your local build directory.
   Tools like 7zip offer context menus that show these checksums.
2. Navigate to the "[Wiki](https://github.com/szapp/Ninja/wiki)" tab again and find the
   [Checksums page](https://github.com/szapp/Ninja/wiki/Checksums).
4. Edit the page to add new rows at the top of the setup and in-game sections.
5. Strike through the outdated checksums below.
6. Add the respective checksums copied previously.
7. For the In-Game section, obtain the build date and time from the zSpy when running the new Ninja version as follows.  
8. Since by now Ninja is already released on Steam, it is easiest to open Steam and let it update the workshop item.
9. Then run Gothic through the Steam workshop launcher (workshop beta). The zSpy should start logging.
10. Terminate Gothic and scroll up in the zSpy to find the build information of Ninja.
11. Copy the date and time to the wiki page.

### 4. Update Spine

1. Download the setup from the [new GitHub release](https://github.com/szapp/Ninja/releases).
2. Use 7zip to unpack the binaries Ninja.dll and BugslayerUtil.dll from the setup.
3. Open Spine and navigate to the tab "Entwickler" in the top menu and open the "Mnagement" dialog (CTRL+M).
4. Select Ninja and then click on the tab "Moddateien".
5. Click the Plus "+" and add the Ninja.dll and Bugslayer.dll. Enter "System" in the directory prompt.
6. Click on "Hochladen" to upload the files.
7. Adjust the version number above and press "Abschicken".
8. In the dialog copy the English changelog from the GitHub Wiki. Format: just the bullet points prefixed with "-".
9. Adjust the checkmark to mark as game save compatible.
10. Use the dropdown menu to also add a German changelog.
11. Submit the new release.
12. Double check the new release by exiting out of Spine and restarting it. It should prompt for an update.
13. Run the game, start a new game, and verify the version by typing `bmarvinb` <kbd>F2</kbd> `ninja` <kbd>Enter</kbd>.

### 5. Write release post in WoG

1. Open the [release thread](https://forum.worldofplayers.de/forum/threads/1515286) in the World of Players forum.
2. Click "Antworten" on the right to write a reply.
3. In the title filed write: "Version X.X.XX".
4. For the body, copy and adjust the following template. Make sure to adjust the changelog and ikarus/lego links.
    ```
    Es gibt eine neue Version von Ninja.

    Damit werden die [URL="https://github.com/Lehona/Ikarus/compare/fc058ea8bad0ea2d36645a3093ce3f9d71eb26ee...93591080ecbb7880dd7808adb0b88c833421a77c"]neusten Änderungen von Ikarus[/URL] und die [URL="https://github.com/Lehona/LeGo/compare/a7db05db2e8a2d0bd91aee84d4b15b904ae983f5...2c7aa0eab917bdf1304fceeee0d87bdefa5e847b"]neusten Änderungen von LeGo[/URL] unterstützt. Intern wurden ... angepasst.


    Aktueller Download über [url=https://clockwork-origins.com/spine/]Spine[/url], im Steam Workshop von [url=https://steamcommunity.com/sharedfiles/filedetails/?id=2786936496]Gothic 1[/url] und [url=https://steamcommunity.com/sharedfiles/filedetails/?id=2786910489]Gothic 2[/url] oder auf [url=https://github.com/szapp/Ninja/releases]GitHub[/url].

    Der Changelog findet sich [url=https://github.com/szapp/Ninja/wiki/Changelog#vXXXX-MMM-D-YYYY]hier[/url].


    Unterstützen kann jeder das Projekt durch melden von jeglichen Problemen hier in diesem Thread oder im GitHub Issue Tracker. Andere Wege der Unterstützung finden sich im GitHub Repository.
    ```
