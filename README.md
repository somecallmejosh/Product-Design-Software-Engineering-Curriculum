# Product Design Engineering: A Self-Paced Learning Path

I couldn't find a learning path built for the product design engineer role in software. This is a collection of books, online courses, articles, and other resources for teaching yourself that role. It comes in two versions: one that uses only free resources and one that mixes in paid resources where they are worth the cost.

## Using this guide

- **Go at your own pace.** There are no deadlines, terms, or grades. Some people will move through a stage in a few months. Others will spend a year or more on it.
- **Work through the stages in order, loosely.** The four stages build on each other. Foundations come first, then craft, then systems, then practice. You can skip topics you already know or revisit earlier ones at any time.
- **Pick one resource per topic.** Most topics list several options. One is usually enough. Use the others as references or second explanations.
- **Build things as you go.** Apply each topic to a project of your own, and finish small projects before starting large ones.
- **Keep the ongoing practices going throughout.** Design critique and code review are habits to build alongside every stage.
- **Treat the deep dives as optional.** They cover computer science topics that are useful but not required for the role.
- **Mix the two paths.** The free and paid paths cover the same topics. Swap in a paid resource for any topic where you want more depth or structure.

## Free learning path

Every resource in this list is free to read or free to audit. Notes flag the exceptions and limits.

### Stage 1: Foundations

#### Programming in TypeScript, then one lower-level language

- [The TypeScript Handbook](https://typescriptlang.org/docs/handbook/intro): the official TypeScript documentation, written to explain the language to everyday programmers.
- [Beginner's TypeScript (Total TypeScript)](https://www.totaltypescript.com/tutorials/beginners-typescript): a free interactive tutorial with hands-on exercises.
- [CS50x (Harvard)](https://cs50.harvard.edu/x/): Harvard's introductory computer science course. It starts in C and is free to take through OpenCourseWare.

#### HTML, CSS, and the web platform, taught as engineering

- [MDN Learn web development: core modules](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core): structured modules on HTML, CSS, JavaScript, accessibility, and version control.
- [web.dev Learn HTML](https://web.dev/learn/html): a 22-article HTML course for developers.
- [web.dev Learn CSS](https://web.dev/learn/css): a 39-article CSS course and reference.

#### Visual design: typography, layout, color, and hierarchy

- [Butterick's Practical Typography](https://practicaltypography.com/): a web-based typography book. It's free to read, and the author asks readers to pay if they can.
- [Material Design 3 foundations](https://m3.material.io/foundations): Google's guidance on layout, interaction, and accessibility patterns.
- [web.dev Learn Design](https://web.dev/learn/design): a 17-article course on responsive layout, theming, and media queries. It covers responsive design, not general visual design.

#### Sketching and prototyping, from paper to code

- [Figma Learn Design: Getting started in design](https://figma.com/resource-library/getting-started-in-design/): Figma's free self-paced course on UI design, wireframing, and prototyping.
- [GOV.UK Service Manual: Making prototypes](https://www.gov.uk/service-manual/design/making-prototypes): guidance on prototype types, from pen-and-paper sketches to code prototypes.

#### Technical and interface writing

- [Google technical writing courses](https://developers.google.com/tech-writing): the free courses Google uses to teach its engineers technical writing.
- [Writing Helpful Error Messages (Google)](https://developers.google.com/tech-writing/error-messages): a self-study course on error messages that say what went wrong and how to fix it.
- [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/): Microsoft's style and terminology guide for apps, websites, and other communication.
- [Google developer documentation style guide](https://developers.google.com/style): Google's editorial guidelines for clear, consistent technical documentation.

### Stage 2: Craft

#### Accessibility: semantic HTML, assistive technology, and WCAG

- [Digital Accessibility Foundations (W3C WAI)](https://www.w3.org/WAI/courses/foundations-course): a self-paced course from the W3C Web Accessibility Initiative. It's free, with an optional paid certificate.
- [ARIA Authoring Practices Guide (W3C)](https://www.w3.org/WAI/ARIA/apg/): design patterns with working examples, keyboard interaction guidance, and accessible naming.
- [How to Meet WCAG: quick reference (W3C)](https://www.w3.org/WAI/WCAG22/quickref/): a filterable reference to all Web Content Accessibility Guidelines (WCAG) success criteria.
- [web.dev Learn Accessibility](https://web.dev/learn/accessibility): a 21-article accessibility course and reference.

#### Interaction design, perception, and cognition

- [Interaction Design Specialization (UC San Diego, Coursera)](https://www.coursera.org/specializations/interaction-design): an eight-course series that includes perception and cognition principles. It's free to audit. Certificates cost money.
- [10 Usability Heuristics for User Interface Design (Nielsen Norman Group)](https://www.nngroup.com/articles/ten-usability-heuristics/): Jakob Nielsen's ten heuristics with examples.
- [Laws of UX](https://lawsofux.com/): Jon Yablonski's collection of interface design principles, such as Fitts's Law and Hick's Law.

#### Component architecture and state management

- [Thinking in React](https://react.dev/learn/thinking-in-react): the official tutorial on breaking an interface into components and deciding where state lives.
- [React: Learn](https://react.dev/learn): the official self-paced React course. Its Managing State chapter covers state structure, reducers, and context.

#### Data structures and algorithms, in one applied course

- [JavaScript Algorithms and Data Structures (freeCodeCamp)](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures-v8/): a project-based certification. freeCodeCamp now labels this version "Legacy."
- [Algorithms, Part I (Princeton, Coursera)](https://www.coursera.org/learn/algorithms-part1): data structures, sorting, and searching in Java. The course page says all features are free.
- [MIT OpenCourseWare 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes): lecture videos, notes, and problem sets with solutions.

#### Databases, HTTP, and API design

- [CS50's Introduction to Databases with SQL (Harvard)](https://cs50.harvard.edu/sql): a free course on relational databases, schema design, and querying.
- [Overview of HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview): how clients, servers, requests, and responses work.
- [Best practices for RESTful web API design (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design): resource URIs, HTTP methods, pagination, and versioning.
- [Google API Improvement Proposals](https://google.aip.dev/general): Google's API design guidance, grouped by resource design, operations, and compatibility.

#### User research methods

- [18F Methods](https://guides.18f.org/methods/about/): method cards for human-centered design, grouped into Discover, Decide, Make, and Validate. The site is archived as of January 20, 2025.
- [When to Use Which User-Experience Research Methods (Nielsen Norman Group)](https://nngroup.com/articles/which-ux-research-methods/): a map of 20 research methods and when each one fits.
- [GOV.UK Service Manual: User research](https://www.gov.uk/service-manual/user-research): guidance on planning research, running sessions, and sharing findings.

### Stage 3: Systems

#### Design systems: tokens, component API design, versioning, and governance

- [Atomic Design (Brad Frost)](https://atomicdesign.bradfrost.com/): a book on building interface systems from small parts. The full text is readable online.
- [Design Systems for Developers (Storybook)](https://storybook.js.org/tutorials/design-systems-for-developers/): a nine-chapter tutorial on building, testing, documenting, and distributing a design system.
- [Design Tokens Community Group](https://www.designtokens.org/): the home of the design tokens specification. The first stable version is 2025.10.
- [Semantic Versioning 2.0.0](https://semver.org/): the versioning specification.

#### Testing, performance, and observability

- [web.dev Learn Testing](https://web.dev/learn/testing/welcome): a course on testing fundamentals, automated and manual testing, and where to run tests.
- [Testing Library: guiding principles](https://testing-library.com/docs/guiding-principles/): the principles behind testing components the way people use them.
- [web.dev Learn Performance](https://web.dev/learn/performance): a course on web performance concepts and techniques for people new to the topic.
- [Observability primer (OpenTelemetry)](https://opentelemetry.io/docs/concepts/observability-primer): an introduction to core observability concepts.
- [Monitoring Distributed Systems (Google SRE book)](https://sre.google/sre-book/monitoring-distributed-systems/): the monitoring chapter of Google's Site Reliability Engineering book.

#### Motion design

- [Using CSS animations (MDN)](https://developer.mozilla.org/docs/Web/CSS/Guides/Animations/Using): a guide to CSS animations.
- [Using the Web Animations API (MDN)](https://developer.mozilla.org/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API): a guide to animating with JavaScript.
- [Understanding motion (Material Design)](https://material.io/design/motion): Google's guidance on motion in interfaces. This is the older Material Design site.

#### Product thinking: metrics, prioritization, and business models

- [Shape Up (Ryan Singer, Basecamp)](https://basecamp.com/shapeup): a book on shaping, betting on, and building product work. It's readable online.
- [Startup School (Y Combinator)](https://www.startupschool.org/): a free self-paced course on planning a minimum viable product, launching, and growing users.

#### Statistics for experimentation

- [OpenIntro Statistics](https://www.openintro.org/book/os/): an introductory textbook covering probability, distributions, inference, and regression. The PDF is free.
- [How Not To Run an A/B Test (Evan Miller)](https://www.evanmiller.org/how-not-to-run-an-ab-test.html): an article on why stopping a test early inflates false positives.
- [Statistics and Probability (Khan Academy)](https://www.khanacademy.org/science/statistics-probability): Khan Academy's statistics course.

#### Building with AI tools and designing AI interfaces

- [People + AI Guidebook (Google PAIR)](https://pair.withgoogle.com/guidebook): a toolkit for teams building human-centered AI products.
- [HAX Toolkit (Microsoft)](https://www.microsoft.com/en-us/haxtoolkit/about/): 18 guidelines for human-AI interaction, with design patterns and a workbook.
- [Anthropic Academy](https://anthropic.skilljar.com/): free courses on building with Claude, including the API and Model Context Protocol.

#### Real-world experience: internships and mentored open source

- [Google Summer of Code](https://summerofcode.withgoogle.com/): a mentored open source programming project that runs 12 weeks or longer.
- [Outreachy](https://www.outreachy.org/): paid remote open source internships for people who face under-representation or bias in tech.
- [Summer 2027 tech internships (SimplifyJobs and Pitt CSC)](https://github.com/SimplifyJobs/Summer2027-Internships/activity): a public list of internship postings, updated daily. The link opens the repository's activity page.

### Stage 4: Practice

#### A long-running project with real users, shipped and then maintained

- [Full Stack Open (University of Helsinki)](https://fullstackopen.com/en/about/): a free course on React, Node.js, testing, TypeScript, continuous integration, and containers.
- [The Twelve-Factor App](https://12factor.net/): twelve principles for building and operating software-as-a-service apps.
- [CS50's Web Programming with Python and JavaScript (Harvard)](https://cs50.harvard.edu/web): a free course on designing and building web apps, ending in a final project.

#### Work in a large legacy codebase

- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/): how to orient yourself in an existing project and submit issues and pull requests.
- [Software Engineering at Google](https://abseil.io/resources/swe-book): a book on the practices Google uses to keep a codebase healthy over time. The HTML version is free.
- [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/): a class on the shell, debugging, profiling, and version control.

#### Ethics, privacy, and deceptive patterns

- [Deceptive Patterns](https://deceptive.design/about-us): a catalog of deceptive pattern types, with related laws and enforcement actions.
- [Ethics in Technology Practice (Markkula Center, Santa Clara University)](https://www.scu.edu/ethics-in-technology-practice/): free workshop materials for designers and engineers, including a decision-making framework and case studies.
- [web.dev Learn Privacy](https://web.dev/learn/privacy/welcome): a five-module course on building privacy-preserving websites.

#### Presenting and defending decisions to non-technical stakeholders

- [UX Stakeholders: Study Guide (Nielsen Norman Group)](https://www.nngroup.com/articles/stakeholders-study-guide/): a collection of articles and videos on involving and presenting to stakeholders. The guide is free. Some linked courses cost money.
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/): Malte Ubl's article on recording decisions and trade-offs in a design doc.
- [Architectural Decision Records](https://adr.github.io): templates and practices for recording one decision with its rationale and consequences.

### Ongoing practice

#### Design critique

- [Design Critiques: Encourage a Positive Culture to Improve Products (Nielsen Norman Group)](https://www.nngroup.com/articles/design-critiques/): how to facilitate a critique and build it into a team process.
- [How To Run a Design Critique (Scott Berkun)](https://scottberkun.com/essays/23-how-to-run-a-design-critique/): an essay on goals, ground rules, and facilitation for small-group critiques.

#### Code review

- [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/): Google's documentation of its code review process, with guides for reviewers and authors.
- [Conventional Comments](https://conventionalcomments.org/): a standard format for labeling review comments, such as suggestion, issue, and question.
- [thoughtbot code review guide](https://github.com/thoughtbot/guides/blob/master/code-review/README.md): a short guide for reviewing code and having your code reviewed.

### Optional deep dives

#### Compilers, operating systems internals, and discrete math

- [Crafting Interpreters (Robert Nystrom)](https://craftinginterpreters.com): a book on building a scripting language. The whole book is free to read online.
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/): a textbook on virtualization, concurrency, and persistence. The chapter PDFs are free.
- [MIT OpenCourseWare 6.042J Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/?hl=en-US): a discrete math course with video lectures and problem sets.

## Paid learning path

### Stage 1: Foundations

- **Programming in TypeScript, then one lower-level language**
  - TypeScript: [The TypeScript Handbook](https://typescriptlang.org/docs/handbook/intro). Free.
  - Lower-level language: [CS50x (Harvard)](https://cs50.harvard.edu/x/). Free.
- **HTML, CSS, and the web platform, taught as engineering:** [CSS for JavaScript Developers (Josh W. Comeau)](https://css-for-js.dev/). $399.
- **Visual design: typography, layout, color, and hierarchy:** [Refactoring UI (Adam Wathan and Steve Schoger)](https://www.refactoringui.com/). $149 or $249, depending on the package.
- **Sketching and prototyping, from paper to code:** [Figma Learn Design: Getting started in design](https://figma.com/resource-library/getting-started-in-design/). Free.
- **Technical and interface writing:** [Google technical writing courses](https://developers.google.com/tech-writing). Free.

### Stage 2: Craft

- **Accessibility: semantic HTML, assistive technology, and WCAG:** [Practical Accessibility (Sara Soueidan)](https://practical-accessibility.today/). $399.
- **Interaction design, perception, and cognition:** [Interaction Design Specialization (UC San Diego, Coursera)](https://www.coursera.org/specializations/interaction-design). Free to audit.
- **Component architecture and state management:** [React: Learn](https://react.dev/learn). Free.
- **Data structures and algorithms, in one applied course:** [Algorithms, Part I (Princeton, Coursera)](https://www.coursera.org/learn/algorithms-part1). Free.
- **Databases, HTTP, and API design**
  - Databases: [CS50's Introduction to Databases with SQL (Harvard)](https://cs50.harvard.edu/sql). Free.
  - HTTP: [Overview of HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview). Free.
  - API design: [Best practices for RESTful web API design (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design). Free.
- **User research methods:** [Just Enough Research, 2024 edition (Erika Hall)](https://www.mulebooks.com/just-enough-research). $24.

### Stage 3: Systems

- **Design systems: tokens, component API design, versioning, and governance:** [Design Systems for Developers (Storybook)](https://storybook.js.org/tutorials/design-systems-for-developers/). Free.
- **Testing, performance, and observability**
  - Testing: [web.dev Learn Testing](https://web.dev/learn/testing/welcome). Free.
  - Performance: [web.dev Learn Performance](https://web.dev/learn/performance). Free.
  - Observability: [Getting Started with OpenTelemetry (Linux Foundation, LFS148)](https://training.linuxfoundation.org/training/getting-started-with-opentelemetry-lfs148/). Free.
- **Motion design:** [Whimsical Animations (Josh W. Comeau)](https://whimsy.joshwcomeau.com/). $299.
- **Product thinking: metrics, prioritization, and business models:** [Inspired, 2nd edition (Marty Cagan)](https://porchlightbooks.com/products/inspired-marty-cagan-9781119387503). $32.
- **Statistics for experimentation:** [Trustworthy Online Controlled Experiments (Kohavi, Tang, and Xu)](https://bookshop.org/p/books/trustworthy-online-controlled-experiments-a-practical-guide-to-a-b-testing-diane-tang/de8c7e4e10b6a1b0). $49.50.
- **Building with AI tools and designing AI interfaces**
  - Building with AI tools: [Anthropic Academy](https://anthropic.skilljar.com/). Free.
  - Designing AI interfaces: [People + AI Guidebook (Google PAIR)](https://pair.withgoogle.com/guidebook). Free.
- **Real-world experience: internships and mentored open source:** [Google Summer of Code](https://summerofcode.withgoogle.com/). Free to apply.

### Stage 4: Practice

- **A long-running project with real users, shipped and then maintained:** [Full Stack Open (University of Helsinki)](https://fullstackopen.com/en/about/). Free.
- **Work in a large legacy codebase:** [Working Effectively with Legacy Code (Michael Feathers)](https://www.informit.com/store/working-effectively-with-legacy-code-9780131177055). $64.99.
- **Ethics, privacy, and deceptive patterns:** [Deceptive Patterns](https://deceptive.design/about-us). Free.
- **Presenting and defending decisions to non-technical stakeholders:** [Articulating Design Decisions, 2nd edition (Tom Greever)](https://www.barnesandnoble.com/w/articulating-design-decisions/tom-greever/1120974963). $49.99.

### Ongoing practice

- **Design critique:** [Discussing Design (Adam Connor and Aaron Irizarry)](https://bookshop.org/p/books/discussing-design-improving-communication-and-collaboration-through-critique-adam-connor/8126855). $34.99.
- **Code review:** [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/). Free.

### Optional deep dives

- **Compilers:** [Crafting Interpreters (Robert Nystrom)](https://craftinginterpreters.com). Free to read online.
- **Operating systems internals:** [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/). Free.
- **Discrete math:** [MIT OpenCourseWare 6.042J Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/?hl=en-US). Free.
