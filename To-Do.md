# Anna

* Come up with a name for your graph plug-in so that we can refer to it by name in the documentation.

# Zack
* Set up with bundler
* Remove the Temporary hack at the beginning of each bin file (see QQQ1)
* Is there a way to script Excel to configure the print layout for the attendance sheet (e.g., pin rows?)
* Does the github script need to reference `:info_sheet_config` (it is the only part of the info sheet config that is referenced).
  * If we do, then add test to gh_config_file_spec.
  * Do we want to allow an alternate `num_info_columns` in place of the full info_sheet_config?


# Anybody

## Testing
  * Verify that workbook_builder works without specifying info_sheet_name
  * Verify that workbook_builder works using a different info_sheet_name
  * Same with attendance.
  * If config file specifies attendance_sheet_name, then warn if no attendance sheet.



## Workbook Builder
  * Add a `roster_header:` option to the workbook config. It should default to `true`.
    If `false`, then configure the CSV reader not to expect a header row. Look for comment `QQQ2` in workbook_builder#parse_csv_userinfo.
    (This is a simple change. The more important thing is to test it using an input file without a header row.)
  * Add an `--input` flag to workbook_builder that overrides the input file.


I think the ones below are complete:


  * Add a `--force`/`-f` option to workbook_builder that forces the overwriting of an output file without asking.
     * Pending tests already in `command_line_spec`
  * If an output file is overwritten, copy the original to another file with `~` appended to the filename.
     * Pending tests already in `command_line_spec`
  * Add an `--input`/`-i` option to workbook_builder that overrides the `roster_file` config item.
  * Complain and exit if any date in the attendance config doesn't parse
     * No pending tests yet.  Place in `config_file_spec.rb`



# Completed 
* Move the "grade threshold" data to the config file.
  * Specifically, I put sample `progress_thresholds` data in `spec/data/testWorkbook_config.rb`.  
  * Grab the data from here in  `ReportGenerators#generate_mark_breakdown`.  I think it will be as easy as grabbing `category[:progress_thresholds]`.
  * If `category[:progress_thresholds]` is `nil`, then don't generate a graph.
  * (Notice that `m` is "meets_expectations", not "mastered")
* Finish the incomplete specs at the end of `workbook_builder/command_line_spec`
* If `info_sheet_name` is missing from the config file, use "info" as a default.  
* If `info_sheet_config` is missing from the config file, use  `{ lname: "Last Name" }, { fname: "First Name" },` as a default.
* Complain and exit if `categories` is missing from the config file.  (No default)
* Complain and exit if `categories` is present but empty.  (No default)
* Generate a new category key if one is not specified.
* If `attendance` used, complain and exit if either `first_sunday` or `last_saturday` is missing.