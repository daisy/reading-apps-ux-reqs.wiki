## Working group meeting 10 February 2025 
### User stories
Richard: We now have 18 user stories submitted to the project. Thanks to Ioana for telling us about Simona and Liviu, and thanks to Sean for adding Maria and Javier.

Sean: I had analyzed the WHO data for disability distribution. Noting that our focus is on people with print disabilities, we can strengthen our user stories. I have  submitted the user stories for Maria who is DeafBlind and Javier who has ADHD. I also suggest updating the user stories about Liviu, Thea, Sam, Oscar and Alex. By adding some additional assistive technologies and barriers this will give us broader coverage. I will liase with the original authors to discuss possible new wording.

Avneesh: We should now move the user stories from the wiki to an HTML page so that we can reference them better.

### User requirements

Richard: Last meeting there was a discussion of the test criteria from EPUBTest adapted into an initial set of user requirements. 

Kirsten: The user requirements have been revised accordingly. The approach was to revise the requirements to be more general where possible, and specific where required. It was also possible to remove some duplication, reducing the number from 30 to 25.

### Functional requirements document

Richard: George drafted a template Functional requirements document. I think the essential items to note include:
- an ID or number
- User need statement
- Priority (perhaps "essential" or "desirable")

Should each user need to have a reference to user story? It was felt that this was a good approach, sometime there may be a link to more than one.

How should we expand on the user need statement?

Yorick: the approach on EPUBTest.org is good, it helps really explain what is required and how to test successful implementation.

Mattias: yes, agree, that is a good approach. But I am confused, are the user requirements different to the functional requirements?

Avneesh: our terminology has become confused. Let's rename the document from "Functional Requirements" to "User Requirements". This is what was discussed and agreed at the DAISY board meeting.

Mattias: That helps a lot!

Richard: How can we best organise this document?

Charles: The current headings of the document take us in a direction, but then I wonder where we go from here. Rather than imposing this structure of the initial headings, better we just start adding the 25 user requirements.

Craig: I think a structure will fairly quickly make itself obvious.

Richard: OK, we will rename the document and bring in the 25 user requirements we have developed from EPUBTest, with an id. We discussed before that these are all essential, so that is what we will put until we decide otherwise. And we will link these to user stories. This way we will really start to see the document coming to life.

### Requirements incoming!

Richard: The items we identified from EPUBTest are just the start; we build out the requirements that will capture the breadth of needs we can read about in the user stories. Manfred already thought of three and posted these in the issue tracker. Let's discuss a process for how we handle these.

The process can be:
- anyone can submit user requirement as an issue
- we then check that it is in scope and not a duplicate
- we will link it to a user story (or perhaps we need a new one)
- refine will refine in discussion on the issue tracker and in the workgin group as required
- we can also set the priority this way
- when we have a consensus, we can include in the reference document
- then we close the issue

Various: Agreed, this looks good

Richard: Great, then we will welcome your submissions. We should see quite a few changes happening before the next meeting. I look forward to good discussions on the issue tracker and on the email list.

## Working group meeting 27 January 2025 
### User stories
Richard: We now have 14 user stories submitted to the project from a wide range of contributors. Any clarification needed?

George provided a use case of Alice who uses a smart speaker. Are these types of devices included? The group decided that the device or platform was not so important, the smart speaker is only the way to access the app. Certainly, voice control is included, and the requirements should be written in such a way as to be agnostic whether the app is used via a smartphone, web browser, smart speaker. The important piece to focus on is the user experience.

How about interactivity? Examples might be taking a quiz to check your understanding or even completing an assignment and submitting it to your teacher. There was a lot of discussion on this topic. 

George mentioned that the details element is natively part of HTML and can be used for the reveal answer scenario. Charles warned that some reading apps have all the details opened by default. 

James said that storing the answers in the app and submitting them externally really expands the complexity and security issues. Ioanna thought it could be possible to open the interactie exercise in an accessible external application. Certainly, these and other parts should be skippable.

Kirsten said +1 to skipability, but their customer feedback is that filling in answers is a pain point. One customer said that having to read the book in one place but then complete the answer in another can be more difficult than solving the actual question. It would need to be within the book itself, or otherwise it would need to be really easy.

George thought it should be able to take notes and save them in a file.
Charles said that adding bookmarks and notes, then exporting should be requirements. Could that also be used for this use case?

There are some more user stories that have been written and can be added to the Wiki, but the group agreed that we have an excellent range of diverse case, and we can now turn our attention to discussing the requirements. We can refer back to the user stories to check our coverage. If we find we have requirements that do not link back to a user story, then we can consider adding.

Sean suggested that we have a table or other way to see what disabilities, genders, etc. are covered. Richard agreed, this approach can also help to navigate between the many stories. Sean offered to create something for this.

### User requirements from EPUBTest
Richard: At EPUBTest there are well-established test criteria for fundamental accessibility of ebook reading systems. The test criteria have been adapted into an initial set of user requirements and placed on the Wiki. We can discuss whether these should all be accepted, and do we like the approach?

Sean: it would be possible to streamline the requirements. Some that are written for screen reader users are applicable to users of other assistive technologies.

Hadrien: yes, maybe make the requirements not so specific to a screen reader etc.
Avneesh: this is a good approach. There are some nitty gritties, with some specificity needed in some cases. A magnification user is not so interested in alt text. The desired behaviour of read aloud is different from a screen reader in some cases.
Hadrien: another difference is that with read aloud the implementor has a lot of control of the experience, with a screen reader it is really on the screen reader itself, the app developer is in their hands.
George: maybe we could capture this by referring to compatibility with assistive technologies.

Richard: ok, so before the next meeting we will go through the requirements we drafted and take this approach. General where possible, and speciific where required. Let's see how that comes out.

Next meeting we can review the new version. We will also discuss the Functional Requirements document that George drafted. How the document should be organized, what form should the requirements take. We will really appreciate the inputs from app developers for this discussion.

## Working group meeting 13 January 2025
Richard thanked all the attendees for coming, after the invitation was sent to everyone who registered for the kickoff meeting and to the [mailing list](https://daisylists.org/postorius/lists/reading-apps-ux-reqs.daisylists.org/). George sent a test message in the meeting, and it was confirmed that the message was sent to participants. We decided that we will use the mailing list for announcements from this point.

Richard introduced the key elements of the [GitHub repo](https://github.com/daisy/reading-apps-ux-reqs) that has been set up, these being the meeting notes, [user stories](https://github.com/daisy/reading-apps-ux-reqs/wiki/User-stories), [use cases](https://htmlpreview.github.io/?https://github.com/daisy/reading-apps-ux-reqs/blob/main/use-cases/index.html) and [requirements document](https://htmlpreview.github.io/?https://github.com/daisy/reading-apps-ux-reqs/blob/main/requirements/draft/index.html).

Most of the meeting was spent discussing the 5 user stories that have already been submitted. What additional user stories should we add?
•	Older people should be well represented
•	Also children
•	Someone new to technology, with reference to their reliance on getting started documentation
•	Someone new to their disability
•	Using voice input
•	Someone with a mobility or dexterity impairment
•	We should note the importance of screen reader specific documentation 

The meeting felt that the approach and length of the existing user stories works well. How do we capture the essential details though? If the details are too much for the user story then we can make an issue and provide the specific details there.
We saw that George has already made a start on the requirements document, providing an example of how this can be arranged. We discussed that there are already existing several functional requirements that we can put into this document. For many that are well established these are unlikely to be controversial and will get us off to a good start. For example, the fundaments tests used in epubtest.org can be written as functional requirements. We can proceed with this even while we are building our collection of user stories.

The use cases are helpful to provide rationale and specific detail for a functional requirement. For the requirements that are well established (and in many cased implemented) we agreed that we do not need to create use cases for these. We will write the use cases where they are needed to provide the details behind functional requirements as needed.
Several participants offered to provide use cases before the next meeting. These can be sent to the mailing list or direct to [rorme@daisy.org](mailto:rorme@daisy.org).

In the next meeting we will review the collection of use cases and the requirements document with the requirements adapted from epubtest.org.

Next meeting is on January 27 at 15 UTC / 16 CET

## Kick off meeting 16 December 2024
### Setting the scene
The kick off meeting was to brief interested people on the initiative, to welcome initial questions and comments, and propose start date and cadence of the working group meetings.

We had more than 40 people register for the meeting, with diverse organisations and many countries represented. As requested, we made a recording of the kickoff session which can be viewed at https://youtu.be/yyk6wTAHT38. 

Kirsten described the background to the initiative, providing an updated version of the short presentation given to the DAISY Board in November.

Richard explained that the motivation of this project is to enhance the experience of print disabled people using apps to read accessible content, leveraging the collective expertise and experiences of DAISY Consortium members and friends.

He mentioned that the primary audience is DAISY members and other providers of specialist reading services involved in evaluating, procuring, or developing solutions for reading services. 

The project output will be a document that expresses user requirements of individuals with diverse print disabilities for reading digital publications. The document will be highly valuable for the developers of specialized reading systems and provide inspiration for mainstream reading solutions.

For the avoidance of doubt, the project is not DAISY Consortium developing an app, but to support DAISY members and Friends who develop or commission apps.

DAISY already has an initiative at epubtest.org and Richard explained some key differences:
-	This initiative is not specific to EPUB
-	We will want to develop user requirements for both etext and audio
-	This is aspirational rather than fundamental requirements because the bar is rightly higher for services specific to people with print disabilities (for example, a DAISY library) than for mainstream services such as a commercial ebook platform.

### Questions and discussion

Irmgaard: Can we send a link of the meeting recording for those unable to attend?
Richard: Yes, this will be done.

Mary: will the requirements be specific about features such as the ability to highlight, make notes, etc.

Rick: Any chance of involving the browser engines? Given that app developers are highly dependent on browser manufacturers, perhaps they can be invited to participate.
Richard: Thanks for the suggestion.

Rick: if we were to pick a point in the future (12, 18, 24 months) and look back on this project as a success, what would that look like?
Richard: something along the lines of: the user requirements document offers something genuinely new, with clearly expressed requirements app that is helping developers understand why existing solutions do not meet all complex needs. 

Brian: would it be possible to reach out to the membership of a group such as ATHEN, where there are many professionals who accommodate students with disabilities in education. Perhaps we could get their input via a survey.

Richard: this is an important stakeholder community; we should find ways to get their insights.
Frank: will this project also include requirements for the distribution system, such as ODPS or DODP?

Richard: if agreed as a use case, the document should describe the requirements for discovery. I’m guessing it would not specify the protocol. By the way, the DAISY technical meetings have the topic of distribution protocols on their agenda.
Charles: were the leading app developers invited, what is the level of buy in?

Richard: we reached out to many, but we probably did not get them all. More suggestions welcome, and please encourage developers who you don’t see present. For the ones we spoke to, they see the value in the initiative and want to engage with the community.

### Working methods
We will have regular working group meetings supported by a mailing list and GitHub repo.

Participants are invited to [join the project mailing list](https://daisylists.org/postorius/lists/reading-apps-ux-reqs.daisylists.org/) which will be used to share information, ask questions, and announce activities.

We will soon start to collect issues and existing resources in the [GitHub repo](https://github.com/daisy/reading-apps-ux-reqs/issues).

The working group meetings will be alternate weeks starting 13 January at 15 UTC. A calendar invite will be sent to those who registered for the kickoff meeting and to the email list.

In terms of timescales, are targeting initial duration 4-6 months, and then if DAISY members and developers see the value, there could continuation.
-	January we will be start developing use cases/user stories/scenarios (drawing on personas and existing material from services and developers.
-	February we will start work on functional requirements.
-	March we will start work on the user requirements document we are targeting having a first draft out for comment in May.

Richard and Kirsten concluded by thanking everyone for their interest in this DAISY project.

