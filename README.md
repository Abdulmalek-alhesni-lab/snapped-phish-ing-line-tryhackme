TryHackMe | Snapped Phish-ing Line — Walkthrough
<img width="907" height="161" alt="image" src="https://github.com/user-attachments/assets/f165eb26-bf34-4d88-a951-605de6ef8803" />

An Ordinary Midsummer Day…

As an IT department personnel of SwiftSpend Financial, one of your responsibilities is to support your fellow employees with their technical concerns. While everything seemed ordinary and mundane, this gradually changed when several employees from various departments started reporting an unusual email they had received. Unfortunately, some had already submitted their credentials and could no longer log in.

Join at 30% off

You now proceeded to investigate what is going on by:

Analysing the email samples provided by your colleagues.

Analysing the phishing URL(s) by browsing it using Firefox.

Retrieving the phishing kit used by the adversary.

Using CTI-related tooling to gather more information about the adversary.

Analysing the phishing kit to gather more information about the adversary.

Task 1: Email Analysis

Question 1: Who is the individual who received an email attachment containing a PDF?

<img width="1100" height="818" alt="image" src="https://github.com/user-attachments/assets/f5bdb65c-cfb4-49e8-8669-fdc638a89ab0" />

After gaining access to the machine, we can see that we have 5 different emails on the phish_emails directory and we only have CyberChef and Thunderbird available on this host if not counting grep and other binary.

<img width="878" height="82" alt="image" src="https://github.com/user-attachments/assets/312d46d8-ad2b-46de-8ac5-4bdeaf1a4ee1" />

We can open each email with Thunderbird to find if any of these emails came with pdf attachment but we can also use grep ".pdf" ./phish_emails/* to find the name of an attachment and the file that contains it from the command line and as we can see on the image above that we only have 1 email with pdf attachment.

<img width="1100" height="808" alt="image" src="https://github.com/user-attachments/assets/14497def-1faf-4dc3-be00-680e90a8824f" />

Now we can open this email with Thunderbird to find out the sender and receiver of this email.

Answer: William McClean

Question 2: What email address was used by the adversary to send the phishing emails?

Answer: Accounts.Payable@groupmarketingonline.icu

Question 3: What is the redirection URL to the phishing page for the individual Zoe Duncan? (defanged format)

<img width="1100" height="801" alt="image" src="https://github.com/user-attachments/assets/4a84aaa5-dfa3-49e5-8c76-32eabd7cbb2b" />

There is only 1 email sent to Zoe Duncan so we can open it with Thunderbird and we can see that there is 1 html attachment from this email and beside that we can also see that the sender of this email matches the one we found with pdf attachment earlier, now we can save this attachment with “Save” button.

<img width="878" height="348" alt="image" src="https://github.com/user-attachments/assets/67a59439-d095-4974-940a-5ebed1fa05ec" />

Upon inspecting this HTML file, we can see that it designed to redirect user to phishing site with on the kennaroads.buzz domain

<img width="1100" height="244" alt="image" src="https://github.com/user-attachments/assets/aea2d3ec-73c2-402c-8f13-0e3c30a4ea48" />

We can use CyberChef to quickly defang this url and submit as an answer of this question.

Answer:

hxxp[://]kennaroads[.]buzz/data/Update365/office365/40e7baa2f826a57fcf04e5202526f8bd/?email=zoe[.]duncan@swiftspend[.]finance&error

Task 2: Phishing Kit Analysis

Question 4: What is the URL to the .zip archive of the phishing kit? (defanged format)

<img width="760" height="251" alt="image" src="https://github.com/user-attachments/assets/c150a2de-071a-40fc-9f12-cd8fd03756cf" />

Upon inspecting hosts file for dns resolver, we can see that this domain was already mapped with an IP address but this is not localhost email so this phishing site is running on the other system within this network.

<img width="821" height="168" alt="image" src="https://github.com/user-attachments/assets/4f70837e-7fe8-4569-ba4c-841296360d13" />

We can confirm with ip a | grep 172 that our investigation machine does not have the same IP address that mapped to phishing site domain.

<img width="1081" height="796" alt="image" src="https://github.com/user-attachments/assets/33acc0ea-3a33-4bba-942a-35d2f1174793" />

Upon accessing this domain without any appending path, we can see that this is just a wordpress website.

<img width="716" height="418" alt="image" src="https://github.com/user-attachments/assets/02e4031b-eefa-45e3-b709-a0045e778f43" />


But if we removed the appending URL that was designed to trick specific user (to http://kennaroads.buzz/data/Update365) then we can see that this server is also hosting some files.

<img width="700" height="368" alt="image" src="https://github.com/user-attachments/assets/5b484013-135d-4c9e-960a-f55e391ca189" />


Go back a little bit to /data when we can see that there is a phishing kit leak on this website so we can download it to analyze later.

<img width="1043" height="242" alt="image" src="https://github.com/user-attachments/assets/d13ec7ae-b3ef-4639-98d0-712f721b83f7" />

Using CyberChef to defang the url real quick.

Answer:

hxxp[://]kennaroads[.]buzz/data/Update365[.]zip

Question 5: What is the SHA256 hash of the phishing kit archive?

<img width="887" height="97" alt="image" src="https://github.com/user-attachments/assets/3770adb8-c741-49bd-9ee7-970a2b9860ea" />

Generate SHA256 hash with sha256sum

Answer:

ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686

Question 6: When was the phishing kit archive first submitted? (format: YYYY-MM-DD HH:MM:SS UTC)

<img width="1100" height="573" alt="image" src="https://github.com/user-attachments/assets/a1c4ce40-2fd3-4042-8d4c-4049cb1e42c0" />

Now we can use the hash that we got to submit it to VirusTotal which confirm that this is indeed a phishing kit

<img width="575" height="199" alt="image" src="https://github.com/user-attachments/assets/318bc13f-fd90-4af0-93f2-871098e93dc5" />

Go to History section under Details tab, then we can see that first submission of this phishing kit to VirusTotal.

Answer: 2020-04-08 21:55:50 UTC

Question 7: When was the SSL certificate the phishing domain used to host the phishing kit archive first logged? (format: YYYY-MM-DD)

<img width="540" height="162" alt="image" src="https://github.com/user-attachments/assets/2581db2f-e52b-4661-9c1d-42c921855f37" />

I did not see any certificate on the website so I checked the hint which reveal that its no longer there so we just submit provided answer to this question.

Answer: 2020-06-25

Question 8: What was the email address of the user who submitted their password twice?

<img width="1086" height="769" alt="image" src="https://github.com/user-attachments/assets/4fcc60d8-9d32-4a5f-b800-0be15fb6d25b" />

Go back to /data/Update365 then we can see that log.txt contains information of the victim that fell for the phishing.

<img width="879" height="164" alt="image" src="https://github.com/user-attachments/assets/6f78d3d1-20e5-43ca-80a2-05f3c342ca51" />


Use wget to download file and grep -i Email log.txt | sort | uniq -c to find out which email was submitted the phishing form twice which reveals Michael Ascot email with the number 2 as shown in the image above.

<img width="803" height="390" alt="image" src="https://github.com/user-attachments/assets/be183a7f-c1d2-4446-97a7-3ea88d1be478" />

We can see grep -i Email log.txt -A 1 to see password of each victim which reveals that the same user submitted to same password to phishing form.

Answer: michael.ascot@swiftspend.finance

Question 9: What was the email address used by the adversary to collect compromised credentials?

<img width="763" height="491" alt="image" src="https://github.com/user-attachments/assets/3320179b-a49f-4c5d-9a12-89dc82229601" />

Lets unzip the phishing kit and find out which file responsible for sending information to the adversary.

<img width="704" height="744" alt="image" src="https://github.com/user-attachments/assets/78582924-09b4-4bba-b563-c38ad219f113" />

Which I found the Update365/office365/Validation/submit.php is the one responsible for submit button which will send email to m3npat@yandex.com

Answer: m3npat@yandex.com

Question 10: The adversary used other email addresses in the obtained phishing kit. What is the email address that ends in “@gmail.com”?

<img width="880" height="205" alt="image" src="https://github.com/user-attachments/assets/89eb3c99-0f10-44f3-a69c-91cb9021693d" />

For a quick search, we can utilized grep to find for gmail.com domain which reveals the same email across 3 different files and this email is assigned to $to variable.

<img width="888" height="625" alt="image" src="https://github.com/user-attachments/assets/99d0797f-50ae-44fc-804a-ccca18cfa44f" />

We can see that this phishing kit also send email to this email address as well so this might be the initial email used to get the phishing kit from other adversary before changing it to yandex.

Answer: jamestanner2299@gmail.com

Task 3: Hidden Flag

Question 11: What is the hidden flag?

<img width="1044" height="303" alt="image" src="https://github.com/user-attachments/assets/196849cf-5bb5-4c03-8839-f1306f7c9f0b" />

I tried to access /data/update365/office365 which the autogenerated endpoint will be redirect us to so we will need to get the exact filename.

<img width="933" height="377" alt="image" src="https://github.com/user-attachments/assets/5121a326-830a-4b5c-aa6c-e4113d09be8f" />

Since there is no directory fuzzing tool such as gobuster, dirb, dirsearch and ffuf then I started my guess with flag.txt which reveals that flag.txt is really hosting on this server and the flag is encoded with base64 and reverse.

Answer:

THM{pL4y_w1Th_tH3_URL}

<img width="1100" height="581" alt="image" src="https://github.com/user-attachments/assets/f5cbf44b-7631-44e0-9732-e80f817260a4" />

And now we are done!

# Attribution
A huge credit to Chicken0248 for creating the original documentation featured in this repository!
I have completed this learning path myself and am sharing these materials here as evidence
of my course completion and to track my personal learning journey.
Thanks for reading 
