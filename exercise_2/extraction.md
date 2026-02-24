# Exercise 2: Data Extraction Template
Objective: Isolate specific fields from raw text into JSON.

## Prompt for 50 set of unstructured data.

**Prompt Template:**
"Extract the following fields/entities from the provided text and return them strictly as a JSON array of objects.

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



