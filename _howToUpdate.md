When there are changes in LeGo:

1. Navigate to the directory "NinjaLeGo".
2. Pull the changes from lego-dev/dev, or nowadays lego-dev/gameversions. lego-dev is github/Lehona/LeGo.
3. Merge the changes into dev, or gameversions. Optionally push dev, or gameversions to origin (github/szapp/NinjaLeGo).
4. Merge dev, or gameversions (--no-ff) into ninja.
5. Bump version number in LeGo.d (increase the triplet).
6. Commit and push to origin.
7. Optionally add (non-annotated) tag and push, too (git tag XXX, git push origin XXX).
8. Run the Powershell script in "NinjaScripts" by right clicking on it and selecting run with powershell. The VDF (here ".data" extension) is automatically moved to the appropriate sub directory of "Ninja".
   Alternatively, update the NinjaScripts submodules (git submodule update --remote) and run the GitHub workflow on NinjaScripts to obtain the iklg.data.
9. Navigate to the directory "Ninja".
10. Update both the version number of Ninja (minor version number 0.00.XX), as well as the version of LeGo (last triplet) within the metadata file.
12. Commit and push to origin (github/szapp/Ninja).
13. Add new annotated tag (git tag -a vX.X.XX -m "Version X.X.XX")
14. Push tag to origin (git push --tags or git push origin vX.X.XX)
15. Run "make" from command line.
16. The DLLs and the setup (three files in total) will be updated in the "build" directory and are ready for distributing.


When modifying the Ninja core:

1. Changes to Ninja itself (not LeGo updates) are reflected in the base and (cycling) major version number X.XX.00, while the minor version number 0.00.XX is reserved for LeGo updates and is continuously increasing (does never restart from zero).
2. Run "make" as described above.
3. Make sure the number of bytes for "bin\core_g1" does not exceed 10160. Do so by right clicking on the file and viewing the size (not size on disk!). (Now checked automatically on build.)


Publishing a new version:

1. Add change log to github/szapp/Ninja/wiki/Changelog.
2. Obtain the CRC-32 and built time from starting Gothic once with zSpy and copy it from there.
3. Obtain the SHA-256 of the setup by right-clicking on it and selecting CRC SHA -> SHA-256 -> double click, select and copy.
4. Add the CRC-32, built time and SHA-256 to github/szapp/Ninja/wiki/Checksums
5. Copy and modify previous release notes.
6. Upload setup as attachment.
7. Publish release (after pushing last commits AND the tag!).
8. Add outdated note to previous release notes.
9. Upload Ninja.dll and Bugslayer.dll to Spine, increase version number and add change log.
10. Upload respective files to Steam -- how?!
11. Copy and modify previous forum post informing about the new version.
