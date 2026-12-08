# Program: Google VRP

Vulnerability type: Sandbox Escape

Details
Dkscription. Whilst researching parameter behaviour in the product link of a large company, a ‘canarytoken’ was inserted in place of the large company’s name, whilst retaining the same parameters as the original link. The test link was opened in a smartphone browser and the mhtml file was downloaded immediately. As there was no app available to open the file, which was far too large, it was shared via a chat app belonging to another large company. Once rendered on the app’s screen, the file was tapped, and Android opened it via Chrome. However, it opened in offline mode due to a security barrier. The problem is that this barrier was bypassed simply by replacing ‘content’ with ‘http’. This revealed a sandbox escape and a breach of the boundary between apps with access to the public internet, as well as sharing with third-party websites.

Reproduces: 1- Extract the URL parameters: https://www.amazon.com.br/dp/B0HLMR3PBR?lv=shuf&hvlocphy=9236536&linkCode=df0&hvptwo=&psc=1&mcid=731c45b684d23726ae0420ddbc2613f4&hvnetw=g&hvadid=709964665127&language=pt_BR&hvpone=&hvlocint=&hvcampaign=21592551260&hvpos=&hvdev=m&hvdvcmdl=&hvocijid=14610777841464927420-B0HLMR3PBR-&hvqmt=&hvexpln=0&tag=googleshopp06-20&hvtargid=pla-2504552628188&hvrand=14610777841464927420&channelId=425&ref_=asc_df_B0HLMR3PBR&plpRedirect=mhFallback

2- Add the same parameters to a canarytoken. https://canarytokens.com/terms/traffic/images/5kznk69gaj2pyx0i66knqzohq/payments.js=shuf&hvlocphy=9236536&linkCode=df0&hvptwo=&psc=1&mcid=50bc4501e26533ef8da3db8918f25c21&hvnetw=g&hvadid=709972045106&language=pt_BR&hvpone=&hvlocint=&hvcampaign=21585877101&hvpos=&hvdev=m&hvdvcmdl=&hvocijid=6449270700463756079-B0D6LTDPYB-&hvqmt=&hvexpln=0&tag=googleshopp06-20&hvtargid=pla-2329140412518&hvrand=6449270700463756079&channelId=425&ref_=asc_df_B0D6LTDPYB&plpRedirect=mhFallback Click on the link or paste it into the Chrome or Lêmure browser. Whatever is displayed, download the mhtml file.

3- Share the mhtml file; even if the file name appears without an extension when downloaded, it doesn’t matter – share it on WhatsApp via Notepad or with a contact from a second account. When opening it in the app, tap the file so that Android automatically opens it in Chrome.

4- When the file opens in Chrome, click and copy the ‘content’ address: content://com.whatsapp.provider.media/item/23ac7b8a-0527-40f6-94ac-c9ef73c38413 Simply replace the beginning ‘content’ with ‘http’ and press Enter in the browser. The browser will open the link, automatically redirecting you to this site: https://ww19.provider.media/ or perhaps a random casino advertising site.

5- It is also possible to check: https://com.whatsapp.provider.media/item/d7d4169f-465e-4b00-8ffe-ca7af95bc92a Via WhereGoes and Termux, Sid and JWT leaks are detected.

Conclusion curl -v -L --max-redirs 5 --max-time 30
-D ~/com._headers.txt
-o ~/com._resposta.html
http://com.whatsapp.provider.media/item/d7d4169f-465e-4b00-8ffe-ca7af95bc92a

Observed session material, redacted for security:

set-cookie: sid=[REDACTED]; path=/; domain=.provider.media; expires=Fri, 17 Dec 2094 21:19:23 GMT; max-age=2147483647; HttpOnly
js=[REDACTED] (JWT, HS256, with aud, exp, iat, iss, jti, nbf, ts)
Body: window.location.replace('http://com.whatsapp.provider.media/item/d7d4169f-...?ch=1&js=[REDACTED]&sid=[REDACTED]')
I preserve the full original files, unredacted, with original SHA256 above, and will provide them via private channel on request. Full values withheld for security.

Mitigation:: Failure to resolve ContentProvider authority as public DNS, Monitor digital marketing campaign metrics and tracking.

Attack scenario
SEO session generation and authentication.

Report Analysis
Note: The feedback below was generated as part of an automated analysis of the submitted report. It is NOT part of the report that was submitted by the user.
 https://issuetracker.google.com/issues/591973592
 https://www.facebook.com/support/?item_id=122205629654841922
 https://www.facebook.com/support/?item_id=1323513594170144

Of course, I’ll describe the scenario and the victims, as well as the attacker. Attacker: The company that sells advertising to casinos and other businesses. Victims: Android users and WhatsApp users. Scenario: WhatsApp uses this name to indicate ‘this is mine, it’s internal’. But on the public internet, ‘provider.media’ belongs to a company that runs casino adverts and provides you with its own SID and JWT. The fact that I switched the content to HTTP proved this practice of invisible redirection. Finally, the attacker is hoping for complacency from WhatsApp and Android in dismissing this report and the one I submitted to Meta as ‘out of scope’. I have already tested Telegram and, in this regard, have demonstrated its superiority in terms of redirect security. I am awaiting a response to this report so that I can compare it with Apple’s approach and write a future post demonstrating the credibility of companies that do not permit this practice.