# Scrolling each platform

Search addresses below use South African examples. Swap in phrases from `references/solupair.md`. Order of work: Facebook, X, TikTok, YouTube, Instagram.

Read-only, one tab, a pause of a couple of seconds after each page loads. Never click Like, Follow, Reply, Share, Save, Message or anything that sends, and never type in a comment box. Clicking a "comments" count or a "Comments" tab to open the comments is fine.

The scripts below just read the page (run them with the browser's JavaScript tool). Sites change their layouts, so if a script returns nothing, take a screenshot and read the page text instead (`get_page_text`, or scroll and read). Some browser tools hide links that contain `?` and show `[BLOCKED: ...]` instead; that's why the scripts return ids, so you can build the link yourself.

## TikTok

- **Search:** `https://www.tiktok.com/search?q=need%20a%20website%20south%20africa`
- **List the videos:**
  ```js
  [...new Set([...document.querySelectorAll('a[href*="/video/"]')].map(a => a.href))].slice(0, 15)
  ```
- **Open one** (its URL), then click the **Comments** tab in the right-hand panel if it's showing "You may like". Scroll inside the comment list 2 or 3 times to load more.
- **Read the comments:**
  ```js
  [...document.querySelectorAll('[data-e2e="comment-level-1"]')].map(t => {
    let c = t; for (let i = 0; i < 8 && c && !c.querySelector('[data-e2e="comment-username-1"]'); i++) c = c.parentElement;
    const u = c && c.querySelector('[data-e2e="comment-username-1"]');
    const a = u && (u.closest('a') || u.querySelector('a'));
    return {name: u ? u.innerText : '', profile: a ? a.href : '', text: t.innerText};
  })
  ```
- **Link for the list:** the video URL. Profile: `https://www.tiktok.com/@handle`.

## YouTube

- **Search:** `https://www.youtube.com/results?search_query=website+for+small+business+south+africa`
- **List the videos:**
  ```js
  [...document.querySelectorAll('a#video-title')].slice(0, 12).map(a => ({id: new URL(a.href).searchParams.get('v'), title: a.title}))
  ```
- **Open one** at `https://www.youtube.com/watch?v=ID`, pause it, and scroll down about 10 times so the comments load (scroll again for more).
- **Read the comments:**
  ```js
  document.querySelector('video')?.pause();
  [...document.querySelectorAll('ytd-comment-thread-renderer')].map(t => {
    const a = t.querySelector('#author-text'), c = t.querySelector('#content-text'), p = t.querySelector('#published-time-text a');
    let lc = ''; try { lc = new URL(p.href).searchParams.get('lc') || ''; } catch (e) {}
    return {name: a ? a.innerText.trim() : '', channel: a ? a.getAttribute('href') : '', comment_id: lc, when: p ? p.innerText : '', text: c ? c.innerText : ''};
  })
  ```
- **Link for the list:** `https://www.youtube.com/watch?v=ID&lc=COMMENT_ID` goes straight to their comment. Profile: `https://www.youtube.com` + the `channel` path (like `/@name`).

## Instagram

- **Search:** `https://www.instagram.com/explore/search/keyword/?q=whatsapp%20business%20south%20africa` (needs the user to be logged in to Instagram in that browser).
- **List the posts:**
  ```js
  [...new Set([...document.querySelectorAll('a[href*="/p/"], a[href*="/reel/"]')].map(a => a.href))].slice(0, 15)
  ```
- **Open one** (its URL) and read the page text: the caption comes first, then each comment as the username, how long ago, the comment, and "Reply". Scroll the comments to load more.
- **Link for the list:** the post URL. Profile: `https://www.instagram.com/username/`.

## Facebook

- **Search:** `https://www.facebook.com/search/posts?q=any%20recs%20web%20developer` (posts) or `https://www.facebook.com/search/videos?q=...` (videos). Needs the user to be logged in to Facebook in that browser. Only use posts that are public or in public groups; skip private groups.
- **Public groups are the best place on Facebook, and in South Africa the best place anywhere:** people there ask "any recs?" for suppliers in their own words. Before opening a post, open the group's **About** and read its rules; if they ban promotion or suppliers, note that for the message. Search `https://www.facebook.com/search/groups?q=johannesburg%20small%20business`, open a group marked **Public**, scroll its feed, and open posts that are questions or complaints. Each post's own address (`/groups/.../posts/NUMBER/`) is the link for the list.
- **Open the comments:** find the post's comment count button (for example "Comment on [name]'s post, 153 comments") and click it. A box opens with the comments. They start on "Most relevant", which can hide most of them: click that and choose "All comments".
- **Read the comments:**
  ```js
  const box = document.querySelector('[role="dialog"]') || document;
  [...box.querySelectorAll('[role="article"]')].map(a => {
    const link = a.querySelector('a[href*="facebook.com/"]');
    return {text: a.innerText.replace(/\s+/g, ' ').trim(), profile: link ? link.href.split('?')[0] : ''};
  })
  ```
  Each one reads like "Name · 3w · comment text Reply": the name is before the first "·", the comment is after the time, and "Reply" is the button, not part of what they wrote.
- **Link for the list:** the post's address from the browser's address bar once the post is open (or its "time ago" link). Close the box with Escape when you're done.

## X (Twitter)

- **Search (newest):** `https://x.com/search?q=%22any%20recs%22%20website%20south%20africa&f=live` (needs the user to be logged in to X in that browser). Try quoted phrases from `references/solupair.md`, and add `lang:en` or a city.
- **Read the results:**
  ```js
  [...document.querySelectorAll('article[data-testid="tweet"]')].slice(0, 25).map(a => {
    const t = a.querySelector('[data-testid="tweetText"]');
    const un = a.querySelector('[data-testid="User-Name"]');
    const link = [...a.querySelectorAll('a[href*="/status/"]')].find(x => x.querySelector('time'));
    const prof = un && un.querySelector('a');
    return {name: un ? un.innerText.replace(/\s+/g, ' ') : '', profile: prof ? prof.href : '', post: link ? link.href.split('?')[0] : '', when: link ? link.innerText : '', text: t ? t.innerText : ''};
  })
  ```
- Open a promising post to read its replies (scroll twice). The poster is the lead; people replying "DM me" are usually sellers, skip them.
- **Link for the list:** the post's address (`.../status/ID`). Profile: `https://x.com/handle`.

## Reddit

Reddit blocks Claude's tools (web search, page reading and Claude in Chrome), so skip it and don't try other ways in.
