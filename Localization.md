This is my plan for Localization:

Main repository is versioned, using a 1.0, 1.1, 1.2 scheme, the major version will be 1 for the foreseeable future (maybe we'll bump it up when the minor versions accumulate). Generally speaking at each time there will be two versions (branches): 1.0 is live (deployed to production server), 1.1 is the preview, then 1.1 is deployed and becomes live, 1.2 is created from master to be the new preview, and 1.0 is abandoned.
(technically we could use a branch called "live" and "preview", but I think the versioning scheme gives a better sense of progression and has great potential to improve cachability of the site)

*Changes to the live version are not made except for critical bug fixes in the python or javascript code. In particular template strings must not change. The more strict we are about this, the more we can achieve with caching.
*Changes to the preview version - including to template strings - can be made up until the time it becomes the live version, but should be minimized because doing so will be a nuisance to the translators and admin.
*Changes should be made to master, which will in time become the new preview version, if these changes are critical they can be git cherrypicked into live/preview.

*The preview branch is used on a developers machine, or staging to update po templates. These po files are not added to pootle directly, instead they are added to the translation repository on github.
*The translation repository is not versioned, since it reflects Pootle, though we could add tags if we like.
*On the Pootle server, the translation repository is synchronized with the Pootle projects. Translators should be notified.
*Once the translations are complete for a new version, they are committed from Pootle into the translation repository.
*They are then processed into JSON files which are committed into the preview branch.
*The preview branch can then be tested and if everything looks good, it is ready to become live.

Pootle projects:

In addition to the text translation projects, there would be 3 localization projects:

*site-localization is for the templates
*blurbs is for well, blurbs, it would be structured by division likely, or possibly root_language/division. Derived from JSON data.
*names would be for names of things like divisions etc. Probably structured in a similar way to blurbs. Derived from database.

The root language of names is ill-defined, it will often be pali, chinese or smaller root languages, occasionally english. We could consider making it into multiple projects, like names-pli, names-lzh, names-other.