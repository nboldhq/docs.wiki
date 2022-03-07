## Best practices for using links
Except for external links (links pointing to another website), all links should be relative (namely without `https://docs...`), and end without an extension (neither `.md` nor `.html`). For instance:
```
[Install the app](/quickstart/install-the-app)
```

## How to check for broken links

After every update, a report is generated (expect a 5 min delay) with all the broken links from the Docs website.  
To access this report, open the [Docs Issues](https://github.com/nboldhq/docs/issues). You'll see a pinned issue entitled "Website broken links report" that contains the latest version of the report.

![image](https://user-images.githubusercontent.com/1385518/156957966-9c75dfbb-3e5d-4bfd-80c9-d9e78564acb2.png)

How to read this report:
- This report contains one line per analyzed page, that starts with `Getting links from: URL`.  
- If a link inside this page is broken, a specific line (one per link) indicates the broken URL: `├─BROKEN─ URL`

![image](https://user-images.githubusercontent.com/1385518/156958629-f61296a7-1667-4886-ba2b-1612c29e93e2.png)
