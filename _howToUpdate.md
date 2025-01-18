# Ninja versioning

Ninja's version consists of a triplet `B.M.MI`, where `B` is the base version, `M` is the major version and `MI` is the
minor version.

- The minor version reflects the Ninja-specif LeGo version also found in `LeGo.d`.
- The major version reflects changes in the Ninja code itself.
- The base version holds no meaning and increases after the major version reaches 9.

For technical reasons, the base and major version cannot exceed single digits. That means a major version 9 forces a
base version bump on the next major update and a reset of the major version to 0. Unlike the majors version, the minor
version (Ninja-specific LeGo version) increments without ever resetting.

The versioning is completely automated by the GitHub workflow "release" in the
[szapp/Ninja](https://github.com/szapp/Ninja) repository with the two exceptions.

1. The Ninja-specific LeGo triplet has to be maintained in the LeGo scripts, see steps below.
2. The base version does not automatically update. When the major version is 9, see steps below.

# Release a new Ninja version

Walk through this check list in the specific chronological order.

## Are there changes in LeGo?

If there is in fact an entirely new Ikarus or LeGo *version*, these should be released first.
The version number should be adjusted, a new GitHub release published and a new release post
written in the World of Players forum.

If possible, an update of Ninja just follow right after on the same day to minimize the time
that these diverge.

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
5. Bump version number (increase the triplet) in LeGo.d around line 18, e.g. "N014" to "N015".
6. Bump the version.
    ```bash
    git add LeGo.d
    git commit -m "Bump Ninja-specific version number"
    git push
    ```
7. Push a non-annotated tag, where `XXX` is the version triplet.
    ```bash
    git tag XXX
    git push origin XXX
    ```

## Are there changes in Ikarus or LeGo?

1. Navigate to the directory "NinjaScripts" in the terminal.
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

## Are there changes in Ninja?

No extra steps have to be taken.
Be sure to build Ninja locally to check for built errors and to verify the byte lengths.

However, if the current major version is 9 (e.g. 3.9.16), then the base version bump needs to be manually prepared:

1. Navigate to the directory "Ninja" in the terminal.
2. Enter `git pull` to make sure the local files are up-to-date.
    ```bash
    git push
    ```
3. Increment the base version and set the major version to -1 (not 0!) in metadata. For an example, see this
   [commit](https://github.com/szapp/Ninja/commit/0956f934364904f00a7b8b51acdb03b015b2277c).
4. Commit the changes.
    ```bash
    git add metadata
    git commit -m "Prepare to increase base version"
    git push
    ```

## Release

After completing all the steps above, continue on GitHub in the repository
[szapp/Ninja](https://github.com/szapp/Ninja).

### 1. Adjust the changelog

1. Navigate to the "[Wiki](https://github.com/szapp/Ninja/wiki)" tab and find the
   [Changelog page](https://github.com/szapp/Ninja/wiki/Changelog).
2. Edit the page and add a section at the top with the next expected version and correct date format.
3. Add the changes mimicking the format of the previous changelogs.

### 2. Trigger the version bump and automatic release

1. Navigate to the "[Actions](https://github.com/szapp/Ninja/actions)" tab and click on
   "[release](https://github.com/szapp/Ninja/actions/workflows/release.yml)" in the left navigation pane.
2. In the appearing banner click on "Run workflow".
3. For changes in Ninja select "Yes", if only updating Ikarus/LeGo select "No" for and click "Run workflow".
4. The workflow bumps the version number and release year in metadata in a commit and triggers the build workflow.
5. The secondary workflow builds Ninja, creates a GitHub release and deploys it in the Steam workshop automatically.
6. The GitHub release is created as a draft and is not published yet. The binaries are already attached.
7. Before publishing the release, edit the previous release and un-comment the outdated note at the top.
8. Copy the old release notes to the new release draft, update them and publish the release. Mind to update the links.

### 3. Update Checksums

1. Navigate to the "[Actions](https://github.com/szapp/Ninja/actions)" tab and click on the run with the new version tag
   (should be the first or second one).
2. In the bottom of the summary, copy the CRC32 of Ninja.dll and the SHA-256 of the setup in the annotations.
3. Navigate to the "[Wiki](https://github.com/szapp/Ninja/wiki)" tab again and find the
   [Checksums page](https://github.com/szapp/Ninja/wiki/Checksums).
4. Edit the page to add new rows at the top of the setup and in-game sections.
5. Strike through the outdated checksums below.
6. Add the respective checksums copied previously.
7. For the In-Game secion, obtain the build date and time from the zSpy when running the new Ninja version as follows.  
8. Since by now Ninja is already released on Steam, it is easiest to open Steam and let it update the workshop item.
9. Then run Gothic through the Steam workshop launcher (workshop beta). The zSpy should start logging.
10. Terminate Gothic and scroll up in the zSpy to find the build information of Ninja.
11. Copy the date and time to the wiki page.

### 4. Update Spine

1. Download the binaries from the [new GitHub release](https://github.com/szapp/Ninja/releases).
2. Open Spine and navigate to the tab "Entwickler" in the top menu and open the "Management" dialog (CTRL+M).
3. Select Ninja and then click on the tab "Moddateien".
4. Click the Plus "+" and add the Ninja.dll and Bugslayer.dll. Enter "System" in the directory prompt.
5. Click on "Hochladen" to upload the files.
6. Adjust the version number above and press "Absicken".
7. In the dialog copy the English changelog from the GitHub Wiki. Format: just the bullet points prefixed with "-".
8. Adjust the checkmark to mark as game save compatible.
9. Use the dropdown menu to also add a German changelog.
10. Submit the new release.
11. Double check the new release by exiting out of Spine and restarting it. It should prompt for an update.
12. Run the game, start a new game, and verify the version by typing `bmarvinb` <kbd>F2</kbd> `ninja` <kbd>Enter</kbd>.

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
