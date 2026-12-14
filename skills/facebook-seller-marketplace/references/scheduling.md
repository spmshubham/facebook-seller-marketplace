# Scheduled checking

Ask the seller how often, and quiet hours. Then create a scheduled task with the session's scheduling tool, in the seller's time zone. It must require their computer, since it uses their signed-in browser. Tell them that runs need that computer on, the browser open and Facebook signed in. With no scheduling tool, say so and offer to run on request.

Check for an existing task for this first, to avoid two runs replying to the same buyers.

Task prompt to fill in (each run starts with no memory, so it must stand alone):

```
Run the facebook-seller-marketplace skill: one buyer follow-up pass.
Tracker dashboard: [URL].
On [date] I approved these without asking me each time: replies to buyer questions covered by the listing or saved answers, availability replies, and asking buyers for a pickup time within my windows. Ask me before anything else, including publishing, price changes outside the approved steps, confirming a deal and sharing contact details or my address.
Reply only where the buyer spoke last. Record activity in the tracker.
If Facebook shows a warning, restriction or CAPTCHA, stop and tell me.
End with: replies sent, hottest buyers, questions for me, deals to approve. If nothing needs me, say so in one line.
```

Do not put prices, items or contact details in the prompt; the tracker holds them and stays current.

Widen the interval or pause when no buyer has written for a few days. Pause when everything is sold, and say so.
