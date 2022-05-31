# Welcome to the Gestellter Wiki!
This Wiki page is created by three students from the Master study programme in Business Information Systems in the context of the module Digitalisation of Business Processes. Team "Gestellter" consists of the following members:
* Jason Amstutz
* Manuela Kaufmann
* Yesim Ruf

The project is about the following topic respectively process: "**Digitalisation of Client Acquisition at the Swiss Construction Association Pension Fund**".


## Introduction / Scenario Description
Currently, the [Swiss Construction Association Pension Fund](https://www.pensionskasse-sbv.ch/) has a rather reactive approach when it comes to client acquisition. This refers particularly to the offering process for potential new clients. At the current stage, customers can contact the pension fund by post, telephone or e-mail using the contact details published on the website. In addition to the information about the organisation and their services (i.e. pension plans), there is a general contact form for any questions, messages or comments.

In order to meet today's customer expectations and adopt a more proactive approach, the client acquisition process should be modified. This should lead to a more direct address of the customer and ultimately induce the generation of additional new customer acquisitions. The process is aimed at potential new customers - for existing customers there is offered a login to a specific customer portal and thus a different communication channel, possibly with a personal contact person known to them. 

The current process leads to employees having to perform certain repetitive work activities on the part of the pension fund, which could basically be digitalised and automated at the same time. The relief from administrative duties saves time, costs and results in a better customer service experience.

Finally, the purpose of this scenario is to demonstrate digitalisation possibilities in the current client acquisition process at the pension fund, make use of some modern, innovative tools and suggest how such a solution could look like by shedding light on selected process steps.


## Organisation Presentation
The use case described above originates from the organisation “Swiss Construction Association Pension Fund” (SCA) where a team member is working. The purpose of the SCA pension fund is to provide occupational benefits according to the Federal Law on Occupational Retirement, Survivors' and Disability Pension Plans (= BVG).

The SCA pension fund was established in the year 1980 by the SCA in order to take account of the exceptional exertions and dangers to which construction workers are exposed and to close the corresponding regulatory and risk deficits of conventional pension funds. The SCA pension fund is an autonomous joint foundation independent of any association, which companies in the construction industry can join – SCA members as well as non-members. The SCA pension fund is tailored to the specific needs of companies and employees in the construction industry. The SCA pension fund has a wide product spectrum and a broad variety of different plans: with six basic and five supplementary pension plans, it covers a wide range of concerns of their insured members. The SCA pension fund relies on the services of “consimo” which is the SCA-affiliated competence centre in the extended social insurance sector for the support of companies and employees from the construction industry, in order to achieve maximum efficiency and quality in all social aspects. The SCA pension fund has its office in Zurich, Switzerland. As of the year 2020, 276 companies were members of the pension fund. It has 3390 insured persons and 1891 pension recipients. The SCA pension fund is a small enterprise with only a few employees in which - for the most part - the principle "everyone does everything" applies.

The SCA, for its part, is committed to a strong Swiss construction industry and provides added value to its member companies by providing professional services, ensuring up-to-date education, promoting the reputation of the construction industry and influencing the political and economic framework conditions.


## As-is Process
Two parties are involved in the outlined process: on the one hand the customer who is interested in an offer, and on the other hand employees of the SCA pension fund - more precisely the clerks as wells as the manager. The current process can be described as follows:

![As-is Process Model](https://github.com/DigiBP/Gestellter/blob/966f6d2bf39ef43d5ac77f0d85c51b86b1f2d570/As-is%20process.PNG) HIER NOCH DEN NEUEN PROZESS EINFÜGEN

At the moment, the process starts with a request for an offer of the customer which can be placed via different channels (e-mail, phone, contact forms on the website, post). Mainly, the e-mail channel is used. Afterwards a clerk from the SCA Pension Fund contacts the customer and presents the range of pension plans. If the customer afterwards does not show any interest in an offer, the feedback cycle takes place and the offering process is closed. Optimally, however, the interest in an offer could be raised. Then, different documents are required from the customer in order to be able to proceed in the process (e.g. claims experience with previous insurer, details of employees such as social security number, salary and age, etc.). In most cases, these documents have to be requested by the customer from their previous insurer or downloaded from a customer portal, which takes a certain amount of time. Accordingly, the SCA employee enters a pending matter in order to track the receipt of the required documents (time limit of 14 days). After this period, when the requirements have not been provided, the customer is contacted where he is asked about the status and the interest is clarified. If this is no longer the case, the feedback cycle takes place. If however, the customer is still interested, the business case is rescheduled with a deadline of 10 days. After this period, the receipt of the documents is once again verified. In the case of reception of the required documentation, these are checked whether they are complete and contain all the needed information. If this is not the case and the documentation is not complete, the required documents will be requested.

When the required documents are hand in, the internal acceptance guidelines are checked. If these are not met (“orange” or “red” light), the case is review with the pension fund manager in order to examine if it is nevertheless possible to create an offer. In case of negative decision, the refusal is communicated to the customer. If the acceptance policies are fulfilled (“green” light) or the case manager authorized the deviation from the standard business practice, the sub-process "create and submit offer" is activated. DEN FOLGENDEN TEXT LÖSCHEN??!!!!!! In this sub-process, again, a pendency is recorded in order to follow-up after 3 days. If the customer has been persuaded and has accepted the offer, the creation of the affiliation contract procedure is started. If no feedback has been received, an enquiry takes place. It is possible that adjustments to the offer are desired. In this case, these are discussed with the customer and considered in the context of a new offer. If the customer needs additional time for reflection and evaluation, the case is rescheduled accordingly. Should the customer no longer be interested, the feedback cycle is initiate.

One could argue that the whole process starts with the provision of the information/documents by the customer. However, it does not make much sense to provide all these information to the pension fund if no suitable plan exists that fits their needs.

### Potential for digitalisation
Based on the practical experience and the modelled as-is process, some digitalisation potential has been identified. These digitalisation opportunities can be roughly described as follows:

* _Chatbot_: An assistant in the form of a chatbot is to be set up (at the beginning of the process as a trigger for all the subsequent steps) in order to address the website visitor directly and help him/her find information. This should lead to an interactive dialogue (effective, proactive customer communication). It also includes questions regarding the determination of the appropriate pension plan for the client - a central element in the offering process. The chatbot is based on a branched question catalogue with predefined answer options for automated decision-making and the finding of a suitable pension plan. With the chatbot, we seek to automate the process of making an offer.
* _Google sheet_: The relevant data from the interaction with the client via the chatbot (customer contact details, pension plan, policy inception, etc.) is to be stored in a Google sheet which is linked to the company's own database for the further process around the preparation of the offer. This also applies to the employee data, which is entered in a form.
* _Decision tables_: The pension fund has defined certain acceptance guidelines under which criteria and conditions the company is willing to submit an offer to a potential new policyholder. This logic is going to be depicted in a corresponding decision table for an automatic processing and decision-making if these criteria are fulfilled. The processing of the data entered in the form is calculated in the background and converted into the required format.


## Value Proposition Canvas
The value proposition canvas is a tool for the definition of the solutions to be offered to customers. It consists of two parts: on the right side, the customer profile – customer segment – with the customer jobs, pains and gains; and on the left side, the value map – value proposition – with the products and services, gain creators and pain relievers.

![Value Proposition Canvas](https://github.com/DigiBP/Gestellter/blob/c50058826d712b9c8d5b921f218efbddd9ce96f1/VPC.PNG)

The customers of the new offering process are Swiss companies from the construction sector - independent of their size (from one-person start-up companies to large corporations). It does not matter if they are SCA members or not. The process focuses on potential new customers (although it could largely also apply to existing clients). The companies like to make use of the online channel and thus be time and location independent, and look for smart possibilities for contacting.

### Customer profile
This section deals with the right side of the value proposition canvas: the customer profile. Hereinafter, the three elements of the customer profile (customer jobs, pains, gains) are further elaborated.

**Customer jobs**
* _Manage pension solution of workforce_: Mostly the human resource department of a company has to take care of the pension solution of the personnel. This includes all the administration, both with the pension fund and the employees (e.g. change personal and salary data of insured persons, record entries/leavings and other changes).
* _Find best offer with minimal effort_: In order to optimise costs, it is important to identify the most suitable and economic offer for the company with as little effort as possible.

**Gains**
* _Long-term stability & security_: A pension solution stands for long-term stability and security in a major issue: the retirement provision.
* _Employer branding_: A good pension fund solution can strengthen the company's own brand and let present itself to potential applicants as suitable and attractive employer. In the highly competitive recruitment of qualified professionals, extraordinary social benefits can prove to be a decisive competitive advantage.

**Pains**
* _Time-consuming & cost-intensive_: Dealing with social security matters is both time-consuming and costly.
* _Specialist knowledge required_: The pension fund business is not an everyday business and requires specific professional skills and knowledge about the matter.
* _Administrative effort_: Insurance-related matters entail a great deal of administrative work, for example due to many forms.
* _Dependent on opening hours_: Potential customers are bound to the business hours when contacting a pension fund, which usually takes place by telephone, and is therefore not quite as flexible.

### Value map
This section deals with the left side of the value proposition canvas: the value map. This paragraph looks at the value map with its three aspects (products & services, gain creators, pain relievers).

**Products & Services**
* _Online contacting for quote requests on website_: In addition to the existing e-mail and telephone channels, contact is now offered via a chatbot and the offer form linked to it.
* _Personalised offer for ideal pension solution_: The new, largely automated offering process allows for a personalised procedure that is customised to the client.

**Gain Creators**
* _Higher volume of customer inquiries_: By digitizing the process, potentially more customer inquiries can be handled, because the processing is less personnel-intensive. 
* _Improved economic efficiency_: Attractive price-quality ratio, convenient and reduction of administrative work. Fewer queries to be processed manually due to standardised structure.
* _Sector-specific solution_: The pensions plans of the SCA pension fund cover all conceivable peculiarities and needs, developments and challenges, opportunity and risk structures typical of the construction industry.
* _Flexibility: accessible anytime & anywhere_: The online tool for contacting can be reached at any time and from anywhere, which provides great flexibility.
* _Short response time_: The automated process steps result in short response times for the customers.

**Pain Relievers**
* _Tailored, automated offer & advice_: Individualised offering and advisory based on profile of clients.
* _Customer-friendly, convenient offering process_: Comfortable, hassle-free user experience and easy handling of requests.
* _Easy contact_: Top customer service through smooth process.
* _24/7 available_: Request can be placed online around the clock. The time restriction with regard to finding a suitable pension plan no longer applies.

## Assumptions / Starting point
As the whole client acquisition process is too comprehensive to cover in the context of this project, certain assumptions have been made.
* Our process focuses exclusively on potential new clients, so we do not target existing ones. This is first because our project case is named "client acquisition" and second a customer portal exist for existing customers for which contact channels are somewhat different (direct contact instead of using the chatbot).
* We presume that the potential customer is contacting us regarding a request for a quote via chatbot. Additionally, as the SCA pension fund only insures companies which are active in the main or ancillary construction sector, we assume that only clients from the construction industry visit the website and submit a quote request by using the designated sheet.
* In practice, a large range of possible constellations are conceivable. For this project, this cirumstance is simplified by focusing on only one single showcase. The data used for this purpose is purely exemplary in nature, is fictitious and already pre-existent (see employee details sheet). Accordingly, the part where the customer is filling out the form is skipped.

## To-be Process
Like in the as-is process, two participants are involved in the to-be process: the potential new customer who is interested in an offer, and the SCA pension fund with a separate lane for the clerk as well as the manager. The future state process can be described as follows:



Describe future state of the digital business process

Also point out economic aspects (new customer acquisition, etc.)


### Website
The created [website](https://sites.google.com/d/17T7d9yWTEcHjgx9z0W_mvNM_6SzRd_8k/p/1Br9NP5OTh5-Ccfu2wCOR989GN19tVhEq/edit?authuser=1) only contains one single tab which is directly related to the main purpose of the outlined project: the chatbot functionality which triggers the subsequent process steps. On the website, nine different pension plans are presented. For the sake of simplicity, two pension plans (construction cadre 1 & 2) were not considered because they are exceptional plans for which a lot of additional adjustments would have been necessary. The nine plans are divided into three sections: "Basic insurance" (BVG 1 to 3), "Extended basic insurance" (U-BVG 1 to 3) and "Supplementary insurance" (Z-Plan 1 to 3). The respective tables allow a direct comparison between the different pension plans based on their specifications.
It is conceivable that the created website would replace the [pension plans tab](https://www.pensionskasse-sbv.ch/de/vorsorgeplaene.html) on the current homepage.

### Chatbot
Mainly for the purpose of assisting the user in the determination of the suitable pension plan, a [conversational interface](https://creator.voiceflow.com/prototype/628ec4efcd1de39bb6e5243e) was used. First, we thought of using a DMN decision table to do so, but a Chatbot seemed to be more appropriate because of the dynamic user-machine interaction. There exist three main branches: 1. the customer likes to get the help in finding the suitable pension plus and consequently a list of questions is asked; 2. the customer already knows the pension plan for which he/she would like an offer and is transferred directly to the employee details sheet; and 3. the customer has a different type of request and thus reference is made to an [existing contact form](https://www.pensionskasse-sbv.ch/de/kontakt.html) for questions, messages and suggestions and other contact options.

For the used showcase, we mainly shed light on the second path where an interaction takes place with the chatbot to assist the user in finding the suitable pension plan. At the end of this conservation with the customer through the chatbot, a link to the Google sheet is provided. The customer is then asked to enter all the required data. These data are needed for internal processes of the SCA pension fund (such as the check of acceptance guidelines and finally the creation of an offer). These internal processes have no direct connection to the pension plan determination and thus take place asynchronously. The customer is requested to transfer the output of the chatbot - the recommended pension plan - to the respective field in the referenced employee details sheet.

![Chatbot](https://github.com/DigiBP/Gestellter/blob/0eabfc65216b77a046effd9093747f507a721472/Chatbot.PNG)

We decided to create a chat assistant using Voiceflow. Voiceflow offers conversational assistants and provides a no-code chatbot functionality. It is reliant on the interaction with buttons, i.e. closed prompts. The chatbot which was set up consists of multiple blocks with certain predefined response options. There are different branches with a rather complex tree-structure in flowchart form. Additionally, no intents and entitites had to be created. These are also the reasons why we used Voiceflow over Dialogflow as chatbot tool.


Printscreen Struktur Voiceflow einfügen

### Employee details sheet
A [Google sheet](https://docs.google.com/spreadsheets/d/1UbJIDbSVwGORuc2aGRxuiKVC9CMLmD1a2011K3id-RE/edit#gid=0) for entering the employee details for a quotation request has been set up.

**Worksheet "Employee detail for quotation"**

The first part of the sheet ("Questions about the company") is about the data from the customer that is needed for the contacting. These are different fields respectively variables such as the company name and its address, the employee name and his/her contact details, questions about a start-up, the start data as well as the pension plan.

In addition to the fields described above, the sheet contains further parameters that must be filled in so that the SCA pension fund can check the offer request. The section "Employee details" contains all the relevant information about the workforce - from the data of birth to their annual salary. If there are any current absences due to illness, a separate table is forseen. The same applies for existing pension cases, for which a separate table is provided for each, so disability pension cases as well as old-age pension cases.

Enter screenshots...
Näher beschreiben: Klick auf Schaltfläche, Auslösung eines Mails,Benachrichtigung nach Versand, Bestätigung per E-Mail, etc.

As part of the data are sensitive (especially personal employee data such as the salary or retirement assets), a hint is made that the SCA pensions fund guarantees data security and a confidential handling of the data.


**Worksheet "Acceptance_guidelines"**

The second worksheet, containing several transformation calculations, is used in order to check the acceptance guidelines based on the employee data entered on the previous worksheet and helps interpreting the data. The centrepiece is the calculation of the proportion regarding the age structure. 

Enter screenshots...
Auf Berechnung zu Farben grün/orange/rot eingehen

Inititally, we intended to create a DMN decision table to do so, but because of the complex calculation logic based on defined fields, we opted to incorporate the decision logic with the possible outcomes in a separare worksheet of the Google sheet and to transmit these colours (green, orange, red) by creating a Make scenario to the Camunda engine. Thereby, the check of the acceptance guidelines also takes place automatically.


## Service Integration
Make
automated workflow

### Start process
...
The information provided in the employee details sheet is made available to the SCA pension fund in an e-mail with a corresponding link to the file.

Script in Google Sheet, ausgelöstes Mail an Outlook-Account der PK, Versand eines Bestätigungsmail basierend auf der extrahierten E-Mail Adresse gemäss Google Sheet, Erfassung eines Eintrags in Sheet «Offer Request», etc.

## Further Comments
As the as-is process of the present use case does not provide access to an appropriate event log and therefore does not encompass discovery, conformance or enhancement activities that are suitable for process mining, the subject of "process analytics" has not been covered.

### Accompanying Measures
However, a digitised offering process alone is not the sole saviour. Roughly described, the following actions could be taken to support the new process:
* Increased marketing activities, for example placement of advertisements or use the reputation of the partner SCA to reach a larger audience (e.g. in training and education)
* Increase visibility, for example through the cooperation with sales mediators or by connecting to comparison platforms/marketplaces
* Change management: although it is a rather modest change in the process, a "champion" should be defined internally who provides a little course on what changes for the employees. This way, possible "holdouts" or "critics" can be intercepted and accompanied early on so that the new process quickly establishes itself.

This should result in an increase of process efficiency and in higher sales of their pension fund products. Of course, this also requires investments on the part of the company in the medium or long term (e.g. employment of additional staff for the administration and consultancy).

### Limitations and ideas for further development
* In our project, we start from the principle that the customer is interested in an offer. Therefore, that chatbot is mainly limited to the support for finding the suitable pension plan or link to a respective contact form. Accordingly, it is imaginable to further expand the scope of the chabot and integrate traditional Q&A-functions at a later stage. This FAQ-functionality could likewise contribute to client acquisition which is handled digitally in a self-service manner.
* Due to restrictions with Voiceflow, the presentation of the chatbot on the homepage does not appear in a very user-friendly form. In the future, it could be developed further so that the chatbot sign pops up automatically at the bottom right and so it is not anymore the customer who has to initialise the conversation.

## Conclusion
Sub-processes are not detailed further on.


## Artefacts, Applications and Accesses
* Link to homepage: [Homepage](https://sites.google.com/d/17T7d9yWTEcHjgx9z0W_mvNM_6SzRd_8k/p/1Br9NP5OTh5-Ccfu2wCOR989GN19tVhEq/edit?authuser=1)
* Link to chatbot (Voiceflow): [Chatbot](https://creator.voiceflow.com/prototype/628ec4efcd1de39bb6e5243e) 
* Link to employee details (Google sheet): [Google sheet](https://docs.google.com/spreadsheets/d/1UbJIDbSVwGORuc2aGRxuiKVC9CMLmD1a2011K3id-RE/edit?usp=sharing)
* Link to Camunda engine: [Camunda](https://digibp.herokuapp.com/camunda/app/welcome/default/#!/login)
* Link to Make scenarios: [Make](https://eu1.make.com/67672/scenarios?folder=all&tab=all)
* Link to As-is process:
* Link to To-be process:
* Link to Value proposition canvas: [VPC](https://github.com/DigiBP/Gestellter/blob/c50058826d712b9c8d5b921f218efbddd9ce96f1/VPC.PNG)
* Link to presentation slides:
* ...


