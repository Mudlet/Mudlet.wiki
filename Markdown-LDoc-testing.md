### db:AND (...)

Returns a compound database expression that combines all of the simple expressions passed into it.
 These expressions should be generated with other db: functions such as db:eq, db:like, db:lt and the like. <br/><br/>

 This compound expression will only find items in the sheet if all sub-expressions match.


### db:OR (left, right)

Returns a compound database expression that combines both of the simple expressions passed into it.
 These expressions should be generated with other db: functions such as db:eq, db:like, db:lt and the like. <br/><br/>

 This compound expression will find any item that matches either the first or the second sub-expression.


### db:Timestamp (ts, fmt)

<b><u>TODO</u></b>

### db:_closeAll ()

Closes all databases.

### db:_validate_unique_contraints (unique_constraints)



### db:_validate_validations (validations)



### db:add (sheet, ...)

Adds one or more new rows to the specified sheet.  If any of these rows would violate a UNIQUE index,
 a lua error will be thrown and execution will cancel. As such it is advisable that if you use a UNIQUE
 index, you test those values before you attempt to insert a new row. <br/><br/>

 Each table is a series of key-value pairs to set the values of the sheet, but if any keys do not exist
 then they will be set to nil or the default value. As you can see, all fields are optional.


### db:aggregate (query)

Returns the result of calling the specified aggregate function on the field and its sheet.  <br/><br/>

 The supported aggregate functions are:
   <pre>
   COUNT - Returns the total number of records that are in the sheet or match the query.
   AVG   - Returns the average of all the numbers in the specified field.
   MAX   - Returns the highest number in the specified field.
   MIN   - Returns the lowest number in the specified field.
   TOTAL - Returns the value of adding all the contents of the specified field.
   </pre>


### db:between (field, left_bound, right_bound)

Returns a database expression to test if the field in the sheet is a value between lower_bound and upper_bound.
 This only really makes sense for numbers and Timestamps.


### db:close (db_name)

Closes the named database or all databases if no name is provided.

### db:create (db_name, sheets, force)

Creates and/or modifies an existing database.  This function is safe to define at a top-level of a Mudlet
 script: in fact it is recommended you run this function at a top-level without any kind of guards.
 If the named database does not exist it will create it. If the database does exist then it will add
 any columns or indexes which didn't exist before to that database. If the database already has all the
 specified columns and indexes, it will do nothing. <br/><br/>

 The database will be called Database_<sanitized database name>.db and will be stored in the
 Mudlet configuration directory. <br/><br/>

 Database 'tables' are called 'sheets' consistently throughout this documentation, to avoid confusion
 with Lua tables. <br/><br/>

 The schema table must be a Lua table array containing table dictionaries that define the structure and
 layout of each sheet. <br/><br/>

 For sheets with unique indexes, you may specify a _violations key to indicate how the db layer handle
 cases where the unique index is violated. The options you may use are:
   <pre>
   FAIL - the default. A hard error is thrown, cancelling the script.
   IGNORE - The command that would add a record that violates uniqueness just fails silently.
   REPLACE - The old record which matched the unique index is dropped, and the new one is added to replace it.
   </pre>


### db:delete (sheet, query)

Deletes rows from the specified sheet.  The argument for query tries to be intelligent: <br/>
 * if it is a simple number, it deletes a specific row by _row_id <br/>
 * if it is a table that contains a _row_id (e.g., a table returned by db:get) it deletes just that record. <br/>
 * Otherwise, it deletes every record which matches the query pattern which is specified as with db:get. <br/>
 * If the query is simply true, then it will truncate the entire contents of the sheet. <br/>


### db:echo_sql (sql)

This is a debugging function, which echos any SQL commands if db.debug_sql is true.
 You should not call this function directly from Mudlet.


### db:eq (field, value, case_insensitive)

Returns a database expression to test if the field in the sheet is equal to the value.

### db:exp (text)

Returns the string as-is to the database.  <br/><br/>

 Use this function with caution, but it is very useful in some circumstances. One of the most
 common of such is incrementing an existing field in a db:set() operation, as so:
   <pre>
   db:set(mydb.enemies, db:exp("kills + 1"), db:eq(mydb.enemies.name, "Ixokai"))
   </pre>

 This will increment the value of the kills field for the row identified by the name Ixokai. <br/><br/>

 But there are other uses, as the underlining database layer provides many functions you can call
 to do certain things. If you want to get a list of all your enemies who have a name longer then
 10 characters, you may do:
   <pre>
   db:fetch(mydb.enemies, db:exp("length(name) > 10"))
   </pre>

 Again, take special care with this, as you are doing SQL syntax directly and the library can't
 help you get things right.


### db:fetch (sheet, query, order_by, descending)

Returns a table array containing a table for each matching row in the specified sheet.  All arguments
 but sheet are optional. If query is nil, the entire contents of the sheet will be returned. <br/><br/>

 Query is a string which should be built by calling the various db: expression functions, such as db:eq,
 db:AND, and such. You may pass a SQL WHERE clause here if you wish, but doing so is very dangerous.
 If you don't know SQL well, its best to build the expression.<br/><br/>

 Query may also be a table array of such expressions, if so they will be AND'd together implicitly.<br/><br/>

 The results that are returned are not in any guaranteed order, though they are usually the same order
 as the records were inserted. If you want to rely on the order in any way, you must pass a value to the
 order_by field. This must be a table array listing the fields you want to sort by.
 It can be { mydb.kills.area }, or { mydb.kills.area, mydb.kills.name } <br/><br/>

 The results are returned in ascending (smallest to largest) order; to reverse this pass true into the final field.


### db:fetch_sql (sheet, sql)

Execute SQL select query against database.  This only useful for some very specific cases. <br/>
 Use db:fetch if possible instead - this function should not be normally used!


### db:get_database (db_name)

Returns a reference of an already existing database.  This instance can be used to get references
 to the sheets (and from there, fields) that are defined within the database. You use these
 references to construct queries. <br/><br/>

 These references do not contain any actual data, they only point to parts of the database structure.


### db:gt (field, value)

Returns a database expression to test if the field in the sheet is greater than to the value.

### db:gte (field, value)

Returns a database expression to test if the field in the sheet is greater than or equal to the value.

### db:in_ (field, tbl)

Returns a database expression to test if the field in the sheet is one of the values in the table array.  <br/><br/>

 First, note the trailing underscore carefully! It is required.


### db:is_nil (field)

Returns a database expression to test if the field in the sheet is nil.

### db:is_not_nil (field)

Returns a database expression to test if the field in the sheet is not nil.

### db:like (field, value)

Returns a database expression to test if the field in the sheet matches the specified pattern.  <br/><br/>

 LIKE patterns are not case-sensitive, and allow two wild cards. The first is an underscore which matches
 any single one character. The second is a percent symbol which matches zero or more of any character.
   <pre>
   LIKE with "_" is therefore the same as the "." regular expression.
   LIKE with "%" is therefore the same as ".*" regular expression.
   </pre>


### db:lt (field, value)

Returns a database expression to test if the field in the sheet is less than the value.

### db:lte (field, value)

Returns a database expression to test if the field in the sheet is less than or equal to the value.

### db:merge_unique (sheet, tables)

Merges the specified table array into the sheet, modifying any existing rows and adding any that don't exist.

 This function is a convenience utility that allows you to quickly modify a sheet, changing
 existing rows and add new ones as appropriate. It ONLY works on sheets which have a unique
 index, and only when that unique index is only on a single field. For more complex situations
 you'll have to do the logic yourself.

 The table array may contain tables that were either returned previously by db:fetch, or new tables
 that you've constructed with the correct fields, or any mix of both. Each table must have a value
 for the unique key that has been set on this sheet.


### db:not_between (field, left_bound, right_bound)

Returns a database expression to test if the field in the sheet is NOT a value between lower_bound and upper_bound.
 This only really makes sense for numbers and Timestamps.


### db:not_eq (field, value, case_insensitive)

Returns a database expression to test if the field in the sheet is NOT equal to the value.

### db:not_in (field, tbl)

Returns a database expression to test if the field in the sheet is not one of the values in the table array.

### db:not_like (field, value)

Returns a database expression to test if the field in the sheet does not match the specified pattern.

 LIKE patterns are not case-sensitive, and allow two wild cards. The first is an underscore which matches
 any single one character. The second is a percent symbol which matches zero or more of any character.
   <pre>
   LIKE with "_" is therefore the same as the "." regular expression.
   LIKE with "%" is therefore the same as ".*" regular expression.
   </pre>


### db:query_by_example (database, example)

Queries for database content matching the given example.  Different fields of
 the example are AND connected.
 </br>
 Field values should be strings and can contain the following values:
 <ul>
   <li>literal strings to search for
   <li>comparison terms prepended with &lt;, &gt;, &gt;=, &lt;=, !=, &lt;&gt;
       for number and date comparisons
   <li>ranges with :: between lower and upper bound
   <li>different single values combined by || as OR
   <li>strings containing % for a single and _ for multiple wildcard
       characters
 </ul>
 <br/>

### db:safe_name (name)

<b><u>TODO</u></b> db:safe_name(name)
   On a filesystem level, names are restricted to being alphanumeric only.  So, "my_database" becomes
   "mydatabase", and "../../../../etc/passwd" becomes "etcpasswd". This prevents any possible
   security issues with database names.

### db:set (field, value, query)

The db:set function allows you to set a certain field to a certain value across an entire sheet.
 Meaning, you can change all of the last_read fields in the sheet to a certain value, or possibly only
 the last_read fields which are in a certain city. The query argument can be any value which is appropriate
 for db:fetch, even nil which will change the value for the specified column for EVERY row in the sheet.

 For example, consider a situation in which you are tracking how many times you find a certain
 type of egg during Easter. You start by setting up your database and adding an Eggs sheet, and
 then adding a record for each type of egg.
   <pre>
   local mydb = db:create("egg database", {eggs = {color = "", last_found = db.Timestamp(false), found = 0}})
   db:add(mydb.eggs,
     {color = "Red"},
     {color = "Blue"},
     {color = "Green"},
     {color = "Yellow"},
     {color = "Black"}
   )
   </pre>

 Now, you have three columns. One is a string, one a timestamp (that ends up as nil in the database),
 and one is a number. <br/><br/>

 You can then set up a trigger to capture from the mud the string, "You pick up a (.*) egg!", and you
 end up arranging to store the value of that expression in a variable called "myegg". <br/><br/>

 To increment how many we found, we will do this:
   <pre>
   myegg = "Red" -- We will pretend a trigger set this.
   db:set(mydb.eggs.found, db:exp("found + 1"), db:eq(mydb.eggs.color, myegg))
   db:set(mydb.eggs.last_found, db.Timestamp("CURRENT_TIMESTAMP"), db:eq(mydb.eggs.color, myegg))
   </pre>

 This will go out and set two fields in the Red egg sheet; the first is the found field, which will
 increment the value of that field (using the special db:exp function). The second will update the
 last_found field with the current time. <br/><br/>

 Once this contest is over, you may wish to reset this data but keep the database around.
 To do that, you may use a more broad use of db:set as such:
   <pre>
   db:set(mydb.eggs.found, 0)
   db:set(mydb.eggs.last_found, nil)
   </pre>

### db:update (sheet, tbl)

This function updates a row in the specified sheet, but only accepts a row which has been previously
 obtained by db:fetch.  Its primary purpose is that if you do a db:fetch, then change the value of a field
 or tow, you can save back that table.
