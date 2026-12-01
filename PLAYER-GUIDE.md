# PhazonPrime 00.001.041

PhazonPrime is a native PS5 port. Bring your own complete, raw GameCube disc image of **Metroid Prime (Europe/PAL, GM8P01, disc 0, revision 0)**. The game image is supplied by the player.

## Before updating from 00.001.040 or earlier

Close PhazonPrime. Back up your original image and the entire `userdata` folder from `/data/homebrew/PPSA99731` to a separate location. Keep the backup until you have successfully loaded an existing save in the new version. If the old folder cannot be read, obtain an export from the old app before updating.

Create `/data/phazon/PPSA99731/images` and `/data/phazon/PPSA99731/userdata`. Copy the image and your backed-up `userdata` contents into those two folders. If the destination already holds files, compare and back up both copies before making any changes. Verify the copied files against your backup. The corresponding source ZIP includes `tools/prepare_userdata.py`, which checks and prepares a backup or a `PZBK0001` export on a computer.

Once the copies are verified, create `/data/phazon/PPSA99731/ready.v1` with a single line containing `migrated`, terminated by a line feed. Update with ProsperoStore. If you installed the old version by hand, choose **Manage with ProsperoStore** on the app page after backing up your files. Open the updated app and load your existing save. Later updates can use the same image and data folder.

## First installation

Install PhazonPrime using ProsperoStore. Create the same two directories under `/data/phazon/PPSA99731` and place your image in `images`. For a fresh setup, write `fresh` followed by a line feed to `ready.v1`. The app needs access to `/data` and write permission in `userdata`. If startup reports that data is unavailable, check the path, permissions and your ShadowMountPlus `/data` mount.

The app checks the contents of a **1,459,978,240-byte** raw disc image. You can use any filename your filesystem supports. If you have several supported images in `images`, put the exact filename of the one to load on a single line in `/data/phazon/PPSA99731/selection.v1`.

Complete raw ISO and GCM images work directly. Extract a raw image from a ZIP or 7z archive before copying it. Compressed disc formats such as RVZ, GCZ and NKit and extracted game folders are unsupported. Renaming an image keeps its format. The optional `tools/verify_disc.py prime "My Prime copy.iso"` in the corresponding source ZIP compares the entire raw image with the project's recorded reference SHA-256. The separate SHA-256 in the release verifies the downloadable application ZIP.

The app generates tile music from your own image while the game is running. It creates `sce_sys/snd0.at9` in the app folder. Leave the app running for the generation to finish. Automatic PS5 home-screen playback is still unverified.

## Backups and recovery

Keep a backup of the whole `/data/phazon/PPSA99731` folder. To restore, close the app and copy your verified backup to an empty location with the same directory layout. The previous 00.001.040 binary expects the legacy layout and filename. Keep a separate legacy-layout backup if you need to go back. Preserve any newer save progress separately before rolling back.

## Credits

PhazonPrime is maintained by BaZZtian and builds on Metaforce classic by Axiomatic Data Laboratories and the Metaforce contributors, including Jack Andersen and Phillip “Antidote” Stephens. Metroid Prime was created by Retro Studios and Nintendo.

Component credits and license terms are included in the package. The corresponding source and build instructions are available with the release.
