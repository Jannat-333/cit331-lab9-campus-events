## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? ...

Removing index 1 from [0, 1, 2] leaves keys 0 and 2 untouched, so the array stops being a clean 0, 1, 2... list.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? ...

array_filter() keeps each surviving item's original key—wrap it in array_values(array_filter($arr, $fn)) to reindex from 0.

3. What is the PHP equivalent of JavaScript's map, filter and reduce? ...

JavaScript's map, filter, and reduce map to array_map($fn, $arr), array_filter($arr, $fn), and array_reduce($arr, $fn, $initial) (watch the flipped argument order on array_map).

4. What does usort need as its second argument, and what does <=> return? ...

usort() takes a comparison callback fn($a, $b) => ..., and the spaceship operator $a <=> $b returns -1 if smaller, 0 if equal, or 1 if larger.

5. Why is an array of records the same shape as JSON? ...

An indexed list of associative arrays mirrors a JSON array of objects ([{...}, {...}]), so json_encode() converts it straight over without reshaping.



## Task 2: storage
1. What does LOCK_EX do and why does a web application need it? ...

When many people use a website together, LOCK_EX makes the second person wait until the first save finishes, so the file stays safe.

2. What does loadEvents return when the file is damaged? Why not let the error show? ...

When the file is broken, loadEvents() normally gives back an empty list []. We hide the error so the website keeps working and visitors do not see ugly error text or server file paths.

3. Why is the data folder blocked with .htaccess? ...

.htaccess stops people from opening the data folder directly in the browser, so nobody can download our raw saved files.

4. What did the test page print for each row? ...

Step	Result
Events before - 6
Next id - 7
Saved with a temporary event - yes
Events while the temporary one exists - 7
findEvent(7) found it - yes
Restored the original list - yes
Events after restoring - 6

5. What would happen to the data if two visitors saved at the same instant without a lock? ...

If two people save at the same second without a lock, their data mixes up—either one save wipes out the other, or the JSON file gets broken.


## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |
 
1. What does use ($category, $when, $q, $today) do in the filter function? 

It gives these outside variables to the function. Without use, the function cannot see them.

2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?

The format is year-month-day, and month and day always have 2 digits. So the order of text is same as order of dates.

3. Why are the flash messages looked up in an array instead of printed?

So only our own messages can show. If we print $_GET["msg"] directly, a person can put a script in the URL and it will run in the browser. This is XSS attack.

4. Which array functions calculate the statistics?

count(), array_filter(), array_column(), array_sum() and array_count_values().

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?

Post-Redirect-Get means after submitting a form, the server redirects the user to another page. It prevents the same form from being submitted again when the user refreshes the page, avoiding duplicate events.

2. Which function validated the seats? What does it return for "ten"?

The filter_var() function validates the seats. For "ten", it returns false because it is not a whole number.

3. How is the date validated (two checks)?

First, DateTimeImmutable::createFromFormat() checks whether the date is real and in the correct YYYY-MM-DD format. Second, it checks that the date is not in the past.

4. What was the message when I changed the category value in DevTools?

The message was: "Choose a category from the list."

5. Where should text be escaped: when it is saved or when it is printed? Why?

Text should be escaped when it is printed, not when it is saved. This keeps the original data unchanged and prevents harmful HTML or JavaScript from running on the page.

## Step 5.5: Status codes
Address	Status	What the page shows
events.php	200	Events list opens successfully.
delete.php (typed in address bar)	405	Method Not Allowed. It says to use the Delete button.
nonexistent.php	404	Page not found.
data/events.json	403	Access forbidden. The file cannot be opened directly.
export.php	200	CSV file downloads.
Task 5: delete and export
1. Why must delete use POST?

Delete must use POST because it changes data. GET requests can be opened accidentally by browsers or crawlers. POST makes accidental deletion less likely.

2. What do the two headers in export.php do?
- Content-Type tells the browser that the file is CSV.
- Content-Disposition tells the browser to download the file with a filename.
3. Why does delete.php use basename() before unlink()?

basename() removes directory paths from the filename. It prevents users from trying to delete files outside the uploads folder.

4. What does fputcsv do for a value that contains a comma?

fputcsv() puts the value in the correct CSV format, using quotes when needed. This keeps the comma inside one cell instead of separating it into two columns.


## Task 6: Upload
Test	Result
Normal PNG	Upload successful. Thumbnail appears in the events list, and the file has a random name in the uploads folder.
File over 1 MB	Upload rejected with a size error. No event is saved.
fake.jpg (really text)	Upload rejected because the file is not a real image.
shell.png (really PHP)	Upload rejected because the file is not a valid image.
Delete event with poster	Event is deleted and its poster file disappears from the uploads folder.
These are the expected results. After testing, change any result that does not match what happened on your computer.
Questions and Answers
1. Why is the real type checked with finfo and not with the file name or the browser's type?

Because the file name and browser type can be changed easily. finfo checks the actual content of the file to identify its real type.

2. Why does the file get a random name?

A random name prevents two files from having the same name. It also makes it harder for someone to guess another uploaded file's name.

3. What does .htaccess in uploads protect against?

It prevents uploaded files from being executed as PHP scripts. This helps protect the website from harmful uploaded files.

4. Which PHP settings limit upload size?

Two important settings in php.ini are:
- upload_max_filesize — maximum size of one uploaded file.
- post_max_size — maximum size of the complete POST request.


## Task 7: Attacking table
#	What I did	What happened	Code that stopped it
1	Added an event with <img src=x onerror=alert(1)> as the title.	The code appeared as normal text. No alert appeared.	e() escapes special HTML characters.
2	Opened events.php?q=<script>alert(1)</script>.	The script appeared as text in the search box. No alert appeared.	e() escapes the search value before displaying it.
3	Opened delete.php directly in the browser address bar.	The page returned 405 Method Not Allowed. No data was deleted.	POST request check.
4	Changed the hidden delete ID to abc using DevTools and submitted the form.	The application showed that the event does not exist. No data was deleted.	Integer validation and event-existence check.
5	Uploaded a 2 MB image.	The application showed a size error. Nothing was saved.	File size validation.
6	Uploaded a text file renamed to .png.	The application rejected it because it was not a real image.	finfo checks the actual file type.
7	Opened data/events.json and uploads/ in the browser.	Access to the JSON file was forbidden, and the uploads directory listing was refused.	.htaccess access protection.
8	Opened api/events.php?id=1%20OR%201=1.	The API returned a 404 JSON error.	Integer validation for the ID.