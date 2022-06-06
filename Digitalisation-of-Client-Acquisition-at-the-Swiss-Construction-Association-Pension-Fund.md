# Welcome to the Gestellter Wiki!
This Wiki page is created by three students from the Master study programme in Business Information Systems in the context of the module Digitalisation of Business Processes. Team "Gestellter" consists of the following members:
* Jason Amstutz
* Manuela Kaufmann
* Yesim Ruf

The project is about the following topic respectively process: "**Digitalisation of Client Acquisition at the Swiss Construction Association Pension Fund**".


## Introduction / Scenario Description
Currently, the [Swiss Construction Association Pension Fund](https://www.pensionskasse-sbv.ch/) has a rather reactive approach when it comes to client acquisition. This refers particularly to the acquisation process for potential new clients. At the current stage, customers can contact the pension fund by post, telephone or e-mail using the contact details published on the website. In addition to the information about the organisation and their services (i.e. pension plans), there is a general contact form for any questions, messages or comments.

In order to meet today's customer expectations and adopt a more proactive approach, the client acquisition process should be modified. This should lead to a more direct address of the customer and ultimately induce the generation of additional new customer acquisitions. The process is aimed at potential new customers - for existing customers there is offered a login to a specific customer portal and thus a different communication channel.

The current process leads to employees having to perform certain repetitive work activities on the part of the pension fund, which could basically be digitalised and automated at the same time. The relief from administrative duties saves time, costs and results in a better customer service experience.

Finally, the purpose of this scenario is to demonstrate digitalisation possibilities in the current client acquisition process at the pension fund, make use of some modern, innovative tools and suggest how such a solution could look like by shedding light on selected process steps.


## Organisation Presentation
The use case described above originates from the organisation “Swiss Construction Association Pension Fund” (SCA) where a team member is working. The purpose of the SCA pension fund is to provide occupational benefits according to the Federal Law on Occupational Retirement, Survivors' and Disability Pension Plans (= BVG).

The SCA pension fund was established in the year 1980 by the SCA in order to take account of the exceptional exertions and dangers to which construction workers are exposed and to close the corresponding regulatory and risk deficits of conventional pension funds. The SCA pension fund is an autonomous joint foundation independent of any association, which companies in the construction industry can join – SCA members as well as non-members. The SCA pension fund is tailored to the specific needs of companies and employees in the construction industry. The SCA pension fund has a wide product spectrum and a broad variety of different plans: with six basic and five supplementary pension plans, it covers a wide range of concerns of their insured members. The SCA pension fund relies on the services of “consimo” which is the SCA-affiliated competence centre in the extended social insurance sector for the support of companies and employees from the construction industry, in order to achieve maximum efficiency and quality in all social aspects. The SCA pension fund has its office in Zurich, Switzerland. As of the year 2020, 276 companies were members of the pension fund. It has 3390 insured persons and 1891 pension recipients. The SCA pension fund is a small enterprise with only a few employees in which - for the most part - the principle "everyone does everything" applies.

The SCA, for its part, is committed to a strong Swiss construction industry and provides added value to its member companies by providing professional services, ensuring up-to-date education, promoting the reputation of the construction industry and influencing the political and economic framework conditions.


## As-is Process
Two parties are involved in the outlined process: on the one hand the customer who is interested in an offer, and on the other hand employees of the SCA pension fund - more precisely the clerks as well as the manager. The current process can be described as follows:

![As is process](https://github.com/DigiBP/Gestellter/blob/master/AS_IS_Final_06.06.2022.JPG)

Currently, the process starts with a request for a quote from the customer, which can be made via different channels (email, telephone, contact form on the website, post). Mainly the e-mail channel is used. An employee of the SCA pension fund then contacts the customer and presents the range of pension plans. If the customer does not show interest in an offer afterwards, the feedback cycle takes place and the acquisation process is closed. In the optimal case, however, interest in an offer can be aroused. Then, various documents are requested from the customer in order to continue the process (e.g. claims experience with previous insurer, employee details such as national insurance number, salary and age, etc.). In most cases, these documents must be requested by the customer from their previous insurer or downloaded from a customer portal, which takes some time. The SCA employee therefore enters a pending item to track the reception of the required documents (deadline of 14 days).

After this period, when the requirements have not been provided, the customer is contacted where he/she is asked about the status and the interest is clarified. If this is no longer the case, the feedback cycle takes place. If, however, the customer is still interested, the business case is rescheduled with a deadline of 10 days.

At the end of the 10-day period, a check is made to see whether the documents have arrived. If not, the interest is again enquired with the customer and again a 10-day deadline is set for the submission of the documents. If he/she is no longer interested, the feedback process is initiated. This loop can be repeated several times.

Once the documents are received, they are checked for completeness. If they are not complete, the missing items/documents are requested from the client and a deadline of 14 days is set. If these are not available after 14 days, the client will again be contacted. If the interest is still there, a deadline of 10 days is set before checking whether the requested documents have arrived. If the customer is no longer interested after the request, the feedback process is also initiated here. This loop can be repeated several times too.

As soon as the missing and requested documents have arrived, they are checked by means of acceptance guidelines. It is checked whether the requirements for acceptance by the pension fund are met. If this check shows that the acceptance guidelines are met (“green" light), the create and submit offer sub-process begins. The pension fund's offer is created and sent to the client. The case is then closed.
However, if the acceptance guidelines are not met (“orange” or “red” light), the case is reviewed by the clerk together with the pension fund manager. The manager then decides on the final acceptance or rejection of the client. This means that the pension fund manager can override the result of the acceptance guidelines check. The clerk takes the pension fund manager's decision as the basis for further action. If the decision is positive, the sub-process create and submit offer is initiated, which then results in the case being closed. In the case of a negative decision, the client is informed about the decision by e-mail.


### Potential for digitalisation
Based on the practical experience and the modelled as-is process, some digitalisation potential has been identified. These digitalisation opportunities can be roughly described as follows:

* _Chatbot_: An assistant in the form of a chatbot is to be set up (at the beginning of the process as a trigger for all the subsequent steps) in order to address the website visitor directly and help him/her find information. This should lead to an interactive dialogue (effective, proactive customer communication). It includes questions regarding the determination of the appropriate pension plan for the client - a central element in the offering process. The chatbot is based on a branched question catalogue with predefined answer options for automated decision-making and the finding of a suitable pension plan.
* _Google sheet_: The relevant data from the interaction with the client via the chatbot (customer contact details, pension plan, policy inception, etc.) is to be stored in a Google sheet which is linked to the company's own database for the further process around the preparation of the offer. This also applies to the employee data, which is entered in a form.
* _Decision tables_: The pension fund has defined certain acceptance guidelines under which criteria and conditions the company is willing to submit an offer to a potential new policyholder. This logic is going to be depicted in a corresponding decision table for an automatic processing and decision-making if these criteria are fulfilled. The processing of the data entered in the sheet is calculated in the background and converted into the required format.

The above mentioned improvements have resulted in the following:
* The customer experience and service have been improved. 
* Lead times are shortened and the risk of errors is reduced.
* The potential for acquiring new customers is increased. 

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
* _24/7 available_: Request can be placed online around the clock. The time restriction with regard to finding a suitable pension plan no longer applies. There is also no dependency on the previous insurer, which does not notice the "churn craving".

## Assumptions / Starting point
As the whole client acquisition process is too comprehensive to cover in the context of this project, certain assumptions have been made.
* Our process focuses exclusively on potential new clients, so we do not target existing ones. This is first because our project case is named "client acquisition" and second a customer portal exist for existing customers for which contact channels are somewhat different (direct contact instead of using the chatbot).
* We presume that the potential customer is contacting us regarding a request for a quote via chatbot. Additionally, as the SCA pension fund only insures companies which are active in the main or ancillary construction sector, we assume that only clients from the construction industry visit the website and submit a quote request by using the designated sheet.
* In practice, a large range of possible constellations are conceivable. For this project, this cirumstance is simplified by focusing on only one single showcase. The data used for this purpose is purely exemplary in nature, is fictitious and already pre-existent (see employee details sheet). Accordingly, the part where the customer is filling out the form is skipped.

## To-be Process
As in the as-is process, three roles are involved in the process: The first is the pension fund with the clerk and the manager. The other is the potential client who is interested in an offer. Accordingly, these roles were defined in the Camunda modeler by specifying the field "candidate groups".
In order to have an executable end-to-end process, different settings were made in the Camunda modeler. This concerns in particular the definition of different form fields for user tasks, the set-up of an external implementation for service tasks, the formulation of execution listeners with the link to the webhook module of the respective Make scenario and the record of expressions for the connecting arrows after the gateways. 

The future state process can be described as follows:

![To-be process](https://github.com/DigiBP/Gestellter/blob/48389524abab1d05c2b99aa890f1549c3ac3293f/To-be%20process.PNG)

Please note that the to-be process has been completely redesigned and therefore cannot be compared 1:1 with the as-is process.

The process starts with the offer request from the client. This is initialised by means of a chatbot displayed on the website (see also description of chatbot below). The customer is guided through the questionnaire so that a proposal for a suitable plan is presented to him or her. At the end of the interaction with the chabot, The customer is provided with a link which forwards directly to the employee details sheet. If the customer has a question that relates to another topic, he can fill out the existing contact form.

As soon as the customer presses the "submit offer request" button at the bottom of the employee details sheet, an e-mail is sent to the Outlook mail account of the SCA pension fund with the indication that a new request has been received. The customer receives a confirmation of receipt directly to the e-mail address entered in the employee details sheet. An entry is automatically created in the offer request sheet (see also section employee details sheet below). The clerk then downloads the documents. The next work step of the clerk is to check whether all the necessary information/documents are available. If this is the case, the offer request is automatically checked applying the acceptance criteria of the SCA pension fund. If this is not the case, the customer is contacted - either by telephone or by e-mail. For the latter contact mode, a mail is automatically sent to the customer, pointing out that some information is missing and asking him/her to provide it. After receiving the requested information/documents, they are checked again to see if they are complete. If not, the process is repeated. However, f they are complete, the check of the acceptance criteria is performed. If the status of the first acceptance check (service task "get acceptance status") is "orange" or "red", a second acceptance check (service task "perform second acceptance rating") is applied. If the status of the first acceptance check is "green", a second check is not required. The evaluation of the acceptance guidelines takes place automatically. After the acceptance guidelines were checked, a mail is sent to the pension fund manager indicating that there is a new offer request for which his or her final assessment is required in order to check if an offer can be submitted or not.

Then, the manager gets the results of the acceptance guideline check (first status and where applicable second status) displayed with the link the original offer request and performs the final check. Afterwards, the manager makes the final decision as to whether the potential customer is accepted into the pension fund or not. He or she thus has the option of manually overriding the automated ratings. The manager then documents his or her decision and the reasons for it in the referenced offer request sheet. The clerk then receives the information that the manager's reasoning has been carried out and the results are displayed. The clerk thus checks this documentation. The manager's decision determines the subsequent course of action. Either the offer request is approved, which starts the sub-process "create and submit offer" (see more detailed description below) and closes the case. Or the offer request is rejected which has as consequence that the client is informed of the negative decision by an automated e-mail. The case is then closed as well.

From an economic perspective, the to-beprocess created brings several advantages. On the one hand, the automated work steps can save staff resources. The time freed up can be used for other tasks. The bottom line is that automation can lead to a gain in efficiency.

Through the integration of the chatbot, the customer can find out about the pension fund offers that are suitable for him or her whenever he or she has time. The opening hours of the pension fund from 08:00 to 11:45 and 13:30 to 16:30 o'clock in the evening overlap with the working hours of the construction companies. With the newly implemented possibility, enquiries can also be made easily and conveniently in the evening or at the weekend.

### Sub-process "Create and submit offer"

![Subprocess](https://github.com/DigiBP/Gestellter/blob/1a182bf8644013690a8b82476f929a65d04c52a4/To_be_subprocess.PNG)

If the offer request has been approved by the pension fund manager, a corresponding offer is created and submitted to the customer. The «create and submit offer» task is a sub-process which is modelled as call activity. As soon as the instance (i.e. token) reaches this task, the sub-process is called. The different activities are all performed by the clerk. The sub-process is mainly of exemplary character and presented in an abstracted form. It is assumed that the sending of the offer as well as the affiliation contract takes place physhically via post which is why no service task is foreseen for these two work steps. Coarsely described, the sub-process consists of the following steps:
1.	The clerk creates an individual offer for the customer according to the available information from the offer request.
2.	The clerk sends the offer to the customer.
3.	After a certain period of time, the clerk checks whether the signed offer has been received.
4.	If the signed offer has been received, the affiliation contract is created by the clerk and sent to the customer. Then, the client acquisiton process ends.
5.	If no signed offer has been received, the customer is contacted in his or her preferred way (e-mail or phone). Accordingly, the customer is called or an e-mail is sent to the customer. The phone number respectively e-mail address from the offer request is used for this. For the latter mode, a service task has been set up (“send email to customer”) which automatically sends a message to the customer via mail (for further details, see description of corresponding Make scenario below). Then, it is checked whether the customer is still interested in receiving an offer. If this is not the case anymore, the case is closed. Otherwise, it is checked whether the customer wishes adjustments to be made to the offer. If this is the case, a new offer is created and the sub-process begins again from scratch. If no modifications are desired, the clerk checks after some time whether the signed offer has been received and the process starts again as described (beginning of work step 5).

[Demonstration sub-process (uncommented video)](https://github.com/DigiBP/Gestellter/blob/c8b55fe262913870d38f37fb6573fb548f65f9e3/Subprocess_demonstration.webm)

### Platforms

In this section, the different platforms used in the context of our project are shortly described. Additionally, we created different form fields in the Camunda Modeler which are then displayed for the respective actor in the Camunda Engine. These form fields are consequently also specified in the different Make scenarios. We do not elaborate on these at this point, but make reference to the demonstration video.

#### Website
The created [website](https://sites.google.com/d/17T7d9yWTEcHjgx9z0W_mvNM_6SzRd_8k/p/1Br9NP5OTh5-Ccfu2wCOR989GN19tVhEq/edit?authuser=1) only contains one single tab which is directly related to the main purpose of the outlined project: the chatbot functionality which triggers the subsequent process steps.

Interested customers can get a first impression of the different pension plan offered by the SCA pension fund on the website. In addition, they have the opportunity to find the right product for them directly with the integrated chatbot at the bottom of the page.

On the website, nine different pension plans are presented. For the sake of simplicity, two pension plans (construction cadre 1 & 2) were not considered because they are exceptional plans for which a lot of additional adjustments would have been necessary. The nine plans are divided into three sections: "Basic insurance" (BVG 1 to 3), "Extended basic insurance" (U-BVG 1 to 3) and "Supplementary insurance" (Z-Plan 1 to 3). The respective tables allow a direct comparison between the different pension plans based on their specifications. The different characteristics are separated into the following sections: applicable salary, age, old age benefits, disability benefits and survivors' benefits.

It is conceivable that the created website would replace the [pension plans tab](https://www.pensionskasse-sbv.ch/de/vorsorgeplaene.html) on the current homepage.

#### Chatbot
Mainly for the purpose of assisting the user in the determination of the suitable pension plan, a [conversational interface](https://creator.voiceflow.com/prototype/628ec4efcd1de39bb6e5243e) was used. First, we thought of using a DMN decision table to do so, but a Chatbot seemed to be more appropriate because of the dynamic user-machine interaction. There exist three main branches: 1. the customer likes to get help in finding the suitable pension plans and consequently a list of questions is asked; 2. the customer already knows the pension plan for which he/she would like an offer and is transferred directly to the employee details sheet; and 3. the customer has a different type of request and thus reference is made to the [existing contact form](https://www.pensionskasse-sbv.ch/de/kontakt.html) for questions, messages and suggestions and other contact options (phone or mail).

For the showcase used in the context of this project, we mainly shed light on the second path where an interaction takes place with the chatbot to assist the user in finding the suitable pension plan.

The first question asks the client whether he/she is interested in a solution that does not cover more than the legal minimum. If he/she answers yes, the plan "BVG 1" is recommended, including the link to the form in which all required information can be filled in. The client will be contacted by the pension fund after the data has been submitted (according to the to-be process).

If the question is answered with no, the question is asked whether the maximum insurable basic salary should be greater than the BVG minimum of CHF 86'040. If clicked yes, should the survivors benefits be insured? When this is affirmed too, the question is asked whether there are employees working in the company who earn more than the UVG maximum of CHF 148'200. If this is the case, the U-BVG 3 plan is recommended.

If the potential client indicates that the maximum insurable basic salary should be greater than CHF 86'040, but the survivors benefits should not be insured, the question is asked whether the entire basic salary should be insured. If this is the case, Z-Plan 3 is recommended.

If, on the other hand, the survivors benefits should be insured and employees earn less than the UVG maximum of CHF 148'200, the question is asked whether it is wished to insure higher retirement credits than 7%, 10%, 15%, 18% and thus provide purchasing potential for the employees. If so, the Chatbot recommends the U-BVG 2 plan. If the last question regarding higher retirement credits is answered with no, the pension fund recommends the U-BVG 1 plan.

If the basic solution should cover more than the minimum legal requirement, it is asked whether the basic salary should be greater than the BVG minimum of CHF 86'040. If this is also the case, the question is asked again whether survivors benefits should be insured. In this case, however, the answer is no, so that the next question clarifies whether the entire basic salary should be insured. Here, unlike for Z-Plan 3, the answer is no. This raises the question, if you wish to receive retirement credits in the amount of 5% or 10%. At 5%, Z-Plan 1 is recommended. For 10%, Z-Plan 2 is recommended.

The last two plans recommended are BVG 2 and BVG 3. If the client is not interested in a basic solution that does not go beyond the minimum legal requirements and the maximum insurable basic salary should not be greater than the BVG minimum of CHF 86'040, the next question occurs. The potential customer wishes that the survivors benefits should be insured. The next and last question is whether the entire basic salary must be insured. If yes, the BVG 3 plan is recommended. If no, the BVG 2 plan is most suitable.

At the end of this conservation with the customer through the chatbot, a link to the employee details sheet is provided. The customer is then asked to enter all the required data. These data are needed for internal processes of the SCA pension fund (such as the check of acceptance guidelines and finally the creation of an offer). These internal processes have no direct connection to the pension plan determination and thus take place asynchronously. The customer is requested to transfer the output of the chatbot - the recommended pension plan - to the respective field in the referenced employee details sheet.

![Chatbot](https://github.com/DigiBP/Gestellter/blob/0eabfc65216b77a046effd9093747f507a721472/Chatbot.PNG)

We decided to create a chat assistant using Voiceflow. Voiceflow offers conversational assistants and provides a no-code chatbot functionality. It is reliant on the interaction with buttons, i.e. closed prompts. The chatbot which was set up consists of multiple blocks with certain predefined response options. There are different branches with a rather complex tree-structure in flowchart form. Additionally, no intents and entitites had to be created. These are also the reasons why we used Voiceflow over Dialogflow as chatbot tool.

The structure of Voiceflow described above is shown below. It is clear that the text is not readable. The point is rather to show how the structure was represented in Voiceflow.

![Structure Voiceflow](https://github.com/DigiBP/Gestellter/blob/master/Structure%20Voice%20Flow.JPG)


#### Employee details sheet
A [Google sheet](https://docs.google.com/spreadsheets/d/1UbJIDbSVwGORuc2aGRxuiKVC9CMLmD1a2011K3id-RE/edit#gid=0) for entering the employee details for a quotation request has been set up

***Worksheet "Employee detail for quotation"***

The first part of the sheet ("Questions about the company") is about the data from the customer that is needed for contacting. The customer is asked to fill in all boxes marked in light green. These are different fields respectively variables such as the company name and its address, the employee name and his/her contact details, questions whether the company is founded newly, the desired insurance start data as well as for which pension plan the quotation is about.

![employee detail sheet header](https://github.com/DigiBP/Gestellter/blob/e6d7c68e915e6cd4970439808978ea768fbe1458/Employeedetailsforquotationrequest.PNG)

In addition to the fields described above, the sheet contains further parameters that must be filled in so that the SCA pension fund can check the offer request. The section "employee details" contains all the relevant information about the workforce - from the data of birth to their annual salary. If there are any current absences due to illness, a separate table is foreseen. The same applies for existing pension cases, for which a separate table is provided for each, so disability pension cases as well as old-age pension cases.

![employee detail sheet part below](https://github.com/DigiBP/Gestellter/blob/master/employee%20details_part%20below.JPG)

After filling in the requested information in the sheet employee details, the customer has the possibility to submit the form directly by pressing the button "submit offer request". By clicking on this button, an e-mail is sent to the Outlook mail account of the pension fund which notifies the pension fund will that a new request has been received. After pressing the button, the potential customer receives a confirmation of receipt to the e-mail address he/she provided in the employee detail sheet (see Make scenario "Start process" below).

The receipt of the request is documented in the Google Sheet (time stamp, e-mail address, company name, text). This is to serve the pension fund as an overview list of the requests received.

![screenshot offer request](https://github.com/DigiBP/Gestellter/blob/master/Offer%20request_original.JPG)

As part of the data are sensitive (especially personal employee data such as the salary or retirement assets), a hint is made that the SCA pension fund guarantees data security and a confidential handling of the data.


***Worksheet "Acceptance_guidelines"***

The second worksheet, containing several transformation calculations, is used in order to check the acceptance guidelines based on the employee data entered on the previous worksheet and helps interpreting the data. The centrepiece is the calculation of the proportion regarding the age structure. As the acceptance  guidelines are not meant for the client, this sheet is normally hidden.

The acceptance guidelines check whether a request for admission to the pension fund can be accepted or not. There are the categories "green", "orange" and "red".
* For the first acceptance check, the ratio of pensioners and employees over 55 years of age to the remaining employees of a company is examined. The ratio of 1:5 (1 person to 5 active employees) must not be exceeded. So if less than 20% of the employees of a company are pensioners or 55+, the status "green" is assigned. If it is exactly 20%, the status changes to "orange" and if it is more than 20% of the workforce, the status is "red".
* The second check examines how many employees are between 30 and 45 years old. If it is more than 25%, the status "green" is assigned. If it is exactly 25%, then the second check is set to the status "orange". If it is less than 25%, the status is "red".

Despite the "orange" or "red" status, employers have the option of being included in the pension fund. However, this requires a review by the manager who can override the decision according to the acceptance criteria.

Inititally, we intended to create a DMN decision table to do so, but because of the complex calculation logic based on the defined fields, we opted to incorporate the decision logic with the possible outcomes in a separare worksheet of the Google sheet and to transmit these colours (green, orange or red) by creating a Make scenario to the Camunda engine. Thereby, the check of the acceptance guidelines takes place automatically.


## Service Integration
### Start process ("Offer request received")

![Starting process Make](https://github.com/DigiBP/Gestellter/blob/master/Starting%20Process_Make.png)

The pension fund recieves a notification that a new request has been received as soon as a user has clicked on the button "submit offer request" in the employee details sheet. This e-mail is generated since behind the button, the following app script is executed:

![Starting process Make](https://github.com/DigiBP/Gestellter/blob/7f5cb9271d2aef90ceb970ab91d2055d49a31bed/Excelscript.PNG)
![New quotation request](https://github.com/DigiBP/Gestellter/blob/fbabbd74908124f994ccd9ff191a9f82e3ea8d92/Newquotationrequest.PNG)

At the same time, the potential customer receives a confirmation of receipt to the e-mail address he/she provided in the employee detail sheet.

![mail transmission confirmation to customer](https://github.com/DigiBP/Gestellter/blob/7db0aa8d592d6c120c5ed5ac1a369ce3f55efb64/TransmissionconfirmationClient.PNG)

The receipt of request is documented in the Google Sheet (time stamp, e-mail address, company name, text). This is to serve the pension fund as an overview list of the requests received.

![](https://github.com/DigiBP/Gestellter/blob/master/screenshot%20offer%20request.JPG)


### Send email to customer

![Sendemailtocustomer Make](https://github.com/DigiBP/Gestellter/blob/37a97da0ee758a14efc46de5fee24ae273b6f1d7/sendemailtocustomer_make.PNG)

If some of the required information in the employee details sheet is missing and the preferred mode of contact from the customer is e-mail, a Make scenario that sends an e-mail to the customer is automatically executed. In order to personalise the e-mail to a certain extent, the Make scenario accesses the submitted Google sheet and takes from there the entered e-mail address of the customer as well as his or her title and name. Then, an e-mail is sent out informing the client that the sheet submitted is incomplete and additional information are required.

![Sendemailtocustomer Make Mail](https://github.com/DigiBP/Gestellter/blob/e912efcb35d225a73d98299b53a864c9da4e1685/InfoIncomplete.PNG)


### Get acceptance status

![](https://github.com/DigiBP/Gestellter/blob/master/Get%20acceptance%20status.JPG)

The webhook triggers the process automatically and continuously checks whether new requests have been received in the e-mail account, which must be checked for acceptance status. As soon as the webhook recognizes a new email, the calculated status is extracted from cell A16 (status "green", "orange", "red") in the stored file "Acceptance Guidelines" for the first check. When the first check results in a status "orange" or "red", a second check must be fullfilled.

![](https://github.com/DigiBP/Gestellter/blob/master/acceptance%20status1.JPG)



### Perform second acceptance rating

![](https://github.com/DigiBP/Gestellter/blob/73aa1ab821825a879502ad26dedbe27845d98fdc/performsecondacceptancerating_make.PNG)

In the Acceptance Guideline 2nd Check sub-scenario, the process is again automatically triggered if the first check produces the result "orange" or "red" status. Then, in the file "Acceptance Guideline", the calculation regarding the 2nd check is made (formulas are stored in the Excel sheet "Acceptance criteria"). For the second check, the result is displayed in the line C16 (result second check) in the Excel file "Acceptance Guidelines". Regardless of whether a second check has to be performed or not, the statuses are sent to the manager for the final check.


### Send acceptance documents

![](https://github.com/DigiBP/Gestellter/blob/5f93b984f131ce20d14597ab59a24709aca2dddb/sendacceptancedocumentation_make.PNG)

In the course of the "send acceptance documents" scenario, an e-mail is automatically generated from the clerk to the manager, informing the latter about the new offer request which was received. In this mail, a link is provided to the offer request sheet with all required information. Additionally, the result of both acceptance guidelines checks are entered in this Google sheet so that the manager can access the most important aspects at a glace in order to be able to finally check if the request can be approved or rejected.

![](https://github.com/DigiBP/Gestellter/blob/ac38a6047d667cfc3bb20fad38ee53dfec88faea/mail_sendacceptancedocuments.PNG)


### Send documentation to clerk

![](https://github.com/DigiBP/Gestellter/blob/73aa1ab821825a879502ad26dedbe27845d98fdc/senddocumentationtoclerk_make.PNG)

From the SCA pension fund manager's personal Outlook mail account, an e-mail is sent to the clerk indicating that he or she checked the offer request, and noted the decision and the respective justification in the corresponding sheet.

![information for clerk](https://github.com/DigiBP/Gestellter/blob/master/first%20and%20second%20check.JPG)

In this mail, the link to the offer request sheet with the information stored is provided. Finally, the decision and the respective justification are displayed in the user task "check documentation".

![](https://github.com/DigiBP/Gestellter/blob/e8daf983041b55de1480b2460dc72c6585b0c322/senddocumentationtoclerk_mail.PNG)


### Inform customer about negative decision

![](https://github.com/DigiBP/Gestellter/blob/master/Send%20negative%20decision%20to%20customer_NEW.JPG)

In this scenario, the client is informed about the negative decision regarding his/her request to join the pension fund. As soon as the task "Document decision" is executed by the clerk, the scenario "inform customer about negative decision" is activated via webhook. The information whether the customer receives a positive or a negative decision is stored in the file "offer request" in the column "Justification" by the manager. The scenario pulls the columns E9-G9 and H10 which contains the title and the last name. Further on that, the customers e-Mail address is also extracted from the file. Thus, the decision e-mail can be sent personalised. However, the content of the e-mail is standardised and looks like this: 

![Rejection](https://github.com/DigiBP/Gestellter/blob/master/Absage.JPG)

If the decision is positive, the sub-process "create and submit offer" is initiated.

### Sub-process (send email to customer)

![Subprocess Make scenario](https://github.com/DigiBP/Gestellter/blob/b32ffc88ef7b867530d3512657a3ab3a4df47279/subprocess_make.PNG)

The scenario is almost the same as the one called "Send email to customer" from the main process model (see above). The only thing that is actually different is the content of the mail that is sent to the customer. A follow-up e-mail is sent out after a certain time if no signed offer has been received and his or her preferred mode contact is e-mail.

![mail_subprocess](https://github.com/DigiBP/Gestellter/blob/d809602c6cf8fff6ffd3c32a59a18d3223e13cd5/mailtocustomer_subprocess.PNG)


## Further Comments
As the as-is process of the present use case does not provide access to an appropriate event log and therefore does not encompass discovery, conformance or enhancement activities that are suitable for process mining, the subject of "process analytics" has not been covered.

The topic of "error handling" has been left out. We mainly identified two possible sources of error. First, the internet connection does not work so that the transmission of offer requests has a bug and no receipts are registered at the pension fund. Second, there could be problems with the mail account which does not allow to proceed further with the transaction. Additionally, there could be an operating error on the side of the customer when interacting with the chatbot or filling in the offer request form. However, we part from the principle that the own IT department/service desk will take care of such possible issues that could arise and thus did not consider particular error handling elements in our process.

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
By modifying the customer acquisition process, not only the customer experience and service will be improved, but also the efficiency and the potential for new customer acquisition will be increased. In addition, error potentials in the calculation of the acceptance guidelines will be eliminated, which means that customers will be no more wrongly rejected. As a result, the pension fund's income will increase. 

Besides the aspects mentioned in the sections "Accompanying Measures" and "Limitations  and ideas for further development", the next step for improvement would be the implementation of an online calculator and the online offer creation in a "New Customer Web Portal".

## Artefacts, Applications and Accesses
* Link to Homepage: [Homepage](https://sites.google.com/d/17T7d9yWTEcHjgx9z0W_mvNM_6SzRd_8k/p/1Br9NP5OTh5-Ccfu2wCOR989GN19tVhEq/edit?authuser=1)
* Link to Chatbot (Voiceflow): [Chatbot](https://creator.voiceflow.com/prototype/628ec4efcd1de39bb6e5243e) 
* Link to Employee details (Google sheet): [Google sheet](https://docs.google.com/spreadsheets/d/1UbJIDbSVwGORuc2aGRxuiKVC9CMLmD1a2011K3id-RE/edit?usp=sharing)
* Link to Offer requests (Google sheet): [Google sheet](https://docs.google.com/spreadsheets/d/1bXkAe33YtTsxNop_JsTJp3HxmSBWpNskX34WGAUlPYE/edit#gid=0)
* Link to Camunda engine: [Camunda](https://digibp.herokuapp.com/camunda/app/welcome/default/#!/login)
* Link to Make scenarios: [Make](https://eu1.make.com/67672/scenarios?folder=26279&tab=all) (folder "FINALS")
* Link to As-is process: [As is process](https://github.com/DigiBP/Gestellter/blob/7968cce87946ea81b7d04a51e89ff23f14f25edf/AS_IS_Final_06.06.2022.JPG)
* Link to To-be process: [To-be process](https://github.com/DigiBP/Gestellter/blob/48389524abab1d05c2b99aa890f1549c3ac3293f/To-be%20process.PNG)
* Link to To-be process: [To-be sub-process](https://github.com/DigiBP/Gestellter/blob/05a9b8ae7fea351d925de51ed888f93d46f50982/To_be_subprocess.PNG)
* Link to Value proposition canvas: [VPC](https://github.com/DigiBP/Gestellter/blob/c50058826d712b9c8d5b921f218efbddd9ce96f1/VPC.PNG)
* Link to Account logins and Links: [Account logins and Links](https://github.com/DigiBP/Gestellter/blob/698a1d5bfbac392568243529c58a0b059c2086c2/Account%20Logins_Links.txt)
* Link to presentation slides:
* Link to demonstration videos: EINFÜGEN[Main process](), [Sub-process](https://github.com/DigiBP/Gestellter/blob/c8b55fe262913870d38f37fb6573fb548f65f9e3/Subprocess_demonstration.webm)
* Link to BPMN models: [As-is model](https://github.com/DigiBP/Gestellter/blob/8fb43a140f4e5a49c8c8356a2390cfa7e1a7e60f/IS%20process%20offer%20creation_FINAL_05.06.2022.bpmn), [To-be model main process](https://github.com/DigiBP/Gestellter/blob/cafac1071a8e9e262b2133e2184a3cb1d0daa558/To-be_process_final_version%20(1).bpmn), [To-be model sub-process](https://github.com/DigiBP/Gestellter/blob/cafac1071a8e9e262b2133e2184a3cb1d0daa558/Subprocess_finalversion1.bpmn)

