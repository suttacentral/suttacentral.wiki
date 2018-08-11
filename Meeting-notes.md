## Meeting notes
This is a record of SC dev team meeting notes beginning from 21 April 2018. Links to the most recent six meeting summaries are listed below in descending order. For anything earlier, month-year references can be added to the URL (eg. `#0618`) to jump to the general vicinity (if meetings were had during that month). Naturally, `ctrl+f` can be used to look for something specific. 

[09 August 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#09-August-2018-upgrade-roadmap)<br>
[26 July 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#26-july-2018)<br>
[12 July 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#12-july-2018)<br>
[28 June 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#28-june-2018)<br>
[19 June 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#19-june-2018)<br>
[14 June 2018](https://github.com/suttacentral/suttacentral/wiki/meeting-notes/#14-june-2018)<br>




#### 08/18

# 09 August 2018: Upgrade Roadmap

* Bhante's [SuttaCentral Upgrade Roadmap 2018](https://github.com/suttacentral/suttacentral/issues/1091) was reviewed in conjunction with the suttacentral ZenHub board to start organising the work to be done by the new dev hire

* Three (strictly sequential) milestones have been created corresponding to the key stages of the roadmap in which epics and issues have been grouped: 
	* [Core 4](https://github.com/suttacentral/suttacentral/milestone/4) 
	* [Wackamole](https://github.com/suttacentral/suttacentral/milestone/2) (bug fixing)
	* [Cool New Stuff](https://github.com/suttacentral/suttacentral/milestone/3) 



<br>


#### 07/18

# 26 July 2018

* The work on Pootle is more or less done for now (until an excepted update). Everything seems to be working smoothly. Blake will add documentation. 

* Viyana Pootalisation is moving forward with the segmenting of CullaVagga [#1041](https://github.com/suttacentral/suttacentral/issues/1041). Two volunteers are working on Khandhakas.

* Bhante will be speaking with a fellow in Colombo who will hopefully be project manager for the Cullavagga project [#1050](https://github.com/suttacentral/suttacentral/issues/1050)

* We will hire a frontend dev from STX NEXT (as well as a part-time tester and anyone else needed on an ad hoc basis). Bhante will arrange this with Jose, and there will be a roughly two week time frame. To do:

	* Refine the dev's workload
	
	* Decide how to work as a team (initial idea is to have two weekly meetings at 8:00GMT)
	
	* Figure out on-boarding process.
	
* Immediate horizon: Blake will look at Bhante's Epub cover, do some bug fixing and start to look at search improvements. 

 

<br>


# 12 July 2018

* Go Around

	* Pootle has been separated from the rest of the server to avoid any unintended effects arising from the Wednesday weekly updates.
	
	* Focus is now back on getting localisation working (too much coupling is a major hindrance to making an elegant scheme).
	
	* Bhante will create a GitHub issue for doing a test to see how well localisations export to the UI (on staging)
	
	* Aminah will explore team calendar options that will can help to coordinate all core & subgroup (eg. translator teams) activity/meetings. 
	
	
* Follow-up / outstanding items

	* Dev hire:
		
		* Bhante will get an update on financial position from Deepika ahead of meeting with STX Next after Jose returns on the 20th
		
		* Kuba will be available for 20hrs a week (if contractual restrictions are waived). Hubert's availability (as a dev, or mentor for another fulltime dev) will known after the 14th.
		
		* Bhante & Aminah will meet to look at GitHub issues that can be packaged into a proposed task list. 
		
	* Bhante has been in contact with Anders regarding working on RDF ([#1028](https://github.com/suttacentral/suttacentral/issues/1028)) and he is interested and will get back re his availability.  
	
	* Segmented text references ([#1056](https://github.com/suttacentral/suttacentral/issues/1056)) & systematic reference proposal ([#1055](https://github.com/suttacentral/suttacentral/issues/1055))
	
		* Stand-off references should be used for the notes and variant readings of segmented texts (and perhaps stand-off properties can be used for the markup, as well).
		
		* Currently the variants in Pootle is useful by the HTML markup is not.    
		
		* Ideally, the text file should only contain the text which can be added to Pootle with the various Pootle metadata associated with it (including variant readings and so on) so that the data can be filtered as needed in different contexts. 
		
		* Eg. a text file would be like [this pure text file](https://github.com/sujato/bendall-cv/blob/master/bendall-cv-sanitized.txt) and everything else would be coordinated by line number (giving the segment ID, message context in Pootle etc.). 
		
		* Details of implementation need to be worked out.
		
		* Could possibly be assigned to the frontend dev if there is time leftover.
		
	* Epub cover: Bhante has sent himself a email to remind *and* pinned it! 
	
	* A method for working with translator teams needs to be developed. Initial thoughts include having a team leader coordinate things within a team, have internal weekly meetings (as well as occasional cross translation teams meetings) and keeping all activity held in one common SC calendar to help everyone know what's going on.   
		   

* Cullavagga manuscript update ([#1025](https://github.com/suttacentral/suttacentral/issues/1025))

	* Ven Vimala & Ven. Sunyo have produced two transcriptions which have now been resolved into one file: https://github.com/sujato/bendall-cv
	
	* Ven Vimala has also produced some high quality digital scans. 
	
		* [imgbot](https://github.com/marketplace/imgbot) should be installed on to GitHub so as to try to keep file sizes down (alternatively, files may be hosted elsewhere, but the preference is to keep everything within the GitHub ecosystem).
		
	* Bhante has spoken with Heshan in Colombo, Sri Lanka and is happy to do IT support (visiting the various departments helping the team working on the project with technical issues).
	
	* Bhante & Deepika will look for a project coordinator in Colombo.
	
	* Within the next couple of weeks Bhante aims to submit the proposal to the relevant departments in Sri Lanka and plans to visit Colombo in November.  
	
	* It would be good to produce a trail comparison between the two versions of the Cullavagga should the differences.    
	
	* Ven Vimala has started looking at segmenting the Cullavagga and the message contexts that need to be added to it. It is a big job and a volunteer will be sought (See [D&D call out](https://discourse.suttacentral.net/t/looking-for-volunteers-for-coding-khandhaka/9986). Also, a monk at Bodhinyana may be able to help)

* Audio Update
	
	* There's been contact with audtip.org & paliaudio.com (see [here](https://discourse.suttacentral.net/t/audtip-org-kn-snp-pali-english-being-recorded-english-needs-proof-listening/9581/55) and [here](https://discourse.suttacentral.net/t/audio-support-on-suttacentral-audtip-org-paliaudio-com/9970/1)); both are actively adding recordings of suttas to their websites and are happy to work with SC so there are promising signs for audio support ([#961](https://github.com/suttacentral/suttacentral/issues/961)) being added to SC eventually.
	
	* Bhante has beeen in contact with Sol Hanna who has been doing podcasting for BSWA and would be happy to coordinate, or advise a SC podcast effort.

* I18n teams update
	
	* Both the Chinese and Indonesian teams are working, but the Portuguese team seems to be a bit stuck so follow-up is needed.
	
	* Once these teams have settled into a working rhythm we can start actively looking for other teams in other languages.
	
* AOB

	* Bhikkhu Vibhaṅga upto Pācittiya 50 message context update didn't work: import/export only works for message strings and ignores message context as it is not recognised. Message contexts and IDs have to be updated separately. It is fairly non-trivial. All such files should be sent to Blake for update. 
	
	* Ven Vimala received lots of files that need to be coded and uploaded.
	
	* Ven Nibbuto will be working with Hindi texts that were typed up but as of yet have not been uploaded.
	

<br>

#### 06/18

# 28 June 2018
(Joined by [BDRC](https://www.tbrc.org/)'s Elie)

* RDF ([#1028](https://github.com/suttacentral/suttacentral/issues/1028))

	* One of BDRC's main hopes is to give the hard work they've done on constructing an [ontology](http://purl.bdrc.io/ontology/) ([also see](https://github.com/BuddhistDigitalResourceCenter/owl-schema)) to other projects.
	
	* The key ideas is that when different parties use a standard dataset a more powerful resource is available for everyone / the whole field. 
	
	* RDF-ifying SC data would be a huge, complex project and it is best to start by picking off low-hanging fruit, perhaps finding a way to export a few data fields into rdf.
	
	* RDF helps show relationships, but there is an amount of subjectivity in categorisation (worth bearing in mind esp. with regards to eg. determining sutta parallels).
	
	* BDRC use 2 letter language codes (and follow [BCP 47 guidelines](https://tools.ietf.org/html/bcp47)) while SC uses 3 letter lang. codes ([using ISO 639-3](https://en.wikipedia.org/wiki/ISO_639-3) to cover ancient languages).
	
		* Compatibility / harmonising conventions needs to be looked into (see [BDCR's lang tag conventions](https://github.com/BuddhistDigitalResourceCenter/owl-schema/blob/master/lang-tags.md))
	
	* **Plan for application:**
		
		* initial method suggestion: create RDF files by hand > upload on git repository > php script to update the files everyday
		
		* Create simple RDF .ttl ([Turtle](https://en.wikipedia.org/wiki/Turtle_(syntax))) files for Bhante's translations as a pilot (just using a few basic categories such as author, date, copyright, etc.)
		
		* Check if Anders (in Perth) is interested in working on this.

* Go around:

	* Pootle has been decoupled from docker compose / the production server so as to avoid a bunch of problems with interaction.
	
	* For now files from Ayya Vimila / Aj. Brahmali's work on the Bhikkhu Vibhaṅga should be forwarded to Blake, but working directly on Pootle should be okay once it's been streamlined.  
	
	* Bhante has been cleaning notes on Mahasangiti data (see: [Note on notes](https://github.com/sujato/drafts/tree/master/ms-notes-all)). 99 details need to be corrected in Pali text & .po files. 

* Work on a Chinese site localisation has started and two new members have joined the (Singapore based) translation team (their details need to be updated).

	* The other translators mentioned in previous meetings are yet to be followed up. 
 

<br>


# 19 June 2018

* Go around:

	* Blake has created a [translations repo](https://github.com/suttacentral/translation) as a storage for Pootle texts, managed by Pootle and has worked out most Pootle issues. 
		
	* Questions over .po & .pot files, Cullavagga reference numbers
	
		* changes to source texts should go through templates.
		
		* pot files are the basic source of everything for everything (essentially identical to the po file without the text), but as a temporary measure ref numbers (/everything) goes into the .po files as a comment. 
		
		* review [manuscripts.csv](https://github.com/suttacentral/legacy-suttacentral-data/blob/master/table/manuscripts.csv) and [pali_concord.csv](https://github.com/suttacentral/legacy-suttacentral-data/blob/master/table/pali_concord.csv).
		
	* Ayya Vimala will meet Ven Sunyo and get him set up for transcribing Hinuber Nepalese Cullavagga fragment ([#1025](https://github.com/suttacentral/suttacentral/issues/1025)).
	
	* Ayya will find out the correct ['m̄' character](https://en.wikipedia.org/wiki/Template:Macron).
	
	* Bhante has been working on the Cullavagga project ([#1050](https://github.com/suttacentral/suttacentral/issues/1050)) and has set up a (personal) [repo](https://github.com/sujato/cullavagga) which include the initial project proposal. 
	
	* Bhante has been writing intros to the Nikayas. 
	
	* The "Queued" column has been cleared of "Exterminate!" bugs (remaining issues probably won't be handled until a dev is hired) to keep it for the very next most immediate things ready to be pulled into "In Progress" and help see the board is fairly representative of where things are at.   


* Notes from the Vinaya pootalisation meeting with Ajahn Brahmali ([see #1044](https://github.com/suttacentral/suttacentral/issues/1044)):

	* AB will send Ayya PC 51 to add to Pootle and get some experience of the process.
	* Ven. Kathrin, or Ven. Sunyo will be asked if they are willing to work on the rest of the files.
	* Ayya will also segment and ask Blake to upload the Khandhakas so AB can continue Cullavagga translation directly in Pootle.
	* AB wants all of this done before the vassa so he can start working on it.

* Bhante will have a meeting with BDRC's Elie next week and discuss basic set up. 

* Translation teams:

	* Indonesian translators have started work.
	* Portuguese are in discussions and will be starting soon.
	* Bhante will meet with the 3 Singaporeans interested in doing Chinese translation on Wed 27th. 

* A moderator meeting will be set up. 

<br>

# 14 June 2018

* Go around
	
	* Almost ready to support the translators working on pootle.
	* Bits & bobs

* Follow-up / outstanding items:

	* **Epub cover:** Bhante will test weasyprint (converts a HTML document to a PNG or PDF & has good support for CSS and Fonts) to generate cover and if satisfied will this will be the the chosen solution. The LaTeX question will be deferred till later when print is more of an issue.  

	* **Vinaya pootlisation:** a meeting with Aj. Brahmali can probably be scheduled for 15/06
	
	* **AN numbering:** Blake will handle [#947](https://github.com/suttacentral/suttacentral/issues/947)
	
	* **URL design:** The point will be revisited as part of polymer 3 upgrade and left for Hubert or Kuba to implement. 

* [Dhammapada structure](https://github.com/suttacentral/suttacentral/issues/817)

	* Deferred until Ayya & Bhante have more time.

* Cullavagga project (also see [Hinuber fragment transcription](https://github.com/suttacentral/suttacentral/issues/1025))

	* Bhante spoke to Mark Allen and he is happy to support the project with eg. carbon dating (& securing funding). Mark also highlighted that Dhammakaya have scanned manuscript and likely have thousands of images, but they are not available anywhere and it might be worth looking into. 

	* Ven Sunyo will help do transcription of Hinuber text while in Holland.


* [RDF metadata proposal](https://github.com/suttacentral/suttacentral/issues/1028)

	* metadata structure will be inherited from BDRC
	
	* it allows us to properly register and acknowledge contributions by translators & their background which can be submitted to WorldCat
	
	* principally this is to be applied to pootle texts going forward (and only when there's some time can be applied to legacy html texts)
	
	* The first step towards implementation will be to see the results of (BDRC's) Elie test case (SF 101 Rāṣṭrapāla) due shortly. Following this, BDRC can assist with the practicalities of going forward. 
	
* Translation teams update

	* Three people in Singapore + Yi Chung have expressed interest in working on a Chinese translation for the site. Lemon on D&D may also be interested in helping. A team will be pulled together to get started. 

<br>

# 06 June 2018

* Follow-up / outstanding items:

	* Bhante will get in touch with Anders re invitation to Stride & meetings when back in Perth
	
	* Bhante has had a meeting with STX today to see if Huburt can be hired for three months. Pending availability potential jobs include: Polymer 3, PWA, Safari problems, performance testing, element upgrades (particularly rebuilding cards in LitElement as per [#1019](https://github.com/suttacentral/suttacentral/issues/1019)). The possibility will be revisited in mid-July following the completion of his current project.
	
	   * Kuba may be sought (paying respect to his contractual obligations to STX) for hire if necessary.
	
	* Sentry installation has been completed. Config has been postponed till Huburt's (possible) hire. 

* epub

	* Blake will look at generating a cover using a template. 


* Pootle Vinaya texts

	* Segmentation to be done using Bhante's method of going by punctuation and adding notes of any issues. 

	* Can be uploaded to the site with a 'draft' note.
	
	* Corrupted files need to be examined

	* Ayya will meet with Aj. Brahmali next week to go over texts. 


* Pootle update text-numbers an/sn

	* Blake needs to review GitHub issue #947


* URL design

	* ID's should be at the end? (so, https://suttacentral.net/mn2/en/sujato should be, https://suttacentral.net/en/sujato/mn2) This will allow a simpler way of referencing segments.

	* Solutions: redirect current form to suggestion, or perhaps a frontend amendment

	* To be revisited next week.


<br>

#### 05/18


# 17 May 2018

* Go around:

	* Blake has focused on making SC friendly for bots, tended to bugs & sorted out the onebox thingy.
	* Ayya has dealt with error messages, file splitting & menu stuff, is awaiting Bhante's feedback on tickets and has been playing with drills.
	* Bhante has had meetings with Rémy (Yasoj) and Anders and has been playing with toys.
	
* Rémy wants to update Pali dictionary. He has ambitious plans, but he seems capable so we'll see how things go. He
	* needs to be sent the latest Pali Text Society html version (Ayya will do this next week)
	
* Anders will have a look at SC code and will come to some meetings to see where he can help.      

* Localisation plan will be looked at after the newly proofread files have been handled. 

* Collaborating with Buddhist Digital Resource Centre: 
	* They have some interesting complimentary features to explore.
	* They have many digitized Tibetan texts (that Ven. Dhammadinna is currently correcting) that it would be good to have on SC. 
	* Questions around the specifics of using their material (eg. hosting / using links) to be addressed in due course. 
	* Focus on Resource Description Framework (RDF) which facilitates making URIs, making data machine readable. 
	* Elie from BDRC will make an example file within a month and we will see where to go from there.
	* Nothing to do for now. 


* Polymer 3
	* Others report reduced site by half by updating, so potential for big performance improvements. 
	* Of key relevance for SC is the integration of material design elements built with LitElement.
	* Following Alfred's work on Learn Pali (see below) which is familiarising him with Polymer 3, he may be in a position to gradually replace polymer with LitElements on SC.
	* Ayya will contact Kuba to see if he's available for a couple of week hire to handle Polymer 3 upgrades.
	* Alternatively, we can check if Hubert is available for a couple of weeks.      

* Proofing finalized

	* Yippee!

* SC party in SL

	* Everyone is invited, but be warned, SL is horribly hot atm.

* SC HQ in Syd?

	* Some of Bhante's supporters may get him a place in Sydney which could potentially serve as a HQ. 

* Pali flash cards

	* Alfred has been working on the secret project [Learn Pali](https://flamboyant-kepler-262165.netlify.com/) with W&W's Stu so as to get familiar with the lastest Polymer standards. 

* Sentry IO

	* We're getting a lot of error messages (many from IE, Opera and mobile browsers); there is a 10,000 limit with the free plan. 
	* Blake will spend one day installing Sentry onto the SC server after which we can review. 

<br>

# 03 May 2018

(Attendees: Bhante, Blake, Alfred)

1. Blake updated us on his work with Pootle and especialy getting google results via rendertron

2. We also talked about a few minor styling issues, such as the verses not being centered

3. Setting up projects on Pootle for Indonesian and Portuguese translations of the nikayas

4. Alfred wanted a project to get started with, so I suggested the flash cards app which I shared yesterday: https://github.com/Polymer/pwa-starter-kit/wiki. He’ll look at getting this working with Pali.

<br>

#### 04/18



# 26 April 2018

* Getting translators working on pootle as well as updating PC texts are high priorities; and should now be feasible. 

* Blake is continuing to work on the GPR

* Blake presented a localisation plan (to be updated on GitHub by Aminah) which can be reviewed over the week and discussed at the next meeting. 
	* Some is already coded, some yet to be done.   

* Backup pootle server is being set up. 

* Ayya has been working on menu structures and will take all remaining related issues from Blake (& consolidated tickets where there is overlap). 

* Aminah will look for issue duplication so as to try and clear out unnecessary tickets
	* the hope is to move towards clearer task board that allows everyone to know what's going on / what to do, rather than just being a dump for stuff. 

* Bhante's weekly update strategy (above) was agreed by in principle with the amendments:
	* if there are any critical bugs the update will be delayed
	* all (Bhante, Ayya & Blake) will need to sign-off before the weekly updates are made (Aminah will set up a dedicated Stride room exclusively to record sign-offs) 

* The Roadmap sketched last week (see 21/04/18 summary below) is just a loose outline to be refined in due course

<br>

# 21 April 2018

(Attendees: Bhante, Aminah, Alfred)

* We identified there are four main activity types involved in maintaining the site:
		1. bug fixing
		2. ongoing updates: adding texts/translations etc. 
		3. planned upgrade (larger thematic units - epics, in agile speak)
		4. "Gift basket" items (stuff---smaller improvements, 'nicetohave' idea dev. etc.---that can be leisurely picked up when time allows / fancy inclines.)

* Building on this, we sketched out key items on the map for the coming year. Of course, estimates for how long things will end up taking are a stab in the dark, but the following should at least be meaty chunks to give some shape to the year:
	1. finishing off the Great Pootle Rebake & getting translation flow working well (imminent)
	2. clearing bugs off the board (following GPR, see more below)
	3. Polymer 3 upgrade 
		* perhaps a month's work (but an allowance of 3 months pencilled in)
		* potential for coinciding with Kuba becoming available, so if poss. he'll be engaged to help out then as he has more expertises in that area.
	4. Search improvements
	5. Print pipeline (September-ish/towards the end of the year)
	6. Support audio books (after print)

* Additionally, the possibility of engaging an accessibility expert to conduct a detailed review of the site towards the end of the year / after the Polymer 3 update was raised (an idea resulting from considering the complexity involved in GitHub issue [#845](https://github.com/suttacentral/suttacentral/issues/845)).

Strictly speaking, I've misrepresented our discussion of roadmap point 1 as the translation workflow aspect actually followed the bug clear out, but it's all yet to be seen precisely how things are negotiated. At any rate, we looked a little more closely at planning for the immediate period after the GPR and threw a bunch of current bugs into a GitHub milestone with the hope of 1) clearing out the board a little 2) experimenting to see how useful the milestone feature is for our team.

[The "Exterminate!" milestone](https://github.com/suttacentral/suttacentral/labels/Type:%20bug#boards?milestones=Exterminate!%23&repos=118462768,13974045,14007694,68217362,102110897,46918383,110820747,100486885,89286697,123129073) has 20 issues. We had the loose idea that this milestone would last about a fortnight, but it would be great if the devs could have a look at it and see how realistic they thing that is, as well as assign themselves any tasks they'd like to get started with (whenever we actually get going with it). Any other feedback would be greatly appreciated, too, and of course we'll cover it in the next weekly. 

As an aside, Firefox bugs mostly haven't been included, to wait and see if they get sorted with the updates. OS bugs also haven't been included as we currently don't have anyone to test with. The suggestion of looking for someone to to test on OS was raised. Thoughts?

Following the meeting, I updated the ZenHub board to reflect our discussion and hopefully make it slightly less like an overwhelming pile of stuff. I've:

* Added a new "New Issues" pipeline where issues will be added by default - a dump of incoming whatever. 
* Converted the "Queued" pipeline to a slightly more orderly and manageable list of things we're directly planning to get on with. 
* As per the ZenHub design "Queued" is ordered, top first, by priority (and sort of anticipated chronology), and now gives a rough, embryonic expression of roadmap set out above. Naturally, it accommodates great flexibility in terms of selecting whatever issues whoever needs to/fancies work/ing on next.
