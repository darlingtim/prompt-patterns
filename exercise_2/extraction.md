# Exercise 2: Data Extraction Template
Objective: Isolate specific fields from raw text into JSON.

## Prompt for 50 set of unstructured data.

**Prompt Template:**
Extract the following fields/entities from the provided text and return them strictly as a JSON array of objects.

**Fields to extract:**
- name (String)

- phone_number (String, include country codes)

- gender (String)

- location (String)

- occupation (String)

- marital_status (String)

**Instruction:**  

1. If a field is missing, use null.

2. Do not include any conversational text, preamble, or markdown formatting outside of the JSON block.

3. Ensure the JSON is valid and minified or prettified for readability.

**Data  to process:**  
Amara Okafor, a single woman living in Lagos, works as a Software Engineer and can be reached at 08031234567. Over in Accra, Kwadwo Mensah is a married Civil Engineer with the phone number +233 24 123 4567. Elena Rodriguez, who is a divorced Graphic Designer based in Madrid, uses the contact +34 912 345 678. In Tokyo, Hiroshi Tanaka works as a Data Scientist; he is married and reachable at +81 90 1234 5678. Fatima Al-Sayed is a single Architect living in Dubai with the number +971 50 123 4567.  

Samuel Osei is a married Pharmacist in Kumasi contactable at 020 456 7890, while Chloe Lefebvre works as a single Chef in Paris with the phone number +33 6 12 34 56 78. In Moscow, Dmitry Ivanov is a married Accountant at +7 900 123 45 67. Aisha Bello is a married Journalist based in Abuja reachable at 08109876543, and Liam O'Connor is a single Teacher in Dublin with the contact +353 85 123 4567. Sofia Rossi, a married Lawyer in Rome, can be reached at +39 340 123 4567.  

Chen Wei is a single Marketing Manager in Beijing at +86 138 1234 5678, and Zainab Yusuf is a married Doctor in Kano with the number 07034567890. Mateo Fernandez, a single Pilot in Buenos Aires, uses +54 9 11 1234 5678. Yasmine Haddad is a divorced Psychologist in Beirut at +961 3 123 456. In Ibadan, Oluwaseun Ajayi is a married Entrepreneur reachable at 09022334455. Isabella Silva is a single Nurse in São Paulo at +55 11 91234-5678, and Tariq Aziz is a married Banker in Lahore at +92 300 1234567.  

Ngozi Eze, a widowed Lecturer in Enugu, is reachable at 08055667788. Lucas Muller is a single Mechanical Engineer in Berlin at +49 151 12345678. Priya Sharma is a married Fashion Designer in Mumbai at +91 98123 45678. Jean-Baptiste Koffi is a single Logistics Manager in Abidjan at +225 07 12 34 56. Grace Wong works as a single Financial Analyst in Hong Kong at +852 9123 4567. Bakari Juma is a married Tour Guide in Dar es Salaam at +255 712 345 678.  

Larissa Volkova is a single Translator in Kyiv reachable at +380 50 123 4567. Babajide Sanwo is a married Petroleum Engineer in Port Harcourt at 08023456789. Min-jun Kim, a single Game Developer in Seoul, uses +82 10 1234 5678. Sonia Gupta is a married HR Consultant in Delhi at +91 99123 45678. Kofi Boateng is a divorced Fisherman in Cape Coast at +233 50 987 6543. Valentina Moretti is a single Interior Designer in Milan at +39 333 987 6543.  

Ibrahim Diallo is a married Customer Support agent in Dakar at +221 77 123 45 67. Aditi Rao is a single Content Writer in Bangalore at +91 97123 45678. Uche Okoro is a married Real Estate Agent in Owerri at 07061234567. Emma Johansson is a single Photographer in Stockholm at +46 70 123 45 67. Ahmed Mansour is a married Civil Servant in Cairo at +20 100 123 4567. Chioma Nnadi is a married Trader in Onitsha at 08145678901.  

Carlos Gomez is a single Musician in Mexico City at +52 55 1234 5678. Aarav Patel is a married Electrician in Ahmedabad at +91 96123 45678. Sade Adu, a widowed Farmer in Jos, is at 09012345678. Hans Schmidt is a married Carpenter in Vienna at +43 664 1234567. Noor Jahan is a married NGO Worker in Dhaka at +880 17 1234 5678. Tunde Bakare is a married member of the Clergy in Abeokuta at 08077889900.  

Camila Torres is a single Social Worker in Santiago at +56 9 1234 5678. Kenji Sato is a married Sales Executive in Osaka at +81 80 9876 5432. Bisi Akande is a single Librarian in Akure at 08133445566. Musa Hassan is a married Uber Driver in Nairobi at +254 722 123456. Elena Fischer is a divorced Research Scientist in Zurich at +41 78 123 45 67. Chidi Anyanwu is a married Tailor in Aba at 07011223344. Leila Vancu is a single Web Developer in Bucharest at +40 722 123 456. Finally, Yusuf Ali is a married Coffee Merchant in Addis Ababa reachable at +251 91 123 4567.  


## Output
[  
{"name":"Amara Okafor","phone_number":"08031234567","gender":"female","location":"Lagos","occupation":"Software Engineer","marital_status":"single"},  
{"name":"Kwadwo Mensah","phone_number":"+233 24 123 4567","gender":"male","location":"Accra","occupation":"Civil Engineer","marital_status":"married"},  
{"name":"Elena Rodriguez","phone_number":"+34 912 345 678","gender":"female","location":"Madrid","occupation":"Graphic Designer","marital_status":"divorced"},  
{"name":"Hiroshi Tanaka","phone_number":"+81 90 1234 5678","gender":"male","location":"Tokyo","occupation":"Data Scientist","marital_status":"married"},  
{"name":"Fatima Al-Sayed","phone_number":"+971 50 123 4567","gender":"female","location":"Dubai","occupation":"Architect","marital_status":"single"},  
{"name":"Samuel Osei","phone_number":"020 456 7890","gender":"male","location":"Kumasi","occupation":"Pharmacist","marital_status":"married"},  
{"name":"Chloe Lefebvre","phone_number":"+33 6 12 34 56 78","gender":"female","location":"Paris","occupation":"Chef","marital_status":"single"},  
{"name":"Dmitry Ivanov","phone_number":"+7 900 123 45 67","gender":"male","location":"Moscow","occupation":"Accountant","marital_status":"married"},  
{"name":"Aisha Bello","phone_number":"08109876543","gender":"female","location":"Abuja","occupation":"Journalist","marital_status":"married"},  
{"name":"Liam O'Connor","phone_number":"+353 85 123 4567","gender":"male","location":"Dublin","occupation":"Teacher","marital_status":"single"},  
{"name":"Sofia Rossi","phone_number":"+39 340 123 4567","gender":"female","location":"Rome","occupation":"Lawyer","marital_status":"married"},  
{"name":"Chen Wei","phone_number":"+86 138 1234 5678","gender":"male","location":"Beijing","occupation":"Marketing Manager","marital_status":"single"},  
{"name":"Zainab Yusuf","phone_number":"07034567890","gender":"female","location":"Kano","occupation":"Doctor","marital_status":"married"},  
{"name":"Mateo Fernandez","phone_number":"+54 9 11 1234 5678","gender":"male","location":"Buenos Aires","occupation":"Pilot","marital_status":"single"},  
{"name":"Yasmine Haddad","phone_number":"+961 3 123 456","gender":"female","location":"Beirut","occupation":"Psychologist","marital_status":"divorced"},  
{"name":"Oluwaseun Ajayi","phone_number":"09022334455","gender":"male","location":"Ibadan","occupation":"Entrepreneur","marital_status":"married"},  
{"name":"Isabella Silva","phone_number":"+55 11 91234-5678","gender":"female","location":"São Paulo","occupation":"Nurse","marital_status":"single"},  
{"name":"Tariq Aziz","phone_number":"+92 300 1234567","gender":"male","location":"Lahore","occupation":"Banker","marital_status":"married"},  
{"name":"Ngozi Eze","phone_number":"08055667788","gender":"female","location":"Enugu","occupation":"Lecturer","marital_status":"widowed"},  
{"name":"Lucas Muller","phone_number":"+49 151 12345678","gender":"male","location":"Berlin","occupation":"Mechanical Engineer","marital_status":"single"},  
{"name":"Priya Sharma","phone_number":"+91 98123 45678","gender":"female","location":"Mumbai","occupation":"Fashion Designer","marital_status":"married"},  
{"name":"Jean-Baptiste Koffi","phone_number":"+225 07 12 34 56","gender":"male","location":"Abidjan","occupation":"Logistics Manager","marital_status":"single"},  
{"name":"Grace Wong","phone_number":"+852 9123 4567","gender":"female","location":"Hong Kong","occupation":"Financial Analyst","marital_status":"single"},  
{"name":"Bakari Juma","phone_number":"+255 712 345 678","gender":"male","location":"Dar es Salaam","occupation":"Tour Guide","marital_status":"married"},  
{"name":"Larissa Volkova","phone_number":"+380 50 123 4567","gender":"female","location":"Kyiv","occupation":"Translator","marital_status":"single"},  
{"name":"Babajide Sanwo","phone_number":"08023456789","gender":"male","location":"Port Harcourt","occupation":"Petroleum Engineer","marital_status":"married"},  
{"name":"Min-jun Kim","phone_number":"+82 10 1234 5678","gender":"male","location":"Seoul","occupation":"Game Developer","marital_status":"single"},  
{"name":"Sonia Gupta","phone_number":"+91 99123 45678","gender":"female","location":"Delhi","occupation":"HR Consultant","marital_status":"married"},  
{"name":"Kofi Boateng","phone_number":"+233 50 987 6543","gender":"male","location":"Cape Coast","occupation":"Fisherman","marital_status":"divorced"},  
{"name":"Valentina Moretti","phone_number":"+39 333 987 6543","gender":"female","location":"Milan","occupation":"Interior Designer","marital_status":"single"},  
{"name":"Ibrahim Diallo","phone_number":"+221 77 123 45 67","gender":"male","location":"Dakar","occupation":"Customer Support agent","marital_status":"married"},  
{"name":"Aditi Rao","phone_number":"+91 97123 45678","gender":"female","location":"Bangalore","occupation":"Content Writer","marital_status":"single"},  
{"name":"Uche Okoro","phone_number":"07061234567","gender":"male","location":"Owerri","occupation":"Real Estate Agent","marital_status":"married"},  
{"name":"Emma Johansson","phone_number":"+46 70 123 45 67","gender":"female","location":"Stockholm","occupation":"Photographer","marital_status":"single"},  
{"name":"Ahmed Mansour","phone_number":"+20 100 123 4567","gender":"male","location":"Cairo","occupation":"Civil Servant","marital_status":"married"},  
{"name":"Chioma Nnadi","phone_number":"08145678901","gender":"female","location":"Onitsha","occupation":"Trader","marital_status":"married"},  
{"name":"Carlos Gomez","phone_number":"+52 55 1234 5678","gender":"male","location":"Mexico City","occupation":"Musician","marital_status":"single"},  
{"name":"Aarav Patel","phone_number":"+91 96123 45678","gender":"male","location":"Ahmedabad","occupation":"Electrician","marital_status":"married"},  
{"name":"Sade Adu","phone_number":"09012345678","gender":"female","location":"Jos","occupation":"Farmer","marital_status":"widowed"},  
{"name":"Hans Schmidt","phone_number":"+43 664 1234567","gender":"male","location":"Vienna","occupation":"Carpenter","marital_status":"married"},  
{"name":"Noor Jahan","phone_number":"+880 17 1234 5678","gender":"female","location":"Dhaka","occupation":"NGO Worker","marital_status":"married"},  
{"name":"Tunde Bakare","phone_number":"08077889900","gender":"male","location":"Abeokuta","occupation":"Clergy","marital_status":"married"},  
{"name":"Camila Torres","phone_number":"+56 9 1234 5678","gender":"female","location":"Santiago","occupation":"Social Worker","marital_status":"single"},  
{"name":"Kenji Sato","phone_number":"+81 80 9876 5432","gender":"male","location":"Osaka","occupation":"Sales Executive","marital_status":"married"},  
{"name":"Bisi Akande","phone_number":"08133445566","gender":"female","location":"Akure","occupation":"Librarian","marital_status":"single"},  
{"name":"Musa Hassan","phone_number":"+254 722 123456","gender":"male","location":"Nairobi","occupation":"Uber Driver","marital_status":"married"},  
{"name":"Elena Fischer","phone_number":"+41 78 123 45 67","gender":"female","location":"Zurich","occupation":"Research Scientist","marital_status":"divorced"},  
{"name":"Chidi Anyanwu","phone_number":"07011223344","gender":"male","location":"Aba","occupation":"Tailor","marital_status":"married"},  
{"name":"Leila Vancu","phone_number":"+40 722 123 456","gender":"female","location":"Bucharest","occupation":"Web Developer","marital_status":"single"},  
{"name":"Yusuf Ali","phone_number":"+251 91 123 4567","gender":"male","location":"Addis Ababa","occupation":"Coffee Merchant","marital_status":"married"}  
]

## Analysis
A strong prompt is superior to a weak prompt because it reduces ambiguity and enforces structure. By clearly specifying the required output format (e.g., a JSON array), defining exact field names, and instructing how to handle missing data (use null), it ensures consistent, machine-readable results.

It also prevents unwanted conversational text or formatting, making the output directly usable in automated systems. In contrast, a weak prompt often produces inconsistent, incomplete, or improperly formatted responses that require manual cleanup and are unreliable for scaling or production use.


