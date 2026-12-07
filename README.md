# QuestLibrary — WoW Forever

Quest catalogue, details, chains and region transitions for WoW Forever.
ForeverDB is the primary source; missing facts stay unknown. Incomplete catalogue
entries remain visible under their known region/category with diagnostics.
Unknown is reserved for entries without an assignable location/category.

## Install/update

Use **WoW Forever → Install from URL**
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
The game makes no external HTTP requests. Addon versions use `Proud.Normal.Shame`:
major addon changes increment Proud, minor features Normal, small changes/fixes
Shame; lower components reset to zero. Database, parser and backend changes never
increment the addon version. DB changes ship automatically with a separate data
identifier in the ZIP name, so WowUp can detect updates while the addon version
stays unchanged. Unchanged runtime content, including backend-only changes,
does not create another package.
