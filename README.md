CDR Analysis: use cases for Nepal Police
Dec 26, 2026 · @ashok
Summary
CDR Analysis turns a raw Ncell or NTC call-record spreadsheet into leads an investigator can act on: contacts, movements, devices and links between suspects. It is meant to speed up the first reading of records that police have lawfully obtained.
Its output is a lead to verify, not proof of who made a call or where a person stood.
What the tool does
Feature	Question it helps answer
Ncell and NTC Excel upload	Can both operators’ records be read in one place?
Summary and charts	When, how often and in which direction did the number communicate?
Top 10 contacts	Who is this number closest to?
IMEI detection	Which handsets appear in the records?
Probable home location	Where is the phone usually based?
Tower map and antenna direction (azimuth)	Which areas did the phone’s calls pass through?
Link chart across several CDRs	Which contacts do the suspects share?
Excel, CSV, KML and image export	How are findings attached to a case file or shown on a map?
Daily use cases
The tool fits any case where a phone number is a lead and police hold authorisation for its records. Every case follows the same routine:
1.  Register the case and obtain judicial authorisation for the specific numbers and dates.
2.  Receive the Excel record from Ncell or NTC.
3.  Select the operator, upload the file and run the analysis.
4.  Note the leads, then verify each through fieldwork or other evidence.
5.  Export the findings to the case file and record who ran the analysis.
The situations below are illustrative, not real cases or tested results.
Missing person
• Situation: A family in Butwal reports that a relative has not come home.
• Check: Last recorded towers and antenna direction, final contacts, and any change from the usual daily pattern.
• Action: Start the search in the last indicated area and speak to the last contacts.
• Caution: A CDR shows past events. It does not track a phone live.
Kidnapping or human trafficking
• Situation: A victim was contacted repeatedly by an unknown number before disappearing near the border.
• Check: Shared contacts between the victim’s and suspect’s records, and movement across towers over time.
• Action: Identify possible intermediaries and coordinate checks along the indicated route.
• Caution: Calls made over internet apps will not appear as voice calls.
Theft, robbery and homicide
• Situation: Police have suspects and a known time of the incident.
• Check: Calls and towers around that time, contacts just before and after, and handset IMEIs.
• Action: Test each suspect’s account of where they were.
• Caution: A nearby tower does not place someone at the scene.
Mobile fraud and OTP scams
• Situation: Several victims report calls asking for bank or wallet codes.
• Check: Common numbers, repeated IMEIs across numbers and call timing.
• Action: Link separate complaints into one investigation.
• Caution: The SIM’s registered owner may not be the caller.
Drug and organised crime networks
• Situation: Several people are arrested or under authorised investigation.
• Check: The multi-CDR link chart for contacts they share and direct calls between them.
• Action: Prioritise which links to investigate next.
• Caution: A shared contact may be a shop, a driver or a relative.
Threats and harassment
• Situation: A complainant receives repeated abusive or threatening calls.
• Check: Frequency, time of day and the towers recorded for the suspect number.
• Action: Document the pattern as support for the complaint.
• Caution: CDRs record that a call happened, not what was said.
Other authorities and impact
Other bodies could use the same analysis only where the law gives them access to the records.
Authority	Possible use
Cyber Bureau	Connecting fraud and harassment complaints
Central Investigation Bureau	Mapping organised crime networks
Anti-Human Trafficking Bureau	Tracing recruiters and intermediaries
Government attorneys and courts	Reading timelines and link charts, with the original records
Financial and corruption investigators	Checking contacts around suspicious transactions
The likely benefits are faster first review, fewer manual spreadsheet errors, consistent reports and easier handover between officers. None has been measured yet.
A pilot can test them on past, closed cases that police are permitted to reuse. Compare time per case, errors against manual analysis and the share of leads confirmed.
Safeguards, limits and next steps
Legal authorisation comes first: police need judicial authorisation to obtain call records and SMS logs. Records of uninvolved people should not be kept or shared beyond the case.
Limits of the analysis
• “Probable home location” means the tower that most often carried both the first and last call of a day. It is not a confirmed address.
• Some antenna directions are estimated from the sector letter, and a phone may not use the nearest tower.
• Accuracy has not been independently tested.
Required before operational use
[ ] Move the application and its data off public hosting to a police-controlled system.
[ ] Replace the in-browser password check with individual accounts verified on a server.
[ ] Confirm written permission to hold and use operator tower data.
[ ] Log each analysis with the officer, case number and authorisation.
[ ] Review what map links and third-party libraries send or load from outside.
[ ] Validate results against known cases and train officers on the limits.
