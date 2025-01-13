## Reports Customization Options

Reports offer various options for customization, such as filtering, drilldown, and display adjustments.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img width="140" alt="Bildschirmfoto 2021-07-10 um 21 42 17" src="https://user-images.githubusercontent.com/13385119/125174713-b537b300-e1c7-11eb-9616-b443db0ef6a6.png">

### Important Notes:
- **Filters in reports are not saved automatically.**  
  To save your filters, click the save icon (highlighted in warning color on the right).
- When reopening a report, it will reset to its saved state.


---

## Filter

### Key Features:
- **Selectable Columns:** Any column besides the key figure can be filtered.
- **Available Operators:**  
  - `=`  
  - `>`  
  - `<`  
  - `IN` (list of values)  
  - `LIKE` (contains)  
- **One Filter per Column:** Each column can have only one active filter at a time.
- **Overwriting Filters:** Existing filters will be replaced by new ones.
- **Dynamic Text Variables:** Filters can use dynamic text variables. See the [Text Variables](#text-variables) section below.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/13385119/155228705-a131834f-59b9-46fb-99e3-7479459502f6.png" width="400px">

## Text variables
### Value
* format %`direction` `offset` `unit`%
* available combinations
  * `last|next|current` + `day|days|week|weeks|month|months|year|years` 
  * `today`, `yesterday`
* examples
  * %last 2 years%, %current month%, %last week%, %yesterday%, %today%

### Format
* per default, the variables will be replaced with a date/time string in the format `Y-m-d H:m:s`
* different formats can be added in `()` after the text variable (see picture above)
* all valid php date formats are possible, including `X` or `U` for unix timestamps
* example
  * `%current month% (m/Y)` will create `06/2023`
  * `%today% (X)` will create `1736640000`

## Drilldown
- The display of a column can be deactivated.
- Key figures are aggregated/summed when a column is removed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/13385119/86971763-030f7a80-c172-11ea-9bc3-31946102be27.png" width="200px">

## Chart Options
- Choose whether a data series should be connected to the **primary** or **secondary axis**.
- Change the chart type for individual data series.
- Adjust the color of each data series.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/13385119/125174494-32fabf00-e1c6-11eb-94bc-ba17fa76ed72.png" width="400px">

## Filter Permissions for Shared Reports
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://user-images.githubusercontent.com/13385119/102697638-a1caf780-4237-11eb-8bbb-e3d55913755c.png" width="400px">

### When Permission is **Granted**:
- Upon opening the report, the saved filter status from the report owner will be applied.
- Users can change the filter and navigate within the report.
- **Note:** Settings are not saved; the report resets to its initial state when reopened.

### When Permission is **Not Granted**:
- Users will only see the navigational state set by the report owner.