# DriverPass — Systems Analysis and Design

**Course:** CS-255 — Systems Analysis and Design  
**Project:** DriverPass  
**Portfolio Artifacts:** Business Requirements Document and System Design Document

---

## Project Overview

DriverPass was a driving instruction business looking to modernize its operations and provide customers with better opportunities to improve their driving knowledge, skills, and chances of passing their driving exams.

The client needed a modern, integrated system that customers could access from computers and mobile devices. The system needed to allow customers to purchase training packages, access online practice materials and tests, and schedule in-person driving lessons.

Behind the customer-facing features, the system also needed to coordinate instructors, vehicles, appointments, customer records, and business operations. As I worked through the requirements, I recognized that the system needed to account for more than just the customer's experience. It also needed to support the business owner and administrators through reporting, payment processing, vehicle availability and maintenance, instructor scheduling, and the ability to expand as the business grew.

My goal was to design a centralized, functional system that addressed the client's immediate needs while also considering potential failure points and ways to reduce their impact.

## What I Did Well

I believe one of my strengths throughout this project was thinking through the system from a technical and operational perspective.

Rather than focusing only on what the customer would see, I considered what could happen behind the scenes and where the business might encounter problems. For example, scheduling a driving lesson requires more than finding an available appointment. The system also needs an available instructor and vehicle. Those resources need to be tracked, maintained, and coordinated.

I also considered how the business could maintain operations when something goes wrong. This included appropriate web services, vehicle availability and maintenance tracking, instructor reporting and rescheduling, and business reporting capabilities.

I wanted to design a system that could function as a one-stop solution while identifying potential failure points, reducing their likelihood, and providing ways to recover when problems occur.

## What I Would Improve

If I could revise one part of my work, I would revisit the system design document and its diagrams.

I ran into limitations with the free version of Lucidchart, particularly when working with more complex diagrams and trying to fit everything into the available workspace and object limits. This affected how much detail I could comfortably present. Although I made adjustments to work within those limitations, I also recognize that I could have done a better job controlling the scope and complexity of some designs.

Looking back, I may have overbuilt portions of the system by trying to account for too many possibilities at once. I would improve the design by separating some of the functionality into additional diagrams, keeping each diagram focused, and making the overall design easier for both technical and nontechnical audiences to understand.

I would also spend more time validating practical assumptions with the users and stakeholders before incorporating them into the final design.

## Interpreting and Implementing User Needs

I believe I did a good job interpreting the client's needs by looking at both what they specifically requested and what those requests meant for the overall business.

It is important to understand the story the client is telling, not just check off a list of requested features. You need to understand what the users are trying to accomplish, identify the needs of the different stakeholders, and consider how the system will support those goals.

For DriverPass, that meant considering customers, instructors, administrators, and the business owner. Each group interacts with the system differently and has different requirements. A customer needs to purchase a package and schedule a lesson. An instructor needs to know their schedule and assigned vehicle. An administrator needs to manage accounts and appointments. The owner needs visibility into business operations and reporting.

I also considered usability, system availability, security, and the possibility of future expansion. However, there is an important distinction between identifying a potential need and treating it as a confirmed requirement. In future projects, I would make sure recommendations and assumptions are clearly identified and validated with the appropriate stakeholders.

Considering user needs is important because a technically functional system is not necessarily a successful system. If it does not support the people who depend on it, it will not accomplish what the business intended.

## My Approach to Software Design

I prefer to approach software design from the top down and then work through it again from the bottom up.

The top-down approach helps establish the overall purpose, major functions, stakeholders, and system requirements. The bottom-up approach allows me to examine the individual components, processes, and interactions to make sure they support the larger design. Going through both perspectives helps identify gaps and areas that might otherwise be overlooked.

Going forward, I will also make a stronger effort to consider every stakeholder's perspective throughout the entire system development life cycle, from identifying the problem and gathering requirements through design, implementation, training, and maintenance.

One area that became particularly important to me during this course was planning for what happens after a system is designed. Implementation, user training, ongoing maintenance, security, and system hardening all need to be considered before problems arise, not simply addressed after something goes wrong.

Finally, I believe documentation is one of the most important parts of a successful project. Two concepts from the readings that I intend to carry forward are the **Critic Test** and the **Vacation Test**:

- **Critic Test:** Documentation should be clear enough that another person can review the work, understand the decisions behind it, and identify opportunities for improvement.
- **Vacation Test:** Documentation should be complete enough that someone else can take over the work and continue the project without needing the original developer to explain everything.

Good documentation preserves not only what was designed, but also the reasoning behind those decisions. It allows a team to work together, maintain continuity, and keep a project moving even when the original person responsible is unavailable.

---

## Final Reflection

CS-255 helped me look beyond designing a system that simply meets its initial requirements. I learned to consider the people using it, the people maintaining it, the business supporting it, and the problems that could occur throughout its life cycle.

My biggest takeaway is that good systems design is about more than making something work. It is about understanding why it needs to work, making it usable, preparing for failure, and ensuring that others can maintain and improve it long after the original design is complete.
