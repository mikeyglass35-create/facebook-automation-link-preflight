# Facebook Automation Link Preflight

![Two route cards mark the same endpoint beside the words Facebook Automation Link Preflight.](facebook-link-preflight-cover.jpg)

Check a Facebook link post before it reaches your publishing queue. **Facebook Automation Link Preflight** is a free browser tool from SMTasker that compares an approved destination with the link in your draft. It catches changed domains, paths, page parameters, section links and mismatched UTM tags. This guide takes you from deciding which page to share through checking the live Facebook post.

[Run the example](#run-the-example) · [Use the pre-publish checklist](#facebook-post-publishing-checklist) · [Explore SMTasker’s Facebook automation features](https://smtasker.com/facebook-automation/)

## What goes wrong in a link post

A Facebook post can have approved copy and a good photo while the link points to the wrong place. Imagine a small print studio promoting a weekend workshop at its north location. The caption asks readers to register, but the draft link opens the studio’s general events page. A different mistake sends people to the right workshop while putting its clicks into the previous campaign in analytics. Both drafts may look ready on a calendar because the URL is easy to skim.

Start with an independently approved destination. Ask the person responsible for the page to confirm the public address, the location or product variant, and the section where readers should land. Then copy the URL from the draft field your publisher will actually use. Comparing two copies of the draft proves very little. Using a destination recorded independently gives the reviewer something to check against.

## Run the example

1. Choose **Code → Download ZIP** on GitHub and extract the folder. Open **link-preflight.html** in a current desktop browser. It runs locally and needs no install or login.
2. Select **Load example**. A fictional print studio has approved the north workshop’s registration section. The draft uses the right destination, source and medium, but its campaign still says `winter_open_day`.
3. In **Draft post URL**, replace `utm_campaign=winter_open_day` with `utm_campaign=winter_workshop`. Run the check again. Leave the other values and the registration section in place.
4. Choose **Download handoff** once the local checks pass. The plain-text file contains the two URLs, the expected tags and a reminder to open the live page and inspect the preview. It records that the review started from fictional data.

![The offline reviewer shows matching destinations and flags winter_open_day because the expected campaign is winter_workshop.](example-link-review.jpg)

The sample uses `example.org` to demonstrate the checks. For a real post, reset the tool and enter your own public links. Run the review again whenever the editor changes either URL or any expected campaign value. The download stays disabled after an edit until the latest version passes.

## Use your own destination and tags

Enter the approved HTTPS address in the first field. Keep parameters that select what a reader sees. For example, `location=north` can choose the right event list, and `#registration` can take a reader straight to the booking section. In the second field, paste the exact URL from the draft, including tags already approved by your team.

Enter the expected values for source, medium and campaign. The example uses `facebook` as source, `organic_social` as medium and `winter_workshop` as campaign. These are sample names. If your reporting convention uses `fb` or `social`, enter those exact values instead. Use a single written naming convention across the team so changing editors does not split a campaign in the reports. [Google Analytics guide to campaign URLs](https://support.google.com/analytics/answer/10917952?hl=en)

| What the reviewer checks | What to do when it flags an issue |
| --- | --- |
| Both URLs use HTTPS and have no embedded credentials | Paste the full public address from your approved record or draft. |
| Host, port and path match | Check for a staging host, a different language path or a copied link from another brand. |
| Non-UTM query keys and values match | Restore parameters that control details such as location or product variant. Keys can move. Repeated values for one key must stay in the same order. |
| The section link matches | Restore the intended anchor or update the approved address deliberately. |
| UTM keys are lowercase, unique and nonempty | Replace repeated, blank or mixed-case tracking keys. |
| Source, medium and campaign match the expected values | Fix the draft or confirm that the campaign brief has changed. Tag values are case-sensitive. |

Use the approved address as a source of truth when resolving differences. If the web team confirms that an address has changed, record the new destination and review the new draft together. Fixing a mismatch by copying the draft into both fields removes the independent check.

## Facebook post publishing checklist

### Confirm that the page delivers the promise

Open the exact draft URL on a phone, ideally in a signed-out browser session. Read the caption and then follow the link as a reader would. For an event post, check that the location, date, time and registration form match the caption. For a product announcement, check that the page shows the promised item or option. If the link lands on a generic listing, ask whether the reader can find the specific item without guessing.

Watch the final address after any redirects. A short link may resolve differently from the value visible in the draft, and a redirect may drop campaign tags. Use the approved final address as your comparison target if both are under your control. If a team uses a shortener by design, record both addresses and test the short link manually on the device your audience is likely to use.

### Inspect the Facebook link preview

Paste the draft URL into the Facebook composer and look at the preview before scheduling it. Check the image crop, headline, description and visible domain. A correct address can still show an old campaign image or a headline borrowed from the wrong page. When the publisher controls the destination, Meta’s Sharing Debugger can help inspect the page’s Open Graph data. Follow up by checking the preview in the actual composer. [Meta Sharing Debugger](https://developers.facebook.com/tools/debug/)

Prepare the caption so it makes sense if the preview image crops tightly or loads slowly. Keep the date, location and action in text where readers can find them. Avoid using the same phrase for two different actions in a single link post. If the main action is to book, make it easy to identify the booking step after opening the link.

### Check the account, timing and handoff

The editor and publisher should agree on the Facebook account, the exact approved copy, which asset accompanies it and when it should go out. Include the time zone with the publishing window. If two accounts are sharing similar announcements, give each row a clear owner and location so the right draft reaches the right audience.

Use the downloaded handoff as a link record alongside your content calendar. Keep the caption, media and account information in your existing approval record. If the link changes after approval, regenerate the handoff and have the reviewer inspect the new preview. At publication, compare the live post with the approved version, open its link, and record the Facebook permalink in the calendar. If the link is wrong, correct the live post through your normal editorial process and note what changed.

## How this fits into Facebook automation

Keep the link check with content preparation. After the post is approved, use your publishing workflow to select the right Facebook account, add the approved material and set its schedule. SMTasker documents a Publish workflow that uses prepared material and runs supported publishing actions in the Facebook app on a connected Android device. The public feature page explains setup, active times and activity logs. Begin with one prepared post and inspect the result in Facebook before repeating the workflow with a larger batch. [SMTasker Facebook automation features](https://smtasker.com/facebook-automation/) · [Facebook post automation guide](https://smtasker.com/facebook-automation/facebook-post-automation/)

The browser tool checks the strings you enter and creates a local text handoff. Your editor verifies the destination, approves the copy and preview, and decides when the post should go live. Your publisher then works through its own interface.

## Common questions

### Why compare the whole address if the domain is right?

Different paths on the same site can take readers to a different product, date, location or language. Query parameters can change displayed content and a fragment can choose a section. A host-level check alone would miss all of those differences. Open the link as a final check because even matching URLs can lead to different experiences for signed-in and signed-out readers.

### Do I need the example’s UTM values?

Use the values in your reporting plan. The reviewer expects source, medium and campaign because together they describe where the visit came from, what type of placement it was and which initiative it belongs to. Optional values like `utm_content` are useful when two creative variants share a campaign. The tool checks their format, while you decide what they should say. Confirm analytics tagging in your own reporting setup.

### Can this check that a URL works or render the Facebook preview?

The tool reads the URLs locally, so it cannot tell you whether the site is online, whether a redirect works or whether Facebook has refreshed its preview. Open the final URL and let the composer render the real card. The local comparison can also flag two URLs that your server treats as equivalent, such as a path with and without a trailing slash. If you intend to use an equivalent address, approve the exact form you will publish and re-run the check.

### What should I keep out of the review?

Use public links. Keep login tokens, private review links and customer identifiers out of the draft and the exported handoff. Reopen or reset the tool for a new check. The tool keeps inputs in the open page and downloads a text file on request.
