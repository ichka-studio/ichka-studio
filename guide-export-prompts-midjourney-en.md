# How I recovered 18,700 Midjourney prompts in 10 seconds

*By ICHKA Studio* · [Lire en français](guide-export-prompts-midjourney.md)

## Why I wanted my prompts back

Sometimes I remember an image I made months ago, but I can’t remember how I got that look. Was it the wording, the aspect ratio, or a particular combination of style references? I wanted a searchable copy of my prompts, with the original settings intact, so I could run those experiments again.

I couldn’t find an export button for my entire prompt history. I spent two hours trying alternatives before I found a method that worked for my account.

## What I tried first

- **Midjourney Archive Downloader** got stuck at zero. The Chrome extension relied on the old `legacy.midjourney.com` site.
- **The Python tool `soxofaan/midjourney-archiver`** had been archived by its author and was no longer maintained.
- **Reading the text on the page** gave me only a handful of prompts. Midjourney loads and removes items as you scroll. In my test, `document.querySelectorAll('span.relative').length` returned four.

## Export your history in two steps

First, the script collects your generation records in the current browser tab. Then you run `downloadMJ()` to save them. If a download fails, you can request the file again without fetching your history a second time.

> This method uses an internal interface that can change. [Midjourney prohibits unauthorized automation](https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines). Only use this script with Midjourney’s permission and on your own account. Keep your cookies, session headers and raw export private.

### 1. Find your user ID

1. Sign in to [Midjourney Alpha](https://alpha.midjourney.com/create).
2. Press **F12**, open **Network** and select **Fetch/XHR**. Reload the page and scroll through your creations.
3. Filter the requests by `imagine?user_id=`. Select a matching request and look under **Payload → Query String Parameters**, or check the request URL under **Headers**.
4. Copy only the value of `user_id`, between `user_id=` and the first `&`. A generation ID won’t work here.

### 2. Collect your records

Copy the script into a plain text editor. On **line 2**, replace `REPLACE_WITH_YOUR_USER_ID` with your ID. Keep the single quotes. Review the script before running it. Paste the entire block into the **Console** in the same Midjourney tab and press **Enter**.

```javascript
(async () => {
  const USER_ID = 'REPLACE_WITH_YOUR_USER_ID';
  if (!USER_ID.trim() || USER_ID.startsWith('REPLACE')) {
    throw Error('Enter your user ID between the quotes on line 2.');
  }
  if (location.origin !== 'https://alpha.midjourney.com') {
    throw Error('Sign in at alpha.midjourney.com.');
  }
  if (window.ichkaEnCours) throw Error('An export is already running.');
  window.ichkaEnCours = true;
  try {
    const allJobs = [];
    let cursor = null;
    window.mjJobs = allJobs;
    window.downloadMJ = () => console.warn('Export incomplete. Wait for it to finish or check for errors.');

    for (let page = 1; ; page++) {
      const url = `https://alpha.midjourney.com/api/imagine?user_id=${encodeURIComponent(USER_ID.trim())}&page_size=10000${cursor ? `&cursor=${encodeURIComponent(cursor)}` : ''}`;
      const response = await fetch(url, {
        headers: {
          "accept": "*/*",
          "content-type": "application/json",
          "x-csrf-protection": "1"
        },
        method: "GET",
        credentials: "include"
      });
      if (!response.ok) throw Error(`HTTP error ${response.status}`);
      const data = await response.json();
      const jobs = data.data;
      if (!Array.isArray(jobs) || (!jobs.length && data.cursor)) {
        throw Error('Unexpected response.');
      }
      allJobs.push(...jobs);
      console.log(`Page ${page} → ${jobs.length} jobs (total: ${allJobs.length})`);
      if (!data.cursor) break;
      if (page >= 20 || cursor === data.cursor) throw Error('Stopped before reaching the last page.');
      cursor = data.cursor;
      await new Promise(r => setTimeout(r, 500));
    }
    if (!allJobs.length) throw Error('No jobs found.');

    const dateString = new Date().toISOString().split('T')[0];
    const downloadFile = (content, filename, type) => {
      const blob = new Blob([content], {type});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 60000);
    };
    window.downloadMJ = (format = 'both') => {
      if (!['both', 'json', 'txt'].includes(format)) {
        return console.error("Use downloadMJ(), downloadMJ('json') or downloadMJ('txt').");
      }
      if (format !== 'txt') {
        downloadFile(JSON.stringify(allJobs, null, 2),
          `midjourney_FULL_${dateString}.json`, 'application/json');
      }
      const saveText = () => {
        const txtContent = allJobs.map((job, i) => {
          const prompt = job.full_command || '(prompt unavailable)';
          const date = job.enqueue_time || '';
          return `[${i + 1}] ${date}\n${prompt}`;
        }).join('\n\n---\n\n');
        downloadFile(txtContent, `midjourney_PROMPTS_${dateString}.txt`, 'text/plain;charset=utf-8');
      };
      if (format === 'both') setTimeout(saveText, 1000);
      if (format === 'txt') saveText();
      console.log('Download requested. Check your browser downloads.');
    };
    console.log(`✅ ${allJobs.length} jobs retrieved and stored in window.mjJobs`);
    console.log('To download, run downloadMJ()');
  } catch (error) {
    console.error('Export incomplete. No complete file is available.', error);
  } finally {
    window.ichkaEnCours = false;
  }
})();
```

### 3. Download both files

Wait for **“To download, run downloadMJ()”**. Keep the tab open and don’t refresh it. Enter the following command in the console and press **Enter**.

```javascript
downloadMJ()
```

Press **Ctrl + J** to check your downloads. The JSON file contains the generation records. The TXT file lists the prompts with their dates. Neither file includes the images themselves.

| Missing file | Run in the same tab |
| --- | --- |
| TXT only | `downloadMJ('txt')` |
| JSON only | `downloadMJ('json')` |
| Both | `downloadMJ()` |

The script requests up to 10,000 records per page and waits half a second between requests. If a request fails or more pages remain after 20 requests, it reports an incomplete export. Refreshing or closing the tab clears the records held in memory.

## What’s in the JSON file?

Each generation record can include the following fields.

| Field | What it tells you |
| --- | --- |
| `full_command` | The original prompt and parameters such as `--ar`, `--chaos`, `--stylize`, `--v` and `--profile` |
| `enqueue_time` | When you submitted the prompt |
| `id`, `job_type`, `batch_size` | Which generation it was, its type and the number of results |
| `width`, `height` | Image dimensions |
| `rating`, `published`, `shown` | Rating and visibility information |
| `user_hash`, `template`, `personalization_codes` | Account, template and personalization details |

## My results

I recovered **18,700 prompts in about 10 seconds**. Your timing will depend on the size of your history and how quickly the service responds.

I use the TXT file to find a phrase I remember. When I want to revisit a series, the JSON records let me compare the settings I changed from one generation to the next.

---

Follow **ICHKA Studio** for more hands-on guides to image generation and creative workflows.

