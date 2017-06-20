### Stage 0 - Project Selection and Introduction
- [x] Form into a team of ~<=4 students (choose wisely)
- [x] Select a known open source project
  - Constrains: the project should be: interesting to you, big & complex enough, **actively** developed on github (>100 PRs in last year), has an automated test suite (using updated engineering practices and tools), used by someone (something is on stake), a whole product might suit as better than a mere library, and seem to miss documenation.
  - Here are some sources for ideas and inspiration: [leading github projects](https://github.com/showcases), Book: [The Architecture of Open Source Applications](http://www.aosabook.org/en/index.html), Local: [Hasadna](http://www.hasadna.org.il/projects/) (The Public Knowledge Workshop), [Last year's projects][last-year-proejcts], See also below a starting list of [suggestions](./#project-suggestions).
- [x] Fork the [ASOSMA] book repo and add a folder with a README.md page for your chapter and link it also from the main book README page (decides whether to collaborate through a shared (private?) team repository or by PRs), add:
  - Project name, original project repository and your team members (linked usernames), send a PR for that ASAP to reserve your subject.
  - Highly recommended: setup an issue tracking system to coordinate your work and report effort and progress (repository settings -> mark the issues line for operating it). Upon  closing an issue to add you actual effort).
        - Plan your overall project by adding dated milestones according to the course plan and your preferences.
        - Start planning next iteration work.
  - See also a similiar book project example: [2015][Desosa-book], [2016][Desosa-book16], [2017][Desosa-book17],.

### Stage 1 - Introducion (@leahpar47)

- [x] Start your introduction section, including:
  - General details about the project (homepage, repository, development team, communications)
  - project fit for our book (why it was chosen?).
  - Describe the model of the development process (more in stage 2).
  - Review availaibe resources, especially concerning modeling and architecture  (repos, papers, posts, issues/bugs).
  - Add a few images or diagrams to support the above.

### Stage 2 - Views and Prespectives
- [ ] Fork the project's repository and add a documentation folder (consider developing it, e.g., according to this [branching model], or the one required by the projcet's development process) (@ilyakrasnov).
  - add a link to your fork to the introduction section.
- [ ] Describe the given documentation and general source code structure (@ilyakrasnov).
- [ ] Analyze and describe the main requirements/features of the product (stakeholder view) (@ilyakrasnov).
- [ ] Analyze and describe the major or important designs with UML diagrams and or other modeling means (e.g. sketeches (Calico), views, [C4][structurizr]) (@zakinata). https://blogwavi.wordpress.com/react-class-diagram/
- [ ] Review the architectural style of the project using 2-3 of the most suitable Viewpoints and Prespectives from the course's book ([Book-Reference]). Use the book's [template](http://www.viewpoints-and-perspectives.info/vpandp/wp-content/themes/secondedition/doc/registered/RozanskiAndWoods-Architecture-Description-Template.pdf)s. We are especially concened in this stage with the Development view. Describe how you used the book's checklists to ensure that the viewpoint are well developed. (@zakinata)
- [ ] Describe a few challenges for this project (e.g., a missing important feature, known bugs). (@leahpar47)
- [ ] Try to validate your analysis with the project team and report about it. (@leahpar47)

### Stage 3 - Metrics, Variability and Quality Measures
- [ ] Describe how the project is coping with the pace of change commonly expected from software, e.g. testing, maintianability, and other means. (@leahpar47)
- [ ] Describe the applicability of a design metric tool (e.g. CodeClimate, CodeBeat) to the project code. (@ilyakrasnov)
- [ ] Describe how at least 2 qualities are handled, especially from the prespectives of changeability (evolution) and security (if the product is not a service define others, again use the book's template) (@zakinata)

### [ ] Stage 4 - Presentation, Feedback and Finizlize
- Present your work in one of the 2 last lectures (~15 min. +10 min. Q&A), if you prepare slides or clips add them to the documentation and/or book.
- You are encourage to contribute back the modeling documentation or other help.
- Describe your interacion and contribution to the project (documentation, fixing or reporting bugs/ open issues, improve development process and even the chapter you wrote).
- Finish your book chapter, add an abstract and inroduction sections, and a summary section discussing what you've learned from the course and the book project, how modeling contributed to your work (or how it got in the way..) and how you spent your time (an important habbit).
