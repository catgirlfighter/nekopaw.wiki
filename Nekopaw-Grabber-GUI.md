# Preamble

First and main rule of that application is 

**"It's not to search content, but to download"**

That means you're use it to download content only from known resources. And in that means if you getting errors or nothing from resources you DO NOT know - it's your own problem, not app's.

Resources are too different from each other, and there is no way to make only ONE way to download from all of them a the same time. They're have different search rules, keywords, storing methods and other. So, you must to know, how to work with resource you're using.


# Contents 
WIP
 * [First screen](#first-screen)
 * [New list screen](#new-list-screen)
 * [Downloading](#downloading)
 * [Filter features](#filter-features)
 * [Settings](#settings)
  * [Interface](#interface)
  * [Threads](#threads)
  * [Proxy](#proxy)
  * [Doubles](#doubles)
 * [Name formatting](#name-formatting)
  * [string-number format](#string-number-format)
  * [datetime format](#datetime-format)

# First screen

By default, after a launch an application automatically checks for updates. If updates are found, window pops up and suggests to update an application. You can disable autocheck in settings.

### Buttons
 * **New list** - create a new list;
 * **Load list** - load a list saved before (does it even work? can't remember);
 * **Settings** - well, app settings;
 * **Exit** - Exit.

# New list screen

Appears after clicking "New List".

On the right side of a screen you can see a list of resources that you can add. On the left side - list of added items.
To add an item you need to click a button with an arrow, also you can remove items from the current list.

For the next step of list making you need to click a "Continue" button. To return, click a "Change list" button.

After clicking "Continue" button, a resource settings panel will appear. "General" item in the list is global for all list's items, if you don't want to inherit settings from it, you need to uncheck "Inherit configuration" flag for other resources in the list.

To finish your list click "Finish".

After you made your first list, next time constructor will skip the first (select resource) part and will suggest to use last time used set again. To change it just click "change list" button.

# Downloading

List gathering will start just after list is created. You can interrupt it by clicking a "Stop getting list" button on the main menu.

After gathering is done you can start to download pictures. For it you need to click "Start download pictures" button. To interrupt it click a "stop pictures downloading". Only marked by checkbox pictures Will be downloaded.

"Fields" menu allows you to add or remove picture's attributes to the table.

"Filter" execute filter's settings.

"Check" and "Uncheck" allows to execute massive marking of pictures. You can select "all","selected" or "filtered", also you can "invert" marking.

To add a new tab (and to start a new list) you need to click "new list" from main menu.

On the bottom of a table you can see supporting information:
 * **ON AIR** - work in progress;
 * **TTL** - total amount of items;
 * **IGN** - ignored duplicates;
 * **TBL** - time used to add item to the table (ms);
 * **DBL** - time used to add item to the massive (including duplicate search, ms).

# Filter features

All fields, that can be filtered, have their own data types.<br />
Like that, for number-fields you can chose "less" or "more" conditions, but for string-fields you can only chose "equal" or "contains". For "contains" condition you must use rules like in SQL:
 * symbol "`%`" means it doesn't matter which text will be instead of this symbol, ex.: "`%sup`" - search for all words ending with "sup"; "`f%k`" - starting with "f" and ending with "k";
 * symbol "`_`" means skipping only one symbol for every "`_`". ex.: `pic00_` - search for all pictures, where only last symbol can by any.

When downloading in progress, "Downloaded", "Size" and "Progress" fields will appear. If you will filter field "Downloaded" by content (i.e. = not empty), you can watch all downloading at a moment pictures.

# Settings

### Interface
 * **Language** - interface language;
 * **Check updates on application started** - automatically check for updates when application started;
 * **Check updates now** - well, click it to check for updates now;
 * **Appearance** - list of build-in skins. Not really big list;
 * **Use "Look-n-feel" style** - application will try to inherit style from your OS;
 * **Show menu item captions** - enable or disable captions for menu items on grid screen;
 * **Show tips** - only one tip existing is where "download" button is located. Uncheck to disable;
 * **Log mode** - save some special data to log file (rootdir\log).

### Threads

 * **List threads count** - how many threads will handle picture gathering (not downloading) at the same time;
 * **Threads per resource** (checkbox) - limit number of threads for each separate resource;
 * **Threads per resource**  - maximum thread count for each resource (if checkbox is marked);
 * **Pictures thread count** - how many threads will download pictures at the same time;
 * **Retries count** - how much times thread will try to download the same picture after an error;
 * **Speed** - maximum download speed (for whole application);
 * **Use load distribution by resources** - threads will by distributed between all resources in list (kinda queue), it will help to distribute pressure on resources. If disabled - pictures will be downloaded in order of adding to list;

### Proxy
Proxy settings.

### Doubles
Rules to filter duplicates of pictures from list. Every rule working independently (like "OR" condition), and to count picture as a double must be fulfilled at last one of them. But every rule have it's own list of conditions. Conditions designer is available to edit existing rule or create a new one. In it, you need to point, which existing picture's fields (left side) should be compared to new picture's fields (right side). Condition "`url = url` OR `url = source`" will look like this:

<table><tr><td>url</td><td>url</td></tr>
<tr><td></td><td>source</td></tr>
</table>

ie to get a condition "OR" you need to leave first field empty. To get condition "`url = url` AND `url = source`) you need to put field name again instead of empty one:

<table><tr><td>url</td><td>url</td></tr>
<tr><td>url</td><td>source</td></tr>
</table>

For any API-based boards (like danbooru or gelbooru) is enough to create md5=md5 rule. For all other is much harder. Any way, if picture haven't a field, what should be compared, then rule will be ignored.

**resources** - there you can preset typical settings for each resource (or for all using inheriting from "general").

# Name formatting

Using variables is not required, but it can help to name a file or distribute files by directories more clearly. In common situation is enough to chose directory to save, then by default will be used format `$fname$<($fn$)>.$ext$`. Default format will be used every time, when generated name is empty.

WIP

<table>
<tr><th>variable</th><th>description</th><th>example</th></tr>
<tr><td>$ext$</td><td>file extension</td><td>jpeg, gif</td></tr>
<tr><td>$fname$</td><td>default file name (from url), without extension</td><td>b6b3a54dc0c3984e75cc1134dbc844bd5b45d145</td></tr>
<td>$fn$</td><td>sequence number in situation, when name is already exists. Zero (0) if do not use isolation &lt;&gt;</td><td>name, name1, name2</td></tr>
<tr><td>$fnn[(N)]$</td><td>sequence number inside of directory. You can duplicate a number N times in a row (helpful to create a branched structures)</td><td>$fnn$_$fname$: 1_name.jpg, 2_anothername.png<br />$fnn(2)$\$fnn$): 1\1.jpg, 1\2.jpg, 2\1.jpg</td></tr>
<tr><td>$nn$</td><td>sequence number in list</td></tr>
<td>$rname$</td><td>resource name</td><td>safebooru.org</td></tr>
<tr><td>$rootdir$</td><td>application root directory, without ending path delimiter "\"</td><td>x:\nekopaw</td></tr>
<tr><td>$short$</td><td>short resource name</td><td>sfbr, glbr, imto</td></tr>
<tr><td>$tag$</td><td>keywords posted in "tags" field</td><td></td></tr>
<tr><td>$tags[(N)]$</td><td>picture's tags. N - tags count, all by default.</td><td></td></tr>
<tr><td>%{picture's attribute}%</td><td>attribute, obtained during the gathering</td><td>id, source, width, rating</td></tr>
</table>

If variable or attribute's name does not exist, it will remain in file name.
<table>
<tr><th>example</th><th>result</th></tr>
<tr><td>c:\$bname$\$short$ %author% %id%</td><td>c:\$bname$\sfbr %author% 123456789<br />c:\$bname$\imto Gidrant 987654321</td></tr>
</table>

To avoid unwanted keywords, you can isolate it using angle brackets:

<table>
<tr><th>example</th><th>result</th></tr>
<tr><td>c:\<$bname$\>$short$< %author%> %id%</td><td>c:\sfbr 123456789<br />c:\imto Gidrant 987654321</td></tr>
</table>

Also isolation affects all symbols inside, ie you can make a construction like `%id%< page%page%>.$ext$`.
You can isolate more than one name. In that case, text remains if one of them can be inserted. Those, that can't be inserted, will be deleted.

Also now is possible to use a display format for keywords. If it's a date, then will be used datetime format, for all other will be used string-number format. It can be set up by writing a colon after a keyword's name.

<table>
<tr><th>example</th><th>source</th><th>result</th></tr>
<tr><td>$nn:.2x$</td><td>15</td><td>0F</td></tr>
<tr><td>%posted:yyyy-mm-dd%</td><td>31.12.2012</td><td>2011-12-31</td></tr>
<tr><td>%width:.6d%</td><td>1024</td><td>001024</td></tr>
</table>
How do you know, what you need to use to achieve a desired result:
### string-number format 
**[-][Width][.Precision]Type**
 * **Width** - minimal length of string (filled with spaces).
 * **Precision** - leading zeros for decimal (ex. 000123), back zeros for fractional numbers (ex. 1.2300), maximum length for strings.
 * **Type** - value type.
<table>
<tr><th>type</th><th>description</th><th>example</th><th>type</th><th>description</th><th>example</th></tr>
<tr><td>d</td><td>Decimal</td><td>-123</td><td>e</td><td>Exponent</td><td>1.23456780000000E+004</td></tr>
<tr><td>f</td><td>Fixed</td><td>12345.68</td><td>g</td><td>General</td><td>12345.678</td></tr>
<tr><td>n</td><td>Number</td><td>12,345,68</td><td>m</td><td>Money</td><td>$12,345.68 (12 345,68р.)</td></tr>
<tr><td>p</td><td>Pointer</td><td>0069FC90</td><td>s</td><td>String</td><td>Hello</td></tr>
<tr><td>u</td><td>Unsigned decimal</td><td>123</td><td>x</td><td>Hexadecimal</td><td>8C</td></tr>
</table>

### datetime format
<table>
<tr><th>key</th><th>description</th><th>key</th><th>description</th></tr>
<tr><td>y</td><td>Year last 2 digits (without leading zero)</td><td>m</td><td>Month number (without leading zero)</td></tr>
<tr><td>yy</td><td>Year last 2 digits (with leading zero)</td><td>mm</td><td>Month number as 2 digits</td></tr>
<tr><td>yyyy</td><td>Year as 4 digits</td><td>mmm</td><td>Month using "ShortMonthNames"</td></tr>
<tr><td>d</td><td>Day (without leading zero)</td><td>mmmm</td><td>Month using "LongMonthNames"</td></tr>
<tr><td>dd</td><td>Day (with leading zero)</td><td>h</td><td>Hour (without leading zero)</td></tr>
<tr><td>ddd</td><td>Month using "ShortDayNames"</td><td>hh</td><td>Hour (with leading zero)</td></tr>
<tr><td>dddd</td><td>Month using "LongDayNames"</td><td>n</td><td>Minutes (without leading zero)</td></tr>
<tr><td>ddddd</td><td>Day using "ShortDateFormat"</td><td>nn</td><td>Minutes (with leading zero)</td></tr>
<tr><td>dddddd</td><td>Day using "LongDateFormat"</td><td>s</td><td>Seconds (without leading zero)</td></tr>
<tr><td>t</td><td>Time using "ShortTimeFormat"</td><td>ss</td><td>Seconds (with leading zero)</td></tr>
<tr><td>tt</td><td>Time using "LongTimeFormat"</td><td>c</td><td>"ShortDateFormat" + "LongTimeFormat"</td></tr>
<tr><td>am/pm</td><td>Use after h : gives 12 hours + am/pm</td><td>/</td><td>Substituted by "DateSeparator" value</td></tr>
<tr><td>a/p</td><td>Use after h : gives 12 hours + a/p</td><td>:</td><td>Substituted by "TimeSeparator" value</td></tr>
<tr><td>ampm</td><td>As a/p but using "TimeAMString","TimePMString"</td><td></td><td></td></tr>
</table>

In addition to this formatting, different from the above options are affected by the following variables with their default value (default is determined by the OS):

<table>
<tr><th>name</th><th>example</th><th>name</th><th>example</th></tr>
<tr><td>"DateSeparator"</td><td>.</td><td>"TimeSeparator"</td><td>:</td></tr>
<tr><td>"ShortDateFormat"</td><td>dd/mm/yyyy</td><td>"LongDateFormat"</td><td>dd mmm yyyy</td></tr>
<tr><td>"TimeAMString"</td><td>AM</td><td>"TimePMString"</td><td>PM</td></tr>
<tr><td>"ShortTimeFormat"</td><td>hh:nn</td><td>"LongTimeFormat"</td><td>hh:nn:ss</td></tr>
<tr><td>"ShortMonthNames"</td><td>Jan, Feb, ...</td><td>"LongMonthNames"</td><td>January, February, ...</td></tr>
<tr><td>"ShortDayNames"</td><td>Sun, Mon, ...</td><td>"LongDayNames"</td><td>Sunday, Monday, ...</td></tr>
</table>