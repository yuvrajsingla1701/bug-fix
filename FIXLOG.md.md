# Fix log

One row per ticket, in ticket order. Every ticket gets a status, including the ones you do not change.

**Status values:** `Fixed` · `Duplicate of WEB-xxx` · `Won't fix` · `Works as intended`

For `Fixed`, link the commit (open the commit on GitHub and copy its address). For the other statuses, write the reason in the "Root cause" column and leave the commit empty.

|Ticket|Status|Root cause (why it happened)|Fix (file and what you changed)|How you checked|Commit|
|-|-|-|-|-|-|
|WEB-101||||||
|WEB-102||||||
|WEB-103||||||
|WEB-104||||||
|WEB-105||||||
|WEB-106|Fixed|A general CSS rule forced all status badges to green.|Updated css/style.css to let individual badge colours apply.|Checked the live homepage: Running green, Delayed amber, Cancelled red.|d1ee788f3ca0ff98858becc3082d54b79efe12cb|
|WEB-107|Fixed|Fixed image height of 260px distorted the photograph.|Changed height: 260px to height: auto in css/style.css.|Refreshed the Jetties page and visually checked the photograph.|0ba6035cdb4a6804f04c93f1919a396556989b18|
|WEB-108|Fixed|Lohapul section had the wrong ID (kaithi-ghat).|Changed the section ID to lohapul.|Clicked Lohapul in the jump menu and confirmed it navigates to the correct section.|8489f326c0a4604f4aac91f7d3eb3b5ea6da705e|
|WEB-109||||||
|WEB-110|Fixed|The format() function did not add leading zeros to single-digit hours and minutes.|Updated the format() function in js/next-ferry.js to use String().padStart(2, '0') for both hours and minutes.|Checked the live homepage and verified that next-ferry times display in HH:MM format, such as 05:30 and 09:00.|e025d72add6874e1cb2185fbf36193e41ab60e9d|
|WEB-111||||||
|WEB-112|Fixed|The <title> element in fares.html contained the placeholder text Untitled.|Changed the title to Fares \| Nadipaar Ferries.|Opened the live Fares page and confirmed the browser tab displays the correct title.|4666a298dd115d3909a95fe6b09d79e55d83a91c|
|WEB-113||||||
|WEB-114||||||
|WEB-115||||||
|WEB-116||||||

## Notes

* Bugs you found that were not in any ticket (optional): none 
* One thing you learned about the browser's developer tools: I learned how to use the Inspect Element tool to examine HTML elements and CSS styles and identify problems on a webpage.

