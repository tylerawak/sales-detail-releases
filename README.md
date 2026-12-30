# Sales Detail Report: User Guide

Sales Detail Report builds a line-by-line sales report from Business Central: posted
invoices and credit memos with customer, item, lot, cost and margin details. It saves the
report as an Excel workbook with pivot summaries, or as CSV, tab-separated text or JSON.

You sign in with your own work Microsoft account. The app only shows the companies and
data your Business Central permissions allow.

**[Download the latest version](https://github.com/tylerawak/sales-detail-releases/releases/latest)** · [All versions and what changed](https://github.com/tylerawak/sales-detail-releases/releases)

> All screenshots in this guide use made-up companies, customers, items and people.

**Contents**

- [Download and install](#download-and-install)
- [Signing in and choosing a company](#signing-in-and-choosing-a-company)
- [Dates](#dates)
- [Pulling data](#pulling-data)
- [Quick settings and all options](#quick-settings-and-all-options)
- [Filters tab](#filters-tab)
- [Lot Numbers tab](#lot-numbers-tab)
- [Columns tab](#columns-tab)
- [Pivot Fields tab](#pivot-fields-tab)
- [Sheets & Output tab: file types](#sheets--output-tab-file-types)
- [Splitting into several files](#splitting-into-several-files)
- [Running a report](#running-a-report)
- [Activity log](#activity-log)
- [Presets](#presets)
- [If you don't see an option](#if-you-dont-see-an-option)
- [Updates](#updates)
- [Privacy: what's kept on your computer](#privacy-whats-kept-on-your-computer)
- [Troubleshooting](#troubleshooting)

---

## Download and install

Click the file for your computer to download the newest version. The links always get
the latest release, which is also listed on the [latest release page](https://github.com/tylerawak/sales-detail-releases/releases/latest).

| Computer                             | Download                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------- |
| Windows 10 / 11                      | [SalesDetailReport-windows.exe](https://github.com/tylerawak/sales-detail-releases/releases/latest/download/SalesDetailReport-windows.exe) |
| Mac with Apple silicon (M1 or newer) | [SalesDetailReport-macos.zip](https://github.com/tylerawak/sales-detail-releases/releases/latest/download/SalesDetailReport-macos.zip)     |
| Linux (2022 or newer, 64-bit)        | [SalesDetailReport-linux](https://github.com/tylerawak/sales-detail-releases/releases/latest/download/SalesDetailReport-linux)             |

Older versions and their release notes are on the [releases page](https://github.com/tylerawak/sales-detail-releases/releases).

The app is a single file with no installer. Put it in a folder you can write to, such as
your Documents folder, so it can update itself.

The app isn't code-signed yet, so the first time you open it your computer asks you to
confirm:

- **Windows:** if "Windows protected your PC" appears, click **More info**, then **Run anyway**.
- **Mac:** double-click the zip to unzip it, then drag **SalesDetailReport** into your
  **Applications** folder. Open it. When macOS says it can't check the app, click **Done**,
  then go to **System Settings > Privacy & Security**, scroll down, and click
  **Open Anyway**. Always open it from Applications: updates can't install while macOS
  runs it from Downloads.
- **Linux:** right-click the file, open **Properties**, and turn on **Allow executing file
  as program** (or run `chmod +x SalesDetailReport-linux`). Then double-click it.

The app takes a few seconds to open, because the single file unpacks itself each time.

![The app when it first opens](images/01-start.png)

## Signing in and choosing a company

1. Click **Sign in with Microsoft**. Your web browser opens the Microsoft sign-in page.
2. Sign in with your work account. When the browser says sign-in is complete, go back to
   the app.
3. Your name appears at the top, and the **Company** list fills with the companies you
   have access to.

![Signed in, with the company list open](images/02-signed-in-companies.png)

The company list shows only companies where you can read sales documents. When you pick a
company, the app checks what you can see there and loads its customers and items. **Ready**
appears next to the company when it's done.

Click **Refresh** if a company was added or your access changed, or to include documents
posted since your last report (see [Pulling data](#pulling-data)). **Sign out** ends your
session. You also need to sign in again each time you open the app.

The window is laid out in three numbered steps: **1** choose the company, **2** choose the
dates, and **3** click **Run Report**. For most reports, that's all you need.

**User Guide**, at the top of the window, opens this guide in your web browser.

## Dates

**Dates:** choose a preset, or type your own **From** and **To** dates as YYYY-MM-DD
(for example `2026-11-30`). Leave either box blank for no limit. Typing a date switches the
preset to **Custom**.

| Preset                            | Covers                                  |
| --------------------------------- | --------------------------------------- |
| Year to date (through last month) | January 1 through the end of last month |
| Year to date (through today)      | January 1 through today                 |
| Last week (Mon-Sun)               | The last full Monday-to-Sunday week     |
| This month / Last month           | That calendar month                     |
| Last year                         | All of last year                        |
| All time                          | Everything                              |

The report includes posted invoices and credit memos (credit memo quantities and amounts
appear as negatives), with both item lines and G/L account lines. The
[default filters](#default-filters) limit G/L account lines to certain accounts. To report
only invoices, only credit memos, only item lines or only G/L account lines, add a
**Document Type** or **Line Type** filter (see [examples](#examples)).

## Pulling data

The app gets data from Business Central once for the company and dates you choose, and
keeps it in memory while the app is open. Every filter and option is then applied to that
data, so you can change filters, lot settings, columns or file type and run the report
again within seconds, without waiting for Business Central.

The first report for a company pulls the data. Later reports reuse it, as long as the
company and dates are the same. Changing the dates never starts a pull by itself. Click
**Run Report**, and the app asks what to do:

![Asking whether to pull the new dates](images/16-repull-prompt.png)

- **Yes** pulls the new dates, then runs the report.
- **No** runs the report on the data already pulled, and names the file for those dates.
- **Cancel** does nothing.

To include documents posted since the data was pulled, click **Refresh** next to the
company. The next report then pulls fresh data. Choosing another company, signing out or
closing the app also clears the pulled data.

## Quick settings and all options

When the app opens, it shows **Quick settings**: only what most reports need.

![Quick settings](images/19-simple-view.png)

It has the file type, the folder the report is saved in, and whether to open the report
when it's finished. Everything else (filters, lot numbers, columns, pivot rows, sheets and
splitting into several files) keeps its settings, whether or not you can see them.

To change those, turn on **Show all options** (at the right, above the options). The
window grows to show every option on tabs, described in the sections below. The **Sheets &
Output** tab opens first, since it has the same file type and folder settings as Quick
settings. Turn **Show all options** off to go back to Quick settings, and the window
shrinks again. The app opens in Quick settings each time.

The window always fits what it shows, and it can't be resized by dragging. It's the same
size for every tab, and choosing another file type or splitting into files doesn't change
it. It only grows when you open the log, and shrinks when you close it. The only
lists that scroll are the filters, when there are more than fit, and the log.

### Tooltips

Rest the pointer on a button, box or checkbox for a moment to see a short explanation
of what it does.

![The tooltip for the Company list](images/21-tooltip.png)

On the Filters tab, the hint next to a filter's value box is shortened to fit. Rest the
pointer on the hint, or on the value box, to see all of it.

### Dark mode

The app follows your computer's light or dark setting (on Windows: **Settings >
Personalization > Colors > Choose your mode**; on a Mac: **System Settings > Appearance**).
If you change that setting while the app is open, it switches within a few seconds.

![Dark mode](images/20-dark-mode.png)

## Filters tab

The tabs in the next few sections appear when **Show all options** is on.

All filtering happens on this tab, with any number of filters on any column. The tab's
name shows how many filters you have, for example **Filters (6)**. Filters apply to the
data already pulled, so changing them never pulls data again.

![Filters tab with the two default filters and four more](images/03-filters.png)

### Default filters

Every report starts with two filters, the same ones the scheduled Sales Detail report uses:

- **Item Number · is none of** a list of items to leave out, such as shipping or fee items.
- **G/L Account · is any of** the G/L accounts to include. **G/L Account** is a filter-only
  column with the account number of G/L account lines. Filters on it only check G/L
  account lines, so item lines always pass.

They're ordinary filters: change, remove or add to them like any other.
**Restore Defaults** adds back any default filter you've removed or changed.

> The screenshots show placeholder values for the default filters. Yours list your
> company's items and accounts.

### Adding filters

With no filters at all, the report includes every item and G/L account line in the data.

1. Click **Add Filter**. A new filter starts as **Customer ID · is any of**.
2. Choose a **column**, then an **operator**, and type a **value**, or click **Pick...**
   to choose values from a list. The hint to the right says what the value should look like.
3. Add more filters as needed. When there are more than fit, the list scrolls.
   **Remove** deletes one, and **Clear Filters** deletes them
   all, including the defaults.
4. Choose whether rows must match **all of these filters** or **any of these filters**.
   With "any", a row only needs to pass one filter. The default filters then stop
   excluding things, so "all" is usually what you want.

### Picking from a list

**Pick...** appears next to columns the app has a list for: Customer ID, Customer Name,
Salesperson, Payment Terms Code, Item Number, Description, Item Cat Code, Item Type, Gen Prod Post Group,
Inv Post Group, Document Type, Line Type, Lot Allocation, the bill-to and ship-to
states, and (once data is pulled) the G/L accounts in it. It works with **is**, **is not**,
**is any of** and **is none of**.

![Choosing items from the pick list](images/05-pick-list.png)

- Click values to select them, and click again to deselect. Selections stay when you search.
- **Search** with the box at the top. Plain text finds anything containing it (`bottle`
  finds every item with "bottle" in its number or name). Wildcards work too: `TB-*` shows
  every item number starting with `TB-`.
- **Select Shown** selects everything the search is showing, and **Clear** deselects everything.
- Click **OK** to put your choices in the filter. If you pick more than one value for an
  **is** filter, it changes to **is any of**. Values you typed yourself that aren't in the
  list, such as a wildcard pattern, are kept.

### Operators

The operators offered depend on the kind of column:

![The operators offered for a number column](images/04-filter-operators.png)

| Operator                                               | Text columns     | Number columns | Date columns                                         |
| ------------------------------------------------------ |:----------------:|:--------------:|:----------------------------------------------------:|
| is / is not                                            | ✓ (wildcards)    | ✓              | ✓ (wildcards)                                        |
| contains / doesn't contain                             | ✓ (wildcards)    |                |                                                      |
| starts with / ends with                                | ✓ (wildcards)    |                | starts with                                          |
| is any of / is none of                                 | ✓ (wildcards)    | ✓              | ✓ (wildcards)                                        |
| is greater than, is at least, is less than, is at most | ✓ (alphabetical) | ✓              | is after, is on or after, is before, is on or before |
| is between (two values, inclusive)                     | ✓ (alphabetical) | ✓              | ✓                                                    |
| is blank / is not blank                                | ✓                |                |                                                      |

Number columns are Quantity, Price, Line Price Amount, Cost, Line Cost Amount and Line
Margin. Date columns are Posting Date and Due Date (YYYY-MM-DD) and Month-Year (YYYY-MM). Every other
column is text.

**Wildcards**

| Pattern                    | Matches                  | Doesn't match  |
| -------------------------- | ------------------------ | -------------- |
| `TB-*`                     | TB-100, TB-2000, tb-9    | XTB-100        |
| `*-RED`                    | SHIRT-RED, HAT-RED       | RED-HAT        |
| `TB-?00`                   | TB-100, TB-200           | TB-1000, TB-10 |
| `2026-11-*` (Posting Date) | Any day in November 2026 |                |

- With **is**, the whole value must match the pattern. With **contains**, the pattern can
  be anywhere in the value.
- **is any of** takes a comma-separated list, and each entry can have wildcards:
  `TB-*, HL-300, CK-0??`. If a value itself contains a comma, put it in double quotes:
  `"Smith, John", Acme`. Write numbers in a list without thousands separators
  (`1000`, not `1,000`).
- Number values can include `$` and commas, for example `$1,000` or `-25.50`.
- Text comparisons such as "is greater than" go alphabetically. Rows with an empty value
  never match them.

### Examples

| To get...                            | Filter                                                    |
| ------------------------------------ | --------------------------------------------------------- |
| A few customers                      | Customer ID · is any of · *Pick...*                       |
| A product family                     | Item Number · is any of · `TB-*`                          |
| West Coast shipments                 | Ship to State · is any of · `CA, OR, WA`                  |
| High-margin lines                    | Line Margin · is at least · `100`                         |
| Mid-size orders                      | Quantity · is between · `12` and `48`                     |
| Everything except one customer group | Customer Name · is not · `Cedar*`                         |
| Only lines that used a promo code    | Promo Code · is not blank                                 |
| A PO number pattern                  | PO Number · contains · `2026*-A`                          |
| First half of a month                | Posting Date · is between · `2026-11-01` and `2026-11-15` |
| A lot family                         | Lot Number · is · `LT241*`                                |
| Only invoices (no credit memos)      | Document Type · is · `Invoice`                            |
| Only item lines (no G/L account lines) | Line Type · is · `Item`                                 |

**Good to know**

- Filters are applied after lots are split. In "one row per lot" mode, Quantity and
  amounts are the per-lot values.
- When a line lists several lots, as in "One row per line, lots comma-separated", a
  Lot Number filter matches if **any** of that line's lots matches.
- If a value doesn't fit its column, for example letters in a number column, the report
  doesn't run and a message says which filter to fix.
- Presets saved by earlier versions of the app load their customer, item, state, PO, promo
  and lot filters, and their items-to-leave-out and G/L account settings, as filter rows.

## Lot Numbers tab

![Lot Numbers tab](images/06-lot-numbers.png)

Choose how lot numbers appear:

- **Don't include lot numbers:** the fastest option.
- **One row per line, lots comma-separated:** each document line stays one row, with all
  its lots listed, for example `LT24112, LT24190`.
- **One row per lot** (default): a line that shipped from several lots becomes one row
  per lot, with quantity and amounts divided by what each lot supplied.

The **Lot Allocation** column says **Exact** when the data shows exactly which lot went
with which line. It says **Estimated** when a document has the same item on several lines
and Business Central can't say which lot belongs to which line. The totals are still
right; only the split between those lines is estimated.

You can also report **only documents with at least one lot-numbered item** (keeping all
their lines), or **only lines with a lot number**. To filter by lot number, add a Lot
Number filter on the [Filters tab](#filters-tab).

## Columns tab

![Columns tab](images/07-columns.png)

Tick the columns you want on the **Data** sheet. **Select All** and **Select None** help
with big changes. These choices only affect the Data sheet: the pivot sheets have their own
fields, on the [Pivot Fields tab](#pivot-fields-tab).

Two columns come from the customer's payment terms:

- **Payment Terms Code**, next to Customer Name: the payment terms on the customer's card.
- **Due Date**, next to Posting Date: the invoice's posting date plus the "Due Date
  Calculation" of those payment terms. For example, terms of 30 days on an invoice posted
  2026-11-02 give 2026-12-02. Credit memos have no due date, and neither do customers
  with no payment terms.

Both use the customer's terms as they are on the card now. If an invoice was given
different terms, or its due date was changed by hand in Business Central, the due date in
Business Central can differ from this one.

## Pivot Fields tab

![Pivot Fields tab with the default fields](images/18-pivot-fields.png)

The pivot sheets total the report by month: one column per month, plus a Grandtotal. This
tab sets which fields make up each pivot row, and in what order. There's one list for the
three sheets by customer ($, Qty and Cost by Customer) and one for the three by item.

The defaults are:

- **By customer:** Customer ID, Customer Name, Document Number, Line Type, Item Number,
  Description
- **By item:** Item Number, Description, Line Type, Customer ID, Customer Name, Document
  Number

To change a list:

- **Add Field** adds the field chosen in the box below the list, after the selected field (or
  at the end when nothing is selected).
- **Move Up** and **Move Down** move the selected field.
- **Remove** takes the selected field out.
- **Reset to Default** puts the list back to the defaults above.

Rows are grouped under the first field, and each group gets a bold subtotal row. When the
first field is Customer ID or Item Number and its name or description comes next, the group
is the pair, as in the defaults. The line under each list says what the subtotals will be.
In Excel the groups start collapsed: click **+** beside a subtotal to see its rows, or the
**2** at the top left to expand them all.

Fewer fields give shorter sheets. For example, just **Salesperson** and **Customer Name**
gives one row per customer, subtotalled by salesperson. If the list has nothing after the
group (for example only **Item Number** and **Description**), there are no subtotal rows,
just one row per item.

Number columns and Month-Year can't be used (the months are already the columns). Lot
Number is left out when lot numbers aren't included, and the line under the list says so.
A list can't be empty while any of its three sheets is selected. Pivot fields are saved in
presets.

## Sheets & Output tab: file types

![Sheets & Output tab with Excel selected](images/09-output-excel.png)

The file type, the folder and **Open the report when it's finished** are also in Quick
settings. Changing them in one place changes them in the other.

**File type:**

| Type                      | Best for                             | What you get                                                                                                                                       |
| ------------------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Excel workbook (.xlsx)    | Reading and sharing (recommended)    | One workbook with every selected sheet, currency formatting, frozen headers, filter buttons, and pivot sheets you can collapse by customer or item |
| CSV (.csv)                | Importing into other systems         | Plain text, one file per sheet                                                                                                                     |
| Tab-separated text (.txt) | Importing; data that contains commas | Plain text, one file per sheet                                                                                                                     |
| JSON (.json)              | Other programs and scripts           | One file with all selected sheets                                                                                                                  |

When you pick a type other than Excel, the tab lists what it can't do:

![CSV selected, with its limitations listed](images/08-output-csv.png)

The first time you run a report in that type, the app lists the limitations again and asks
you to confirm. It doesn't ask again until you reopen the app.

![Confirmation before the first CSV report](images/10-csv-warning.png)

CSV and text files are plain data:

- no formatting
- subtotal rows are ordinary rows
- each sheet is its own file; pivot sheets get " - *sheet name*" added to the file name

**Opening a CSV in Excel:** if you double-click it, Excel may drop leading zeros (item
`00123` becomes `123`) and change long numbers. To keep the values exactly, open Excel
and use **Data > From Text/CSV** instead.

**Sheets:**

| Sheet                                               | Shows                                                       |
| --------------------------------------------------- | ----------------------------------------------------------- |
| $ by Customer / Item                                | Sales amount grouped by customer or by item, with subtotals |
| Qty by Customer / Item                              | Quantity, grouped the same way                              |
| Cost by Customer / Item | Cost amount, grouped the same way                           |
| Data                                                | Every line, with the columns you chose                      |

**Data Only** and **All Sheets** are shortcuts.

Very large reports: Excel holds up to 1,048,576 rows per sheet, so extra rows continue on
"Data (2)" and onward.

**Save to folder and file name:** reports are named
`<Company> - Sales Detail (<dates>)` plus the extension. Add an **optional label** to tell
runs apart, for example "West region". If the file already exists, the app asks before
replacing it.

The app's version is next to its name at the top. Rest the pointer on it to see the
Business Central environment too. Both are handy to include when you ask for help.

## Splitting into several files

Instead of one report for everything, you can make one file per salesperson, customer,
state, or any other column. Choose it under **Split into files** on the Sheets & Output tab.

![Split by salesperson: one file each, and the log listing them](images/17-split-files.png)

- **One file for each different value.** Splitting by Salesperson makes one file per
  salesperson in the report. Rows with no value go in a "(blank)" file.
- **Up to three levels.** Use **then by** to split further. For example, Salesperson then
  Ship to State makes one file for each salesperson and state they sold to.
- **Each file is a complete report.** Its Data sheet has only its own rows, and its pivot
  sheets ($ by Customer and the rest) are built from those rows alone.
- **File names include the split values**, so the files don't overwrite each other, for
  example `Summit Outdoor Supply - Sales Detail (2026-11-01 to 2026-11-30) - Salesperson AM.xlsx`.
  Characters that aren't allowed in file names (such as `/`) become `_`, and very long
  values are shortened. If two names would still clash, the second gets "(2)".
- **The folder opens** when the files are saved, instead of each file, and **Open Last
  Report** opens the folder too.
- **Filters apply first.** Splitting by Salesperson with a filter for two customers gives
  one file per salesperson who sold to those customers.
- **Any file type works.** With CSV or tab-separated text, each split gets one file per sheet.

Before saving, the app checks the files it's about to make:

- If there would be more than 25 files, it tells you how many and asks before going ahead.
- If any already exist, it lists them and asks before replacing them.
- If one is open in Excel, it says so, and nothing is saved.
- If no rows match your filters, no files are made.

While the files are saving, **Cancel** stops after the current file. The log lists every
file saved, then a summary of all the files together.

Number columns (Quantity, prices, costs and amounts) can't be used to split. Splits are
saved in presets.

## Running a report

1. Choose the company, dates and options.
2. Click **Run Report**. If no data is loaded yet, the app pulls it first. If the dates
   changed since the last pull, it asks what to do (see [Pulling data](#pulling-data)).
   Otherwise, it uses the data already pulled and finishes in seconds.
3. The progress bar moves while the report runs, and the line at the bottom of the window
   shows each step.
4. When it's done, that line shows a summary: rows, documents, customers, items, quantity,
   sales, cost and margin. Click **Show Details** to see where the report was saved and,
   if you chose "one row per lot", how many lot splits were estimated.

![A finished report](images/11-report-finished.png)

- **Cancel** stops a pull that's running, or the saving of [split files](#splitting-into-several-files).
- **Open Last Report** opens the report you just made. If it made several files, it
  opens their folder.
- **Open Folder** opens the save folder.
- Turn off **Open the report when it's finished** (in Quick settings or on the Sheets &
  Output tab) if you don't want the report to open by itself.

If the report file is open in Excel, the app says so **before** the run starts, so close it
and click Run Report again. Reports are saved through a temporary file, so a failed save
never leaves a half-written report.

## Activity log

The bottom of the window shows one line: the latest thing the app did. It's green when
something finished and red when something went wrong. Click **Show Details** to see the
full log of everything the app has done since it opened, and **Hide Details** to go back
to the single line. If something goes wrong, the full log opens by itself, so the details
are there when you need them.

![The activity log expanded](images/12-activity-expanded.png)

- **Copy Log** copies the whole log, which is handy for sending to whoever supports the app.
- **Clear** empties it.

The log isn't saved anywhere, so it's gone when you close the app.

## Presets

A preset saves all your settings, including filters, columns, pivot fields, sheets,
splits and file type, to a file you choose.

- **Save Preset...** saves the current settings.
- **Load Preset...** loads saved settings. If the preset names a different company you
  have access to, the app switches to it.

Presets are ordinary files, so you can share them with coworkers. Each person still sees
only what their own permissions allow: a preset can't turn on an option someone doesn't
have access to.

## If you don't see an option

What the app shows depends on your Business Central permissions in the chosen company.
Options for data you can't read are hidden. For example, without access to lot
information, the **Lot Numbers** tab doesn't appear, and lot columns aren't offered for filters or on the Columns tab:

![A company where this user can't see lots or invoice details: the Lot Numbers tab is gone and the filter column list has no lot, PO, address or shipping columns](images/13-limited-access.png)

| Access                                          | Options that depend on it                                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Posted invoices / credit memos                  | Which documents are in the report: without access to one of them, the report has only the other                               |
| Lot information (item ledger and value entries) | Lot Numbers tab, Lot Number and Lot Allocation columns                                                                         |
| Item cards                                      | Item detail columns (Description, Item Type, category, posting groups), for filters and on the Columns tab; the item pick list |
| Customer cards                                  | Customer Name, Salesperson and Payment Terms Code columns, for filters and on the Columns tab; the customer pick list          |
| Customer cards and payment terms                | Due Date column, for filters and on the Columns tab                                                                            |
| Invoice header details                          | PO, promo, address and shipping columns, for filters and on the Columns tab                                                    |

A column that isn't offered for filters or on the Columns tab isn't offered on the Pivot Fields
tab or for splitting either, and a preset can't add it back.

Companies you can't access don't appear in the list at all. If you need access to
something, ask your Business Central administrator.

## Updates

When the app opens, it checks for a newer version. You can also click
**Check for Updates** at any time.

![An update is available](images/14-update-available.png)

Click **Yes** to update. The app downloads the new version, checks that it's genuine and
undamaged, replaces itself and reopens. Click **No** to keep working and update later.

Some updates are required. For those, the app asks you to update now or quit.

If the app can't update itself, for example because its folder is read-only, it offers to
open the [download page](https://github.com/tylerawak/sales-detail-releases/releases/latest) so you can download the new version by hand, as
described in [Download and install](#download-and-install). To see what changed in each
version, read the [release notes](https://github.com/tylerawak/sales-detail-releases/releases).

## Privacy: what's kept on your computer

Nothing, except what you save yourself: reports, presets, and log text you copy.

- There's no settings file or log file, and your sign-in isn't saved. Settings, including
  Show all options, go back to their defaults each time you open the app.
- While the app is open, its single file unpacks into a temporary folder. That folder is
  deleted when the app closes.
- Pulled data is kept in memory only, never on disk. It's cleared when you choose
  another company, sign out or close the app.
- The app only **reads** from Business Central. It never changes anything.

## Troubleshooting

| Message or problem                                                        | What to do                                                                                                 |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| "An administrator needs to grant consent..."                              | Your IT administrator needs to approve the app in Microsoft Entra.                                         |
| "Your account isn't assigned to this app."                                | Ask your administrator to give you access to the app.                                                      |
| "Business Central didn't accept your sign-in."                            | Your account may not have a Business Central user or license. Contact your Business Central administrator. |
| "Your account doesn't have access to sales data in any company."          | Ask your Business Central administrator for access.                                                        |
| "Your sign-in has expired. Sign in again."                                | Click **Sign in with Microsoft**.                                                                          |
| "Couldn't reach Business Central..." or "Couldn't reach Microsoft..."     | Check your internet connection and try again. The app retries brief network drops by itself.               |
| "...is open in another program" or "Couldn't save..."                     | Close the report in Excel (or wherever it's open) and run it again.                                        |
| A filter "isn't a number" or "isn't a date"                               | Fix the value in that filter. Dates are YYYY-MM-DD; numbers can't contain letters.                         |
| The browser sign-in page didn't open                                      | Click **Sign in with Microsoft** again. Sign-in waits up to 3 minutes.                                     |
| Windows says it protected your PC, or a Mac says the app can't be checked | See [Download and install](#download-and-install).                                                         |
| Something else went wrong                                                 | Click **Copy Log** and send the text to whoever supports the app.                                          |
