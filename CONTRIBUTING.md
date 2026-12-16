# Adding a document

1. Identify the product, release or document version, effective date, language, channel and public source. Verify the approved text against the copy distributed to users. Keep drafts and private agreements outside this public repository.
2. Add a versioned directory. Use `player-terms/<version>/<locale>.md` for player terms and `eula/<version>/<locale>.md` for platform agreements. Use `software/<repository>/<version>/` and `notices/<repository>/<version>/` for original license and attribution files. Preserve original names and copyright lines.
3. Keep commentary outside the agreement. Label translations and summaries accurately. Record corrections separately so older releases remain traceable.
4. Link the document from the player guide or repository register. For packages update `repositories.json` with the corresponding tag or commit and public source links. Check both the release archive and its source repository.
5. Review the diff, including the actual uploaded files. Confirm that no private correspondence, account details or unpublished assets are included. Verify links and file contents again after publication.

Publishing an archive entry does not update the in-game acceptance flow, Steam agreement or npm metadata. Track those separately when an approved change requires distribution.
