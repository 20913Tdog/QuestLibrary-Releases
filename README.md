# QuestLibrary — WoW Forever

Quest catalogue, details, chains and region transitions for WoW Forever.
ForeverDB is the primary source; missing facts stay unknown. Incomplete catalogue
entries are kept under Unknown and excluded from progress.

## Install/update

After the first release has been published, use **WoW Forever → Install from URL**
in WowUp CF with:

https://github.com/20913Tdog/QuestLibrary-Releases

Enable automatic updates. WowUp downloads the complete tested addon ZIP; the
separate sources ZIP contains build sources and license notices. `release.json`
selects the Forever package. Existing notes and character progress remain in
SavedVariables. Use `/reload` after updating; restart WoW for new addon folders.

## Releases

The private workflow checks official ForeverDB at 08:17 and 20:17 UTC. GitHub may
delay scheduled jobs. Only HTTP-502 failures retry hourly; success, cancellation
or another error stops retries. A failed build/upload preserves the last public
package. Complete uploads are SHA-256 verified in a draft before publication.
Identical addon contents do not create another release.

Packages include addon files, local artwork, corresponding build sources, the
exact upstream database snapshot, license notices, WowUp metadata and checksums.
The game makes no external HTTP requests. `0.5.30+<content-hash>` identifies a data
revision of code version 0.5.30; data rebuilds do not increment its code version.
