<style>
figure {
    margin: 20px 0;
    text-align: center;
    break-inside: avoid;
    page-break-inside: avoid;
}

figure img {
    max-width: 100%;
    height: auto;
    object-fit: contain;
}

figcaption {
    font-size: 10pt;
    font-style: italic;
    line-height: 1.4;
    margin-top: 10px;
}

@media print {
    figure img {
        max-height: 6.5in;
    }

    h1, h2, h3, h4 {
        break-after: avoid-page;
        page-break-after: avoid;
    }
}
</style>

# StudySync: Developing an AI-Assisted Study Companion

**Kassidy Flick**  
CSPB 3112 – Professional Development in Computer Science  
University of Colorado Boulder  
Fall 2026

**GitHub Repository:** [github.com/kflick3r/StudySync](https://github.com/kflick3r/StudySync)  
**Live Application:** [StudySync](https://study-sync-study-buddy.streamlit.app/)  
**Professional Portfolio:** [kflick3r.github.io](https://kflick3r.github.io/)

## 1. Introduction

StudySync is an AI-assisted study application that takes student-provided course materials and turns them into structured study resources and interactive practice activities. My vision was to create an application that helps students review course material, practice concepts, identify gaps in their understanding, and receive constructive feedback rather than simply providing answers.

My professional development goal was to strengthen my software development skills while gaining practical experience with large language model (LLM) API integration, prompt and context design, AI output evaluation, and responsible AI use in education. I also wanted to develop a functional application that I could include in my professional portfolio.

To keep the project manageable within the semester, I narrowed the initial scope to Natural Language Processing (NLP) and defined a minimum viable product (MVP) consisting of four study tools:
- **Review Guide:** Generates organized study guides.
- **Flashcards:** Supports recall through interactive question-and-answer pairs.
- **Multiple Choice:** Provides practice questions with immediate feedback and explanations.
- **Short Response:** Evaluates written responses and encourages student self-assessment.

Together, these tools support one complete study workflow:

**Provide course material → Generate study resources → Practice the material → Receive feedback**

By the end of the semester, I completed, deployed, and evaluated all four study tools.

## 2. Background and Motivation

My motivation for developing StudySync came primarily from my experience as an online computer science student. While I have had some very involved professors, I have also taken asynchronous courses with limited opportunities to interact with instructors and other students. Learning difficult material independently can feel isolating, especially when the concepts are brand new. 

Throughout my computer science degree, I have found AI to be a valuable study companion. I have used it to organize notes, explain difficult concepts, generate practice questions, and evaluate my understanding. I wanted to explore how that type of support could be incorporated into a more purposeful educational application.

Having worked as a teacher before transitioning into computer science, I recognize the importance of active learning, formative assessment, and constructive feedback. I wanted StudySync to encourage students to engage with their course material rather than rely on AI to complete their work.

From a professional development perspective, StudySync provided an opportunity to combine my background in education with my interests in software development and artificial intelligence. Although I had experience with programming and machine learning through my coursework, this project required me to design, implement, test, and deploy a complete application with a specific user and purpose in mind.

## 3. Methodology, Materials and Methods

### 3.1 Project Planning and Scope

I approached StudySync as an iterative software development project. I began by creating a project proposal, defining an MVP, developing interface wireframes, and breaking development into smaller milestones.

After receiving feedback on my original proposal, I narrowed the scope of the application to NLP course material. Since I was taking an NLP course during the same semester, I had access to detailed notes and was familiar enough with the subject to evaluate the generated content.

I prioritized four study tools that could be implemented and evaluated individually. Features such as document uploads, user accounts, persistent storage, progress tracking, and support for additional subjects were excluded from the MVP. An open-ended question-and-answer feature, tentatively called Ask StudySync, was identified as a stretch goal.

Although I originally planned to use Jira, I ultimately relied on my MVP specification, development milestones, and weekly progress updates to manage the project. I documented my progress, challenges, and design decisions through my professional portfolio website and Piazza.

### 3.2 Technology Stack

I selected a relatively simple technology stack that allowed me to focus more on functionality, AI integration, and evaluation without developing a separate frontend and backend.

| Technology | Purpose |
|---|---|
| Python | Core application logic and API integration |
| Streamlit | Interactive web application and user interface |
| Google Gemini API | Study resource generation and short-response evaluation |
| HTML/CSS | Interface customization |
| JSON | Structured AI responses |
| Git and GitHub | Version control and documentation |
| Streamlit Community Cloud | Public application deployment |

I initially planned to use OpenAI's API but encountered billing requirements during development. I switched to Google's Gemini API, which allowed me to develop and test the application for free. 

Streamlit allowed me to build an interactive, multipage application primarily in Python, leaving more time to focus on the study tools and AI integration.

### 3.3 Learning Resources and AI-Assisted Development

Throughout the project, I relied on technical documentation, academic research, AI-assisted learning, and feedback from my professor and peers.

The official Streamlit and Gemini API documentation served as my primary technical references. I used these resources to learn about interactive components, multipage applications, session state, deployment, API requests, and structured responses.

I frequently used ChatGPT and Claude to explore implementation approaches, understand unfamiliar technologies, troubleshoot errors, refine prompts, and evaluate design decisions. AI assistance was also used for selected implementation tasks, including constructing Google Search URLs for the Review Guide verification feature. I reviewed, adapted, and tested AI-assisted suggestions before incorporating them into the application.

When developing my evaluation methodology, I explored two research papers:
- *SummEval: Re-evaluating Summarization Evaluation* (Fabbri et al., 2021).
- *Asking and Answering Questions to Evaluate the Factual Consistency of Summaries* (Wang et al., 2020), which introduces the QAGS evaluation framework.

These papers helped me understand the importance of evaluating generated content and checking its factual consistency with the source material. Although I did not directly implement these evaluation frameworks, they inspired the rubric I used for my application's evaluation.

Feedback from my professor and peers also influenced the direction of StudySync. Weekly Piazza discussions provided opportunities to share progress, discuss challenges, receive suggestions, and reflect on my development process.

### 3.4 Application Design and Architecture

Before implementing the study tools, I created wireframes to envision the application's structure, navigation, and intended user experience.

StudySync was designed around a shared set of student-provided course materials. Students begin by entering their NLP notes as plain text or Markdown on the landing page. Then, they navigate to the Study Tools dashboard and select how they would like to study.

The application consists of six primary pages:
- Landing Page
- Study Tools Dashboard
- Review Guide
- Flashcards
- Multiple Choice
- Short Response

<figure>
    <img src="../images/landing_page.png"
         alt="StudySync Landing Page"
         style="width: 90%;">
    <figcaption>
        Figure 1. StudySync landing page, where students
        provide their course material before accessing
        the study tools.
    </figcaption>
</figure>

One of the most important technical components of StudySync is Streamlit's session state. Because Streamlit reruns application scripts in response to user interactions, I needed to find a way for information to persist between interactions and pages.

Session state allows StudySync to retain course material, generated study resources, submitted answers, and progress throughout a study session. Students can move between tools without repeatedly entering their notes or unnecessarily regenerating content.

### 3.5 AI Integration and Prompt Engineering

StudySync sends student-provided course material to Gemini along with instructions specific to the selected study tool. I designed prompts that instructed Gemini to use the supplied material as its primary context rather than relying entirely on general model knowledge.

Each tool required different instructions and output structures. Review Guide required organized explanations, Flashcards required concise question-and-answer pairs, and Multiple Choice required questions, answer choices, correct answers, and explanations. Short Response required open-ended questions, sample answers, key-point checklists, and individualized feedback.

I experimented with different prompts to improve accuracy, coverage, clarity, and usefulness. I also worked with structured JSON responses so that generated content could be processed and displayed through interactive application components.

This process required considering both the quality of the generated information and whether the response followed a structure that the application could successfully process.

### 3.6 Study Tool Implementation

#### Review Guide

Review Guide was the first study tool I implemented. It generates a structured review guide containing important concepts, terminology, explanations, and relationships between ideas.

I also incorporated a verification feature that identifies potentially incorrect or uncertain information and provides Google Search links for further investigation. Rather than automatically treating AI-generated corrections as authoritative, the feature encourages students to investigate information independently. This is the only tool that checks the provided notes for inaccuracies. The idea was for students to review their own notes first, then go on to the other tools to study. 

#### Flashcards

The Flashcards tool supports active recall by generating question-and-answer pairs based on the student's notes.

Students can view one flashcard at a time, reveal or hide the answer, navigate between cards, and shuffle the deck. Implementing this feature required managing the generated flashcards, current card position, and answer visibility.

Prompt revisions focused on improving question variety, reducing repetition, and encouraging conceptual understanding rather than exclusively testing definitions.

<figure>
    <div style="display: flex; gap: 12px;
                justify-content: center;
                align-items: flex-start;">
        <img src="../images/flashcards-hidden.png"
             alt="Flashcard with answer hidden"
             style="width: 48%; height: auto;">
        <img src="../images/flashcards-revealed.png"
             alt="Flashcard with answer revealed"
             style="width: 48%; height: auto;">
    </div>
    <figcaption>
        Figure 2. The Flashcards tool supports active
        recall by allowing students to reveal answers
        after attempting to recall the information
        independently.
    </figcaption>
</figure>

#### Multiple Choice

The Multiple Choice tool generates practice questions with selectable answers and explanations.

Students receive immediate feedback after checking an answer. Submitted answers are locked, and the application tracks progress throughout the quiz. After completing the questions, students can view their score, submitted answers, correct answers, and explanations.

Students can also retry the existing questions or generate a new question set. This feature required additional logic for managing answer selections, tracking completed questions, calculating scores, and resetting the quiz state.

#### Short Response

Short Response was the most complex study tool since it required evaluating an open-ended answer. It requires more than comparing a selected response with a predefined correct answer.

Students respond to questions in their own words and can optionally complete a self-assessment using a checklist of important concepts.

Gemini evaluates each submitted response and provides:
- A score from 0–5.
- An explanation of what the student got right.
- Suggestions for improvement.
- A stronger example answer.
- An overall assessment.

The results page displays individual evaluations, an average score, and a comparison between the student's self-assessment and Gemini's identified key points.

I included the self-assessment comparison to help students reflect on whether their perceived understanding aligns with the understanding demonstrated in their responses. Gemini's evaluations are presented as formative study feedback rather than definitive grades.

<figure style="text-align: center; break-inside: avoid;">
    <img src="../images/short_response_self_assessment.png"
         alt="Short Response Self-Assessment"
         style="width: 70%; height: auto;">
    <figcaption>
        Figure 3. Students compare their submitted 
        response with a sample answer and identify 
        which key points they believe their response 
        covered.
    </figcaption>
</figure>

### 3.7 Deployment

After completing the four study tools, I deployed StudySync using Streamlit Community Cloud. The deployment process involved connecting my GitHub repository, configuring application dependencies, and providing the Gemini API key through Streamlit's secrets configuration.

The deployed application can be accessed through a web browser without requiring users to install Python, configure dependencies, or obtain their own API key.

Deployment also allowed me to test the application outside my local development environment. All four study tools successfully operated in the hosted application during testing.

### 3.8 Testing and Evaluation Methodology

Testing was conducted throughout development and again after deployment. The final evaluation focused on application functionality, AI-generated content quality, and short-response feedback.

I used the same set of NLP course notes on Logistic Regression for Text Classification across all four study tools. I evaluated three successful generations per tool using four-criterion rubrics adapted to the purpose of each feature.

| Study Tool | Evaluation Criteria |
|---|---|
| Review Guide | Accuracy, Coverage, Relevance, Organization |
| Flashcards | Accuracy, Coverage, Clarity, Study Value |
| Multiple Choice | Accuracy, Coverage, Clarity, Question Quality |
| Short Response | Accuracy, Coverage, Clarity, Question Quality |

Each criterion was scored from 0–5, resulting in a maximum content-quality score of 20 points per generation. A separate factual-consistency rating from 0–5 assessed whether the generated information accurately reflected the source material without introducing incorrect or unsupported claims.

Functional testing examined content generation, navigation, mathematical formatting, answer submission, feedback, progress tracking, results, regeneration, and error handling.

For Short Response, I constructed 15 test answers representing different levels of understanding, including correct, partially correct, incorrect, incomplete, and intentionally misleading responses. I compared Gemini's scores and feedback with my expected assessments.

I also tested the optional self-assessment feature by leaving checklists incomplete, selecting appropriate key points, and intentionally overestimating or underestimating the understanding demonstrated in my responses.

Successful outputs, generation failures, functional observations, and potential improvements were documented in my final evaluation materials.

## 4. Results and Project Assessment

### 4.1 Completed MVP

By the end of the semester, I successfully completed, deployed, and tested the StudySync MVP. All four planned study tools were implemented and functional in the deployed application.

| MVP Feature | Status |
|---|---|
| Course material input and editing | Complete |
| Study Tools dashboard and navigation | Complete |
| Review Guide generation | Complete |
| Interactive Flashcards | Complete |
| Multiple Choice practice and feedback | Complete |
| Short Response practice and AI evaluation | Complete |
| Student self-assessment | Complete |
| Practice session results | Complete |
| Public application deployment | Complete |
| Final testing and evaluation | Complete |

<figure style="text-align: center; break-inside: avoid;">
    <img src="../images/dashboard.png"
         alt="StudySync Dashboard"
         style="width: 90%; height: auto;">
    <figcaption>
        Figure 4. The completed StudySync dashboard 
        provides access to all four study tools while 
        retaining the student's course material 
        throughout the session.
    </figcaption>
</figure>

Although some reliability and usability improvements remain, the application successfully demonstrates the complete study workflow established in my MVP specification.

### 4.2 Final Testing and Evaluation Results

The final evaluation consisted of twelve successful generations, with three generations per study tool. Two additional unsuccessful Multiple Choice regeneration attempts were documented.

| Study Tool | Test 1 (/20) | Test 2 (/20) | Test 3 (/20) | Average (/20) | Content Quality | Avg. Factual Consistency (/5) |
|---|---:|---:|---:|---:|---:|---:|
| Review Guide | 18 | 18 | 18 | 18 | 90% | 4 |
| Flashcards | 19 | 16 | 16 | 17 | 85% | 5 |
| Multiple Choice | 18 | 18 | 18 | 18 | 90% | 5 |
| Short Response | 19 | 19 | 19 | 19 | 95% | 5 |
| **Overall Average** | **18.5** | **17.75** | **17.75** | **18** | **90%** | **4.75** |

Across the successful generations, StudySync achieved an average content-quality score of 18/20 (90%) and an average factual-consistency rating of 4.75/5 (95%).

<figure style="text-align: center; break-inside: avoid;">
    <img src="../images/studysync_content_quality.png"
         alt="Content Quality Evaluation Bar Chart"
         style="width: 95%; height: auto;">
    <figcaption>
        Figure 5. Average content-quality scores across 
        three successful generations per study tool. 
        Short Response received the highest average 
        score of 95%, while Flashcards received the 
        lowest average score of 85%.
    </figcaption>
</figure>

#### Review Guide

All three Review Guide generations were successful and received content-quality scores of 18/20. The guides were well-organized, relevant, and covered many important concepts from the source material.

However, all three generations oversimplified logistic regression's modeling assumptions when comparing it with Naive Bayes. This reduced both the accuracy and factual-consistency scores. Some mathematical examples and optimization concepts were also omitted.

These results demonstrated that providing accurate source material does not guarantee that an LLM will accurately represent all of the provided material.

#### Flashcards

StudySync generated 30 flashcards across three tests. All 30 question-and-answer pairs were evaluated as factually accurate.

However, topic coverage varied between generations, and two sets included questions assessing nearly identical concepts. Mathematical expressions also appeared as plain text rather than formatted LaTeX in two of the three tests.

Although the flashcards were useful for reviewing individual concepts, inconsistent coverage and repetition reduced their overall study value.

#### Multiple Choice

Three successful Multiple Choice generations produced 25 questions. All three quizzes received content-quality scores of 18/20 and factual-consistency ratings of 5/5.

The quizzes included conceptual questions and mathematical applications. Correct answers and explanations were accurate, although several incorrect answer choices were relatively easy to eliminate. Incomplete topic coverage and occasional repetition also occurred.

Functional testing confirmed that the application successfully checked answers, provided immediate feedback, locked submitted answers, tracked progress, and calculated final quiz scores.

<figure style="text-align: center; break-inside: avoid;">
    <img src="../images/multiple_choice_explanation.png"
         alt="Multiple Choice Question with Explanation"
         style="width: 80%; height: auto;">
    <figcaption>
        Figure 6. The Multiple Choice tool provides 
        immediate feedback and an explanation after 
        a student submits an answer.
    </figcaption>
</figure>

Two additional regeneration attempts failed during testing. One returned an invalid JSON escape error, while the other displayed a temporary service error message. Although the exact causes were not confirmed, both failures highlighted the need for improved response validation and API error handling.

Neither failed regeneration erased the existing quiz, and the application remained usable.

#### Short Response

Short Response achieved the highest average content-quality score of 95%, with all three generations receiving factual-consistency ratings of 5/5.

A total of 15 questions were generated. These questions encouraged students to explain concepts, compare techniques, and demonstrate understanding rather than simply recall definitions.

I also evaluated Gemini's ability to assess written responses.

| Evaluation Metric | Test 1 | Test 2 | Test 3 |
|---|---:|---:|---:|
| Questions generated | 5 | 5 | 5 |
| Responses successfully evaluated | 5/5 | 5/5 | 5/5 |
| Evaluations judged reasonable | 5/5 | 5/5 | 5/5 |
| Average Gemini score | 2.6/5 | 2.4/5 | 3.4/5 |

The average Gemini scores reflect the deliberately varied quality of my test responses rather than the quality of the application.

Gemini successfully evaluated all 15 responses. Its feedback generally distinguished between correct information, incomplete explanations, and factual misconceptions. Two responses received higher scores than I initially expected, but I considered both evaluations reasonable after reviewing the feedback.

One of the most interesting results involved the optional self-assessment feature. During the third test, I intentionally overestimated or underestimated my understanding. Gemini's identified key points differed from my selections on four of the five questions.

These results suggest that Gemini evaluated the submitted responses rather than simply reproducing my self-assessment selections. This comparison could help students recognize gaps between their perceived and demonstrated understanding.

<figure style="text-align: center; break-inside: avoid;">
    <img src="../images/short_response_evaluation.png"
         alt="Short Response Evaluation"
         style="width: 75%; height: auto;">
    <figcaption>
        Figure 7. Example from earlier Short Response 
        testing showing Gemini's individualized feedback 
        and a comparison between student-selected and 
        AI-identified key points.
    </figcaption>
</figure>

#### Application Reliability

| Study Tool | Successful Generations | Documented Attempts | Observed Success Rate |
|---|---:|---:|---:|
| Review Guide | 3 | 3 | 100% |
| Flashcards | 3 | 3 | 100% |
| Multiple Choice | 3 | 5 | 60% |
| Short Response | 3 | 3 | 100% |
| **Overall** | **12** | **14** | **85.7%** |

All four study tools successfully completed their intended workflows during testing. However, the two unsuccessful Multiple Choice regeneration attempts demonstrated that generation reliability remains an area for improvement.

These percentages describe the documented evaluation attempts and should not be interpreted as estimates of the application's long-term reliability.

During testing after the formal evaluation, I encountered repeated service availability messages that prevented me from generating a new Short Response example. Although the exact cause was not confirmed, this highlighted another limitation of relying on an external LLM API. Application functionality depends not only on the implementation itself but also on the availability and reliability of the external service. These additional attempts were not included in the formal evaluation results reported above.

#### Identified Issues and Potential Improvements

The most consistent content-related limitation across the four tools was incomplete coverage of the source material. Certain concepts appeared repeatedly, while topics such as gradient descent, optimization, and mathematical calculations received less attention.

Functional testing also identified several specific issues.

| Study Tool | Identified Issue |
|---|---|
| Review Guide | Generate button does not change to Regenerate after initial generation. |
| Review Guide | No confirmation dialog before replacing an existing guide. |
| Flashcards | Inconsistent rendering of mathematical expressions. |
| Multiple Choice | Two unsuccessful regeneration attempts. |
| Multiple Choice | Missing regeneration confirmation on the questions page. |
| Short Response | Results-page navigation buttons are only available at the bottom. |


### 4.3 Assessment Against Original Project Goals

In my original project proposal, I identified six assessment criteria that would determine whether StudySync was successful.

| Original Assessment | Final Status | Evidence |
|---|---|---|
| Course Material Input | Met | Students can enter and edit course material that is retained throughout their session. |
| Study Material Generation | Met | All four study tools generate resources using student-provided notes. |
| Interactive Study Support | Met within revised scope | Multiple Choice and Short Response provide interactive practice, explanations, and feedback. |
| AI Output Evaluation | Met | Twelve successful generations, two failed regeneration attempts, and 15 short-response evaluations were documented. |
| Project Documentation | Met | Development progress, design decisions, challenges, and results were documented through GitHub and my professional portfolio. |
| Professional Growth | Met | I gained practical experience with application development, AI integration, evaluation, testing, and deployment. |

Five of the six original assessment criteria were met as proposed. Interactive Study Support was achieved within the revised MVP scope.

My original proposal described an application that would allow students to ask open-ended questions and request explanations. Although I did not implement *Ask StudySync*, the completed Multiple Choice and Short Response tools provide interactive practice and personalized feedback. The underlying objective was achieved, although the implementation differs from my original proposal.

The original proposal also identified approximately 45 hours as the intended project commitment. I estimate that I exceeded this amount, although I did not formally track my hours.

### 4.4 Technical and Professional Learning Outcomes

StudySync provided practical experience developing a complete application rather than working on isolated programming assignments.

| Learning Area | Evidence of Learning |
|---|---|
| Application Development | Designed and implemented a multipage web application. |
| Application State Management | Used Streamlit session state to retain materials, generated resources, answers, and progress. |
| LLM API Integration | Integrated Gemini into all four study tools. |
| Prompt Engineering | Developed and refined feature-specific prompts. |
| Structured Data Processing | Processed JSON responses for interactive application components. |
| AI Output Evaluation | Developed evaluation rubrics and assessed generated content. |
| Testing and Debugging | Conducted functional testing and documented failures and usability issues. |
| Deployment | Deployed a functional application through Streamlit Community Cloud. |
| Technical Documentation | Maintained project documentation, evaluation materials, and weekly updates. |


## 5. Discussion and Reflection

### 5.1 Achievement of Project Goals

Overall, I am very happy with the outcome of StudySync. At the beginning of the semester, I had an idea for an AI-assisted study companion but was unsure how much of that vision I would realistically be able to implement.

Narrowing the scope to NLP and defining four core study tools was one of the best decisions I made. Developing one tool at a time made the project manageable and allowed me to apply what I learned from earlier features to subsequent development.

Although I did not implement every feature from my original vision, I am glad I prioritized a complete and evaluated MVP over a larger collection of unfinished features. I now have a functional application that I can continue developing and include in my professional portfolio.

### 5.2 Technical Learning and Challenges

One of the most valuable aspects of StudySync was gaining experience with the complete software development process. I needed to bring together skills from different areas of my computer science education while independently learning unfamiliar technologies.

Managing application state became increasingly important as the application grew more complex. I needed to consider how navigation, generated content, and submitted responses affected other parts of the application rather than simply determining whether individual features worked.

Prompt engineering also required more experimentation than I anticipated. Even when a prompt produced a strong result, subsequent generations could introduce repetition, omit important concepts, or return information in an unexpected format.

Working with an LLM introduced challenges that differed from traditional application development. Successfully receiving an API response did not necessarily mean that a feature was working as intended. The response also needed to be accurate, useful, and compatible with the application.

Deployment, on the other hand, was considerably easier than I expected. I was pleasantly surprised by how straightforward it was to connect my GitHub repository to Streamlit Community Cloud. Seeing an application I had developed running online was particularly rewarding and made the project feel more complete.

### 5.3 Evaluating AI-Generated Content

The evaluation process was one of the most interesting parts of this project. Before developing StudySync, most of my experience with generative AI involved using it to support my own learning. This project required me to consider how I could systematically evaluate its outputs.

I learned that factual accuracy alone does not make a useful educational resource. For example, all 30 flashcards were evaluated as factually accurate, but some sets received lower scores because they repeated concepts or omitted important topics. Similarly, accurate multiple-choice questions were not necessarily challenging enough to provide meaningful practice.

These findings reinforced the importance of developing evaluation criteria specific to the purpose of each study tool.

I was particularly pleased with the Short Response results. Gemini generally distinguished between different levels of understanding, and the self-assessment comparison provided an interesting way to examine differences between perceived and demonstrated understanding.

However, I also recognize the limitations of my evaluation. I used one set of course notes, a small number of generations, and my own manual assessments. The test responses were constructed by me rather than collected from actual students. Therefore, the results demonstrate the functionality and potential usefulness of StudySync but do not establish its educational effectiveness or the reliability of Gemini as a grading tool.

If I were to repeat the project, I would establish a more comprehensive evaluation plan earlier in development. I would include multiple sets of notes, predefined topic-coverage checklists, independent human assessments, and more extensive reliability testing.

### 5.4 Project Management and Time Management

One area where I could have improved was project management and time tracking. Although I originally planned to use Jira, I ultimately relied on weekly milestones, my MVP specification, and progress updates.

Balancing StudySync with my other coursework and professional responsibilities was occasionally challenging. Some weeks required me to adjust my schedule and reprioritize tasks. Having a clearly defined MVP helped me maintain a sense of direction during those weeks.

I estimate that I spent more than 45 hours on StudySync, although I did not formally track my time. Tracking my hours would have helped me better understand how much effort different development tasks required and improve my ability to estimate timelines for future projects.

### 5.5 Professional Development and Responsible AI

When I transitioned from teaching into computer science, I was focused on developing new technical skills. This project helped me recognize that my previous professional experience can also be valuable in software development. My background in education influenced the problem I chose, the study activities I implemented, and the criteria I used to evaluate their usefulness.

Developing StudySync also reinforced the importance of responsible AI integration. Students may not have enough familiarity with a subject to recognize incorrect information, and an AI-generated explanation can appear convincing even when it contains inaccuracies.

For this reason, I believe educational applications should communicate the limitations of AI-generated content and feedback. StudySync encourages students to verify information and presents Gemini's evaluations as study feedback rather than definitive grades.

I am proud of what I accomplished this semester. Taking an idea that was personally meaningful to me and developing it into a publicly accessible application has given me greater confidence in my ability to independently learn new technologies and carry a software project through implementation, testing, and deployment.

## 6. Conclusion and Future Work

### 6.1 Conclusion

At the beginning of the semester, StudySync was an idea inspired by my experiences as an online student and former educator. My goal was to explore how AI could support student learning while developing my technical skills.

By the end of the semester, I had completed a functional, deployed, and evaluated MVP. I gained experience with application development, LLM integration, prompt engineering, state management, testing, and AI output evaluation.

My biggest takeaway is that integrating AI into an application does not automatically make it a useful or reliable product. Developers must also consider the quality of the generated information, the user experience, and how the application's limitations are communicated.

StudySync has given me a portfolio project that demonstrates my technical abilities and my approach to solving a problem that is personally meaningful to me.

### 6.2 Future Development

Although the MVP is complete, I do not consider StudySync a finished product. My immediate priority would be to improve the existing tools based on the final evaluation results.

Potential improvements include:
- Improving API error handling and structured response validation.
- Improving topic coverage and reducing repetition.
- Developing more challenging multiple-choice questions and distractors.
- Improving mathematical formatting.
- Standardizing regeneration buttons, confirmation dialogs, and navigation.
- Expanding the evaluation to additional course materials and more generation attempts.

Once the existing features are more reliable, I would like to expand StudySync toward my original vision.

Potential long-term features include:

- **Additional academic subjects:** Support course materials beyond NLP.
- **Document uploads:** Accept PDFs, lecture slides, and other course documents.
- **Ask StudySync:** Allow students to ask questions and explore concepts through guided conversations.
- **User accounts and persistent storage:** Save course materials, generated resources, and study sessions.
- **Progress tracking and adaptive practice:** Identify areas of weakness and generate targeted practice activities.
- **Student testing:** Gather feedback from actual students to evaluate usability and potential educational benefits.

I would also like to investigate more rigorous approaches to evaluating factual consistency, topic coverage, and AI-generated feedback.


## 7. References and Project Resources

### 7.1 Academic Research

Fabbri, A. R., Kryściński, W., McCann, B., Xiong, C., Socher, R., & Radev, D. (2021). SummEval: Re-evaluating summarization evaluation. *Transactions of the Association for Computational Linguistics, 9*, 391–409.  
<https://doi.org/10.1162/tacl_a_00373>

Wang, A., Cho, K., & Lewis, M. (2020). Asking and answering questions to evaluate the factual consistency of summaries. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics* (pp. 5008–5020). Association for Computational Linguistics.  
<https://doi.org/10.18653/v1/2020.acl-main.450>

### 7.2 Technical Documentation

- **Streamlit Documentation:** <https://docs.streamlit.io/>
- **Streamlit Community Cloud Documentation:** <https://docs.streamlit.io/deploy/streamlit-community-cloud>
- **Google Gemini API Documentation:** <https://ai.google.dev/gemini-api/docs>

### 7.3 AI-Assisted Learning and Development Resources

- **OpenAI — ChatGPT:** <https://chatgpt.com/>
- **Anthropic — Claude:** <https://claude.ai/>

ChatGPT and Claude were used to support technical learning, implementation, troubleshooting, prompt refinement, and documentation.

### 7.4 Course Resources and Feedback

- CSPB 3112 – Professional Development in Computer Science, University of Colorado Boulder, Fall 2026.
- Weekly Piazza discussions, professor feedback, and peer feedback throughout the semester.

### 7.5 StudySync Project Resources

- **GitHub Repository:** [Application source code and documentation](https://github.com/kflick3r/StudySync)
- **Live Application:** [StudySync](https://study-sync-study-buddy.streamlit.app/)
- **Professional Portfolio:** [Weekly development updates and reflections](https://kflick3r.github.io/)

**Supporting Project Documentation**

- StudySync Project Proposal (`docs/PROJECTPROPOSAL.md`)
- StudySync MVP Specification (`docs/MVP.md`)
- StudySync Application Wireframes (`docs/WIREFRAME.md`)
- Mid-Semester Project Update (`docs/Mid-Semester_Project_Update.md`)
- Final Evaluation Overview (`docs/evaluations/final_eval/Evaluation_Overview.md`)
- Detailed Final Review and Evaluation (`docs/evaluations/final_eval/final_review.ipynb`)
- Final Evaluation Examples Notebook (`docs/evaluations/final_eval_examples.ipynb`)