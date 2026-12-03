# Steam Game Patches

Changes a few bytes in specific Steam games so they can run correctly here. The patch is applied when a download finishes and again on each launch. Stores must be installed.

<img src="docs/squad-blast.jpg" width="460">

Squad Blast is included, so public matches can start. The game was stalling on a memory check long enough for Photon to drop the session, and it was not telling the service it was a normal Windows PC. The patch skips that check and reports it as a Windows PC, so the match stays up.

The shortcut switch Tuning Game Patch is on the General page, on by default. Turning it off puts the original files back. Open the info button after installing to see which games this version covers.
