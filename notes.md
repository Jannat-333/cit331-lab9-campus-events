# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?

unset() removes an element but leaves the remaining keys unchanged. It does not automatically rearrange the indexes.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?

array_filter() keeps the original keys of the array. Use array_values() to reset the keys starting from 0.

3. What is the PHP equivalent of JavaScript's map, filter and reduce?

PHP uses array_map(), array_filter(), and array_reduce(). They work similarly to JavaScript's map, filter, and reduce.

4. What does usort need as its second argument, and what does <=> return?

usort() needs a comparison function as its second argument. The <=> operator returns -1, 0, or 1 depending on the comparison.

5. Why is an array of records the same shape as JSON?

Both store data in key-value pairs and can contain multiple records. PHP arrays can be converted into JSON using json_encode().


Task 2: Storage
1. What does LOCK_EX do and why does a web application need it?

LOCK_EX locks a file while writing data. It prevents multiple users from changing the file at the same time.

2. What does loadEvents return when the file is damaged? Why not let the error show?

It returns an empty array if the file is damaged. This prevents errors from showing to users and keeps the application running.

3. Why is the data folder blocked with .htaccess?

It prevents visitors from accessing data files directly through a browser. This keeps stored information private.

4. What did the test page print for each row?

The test page printed each row's stored information, such as its event details and values.

5. What would happen to the data if two visitors saved at the same instant without a lock?

Their data could overwrite or mix with each other. This may cause data loss or file corruption.