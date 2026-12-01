# Threat Modeling, a Walkthrough

Picture a small team gathered around a whiteboard with a new project: a web application that lets patients of a group of community clinics book, change, and cancel appointments, and receive reminders by text message. The code does not exist yet. There are rough wireframes, a choice of cloud provider, and a vague plan to reuse the clinics' existing patient records system. Someone asks whether they should think about security now or later, and someone else, who has been burned before, says now.

What they are about to do is called threat modeling. The phrase sounds grander than the activity, which at its core is a structured conversation about what could go wrong with a system before it is built, or before it changes. It is one of the cheapest and most effective security practices available, because problems found on a whiteboard cost a marker's worth of ink to fix, while the same problems found in production cost incidents, patches, and sometimes lawsuits. This walkthrough follows the clinic team through a session, step by step, to show how the activity works in practice.

## Four Questions

Adam Shostack, who spent years working on threat modeling at Microsoft and has written extensively about it, frames the whole discipline as four questions. What are we working on? What can go wrong? What are we going to do about it? Did we do a good enough job? The framing is useful precisely because it is so plain. It strips away the impression that threat modeling requires specialist knowledge or a particular methodology, and makes clear that any team able to describe its own system can begin.

The clinic team takes the questions in order.

## What Are We Working On?

The first step is a picture of the system, and the most common kind of picture is a data flow diagram. It does not need to be beautiful. It shows the main components as boxes, the people and outside systems that interact with them, the data stores where information rests, and arrows for the flows of data between them.

The clinic team draws a patient using a browser or phone. That patient talks to the booking web application, which runs in the cloud. The application stores appointment data in its own database, reads patient identity and contact details from the clinics' existing records system through an interface, and sends reminder requests to an outside text messaging provider. Clinic staff use an administrative interface to manage schedules. An overnight job synchronizes clinician availability from a scheduling system.

Then comes the most important addition: trust boundaries. A trust boundary is drawn wherever data crosses between parts of the system that run with different privileges or are controlled by different parties. The line between the patient's browser and the web application is one, because anything arriving from the browser could have been crafted by anyone. The line between the web application and the clinics' records system is another, as is the line to the text messaging provider and the line between the ordinary patient interface and the staff administration interface. Threats cluster at these boundaries, because that is where assumptions about who is on the other end can go wrong.

Simply drawing the diagram surfaces questions nobody had asked. Does the booking application need to read full patient records, or only names, dates of birth, and phone numbers? Which network does the staff interface live on, and who can reach it? The team writes these down. Some of the most valuable outcomes of threat modeling come from this stage, before anyone has said the word threat.

## What Can Go Wrong?

With a picture in hand, the team needs a way to think systematically about failures rather than just listing whatever comes to mind first. A widely used aid is a mnemonic called STRIDE, developed at Microsoft in the late 1990s. Each letter names a category of threat, and each category corresponds to a security property that the threat violates.

Spoofing is pretending to be someone or something else, and it violates authentication. Tampering is modifying data or code without authorization, violating integrity. Repudiation is performing an action and then plausibly denying it, which undermines accountability. Information disclosure is exposing data to people who should not see it, violating confidentiality. Denial of service is making the system unavailable, violating availability. Elevation of privilege is gaining capabilities one should not have, violating authorization.

The team walks through the diagram, element by element and boundary by boundary, asking how each category might apply.

At the boundary between the patient and the web application, spoofing raises an immediate question: how does the application know who the patient is? If booking requires only a name and date of birth, then anyone who knows those facts about a neighbor can see and cancel that neighbor's appointments. That is a real threat, with real consequences in a medical context. Information disclosure appears here too. If appointment records are identified by sequential numbers in web addresses, can a logged-in patient change the number and see someone else's appointment? This class of flaw, where the system checks that a user is logged in but not that the specific record belongs to them, is depressingly common.

At the staff interface, elevation of privilege is the main concern. If the administrative functions are exposed on the same public site, protected only by a password, a phished staff credential gives an attacker access to every patient's schedule. Repudiation matters as well: if an appointment is cancelled and a patient is harmed by the delay, can the clinic tell who cancelled it and when?

At the connection to the text messaging provider, the team considers information disclosure through the messages themselves. A reminder that says "your appointment at the sexual health clinic is tomorrow" reveals sensitive information to anyone who sees the recipient's phone screen. Tampering and spoofing come up too: if the provider's credentials leak, someone could send convincing messages that appear to come from the clinic.

At the overnight synchronization job, tampering and denial of service arise. What if the scheduling data is malformed or the job fails? Do patients get booked into slots that do not exist?

STRIDE is not the only way to generate threats. Some teams use attack trees, which start with an attacker's goal at the root, such as reading another patient's appointments, and branch downward into the different ways that goal might be achieved. Others work from lists of common weaknesses specific to their technology, or play card games designed to prompt discussion. The method matters less than having some structure, so that the conversation covers the whole system rather than just the threats the loudest person in the room happens to think of.

## What Are We Going to Do About It?

For each threat, there are four broad responses. The team can mitigate it, by adding a control that makes it harder or less damaging. It can eliminate it, usually by removing the feature or data that creates it. It can transfer it, by making it someone else's responsibility, for instance through a contract with a provider. Or it can accept it, explicitly, with a record of who made that decision and why.

The clinic team works through its list. For patient identity, it decides to require patients to sign in using a verified phone number or email with a one-time code, and to allow linking to the clinics' existing patient portal accounts where those exist. Every request for an appointment record will check that the record belongs to the signed-in patient, and that check will be written once in a shared component rather than repeated in every handler. Record identifiers will be random rather than sequential, which does not replace the ownership check but removes an easy path for enumeration.

For the staff interface, the team decides to move it behind the clinics' single sign-on with phishing-resistant authentication and to log every administrative action with the staff member's identity. For text reminders, it eliminates the threat rather than mitigating it: messages will say only that the patient has an appointment and give a link to sign in for details, never naming the clinic type or the reason for the visit. The text provider's credentials will be stored in a secrets manager and scoped so they can only send messages, not read message history.

One threat, a sustained flood of traffic overwhelming the booking site, the team decides to partly transfer to the cloud provider's protective services and partly accept, noting that clinics can still book by phone during an outage.

Each decision becomes a ticket in the team's ordinary work tracker. Threats that live only in a document tend to be forgotten; threats that become work items get done.

## Did We Do a Good Enough Job?

The final question is the one most often skipped. A threat model is only useful if it reflects the system as built and keeps pace as the system changes. The clinic team agrees to revisit the diagram whenever a new integration is added or a trust boundary moves, and to check during code review that the planned controls actually exist. A later penetration test or security review can compare its findings against the model, revealing both threats the team missed and controls that were planned but never implemented.

There is no point at which a threat model is complete in an absolute sense. The aim is not to anticipate every conceivable attack but to make sure that the obvious and the serious ones have been considered deliberately, that decisions about them were made by the people who understand the system, and that those decisions are written down somewhere other than one person's memory.

The clinic team spends perhaps two hours at the whiteboard. They leave with a diagram, a list of a dozen threats, a set of design changes, and a few accepted risks with names next to them. Not one line of code has been written, and the system is already meaningfully safer than it would otherwise have been.
