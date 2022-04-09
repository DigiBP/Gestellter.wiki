# Welcome to the Gestellter wiki!

This wiki page is created by four students from the MSc in Business Information Systems program in the context of the module Digitalisation of Business Processes. Team "Gestellter" consists of the following members:
* Jason Amstutz
* Manuela Kaufmann
* Yesim Ruf
* Noushim Tamari

The project is about the following topic respectively process: "**Digitalisation of Client Acquisition at the Swiss Construction Association Pension Fund**".

## Introduction / Description of use case

Currently, the [Swiss Construction Association Pension Fund](https://www.pensionskasse-sbv.ch/) has a rather reactive approach when it comes to the client acquisition process. This refers particularly to the offering process for potential new clients. At the current stage, customers can contact the pension fund by post, telephone or e-mail using the contact details published on the homepage. In addition to information about the organisations and their services, there is a general contact form for any questions, messages or comments. In addition, a tab containing the presentation of the various pension plans includes another form with which a non-binding offer can be requested.

In order to meet today's customer expectations and to adopt a more proactive approach, the client acquisition process should be modified. This should lead to a more direct address of the customers and ultimately lead to the generation of additional new customer acquisitions. The process is mainly aimed at potential new customers - for existing customers there is a specific customer portal with largely defined contact persons.

The current process leads to employees having to perform certain repetitive work activities on the part of the pension fund, which could basically be digitalised and automated at the same time. This saves time, costs and results in a better customer service experience.

Finally, the purpose of this case is to demonstrate digitalisation possibilities in the current client acquisition process at the pension fund and suggest how such a solution could look like by shedding light on selected process steps.

## Organisation Presentation
The use case originates from the organisation “Swiss Construction Association Pension Fund” (SCA) where a team member is working. The purpose of the SCA Pension Fund is to provide occupational benefits according to the Federal Law on Occupational Retirement, Survivors' and Disability Pension Plans.

The SCA Pension Fund was established in the year 1980 by the SCA in order to take account of the exceptional exertions and dangers to which construction workers are exposed and to close the corresponding regulatory and risk deficits of conventional pension funds. The SCA Pension Fund is an autonomous joint foundation independent of any association, which companies in the construction industry can join – SCA members as well as non-members. The SCA Pension Fund is tailored to the specific needs of companies and employees in the construction industry. With six pension plans and five supplementary plans, it covers a wide range of the of the concerns of their insured members. The SCA Pension Fund relies on the services of “consimo” which is the SBC-affiliated competence centre in the extended social insurance sector for the support of companies and employees from the construction industry, in order to achieve maximum efficiency and quality in all social aspects. The SCA Pension Fund has its office in Zurich, Switzerland. As of the year 2020, 276 companies were members of the pension fund. It has 3390 insured persons and 1891 pension recipients.

The Swiss Construction Association (SCA), for its part, is committed to a strong Swiss construction industry and provides added value to its member companies by providing professional services, ensuring up-to-date education, promoting the reputation of the construction industry and influencing the political and economic framework conditions.

## As-is Process
Describe current state of the process
Section for identified problem 

Involved actors: clerk at SCA + customer

![As-is Process Model](https://github.com/DigiBP/Gestellter/blob/966f6d2bf39ef43d5ac77f0d85c51b86b1f2d570/As-is%20process.PNG)

### Potential for digitalisation
Based on the practical experience and the modelled as-is process, some digitalisation potential has been identified. These digitalisation opportunities can be roughly described as follows:

* _Chatbot_: An assistant in the form of a chatbot is to be set up (at the beginning of the process as a trigger for all the subsequent steps) in order to address the homepage visitor directly and help him/her find information. This should lead to an interactive dialogue (effective, proactive customer communication). It also includes questions regarding the determination of the appropriate pension plan for the client - a central element in the offering process.
* _Decision tables_: The pension fund has defined certain acceptance guidelines under which criteria and conditions the company is willing to submit an offer to a potential new policyholder. This logic is going to be depicted in a corresponding decision table for an automatic processing.
* _Google sheet_: The relevant data from the interaction with the client via the chatbot (customer contact details, pension plan, policy inception, etc.) is to be sotred in a Google sheet which is linked to the company's own database for the further process around the preparation of the offer.


## Value Proposition Canvas
The value proposition canvas is a tool for the definition of the solutions to be offered to customers. It consists of two parts: on the right side, the customer profile – customer segment – with the customer jobs, pains and gains; and on the left side the value map – value proposition – with the products and services, gain creators and pain relievers.

![Value Proposition Canvas](https://github.com/DigiBP/Gestellter/blob/332faa5a9c49acd6fbc38194c5834c6a9b3595e9/Value_Proposition_Canvas.jpg)

The customers of the new offering process are Swiss companies from the construction sector, independent of their size (from one-man start-up companies to large corporations). It does not matter if they are members or the SCA or not. The process mainly focuses on potential new customers, although it also applies to existing clients. Yet, the latter already have a login to the customer portal and therefore possibly already have a personal contact person known to them. The companies like to make use of the online channel and thus be time and location independent, and look for smart possibilities for the contacting.

### Customer profile
This section deals with the right side of the value proposition canvas; the customer profile. Hereinafter, the three elements of the customer profile (customer jobs, pains, gains) are further elaborated.

**Customer jobs**
* _Manage pension solution of workforce_: Mostly the human resource department of a company has to take care of the pension solution of the personnel. This includes all the administration, both with the pension fund and the employees.
* _Find best offer with minimal effort_: In order to optimise costs, it is important to identify the most suitable offer for the company with as little effort as possible.

**Gains**
* _Long-term stability & security_: A pension solution stands for long-term stability and security in a major issue: retirement provision.
* _Employer branding_: A good pension fund solution can strengthen the company's own brand and let present itself to potential applicants as a suitable and attractive employer. In the highly competitive recruitment of qualified professionals, extraordinary social benefits can prove to be a decisive competitive advantage.

**Pains**
* _Time-consuming & cost-intensive_: Dealing with social security matters is both time-consuming and costly.
* _Specialist knowledge required_: The pension fund business is not an everyday business and requires specific professional skills.
* _Administrative effort_: Insurance-related matters entail a great deal of administrative work, for example due to many forms.

### Value map
This section deals with the left side of the value proposition canvas; the value map. This paragraph looks at the value map with its three aspects (products & services, gain creators, pain relievers).

**Products & Services**
* _Online contact form for quote requests on website_: In addition to the existing e-mail and telephone channels, contact is now offered via an online form on the website.
* _Personalised offer for ideal pension solution_: The new, largely automated offering process allows for a personalised procedure that is customised to the client.

**Gain Creators**
* _Wide product spectrum_: The SCA pension fund offers abroad variety of different pension plans (multiple basic and supplementary plans). 
* _Improved economic efficiency_: Attractive price-quality ratio, convenient and reduction of administrative work. Fewer queries due to standardised structure of the SCA pension fund
* _Sector-specific solution_: The pensions plans of the SCA pension fund cover all conceivable peculiarities and needs, developments and challenges, opportunity and risk structures typical of the construction industry.
* _Flexibility: accessible anytime & anywhere_: The online form can be reached at any time and from anywhere, which provides great flexibility.
* _Short response time_: The automated process steps result in only short response times for the customers.

**Pain Relievers**
* _Tailored, automated offer & advice_: Individualised offering and advisory based on profile of clients
* _Customer-friendly, convenient offering process_: Comfortable, hassle-free customer experience and easy handling of requests
* _Easy contact_: Top customer service through smooth process



## To-be Process
Describe future state of the digital business process
Also point out economic aspects (new customer acquisition, etc.)

### Accompanying mesures
However, a digitised offering process alone is not the sole saviour. Roughly described, the following actions could be taken to support the new process:
* Increased marketing activities, for example placement of advertisements or use the reputation of the partner SCA to reach a larger audience (e.g. in training and education)
* Increase visibility, for example through the cooperation with sales mediators or by connecting to comparison platforms/marketplaces

This should result in an increase of process efficiency and in higher sales of their pension fund products. Of course, this also requires investments on the part of the company in the medium or long term (e.g. employment of additional staff for the administration and consultancy).



## Conclusion
